Start localizing your project with very simple and quick steps:

## Download & Import  
Simply purchase **Localization Manager** on the Asset Store and import it into your project.

![ImportPackage]()

---

## Open the Config  
Open **Tools ▸ KennethDevelops ▸ Localization Manager ▸ Open Config** to bring up the `LocalizationConfig` asset inside the Inspector.

![OpenConfig]()

---

## Assign your CSV(s)  
1. In the `LocalizationConfig` asset, drag one or more CSV files into **Localization CSVs**.  
2. *Trying it out?* – An example file ships at  
   `Assets/Plugins/KennethDevelops/Localization/Resources/example_data.csv`.  
3. Need to export a CSV from Google Sheets or Excel?  
   See **[Exporting a CSV](Exporting-CSV.md)**.

![AssignCSV]()

---

## Bake the Data  
Convert the CSV(s) to fast, per-group ScriptableObjects:

| Option | How |
| ------ | --- |
| **A.** Click **Bake Data** at the bottom of the `LocalizationConfig` inspector – one click and done. |
| **B.** Use **Tools ▸ KennethDevelops ▸ Localization Manager ▸ Refresh Data** to re-bake at any time. |

When baking finishes the console prints *“Localization data refreshed.”*

![BakeButton]()

---

## Display Localised Text

### A) No-code (Designer-friendly)  
1. Add a **Text**, **TextMeshPro UGUI**, or legacy **TextMesh** component to the GameObject.  
2. Attach **LocalizedText** to the *same* object.  
3. Enter the **Key** you want displayed (for example `menu_play`).  
4. That’s it – the text updates automatically and reacts to language changes at runtime.

![LocalizedTextInspector]()

### B) Code-only (One-liner)  
```csharp
scoreLabel.text = LocalizationManager.Get("ui_score");
```

## Changing Language at Runtime

Switch languages instantly and every **LocalizedText** updates:

```csharp
LocalizationManager.CurrentLanguage = Language.ES;   // switches to Spanish
```

## Next Steps

- Learn about Smart String Formatting → [Smart-Strings.md](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/Smart-Strings)

- Need help? → [Support](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki#support)