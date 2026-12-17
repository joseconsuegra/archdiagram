# ArchDiagram JSON

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Architecture](https://img.shields.io/badge/architecture-single--file%20HTML-10b981)
![Backend](https://img.shields.io/badge/backend-none%20(100%25%20client--side)-slate)

**ArchDiagram JSON** is a lightweight, zero-dependency, browser-based diagramming tool for creating clean system architecture diagrams from JSON code—with full visual editing and real-time bidirectional synchronization.

Everything runs **100% locally in the browser** inside a single HTML file (`arch-diagram-json.html`). No servers, no build steps, and no data leaves your machine.

---

## Features

- **Code-First & Visual Editing (Bidirectional Sync)**
  - Write or paste JSON on the left and watch the SVG diagram render in real time.
  - Drag boxes freely, resize them using **8 corner/edge handles**, or tweak attributes in the right-hand **Properties Sheet**—every visual edit updates the JSON immediately.
- **Smart Orthogonal Anti-Crossing Arrow Routing**
  - Automatic port ordering along box edges to prevent scissor crossings.
  - Parallel lane alignment for multi-arrow connections between the same pair of systems.
  - Multi-candidate orthogonal routing with **Hanan-grid A\*** pathfinding to route around obstacles.
  - Visual **bridge hops** for unavoidable crossings, paired with a live crossing counter badge.
  - Smart label placement (1 or 2 columns) that avoids overlapping boxes and other labels.
- **Built-In Validation & Error Diagnostics**
  - Synchronized line numbers and inline error highlighting in the JSON editor.
  - Clear syntax errors (with line and column) and schema validation reports displayed directly in the canvas pane whenever the JSON is incomplete or invalid.
- **Export & Productivity Tools**
  - Export clean diagrams (without selection frames, handles, or grid) to **PNG**, **SVG**, **JPG**, or copy directly to the clipboard.
  - One-click **Copy JSON** and **Format JSON** actions.
  - Built-in **Image to Base64 Converter** for embedding PNG, JPG, or SVG icons directly inside boxes.
  - Pan, zoom (mouse wheel or toolbar), fit-to-screen, and toggleable canvas grid.

---

## Quick Start

No installation or build tools are required.

### Run Locally
1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `arch-diagram-json.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).

### Deploy with GitHub Pages
1. Rename `arch-diagram-json.html` to `index.html` (or keep its name and link to it).
2. Push your repository to GitHub.
3. Go to **Settings → Pages**, select your main branch and root folder (`/`), and save. Your diagram editor will be live in seconds.

---

## Workspace Overview

| Pane | Description |
| :--- | :--- |
| **Left Pane — JSON Editor** | Collapsible, resizable code editor with line numbers, `Tab` indentation, live validation status, entity counters, and a **Copy JSON** button. |
| **Center Pane — Interactive Canvas** | Pan by dragging the background, zoom with the scroll wheel, click any box or arrow to select it, and drag/resize boxes directly. |
| **Right Pane — Properties Sheet** | Contextual inspector for the currently selected box or arrow. Supports editing IDs (auto-updating arrow references), coordinates, dimensions, colors, inner items, Base64 icons, and connected arrows. |

---

## JSON Schema Reference

The diagram is defined as a root **JSON Array** (`[ ... ]`) containing `box` and `arrow` objects.

### 1. Box Entity

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `type` | `"box"` | Yes | Entity discriminator. |
| `id` | `string` | Yes | Unique identifier used by arrows to connect to this box. |
| `title` | `string` | Yes | Header text displayed at the top of the box. |
| `position` | `{ "x": number, "y": number }` | Yes | Top-left coordinates in pixels. |
| `size` | `{ "w": number, "h": number }` | No | Width and height in pixels. Auto-calculated if omitted. |
| `color` | `string` | Yes | Border color in HEX (`"#00a651"`) or standard CSS color name (`"navy"`). |
| `items` | `string[]` | No | List of inner items stacked inside the box. |
| `icon` | `string` | No | Optional bottom icon encoded as a Base64 data URI (`PNG`, `JPG`, or `SVG`). |

### 2. Arrow Entity

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `type` | `"arrow"` | Yes | Entity discriminator. |
| source | string | Yes | id of the origin box. |
| target | string | Yes | id of the destination box. |
| arrowType | "<-", "->", or "<->" | Yes | 2- or 3-character string specifying direction: "<-" (target → source), "->" (source → target), or "<->" (bidirectional). |
| color | string | Yes | Stroke and arrowhead color (HEX or CSS color name). |
| items | string[] | No | Bullet list of data flows/labels rendered alongside the arrow. |

### Minimal Example

```json
[
  {
    "type": "box",
    "id": "crm",
    "title": "CRM System",
    "position": { "x": 40, "y": 60 },
    "size": { "w": 205, "h": 260 },
    "color": "#00a651",
    "items": ["Customers", "Accounts", "Orders"]
  },
  {
    "type": "box",
    "id": "erp",
    "title": "ERP Core",
    "position": { "x": 460, "y": 60 },
    "size": { "w": 205, "h": 260 },
    "color": "#0b4f8a",
    "items": ["Product Master", "Inventory", "Billing"]
  },
  {
    "type": "arrow",
    "source": "crm",
    "target": "erp",
    "arrowType": "->",
    "color": "#00a651",
    "items": ["New Orders", "Customer Updates"]
  }
]
```

---

## Tech Stack

- **HTML5 & Vanilla JavaScript** — Native SVG & Canvas rendering engine
- **Tailwind CSS** (Play CDN) — UI styling
- **Google Fonts** — `Inter` & `JetBrains Mono`

---

## License

This project is open source and available under the [MIT License](LICENSE).
