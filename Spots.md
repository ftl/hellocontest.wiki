*Hello Contest* shows a list of spotted stations in a separate window. To open it, click on *Window > Spots* in the main menu. 

<!-- screenshot (CWT): the bare spot window without any views but filled with demo spots, filtered to "focused" band and mode -->
![basic spots window](./screenshots/spots_window_filled_cwt.png)

The Spots table in the window's center shows a list of spotted stations. You can use several sources for spots, including DX clusters, the [reverse beacon network](https://reversebeacon.net/), a locally running skimmer (for example [SDRainer](https://github.com/ftl/sdrainer), [SDC](http://www.lw-sdc.com/), or [CWSkimmer](https://www.dxatlas.com/CwSkimmer/), or even add a station manually to the list (*Bandmap > Mark in Bandmap*, `Ctrl+M`).

Like in the main window, you can show views with [additional information](Main-Window#additional-information) around the spots table. Open the view using the corresponding item in the *Window* menu. Each view initially opens on the main window. To move it into the spots window, right-click on the view and select *Move to spot window* in the view's context menu.

# Setting Up the Spot Sources

1. Configure at least one spot source in the configuration file, as described in [Configuration, Spot Sources](Configuration#spot-sources).
2. Restart *Hello Contest* to apply the configuration changes.
3. Activate the spot source in the Bandmap menu.

You can activate multiple spot sources. The Spots list will show the spots from all active sources and combine correspondig spots from different sources into one list item.

# Filtering Options

Above the spots table there is an expandable area to configure several filtering options and the table's sorting order. 

<!-- screenshot (CWT): the spots table filter area in exapnded state, selected focused for band and mode and "all" for value, sorting by frequency descending -->
![spots filtering](./screenshots/spots_filtering_expanded_cwt.png)

Spots can be filtered by
- Band
- Mode
- Value

For band and mode there are special options besides the actual values for band or mode:

| Option | Description |
|-|-|
| All | matches all bands or modes |
| VFO1 | matches the band or mode selected on VFO1 |
| VFO2 | matches the band or mode selected on VFO2 (experimental) |
| Focused | matches the band or mode on the currently focused VFO (experimental) |
| Contest | matches all bands or modes of the current contest |

# Spot Value

The "Value" property of a spot is calculated from its actual score (points, multis) that gets weighted by the spots age. This means a spot that is older will have a lower "value" than a spot with equal point and multi score that was more recently received.

You can filter out all spots that have a value equal to 0, or all spots that are no multipliers. This in combination with the sorting by value can push the most valuable spot to the top of the spots table.

# Navigation and Tuning

Clicking on a spot tunes the VFO to this spot's frequency. You can use the following keyboard shortcuts to navigate through the spots table:

| Shortcut | Description |
|-|-|
| `Ctrl+Up` | move to the next spot up the table |
| `Ctrl+Down` | move to the next spot down the table |
| `Ctrl+N` | move to the spot closest by frequency |
| `Ctrl+Shift+N` | move to the most valuable spot in the table |

# Band Matrix

<!-- screenshot (CWT): the band matrix view filled with example spot data on all bands -->
![band matrix](./screenshots/band_matrix_filled_cwt.png)

The Band Matrix view shows the current number of spots, points, and multipliers for each band of the current contest. It also indicates which band is currently selected on the VFO. By clicking into a band's row, you can select this band on the VFO.
