The Spots window shows a list of spotted stations on a specific band. You can use several sources for spots, including DX clusters, the [reverse beacon network](https://reversebeacon.net/), a locally running skimmer (for example [SDC](http://www.lw-sdc.com/) or [CWSkimmer](https://www.dxatlas.com/CwSkimmer/), or even add a station manually to the list (Bandmap > Mark in Bandmap, Ctrl+M).

# Setting Up the Spot List

1. Configure at least one spot source in the configuration file, as described in [Configuration, Spot Sources](https://github.com/ftl/hellocontest/wiki/Configuration#spot-sources).
2. Activate the spot source in the Bandmap menu.

![menu bandmap](https://github.com/ftl/hellocontest/assets/340928/5ccfaaab-12e3-493a-add1-6a49e4aec532)

You can activate multiple spot sources. The Spots list will show the spots from all active sources.

# Band Selection

Above the list there is a row of buttons for all the bands that the current contest is running on.

![spots band selection](https://github.com/ftl/hellocontest/assets/340928/b2065b3a-c039-4588-8935-3419de49dd58)

A single click on one of the buttons switches the spot list to this band, the band of the VFO stays the same. A colored marker on the top of the band buttons indicates, which band is currently visible.

A double click on one of the buttons switches the VFO and the spot list to this band. A black marker on the bottom of the band buttons indicates, which band is currently active.

On each band button there are indicators for the number of the currently spotted number of points and multis on this band. The biggest numbers of points and multis are additionally marked with color to catch the eye.

# Frequency Indicator

The first column of the spot list uses the following indicators to highlight some special entries:

| Indicator | Meaning |
| --- | --- |
| H | spot with the highest value, tune to this spot with `Ctrl+Shift+N` |
| > | currently selected spot |
| &#124; | spots within proximity of the current frequency |
| N | spot closest to but within proximity to the current frequency, tune to this spot with `Ctrl+N` |

# Spot Colors

Hello Contest distinguishes between different types of spot sources, where each type has a certain degree of reliability and a color code assigned. When a spot is coming from multiple sources, the color of this spot is determined by its most reliable source.

![spots colors](https://github.com/ftl/hellocontest/assets/340928/60eac309-b70d-4439-afc5-bce00be2e454)

| Spot Type | Color | Screenshot Example | Description |
|-|-|-|-|
| worked | gray | PA0ABC | already worked station |
| manual | white | G0ABC | manually marked in the bandmap (Bandmap > Mark in Bandmap) |
| skimmer | fuchsia | DA0HQ | a locally running skimmer that only spots stations you can actually hear |
| rbn | yellow | DA0BCC | a dx cluster that provides spots from remotely running rbn skimmers |
| cluster | cyan | W1WA | a dx cluster that provides spots reported by humans |

See also [Configuration, Spot Sources](https://github.com/ftl/hellocontest/wiki/Configuration#spot-sources).