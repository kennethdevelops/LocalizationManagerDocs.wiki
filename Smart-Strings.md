Need plural-aware sentences, gendered pronouns or pretty lists without writing extra code?  
**Smart Strings** let you embed mini-rules directly inside your localisation entries.

| Modifier | Syntax | Example | Output (EN) |
|----------|--------|---------|-------------|
| **Named placeholder** | `{playerName}` | `Welcome, {playerName}!` | `Welcome, Alice!` |
| **Plural** | `{count:plural:singular\|plural}` | `{count:plural:one apple\|{count} apples}` | `3 apples` |
| **Conditional (choose)** | `{flag:choose(value):A\|B}` | `{isOnline:choose(true):Online\|Offline}` | `Online` |
| **Gender pronoun** | `{gender:his\|her\|their}` | `{userGender:his\|her\|their} profile` | `her profile` |
| **Natural list** | `{items:list:{}\|, \|, and }` | `{participants:list:{}\|, \|, and }` | `Bob, Charlie, and Dana` |

> *All modifiers can be mixed & matched in the same entry.*

---

## Value Placeholder

**Inserts a named value into your text.**
Perfect for player names, scores, item names, etc.

| CSV Value | Code | Output |
|-----------|------|--------|
|`"Welcome, {playerName}!"`|`LocalizationManager.Get("menu_welcome", new { playerName = "Alice" });`|`Welcome, Alice!`|
|`"You picked up a {itemName}."`|`LocalizationManager.Get("game_pickup", new { itemName = "Mystic Scroll" });`|`You picked up a Mystic Scroll.`|

---

## Pluralisation

**Chooses singular or plural form depending on a number.**  
Works with numbers like `1`, `0`, `5`, etc.

| CSV Value | Code | Output |
|-----------|------|--------|
|`"{coins:plural:one coin\|{coins} coins} collected!"`|`LocalizationManager.Get("ui_coins", new { coins = 1 });`|`one coin collected!`|
|`"{coins:plural:one coin\|{coins} coins} collected!"`|`LocalizationManager.Get("ui_coins", new { coins = 5 });`|`5 coins collected!`|
|`"{potions:plural:You have one potion left\|You have {potions} potions left}"`|`LocalizationManager.Get("ui_potions", new { potions = 0 });`|`You have 0 potions left`|

*Use `{prop}` inside either branch to include the actual number.*

---

## Conditional (choose)

**Displays different messages depending on a condition.**  
Great for on/off states, toggles, or status indicators.

| CSV Value | Code | Output |
|-----------|------|--------|
|`"Sound: {isMuted:choose(true):Muted\|On}"`|`LocalizationManager.Get("settings_sound", new { isMuted = "true" });`|`Sound: Muted`|
|`"Sound: {isMuted:choose(true):Muted\|On}"`|`LocalizationManager.Get("settings_sound", new { isMuted = "false" });`|`Sound: On`|
|`"Controller connected: {isConnected:choose(true):Yes\|No}"`|`LocalizationManager.Get("ui_controller", new { isConnected = "false" });`|`Controller connected: No`|

*Matches case-insensitively. Comparison is always string-based.*

---

## Gender Pronouns

**Selects the correct gendered pronoun.**  
Supports `"M"`, `"F"`, or anything else as neutral (`"they"` form).

| CSV Value | Code | Output |
|-----------|------|--------|
|`"{name} changed {gender:his\|her\|their} outfit."`|`LocalizationManager.Get("npc_outfit", new { name = "Lena", gender = "F" });`|`Lena changed her outfit.`|
|`"{name} changed {gender:his\|her\|their} outfit."`|`LocalizationManager.Get("npc_outfit", new { name = "Alex", gender = "M" });`|`Alex changed his outfit.`|
|`"{name} changed {gender:his\|her\|their} outfit."`|`LocalizationManager.Get("npc_outfit", new { name = "Sky", gender = "X" });`|`Sky changed their outfit.`|

*You must provide `gender = "M"`, `"F"` to select masculine/feminine or `"X"` for others. It also works with only `M/F`*

---

## Natural Lists

**Prints a nicely formatted list of items with commas and "and".**  
Perfect for UI menus, participants, rewards, etc.

| CSV Value | Code | Output |
|-----------|------|--------|
|`"Party: {members:list:{}\|, \|, and }"`|`LocalizationManager.Get("ui_party", new { members = new[]{"Ayla", "Kiro", "Tara"} });`|`Party: Ayla, Kiro, and Tara`|
|`"Rewards: {items:list:<b>{0}</b>\|, \| and }"`|`LocalizationManager.Get("ui_rewards", new { items = new[]{"Sword", "Shield"} });`|`Rewards: <b>Sword</b> and <b>Shield</b>`|
|`"Friends online: {friends:list:{}\|, \|, and }"`|`LocalizationManager.Get("ui_friends", new { friends = new[]{"Ken"} });`|`Friends online: Ken`|

*Format string inside list can be anything – `{}` or even HTML like `<b>{0}</b>`.  
Zero-length lists return empty string.*

---

## Combined Usage Example

**All features can be combined freely in a single entry.**

| CSV Value | Code | Output |
|-----------|------|--------|
|```"Welcome, {playerName}!\nYou have {count:plural:one quest\|{count} quests} pending.\nStatus: {isOnline:choose(true):Online\|Offline}\n{gender:his\|her\|their} companions: {companions:list:{}\|, \|, and }"```|```LocalizationManager.Get("dialog_status", new { playerName = "Sora", count = 2, isOnline = "true", gender = "F", companions = new[]{"Eli", "Nova"} })```|```Welcome, Sora!\nYou have 2 quests pending.\nStatus: Online\nher companions: Eli and Nova```|