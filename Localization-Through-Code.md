The `LocalizationManager` class allows you to fetch localized strings at runtime via code. This is especially useful for dynamic UI content, dialogue systems, notifications, and more.

---

## How It Works

Use one of the `LocalizationManager.Get()` overloads to retrieve a localized string for the current language (or a specific one, if needed).

---

## Basic Usage

### Get a string without formatting:

```csharp
string title = LocalizationManager.Get("menu_title");
```

This will fetch the value for `menu_title` using the current language.

---

## Get a string with index-based formatting

This method works like `string.Format`:

```csharp
string message = LocalizationManager.Get("inventory_items", 5);
```

> In CSV:
```
Key,EN
inventory_items,"You have {0} items in your inventory."
```

> Output:
```
"You have 5 items in your inventory."
```

---

## Get a string with Smart String support

Use the smart string overload to provide named arguments as an anonymous object or dictionary:

```csharp
string dialog = LocalizationManager.Get("dialogue_welcome", new {
    playerName = "Alice",
    count = 3,
    isOnline = true,
    userGender = "F",
    participants = new[] { "Bob", "Charlie", "Dana" }
});
```

> See the [Smart Strings](#) page for all supported features (plural, gender, conditionals, list, etc).

---

## Get a string in a specific language

You can fetch a translation in a language other than the current one:

```csharp
string inFrench = LocalizationManager.Get("pause_resume", Language.FR);
```

This is useful for previews or comparing translations.

---

## Change the active language

Set the current language like this:

```csharp
LocalizationManager.CurrentLanguage = Language.ES;
```

All `LocalizedText` components in the scene will update automatically.
This will also trigger the OnLanguageUpdate event on LocalizationManager, which is useful to respond to language changes through code, like this:

```csharp
LocalizationManager.OnLanguageUpdate += LanguageUpdateHandler;
```

```csharp
// You can react to changes here (e.g., reload audio, update UI)
private void LanguageUpdateHandler(string langCode)
{
    Debug.Log("Language changed to: " + langCode);
    
    //simply asking for the text with another .Get() will update with the correct language
    scoreLabel.text = LocalizationManager.Get("ui_score");
}
```

---

## Supported Languages

Languages are stored using the custom `Language` enum, which includes:
- All Unity `SystemLanguage` values
- Regional variants like `EN_US`, `ES_MX`, `PT_BR`, etc.

You can view the [full list here](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/Supported-Languages) or in the Language script.

---

## Summary

| Task                        | Code Example                                                       |
|----------------------------|---------------------------------------------------------------------|
| Get basic text             | `LocalizationManager.Get("menu_title");`                           |
| With formatting (index)    | `LocalizationManager.Get("inventory_items", 5);`                   |
| With smart string          | `LocalizationManager.Get("dialogue_welcome", new { playerName = "Alice" });` |
| Get in specific language   | `LocalizationManager.Get("menu_title", Language.DE);`              |
| Change language globally   | `LocalizationManager.CurrentLanguage = Language.FR;`               |
