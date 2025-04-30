# Smart Strings — Advanced Runtime Formatting

Need plural-aware sentences, gendered pronouns or pretty lists without writing extra code?  
**Smart Strings** let you embed mini-rules directly inside your localisation entries.

---

## 1. Feature Cheat-Sheet 🧩

| Modifier | Syntax | Example | Output (EN) |
|----------|--------|---------|-------------|
| **Named placeholder** | `{playerName}` | `Welcome, {playerName}!` | `Welcome, Alice!` |
| **Plural** | `{count:plural:singular|plural}` | `{count:plural:one apple|{count} apples}` | `3 apples` |
| **Conditional (choose)** | `{flag:choose(value):A|B}` | `{isOnline:choose(true):Online|Offline}` | `Online` |
| **Gender pronoun** | `{gender:his|her|their}` | `{userGender:his|her|their} profile` | `her profile` |
| **Natural list** | `{items:list:{}|, |, and }` | `{participants:list:{}|, |, and }` | `Bob, Charlie, and Dana` |

> *All modifiers can be mixed & matched in the same entry.*

---

## 2. Full Example

**CSV entry (`dialog_welcome`)**

```text
Welcome, {playerName}! 
You have {count:plural:one new message|{count} new messages}. 
Your status: {isOnline:choose(true):Online|Offline}. 
Updated {userGender:his|her|their} profile. 
Participants: {participants:list:{}|, |, and }.
```

### Runtime usage

```csharp
// C# anonymous-object syntax – works out-of-the-box
var formatted = LocalizationManager.Get(
    "dialog_welcome",
    new {
        playerName   = "Alice",
        count        = 2,
        isOnline     = "true",
        userGender   = "F",
        participants = new List<string> { "Bob", "Charlie", "Dana" }
    });

// formatted ➜ 
// "Welcome, Alice!
//   You have 2 new messages.
//   Your status: Online.
//   Updated her profile.
//   Participants: Bob, Charlie, and Dana."
```

## 3. Best Practices
