# DataDiagram — Interactive Structured Data Visualizer

**DataDiagram** is a zero-backend, local-first interactive web application that transforms structured data (**JSON**, **XML**, **YAML**, **CSV**, and **JSONL**) into an interactive, node-based visual diagram.

Because the entire engine is self-contained inside a single `index.html` file with zero build steps or server dependencies, you can run it locally in any browser or host it directly via GitHub Pages.

---

## ✨ Key Features

- **Multi-Format Auto-Detection & Parsing**: Paste any size **JSON**, **XML**, **YAML**, **CSV**, or **JSONL** payload—the built-in parser automatically detects the format, validates syntax with line-accurate error diagnostics, and generates a clean hierarchical graph.
- **Bi-Directional Editor & Canvas Sync**: Clicking any object card on the canvas highlights its exact line block in the left code editor, smoothly scrolls to it, and dims unrelated branches for clarity.
- **Inline Editing & Subtree Inspection**: Select any node to open the floating action toolbar (`Edit`, `+ Insert`, `...`) to modify object values, insert new keys/items, copy JSONPaths (`$.fruits[1]`), or delete branches.
- **Interactive Canvas Controls**:
  - **Pan & Zoom**: Drag the canvas background to pan; scroll the mouse wheel to zoom smoothly toward your cursor.
  - **Drag & Arrange**: Drag individual nodes anywhere on the infinite dot-grid canvas, or click **Reset Layout** to auto-arrange.
  - **Multi-Selection**: Hold `Shift + Click` to toggle nodes in your selection, or `Shift + Drag` to draw a selection marquee box.
  - **Branch Collapsing & Large-Data Protection**: Click `−` / `+` ports on any nested field to collapse/expand branches. Payloads exceeding 300 nodes automatically collapse deep levels to maintain 60fps performance.
- **Multi-Tab Workspace & Instant Export**: Manage multiple documents simultaneously (double-click any tab to rename) and export diagrams as high-resolution **PNG**, scalable **SVG**, or a standalone offline **HTML** file.

---

## 🚀 How to Run Locally

1. Clone or download this repository to your machine.
2. Double-click `index.html` to open it directly in Chrome, Edge, Firefox, or Safari—no `npm install` or local server required.
3. *(Optional)* If you prefer serving it over HTTP:
   ```bash
   npx serve .
   # or with Python 3:
   python3 -m http.server 8080
   ```

---

## 📖 How to Use DataDiagram

1. **Paste or Clear Data**:
   - Click **Clear** in the top-right of the left editor pane to wipe the workspace, then paste any JSON, XML, YAML, CSV, or JSONL snippet.
   - Use the **Samples** menu in the top header to explore built-in examples across all five formats.
2. **Inspect & Navigate**:
   - Click any card on the canvas to jump directly to its source lines in the editor.
   - Use the top-right **Search** bar to highlight matching keys or values across the entire graph.
3. **Edit Visually**:
   - Select a node and click **Edit** or **+ Insert** on the floating toolbar above the card to modify data without hunting through deeply nested brackets.
4. **Export Your Diagram**:
   - Click **Export** in the top-right corner to download a crisp **SVG**, a 2x Retina **PNG**, or a self-contained offline copy of the app.

---

### 3. *(Optional)* Host Live for Free with GitHub Pages
1. Open your repository on GitHub and go to **Settings → Pages**.
2. Under **Build and deployment → Branch**, select `main` and `/ (root)`, then click **Save**.
3. Within ~60 seconds, your live interactive visualizer will be accessible at `https://<YOUR-USERNAME>.github.io/<REPO-NAME>/`.

---

## 🛠️ Technical Notes & Limitations

- **Single-File Architecture**: All parsing logic (recursive-descent JSON parser with line-span tracking, YAML block parser, `DOMParser` XML mapper, RFC-compliant CSV/TSV parser, and JSONL stream reader), layout calculation, and SVG edge routing live inside `index.html`.
- **Styling & Fonts**: Uses Tailwind CSS via CDN and Google Fonts (`Inter` and `JetBrains Mono`) for crisp typography. Core parsing, layout, and diagram interactions operate 100% client-side in your browser—your pasted data never leaves your machine.
- **Privacy**: Zero telemetry, zero external API calls for your data, and full support for sensitive local JSON/XML payloads.