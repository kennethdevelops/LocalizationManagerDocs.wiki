This page explains how to structure and export your CSV files for use with the localization system. The CSVs serve as the backbone for all localised text in your game.

---

## CSV Structure

Your CSV must follow a specific structure to be parsed correctly.

### Required Format

The **first row** is the header. The first column is always `key`, followed by one column per language code:
  
| key                 | EN         | ES            | FR              |
|---------------------|------------|---------------|-----------------|
| titlescreen_start   | Start Game | Iniciar juego | Démarrer le jeu |
| titlescreen_options | Options    | Opciones      | Options         |
| titlescreen_exit    | Exit       | Salir         | Quitter         |

You can learn supported languages and languages codes by default here: [Supported Languages](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/Supported-Languages)

Each subsequent row represents a single translation entry.

### Key Column

- Keys represent identifiers for your game text.
- We recommend grouping using a delimiter (e.g. `_`) for organisation:
  ```
  menu_title
  pause_resume
  dialogue_intro_welcome
  ```

- The delimiter you use (by default `_`) will determine grouping during CSV baking. You can change this on the Config.

---

## Best Practices

- Avoid trailing spaces after keys or values.
- Make keys **lowercase** and descriptive (e.g. `inventory_use_button`).
- Maintain consistent columns across all rows.
- Place longer/multiline texts at the end for better readability.

---

## Exporting CSVs

You can create your CSVs using Google Sheets, Microsoft Excel, LibreOffice, or any spreadsheet tool.

---

## Google Sheets

1. Create your spreadsheet with the required structure.
2. Go to **File → Download → Comma Separated Values (.csv)**.
3. Save it in your project Localization folder (In the Assets folder, inside any Resources folder, you need to create a folder called "Localization"). You can learn more in [the Getting Started Guide](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/Getting-Started)


---

## Microsoft Excel

1. Structure your sheet the same way.
2. Go to **File → Save As → CSV (Comma delimited) (.csv)**.
3. Save it in your project Localization folder (In the Assets folder, inside any Resources folder, you need to create a folder called "Localization"). You can learn more in [the Getting Started Guide](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/Getting-Started)


---

## LibreOffice / OpenOffice

1. After creating your table, go to **File → Save As**.
2. Select **Text CSV (.csv)** as the format.
3. Ensure UTF-8 encoding is selected.
4. Save it in your project Localization folder (In the Assets folder, inside any Resources folder, you need to create a folder called "Localization"). You can learn more in [the Getting Started Guide](https://github.com/kennethdevelops/LocalizationManagerDocs/wiki/Getting-Started)


---

## Using the Example CSV

This package includes an example CSV for you to try out quickly:
```
Assets/Plugins/KennethDevelops/Localization/Resources/example_data.csv
```

- It includes 100+ entries across several UI groups (pause, title, dialogue).
- It supports multiple languages: English, Spanish, Japanese, French, and German.
- You can open and inspect it to learn the structure or extend it for your own needs.

---

## Next Steps

Once your CSV is ready:
- Open the config:  
  `Tools → KennethDevelops → Localization Manager → Open Config`
- Add your CSV file to the `LocalizationConfig` asset.
- Then **bake the data** from the Config or top menu.
