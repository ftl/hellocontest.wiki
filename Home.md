Hello Contest is a simple logging application for ham radio contests for Linux. It is written in Go using [gotk3](https://github.com/gotk3) for the UI. As I'm using this only for CW contests on HF, I have no idea how useful this program is for other modes or higher frequencies. If you have any suggestions, please don't hesitate and create an [issue](https://github.com/ftl/hellocontest/issues/).

# Features

* Enter your contacts simple and fast using the keyboard.
* Use the popular ["enter sends message"](https://github.com/ftl/hellocontest/wiki/Main-Window#enter-sends-message-aka-esm) method to enter your contacts.
* Show the current rate of QSOs, points, and multis in a [comprehensive graphic](https://github.com/ftl/hellocontest/wiki/QSO-Rate).
* Calculate your points, multis, and [score](https://github.com/ftl/hellocontest/wiki/Score) both per band and overall. The calculation is done using the [conval](https://github.com/ftl/conval) library. You can select the contest definition in the [settings dialog](https://github.com/ftl/hellocontest/wiki/Contest-Settings) (File > Settings).
* Send and receive [QTCs](https://github.com/ftl/hellocontest/wiki/QTCs) (for example in the [Worked All Europe DX Contest](https://www.waedc.de/)).
* Export the logbook as [Cabrillo](https://wwrof.org/cabrillo/), [ADIF](http://adif.org), CSV, or call history file.
* Get additional information about the entered callsign from the [DXCC](http://www.country-files.com) and [super check partial](http://supercheckpartial.com) databases, or a call history file.
* Use a call history file from a former contest to predict the exchange for the currently entered callsign.
* Use a dx cluster or a local CW skimmer and show the spotted stations in a [spot list](https://github.com/ftl/hellocontest/wiki/Spots).
* Define different [CW macros](https://github.com/ftl/hellocontest/wiki/Main-Window#cw-macros) for the running and the search&pounce working mode.
* Connect to your transceiver through the [Hamlib network protocol](https://github.com/Hamlib/Hamlib) to keep the band and mode information in sync.
* Use the [Hamlib daemon](https://github.com/Hamlib/Hamlib) or the [cwdaemon](https://github.com/acerion/cwdaemon) to transmit CW macros.
* Show the currently worked station on [F5UII's HamDXMap](https://dxmap.f5uii.net/).

# Ideas for the Future

* Bandscope to visualize spots in the frequency spectrum
* Improve the spot list to focus on the relevant spots
* Proper support for SSB, RTTY and other digital modes
* SO2R
* Real-time score submission to https://www.3830scores.com, http://contest.run, or https://contestonlinescore.com

# Where to go from here?

* [Installation](https://github.com/ftl/hellocontest/wiki/01-‐-Installation)
* [First Steps](https://github.com/ftl/hellocontest/wiki/02-‐-First-Steps)
