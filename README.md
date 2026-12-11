# ✨ Darksoul UI

## 📌 About
- **Darksoul UI** is a rebranded build of the UI library that `Zen_Hub_New.lua` loads remotely (internally called *Airflow UI*).
- Sidebar window, collapsible **Groupboxes**, a built-in **Home** page, config saving, themes, backdrops, dialogs and notifications.
- Third-party code: only renamed here. Credit the original author when redistributing.
- This document has two parts:
  - **Part 1 – Core API** (`Window → Tab → Groupbox → elements`)
  - **Part 2 – Compat layer** (`MakeTab / AddToggle / AddSection …`, Wand/Redz style, from `Zen_Hub_New.lua`)

> Written from reading the library source. Defaults and edge cases were not run in-game.

---

## 🚀 Getting Started
```lua
local DarksoulUI = loadstring(game:HttpGet("https://YOUR_HOST/DarksoulUI.lua"))()
```

### Conventions
- Call methods with `:`.
- Option tables accept aliases. `Name` = `Title`, `Desc` = `Description`, `Default` = `Value` = `CurrentValue`.
- `Set(value, silent)`: pass `true` as 2nd argument to change a value **without firing the callback**.
- Every element accepts: `Flag: string?`, `Tooltip: string?`, `Visible: boolean?`.
- Callback errors are caught and printed with the `[DarksoulUI]` prefix.

### Creating a Window
```lua
local Window = DarksoulUI:Window({
  Title = "Zen Hub",
  Subtitle = "v1.0",
  Icon = "rbxassetid://87008228366461",
  Keybind = Enum.KeyCode.LeftControl,
  ConfigurationSaving = { FolderName = "ZenHub" },
})
```
`DarksoulUI:CreateWindow` is an alias of `DarksoulUI:Window`.

---

# Part 1 – Core API

## Library (`DarksoulUI`)
- Window / CreateWindow: (self, Config: WindowConfig) -> Window
- Notify: (self, Config: NotifyConfig) -> Notification  *(uses the newest window)*
- Confirm: (self, Config: ConfirmConfig) -> Dialog  *(newest window)*
- Dialog: (self, Config: DialogConfig) -> Dialog  *(newest window)*
- SetTheme: (self, Theme: string | { [ColorName]: Color3 }, Instant: boolean?) -> boolean
- GetTheme: (self) -> { [ColorName]: Color3 }
- SetDefaultTheme: (self, Theme: string | table | nil) -> boolean
- GetDefaultTheme: (self) -> any
- SetDensity: (self, Mode: "Compact" | "Default" | "Comfortable") -> string
- SetCornerRadius: (self, Value: number, Instant: boolean?) -> number  *(0–20, default 10)*
- GetCornerRadius: (self) -> number
- Colorize: (Text: string, Color: Color3 | string) -> string  *(rich-text colour tag)*
- LoadFont: (self, { Name: string?, Weights: { Regular, Medium, SemiBold, Bold: url }, Folder: string? }) -> boolean
- PreloadIcons: (self) -> boolean
- Destroy / Unload: (self) -> nil  *(destroys every window)*
- Theme: table – live colours
- ThemePresets: table – preset colours
- Flags: { [string]: Element } – every element created with a `Flag`
- Windows: { Window }
- DensityModes: `Compact`, `Default`, `Comfortable`
- DragStyles: list of drag styles (`Outline`, `Off`, …)
- IslandStyles: `"Show on Hover"`, `"Always Show"`

### Themes
Presets: `Midnight` (default), `Ocean`, `Rose`, `Emerald`, `Amber`, `Mono`, `Nebula`, `Synthwave`, `Sakura`, `Velvet`, `Crimson`, `Sunset`, `Gold`, `Cyber`, `Toxic`, `Matcha`, `Aurora`, `Frost`, `Abyss`, `Halloween`, `Haunted`, `Christmas`, `Valentine`, `Lunar`, `Tropical`, `Dracula`, `Coffee`.

Colour names: `Accent, AccentDark, Background, Surface, Surface2, Surface3, Stroke, StrokeHover, Text, Muted, Warning, Success, Error`.
```lua
DarksoulUI:SetTheme("Nebula")
DarksoulUI:SetTheme({ Accent = Color3.fromRGB(255, 94, 120) })
```

---

## Window

### WindowConfig
| Option | Type | Notes |
|---|---|---|
| Title / Name | string | Window title (default `"Darksoul UI"`). `Name` is an alias of `Title` |
| Subtitle / Version | string? | Small text under the title |
| Icon | string? | Asset id, `rbxassetid://…` or a lucide icon name |
| Keybind | KeyCode \| string | Show/hide key (default `RightControl`) |
| Size | UDim2? | Default `760×520` offset |
| MinSize / MaxSize | Vector2? | Resize limits (MinSize default `480×360`) |
| SaveSize | boolean \| string? | Remember window size (default on) |
| SidebarWidth | number? | |
| UIScale | number? | 0.6 – 1.5 |
| AdaptiveSize | boolean? | Default `true` |
| Density | string? | `Compact / Default / Comfortable` |
| CornerRadius | number? | 0 – 20 |
| Theme / DefaultTheme | string \| table? | |
| Transparent | boolean? | |
| Background | string? | Image used as window background |
| BackgroundTransparency | number? | Default `0.35` |
| Backdrop | boolean \| table? | Screen backdrop + weather. `false` disables |
| DragStyle | string? | |
| DragSkeleton | boolean? | `false` = `DragStyle "Off"` |
| IslandStyle | string? | `"Show on Hover"` / `"Always Show"` |
| IslandDraggable | boolean? | |
| KeepOnScreen | boolean? | Default `true` |
| ToggleButton | boolean \| table? | Floating open/close button. Table: `Size, Position, Enabled, Platform ("Mobile"/"Both")` |
| OpenButton | boolean \| table? | Top pill button. Table: `Icon, Title` |
| Profile | boolean? | Player card in sidebar (`false` hides) |
| Search | boolean? | Element search (`false` hides) |
| MaxNotifications | number? | Default `4` |
| Parent | Instance? | GUI parent |
| ConfigurationSaving | `{ FolderName: string?, FileName: string? }` | Defaults: folder `"DarksoulUI"` |
| Home | boolean \| HomeConfig? | `false` removes the Home tab |
| Loading | boolean \| `{ Enabled, Title, Text, Duration, Steps }`? | Loading screen |
| LoadingTitle / LoadingText / LoadingDuration / LoadingSteps | | Flat versions of `Loading` |
| SupportedExecutors | { string }? | Warns when the executor is not on the list |
| UnsupportedExecutor | `false` \| `{ Title, Text, Block }`? | Customise or disable the executor warning |
| Disclaimer / Disclaimers | string \| table \| { … }? | Prompts before the UI opens (below) |

#### Disclaimer
Each entry is a string or `{ Title, Subtitle, Text, Icon, Color, AcceptText, DeclineText, RememberText, Remember: boolean, Block: boolean, Callback }`.

#### HomeConfig
`Name, Desc, Icon, Title, Pages|Tabs, OverviewName, TabIcon, HideName, HideAvatar, Welcome, Tier, TierIcon, Expiry, Stats, StatColors, StatsFolder, TimeFormat, Discord, DiscordIcon, DiscordTitle, Website, WebsiteIcon, WebsiteTitle, Links, Features, SupportedExecutors`

### Window methods
- Tab / CreateTab: (self, Config: TabConfig | string, Icon: string?) -> Tab
- SelectTab: (self, Tab: Tab) -> nil
- Notify: (self, Config: NotifyConfig) -> Notification
- Dialog: (self, Config: DialogConfig) -> Dialog
- Confirm: (self, Config: ConfirmConfig) -> Dialog
- CloudConfigs: (self, Config) -> Tab  *(online config browser tab: `Name, Icon, Desc, PageTitle, EmptyText, Tags, MaxTags, PageSize, Sort, MineFilter, ReportReasons, DescriptionLimit, SearchPlaceholder, StreamerName, OnFetch, OnFetchCode, OnInstall, OnPublish, OnUpdate, OnDelete, OnLike, OnReport`)*
- ShowFeatures: (self) -> nil
- Toggle: (self, Open: boolean?) -> nil
- Minimize / Restore: (self) -> nil
- SetMinimized: (self, Value: boolean) -> nil
- SetKeybind: (self, Key: KeyCode) -> nil
- SetKeepOnScreen: (self, Value: boolean) -> nil
- SetToggleButton: (self, Value: boolean | table) -> nil
- SetToggleButtonPlatform: (self, "Mobile" | "Both") -> nil
- SetToggleButtonIcon: (self, Icon: string) -> nil
- SetIslandDraggable: (self, Value: boolean) -> nil
- ResetIslandPosition: (self) -> nil
- GetSize / SetSize: (self, Vector2 | UDim2) -> Vector2
- SetUIScale / GetUIScale: (self, Value: number) -> number
- SetAdaptiveSize / GetAdaptiveSize
- SetDensity / GetDensity
- SetTransparent: (self, Value: boolean) -> nil
- SetDragStyle / GetDragStyle / SetDragSkeleton
- SetIslandStyle / GetIslandStyle
- SetBackground: (self, Image: string | false) -> boolean, string?
- GetBackground: (self) -> string?
- SetBackgroundTransparency: (self, Value: number) -> nil
- ListBackgrounds: (self) -> { string }
- SetBackdrop / SetBackdropTint / SetDim: (self, …) -> nil
- SetWeather / SetWeatherMode / SetWeatherDensity / SetWeatherSpeed: (self, …) -> nil
- SetHideName / SetHideAvatar: (self, Value: boolean) -> nil
- CopyToClipboard: (self, Text: string, Message: string?) -> nil
- Rejoin / ServerHop / JoinLowestServer: (self) -> nil
- Destroy: (self) -> nil

### Configs (save / load)
Elements with a `Flag` are saved. All of these return `success: boolean, error: string?`.
- SaveConfig: (self, Name: string?)
- LoadConfig: (self, Name: string?, …)
- DeleteConfig / ConfigExists: (self, Name: string)
- RenameConfig: (self, Old: string, New: string)
- ListConfigs: (self) -> { string }
- ResetConfig / ClearWorkspace: (self)
- ExportConfig: (self, Name: string?) -> string  *(shareable string, prefix `darksoului:`)*
- DecodeConfig: (self, String: string)
- ImportConfig: (self, String: string, SaveAs: string | true?, IgnoreFolder: boolean?)
- OnConfigChanged: (self, Callback: function) -> disconnect function
- GetAutoload / SetAutoload(Name, Mode?) / LoadAutoload / GetAutoloadMode / SetAutoloadMode("Global" | "Account")
- SaveTheme / LoadTheme / DeleteTheme / ListThemes: (self, Name: string)
- GetDefaultTheme / SetDefaultTheme: (self, …)

Needs the executor file API (`writefile`, `readfile`, `isfile`).

### Notification
```lua
Window:Notify({
  Title = "Loaded",
  Content = "Script ready",
  Type = "Success",      -- "Success" | "Warning" | "Error" | nothing
  Icon = "check",
  Duration = 4,
})
```
`Content` aliases: `Text`, `Message`. `Image` is an alias of `Icon`.

### Dialog / Confirm
```lua
Window:Dialog({
  Title = "Hello!",
  Content = "Do you like coffee?",
  Icon = "coffee",
  CloseOnBackdrop = true,
  Buttons = {
    { Title = "No" },
    { Title = "Yes!", Variant = "Primary", Callback = function() print("coffee") end },
  },
})

Window:Confirm({
  Title = "Reset?", Content = "This cannot be undone.",
  ConfirmText = "Reset", CancelText = "Cancel",
  Callback = function() end, OnCancel = function() end,
})
```
Dialog returns an object with `Close()`.

---

## Tab

### TabConfig
`{ Name|Title: string, Icon: string?, Desc|Description: string?, PageTitle: string?, EmptyText: string? }`
```lua
local Tab = Window:Tab({ Name = "Main", Icon = "home", Desc = "Core features" })
local Tab2 = Window:Tab("Settings", "settings") -- compact
```

### Tab methods
- Groupbox: (self, Config: GroupboxConfig | string, Icon: string?) -> Groupbox
- SubTab: (self, Config: { Name, Icon, EmptyText }) -> SubTab
- SelectSubTab: (self, SubTab) -> nil
- SetBadge / GetBadge
- every element constructor below (Tab and Groupbox share the same API)

### Groupbox
```lua
local Group = Tab:Groupbox({ Name = "Farming", Icon = "sword", Side = "Left", Collapsed = false })
```
| Option | Type | Notes |
|---|---|---|
| Name / Title | string | |
| Icon | string? | |
| Side | `"Left" \| "Right" \| 1 \| 2` | Default: the shorter column |
| Collapsed | boolean? | |
| PopOut | boolean? | `false` removes the pop-out button |
| PoppedOut | boolean? | Start detached |
| Visible | boolean? | |

Methods: `SetTitle(Title)`, `SetCollapsed(Value)`, `SetVisible(Value)`.

---

## Elements
Shared methods: `SetVisible(bool)`, `IsVisible()`, `SetTooltip(text)`, `GetTooltip()`, `Destroy()`.

Most elements also have `Get()` and `Set(value, silent?)`.

### Section
```lua
Tab:Section("Section")
```
`Set(Title)`

### Divider
```lua
Tab:Divider("or")
```
`Set(Text)`

### Label
```lua
Tab:Label({ Text = "Status: idle", Color = Color3.new(1, 1, 1),
  Update = function() return "FPS: " .. math.floor(1 / task.wait()) end, UpdateRate = 1 })
```
Methods: `Set(Text)`, `Get()`, `SetColor(Color)`, `SetUpdateRate(n)`

### Paragraph
```lua
Tab:Paragraph({ Name = "Info", Content = "Line one\nLine two" })
```
Methods: `Set(Text)`, `SetText(Text)`

### Button
```lua
Tab:Button({ Name = "Run", Desc = "Does the thing", Icon = "play", Style = "Primary", Callback = function() end })
```
`Style = "Primary"` gives the accent colour. Methods: `SetText(Text)`

### ButtonRow
```lua
Tab:ButtonRow({ Buttons = {
  { Name = "Save", Style = "Primary", Callback = function() end },
  { Name = "Delete", Style = "Danger", Callback = function() end },
}})
```
Methods: `SetText(Index, Text)`

### Toggle
```lua
local T = Tab:Toggle({ Name = "Auto Farm", Desc = "…", Default = false, Flag = "autofarm",
  Callback = function(Value: boolean) end })
```
`Value: boolean`, `Set(Value, silent?)`, `Get()`, `Toggle()`

### Slider
```lua
Tab:Slider({ Name = "Speed", Min = 16, Max = 200, Step = 1, Default = 16, Suffix = " studs",
  Callback = function(Value) end, OnRelease = function(Value) end })
```
`Range = {min, max}` is also accepted. `Increment` is an alias of `Step`. Methods: `Set`, `Get`

### Stepper
```lua
Tab:Stepper({ Name = "Count", Min = 0, Max = 10, Step = 1, Default = 1, Suffix = "x", Callback = function(Value) end })
```

### Dropdown
```lua
Tab:Dropdown({
  Name = "Mode", Options = { "One", "Two", "Three" }, Default = "One",
  Multi = false, Searchable = true, Callback = function(Value) end,
})
Tab:Dropdown({ Name = "Tags", Options = { "a", "b" }, Multi = true, Default = { "a" },
  AllowNone = true, Callback = function(Values: { string }) end })
```
| Option | Notes |
|---|---|
| Options / Values | list of strings |
| Default | string, or list when `Multi` |
| Multi / MultipleOptions | multi-select |
| AllowNone | allow empty selection |
| Searchable, SearchAfter, SearchPlaceholder | search box |
| MaxRows, PopupWidth, Stacked | layout |
| EmptyText, NoneText, NoResultsText, SelectAllText, ClearAllText | custom strings |

Methods: `Get()` (string, or list when Multi), `Set(Value, silent?)`, `Refresh(Options, …)`, `SetOpen(boolean)`, `Open: boolean`

### Input
```lua
Tab:Input({ Name = "Webhook", Placeholder = "https://…", Default = "", Icon = "link", Numeric = false,
  Callback = function(Text, EnterPressed) end })
```
`Numeric = true` passes a number to the callback and rejects invalid input. Methods: `Set(Text)`, `Get()`

### Keybind
```lua
Tab:Keybind({ Name = "Fly", Default = Enum.KeyCode.F,
  Callback = function(KeyCode) end,   -- fires when the key is pressed
  OnChanged = function(KeyCode) end,  -- fires when the user rebinds
})
```
`Default` also accepts a string such as `"F"`.

### ColorPicker
```lua
Tab:ColorPicker({ Name = "ESP Colour", Default = Color3.fromRGB(255, 0, 0), Callback = function(Color3) end })
```
Methods: `Set(Color3, silent?)`, `Get()`, `SetOpen(boolean)`

### Progress
```lua
local P = Tab:Progress({ Name = "XP", Default = 0.5, Format = nil, Color = Color3.new(0, 1, 0), TextColor = Color3.new(1, 1, 1) })
P:Set(0.75) -- 0 to 1
```
Methods: `Set`, `Get`, `SetColor`, `SetTextColor`

### OrderList
Re-orderable list.
```lua
Tab:OrderList({ Name = "Priority", Items = { "Fruit", "Boss", "Raid" }, Numbered = true, Arrows = true,
  MaxRows = 6, Callback = function(Items: { string }) end })
```
Methods: `Set(Items)`, `Get()`, `Refresh(Items, …)`

### Status
Read-only value display.
```lua
local S = Tab:Status({ Name = "Beli", Value = "0", Style = "Stat", Tone = "Accent" })
S:Set("1,000")
```
- `Style`: `Plain`, `Row`, `Badge`, `Dot`, `Bar`, `Stat`
- Other options: `Max, Color|ValueColor, Prefix, Suffix, Pulse, Flash, Placeholder`
- Methods: `Set(Value, Max?)`, `Get()`, `SetTone(Tone)`, `SetColor(Color)`, `SetName(Name)`, `SetUpdateRate(n)`

### Statuses / StatusList
`Tab:Statuses(...)` builds several statuses at once. `Tab:StatusList({ Name, MaxRows, EmptyText })` shows a scrolling list.
Methods: `Set(Items)`, `Get()`, `Clear()`, `SetName(Name)`, `SetUpdateRate(n)`

### Table
```lua
local Tb = Tab:Table({
  Name = "Players", Search = true, RowHeight = 28, MaxRows = 8,
  Columns = { { Name = "Name", Key = "name", Sortable = true }, { Name = "Level", Key = "level", Align = "right", Width = 80 } },
  Rows = { { name = "A", level = 10 } },
  Callback = function(Row, Index) end,
})
```
Column fields: `Name|Title, Key, Width, Align, Format (function), Color, Sortable`. Other options: `Rank, Highlight, EmptyText, NoMatchText, SearchPlaceholder`.
Methods: `SetColumns, SetRows (= Set), GetRows (= Get), AddRow, UpdateRow, RemoveRow, Clear, Sort, SetMaxRows, SetSearch, SetTitle`

### Image
`Tab:Image({ … })` with `Color, ScaleType`. Methods: `SetImage, SetCaption, SetTitle, SetColor, SetScaleType, Get`

### Viewport
3D model preview.
```lua
local V = Tab:Viewport({ Spin = true, SpinSpeed = 25, Angle = 0, Pitch = 10, Distance = 1, FieldOfView = 35 })
V:SetModel(workspace.SomeModel)
```
Other options: `Ambient, LightColor, Clone`. Methods: `SetModel, SetAngle, SetSpin, SetSpinSpeed, SetCaption, SetTitle, Refresh, Get`

### ConfigManager
Ready-made config UI (name box, save/load/delete, autoload).
```lua
Tab:ConfigManager({ Name = "Configs", Placeholder = "Config name" })
```
Methods: `Refresh, Reset, SetAutoload, SetAutoloadMode, ClearAutoload, ToggleAutoload`

### ThemeManager
Ready-made appearance UI (theme list, custom colours, density, scale, corner radius, weather, background).
```lua
Tab:ThemeManager({ Name = "Appearance", Customize = true })
```
Options include `Colors, Customize, Density, Scale, CornerRadius, Dim, Weather, Background, Transparent, AdaptiveSize, DragStyle, DragSkeleton, IslandStyle, Placeholder, Flag`. Methods: `Get, Set, Refresh, ToggleDefault`

### Flags
```lua
Tab:Toggle({ Name = "Auto Farm", Flag = "autofarm" })
print(DarksoulUI.Flags.autofarm:Get())
Window:SaveConfig("default")
```

### Icons
`Icon` accepts a lucide icon name (`"home"`, `"sword"`; the `lucide:` prefix is optional), a number, `rbxassetid://…`, `rbxthumb://…` or an `http` URL. Lucide icons are downloaded on first use.

---

# Part 2 – Compat layer (Wand/Redz-style)

`DarksoulUI_Compat.lua` (taken from `Zen_Hub_New.lua`) adds `Window:MakeTab`. It lets scripts written for **Wand UI / Redz V5** run on DarksoulUI with few changes.
```lua
local Window = DarksoulUI:Window({ Title = "Zen Hub Next Gen" })
loadstring(game:HttpGet("https://YOUR_HOST/DarksoulUI_Compat.lua"))()(Window)
```

## What it does
- `MakeTab` creates a normal DarksoulUI tab and returns a wrapper table `Tab`.
- **`AddSection(title)` opens a new collapsible Groupbox.** Everything added after it goes into that groupbox. Before the first `AddSection`, a groupbox named after the tab is created automatically.
- `Tab.Raw` is the real DarksoulUI tab.
- Empty `Desc` / `Description` strings are turned into `nil`.
- Every returned element gets a no-op `SetDesc` if it has none. Paragraphs get `SetDesc(text)` = `Set(text)`.

## Wrapper API
- MakeTab: (self: Window, Config: { Title: string, Name: string?, Icon: string? }) -> Tab
  - a leading `"Tab "` in the title is removed
  - icon names are lower-cased
  - Raw: DarksoulUI Tab
- AddSection: (self: Tab, Title: string | { Name, Title }) -> Groupbox
- AddToggle: (self: Tab, Config) -> Toggle
- AddButton: (self: Tab, Config) -> Button
- AddSlider: (self: Tab, Config) -> Slider
- AddDropdown: (self: Tab, Config) -> Dropdown
  - `MultiSelect` is copied to `Multi`
- AddTextBox: (self: Tab, Config) -> Input
- AddParagraph: (self: Tab, Title: string, Content: string) or (self: Tab, Config) -> Paragraph

Configs are passed straight to the core element, so the core aliases apply (`Name/Title`, `Desc/Description`, `Default`, `Increment → Step`, …).

## Not provided
`AddDiscordInvite`, `NewMinimizer`, `Window:Notify` with `Image`, `Library:SetUIScale`, `GetMaxScale`, `GetMinScale`, `Window:SetFlag/GetFlag`. Use the core equivalents: `Window:Notify` (`Icon`), `Window:SetUIScale`, `Flag =` plus `SaveConfig`, the Home page, `Window:SetToggleButton`.

## Wand → DarksoulUI mapping
| Wand / Redz V5 | DarksoulUI |
|---|---|
| `MakeTab({Title, Icon})` | `MakeTab` (compat) or `Tab({Name, Icon})` |
| `AddSection(...)` | compat `AddSection` → `Groupbox` |
| `AddToggle / AddButton / AddSlider / AddDropdown` | same names (compat) → `Toggle / Button / Slider / Dropdown` |
| `AddTextBox` | `Input` |
| `AddParagraph(title, text)` | `Paragraph({Name, Content})` |
| `Dropdown.MultiSelect` | `Dropdown.Multi` |
| `Slider.Increment` | `Slider.Step` (alias accepted) |
| `Window:Dialog({Options = {...}})` | `Window:Dialog({Buttons = {...}})` |
| `Window:Notify({Image})` | `Window:Notify({Icon})` (`Image` accepted) |
| `Library:SetUIScale` (0.6–1.6) | `Window:SetUIScale` (0.6–1.5) |

### Example
```lua
local Tab = Window:MakeTab({ Title = "Farm", Icon = "Sword" })

Tab:AddSection("Auto Farm")
Tab:AddToggle({ Name = "Auto Farm", Default = false, Callback = function(v) end })
Tab:AddSlider({ Name = "Distance", Min = 1, Max = 50, Default = 10, Callback = function(v) end })
Tab:AddDropdown({ Name = "Targets", Options = { "A", "B" }, MultiSelect = true, Default = { "A" }, Callback = function(v) end })
Tab:AddTextBox({ Name = "Webhook", Placeholder = "url…", Callback = function(t) end })
Tab:AddParagraph("Info", "Line one\nLine two")
```
