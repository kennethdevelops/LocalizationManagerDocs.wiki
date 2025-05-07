The **Smart String Tester** is a powerful in-editor tool designed to preview how your smart string localization entries will render in different runtime scenarios — without having to enter Play Mode or run the game. This saves you time when testing dynamic, variable-filled strings for menus, dialogue, and UI.

![Smart String Window](URL)

This window allows you to:

- Write and preview smart strings live using any combination of features (`plural`, `choose`, `gender`, `list`, and placeholders).
- Provide mock argument data in a JSON format to simulate the values your game would send at runtime.
- Instantly preview the formatted output below the inputs.
- Automatically generate the C# code equivalent to use in your game with `LocalizationManager.Get(...)`.

### Format String

In this field, you write any smart string with dynamic placeholders. This supports all features listed in the [Smart Strings page](Smart-Strings.md), including:

```text
Welcome, {playerName}!
You have {count:plural:one new message|{count} new messages}.
Your status: {isOnline:choose(true):Online|Offline}.
Updated {userGender:his|her|their} profile.
Participants: {participants:list:{}|, |, and }.
```

---

### JSON Arguments

Here you provide the mock runtime data. The format must be valid JSON using double-quoted keys and values. This data does **not** directly translate to the code-side API — it's only for preview purposes in the editor.

```json
{
  "playerName": "Alice",
  "count": 2,
  "isOnline": "true",
  "userGender": "F",
  "participants": ["Bob", "Charlie", "Dana"]
}
```

The tool uses a lightweight MiniJSON parser internally, which supports all basic JSON types including:

- Strings
- Numbers
- Booleans
- Arrays

⚠️ **Note:** Nested objects are *not supported* for smart string formatting.

---

### Code Generation Preview

Just below the input fields, you’ll see a live preview of the equivalent C# code that would produce this smart string at runtime. For example:

```csharp
LocalizationManager.Get("your_key", new { playerName = "Alice", count = 2, isOnline = "true", userGender = "F", participants = new List<string> { "Bob", "Charlie", "Dana" } });
```

You can copy it with a single click to help write scripts faster.

---

### Live Feedback

As long as your JSON is valid, the result is **live-updated** automatically. No need to press any button to preview changes — simply edit the inputs, and you'll instantly see the output.

---

### Use Cases

- Quickly test how pluralisation or gender rules display.
- Preview what list formatting looks like for in-game party members, inventory, or dialogue.
- Catch formatting or variable issues before entering Play Mode.
- Share example strings with teammates for QA or localisation testing.

---

### Tips

- If the output isn’t appearing, check for missing commas, mismatched brackets, or improper quotes in your JSON.
- Use this to fine-tune your smart string structure before integrating it into actual gameplay content.
