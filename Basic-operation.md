# The toolbar button

The toolbar button shows the state of the radar:

<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_not_detected.png" width="64" alt="Radar not detected"> = Radar not detected
<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_standby.png" width="64" alt="Radar standby"> = Radar standby
<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_transmit.png" width="64" alt="Radar transmit"> = Radar transmitting
<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_hidden.png" width="64" alt="Radar hidden"> = Radar windows hidden

The action taken when clicking the icon depends on the current state:

* When radar overlay is enabled but the control menu is not shown it shows the control menu.
* Otherwise it toggles the radar windows and overlay off (hidden) or on (shown).

Hiding all radar windows and overlay is useful if you are sailing into a highly complex situation where you want full view of the chart display and not have the distraction of radar windows and paints over your charts. The radar keeps its current settings (it keeps transmitting if this was on) until you un-hide (show) it again.

# The context menu

There are also two entries in the control menu for the radar plugin. The context menu is usually accessed by clicking the right mouse button on the chart window.

<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_context_menu.png" width="171" alt="Radar context menu">

These are:

* Hide radar
* Show radar
* Radar control...

Hide or Show radar should be self-explanatory. If chart overlay is enabled the *Radar control...* button will show the control menu for that radar only. If chart overlay is disabled it will show the control menu(s) for one or two radars.

# The PPI window(s)

<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_ppi.png" width="497" alt="Radar PPI window">

Either one or two classic radar displays, known as Position Plot Indicators (PPI) by professionals, can be shown. You can hide these if so desired (which makes sense only if you enabled the overlay over the chart).
You can resize, move or dock them into the chart display. To close them you use the default OS button on the top of the window. To dock them, drag them to the side or bottom of the chart window and wait for a colored rectangle to be drawn over the chart.

The author likes to use two radar ranges with the windows docked on the right side of the display, one above the other. But just try it out to see what you like best.

<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_ppi_docked.png" width="1323" alt="Radar PPI windows docked">

The PPI window has a *Menu* button that accesses the control menu. If you moved the PPI window since the last time you accessed the control menu the menu will come up immediately above the Menu button on the PPI window.

# The control menu

Every radar (again, in the case of a 4G you can have two) has its own *control menu*. If radar overlay is enabled and you have hidden the control menu of the radar assigned to radar overlay, press the toolbar icon to access the control menu. If all else fails you can access this using the context menu on the chart display (_Right mouse button > Radar control ..._)

The control menu only shows those options which are functional for the particular state of the radar, and has various sub-menus.

## The main menu

When the radar is not transmitting the menu looks like this:

<img src="https://raw.githubusercontent.com/canboat/BR24radar_pi/master/wiki/radar_menu_standby.png" width="166" alt="Radar menu (standby)">

|Button|Possible values|Purpose|
|------|---------------|-------|
|Standby/Transmit|Standby, Transmit|Toggle radar transmit state|
|Show/hide window|Show window(s), Hide window(s), Show other window|Show or hide the PPI windows|
|Overlay|Off, On, Radar A, Radar B|Toggles radar overlay over chart|
|Timed Transmit|Off, <x> mins|Chooses time that radar is in standby and then automatically transmits again|
|Info| | Show information dialog|

## TODO - Full main menu when transmitting

## TODO -- all other menus