The `LocalizedText` component allows you to automatically assign translated text to your UI elements (such as TextMeshPro, Unity UI `Text`, or `TextMesh`) based on the current language.

---

## What it does

- Automatically fetches the localized string for the specified key.
- Reacts to language changes at runtime.
- Supports Unity UI (`Text`), TextMesh Pro (`TMP_Text`), and legacy `TextMesh` components.
- Allows previewing a specific language in the Editor for testing.

![LocalizedText Inspector](https://github.com/kennethdevelops/LocalizationManagerDocs/blob/main/LocalizedText_screenshot.png)

---

## How to use

### Step 1: Add the component

Attach the `LocalizedText` script to any GameObject that has a supported text component (TextMeshPro, Text, or TextMesh).

*[Insert screenshot of Inspector with component added]*

### Step 2: Assign the key

In the inspector, set the `Key` field to match the localization entry defined in your CSV file.

> If left empty, the component will auto-detect the initial text and use that as the key (not recommended for production).

---

## Editor Testing Tools

The `LocalizedText` component includes built-in tools to preview translations directly in the editor:

- **Test Language** (dropdown): Choose a language (from the baked list).
- **Test Button**: Updates the text to show how it looks in the selected language.

---

## Right-to-Left Support

For RTL languages (Arabic, Hebrew, etc.), the component automatically flips the text direction using TextMeshPro's built-in RTL support.

If you're using TMP, make sure the font supports the desired script.