# AWModMenu — Command Guide

A guide to using the native console version of AWModMenu for Alternate Watch, including anomaly spawning, room selection, camera controls, clock controls and autocomplete.

## 1. Getting started

1. Install the **native console** version of AWModMenu and start Alternate Watch.
2. Enter a playable level.
3. Press **/** (forward slash) to open the game console.
4. Type a command and press **Enter**.

Start with:

```text
aw help
```

All AWModMenu commands begin with `aw`. The commands are not case-sensitive. The `/` key opens the console; you do not need to type a slash before the command itself.

If you are using the separate **arrow menu** version, skip to [Arrow menu controls](#9-arrow-menu-controls). The console commands are for the native console version.

## 2. Spawning anomalies

### Choose a specific anomaly

Use this syntax:

```text
aw spawn <entity>
```

Replace `<entity>` with an anomaly name from the reference table below. Do not type the angle brackets.

For example:

```text
aw spawn mimic
aw spawn tv
aw spawn flawed_bedroom_1
aw spawn pure_form
```

The mod looks for an inactive instance of the requested anomaly in the current level. If several eligible instances exist, it selects one at random. Each successful command requests one anomaly, not every instance of that type.

### Choose a random anomaly from a category

| Command | Selection |
| --- | --- |
| `aw spawn electrical` | A random available electrical type: TV, CRT TV, radio, baby monitor, laptop or lights. |
| `aw spawn flawed` | A random available Flawed entity from the nine listed variants. |
| `aw spawn mimic` | A random eligible Mimic instance. |

A category first selects an available type, then selects an eligible inactive instance of that type. If one type is unavailable, another available type can be selected.

## 3. Entity reference

Run `aw entities` in-game for the complete list of accepted primary selectors. Use the names in the **Selector** column after `aw spawn`.

### General anomalies

| Selector | Description |
| --- | --- |
| `displacement` | Displacement |
| `mimic` | Mimic |
| `overlay` | Overlay |
| `picture` | Picture anomaly |
| `painting` | Painting anomaly |
| `painting_wf` | Painting WF variant |
| `drawing` | Drawing anomaly |
| `camera_movement` | Camera movement |
| `pure_form` | Pure Form |

### Electrical anomalies

| Selector | Description |
| --- | --- |
| `tv` | TV |
| `crt_tv` | CRT TV |
| `radio` | Radio |
| `baby_monitor` | Baby monitor |
| `laptop` | Laptop |
| `lights` | Lights |
| `electrical` | Random available electrical type |

### Flawed entities

| Selector | Entity |
| --- | --- |
| `flawed_faceless` | Faceless |
| `flawed_kidsroom_1` | Long neck |
| `flawed_kitchen_1` | Sitter |
| `flawed_livingroom_1` | Woman 14 |
| `flawed_livingroom_3` | Puppeted |
| `flawed_bedroom_1` | Woman 51 |
| `flawed_bedroom_2` | CMA Alternate |
| `flawed_stairs_1` | Standing Alternate |
| `flawed_doorway` | Doorway Alternate |
| `flawed` | Random available Flawed type |

The numbered names identify variants. They are not room IDs. For example, the number 3 in `flawed_livingroom_3` identifies the Puppeted variant.

### Preacher

| Selector | Selection |
| --- | --- |
| `preacher` | Available Preacher instance |
| `preacher_livingroom` | Preacher candidate for the living room |
| `preacher_bedroom` | Preacher candidate for the master bedroom |

You can also use these equivalent room-specific commands:

```text
aw spawn preacher livingroom
aw spawn preacher bedroom
aw spawn preacher in living room
aw spawn preacher in master bedroom
```

Room-specific Preacher commands only support the living room and master bedroom.

### Alternative names

Some previous names remain supported as aliases:

| Alternative selector | Equivalent selector |
| --- | --- |
| `intruder` | `preacher` |
| `eletrical` | `electrical` |
| `puppet` | `flawed_livingroom_3` |
| `flawed long neck` or `flawed_kidsroom` | `flawed_kidsroom_1` |
| `flawed sitter` | `flawed_kitchen_1` |
| `flawed woman 14` | `flawed_livingroom_1` |
| `flawed woman 51` | `flawed_bedroom_1` |
| `cma alternate` | `flawed_bedroom_2` |
| `standing alternate` | `flawed_stairs_1` |
| `doorway alternate` | `flawed_doorway` |
| `flawed faceless` | `flawed_faceless` |

The primary selectors in the reference tables are recommended.

## 4. Choosing a room

You can request a preferred room when spawning an anomaly.

```text
aw spawn <entity> in <room>
```

For example:

```text
aw spawn mimic in bathroom
aw spawn electrical in kitchen
aw spawn displacement in basement
aw spawn flawed in master bedroom
```

Room names may contain spaces. You can also use numeric room IDs:

```text
aw spawn mimic in 5
```

This requests a bathroom candidate, just like `aw spawn mimic in bathroom`.

### Room IDs

| ID | Room name |
| ---: | --- |
| 0 | Kitchen |
| 1 | Living Room |
| 2 | Laundry Room |
| 3 | Kids Room |
| 4 | Master Bedroom |
| 5 | Bathroom |
| 6 | Basement |
| 7 | Stairs |

Run `aw rooms` to display this table in-game. Short names such as `living`, `livingroom`, `laundry`, `kids`, `bedroom` and `master` are also accepted.

> [!IMPORTANT]
> A room request filters eligible instances using their readable candidate-room data. The mod prefers more narrowly matching instances, but it does not force the game's final spawn location. Actual placement is unverified. Not every anomaly exists in every room or level. A room-specific command can fail even when an anomaly of that type exists elsewhere.

If the mod reports **No inactive eligible instance**, try another type or request the anomaly without a room. Already active instances are excluded.

## 5. Autocomplete and searching for commands

### Built-in command search (no add-on required)

If you cannot remember the exact spelling of an anomaly, try:

```text
aw complete spawn fl
```

This prints matching commands beginning with `aw spawn fl`. For a narrower list, use:

```text
aw complete spawn flawed_bedroom
```

Other useful searches:

```text
aw complete spawn preacher
aw complete camera
aw complete clock
```

These commands print matches; they do not spawn anything. Type the full match you want and press Enter.

### Optional AWAutocomplete add-on

If you have AWAutocomplete installed, you can try native console completion without a separate INI file.

1. Open the console with **/**.
2. Type `aw spawn fl` without pressing Enter.
3. If your game exposes native autocomplete, use Tab to accept or navigate the available suggestions as supported by its console.
4. Press Enter to run the completed command.

Native inline suggestions, styling and Tab cycling depend on the game and UE4SS build. The add-on attempts native registration on UE4SS 4.x and newer; this behavior has not been verified in-game across all versions. Older or unsupported builds can still use the printed list.

| Add-on command | Purpose |
| --- | --- |
| `awautocomplete status` | Check registration status and compatibility. |
| `awautocomplete list spawn fl` | Print matching suggestions as a fallback. |
| `awautocomplete retry` | Retry registration if supported. |

If native suggestions do not appear, use `aw complete` or `awautocomplete list` instead. The core mod's commands work independently of the optional add-on.

## 6. Game and camera commands

### Clock

| Command | Effect |
| --- | --- |
| `aw set hour 3` | Set the game clock to 3:00. |
| `aw set hour 0` | Set the game clock to 0:00. |
| `aw clock speed normal` | Set the clock to 3 seconds per in-game minute. |
| `aw clock speed fast` | Set the clock to 0.5 seconds per in-game minute. |
| `aw clock speed slow` | Set the clock to 10 seconds per in-game minute. |

The hour must be an integer from 0 to 5. Changing the hour also resets the minutes to zero. Clock changes modify the current round.

### Cameras

First, list the available cameras:

```text
aw camera list
```

To preview one:

```text
aw camera view 2
```

To return to your original view:

```text
aw camera restore
```

If you have identified the room shown by a camera, you can save a manual label:

```text
aw camera name 2 kitchen
```

This saves the label for the selected camera and restores the original view if you were previewing it. Replace `2` and `kitchen` with the camera and room you have actually identified. Labels are saved in `camera_labels.txt` beside the mod's main script.

| Command | Effect |
| --- | --- |
| `aw camera list` | List live camera numbers, readable engine room values and saved labels. |
| `aw camera view <number>` | Preview a camera. |
| `aw camera restore` | Restore the original camera view. |
| `aw camera name <number> <room>` | Save a manual room label. |
| `aw camera clear stale` | Remove labels whose camera objects are absent from the current level. |

Camera numbers are based on the live camera list, not the room ID table. Run `aw camera list` rather than assuming camera 2 always shows the kitchen.

## 7. Active anomalies and diagnostics

| Command | Purpose |
| --- | --- |
| `aw help` | Show the command overview. |
| `aw entities` | List entity selectors and categories. |
| `aw rooms` | List rooms and numeric room IDs. |
| `aw active` | Display the currently registered active anomalies and readable candidate rooms. |
| `aw refresh` | Print a fresh active-anomaly snapshot. |
| `aw inspect cameras` | Inspect camera room properties. |
| `aw inspect active` | Inspect properties of active anomalies. |
| `aw inspect map` | Write a limited inspection of the game's AnomalyMap to the log. |

The inspection commands are primarily for debugging. Results can be found in `UE4SS.log`, inside the UE4SS installation folder. Room candidates shown by `aw active` are not necessarily the real locations. The map inspection is not a confirmed spawn roster.

## 8. Common problems

| Problem | What to try |
| --- | --- |
| The slash key does nothing. | Confirm the native console version is installed as `AWModMenu/Scripts/main.lua` and enabled in UE4SS. Restart the game. |
| `aw help` says the command is unknown. | Make sure the native console version loaded; look for `[AWConsole] Loaded.` in UE4SS.log. |
| `Start a level first` | Enter a playable level before running gameplay commands. |
| `Unknown anomaly` | Run `aw entities` and copy a selector exactly. |
| `Unknown room` | Run `aw rooms` and use a valid room name or ID. |
| `No inactive eligible ... instance` | The requested type may not be available, may already be active or may not match your requested room. Try another type or omit the room. |
| `Event called ... actual room unverified` | The spawn event was called, but its actual location was not confirmed. |
| Camera is stuck in preview. | Run `aw camera restore`. |
| Tab autocomplete is missing. | Try `awautocomplete status` if the add-on is installed, or use `aw complete spawn` to display suggestions manually. |

## 9. Arrow menu controls

The arrow menu is an alternative version of AWModMenu, rather than an additional command console.

| Key | Action |
| --- | --- |
| Backslash (`\`) | Open or close the menu. |
| Up / Down arrows | Move through options. |
| Enter | Select the highlighted option. |
| Backspace | Go back one menu. |
| R | Refresh the open menu. |

To spawn a specific entity, open the spawn menu, select its name and press Enter. The **Spawn by room (candidate only)** option lets you select a preferred room first, with the same room-selection limitations described above.

Install only the AWModMenu variant you want to use as its `Scripts/main.lua`. AWAutocomplete is optional and intended for the native console variant.
