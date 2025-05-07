Localization Manager comes with support for **over 60 locales**, including **regional variants** where relevant. This ensures that your game can offer tailored experiences to players across different countries and dialects.

All supported languages are listed in the `Language` enum.  
Each value also has a corresponding readable name, provided by the `ToDisplayName()` extension. This is used throughout the editor (such as in dropdowns, CSV summaries) and can be also shown in your game (language selection menu) to clearly show what each language code represents.

---

## Default Supported Languages

Here are the languages and regional variants supported out of the box:

| Language Code | Display Name |
|---------------|--------------|
| `AF` | Afrikaans |
| `AR`, `AR_SA`, `AR_EG` | Arabic (Generic, Saudi Arabia, Egypt) |
| `EU` | Basque |
| `BE` | Belarusian |
| `BG` | Bulgarian |
| `CA` | Catalan |
| `ZH`, `ZH_CN`, `ZH_TW`, `ZH_S`, `ZH_T` | Chinese (Generic, Simplified, Traditional, etc.) |
| `CS`, `SK` | Czech, Slovak |
| `DA`, `NO`, `SV`, `FI`, `IS`, `FO` | Nordic languages (Danish, Norwegian, Swedish, etc.) |
| `NL`, `NL_NL`, `NL_BE` | Dutch (Generic, Netherlands, Belgium) |
| `EN`, `EN_US`, `EN_GB`, `EN_AU`, `EN_CA` | English (Generic, US, UK, Australia, Canada) |
| `ET`, `LV`, `LT` | Estonian, Latvian, Lithuanian |
| `FR`, `FR_FR`, `FR_CA` | French (Generic, France, Canada) |
| `DE`, `DE_DE`, `DE_AT`, `DE_CH` | German (Generic, Germany, Austria, Switzerland) |
| `EL` | Greek |
| `HE` | Hebrew |
| `HU` | Hungarian |
| `ID` | Indonesian |
| `IT` | Italian |
| `JA`, `KO` | Japanese, Korean |
| `PL` | Polish |
| `PT`, `PT_PT`, `PT_BR` | Portuguese (Generic, Portugal, Brazil) |
| `RO` | Romanian |
| `RU` | Russian |
| `UK` | Ukrainian |
| `HR`, `SR`, `SL` | Croatian, Serbian, Slovenian |
| `ES`, `ES_ES`, `ES_419` | Spanish (Generic, Spain, Latin America) |
| `TH` | Thai |
| `TR` | Turkish |
| `VI` | Vietnamese |
| `HI` | Hindi |

⚠️ **Note:** The enum also includes `Unknown` as a fallback/default option if no match is found.

---

## 🔧 Adding Custom Languages

Need to add a dialect or rare locale not included by default?  
No problem!

### Steps to Extend:

1. Open the `Language` enum and add a new entry:
```csharp
MY_CUSTOM_LANG = 999,
```

2. Add a matching case to the `ToDisplayName()` extension:
```csharp
Language.MY_CUSTOM_LANG => "(MY_CUSTOM_LANG) My Custom Language",
```

That’s it! The new language will now appear in dropdowns and UI tools automatically.

---

## Displaying Language Names in Menus

You can use `ToDisplayName()` to show the language in your game's Settings menu:

```csharp
Language current = LocalizationManager.CurrentLanguage;
string label = current.ToDisplayName(); // e.g. "(EN_US) English – United States"
```

---

## CSV Support

Your CSV files can include any of these language codes in the headers (e.g., `EN`, `FR_FR`, `ES_419`).  
The localization system will automatically match these codes and load the correct text for each language.

---

## Best Practice

We recommend always specifying regional variants where possible (e.g., `EN_US`, `ES_ES`) to ensure accuracy and support for country-specific phrasing, spelling, and grammar.

---

With this flexible system, you're ready to localize your game for players around the world!
