Start localizing your project with just a few simple steps — no configuration or manual setup required!

## Download & Import

Simply purchase **Localization Manager** on the Asset Store and import it into your project by going into Package Manager > My Assets and searching for LocalizationManager, where you can then download and import it.

---

## Create your Sheet

In Microsoft Excel, Google Sheets or similar, make a table with this format:

| key                 | EN         | ES            | FR              |
|---------------------|------------|---------------|-----------------|
| titlescreen_start   | Start Game | Iniciar juego | Démarrer le jeu |
| titlescreen_options | Options    | Opciones      | Options         |
| titlescreen_exit    | Exit       | Salir         | Quitter         |

First column's header is always called "key" in lower case, while the rest of headers are the [language codes](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/Supported-Languages) that you are going to be using in your game. The order of the languages can be any you want, as long as you use the correct codes stated here, so the system correctly correlates your text to the correct locale. By default, there's support for over 60 locales, but you can add even more.

After this, you only need to [export a CSV file](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/How-To-Format-&-Export-a-CSV) to continue with the guide.

For a more detailed guide on how to format and export a CSV file, [click here](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/How-To-Format-&-Export-a-CSV).

## Add Your CSV Files

To import your localization data:

1. Create a folder named `Localization` inside any `Resources` folder.  
   *(e.g. `Assets/Resources/Localization`)*  
2. Drag and drop your `.csv` files into that folder.  
3. The extension will be **automatically renamed to `.csvloc`** by the system.  
4. That’s it, your CSVs are now imported and ready to use!

> ⚠️ If you later move a `.csvloc` file outside a `Localization` folder (within Unity), the extension is automatically reverted back to `.csv`.

---

## Trying it Out?

An example file is included for testing:
```
Assets/Plugins/KennethDevelops/Localization/Resources/Localization/example_data.csvloc
```

Need help exporting your own CSV from Google Sheets or Excel?  
Check out the guide: **[How to Format & Export a CSV](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/How-To-Format-&-Export-a-CSV)**

---

## Display Localized Text

### A) No-code (Designer-friendly)

1. Add a **Text**, **TextMeshPro**, or **TextMesh** component to the GameObject.  
2. Attach a **LocalizedText** component to the same object.  
3. Set the **Key** field to a value present in your CSV.  
4. Done! The component auto-updates with the current language and tracks any runtime changes (when players manually change their language, for example).

![LocalizedText Inspector view](https://github.com/kennethdevelops/LocalizationManagerDocs/blob/main/LocalizedText_screenshot.png)

---

### B) Code-only (One-liner)

Use the `LocalizationManager.Get()` method to retrieve any string:

```csharp
scoreLabel.text = LocalizationManager.Get("ui_score");
```

---

## Changing Language at Runtime

Update the language by assigning `LocalizationManager.CurrentLanguage`:

```csharp
LocalizationManager.CurrentLanguage = Language.ES; // switches to Spanish
```

All active `LocalizedText` components will update immediately.

You can respond to language changes through code using the `OnLanguageUpdate` event:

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


## Next Steps

- Learn about Smart String Formatting → [Smart-Strings](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/Smart-Strings)

- Need help? → [Support](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki#support)