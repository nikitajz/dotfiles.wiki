## Why Goku?

Karabiner-Elements is powerful but its JSON configuration becomes unwieldy fast. A typical configuration with just 8 rules can easily exceed 1,800 lines of repetitive JSON. Enter **GokuRakuJoudo** (Goku) - a tool that compiles concise EDN format into Karabiner JSON.

**Real example from this configuration:**
- Original JSON: **1,886 lines**
- Goku EDN: **267 lines**
- **Compression: 7x smaller**

## What is EDN?

EDN (Extensible Data Notation) is Clojure's data format - think JSON but more concise and human-friendly. Goku uses EDN to express Karabiner rules with minimal repetition.

## Installation

```bash
# Install Goku
brew install yqrashawn/goku/goku

# Place your config
cp karabiner.edn ~/.config/karabiner.edn

# Generate JSON once
goku

# Or watch for changes (auto-regenerate)
gokuw
```

## Basic Syntax

### Simple Key Mapping

```clojure
;; a → 1
[:a :1]

;; Cmd+a → Cmd+1
[:!Ca :!C1]
```

### Modifiers Reference

**Prefixes:**
- `!` = mandatory
- `#` = optional
- `##` = optional any (allows other modifiers)

**Keys:**
- `C` = left_command | `Q` = right_command
- `T` = left_control | `W` = right_control
- `O` = left_option  | `E` = right_option
- `S` = left_shift   | `R` = right_shift
- `F` = fn
- `P` = caps_lock

**Example:**
```clojure
;; Fn+F1 → F1 (works even with Shift/Cmd pressed)
[:!F##f1 :f1]

;; Hyper (all right modifiers) + F
[:!QWERf ...]

;; Hyper+Escape → Toggle Caps Lock (with optional caps_lock state)
[:!QWER#Pescape :caps_lock]
```

**Important:** When toggling caps lock, use `#P` to make the rule work regardless of current caps lock LED state!

### Application Conditions

Define applications once, reuse everywhere:

```clojure
:applications {
  :ides [
    "^com\\.microsoft\\.VSCode$"
    "^dev\\.zed\\.Zed$"
  ]
}

:main [
  ;; F1 → F1 only in IDEs
  [:f1 :f1 :ides]

  ;; Fn+F1 → F1 except in IDEs
  [:!F##f1 :f1 [:!ides]]
]
```

**Note:** Bundle IDs are regex patterns - escape dots and use anchors (^...$).

### Opening Applications

Use `:oid` (open by bundle identifier) for fast, reliable launching:

```clojure
;; Hyper+F → Finder
[:!QWERf [:oid "com.apple.finder"]]

;; For apps without bundle ID, use shell command
[:!QWERe "open -na 'Google Chrome' --args --new-window 'http://meet.google.com'"]
```

**Why bundle identifiers?** Much faster than `open -a AppName` and more reliable.

**Find bundle ID:**
```bash
osascript -e 'id of app "AppName"'
```

### Simultaneous Keys

```clojure
;; Press j and k together → Escape
[[:j :k] :escape]
```

### Tap-Hold (Dual-Purpose Keys)

```clojure
;; Caps Lock: tap=Escape, hold=Hyper
[:##caps_lock
 {:key :right_shift :modi [:right_command :right_control :right_option]}
 nil
 {:alone :escape}]
```

### Variables for State

```clojure
;; Set variable when key is pressed
[:left_shift
 [:left_shift ["shift_held" 1]]
 nil
 {:afterup [["shift_held" 0]]}]

;; Use variable as condition
[:right_shift
 :caps_lock
 ["shift_held" 1]]  ;; Only when shift_held=1
```

## Complete Example: Our Configuration

```clojure
{
 :profiles {
   :Default-profile {
     :default true
     :sim   50    ;; simultaneous key threshold
     :alone 1000  ;; tap timeout
   }
 }

 :applications {
   :ides [
     "^com\\.microsoft\\.VSCode$"
     "^dev\\.zed\\.Zed$"
     "^com\\.jetbrains\\.pycharm$"
   ]
 }

 :main [
   ;; Fn + F-keys → Standard function keys (except in IDEs)
   {
     :des "Fn + F-keys"
     :rules [
       [:!F##f1 :f1 [:!ides]]
       [:!F##f2 :f2 [:!ides]]
     ]
   }

   ;; Caps Lock → Hyper/Escape
   {
     :des "Hyper key"
     :rules [
       [:##caps_lock
        {:key :right_shift :modi [:right_command :right_control :right_option]}
        nil
        {:alone :escape}]
     ]
   }

   ;; Application launchers
   {
     :des "App launchers"
     :rules [
       [:!QWERf [:oid "com.apple.finder"]]
       [:!QWERw [:oid "com.google.Chrome"]]
       [:!QWERt [:oid "com.googlecode.iterm2"]]
     ]
   }

   ;; Navigation
   {
     :des "Navigation"
     :rules [
       [:!CQWERj :left_arrow]   ;; Hyper+Cmd+J → Left
       [:!CQWERl :right_arrow]  ;; Hyper+Cmd+L → Right
     ]
   }

   ;; Simultaneous keys
   {
     :des "j+k → Escape"
     :rules [
       [[:j :k] :escape]
     ]
   }
 ]
}
```

## Common Patterns

### 1. Optional Modifiers Are Important!

```clojure
;; ❌ WRONG - only works when ONLY Fn is pressed
[:!Ff1 :f1]

;; ✅ CORRECT - works with any other modifiers
[:!F##f1 :f1]
```

**Without `##`:** Fn+Shift+F1 won't work
**With `##`:** Fn+Shift+F1 works (Shift passes through)

### 2. Hyper Key Setup

The hyper key requires all 4 right modifiers. Use map syntax to avoid recursive modifiers:

```clojure
;; ✅ CORRECT
[:##caps_lock
 {:key :right_shift :modi [:right_command :right_control :right_option]}
 nil
 {:alone :escape}]

;; ❌ WRONG - includes right_shift in its own modifiers
[:##caps_lock :!QWERright_shift nil {:alone :escape}]
```

### 3. Variable State Management

```clojure
;; Set variable to 1 on press, 0 on release
[:key
 [:key ["var" 1]]
 nil
 {:afterup [["var" 0]]}]
```

### 4. Negating Conditions

```clojure
;; Apply rule except in IDEs
[:f1 :f1 [:!ides]]
```

## Workflow

### 1. Edit EDN

```bash
vim ~/.config/karabiner.edn
```

### 2. Generate JSON

```bash
# One-time generation
goku

# Watch mode (recommended during development)
gokuw
```

### 3. Test

Changes apply immediately in Karabiner-Elements. No restart needed!

### 4. Debug

```bash
# Dry-run (preview without writing)
goku --dry-run-all > /tmp/preview.json

# Check for syntax errors
joker --lint ~/.config/karabiner.edn
```

## Troubleshooting

### "Can't find profile named X"

Profile name in EDN must match exactly in karabiner.json:

```clojure
:profiles {
  :My-Profile {  ;; Must match your actual profile name
    :default true
  }
}
```

### Generated JSON looks different

Some differences are expected and correct:

**1. Bundle IDs are properly escaped:**
```json
// Original (wrong)
"com.google.Chrome"

// Generated (correct)
"^com\\.google\\.Chrome$"
```

**2. Modifier sequences may use vk_none:**
```json
// Both work identically
"to": [{"key": "space", "modifiers": ["control"]}]
"to": [{"key": "space"}, {"key": "vk_none", "modifiers": ["control"]}]
```

### Goku doesn't see changes

Make sure the EDN is at the correct location:
```bash
ls -la ~/.config/karabiner.edn
```

## Benefits Over Raw JSON

✅ **7x more concise** - Focus on what matters
✅ **DRY principle** - Define applications once, reuse everywhere
✅ **Comments** - Explain complex rules inline
✅ **Better for version control** - Smaller diffs
✅ **Easier to maintain** - Less repetition means fewer bugs
✅ **Proper escaping** - Bundle IDs automatically escaped
✅ **Fast regeneration** - Sub-second compile time

## Real-World Impact

Our configuration went from:
- 1,886 lines of JSON (manually maintained)
- Repetitive application lists in every rule
- Easy to introduce typos and inconsistencies

To:
- 267 lines of EDN (single source of truth)
- Application definitions reused across rules
- Type-safe syntax with validation

**Time to add a new hotkey:**
- JSON: ~15 lines, careful copying/pasting
- EDN: 1 line

## Resources

- [GokuRakuJoudo GitHub](https://github.com/yqrashawn/GokuRakuJoudo)
- [Official Tutorial](https://github.com/yqrashawn/GokuRakuJoudo/blob/master/tutorial.md)
- [Examples Collection](https://github.com/yqrashawn/GokuRakuJoudo/blob/master/examples.org)
- [Karabiner God Mode](https://medium.com/@nikitavoloboev/karabiner-god-mode-7407a5ddc8f6) - Advanced usage
- [Hacking Your Keyboard](https://kau.sh/blog/hacking-your-keyboard/) - Comprehensive guide
- [Nikita's Config](https://github.com/nikitavoloboev/config/blob/main/karabiner/karabiner.edn) - 600 lines EDN → 20,000 lines JSON

## Next Steps

1. **Start simple** - Convert one rule at a time
2. **Use dry-run** - Preview before committing
3. **Version control** - Commit your EDN, not the generated JSON
4. **Iterate fast** - Use `gokuw` for instant feedback
5. **Share patterns** - EDN is readable, share your clever rules!

---

*This guide reflects lessons learned from converting a production Karabiner configuration. The EDN format is now the source of truth, with JSON generated automatically.*
