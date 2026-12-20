# LogStream 50K — Zero-Jank Virtualized Terminal

**Script Wars 2026 · Task 04 (`logstream-50k`)**  
Pure Vanilla HTML5, CSS3, and ES6+ JavaScript virtualized browser log inspector capable of rendering **50,000 initial server logs** plus **25 live streaming logs per second** smoothly while strictly guaranteeing `document.querySelectorAll('.log-row').length <= 60` at all times.

> **Live Demo:** Enable GitHub Pages (`Settings → Pages → Deploy from branch: main / (root)`) for `https://arnav-sys-29.github.io/Logstream50k/`, or import this repository into Vercel.

---

## Screenshots

### Live 50,000+ Log Stream & Telemetry (25/s Streaming, Hard ≤ 60 DOM Cap)
![LogStream 50K Live Stream](screenshots/live-stream.png)

### Severity Filtering, Regex Search & Jump-to-Match (XSS-Safe Highlighting)
![LogStream 50K Filter and Regex Search](screenshots/filter-search-match.png)

### Paused Stream, Sticky Scroll Detach (`Jump to latest`) & Row Inspector
![LogStream 50K Paused Stream and Inspector](screenshots/inspector-paused.png)

---

## Features & Virtualization Architecture

- **Fixed-Height Windowed Virtualization (`ROW_HEIGHT = 32px`, `OVERSCAN = 5`, `MAX_DOM_NODES = 60`)**:
  - Full scroll height is established by `#spacer` (`filteredIndices.length * 32px`), while `#rows-layer` is translated via GPU-composited `transform: translate3d(0, ${offsetY}px, 0)` with `will-change: transform` and CSS `contain: layout style paint` on every `.log-row`.
  - Scroll events and incoming batches coalesce through `requestAnimationFrame` (`scheduleRender`) to prevent redundant repaints or layout thrashing.
- **Fixed DOM Node Pool (`activePool` + `detachedPool`)**:
  - Reuses at most `60` pre-structured `.log-row` DOM elements in place instead of creating/destroying nodes on every scroll tick.
- **Zero-XSS Safe Rendering**:
  - Never uses `innerHTML`. All plain text uses `.textContent`, and highlighted search tokens (`<mark>`) are built via `DocumentFragment` + `document.createTextNode` (`renderHighlightedText`), safely displaying malicious payloads such as `<script>alert("xss")</script>` and `<img src=x onerror=alert(1)>` as inert text.
- **Incremental `O(batchSize)` Live Stream Ingestion**:
  - `createLogGenerator()` seeds `50,000` initial rows and streams `5` logs every `200ms` (`25 logs/sec`). Incoming logs append incrementally to `allLogs`, `filteredIndices`, and `matchFilteredPositions` without re-scanning all 50,000 entries.
- **Sticky Auto-Scroll & Immediate User Detach**:
  - Stays pinned to the latest logs automatically, detaches immediately when the user scrolls upward (mouse wheel, scrollbar drag, touch swipe, or `ArrowUp`/`PageUp`/`Home`), and reveals a floating **Jump to latest** button.
- **Severity Filtering, Keyword/Regex Search & Match Stepping**:
  - Filter by `All`, `INFO`, `WARN`, `ERROR`, or `DEBUG`; search messages **and** service names with debounced live matching, `<mark>` highlights, optional Regular Expression mode (`.*`) with graceful invalid-pattern alerts, and **Next / Previous Match** (`Enter` / `Shift+Enter`) navigation.
- **Optional Features Included**:
  - **Regex Search Mode** (`.*` toggle) with `try / catch` validation and inline error feedback (`Invalid regex pattern`).
  - **Live Rolling 30-Second Error-Rate Canvas Sparkline** (`#error-sparkline`) rendered on `<canvas>`.
  - **Collapsible Row Detail Inspector** via single-listener event delegation on `#rows-layer`.

---

## `05_README_QUESTIONS.MD` Answers

### Question 01
> *Show me how you update `.log-row` elements on scroll. Are you reusing a fixed pool of nodes or re-rendering the visible slice, and how do you guarantee it never goes above 60 nodes even if I zoom out?*

LogStream 50K **reuses a fixed pool of `.log-row` DOM nodes** (`activePool` + `detachedPool`, created once by [`createPooledRow`](index.html#L1137-L1158)) and mutates their child text spans in place during [`renderVisibleWindow`](index.html#L1244-L1293) (batched inside `requestAnimationFrame` via `scheduleRender`):

1. **Visible slice & `MAX_DOM_NODES = 60` clamp ([`getVisibleRange`](index.html#L1123-L1135))**:
   ```js
   function getVisibleRange(scrollTop, viewportHeight, rowHeight, totalCount, overscan = OVERSCAN) {
     const maxRenderable = Math.min(MAX_DOM_NODES, Math.ceil(viewportHeight / rowHeight) + overscan * 2);
     const maxScrollTop = Math.max(0, totalCount * rowHeight - viewportHeight);
     let start = Math.max(0, Math.floor(scrollTop / rowHeight) - overscan);

     // Even at extreme zoom-out (viewportHeight > 60 * rowHeight), anchor to tail when pinned to bottom
     if (totalCount > maxRenderable && scrollTop >= maxScrollTop - rowHeight) {
       start = Math.max(start, totalCount - maxRenderable);
     }

     const end = Math.min(totalCount, start + maxRenderable);
     return { start, end, offsetY: start * rowHeight };
   }
   ```
2. **Pool recycling & hard cap ([`syncPoolSize`](index.html#L1160-L1179))**:
   `syncPoolSize(needed)` clamps `needed` to `Math.min(MAX_DOM_NODES, Math.max(0, needed))` and checks `activePool.length + detachedPool.length >= MAX_DOM_NODES` before ever calling `createPooledRow()`. When the visible count shrinks (e.g., after filtering to few rows), surplus nodes are detached into `detachedPool` and recycled later rather than recreated.
3. **In-place scroll update ([`renderVisibleWindow`](index.html#L1244-L1293))**:
   On every scroll frame, `#rows-layer` shifts once with `transform: translate3d(0, ${offsetY}px, 0)`, and the loop updates `activePool[i]`'s `lineEl`, `timeEl`, `levelEl`, `serviceEl`, and `msgEl` in place.
4. **Zoom-out guarantee**:
   Both `window.resize` and `window.visualViewport.resize` trigger `scheduleRender`, and because both `getVisibleRange` and `syncPoolSize` enforce `Math.min(60, ...)`, even zooming out so `viewportHeight` reaches `2400px` (`75+` theoretical rows) still strictly caps `document.querySelectorAll('.log-row').length` at `<= 60` (and keeps the tail visible when pinned to bottom).

### Question 02
> *While 25 new logs are coming in every second, how does your code know the difference between me scrolling up and your own auto-scroll? Also, how does "Next Match" figure out the exact `scrollTop` when a level filter is turned on?*

#### 1. Distinguishing user scroll-up from programmatic auto-scroll
We combine **target-tracked programmatic guards** with **direct upward user gesture listeners**:

- **Programmatic scroll tracking ([`scrollToProgrammatic`](index.html#L1434-L1442) + [`handleViewportScroll`](index.html#L1444-L1464))**:  
  Whenever auto-scroll (or `Jump to latest` / `jumpToMatch`) sets `dom.viewport.scrollTop`, it flags `isProgrammaticScroll = true`, stores the exact clamped `programmaticTargetTop = dom.viewport.scrollTop`, and resets the flag on the next animation frame. Inside `handleViewportScroll()`, a scroll event is treated as our own **only** if `isProgrammaticScroll && Math.abs(currentTop - programmaticTargetTop) <= 2`. Any scroll event that moves upward away from `programmaticTargetTop` (such as dragging the scrollbar thumb up) immediately sets `isAutoScrollEnabled = false` and shows **Jump to latest**:
  ```js
  const isOwnProgrammaticEvent =
    isProgrammaticScroll && Math.abs(currentTop - programmaticTargetTop) <= 2;

  if (!isOwnProgrammaticEvent) {
    if (currentTop < lastScrollTop - 1 && distanceFromBottom > BOTTOM_STICK_THRESHOLD) {
      isAutoScrollEnabled = false;
      setJumpLatestVisible(true);
    } else if (distanceFromBottom <= BOTTOM_STICK_THRESHOLD) {
      isAutoScrollEnabled = true;
      setJumpLatestVisible(false);
    }
  }
  ```
- **Synchronous upward gesture detection ([`bindEvents`](index.html#L1579-L1708))**:  
  Passive listeners on `wheel` (`deltaY < 0`), `touchmove` (downward finger swipe), and `keydown` (`ArrowUp`, `PageUp`, `Home`) immediately disable `isAutoScrollEnabled` before the next `200ms` stream batch in [`handleIncomingBatch`](index.html#L1469-L1501) can push `scrollTop` back down.

#### 2. Computing exact `scrollTop` for "Next Match" under a level filter
- [`rebuildFilteredIndices`](index.html#L1365-L1382) builds `filteredIndices`, an ordered array of raw `allLogs` indices passing `activeLevel` (e.g., `ERROR`). Every row in the virtual viewport corresponds to a position `0 .. filteredIndices.length - 1`, and the spacer height is `filteredIndices.length * ROW_HEIGHT`.
- [`rebuildSearchMatches`](index.html#L1349-L1363) (and incrementally [`handleIncomingBatch`](index.html#L1469-L1501)) scans `filteredIndices` and pushes the **filtered position `pos`** — *not* the raw `allLogs` index — into `matchFilteredPositions`.
- [`jumpToMatch`](index.html#L1399-L1425) reads `filteredRowIndex = matchFilteredPositions[currentMatchCursor]`, syncs `#spacer` height, and scrolls directly to the vertically centered offset in filtered-list coordinates:
  ```js
  const filteredRowIndex = matchFilteredPositions[currentMatchCursor];
  const maxScrollTop = Math.max(0, totalHeight - dom.viewport.clientHeight);
  const centeredTop = Math.max(
    0,
    filteredRowIndex * ROW_HEIGHT - Math.floor((dom.viewport.clientHeight - ROW_HEIGHT) / 2)
  );
  scrollToProgrammatic(Math.min(centeredTop, maxScrollTop));
  ```

---

## `USER_STORIES.CHK` Status

- [x] Load 50,000 initial logs and stream 25 new logs per second without freezing the UI thread.
- [x] Strictly maintain `document.querySelectorAll('.log-row').length <= 60` during load, scrolling, filtering, and extreme zoom-out.
- [x] Implement smooth virtual scrolling with accurate spacer height and zero row overlap or drift.
- [x] Support sticky auto-scroll that pauses immediately when the user scrolls up and displays a `"Jump to latest"` button.
- [x] Filter logs by severity level (`INFO`, `WARN`, `ERROR`, `DEBUG`) cleanly against both historical and incoming logs.
- [x] Support live keyword search with match count display and XSS-safe `<mark>` highlighting across messages and services.
- [x] Implement `"Next Match"` and `"Previous Match"` navigation (`Enter` / `Shift+Enter`) that jumps directly to the exact filtered row.
- [x] Display live stats (`Total logs`, `Filtered`, `DOM nodes`) plus a `Pause stream` / `Resume stream` button.
- [x] *(Optional)* Includes **both** Regex search mode (with invalid-regex error handling) **and** a live rolling 30s Canvas error-rate sparkline (plus a collapsible Row Detail Inspector).
- [x] Zero console errors and clean timer/memory management on `beforeunload`.
- [x] Documented virtualization approach, `05_README_QUESTIONS.MD` answers, and screenshots (ready for GitHub Pages / Vercel deploy).

---

## Running Locally

Open `index.html` directly in any modern browser — no build step, bundler, or external JavaScript dependencies required.
