# Lunar UI

A Roblox UI library with tabs, pages, collapsible sections, 15 controls, 8 themes and built-in search.

- [Getting started](#getting-started)
- [How a menu is built](#how-a-menu-is-built)
- [Window](#window)
- [Tabs, pages and sections](#tabs-pages-and-sections)
- [Lines](#lines)
- [Controls](#controls)
- [Themes](#themes)
- [Icons](#icons)
- [Cleaning up](#cleaning-up)
- [Building your own controls](#building-your-own-controls)
- [Manager globals](#manager-globals)
- [Common questions](#common-questions)

## Getting started

Lunar UI needs an environment that has `loadstring` and `game:HttpGet`. It downloads its Manager by itself.

```lua
local Library = loadstring(game:HttpGet("YOUR_LUNAR_UI_LINK"))();

local Window = Library.new({ Title = "My Menu" });
local Tab = Window:Tab("Main", "Home");
local Section = Tab:Section("Basics");

Section:Line({
    Title = "Auto farm",
    Library.Toggle({
        Callback = function(Value) print("Auto farm:", Value); end,
    }),
});
```

Replace `YOUR_LUNAR_UI_LINK` with the raw link to `LunarUI.lua`. [`Example.lua`](Example.lua) is a full menu that uses every control.

## How a menu is built

```
Window
└─ Tab                 top row of buttons
   └─ Page             optional second row, for splitting a tab
      └─ Section       a card you can collapse
         └─ Line       one row
            └─ Controls
```

Functions on `Library` use a dot (`Library.Toggle`), except the helpers in [Building your own controls](#building-your-own-controls). Functions on windows, tabs, pages, sections and controls use a colon (`Window:Tab`).

## Window

```lua
local Window = Library.new({
    Title = "My Menu",
    Version = "v1.0",
    Logo = "Moon",
    Size = Vector2.new(600, 440),
    ToggleKey = Enum.KeyCode.RightShift,
    Theme = "Honey",
});
```

Every option can be left out.

| Option | Type | Default | What it does |
| --- | --- | --- | --- |
| `Title` | string | `"LineUI"` | Name in the header, and on the button that reopens the menu |
| `Version` | string | `""` | Small text next to the title |
| `Logo` | [icon](#icons) | none | Icon before the title |
| `Size` | Vector2 | `600, 440` | Window size. It shrinks to fit small screens. |
| `ToggleKey` | KeyCode | `RightShift` | Key that hides and shows the menu |
| `Theme` | string or table | `"Honey"` | A theme name, or a table of colors to change. See [Themes](#themes). |

### Window functions

| Function | What it does |
| --- | --- |
| `Window:Tab(Name, Icon?)` | Adds a tab and returns it |
| `Window:SetOpen(Open?)` | Shows (`true`) or hides (`false`) the menu. Leave it empty to flip between the two. |
| `Window:SetTheme(Name)` | Changes the theme |
| `Window:SetTransparency(Amount)` | Window background: `0` is solid, `1` is see-through |
| `Window:SetDim(Amount)` | Darkens the game behind the menu, `0` to `1` |
| `Window:Exit()` | Removes the menu and [cleans up](#cleaning-up) |

`Window.Open` tells you if the menu is showing, and `Window.ThemeName` is the current theme.

### What users can do

- Drag the window by its header.
- Hide it with the **x** or the toggle key. While it is hidden, a button at the top of the screen brings it back.
- Pick a theme with the brush button.
- Search with the magnifying glass. It looks through tab and page names, section titles, and the text on lines and controls. The last 4 searches are remembered until the menu is removed.

## Tabs, pages and sections

### Tabs

```lua
local Player = Window:Tab("Player", "Character");
```

A tab with an icon shows only the icon until it is selected. A tab without one always shows its name. The first tab opens by default.

For a simple tab, add sections straight to it:

```lua
local Movement = Player:Section("Movement", "Optional description");
```

### Pages

Pages split a tab into smaller parts. The page buttons appear once a tab has two or more.

```lua
local Visuals = Window:Tab("Visuals", "Eye");
local World = Visuals:Page("World", "Sun");
local Players_ = Visuals:Page("Players", "Friends");

World:Section("Lighting");
```

Calling `Tab:Section` or `Tab:Columns` makes a page called "General". If you only want your own pages, call `Section` and `Columns` on the pages instead.

### Sections

`Section(Title, Desc?, Collapsed?)` works on tabs, pages and columns. Pass `true` as the third value to start closed.

```lua
local Advanced = World:Section("Advanced", "Starts closed", true);

Advanced:SetOpen(true);        -- open with an animation
Advanced:SetOpen(false, true); -- close instantly
print(Advanced:IsOpen());
```

### Columns

`Columns(Count)` puts sections side by side. It works on tabs and pages.

```lua
local Left, Right = World:Columns(2);

Left:Section("Camera");
Right:Section("Sky");
```

## Lines

`Section:Line` adds one row. Put the controls straight in the table.

**With a `Title`**, text goes on the left and controls on the right:

```lua
Section:Line({
    Title = "Spawn",
    Desc = "Optional smaller text",
    Library.Button({ Text = "Save" }),
    Library.Button({ Text = "Go", Style = "Accent" }),
});
```

**Without a `Title`**, controls stretch to share the full width:

```lua
Section:Line({
    Library.Button({ Text = "Left" }),
    Library.Button({ Text = "Right" }),
});
```

**With `Columns`**, controls go in a grid:

```lua
Section:Line({
    Columns = 3,
    Library.Check({ Text = "Coins" }),
    Library.Check({ Text = "Gems" }),
    Library.Check({ Text = "Chests" }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Title` | none | Text on the left |
| `Desc` | none | Smaller text under the title. Needs `Title`. |
| `Columns` | none | Number of grid columns. Ignored if there is a `Title`. |
| `CellHeight` | `38` | Height of each grid cell |

## Controls

Make a control with `Library.Name({ options })` and put it in a line. Keep it in a variable if you want to read or change it later:

```lua
local Farm = Library.Toggle({ Value = true });
Section:Line({ Title = "Farm", Farm });

print(Farm:Get()); -- true
Farm:Set(false);
```

Good to know:

- `:Get()` and `:Set()` only work after the control is in a line.
- Use each control in one line only.
- The starting `Value` does **not** run `Callback`.
- `:Set()` runs `Callback`, unless the table below says otherwise.
- `Width` is for lines with a `Title`. Without one, controls stretch.

| Control | Use it for | `:Get()` | `:Set()` |
| --- | --- | --- | --- |
| [Button](#button) | Doing something once | – | Changes the text, no callback |
| [Toggle](#toggle) | On/off switch | boolean | boolean |
| [ToggleButton](#togglebutton) | Start/Stop button | boolean | boolean |
| [Check](#check) | Checkbox | boolean | boolean |
| [Segmented](#segmented) | Picking one of a few | option | option |
| [Dropdown](#dropdown) | Picking from a list | option or list | option or list |
| [Slider](#slider) | Number in a range | number | number |
| [Increment](#increment) | Exact number | number | number |
| [Input](#input) | Text | string | Changes the text, no callback |
| [Keybind](#keybind) | A key | KeyCode or nil | KeyCode or nil |
| [Color](#color) | A color | Color3 | Color3 |
| [Text](#text) | A label | – | Changes the text |
| [Stat](#stat) | A number with a caption | – | Changes the value |
| [Tile](#tile) | Picture with a caption | – | Title, description, image |
| [Custom](#custom) | Anything else | – | – |

### Button

```lua
Section:Line({
    Title = "Teleport",
    Library.Button({
        Text = "Go",
        Style = "Accent",
        Icon = "Location",
        Callback = function() print("Clicked"); end,
    }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Text` | `"Button"` | Button text |
| `Style` | none | `"Accent"`, `"Dark"` or `"Danger"` |
| `Icon` | none | [Icon](#icons) before the text |
| `Pill` | `false` | Fully round ends |
| `Callback` | none | `function()` |

### Toggle

```lua
Section:Line({
    Title = "God mode",
    Library.Toggle({
        Value = false,
        Callback = function(Value) print(Value); end,
    }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Value` | `false` | Starting state |
| `Callback` | none | `function(Value)` |

### ToggleButton

A button that stays on and changes its text.

```lua
Section:Line({
    Title = "Farm",
    Library.ToggleButton({
        Off = "Start",
        On = "Stop",
        Callback = function(Value) print("Running:", Value); end,
    }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Off` | `"Start"` | Text while off |
| `On` | `"Stop"` | Text while on |
| `Value` | `false` | Starting state |
| `Pill` | `true` | Fully round ends. Use `false` for square corners. |
| `Callback` | none | `function(Value)` |

### Check

With `Text` the whole box can be clicked, which suits grids. Without it you get just the small checkbox.

```lua
Section:Line({
    Columns = 2,
    Library.Check({ Text = "Coins", Value = true, Callback = function(Value) print(Value); end }),
    Library.Check({ Text = "Gems" }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Text` | none | Text next to the box |
| `Value` | `false` | Starting state |
| `Callback` | none | `function(Value)` |

### Segmented

A row of buttons where one is always on.

```lua
Section:Line({
    Library.Segmented({
        Options = { "Slow", "Normal", "Fast" },
        Value = "Normal",
        Callback = function(Value) print(Value); end,
    }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Options` | `{}` | List of choices |
| `Value` | first option | Starting choice |
| `Width` | `340` | Width in pixels |
| `Callback` | none | `function(Value)` |

### Dropdown

Opens a list with its own search box.

```lua
local Target = Library.Dropdown({
    Options = { "Nearest", "Random" },
    Value = "Nearest",
    Callback = function(Value) print(Value); end,
});

Section:Line({ Title = "Target", Target });
Target:SetOptions({ "Nearest", "Random", "Lowest health" });
```

With `Multi`, users can pick several and the value is a list:

```lua
Section:Line({
    Title = "Rarities",
    Library.Dropdown({
        Options = { "Common", "Rare", "Epic" },
        Multi = true,
        Value = { "Rare" },
        Callback = function(Values) print(table.concat(Values, ", ")); end,
    }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Options` | `{}` | List of choices |
| `Value` | none | Starting choice, or a list with `Multi` |
| `Multi` | `false` | Allow several choices |
| `Placeholder` | `"Pick one"` | Text while nothing is picked |
| `Width` | `170` | Width in pixels |
| `Callback` | none | `function(Value)` |

- `:SetOptions(List)` replaces the choices. It keeps the current value, even if that is no longer in the list.
- With `Multi`, you get the dropdown's own list, which changes as the user picks. Use `table.clone(Values)` if you store it.

### Slider

Drag it, or click the number to type one.

```lua
Section:Line({
    Title = "Speed",
    Library.Slider({
        Min = 0,
        Max = 100,
        Step = 5,
        Value = 50,
        Suffix = "%",
        Callback = function(Value) print(Value); end,
    }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Min` | `0` | Lowest value |
| `Max` | `100` | Highest value |
| `Step` | `1` | Values snap to this. The number shows 2 decimals unless the step is whole. |
| `Value` | `Min` | Starting value |
| `Suffix` | `""` | Text after the number |
| `Unlimited` | `false` | Typed and `:Set()` numbers may go past `Min` and `Max`. Dragging still stops there. The bar uses the opposite color to show it. |
| `Width` | `220` | Width in pixels |
| `Callback` | none | `function(Value)`, only when the value changes |

### Increment

A number box with up and down arrows. Typed numbers don't have to match `Step`.

```lua
Section:Line({
    Title = "Delay",
    Library.Increment({
        Value = 0.5,
        Step = 0.1,
        Min = 0,
        Max = 5,
        Suffix = "s",
        Callback = function(Value) print(Value); end,
    }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Value` | `0` | Starting value |
| `Step` | `1` | How much each arrow changes it |
| `Min`, `Max` | no limit | Lowest and highest value |
| `Suffix` | `""` | Text after the number |
| `Width` | `110` | Width in pixels |
| `Callback` | none | `function(Value)`, only when the value changes |

### Input

```lua
Section:Line({
    Title = "Name",
    Library.Input({
        Placeholder = "Type here",
        Callback = function(Text, Enter) print(Text, Enter); end,
    }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Placeholder` | `""` | Hint while empty |
| `Value` | `""` | Starting text |
| `Width` | `170` | Width in pixels |
| `Callback` | none | `function(Text, Enter)`, when the user leaves the box. `Enter` is `true` if they pressed Enter. |

### Keybind

Click it, then press a key. Escape or Backspace cancels.

```lua
Section:Line({
    Title = "Dash",
    Library.Keybind({
        Value = Enum.KeyCode.G,
        Callback = function(Key) print("Now bound to", Key and Key.Name); end,
        Pressed = function() print("Dash!"); end,
    }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Value` | none | Starting key |
| `Callback` | none | `function(Key)`, when the key is changed |
| `Pressed` | none | `function()`, when the key is pressed. Ignored while typing in chat or a text box. |

`:Set(nil)` removes the key.

### Color

Opens a small set of colors to pick from.

```lua
Section:Line({
    Title = "ESP color",
    Library.Color({
        Value = Color3.fromRGB(235, 100, 100),
        Callback = function(Color) print(Color); end,
    }),
});
```

| Option | Default | What it does |
| --- | --- | --- |
| `Value` | theme accent | Starting color |
| `Options` | 6 built-in colors | List of Color3. The popup has room for 6. |
| `Callback` | none | `function(Color)` |

### Text

```lua
local Status = Library.Text({ Text = "Waiting", Muted = true, Icon = "Info" });

Section:Line({ Status });
Status:Set("Running");
```

| Option | Default | What it does |
| --- | --- | --- |
| `Text` | `""` | The text |
| `Muted` | `false` | Use the dimmer text color |
| `Color` | theme text | Your own Color3 |
| `Icon` | none | [Icon](#icons) before the text |

### Stat

```lua
local Kills = Library.Stat({ Value = 0, Label = "Kills" });
local Deaths = Library.Stat({ Value = 0, Label = "Deaths" });

Section:Line({ Kills, Deaths });
Kills:Set(5);
```

| Option | Default | What it does |
| --- | --- | --- |
| `Value` | `""` | Large text |
| `Label` | `""` | Caption under it |

### Tile

```lua
local Sword = Library.Tile({
    Icon = "Sword",
    Title = "Sword",
    Desc = "Common",
    Callback = function() print("Sword"); end,
});

Section:Line({ Sword });
Sword:Set("Great sword", "Rare");
```

| Option | Default | What it does |
| --- | --- | --- |
| `Image` | none | Picture, `"rbxassetid://123"` |
| `Icon` | none | [Icon](#icons) in the circle |
| `Title` | `""` | Caption |
| `Desc` | `""` | Smaller text under it |
| `Callback` | none | `function()`, when clicked |

`:Set(Title?, Desc?, Image?)` changes only what you pass. Use `nil` to skip one.

### Custom

An empty frame for you to fill. See [Building your own controls](#building-your-own-controls).

| Option | Default | What it does |
| --- | --- | --- |
| `Height` | `60` | Height in pixels |
| `Build` | none | `function(Frame, Theme)`, runs once |

It stretches on lines without a `Title`. On a line with one, set the frame's width yourself in `Build`.

## Themes

| Name | Look | Accent |
| --- | --- | --- |
| `Honey` | Dark blue, gold | `#F0C26E` |
| `Violet` | Dark gray, purple | `#A68CF5` |
| `Mono` | Black and white | `#F2F2F2` |
| `Mint` | Dark teal, green | `#58D6AA` |
| `Rose` | Dark plum, pink | `#F0779F` |
| `Ocean` | Deep blue, sky blue | `#4FBEEA` |
| `Ember` | Dark brown, orange | `#F2894B` |
| `Paper` | Light, blue | `#2F7FD8` |

```lua
Window:SetTheme("Ocean");
```

### Changing a few colors

Pass a table to `Library.new`. Anything you leave out comes from Honey. These colors last until the theme is changed.

```lua
local Tinted = Library.new({
    Title = "Tinted",
    Theme = { Accent = Color3.fromRGB(120, 220, 255) },
});
```

### Adding a theme

Add it before you call `Library.new`, with all 10 colors. `ThemeOrder` is what puts it in the theme picker.

```lua
Library.Themes["Midnight"] = {
    Background = Color3.fromRGB(8, 8, 16),      -- window
    Card = Color3.fromRGB(16, 16, 28),          -- section
    Panel = Color3.fromRGB(22, 22, 38),         -- inside a section
    Box = Color3.fromRGB(6, 6, 12),             -- dark controls and popups
    Button = Color3.fromRGB(34, 34, 56),        -- buttons and tracks
    Stroke = Color3.fromRGB(46, 46, 74),        -- borders
    Text = Color3.fromRGB(230, 230, 245),       -- main text
    Muted = Color3.fromRGB(134, 134, 165),      -- dim text
    Accent = Color3.fromRGB(110, 130, 255),     -- highlights
    OnAccent = Color3.fromRGB(10, 12, 35),      -- text on top of Accent
};

table.insert(Library.ThemeOrder, "Midnight");
```

> [!IMPORTANT]
> Use 10 different colors, and avoid pure white (`255, 255, 255`). Changing theme works by finding each old color and swapping it, so colors that match get mixed up.

## Icons

Anywhere an icon is asked for, you can use:

- a name from the list below, such as `"Home"`
- any other Roblox BuilderIcons name, such as `"house"`
- an image, such as `"rbxassetid://123"`

| Group | Names |
| --- | --- |
| General | `Home` `Settings` `Search` `ZoomIn` `List` `Grid` `Info` `Help` `Warning` `Check` `Success` `Close` `Error` `Add` `Remove` `Minus` `Up` `Down` `Refresh` `Undo` |
| People | `Character` `Friends` `Group` `AddPlayer` `Run` `Walk` `Outfit` `Backpack` |
| Combat and games | `Sword` `Shield` `Controller` `Trophy` `Crown` `Star` `Heart` `Lightning` `Fire` `Fish` `Egg` `Bug` `Speed` |
| Economy | `Robux` `Wallet` `Diamond` `Shop` `Cart` `Tag` |
| World | `Location` `Compass` `Flag` `Pin` `Sun` `Moon` `Cloud` |
| Tools and media | `Eye` `Hidden` `Key` `Bell` `Brush` `Pencil` `Image` `Sound` `Mute` `Music` `Mic` `Clock` `Calendar` `Folder` `Save` `Mail` `Phone` `Keyboard` `Code` `Chart` `Bookmark` |

Add your own short names with `Library.Icons`:

```lua
Library.Icons["Logo"] = "rbxassetid://123";
```

## Cleaning up

`Window:Exit()` removes the menu and disconnects everything it made. Give your own things to `Library.Maid` and they are cleaned up at the same time.

```lua
-- a connection: gets disconnected
Library.Maid:GiveTask(workspace.ChildAdded:Connect(function(Child) print(Child.Name); end));

-- an instance: gets destroyed
Library.Maid:GiveTask(Instance.new("Folder"));

-- a function: gets called
Library.Maid:GiveTask(function() print("Unloaded"); end);
```

`Exit` does not turn your toggles off or stop your loops. Do that in a function you give to the Maid.

All windows from one `Library` share the Maid, so `Exit` on one closes them all.

## Building your own controls

`Library.Custom` gives you a frame and the current theme. Colors you take from `Theme` change along with the theme.

```lua
Section:Line({
    Library.Custom({
        Height = 40,
        Build = function(Frame, Theme)
            Library:ApplyFill(Frame, Theme.Box, 6, Theme.Stroke);

            Library.Create("TextLabel", {
                Parent = Frame,
                Size = UDim2.fromScale(1, 1),
                Text = "Custom control",
                TextSize = 14,
                TextColor3 = Theme.Accent,
                FontFace = Theme.Bold,
            });
        end,
    }),
});
```

`Theme` has the 10 colors from [Adding a theme](#adding-a-theme), plus the fonts `Theme.Font` and `Theme.Bold`.

| Helper | What it does |
| --- | --- |
| `Library.Create(Class, Properties, Children?)` | Makes an instance. UI objects start see-through with no border. |
| `Library:ApplyFill(Obj, Color, Radius?, Stroke?)` | Solid background, round corners (`6` by default) and an optional border color |
| `Library:ApplyPadding(Obj, X, Y)` | Space inside the edges |
| `Library:ApplyList(Obj, Gap, Horizontal?)` | Stacks children and returns the UIListLayout |
| `Library:Tween(Obj, Time, Properties, Style?)` | Plays a tween and returns it. The style is `Quint` by default. |

## Manager globals

Loading Lunar UI also loads its Manager, which sets these globals. You can use them in your script after the `loadstring` line.

| Global | Value |
| --- | --- |
| `Players`, `ReplicatedStorage`, `TweenService`, `UserInputService`, `RunService`, `CoreGui`, `HttpService` | Services |
| `LP`, `LocalPlayer`, `Client` | The local player |
| `Character`, `Humanoid`, `HumanoidRootPart` | Your character, updated when you respawn. Short names: `Char`, `Hum`, `HRP`. |
| `Camera`, `Mouse`, `PlayerGui`, `Backpack` | The same as in Roblox |

The character globals may not be set yet if your character is still loading.

### Manager tools

The Manager itself is in `Library.Setup`, so you can use its tools without loading it again:

```lua
local Input = Library.Setup:Input();
local Loop = Library.Setup:Loop();

Library.Maid:GiveTask(Input:Bind("F", function() print("F pressed"); end));

Loop("Heartbeat", "MyLoop", true, function(dt) end);
Library.Maid:GiveTask(function() Loop("Heartbeat", "MyLoop", false); end);
```

## Common questions

**Does it save settings?**
No. Read values with `:Get()` or in `Callback`, save them yourself, and put them back with `:Set()`.

**Why didn't my callback run when the menu loaded?**
Starting values don't run callbacks. Call `:Set(Value)` after adding the line. Sliders and increments only run it if the value is different.

**Why does `:Get()` or `:Set()` give an error?**
The control isn't in a line yet. Add it with `Section:Line` first.

**Why do I have a page called "General"?**
You called `Section` or `Columns` on a tab that also has pages. Call them on a page instead.

**How do I hide the menu when it starts?**
Call `Window:SetOpen(false)` after building it.
