---
name: ui-layout-blueprint
description: >-
  Generates a concise, deterministic, AI-readable Engineer Handoff Layout Blueprint (docs/ui-specs/<module>-layout-blueprint.md) directly from verified Figma or FigCraft screens. Use at Gate 5 of /caliper after Visual QA passes, or standalone on any existing Figma/FigCraft flow so frontend engineers and AI coding agents can reproduce 1:1 content layout structure, component composition, states, and copy without needing Figma Pro, Figma MCP, or manual screenshots. 100% Design System agnostic.
---

# UI Layout Blueprint (Engineer & AI Handoff Spec)

Generate a compact, deterministic **Layout Blueprint** from verified Figma or FigCraft screens so frontend engineers and AI coding agents build the exact **content layout structure** (not just the AppShell or tokens) 1:1 — even if the engineer has **View-Only access, no Figma account, no Figma MCP, and zero screenshots**.

---

## 1. Core Principles

1. **Extract from the Live Verified Canvas, Never Guess:** Always inspect the actual post-QA screen nodes in Figma (`use_figma` / `figma_execute`) or FigCraft (`get_node` / `inspect_document`). Never copy stale Gate 2 plans without verifying revisions made during Gate 3–4.
2. **100% Design System Agnostic (3-Layer Resolution):**
   - **Layer 1 — Actual Canvas Component Names (Mandatory):** Read every `INSTANCE` node's real component name (`mainComponent.parent.name` or `mainComponent.name`), active variant/boolean properties, Auto Layout direction/grid/gap, and visible text strings.
   - **Layer 2 — Target Code Stack Mapping (Contextual Only, Zero Fabrication):**
     - **Pillar-UI detected** (`Pillar-UI: Bento/Nexus/Enterprise`, `@pillar` in `components.json`, or Pillar-UI `DESIGN.md`): map `PascalCase` components to `@pillar/<kebab-case>` slugs and emit a copy-ready `npx` / `bunx shadcn@latest add @pillar/...` line (excluding shell pieces already bundled in `@pillar/<preset>-theme`: `AppLayout`, `FloatingLeftRail`, `TopHeaderBar`, `MobileAppLayout`, `MobileTopBar`, `MobileBottomNav`, `OverlayContainer`).
     - **daisyUI detected** (`daisyui` in `package.json`, user brief, or Figma kit): emit semantic daisyUI classes (`stats`, `card`, `table table-sm`, `btn`, `drawer-end`, `badge`, `toast`) — **never** emit `shadcn` CLI commands.
     - **Other / Custom / Unknown DS** (MUI, Ant Design, Chakra, Tailwind, custom kit): output `[Figma: <ComponentName> · <ActiveVariants>]` + clear semantic role (e.g., *3-Column KPI Summary Row*, *Compact Data Table*, *Right Slide-Over Sheet*). **Never fabricate CLI install commands or package names.**
   - **Layer 3 — Anti-Slop Compactness:** Do **not** repeat global color hexes, font stacks, spacing scales, or generic UX theory already governed by `DESIGN.md` / `AGENTS.md`. Focus strictly on **content layout hierarchy, component composition, states/interactions, and final end-user copy** (~30–60 lines per screen).
3. **Zero Internal Leakage in UI Copy Section:** Keep end-user copy clean (no `BR-xx`, `US-xx`, FGD notes, or `(contoh)` labels inside quoted UI text). Requirement/Ticket IDs belong only in the top metadata header.

---

## 2. Storage & Delivery Rules

Determine where to write the blueprint automatically:

| Designer Context | Destination | Action |
| :--- | :--- | :--- |
| **Inside an application code repository** (workspace has `package.json`, `web/package.json`, `.git`, or `src/`) | **`docs/ui-specs/<module>-layout-blueprint.md`** (at repository root, kebab-case `<module>`, e.g., `docs/ui-specs/daftar-spk-layout-blueprint.md`) | Write/update the file directly so engineers can prompt `@docs/ui-specs/<module>-layout-blueprint.md`, and print a short summary in chat. |
| **Standalone design workspace** (no target app repo open) | Artifact / local file `<module>-layout-blueprint.md` **+ full copy-ready Markdown block in chat** | Output the complete Markdown ready to paste into Jira, GitHub Issues, Linear, Notion, or Slack. |

---

## 3. Step-by-Step Extraction Workflow

### Step 1: Inspect Target Screens Programmatically

#### Figma (`use_figma` or `figma_execute`)
Run this read-only tree extractor on the target `SECTION` or list of verified screen node IDs (respects `documentAccess: "dynamic-page"` via `getMainComponentAsync()`):

```javascript
// Universal Layout Tree Extractor for Gate 5 (DS-Agnostic + Non-Text Visuals)
const targetIds = []; // Pass screen or section IDs, e.g. ["12:34", "12:90"]
const MAX_DEPTH = 7;
const VISUAL_NAME_RE = /(bar|chart|graph|progress|segment|seg|spark|avatar|image|img|photo|logo|divider|separator|banner|thumb|map|qr)/i;

function hasVisibleFill(node) {
  return "fills" in node && Array.isArray(node.fills) && node.fills.some(f => f.visible !== false && (f.opacity ?? 1) > 0);
}

async function summarizeNode(node, depth = 0) {
  if (!node.visible) return null;

  if (node.type === "INSTANCE") {
    const mc = await node.getMainComponentAsync();
    const compName = mc?.parent?.type === "COMPONENT_SET" ? mc.parent.name : (mc?.name || node.name);
    const props = {};
    if (node.componentProperties) {
      for (const [k, v] of Object.entries(node.componentProperties)) {
        const cleanKey = k.split("#")[0];
        if (v.type === "VARIANT" || v.type === "BOOLEAN" || v.type === "TEXT") {
          props[cleanKey] = v.value;
        }
      }
    }
    const texts = node.findAllWithCriteria
      ? node.findAllWithCriteria({ types: ["TEXT"] }).filter(t => t.visible && t.characters.trim()).map(t => t.characters.trim()).slice(0, 12)
      : [];
    return {
      kind: "COMPONENT",
      component: compName,
      name: node.name,
      props,
      w: Math.round(node.width),
      h: Math.round(node.height),
      texts,
    };
  }

  if (node.type === "TEXT") {
    const chars = node.characters.trim();
    if (!chars) return null;
    return { kind: "TEXT", name: node.name, text: chars, size: typeof node.fontSize === "number" ? node.fontSize : "mixed" };
  }

  // Preserve non-text visual primitives (progress bar segments, charts, avatars, images)
  if (!("children" in node) || depth >= MAX_DEPTH) {
    if (hasVisibleFill(node) && (VISUAL_NAME_RE.test(node.name) || (node.width >= 24 && node.height >= 6))) {
      return { kind: "VISUAL", type: node.type, name: node.name, w: Math.round(node.width), h: Math.round(node.height) };
    }
    return null;
  }

  const children = [];
  for (const ch of node.children) {
    const sub = await summarizeNode(ch, depth + 1);
    if (sub) children.push(sub);
  }
  if (children.length === 0) {
    if (hasVisibleFill(node) && VISUAL_NAME_RE.test(node.name)) {
      return { kind: "VISUAL", type: node.type, name: node.name, w: Math.round(node.width), h: Math.round(node.height) };
    }
    return null;
  }

  return {
    kind: "CONTAINER",
    name: node.name,
    layout: node.layoutMode || "NONE",
    gap: typeof node.itemSpacing === "number" ? Math.round(node.itemSpacing) : 0,
    w: Math.round(node.width),
    h: Math.round(node.height),
    absolute: node.layoutPositioning === "ABSOLUTE",
    children,
  };
}

const screens = [];
for (const id of targetIds) {
  const n = await figma.getNodeByIdAsync(id);
  if (!n) continue;
  const targets = n.type === "SECTION" ? n.children.filter(c => c.type === "FRAME") : [n];
  for (const scr of targets) {
    screens.push({
      id: scr.id,
      name: scr.name,
      viewport: `${Math.round(scr.width)}x${Math.round(scr.height)}`,
      tree: await summarizeNode(scr, 0),
    });
  }
}

return { fileName: figma.root.name, screens };
```

#### Visual Cross-Check (Mandatory)
Capture or reuse 1 rendered screenshot per target screen (`get_screenshot` / `figma_capture_screenshot` / FigCraft `screenshot`) and cross-check it against the extracted tree so non-text visual elements (segmented progress bars, sparklines, dark/colored highlight card surfaces, status dots, illustrations) are never omitted from the blueprint.

#### FigCraft (`inspect_document` / `get_node`)
Inspect each verified screen frame via `get_node` (recursively for structural wrappers and component instances) to collect `layout` (`horizontal`/`vertical`), `gap`, component names, variants, overlay containers (`*Overlay`), bottom-right `Toast`, and exact visible text.

### Step 2: Detect Target Stack / Design System Mapping
1. Check `fileName`, detected component names, and (if inside a repo) `package.json`, `components.json`, `DESIGN.md`, and `AGENTS.md`.
2. Apply the Layer 2 mapping rule cleanly (Pillar-UI → `@pillar/*` + CLI line; daisyUI → semantic classes; other/unknown → raw `[Figma: Component]` + semantic role).

### Step 3: Write the Compact Blueprint
Use the exact template below so engineers and AI coding agents get a consistent, scannable contract on every module.

---

## 4. Standardized Blueprint Template

```markdown
# UI Layout Blueprint: <Nama Modul / Fitur>

- **Target Design System:** `<Nama DS & Preset, mis. Pillar-UI: Enterprise v2.1.0 | daisyUI v5 | MUI v6 | Custom>`
- **Sumber Visual:** `<URL Figma / FigCraft file>` *(opsional preview mata; seluruh struktur konten sudah tertulis di bawah)*
- **Referensi Token Global:** `DESIGN.md` / `AGENTS.md` *(jangan hardcode hex, radius, atau shadow di luar token)*
- **Scope Layar:** `<Jumlah>` layar utama + `<Jumlah>` state/overlay

<!-- Sertakan blok "Komponen & Instalasi" HANYA jika target DS punya registry CLI terverifikasi (mis. Pillar-UI / shadcn). Untuk daisyUI atau DS non-CLI, ganti dengan daftar komponen/class yang dipakai. -->
## Komponen Digunakan

| Komponen Figma | Target Kode / Mapping | Catatan Varian |
| :--- | :--- | :--- |
| `<NamaKomponen1>` | `<@pillar/slug \| class daisyUI \| peran semantik>` | `<variant, size, density>` |

```bash
# Opsional — hanya untuk DS berbasis registry CLI terverifikasi (mis. Pillar-UI)
bunx shadcn@latest add @pillar/<comp-1> @pillar/<comp-2>
```

---

## Screen 01: <Nama Layar> (`<Desktop 1360x860>` / `<Mobile 390x844>`)

- **Link Node:** `<https://figma.com/design/...?...node-id=XX-YY>`
- **Shell:** `<AppLayout preset aktif / Standalone Split-Panel>`

### Struktur Layout Konten (Atas ke Bawah)

1. **Page Header** (`flex justify-between items-center`):
   - Kiri: Judul `"<Teks Judul>"` + Subjudul `"<Teks Subjudul>"`
   - Kanan: `[<Komponen Button · variant, size>]` `"<Label CTA>"`
2. **Summary Row** (`grid 3 kolom desktop / 1 kolom mobile`, `gap 16px`):
   - `[<Komponen KPI/Stat>]`: `"<Label 1>"` | `"<Angka 1>"` | `[<Badge>]` `"<Delta>"`
   - `[<Komponen KPI/Stat>]`: `"<Label 2>"` | `"<Angka 2>"`
   - `[<Komponen KPI/Stat>]`: `"<Label 3>"` | `"<Angka 3>"`
3. **Filter Bar** (`flex wrap`, `gap 8px`):
   - `[<Input search>]` placeholder `"<Placeholder>"` + `[<Select>]` `"<Filter>"` + `[<Button ghost>]` `"Reset"`
4. **Main Content** (`full width`):
   - `[<Komponen Table/CardGrid>]` (`<density/variant>`): Kolom `<Kolom 1 | Kolom 2 | Kolom 3 | Status | Aksi>`
5. **Overlay & Feedback:**
   - Klik baris / CTA → buka `[<Sheet kanan 472px / Dialog terpusat>]` berjudul `"<Judul Overlay>"` (field/isi utama: `...`).
   - Pasca submit sukses → `[<Toast success>]` `"<Pesan Sukses>"` (auto-dismiss 5 detik tanpa `×`).
   - Gagal sistem → `[<Toast error>]` `"<Pesan Error>"` (persisten dengan tombol `×`).

### States & Edge Cases Wajib

| State | Perilaku UI | Copy Final |
| :--- | :--- | :--- |
| **Loading** | Skeleton parity sesuai komponen utama | — |
| **Empty** | `[<EmptyState>]` terpusat di area konten + CTA primer | Judul: `"..."` · CTA: `"..."` |
| **Validation Error** | Highlight field gagal (`aria-invalid`) + helper error | `"..."` |
| **Mobile (`390px`)** | Summary stack 1 kolom, tabel scroll internal / card list, navigasi ke mobile dock | — |

---

## Checklist Verifikasi PR (Engineer Self-Check)

- [ ] Seluruh blok konten pada pohon layout di atas terpasang lengkap (tidak ada summary row, filter bar, atau overlay yang terlewat).
- [ ] Seluruh copy, label tombol, dan pesan error cocok dengan spesifikasi di atas.
- [ ] Verifikasi Light & Dark Mode parity, responsif Mobile `390px`, dan `tabular-nums` pada angka/tabel.
```

---

## 5. Quality Gate Before Finishing

1. **Zero Missing Blocks:** Verify every top-level content region visible on the Gate 4 screenshot (header, KPI/summary row, filters, main table/cards, drawers/dialogs, toasts) appears in the layout tree.
2. **Zero Cross-DS Leakage:** Confirm no `@pillar/*` slugs or `shadcn` CLI commands appear when the target DS is daisyUI, MUI, or another non-shadcn system.
3. **Prompt-Ready Test:** Read the output once as if you are an AI coding agent with **zero access to Figma** — could you reconstruct the exact content layout from this Markdown + `AGENTS.md` alone? If any section is ambiguous (e.g., "tampilkan statistik" without saying 3 columns and exact labels), tighten it immediately.
