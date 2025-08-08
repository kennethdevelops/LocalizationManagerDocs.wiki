The **Localization Setup** tool is a powerful editor window that helps you quickly audit, manage, and assign localization keys to text components across your scene.

Use this tool especially if you're using LocalizationManager on an already existing project — it helps you find every piece of text content and wire them up to your CSV in seconds.


## Opening the Tool

You can find the Localization Setup window under:

```
Tools > KennethDevelops > Localization Manager > Localization Setup
```

![LocalizationSetup Editor Window](https://github.com/kennethdevelops/LocalizationManagerDocs/blob/main/LocalizationSetup_screenshot.png)

---

## Filter Panel

Use filters at the top of the window to narrow down which text elements are displayed:

| Filter | Description |
|--------|-------------|
| **By Object Path** | Filters objects by full hierarchy path, e.g. `Canvas/MainPanel/Title` |
| **By Text**        | Filters by the current text string (e.g. "Play", "Options", etc.) |
| **By Key**         | Filters by the `Localization Key` field inside the `LocalizedText` component |
| **Has LocalizedText** | Filter by whether the object has a `LocalizedText` component: `All`, `Yes`, or `No` |

These filters can be combined freely to narrow your search.

---

## Sorting Options

Sort the list of text objects in various ways using the dropdown:

- Hierarchy Order ✔️
- Name Ascending / Descending
- Key Ascending / Descending
- Text Ascending / Descending

Use this to align your list with your workflow, whether you’re wiring keys or auditing consistency.

---

## Selection & Batch Editing

You can select one or more items in the list using the checkboxes at the left of each item.

### Selection Tools

- `Select All`: Selects all items (based on current filters)
- `Clear Selection`: Deselects everything
- `Refresh List`: Re-runs the scene scan and reapplies filters

### Batch Editing

Once multiple items are selected, you can:
- Edit their **text**
- Edit their **localization key**
- Add or remove the `LocalizedText` component in bulk

This is especially useful for bulk localizing static UI or updating key patterns across your scene.

---

## Editing Entries

Each entry displays:
- **Ping** button – Highlights the GameObject in the hierarchy
- **Text** – The current text shown by the component (editable)
- **Localization Key** – The key used to fetch localized content (editable)
- **Add/Remove LocalizedText** – Adds or removes the component from the GameObject

This enables fast iteration on existing UI without hunting through the Hierarchy.

---

## What Components Are Supported?

The system automatically scans for all text components in the currently open scene:
- `Text` (UnityEngine.UI)
- `TextMeshPro` (TMP)
- `TextMesh` (legacy)
