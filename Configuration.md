The configuration is stored in file `~/.config/hamradio/hellocontest.json`. It contains the defaults for [contest settings](Contest-Settings) and the configuration of hardware and connections to other systems (for example dx clusters). Everything that is related to a contest is stored within the contest log file (see [contest settings](Contest-Settings)).

The file is loaded only once when *Hello Contest* is started. If you change it while *Hello Contest* is running, you need to restart the application to see the effects of your configuration changes.

If the file is missing when *Hello Contest* is started, it is automatically created and filled with a default configuration.

There is currently no way to change the configuration through the UI of *Hello Contest*, but you can open it in a text editor from the main menu (File > Open Configuration File...).

# Default Directory for Log Files

This is the directory that the file selection dialog starts in, whenever you want to open or save a contest log file.

```
"log_directory": "$HOME/"
```

# Default Station Information

This station information is used when you reset the [contest settings](Contest-Settings). The `callsign` field contains the callsign that you are actually using in the contest (for example a club call), while the `operator` field contains your personal callsign. The `locator` field contains your maidenhead locator that is used to calculate the beam direction and distance to other stations.

```
"station": {
	"callsign": "DL0ABC",
	"operator": "DL1ABC",
	"locator": "AA00xx"
}
```

# Default Contest Settings

```
"contest": {
	"name": "Default",
	"qsos_goal": 48,
	"points_goal": 60,
	"multis_goal": 12
}
```

# Radio Configuration

You can configure several radios, the one that is actively used by *Hello Contest* is selected in the main menu (Radio > ...). *Hello Contest* can either use the "Hamlib NET rigctl" protocol (`"type": "hamlib"`) or the TCI protocol (`"type": "tci"`) to connect to the radio.

For each radio, you can define which [keyer hardware](#keyer-hardware-configuration) is used for this radio. If the radio has a keyer that can be used over CAT, use `"keyer": "radio"`. Otherwise just use the name of the keyer hardware configuration.

For TCI radios that can have multiple "TRX", you can select the trx to be used in the radio's "options" section (see the example below). By default the TRX number 0 is used.

```
"radios": [
	{
		"name": "Hamlib Radio (CW over CAT)",
		"type": "hamlib",
		"address": "localhost:4532",
		"keyer": "radio"
	},
	{
		"name": "Hamlib Radio (cwdaemon)",
		"type": "hamlib",
		"address": "localhost:4533",
		"keyer": "local cwdaemon"
	},
	{
		"name": "TCI Radio",
		"type": "tci",
		"address": "localhost:40001",
		"keyer": "radio",
		"options": {
			"trx": "1"
		}
	}
]
```

# Keyer Hardware Configuration

You can configure several keyer hardware. Currently only the type [`cwdaemon`](https://github.com/acerion/cwdaemon) can be used. Support for winkeyer will be added in the future.

```
"keyers": [
	{
		"name": "Local CWDaemon",
		"type": "cwdaemon",
		"address": "localhost:6789"
	}
]
```

# Keyer Settings

These settings are used to initialize the keyer settings of a new contest. If you change the speed or the keyer macros later in the contest, those settings are persisted in the contest log file and used from then on for this contest.

The `parrot_interval_seconds` setting defines the duration of a full interval of the CQ parrot, including the actual CQ message. For example if you set this value to 15, the CQ parrot starts every 15 seconds.

```
"keyer_settings": {
	"wpm": 25,
	"preset": "Default",
	"parrot_interval_seconds": 15
}
```

# Keyer Presets

Keyer presets are a named set of keyer macros for s&p and run working mode. *Hello Contest* currently supports four macros per working mode. You can select the active preset in the [CW macros dialog](Main-Window#cw-macros). If you make any changes to the macros in this dialog, those changes are stored with the contest log file.

```
"keyer_presets": [
	{
		"name": "Default",
		"sp_macros": [
			"{{.MyCall}}",
			"rr {{.MyReport}} {{.MyNumber}} {{.MyXchange}}",
			"tu gl",
			"nr {{.MyNumber}} {{.MyXchange}} {{.MyNumber}} {{.MyXchange}}"
		],
		"run_macros": [
			"cq {{.MyCall}} test",
			"{{.TheirCall}} {{.MyReport}} {{.MyNumber}} {{.MyXchange}}",
			"tu {{.MyCall}} test",
			"nr {{.MyNumber}} {{.MyXchange}} {{.MyNumber}} {{.MyXchange}}"
		]
	}
]
```

The following placeholders can be used:

| Placeholder | Description |
|-|-|
| MyCall | the station callsign |
| MyReport | my report |
| MyNumber | my QSO number, using t for 0 and n for 9 |
| MyXchange | all configured exchange fields concatenated, except report and number |
| MyExchange | all configured exchange fields concatenated, including report and number |
| MyExchanges | all exchange fields as an array, use this placeholder to use functions on a certain exchange field (see below) |
| LastNumber | the QSO number of the last logged QSO, using t for 0 and n for 9 |
| TheirCall | their callsign |

## Formatting Output

*Hello Contest* provides fine grained control over the formatting of a certain exchange value in CW macros.

Example:
`{{index .MyExchanges 1 | pad 3 | cut}}` inserts the value of the **second** exchange field, pads it with three leading zeros and cuts the digits 0 and 9.

You can use the following functions to format the output.

| Function | Description | Example |
|-|-|-|
| index | access a certain exchange value, zero based, use in conjunction with `.MyExchanges` | `index .MyExchanges 1` |
| cut | cut the digits 0 (=t) and 9 (=n) in CW | `cut .MyReport` |
| cutOnly n1 n2... | cut the given digits, for example `cutOnly 1 2 3` will cut the digits 1, 2, and 3 | `cutOnly 1 2 3 .MyNumber` |
| pad length | pad the output with leading zeros to the given length | `pad 3` |

You can concatenate several functions using the pipe (`|`) character, as shown in the first example above.

*Hello Contest* uses the Golang template library. You can find more details about the underlying technology [here](https://pkg.go.dev/text/template).

## Automatic Preset Selection

If you use a [Cabrillo name](https://www.contestcalendar.com/cabnames.php) as preset name, this preset will automatically be selected when you create a new contest log for the corresponding contest.

# Spot Liftime

The default lifetime of a spot. If there are no new spots for a station for this period, the spot is removed from the spot list.

```
"spot_lifetime": "10m"
```

# Spot Sources

You can configure several sources for spots which can be activated in the main menu (Bandmap > ...). Multiple spot sources can be active at the same time.

Spots can be filtered: `"filter": "continent"` accepts only spots from the same continent as the station's callsign, `"filter": "country"` accepts only from the same country.

*Hello Contest* distinguishes between different types of spot sources, where each type has a certain degree of reliability and a color code assigned. When a spot is coming from multiple sources, the color of this spot is determined by its most reliable source.

| Spot Type | Color | Description |
|-|-|-|
| worked | gray | already worked station |
| manual | white | manually marked in the bandmap (Bandmap > Mark in Bandmap) |
| skimmer | fuchsia | a locally running skimmer that only spots stations you can actually hear |
| rbn | yellow | a dx cluster that provides spots from remotely running rbn skimmers |
| cluster | cyan | a dx cluster that provides spots reported by humans |

```
"spot_sources": [
	{
		"name": "Skimmer",
		"type": "skimmer",
		"host_address": "localhost:7373",
		"username": "dl0abc"
	},
	{
		"name": "W3LPL",
		"type": "rbn",
		"host_address": "w3lpl.net:7373",
		"username": "dl0abc",
		"filter": "continent"
	}
]
```

# Listening Port for HamDXMap

*Hello Contest* allows to connect with a locally opened instance of [F5UII's HamDXMap](https://dxmap.f5uii.net/) to show the currently worked station on the map. To activate this feature, set the `ham_dx_map_port` setting and enter the same port number in HamDXMap.

```
"ham_dx_map_port": 17300
```

Be aware that this parameter takes an integer value greater than zero (not a string). If this parameter is not set, or is set to zero, the websocket endpoint will not be started.

# Remote Interface

*Hello Contest* can expose a small HTTP interface that lets other programs trigger
actions and send CW text. This can be used to remote-control the application, e.g.
from a foot switch, a stream deck, or a helper script.

The remote server is configured using the `remote_server` field:

```json
"remote_server": {
    "enabled": true,
    "port": 8383
}
```

For a detailed description see [Remote Interface](Remote-Interface)

# Keybindings

You can configure the keybindings of all actions and override their default shortcut. You only need to include the actions that you want to modify.

```
"keybindings": {
        "entry.clear": "Ctrl+Del",
}
```

| Action ID                       | Name                                                                        | Default Shortcut |
|---------------------------------|-----------------------------------------------------------------------------|------------------|
| bandmap.delete_marker           | Delete the marker on the frequency of the focused VFO                       | Ctrl+Shift+D     |
| bandmap.goto_cq_frequency       | Go to the frequency of the CQ marker                                        | Ctrl+Shift+C     |
| bandmap.goto_highest_value_spot | Go to the spot with the highest predicted value                             | Ctrl+Shift+N     |
| bandmap.goto_nearest_spot       | Go to the spot closest to the current frequency                             | Ctrl+N           |
| bandmap.goto_next_spot_down     | Goto Next Spot Down                                                         | Ctrl+Down        |
| bandmap.goto_next_spot_up       | Goto Next Spot Up                                                           | Ctrl+Up          |
| bandmap.ignore_spot             | Take the value from the spot on the frequency of the focused VFO            | Ctrl+I           |
| bandmap.mark                    | Mark In Bandmap                                                             | Ctrl+M           |
| bandmap.restore_spot            | Give the value back to the ignored spot on the frequency of the focused VFO | Ctrl+Shift+I     |
| bandmap.send_spots_to_tci       | Send Spots to TCI                                                           |                  |
| entry.clear                     | Clear the entry fields                                                      |                  |
| entry.edit_last_qso             | Select the last QSO for editing                                             | Ctrl+L           |
| entry.enable_esm                | Enable ESM                                                                  | Ctrl+Shift+M     |
| entry.focus_vfo1                | Set the focused VFO to VFO 1                                                | F9               |
| entry.focus_vfo2                | Set the focused VFO to VFO 2                                                | F10              |
| entry.goto_entry_field          | Focus the entry field                                                       | Ctrl+E           |
| entry.log_qso                   | Log QSO                                                                     | Ctrl+Return      |
| entry.next_esm_step             | Execute the next ESM step                                                   |                  |
| entry.offer_qtc                 | Offer QTC                                                                   | F5               |
| entry.refresh_prediction        | Refresh the exchange prediction                                             | Ctrl+P           |
| entry.request_qtc               | Request QTC                                                                 | F6               |
| entry.select_best_match         | Select the best matching callsign                                           | Alt+Return       |
| entry.start_parrot              | Start the keyer parrot                                                      | Ctrl+F1          |
| entry.toggle_focused_vfo        | Switch focus between VFO 1 and VFO 2                                        | F8               |
| entry.workmode_run              | Run                                                                         | Ctrl+R           |
| entry.workmode_sp               | SP                                                                          | Ctrl+S           |
| file.config_file                | Open the configuration file in the external editor                          | Ctrl+Shift+.     |
| file.export_adif                | Export the log as ADIF file                                                 |                  |
| file.export_cabrillo            | Export the log as Cabrillo file                                             |                  |
| file.export_callhistory         | Export a call history file based on the contest log                         |                  |
| file.export_csv                 | Export the log as CSV file                                                  |                  |
| file.export_summary             | Export the contest summary                                                  |                  |
| file.new                        | Create a new contest log                                                    |                  |
| file.open                       | Open a contest log                                                          | Ctrl+O           |
| file.open_rules                 | Open Contest Rules Page                                                     |                  |
| file.open_upload                | Open Contest Upload Page                                                    |                  |
| file.quit                       | Quit                                                                        | Ctrl+Q           |
| file.save_as                    | Save As                                                                     |                  |
| file.settings                   | Contest Settings                                                            | Ctrl+.           |
| help.about                      | Show the about dialog                                                       |                  |
| help.sponsors                   | Open the sponsors page in the webbrowser                                    |                  |
| help.wiki                       | Open the manual in the webbrowser                                           |                  |
| keyer.send_macro_1              | Send the keyer macro #1                                                     | F1               |
| keyer.send_macro_2              | Send the keyer macro #2                                                     | F2               |
| keyer.send_macro_3              | Send the keyer macro #3                                                     | F3               |
| keyer.send_macro_4              | Send the keyer macro #4                                                     | F4               |
| keyer.speed_down                | Decrease the keyer speed                                                    | Ctrl+Alt+Down    |
| keyer.speed_up                  | Increase the keyer speed                                                    | Ctrl+Alt+Up      |
| radio.dial_active               | Activate the HamDial device                                                 |                  |
| radio.frequency_down            | Decrease the frequency of the focused VFO                                   | Alt+Down         |
| radio.frequency_up              | Increase the frequency of the focused VFO                                   | Alt+Up           |
| radio.incremental_tuning_down   | Decrease the RIT or XIT offset of the focused VFO                           | Alt+Shift+Down   |
| radio.incremental_tuning_toggle | Toggle the RIT or XIT of the focused VFO                                    | Ctrl+Shift+X     |
| radio.incremental_tuning_up     | Increase the RIT or XIT offset of the focused VFO                           | Alt+Shift+Up     |
| radio.rit_active                | Activate the RIT for the run workmode                                       |                  |
| radio.rit_down                  | Decrease the RIT offset                                                     |                  |
| radio.rit_up                    | Increase the RIT offset                                                     |                  |
| radio.xit_active                | Activate the XIT for the search & pounce workmode                           |                  |
| radio.xit_down                  | Decrease the XIT offset                                                     |                  |
| radio.xit_up                    | Increase the XIT offset                                                     |                  |
| window.show_band_matrix         | Show the band matrix                                                        |                  |
| window.show_clock               | Show the UTC clock                                                          |                  |
| window.show_qsos                | Show the QSOs list                                                          |                  |
| window.show_qtcs                | Show the QTCs list                                                          |                  |
| window.show_rate                | Show the QSO rate                                                           |                  |
| window.show_score_graph         | Show the score graph                                                        |                  |
| window.show_score_table         | Show the score table                                                        |                  |
| window.show_spots               | Show the spots table                                                        |                  |
