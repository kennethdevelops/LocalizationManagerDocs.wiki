By default, `LocalizationManager` uses an **auto-eviction strategy** to control memory usage, but you can override this for large projects by switching to **Manual Eviction Mode** in the `Localization Config` (Tools > KennethDevelops > Localization Manager > Open Config)

This gives you control over what localized data stays in memory.

### Use Case: Scene-based Localization

If your localization keys are grouped by scene (e.g., `mainmenu_play`, `pause_resume`), you can unload unused keys when scenes unload:

```csharp
// Unload all localized data for the Pause menu group
LocalizationManager.Instance.DisposeGroup("pause");

// Or unload everything at once (e.g., when quitting to main menu)
LocalizationManager.Instance.DisposeAll();
```

This is especially helpful for memory-constrained platforms or mobile games with large CSVs and many languages.


## How to Structure Groups

Each key in your CSV is split into a **Group** and **Entry** using the delimiter (default: `_`).

For example:

| Key | Group | Entry |
|-----|-------|-------|
| `pause_resume` | `pause` | `resume` |
| `titlescreen_start` | `titlescreen` | `start` |

This allows you to logically separate keys per screen, menu, or purpose — which also works perfectly with **manual eviction**.
