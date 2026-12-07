# SaltWare UI

A modern, animated, mobile-friendly Roblox UI library. Build a full script hub with tabs, sections, toggles, sliders, dropdowns, keybinds and more in a few lines of Lua.

**Repository:** [github.com/rayware/SaltWare](https://github.com/rayware/SaltWare)
**Discord:** [discord.gg/BancKBFFNR](https://discord.gg/BancKBFFNR)

---

## Features

- Loading screen, smooth animations, toast notifications
- 3 themes (**Dark**, **Midnight**, **Light**) + any accent color
- Desktop: draggable, resizable, minimizable window with a search bar
- Mobile: floating launcher button + bottom tab bar
- Built-in, protected **Settings** tab (theme, accent, UI scale, window size, animation speed, toggle key, reset)
- Components: Button, Button Row, Toggle, Slider, Dropdown, Keybind, Input, Color Selector, Label, Paragraph, Divider, Custom container
- Icon system (built-in icons, asset IDs, custom vector icons)
- **Configs:** save / load / delete / autoload every toggle, slider, dropdown, keybind, input and color, plus copy & paste sharing
- UI settings (theme, accent, scale, size, ...) are remembered automatically when the executor supports files
- Every `Create*` method has an `Add*` alias
- Callbacks are wrapped in `pcall`, so an error in your code will not break the UI

---

## Table of Contents

- [Quick Start](#quick-start)
- [Loading the Library](#loading-the-library)
- [Window](#window)
  - [CreateWindow options](#createwindow-options)
  - [Window methods](#window-methods)
- [Tabs](#tabs)
  - [Banner](#banner)
- [Sections](#sections)
- [Components](#components)
  - [Button](#button)
  - [Button Row](#button-row)
  - [Toggle](#toggle)
  - [Slider](#slider)
  - [Dropdown](#dropdown)
  - [Keybind](#keybind)
  - [Input](#input)
  - [Color Selector](#color-selector)
  - [Label](#label)
  - [Paragraph](#paragraph)
  - [Divider](#divider)
  - [Custom container](#custom-container)
- [Common component API](#common-component-api)
- [Notifications](#notifications)
- [Icons](#icons)
- [Themes and Accent](#themes-and-accent)
- [Configs](#configs)
- [Saving UI Settings (Storage)](#saving-ui-settings-storage)
- [Built-in Interface](#built-in-interface)
- [Full Example](#full-example)
- [Tips and Best Practices](#tips-and-best-practices)
- [Troubleshooting](#troubleshooting)

---

## Quick Start

```lua
local SaltWare = loadstring(game:HttpGet("https://raw.githubusercontent.com/rayware/SaltWare/refs/heads/main/ui"))()

local Window = SaltWare:CreateWindow({
    Name = "My Hub",
    Version = "1.0",
    Footer = "made by me",
    Theme = "Dark",
    AccentColor = Color3.fromRGB(80, 145, 245),
    ToggleKey = Enum.KeyCode.RightShift,
})

local Tab = Window:CreateTab({ Name = "Main", Icon = "home", Description = "Main page" })
local Section = Tab:CreateSection("Features", "rocket")

Section:CreateToggle({
    Name = "Example Toggle",
    Default = false,
    Callback = function(value)
        print("Toggle is now", value)
    end,
})
```

That is all you need. The window opens by itself after the loading screen finishes. You do **not** have to call `Window:Open()`.

---

## Loading the Library

```lua
local SaltWare = loadstring(game:HttpGet("https://raw.githubusercontent.com/rayware/SaltWare/refs/heads/main/ui"))()
```

`SaltWare` is the library object. Its main method is `SaltWare:CreateWindow(config)`.

Running `CreateWindow` again removes the previous SaltWare window, so re-executing your script will not stack multiple UIs.

---

## Window

### CreateWindow options

```lua
local Window = SaltWare:CreateWindow({
    Name = "My Hub",
    Version = "2.0",
    Footer = "made by me",
    Logo = "rbxassetid://123",
    Theme = "Dark",
    AccentColor = Color3.fromRGB(220, 55, 65),
    ToggleKey = Enum.KeyCode.RightShift,
    Size = Vector2.new(640, 410),
    Demo = false,
})
```

| Option            | Type                  | Default                  | Description                                                                 |
|-------------------|-----------------------|--------------------------|-----------------------------------------------------------------------------|
| `Name`            | `string`              | `"SaltWare"`             | Window title (alias: `Title`).                                              |
| `Version`         | `string`              | library version          | Shown under the title as `v2.0`. A leading `v` is removed automatically.    |
| `Footer`          | `string`              | `"made by rayware🤍"`    | Text at the bottom of the sidebar.                                          |
| `Logo`            | `string` or `number`  | library logo             | `"rbxassetid://123"` or just `123`.                                         |
| `Theme`           | `string`              | `"Dark"`                 | `"Dark"`, `"Midnight"` or `"Light"`.                                        |
| `AccentColor`     | `Color3`              | `220, 55, 65` (red)      | Main highlight color.                                                       |
| `ToggleKey`       | `Enum.KeyCode`        | `RightShift`             | Key that opens / closes the window (PC).                                    |
| `Size`            | `Vector2`             | `640 x 410`              | Window size. Clamped between `480 x 320` and `1000 x 680`.                  |
| `Demo`            | `boolean`             | `false`                  | `true` adds a **Demo** tab that shows every component (callbacks only print). |
| `Discord`         | `string`              | library Discord          | Link shown in the Settings tab (About).                                     |
| `Storage`         | `table` / `false`     | automatic files          | `{ Load = fn, Save = fn }` to persist UI settings yourself, or `false` to disable saving. See [Storage](#saving-ui-settings-storage). |
| `ConfigFolder`    | `string`              | window `Name`            | Folder name used under `SaltWare/` for settings and configs. |
| `ConfigStorage`   | `table`               | automatic files          | `{ List, Read, Write, Delete }` to store configs yourself. See [Configs](#configs). |
| `LoadingTitle`    | `string`              | window `Name`            | Title on the loading screen.                                                |
| `LoadingSubtitle` | `string`              | `"Initializing interface..."` | Subtitle on the loading screen.                                        |
| `StartupNotice`   | `boolean`             | `true`                   | Set to `false` to hide the "Press RightShift to toggle" toast.              |

> Settings the player changed (saved automatically) take priority over `Theme`, `AccentColor`, `ToggleKey` and `Size`.

### Window methods

| Method                          | Description                                                                 |
|---------------------------------|-----------------------------------------------------------------------------|
| `Window:CreateTab({...})`       | Creates a tab. Alias: `AddTab`.                                             |
| `Window:Notify({...})`          | Shows a toast. See [Notifications](#notifications).                         |
| `Window:Open()`                 | Opens the window.                                                           |
| `Window:Close()`                | Closes the window.                                                          |
| `Window:Toggle()`               | Opens if closed, closes if open.                                            |
| `Window:SetName("text")`        | Changes the title (alias: `SetTitle`).                                      |
| `Window:SetVersion("3.0")`      | Changes the version text.                                                   |
| `Window:SetFooter("text")`      | Changes the sidebar footer.                                                 |
| `Window:SetLogo(123456)`        | Changes the logo (asset ID or `"rbxassetid://..."`).                        |
| `Window:SetTheme("Midnight")`   | Switches theme. Returns `true` on success.                                  |
| `Window:SetAccent(Color3)`      | Changes the accent color live.                                              |
| `Window:SetScale(1.1)`          | UI scale. Snaps to `0.7, 0.8 ... 1.4` (steps of 0.1).                       |
| `Window:SetSize(700, 450)`      | Window size (also accepts a `Vector2`).                                     |
| `Window:GetSize()`              | Returns the current size as `Vector2`.                                      |
| `Window:SetToggleKey(KeyCode)`  | Changes the open / close key.                                               |
| `Window:ShowDemo()`             | Adds the Demo tab.                                                          |
| `Window:RemoveDemo()`           | Removes the Demo tab.                                                       |
| `Window:SaveConfig(name)`       | Saves the current values as a config. Returns `true` or `false, error`.     |
| `Window:LoadConfig(name)`       | Loads a config. Returns `true, appliedCount` or `false, error`.             |
| `Window:DeleteConfig(name)`     | Deletes a config.                                                           |
| `Window:ListConfigs()`          | Returns a list of saved config names.                                       |
| `Window:SetAutoload(name)`      | Config that loads on start. `nil` clears it.                                |
| `Window:GetAutoload()`          | Returns the autoload config name or `nil`.                                  |
| `Window:LoadAutoload()`         | Applies the autoload config now (use it if your script builds the UI late). |
| `Window:ExportConfig()`         | Returns the current values as a JSON string.                                |
| `Window:ImportConfig(json)`     | Applies a JSON string made by `ExportConfig`.                               |
| `Window:GetConfigData()`        | Returns the current values as a table.                                      |
| `Window:Destroy()`              | Removes the whole UI and disconnects everything.                            |

Everything can be changed at runtime, not only at creation.

---

## Tabs

Tabs appear in the sidebar on PC and in the bottom bar on mobile.

```lua
local Tab = Window:CreateTab({
    Name = "Player",
    Icon = "profile",
    Description = "Player tweaks",
})
```

| Option          | Type                 | Description                                                      |
|-----------------|----------------------|------------------------------------------------------------------|
| `Name`          | `string`             | Tab name.                                                        |
| `Icon`          | `string` / `number`  | Icon name or asset ID. See [Icons](#icons).                      |
| `Description`   | `string`             | Small text shown under the page title.                           |
| `Order`         | `number`             | Sort order. Defaults to creation order.                          |
| `NoAutoSelect`  | `boolean`            | Do not auto-select this tab even if it is the first one.        |

The first tab you create is selected automatically.

**Tab methods**

| Method                      | Description                                    |
|-----------------------------|------------------------------------------------|
| `Tab:CreateSection(...)`    | Adds a section (card). Alias: `AddSection`.    |
| `Tab:CreateBanner({...})`   | Adds a banner card. Alias: `AddBanner`.        |
| `Tab:Select()`              | Switches to this tab.                          |
| `Tab:SetName("x")`          | Renames the tab.                               |
| `Tab:SetDescription("x")`   | Changes the description.                       |
| `Tab:SetIcon("eye")`        | Changes the icon.                              |
| `Tab:Destroy()`             | Removes the tab. (The built-in Settings tab cannot be removed.) |

### Banner

A decorative card with your logo, a title and a subtitle.

```lua
Tab:CreateBanner({
    Title = "My Hub",
    Subtitle = "Modern. Fast. Minimal.",
    Logo = "rbxassetid://123",
    Badge = "v1.0",
    Height = 88,
})
```

| Option     | Type                | Default                    | Description                              |
|------------|---------------------|----------------------------|------------------------------------------|
| `Title`    | `string`            | window name                | Big title.                               |
| `Subtitle` | `string`            | `"Modern. Fast. Minimal."` | Small text.                              |
| `Logo`     | `string` / `number` | window logo                | Image.                                   |
| `Badge`    | `string` / `false`  | `"v<version>"`             | Small pill in the corner. `false` hides it. |
| `Height`   | `number`            | `88`                       | Card height in pixels.                   |

Banners are hidden while the user is searching.

---

## Sections

A section is a card that groups components. Two syntaxes work:

```lua
local Section = Tab:CreateSection("Movement", "rocket")      -- title, icon
local Section = Tab:CreateSection({ Name = "Movement", Icon = "rocket" })
```

The icon is optional.

| Method                       | Description                              |
|------------------------------|------------------------------------------|
| `Section:SetTitle("x")`      | Changes the section title.               |
| `Section:Destroy()`          | Removes the section and its components.  |

---

## Components

All components are created on a **section**. Every `Create*` method has an `Add*` alias (`AddToggle`, `AddSlider`, ...).

> **Important:** `Default` values do **not** fire the callback when the component is created. If you need the initial state applied, apply it yourself.
>
> **Configs:** Toggle, Slider, Dropdown, Keybind, Input and Color Selector accept two extra options: `Flag = "id"` (stable config key) and `Save = false` (exclude from configs). See [Configs](#configs).

### Button

```lua
Section:CreateButton({
    Name = "Do something",
    Description = "Optional small text",
    Icon = "rocket",
    Callback = function()
        print("Clicked")
    end,
})
```

| Option        | Type       | Description                                  |
|---------------|------------|----------------------------------------------|
| `Name`        | `string`   | Button label.                                |
| `Description` | `string`   | Optional text under the label.               |
| `Icon`        | `string`   | Optional icon (see [Icons](#icons)).         |
| `Callback`    | `function` | Called with no arguments on click.           |

### Button Row

Several equal-width buttons in one row. Takes a **list** of button configs (same options as Button).

```lua
Section:CreateButtonRow({
    { Name = "Notify", Icon = "other", Callback = function() Window:Notify({ Content = "Hi!" }) end },
    { Name = "Print",  Icon = "eye",   Callback = function() print("Row button") end },
})
```

### Toggle

```lua
local Toggle = Section:CreateToggle({
    Name = "Speed",
    Description = "Optional small text",
    Default = false,
    Callback = function(value)   -- boolean
        print("Speed:", value)
    end,
})

Toggle:Set(true)          -- change state (fires the callback)
Toggle:Set(true, true)    -- change state silently (no callback)
print(Toggle:Get())       -- true
```

| Option        | Type       | Description                                 |
|---------------|------------|---------------------------------------------|
| `Name`        | `string`   | Label.                                      |
| `Description` | `string`   | Optional text under the label.              |
| `Default`     | `boolean`  | Initial state (default `false`).            |
| `Callback`    | `function` | Called with the new `boolean`.              |

### Slider

```lua
local Slider = Section:CreateSlider({
    Name = "WalkSpeed",
    Min = 16,
    Max = 200,
    Default = 16,
    Step = 1,
    Suffix = " studs",
    Callback = function(value)   -- number
        print("Value:", value)
    end,
})

Slider:Set(100)           -- fires the callback
Slider:Set(100, true)     -- silent
print(Slider:Get())
```

| Option     | Type       | Default | Description                                  |
|------------|------------|---------|----------------------------------------------|
| `Name`     | `string`   | -       | Label.                                       |
| `Min`      | `number`   | `0`     | Minimum value.                               |
| `Max`      | `number`   | `100`   | Maximum value.                               |
| `Default`  | `number`   | `Min`   | Starting value.                              |
| `Step`     | `number`   | `1`     | Increment (e.g. `0.1` for decimals).         |
| `Suffix`   | `string`   | `""`    | Text added after the value (e.g. `"%"`).     |
| `Callback` | `function` | -       | Called with the new `number` while dragging. |

### Dropdown

```lua
local Dropdown = Section:CreateDropdown({
    Name = "Mode",
    Options = { "Easy", "Normal", "Hard" },
    Default = "Normal",
    Callback = function(selected)
        print("Selected:", selected)
    end,
})

Dropdown:Set("Hard")                                  -- must be one of the options
Dropdown:SetOptions({ "A", "B", "C" }, "B")           -- replace options (+ optional new default)
print(Dropdown:Get())
```

| Option     | Type       | Description                                         |
|------------|------------|-----------------------------------------------------|
| `Name`     | `string`   | Label.                                              |
| `Options`  | `table`    | List of values (strings recommended).               |
| `Default`  | any        | Initially selected option (defaults to the first).  |
| `Callback` | `function` | Called with the selected option.                    |

### Keybind

```lua
local Keybind = Section:CreateKeybind({
    Name = "Fly key",
    Description = "Press to toggle fly",
    Default = Enum.KeyCode.F,
    Callback = function(key)         -- fires when the key is pressed
        print("Pressed", key.Name)
    end,
    OnChange = function(newKey)      -- fires when the user rebinds it
        print("Rebound to", newKey.Name)
    end,
})

Keybind:Set(Enum.KeyCode.G)
print(Keybind:Get())
```

The user clicks the button, presses a key to bind it, or **Escape** to cancel. Keybinds do not fire while the user is typing in a text box or while a key is being rebound.

### Input

```lua
local Input = Section:CreateInput({
    Name = "Player name",
    Placeholder = "Enter text...",
    Default = "",
    Callback = function(text, enterPressed)
        print(text, enterPressed)
    end,
})

Input:Set("hello")
print(Input:Get())
-- Input.TextBox is the raw TextBox instance
```

The callback fires when the text box loses focus.

### Color Selector

A row of preset color swatches. `Colors` is a list of `Color3` values or `{ Name = ..., Color = Color3 }` tables (both work).

```lua
local Colors = Section:CreateColorSelector({
    Name = "ESP color",
    Colors = {
        { Name = "Red",  Color = Color3.fromRGB(220, 55, 65) },
        { Name = "Blue", Color = Color3.fromRGB(80, 145, 245) },
        { Name = "Green", Color = Color3.fromRGB(75, 190, 130) },
    },
    Default = Color3.fromRGB(80, 145, 245),
    Callback = function(color)
        print(color)
    end,
})

Colors:Set(Color3.fromRGB(220, 55, 65))
print(Colors:Get())
```

### Label

```lua
local Label = Section:CreateLabel("Some info text")
Label:Set("Updated text")
print(Label:Get())
```

### Paragraph

```lua
local Paragraph = Section:CreateParagraph({
    Title = "Information",
    Content = "A longer block of text that wraps automatically.",
})

Paragraph:Set("New title", "New content")   -- pass nil to keep a value
```

### Divider

```lua
Section:CreateDivider()
```

### Custom container

Returns an empty `Frame` of the given height inside the section so you can add your own instances.

```lua
local frame = Section:CreateCustom(60)

local label = Instance.new("TextLabel")
label.Size = UDim2.fromScale(1, 1)
label.BackgroundTransparency = 1
label.Text = "Your own UI here"
label.TextColor3 = Color3.new(1, 1, 1)
label.Parent = frame
```

---

## Common component API

Every component returns an object. These members exist on all of them:

| Member               | Description                                   |
|----------------------|-----------------------------------------------|
| `obj.Instance`       | The root Roblox instance of the component.    |
| `obj:Destroy()`      | Removes the component.                        |

Additional methods per component:

| Component        | Methods                                                              |
|------------------|----------------------------------------------------------------------|
| Button           | `SetName`, `SetDescription`                                          |
| Toggle           | `Set(value, silent)`, `Get`, `SetName`, `SetDescription`             |
| Slider           | `Set(value, silent)`, `Get`, `SetName`                               |
| Dropdown         | `Set(option, silent)`, `Get`, `SetName`, `SetOptions(options, default)` |
| Keybind          | `Set(key, silent)`, `Get`, `SetName`, `SetDescription`               |
| Input            | `Set(text)`, `Get`, `SetName`, `.TextBox`                            |
| Color Selector   | `Set(color, silent)`, `Get`                                          |
| Label            | `Set(text)`, `Get`                                                   |
| Paragraph        | `Set(title, content)`                                                |

Passing `true` as the second argument to `Set` updates the component **without** calling its callback.

---

## Notifications

```lua
Window:Notify({
    Title = "My Hub",
    Content = "Something happened!",
    Duration = 4,
})

Window:Notify("Short form: just a string")
```

| Option     | Type     | Default       | Description                  |
|------------|----------|---------------|------------------------------|
| `Title`    | `string` | window name   | Toast title.                 |
| `Content`  | `string` | `""`          | Toast text (2 lines max).    |
| `Duration` | `number` | `3`           | Seconds on screen.           |

---

## Icons

Use an icon anywhere an `Icon` / icon argument is accepted (tabs, sections, buttons).

**Built-in image icons** (white in Dark / Midnight, black in Light):

`home` · `profile` (or `user`) · `settings` · `other` (or `dots`, `more`) · `eye` · `rocket`

**Built-in vector icons:**

`info` · `grid` · `menu` · `close` · `minimize` · `chevron` · `bolt` · `star` · `search`

**Any Roblox image:**

```lua
Icon = "rbxassetid://123456"
Icon = 123456
```

Icons are tinted with the theme / accent color, so use simple single-color images with a transparent background.

### Registering your own icons

Call `RegisterIcon` **before** creating the tabs or sections that use it.

```lua
-- 1) From an asset ID
SaltWare:RegisterIcon("myicon", 123456789)

-- 2) From a builder function (drawn on an 18x18 canvas)
SaltWare:RegisterIcon("plus", function(canvas, Kit)
    return {
        Kit.Bar(canvas, 9, 9, 12, 1.8, 0),    -- horizontal bar
        Kit.Bar(canvas, 9, 9, 12, 1.8, 90),   -- vertical bar
    }
end)

local Tab = Window:CreateTab({ Name = "Custom", Icon = "plus" })
```

Helpers inside the builder (`Kit`):

| Helper                                          | Description                                                         |
|-------------------------------------------------|---------------------------------------------------------------------|
| `Kit.Bar(parent, cx, cy, length, thick, rot)`   | A rounded line centered at `cx, cy`, rotated by `rot` degrees.      |
| `Kit.Ring(parent, x, y, w, h, thick, radius)`   | An outlined box / circle (`x, y, w, h` = outer bounds).             |

The builder must return a list of the parts it created.

---

## Themes and Accent

Themes: `"Dark"`, `"Midnight"`, `"Light"`.

```lua
Window:SetTheme("Midnight")
Window:SetAccent(Color3.fromRGB(150, 105, 240))
```

Players can also change theme and accent in the built-in **Settings** tab. Theme tables are frozen, so scripts cannot overwrite them.

Accent presets used by the Settings tab: Red, Orange, Green, Teal, Blue, Purple, Pink, White.

---

## Configs

Configs save the **state of your script**: every Toggle, Slider, Dropdown, Keybind, Input and Color Selector. Players manage them in the built-in **Settings > Configs** section:

- **Save** (type a name, or overwrite the selected config), **Load**, **Delete**
- **Set autoload / Clear autoload**: the chosen config is applied automatically right after the loading screen, so enabled features turn on by themselves
- **Copy current config** and **Paste config**: share a config as text or keep a backup

Loading a config runs your callbacks, so features really turn on / off, not just the visuals.

**You do not need to change your script.** Components are saved automatically under a key made of `Tab / Section / Name`.

```lua
-- saved as "Player/Movement/WalkSpeed"
Section:CreateSlider({ Name = "WalkSpeed", Min = 16, Max = 200, Default = 16, Callback = function(v) end })
```

Two optional settings per component:

```lua
Section:CreateToggle({
    Name = "Speed",
    Flag = "speed",    -- stable key: renaming the tab / section / label will not break old configs
    Save = false,      -- (optional) never include this component in configs
    Callback = function(v) end,
})
```

> If two components end up with the same key, the second gets `#2`, the third `#3`, and so on. Use `Flag` when you have repeated names.

**Where are the files?** In your executor's workspace folder:

```
SaltWare/<WindowName>/settings.json        -- UI settings (theme, accent, ...)
SaltWare/<WindowName>/configs/<name>.json  -- configs
```

Different scripts made with SaltWare keep their data in separate folders (based on the window `Name`, or `ConfigFolder` if you set it). If the executor has no file functions, configs only live until the player leaves the game; the **Copy / Paste** buttons still work for backups. Clearing the workspace folder deletes saved configs, so tell your users to copy important ones.

Use configs from code:

```lua
Window:SaveConfig("legit")
Window:LoadConfig("legit")
print(table.concat(Window:ListConfigs(), ", "))
Window:SetAutoload("legit")   -- applied automatically on the next start
Window:DeleteConfig("old")

local json = Window:ExportConfig()   -- string you can share
Window:ImportConfig(json)
```

Config names may contain letters, numbers, spaces, `-` and `_` (max 40 characters).

If your script builds components late (for example after a long `task.wait`), call `Window:LoadAutoload()` yourself once everything exists.

**Custom storage** (for example your own server): pass `ConfigStorage` to `CreateWindow`:

```lua
ConfigStorage = {
    List   = function() return { "name1", "name2" } end,   -- list of names
    Read   = function(name) return tableOrError end,        -- return the decoded table
    Write  = function(name, data) end,                      -- data is a plain table
    Delete = function(name) end,
}
```

---

## Saving UI Settings (Storage)

Theme, accent color, UI scale, window size, animation speed, reduce motion, toggle key and the autoload config are remembered automatically (same folder as configs) when the executor supports files. Nothing to set up.

To control it yourself, pass hooks, or turn it off with `Storage = false`:

```lua
local HttpService = game:GetService("HttpService")

local Window = SaltWare:CreateWindow({
    Name = "My Hub",
    Storage = {
        Load = function()
            return HttpService:JSONDecode(readfile("MyHub_UI.json"))   -- return a table
        end,
        Save = function(data)
            writefile("MyHub_UI.json", HttpService:JSONEncode(data))
        end,
    },
})
```

- `Load()` must return a table (or nothing). Errors are caught.
- `Save(data)` is throttled (about every 1.5 seconds) and wrapped in `pcall`.
- Loaded data is validated, so a broken file cannot crash the UI.

---

## Built-in Interface

**Settings tab** (always present, cannot be removed): theme cards, accent colors, toggle key, UI scale (70% - 140%), window size (Compact / Default / Large / Huge), animation speed (Slow / Normal / Fast), reduce motion, reset button, the **Configs** section, and an About block with the Discord link.

**Search bar (PC):** filters the current tab's sections and components by name / description, and jumps to another tab if there is no match on the current one.

**Window controls (PC):** drag the top bar to move, drag the bottom-right corner to resize, use the minimize and close buttons.

**Mobile:** a floating launcher button (tap to open / close, drag to move) and a bottom tab bar. Mobile mode is used automatically on touch-only devices or very narrow screens.

**Loading screen:** shown automatically, then the window opens. A short toast tells the user how to toggle the menu (disable with `StartupNotice = false`).

---

## Full Example

```lua
local SaltWare = loadstring(game:HttpGet("https://raw.githubusercontent.com/rayware/SaltWare/refs/heads/main/ui"))()

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

local Window = SaltWare:CreateWindow({
    Name = "Example Hub",
    Version = "1.0",
    Footer = "example build",
    Theme = "Dark",
    AccentColor = Color3.fromRGB(80, 145, 245),
    ToggleKey = Enum.KeyCode.RightShift,
    Size = Vector2.new(640, 410),
})

-- Home -------------------------------------------------------------
local Home = Window:CreateTab({ Name = "Home", Icon = "home", Description = "Welcome" })
Home:CreateBanner({ Title = "Example Hub", Subtitle = "Built with SaltWare" })

-- Player -----------------------------------------------------------
local PlayerTab = Window:CreateTab({ Name = "Player", Icon = "profile", Description = "Player tweaks" })
local Movement = PlayerTab:CreateSection("Movement", "rocket")

local speed, speedOn = 16, false

local function applySpeed()
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum then hum.WalkSpeed = speedOn and speed or 16 end
end

Movement:CreateSlider({
    Name = "WalkSpeed",
    Min = 16, Max = 200, Default = 16,
    Callback = function(v)
        speed = v
        applySpeed()
    end,
})

Movement:CreateToggle({
    Name = "Enable custom speed",
    Default = false,
    Callback = function(v)
        speedOn = v
        applySpeed()
    end,
})

-- re-apply after respawn
LocalPlayer.CharacterAdded:Connect(function()
    task.wait(1)
    applySpeed()
end)

Movement:CreateKeybind({
    Name = "Quick toggle",
    Default = Enum.KeyCode.X,
    Callback = function()
        speedOn = not speedOn
        applySpeed()
    end,
})

-- Settings-like extras --------------------------------------------
local Misc = Window:CreateTab({ Name = "Misc", Icon = "other", Description = "Extra stuff" })
local Actions = Misc:CreateSection("Actions", "bolt")

Actions:CreateDropdown({
    Name = "Mode",
    Options = { "Easy", "Normal", "Hard" },
    Default = "Normal",
    Callback = function(v) print("Mode:", v) end,
})

Actions:CreateInput({
    Name = "Message",
    Placeholder = "Type something...",
    Callback = function(text)
        Window:Notify({ Title = "You typed", Content = text })
    end,
})

Actions:CreateDivider()

Actions:CreateButtonRow({
    { Name = "Notify", Icon = "other", Callback = function() Window:Notify({ Content = "Hello!" }) end },
    { Name = "Close UI", Icon = "eye", Callback = function() Window:Close() end },
})
```

---

## Tips and Best Practices

**Keep your own state.** A callback only receives the new value. Store it in a local variable if other code needs it, or read it later with `component:Get()`.

**Apply defaults yourself.** `Default` does not fire the callback. If a toggle starts as `true`, run the logic once manually.

**Clean up what you create.** When a toggle turns off, disconnect connections and destroy instances you made:

```lua
local conn
Section:CreateToggle({
    Name = "Loop feature",
    Callback = function(on)
        if on then
            conn = game:GetService("RunService").Heartbeat:Connect(function()
                -- your code
            end)
        elseif conn then
            conn:Disconnect()
            conn = nil
        end
    end,
})
```

**Handle respawns.** The character is replaced when the player dies, so re-apply features in `LocalPlayer.CharacterAdded`.

**Check objects before using them.** `Character`, `Humanoid` and `HumanoidRootPart` may not exist yet.

**Use `silent` updates when syncing.** `component:Set(value, true)` updates the UI without running your callback again.

**Remove the UI when your script unloads:**

```lua
Window:Destroy()
```

---

## Troubleshooting

| Problem                              | Fix                                                                                           |
|--------------------------------------|-----------------------------------------------------------------------------------------------|
| Library does not load                | Check the URL and that your executor supports `game:HttpGet` and `loadstring`.                |
| Nothing appears                      | Wait for the loading screen to finish, or press your `ToggleKey` (default `RightShift`). On mobile tap the floating icon. |
| Callback does nothing                | Make sure `Callback` is a function. Errors inside callbacks are printed as `[SaltWare] callback error: ...`. |
| Toggle / slider default not applied  | `Default` only sets the visuals. Apply the initial state in your own code.                    |
| Icon not showing                     | Check the spelling, or register it with `SaltWare:RegisterIcon` before using it.              |
| Feature stops after respawn          | Re-apply it in `LocalPlayer.CharacterAdded`.                                                  |
| Settings / configs are not saved     | Your executor may lack file functions (`writefile`, `readfile`, `listfiles`, ...). Use Copy / Paste, or pass `Storage` / `ConfigStorage`. |
| A config does not restore a value    | Components are matched by key (`Tab/Section/Name` or `Flag`). Renaming them breaks old configs, so set a `Flag`. |

---

## Contributing

Issues and pull requests are welcome at [github.com/rayware/SaltWare](https://github.com/rayware/SaltWare). Join the [Discord](https://discord.gg/BancKBFFNR) for help and updates.

## License

SaltWare is released under the [MIT License](LICENSE). You may use, copy, modify and distribute it, but you must keep the copyright notice (`Copyright (c) 2026 rayware`) in all copies.
