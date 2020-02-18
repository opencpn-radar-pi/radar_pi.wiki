# The toolbar button

The toolbar button shows the state of the radar:

<img src="radar_not_detected.png" width="64" alt="Radar not detected"> = Radar not detected
<img src="radar_standby.png" width="64" alt="Radar standby"> = Radar standby
<img src="radar_transmit.png" width="64" alt="Radar transmit"> = Radar transmitting
<img src="radar_hidden.png" width="64" alt="Radar hidden"> = Radar windows hidden

The action taken when clicking the icon depends on the current state:

* When radar overlay is enabled but the control menu is not shown it shows the control menu.
* Otherwise it toggles the radar windows and overlay off (hidden) or on (shown).

Hiding all radar windows and overlay is useful if you are sailing into a highly complex situation where you want full view of the chart display and not have the distraction of radar windows and paints over your charts. The radar keeps its current settings (it keeps transmitting if this was on) until you un-hide (show) it again.

# The context menu

There are also entries in the _context menu_ for the radar plugin. The context menu is usually accessed by clicking the right mouse button on the chart window.

<img src="radar_context_menu.png" width="171" alt="Radar context menu">

These are:

* Hide radar
* Show radar
* Radar control...

Hide or Show radar should be self-explanatory. If chart overlay is enabled the *Radar control...* button will show the control menu for that radar only. If chart overlay is disabled it will show the control menu(s) for one or two radars.

# The PPI window(s)

<img src="radar_ppi.png" width="497" alt="Radar PPI window">

Up to four classic radar displays, known as Position Plot Indicators (PPI) by professionals, can be shown. You can hide these if so desired (which makes sense only if you enabled the overlay over the chart).
You can resize, move or dock them into the chart display. To close them you use the default OS button on the top of the window. To dock or undock them, open the radar control menu and select ''Windows > Float/Dock PPI''.

The author likes to use two radar ranges with the windows docked on the right side of the display, one above the other. But just try it out to see what you like best.

<img src="radar_ppi_docked.png" width="1323" alt="Radar PPI windows docked">

The PPI window has a *Menu* button that accesses the control menu. If you moved the PPI window since the last time you accessed the control menu the menu will come up immediately above the Menu button on the PPI window.

# The control menu

Every radar has its own *control menu*. If radar overlay is enabled and you have hidden the control menu of the radar assigned to radar overlay, press the toolbar icon to access the control menu. If all else fails you can access this using the context menu on the chart display (_Right mouse button > Radar control ..._)

The control menu only shows those options which are functional for the particular state of the radar, and has various sub-menus.

## The main menu

When the radar is not transmitting the menu looks like this:

<img src="radar_menu_standby.png" width="166" alt="Radar menu (standby)">

|Button|Possible values|Purpose|
|------|---------------|-------|
|Adjust| | Change basic settings such as range, gain, clutter |
|Advanced| |Change advanced settings|
|View| |Picture orientation and trails|
|Cursor| |Information and settings driven by the cursor|
|Guard zones| |Controlling the guard zones|
|Window| |How the PPI or overlay is displayed|
|Timed transmit| |Schedule radar transmission|
|Start/Stop radar|Standby, Transmit|Toggle radar transmit state|

_Note:_ Your radar may not support all shown items, in which case they are not shown in the menu.

_Note:_ Unlike earlier releases, all menu items that your radar supports are always shown. If they cannot be enabled they are shown greyed out.

# Adjust menu

![Adjust menu](radar_menu_adjust.png)

# Advanced menu

![Advanced menu](radar_menu_advanced.png)

# View menu

![View menu](radar_menu_view.png)

# Cursor menu

![Cursor menu](radar_menu_cursor.png)

# Guard zones menu

![Guard zones menu](radar_menu_guard_zones.png)
# Window menu

![Window menu](radar_menu_window.png)

# Timed transmit

![Timed transmit menu](radar_menu_timed_transmit.png)