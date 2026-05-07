# AV Markup Tool — Design Spec
*Date: 2026-05-07*

## Overview

A web-based PDF annotation tool purpose-built for AV and low-voltage integrators. Replaces generic tools like Bluebeam for this specific industry by providing AV-native symbols, wire metadata, job-status tracking, and schedule exports. Built local-first, designed to eventually add cloud sync.

**Positioning:** Same drawing moves from sales design → install plan → punch list → as-built without switching tools.

---

## Decisions Made

| Decision | Choice | Rationale |
|---|---|---|
| Platform | Web app (browser) | No install, works on any device |
| Primary use | Office-first, mobile secondary | Precision tooling on laptop; mobile usable |
| Save/share | Export as annotated PDF | Simple, shareable anywhere |
| Backend | Local-first, optional sync later | Fast to ship; IndexedDB handles persistence |
| Symbol library | Build from scratch (SVG) | Full control, AV-specific design |
| Canvas engine | Fabric.js 6 | Best-fit for tools, touch, custom shapes |
| Layout | Top toolbar (contextual) | Full-width canvas; natural on laptop |
| Theme | B2B Dark Pro | Slate-900 bg, Sky-700 accent, Inter font |
| Framework | React 18 + Vite + TypeScript | Component-based, Fabric.js ecosystem |

---

## Tech Stack

| Layer | Library | Purpose |
|---|---|---|
| Framework | React 18 + Vite + TypeScript | Component tree + fast dev server |
| Canvas | Fabric.js 6 | All annotation tools and object management |
| PDF render | pdfjs-dist | Renders PDF pages as images under canvas |
| PDF export | pdf-lib | Composites canvas + PDF, outputs file |
| Storage | idb (IndexedDB wrapper) | Local persistence — projects, blobs, symbols |
| State | Zustand | UI state only — active tool, layers, selection |
| Styling | Tailwind CSS v4 | Utility-first, design token system |
| UI primitives | Radix UI | Accessible dropdowns, tooltips, dialogs |
| Icons | Lucide React | SVG icon set for toolbar |
| Font | Inter (Google Fonts) | UI typography |

---

## App Layout

**Top toolbar** — all tools in a horizontal bar with grouped sections:
- Left: File group (Open PDF, Save)
- Center: Tool group (Select, Pen, Highlighter, Text, Shape, Wire, Coverage) + AV Symbols dropdown
- Right: Color swatches, Opacity, Stroke width, Export PDF button

**Left sidebar** — page thumbnails for multi-page PDF navigation

**Center** — full-width Fabric.js canvas with PDF rendered underneath as background

**Right panel** — Layers panel (visibility/lock toggles) + Properties panel (selected object attributes)

**Status bar** — page count, object count, unsaved indicator, cursor coordinates

---

## Phasing

### Phase 1 — Core Tool

**Canvas & PDF**
- PDF upload via drag-and-drop or file picker
- PDF.js renders each page as an image onto Fabric canvas background
- Multi-page navigation via thumbnail sidebar
- Zoom (mouse wheel + controls), pan, undo/redo (Cmd/Ctrl+Z)
- Auto-save to IndexedDB on change; explicit Save and load project
- Export annotated PDF via pdf-lib

**Drawing Tools**
- Select / move / resize / rotate
- Pen (freehand) — Fabric PencilBrush
- Highlighter — PencilBrush with wide stroke + opacity
- Text box — editable, font size, color
- Shapes — rectangle, circle, line, arrow
- Color picker (swatch row + custom hex), opacity slider, stroke width picker

**AV Symbol Library (~40 symbols)**
Top 5–6 per category; see Symbol Categories section. Drag from panel onto canvas. Resize, rotate, color override per instance. Save custom shape to IndexedDB. Search by name.

**Wire Tool**
- Single wire run: click symbol → click next symbol to connect
- Daisy chain: keep clicking to extend the chain
- Snap-to-center when hovering a symbol
- Wire styles: solid, dashed, arrow, curved
- Wire type label (inline, double-click to edit)
- Color per wire run

**Coverage Tools**
- Camera coverage cone: adjustable angle (drag arc handles) and distance (drag radius)
- Wi-Fi coverage bubble: circular, adjustable radius
- Speaker coverage circle: circular, adjustable radius
- All coverage shapes have fill opacity + stroke color controls

**Status Stamps**
Stamp any symbol or area with: Existing · New · Relocate · Demo · By Others · Verify in Field · Future. Color-coded per status type.

**Layers**
18 preset layers: Audio, Video, Network, Security, Surveillance, Lighting, Shades, Control, Power Coordination, Existing Conditions, New Work, Demo, Future, Notes, Photos, Punch List, Client Decisions, As-Built. Show/hide and lock per layer. Assign any object to a layer via Properties panel. Group objects.

---

### Phase 2 — Industry Power Features

**Photo Pin**
Tap any symbol → attach one or more photos (camera capture on mobile, file picker on desktop). Photos stored as blobs in IndexedDB linked to the annotation. Thumbnail visible in Properties panel. Tap photo to view full size. Use cases: site conditions, rack photos, wire labels, obstructions.

**Wire Metadata**
Each wire run has an optional metadata drawer: Wire ID (auto-generated or manual), From label, To label, Cable type (see Wire Types), Gauge, Length (ft), Pathway, Pull status, Termination status, Test status, Notes, Head-end location, Room, Floor, Phase, Labor status.

**Wire Schedule Export**
Aggregate all wire annotations across all pages into a single schedule. Export as CSV or PDF table. Columns: Wire ID, From, To, Cable Type, Gauge, Length, Pathway, Pull Status, Term Status, Test Status, Notes, Room, Floor.

**Full Symbol Library (~120+ symbols)**
All categories fully populated (see Symbol Categories section).

**Issue / RFI Pin**
Numbered pins with title, description, status (Open / In Review / Resolved), and assignee note. Export RFI list as CSV.

**Install Status on Objects**
Every symbol and wire can carry a workflow status: Proposed → Approved → Rough-in → Pulled → Trimmed → Installed → Programmed → Tested → Client Trained → Punch Item → Complete → Blocked → Waiting on Others. Status shown as colored badge on symbol.

**Auto-Label System**
Each symbol gets an auto-generated label on placement: `[ROOM]-[TYPE]-[SEQ]` e.g. `LR-SPK-01`, `KIT-CAM-02`, `MBR-SHD-03`. Prefix format configurable in project settings. Labels auto-increment per type per project.

**Client vs Technician Mode**
Layer visibility presets:
- **Client mode:** Shows Audio, Video, Security, Lighting, Shades, Control only. Hides wire IDs, rack destinations, test status, punch items.
- **Tech mode:** All layers visible, full detail.
Toggle in toolbar. Export respects active mode.

---

### Phase 3 — Pro Platform (post-feedback)

Device / Equipment Schedules, Rack Elevation Builder, Keypad Engraving Preview, Surround Layout Templates (3.1 / 5.1 / 5.1.2 / 7.1 / 7.1.4), Multi-wire Bundle Tool, Home Run Tool, Conduit Path Tool, Measurement Tool, Cloud Sync + Sharing, Automation / Scene Callouts, Cloud/Revision Bubble, PoE Budget Tag, Head-end Termination List.

---

## Symbol Categories

### Audio
In-ceiling speaker, In-wall speaker, Outdoor speaker, Pendant speaker, Landscape speaker, Invisible speaker, Soundbar, Bookshelf speaker, Subwoofer, In-wall subwoofer, Subwoofer amp, Speaker prewire only, Amplifier, AVR, Matrix amp, Audio matrix, Streaming player, Sonos Port / streamer, Microphone input, Volume control, Local audio input

### Video
TV / Display, Frame TV, Projector, Projection screen, Motorized screen, Video wall, Touchscreen, Tablet dock, Mirror TV, HDMI endpoint, HDMI extender TX, HDMI extender RX, Video matrix, AV receiver, Media player, Streaming device, Gaming console, Cable box, Blu-ray / source device, Display lift, Motorized TV mount, Standard mount, Articulating mount, Recessed TV box, In-wall backbox, Floor box, Power by electrician *(callout)*, Blocking required *(callout)*

### Security / Surveillance
Dome camera, Bullet camera, Turret camera, PTZ camera, Doorbell camera, Fisheye camera, LPR camera, Camera junction box, NVR / SVR, Door contact, Window contact, Motion detector, Glass break sensor, Smoke detector, CO detector, Siren, Security keypad, Main panel, Panic button, Door strike, Mag lock, Card reader, Keypad reader, Gate controller, Intercom, Door station, Request-to-exit button

### Lighting / Shades
Dimmer, Switch, Keypad, Hybrid keypad, Scene keypad, Occupancy sensor, Vacancy sensor, Lighting panel, DIN module, Load controller, Controlled outlet, Recessed downlight, Linear light, Tape light, Pendant, Chandelier, Sconce, Landscape light, Roller shade, Roman shade, Drapery track, Shade keypad, Shade pocket, Shade power supply, Battery shade, Blackout shade, Screen shade

### Network / Infrastructure
Router / gateway, Firewall, Network switch, PoE switch, Access point, Outdoor access point, Wall access point, Patch panel, Rack, SME / structured media enclosure, Modem, ONT / fiber handoff, UPS, PDU / power conditioner, NAS / NVR / server, Control processor, Wireless bridge, MDF / IDF marker, Head-end symbol

### Control / Automation
Control processor, Touchscreen, Handheld remote, Remote charging dock, Voice assistant, IR emitter, Serial control, Relay, Contact closure, I/O module, Thermostat, HVAC integration, Pool controller, Garage door control, Gate control, Scene trigger callout, Automation callout

### Power Coordination *(callout stamps)*
120V outlet needed, Recessed outlet, Floor outlet, Dedicated circuit, Power by electrician, Low-voltage by integrator, Junction box, Blocking required, Core drill required, Firestop required, Conduit required, Ceiling access needed, Waterproof box, Exterior-rated device

### Field Verification *(callout stamps)*
Existing wire found, Existing wire unknown, Tone/test required, Abandoned wire, Damaged wire, Reuse existing, Obstruction found, Field decision needed, Client decision needed, Change order likely, Demo existing device, Patch/paint by others

---

## Wire Types

Cat6, Cat6A, Fiber, Speaker wire 16/2, Speaker wire 16/4, Speaker wire 14/2, Speaker wire 14/4, Control wire 18/2, Control wire 18/4, RG6 coax, HDMI, USB, Cresnet / control bus, Shade wire, Security wire, Doorbell wire, Thermostat wire, PoE, Line voltage by others, Conduit only, Empty conduit / future pathway

Each wire type has a default color and dash pattern assigned automatically when selected.

---

## Data Model

### IndexedDB Stores

| Store | Key | Contents |
|---|---|---|
| `projects` | projectId | id, name, createdAt, updatedAt, layers[], labelConfig, pageCount |
| `project-files` | projectId | PDF Blob (kept separate from index for performance) |
| `canvas-pages` | `${projectId}-${pageNum}` | Fabric.js canvasJSON, thumbnail data URL |
| `annotations` | annotationId | type, layerId, status, label, wireData?, photoIds? |
| `photos` | photoId | annotationId, Blob, caption, takenAt |
| `custom-symbols` | symbolId | name, category, svgData, createdAt |

### Annotation Object
Every Fabric object carries a `data` property with:
```
{
  annotationId: string
  type: 'symbol' | 'wire' | 'text' | 'shape' | 'coverage' | 'stamp' | 'photo-pin' | 'rfi-pin'
  layerId: string
  status: InstallStatus
  label?: string          // e.g. "LR-SPK-01"
  symbolId?: string
  wireData?: WireData
  photoIds?: string[]
  rfiData?: RFIData
}
```

Fabric serializes `data` as part of `toJSON()` — no separate sync step required.

### WireData Object (Phase 2)
```
{
  wireId: string          // e.g. "RACK-CAT6-017"
  from: string            // label of source device
  to: string              // destination label + port
  cableType: WireType
  length?: number         // feet
  pullStatus: WorkflowStatus
  terminationStatus: WorkflowStatus
  testStatus: WorkflowStatus
  pathway: string
  headEndLocation: string
  room: string
  floor: string
  notes: string
}
```

### Install Status Values
`proposed` · `approved` · `rough-in` · `pulled` · `trimmed` · `installed` · `programmed` · `tested` · `client-trained` · `punch-item` · `complete` · `blocked` · `waiting-on-others`

---

## PDF Export Flow

1. User clicks **Export PDF**
2. For each page:
   a. PDF.js renders original page to offscreen canvas (background)
   b. Fabric.js renders annotation layer to second offscreen canvas (respects layer visibility)
   c. Composite: PDF image underneath, annotations on top
3. pdf-lib assembles all composited pages into a new PDF document
4. Browser triggers download of `{projectname}-annotated.pdf`

Layer visibility at export time controls output — Client Mode exports a clean drawing, Tech Mode exports full detail.

### Wire Schedule Export (Phase 2)
Query all `annotations` where `type === 'wire'` across all pages of the project. Aggregate `wireData` from each. Output CSV with columns: Wire ID, From, To, Cable Type, Gauge, Length, Pathway, Pull Status, Term Status, Test Status, Notes, Room, Floor.

---

## File Structure

```
src/
  app/
    App.tsx               # root layout, PDF load gate
    store.ts              # Zustand: activeTool, layers, selection
  components/
    Toolbar/
      Toolbar.tsx
      ToolButton.tsx
      WireStylePicker.tsx
      ColorPicker.tsx
      OpacitySlider.tsx
      StrokeWidthPicker.tsx
    Canvas/
      CanvasView.tsx       # mounts Fabric canvas, handles resize
      PDFBackground.tsx    # renders PDF page as Fabric image
      ZoomControls.tsx
    SymbolPanel/
      SymbolPanel.tsx      # flyout dropdown from toolbar
      SymbolGrid.tsx       # filtered grid by category
      SymbolTile.tsx       # single draggable symbol
      SaveCustomShape.tsx
    Sidebar/
      PageThumbnails.tsx   # left: page nav
      LayerPanel.tsx       # right: visibility + lock
      PropertiesPanel.tsx  # right: selected object props
    StatusBar/
      StatusBar.tsx
  hooks/
    useCanvas.ts           # Fabric instance, tool switching, events
    usePDF.ts              # PDF.js load, page render, page count
    useProject.ts          # save/load from IndexedDB
    useUndo.ts             # undo/redo via Fabric history
    useExport.ts           # PDF + wire schedule export
  symbols/
    index.ts               # all symbols, categorized + exported
    audio.ts
    video.ts
    security.ts
    lighting.ts
    infra.ts
    control.ts
    power.ts
  tools/
    SelectTool.ts
    PenTool.ts
    HighlighterTool.ts
    WireTool.ts
    CoverageTool.ts
    StampTool.ts
  utils/
    db.ts                  # idb schema + typed helpers
    export.ts              # PDF composite + wire schedule CSV
    labeling.ts            # auto-label generation
    wireTypes.ts           # wire type definitions + color map
```

---

## Key Architecture Decisions

**Tools as plain TypeScript classes.** Each tool receives the Fabric canvas instance and handles its own mouse events. Switching tools deactivates the current one and activates the next. No complex state machine.

**Zustand for UI state only.** Active tool, selected color, layer visibility, current page number. Canvas object state lives in Fabric. IndexedDB is the source of truth for persistence. No duplication between React state and canvas state.

**Symbols as SVG + metadata.** Each built-in symbol is an SVG string + metadata object (name, category, defaultSize, defaultColor). Fabric loads SVG via `fabric.loadSVGFromString`. Custom symbols follow the identical shape — stored in IndexedDB instead of the bundle. Adding a new symbol requires only adding one entry to the relevant category file.

**Annotation metadata on Fabric's `data` property.** Every Fabric object carries its annotation metadata (layerId, status, wireData, etc.) in the `data` field. Fabric serializes this automatically as part of `toJSON()`. No separate annotation sync or mapping table needed.

---

## Out of Scope (Phase 1 + 2)

- Real-time collaboration / multiplayer
- Cloud storage or user accounts
- Rack elevation builder
- Keypad engraving preview
- Surround layout templates
- Measurement tool with scale calibration
- Multi-wire bundle tool
- Home run tool with routing
- Automated equipment / device schedules
- Mobile native app (iOS / Android)
