*Hello Contest* also allows to log sent and received QTCs. To enable this feature, check the box "QTCs" in the settings dialog's **Contest** section under *Operation Mode*. The feature is automatically enabled if you choose a contest definition that allows QTCs (for example the [Worked All Europe DX Contest](https://www.waedc.de/)).

<!-- screenshot (WAEDC): the "contest" area in the contest settings dialog with the "Enable QTCs" checkbox checked and highlighted -->
![QTC Settings](./screenshots/contest_settings_qtc_waedc.png)

When QTCs are enabled, 
- you see a list of all sent and received QTCs in the main window below the logged QSOs,
- you can open the [Send QTCs](#sending-qtcs) dialog using the `F5` function key, or *Edit > Send QTCs* in the main menu,
- you can open the [Receive QTCs](#receiving-qtcs) dialog using the `F6` function key, or *Edit > Receive QTCs* in the main menu,
- when entering a callsign in the main window, you see the number of sent/received QTCs of this station next to its predicted QSO value
- the score table shows the logged QTCs per band in a separate column,
- the spots table shows the sent and received QTCs of a station in a separate column,
- the logged QTCs are exported in the Cabrillo format.

# QTCs Table

<!-- screenshot (WAEDC): the QTCs table filled with example QTCs from the WAEDC -->
![QTCs table](./screenshots/qtcs_table_filled_waedc.png)

The QTCs table view lists all QTCs that were sent or received during the current contest.

# Sending QTCs

As callsign of the recipient, the callsign of the last QSO is used by default. If you want to send QTCs to a different station, enter the callsign into the *Their Callsign* field of the main window before opening the *Send QTCs* dialog.

To open the *Send QTCs* dialog, press the `F5` key or select *Edit > Send QTCs* in the main menu. *Hello Contest* automatically prepares a list of QTCs (max. 10) for sending.

<!-- screenshot (WAEDC): the QTC dialog in "send" mode filled with example data -->
![Send QTC Dialog](./screenshots/send_qtcs_waedc.png)

The process of sending QTCs consists of four steps:
1. offering the QTCs
2. sending the header
3. sending the QTCs
4. concluding the QTC series by logging it

You can navigate through this process, either by using the buttons in the dialog, or by using the following keys:
- `Return` exexutes the next step in the process: send confirmation -> send the header -> send the QTC -> log the QTC series
- `=` repeats the last CW transmission
- `ESC` stops the CW keyer immediately
- `ESC ESC` stops the CW keyer and closes the dialog without logging the QTC series

# Receiving QTCs

As callsign of the sender, the callsign of the last QSO is used by default. If you want to receive QTCs from a different station, enter the callsign into the *Their Callsign* field of the main window before opening the *Receive QTCs* dialog.

To open the *Receive QTCs* dialog, press the `F6` key or select *Edit > Receive QTCs* in the main menu

<!-- screenshot (WAEDC): the QTC dialog in "receive" mode filled with example data -->
![Receive QTC Dialog](./screenshots/receive_qtcs_waedc.png)

The process of receiving QTCs consists of four steps:
1. requesting the QTCs
2. entering the header
3. entering the QTCs
4. concluding the QTC series by logging it

You can navigate through this process, either by using the buttons in the dialog, or by using the following keys:
- `Return` exexutes the next step in the process: send the request -> confirm readiness -> confirm the header -> confirm the QTC -> log the QTC series
- `?` sends *AGN* to request the repetition of the last information
- `=` repeats the last CW transmission
- `ESC` stops the CW keyer immediately
- `ESC ESC` stops the CW keyer and closes the dialog without logging the QTC series
