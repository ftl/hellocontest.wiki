The configuration is stored in file `~/.config/hamradio/hellocontest.json`. If the file is missing when Hello Contest is started, it is automatically created and filled with a default configuration.

## Default Directory for Logfiles

```
"log_directory": "$HOME/"
```

## Station Information

```
"station": {
	"callsign": "DL0ABC",
	"operator": "DL1ABC",
	"locator": "AA00zz"
}
```

## Default Contest Settings

```
"contest": {
	"name": "Default",
	"qsos_goal": 48,
	"points_goal": 60,
	"multis_goal": 12
}
```

## Radio Configuration

```
"radios": [
	{
		"name": "Hamlib Radio",
		"type": "hamlib",
		"address": "localhost:4532",
		"keyer": "local cwdaemon",
		"options": null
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

## Keyer Hardware Configuration

```
"keyers": [
	{
		"name": "Local CWDaemon",
		"type": "cwdaemon",
		"address": "localhost:6789"
	}
],

## Keyer Settings

```
"keyer_settings": {
	"wpm": 25,
	"preset": "Default",
},
```

## Keyer Presets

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
],
```

## Spot Liftime

```
"spot_lifetime": "10m",
```

## Spot Sources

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