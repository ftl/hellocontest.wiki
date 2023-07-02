Hello Contest is a simple logging application for ham radio contests for Linux. It is written in Go using [gotk3](https://github.com/gotk3) for the UI. As I'm using this only for CW contests on HF, I have no idea how useful this program is for other modes or higher frequencies. If you have any suggestions, please don't hesitate and create an [issue](https://github.com/ftl/hellocontest/issues/).

# Features

* Calculate points, multis, and score per band and in total. The calculation is done using the [conval](https://github.com/ftl/conval) library. You can select the contest definition in the settings dialog (File > Settings).
* Show the current rate of QSOs, points, and multis in a comprehensive graphic.
* Show the course of points and multis over time per band.
* Get additional information about the entered callsign from the [DXCC](http://www.country-files.com) and [super check partial](http://supercheckpartial.com) databases, or a call history file.
* Use a call history file from a former contest to predict the exchange for the currently entered callsign.
* Connect to a dx cluster or a local CW skimmer and show the spotted stations in a spot list.
* Forward the spots to the spectrum view of your radio, if it supports the [TCI protocol](https://github.com/maksimus1210/TCI).
* Define different CW macros for the running and the search&pounce working mode.
* Connect to your transceiver through the [Hamlib network protocol](https://github.com/Hamlib/Hamlib) or the [TCI protocol](https://github.com/maksimus1210/TCI) to keep the band and mode information in sync.
* Use the [Hamlib daemon](https://github.com/Hamlib/Hamlib), the [TCI protocol](https://github.com/maksimus1210/TCI), or the [cwdaemon](https://github.com/acerion/cwdaemon) to transmit CW macros.
* Export the logbook as [Cabrillo](https://wwrof.org/cabrillo/), [ADIF](http://adif.org), CSV, or call history.

# Ideas for the Future

* Bandscope to visualize spots in the frequency spectrum
* Improve the spot list to focus on the relevant spots
* Proper support for RTTY and other digital modes
* Support for QTCs
* SO2R
* Real-time score submission to https://www.3830scores.com, http://contest.run, or https://contestonlinescore.com
* Enter Sends Message

# Where to go from here?

* [Installation](https://github.com/ftl/hellocontest/wiki/Installation)
* [First Steps](https://github.com/ftl/hellocontest/wiki/First-Steps)
