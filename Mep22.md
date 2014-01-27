.. contents:: Table of Contents

.. author:: Federico Ariza

.. date:: January 7, 2014

Status
------
**Progress**


Branches and Pull requests
--------------------------

Previous work
 * https://github.com/matplotlib/matplotlib/pull/1849
 * https://github.com/matplotlib/matplotlib/pull/2557
 * https://github.com/matplotlib/matplotlib/pull/2465

Pull Requests:
 * Removing the NavigationToolbar classes https://github.com/matplotlib/matplotlib/pull/2740 **CLOSED**
 * Keeping the NavigationToolbar classes https://github.com/matplotlib/matplotlib/pull/2759

Abstract
--------

The main goal of this MEP is to make it easier to modify (add, change, remove) the way the user interacts with the figures.

The user interaction with the figure is deeply integrated within the Canvas and Toolbar. Making extremely difficult to do any modification.

This MEP proposes the separation of this interaction into Toolbar, Navigation and Tools to provide independent access and reconfiguration.

This approach will make easier to create and share tools among users. In the far future, we can even foresee a kind of Marketplace for `Tools` where the most popular can be added into the main distribution.

Detailed description
--------------------

The reconfiguration of the Toolbar is complex, most of the time it requires a custom backend.

The creation of custom Tools sometimes interferes with the Toolbar, as example see https://github.com/matplotlib/matplotlib/issues/2694 also the shortcuts are hardcoded and again not easily modifiable https://github.com/matplotlib/matplotlib/issues/2699

The proposed solution is to take the actions out of the `Toolbar` and the shortcuts out of the `Canvas`.
This actions and shortcuts will be in the form of `Tools`.

A new class `Navigation` will be the bridge between the events from the `Canvas` and `Toolbar` and redirect them to the appropiate `Tool`.

At the end the user interaction will be divided into three classes:

 * NavigationBase: This class is instantiated for each FigureManager and connect the all user interactions with the Tools
 * ToolbarBase: This existing class is relegated only as a GUI access to Tools.
 * ToolBase: Is the basic definition of Tools.


Implementation
--------------

### ToolBase(object)

Tools can have a graphical representation as the `SubplotTool` or not even be present in the Toolbar as `Quit`

The `ToolBase` has the following class attributes for configuration at definition time

 * keymap = None: Key(s) to be used to activate the tool
 * position = None: Where is it positionned in the toolbar. -1 = at the end, None = Not in the toolbar
 * description = None: Small description of the tool
 * name = None: Short string that is used as reference (ID)
 * image = None: Image that is used in the toolbar
 * toggle = False: Is a toggleable tool
 * persistent = False: Does the instance of the tool is keept alive after it's use
 * cursor = None: Cursor to use when the tool is active

The following instance attributes are setted at instantiation:
 * figure
 * navigation

**Methods**
 * activate(self, event): Called at instantiation, this is the main method.

**Available Tools**
 * ToolQuit
 * ToolEnableAllNavigation
 * ToolEnableNavigation
 * ToolToggleGrid
 * ToolToggleFullScreen
 * ToolToggleYScale
 * ToolToggleXScale
 * ToolHome
 * ToolBack
 * ToolForward
 * SaveFigureBase


### ToolPersistentBase(ToolBase)

The main difference between `ToolPersistentBase` and `ToolBase` is that it doesn't call `activate` at instantiation. It is called everytime the tool is **activated**

`ToolPersistentBase` add the following methods
 * unregister(self, *args): Unregisters `self` from navigation tool instances

**Available Tools**
 * ConfigureSubplotsBase

### ToolToggleBase(ToolPersistentBase)

The **Toggleable** Tools, can capture keypress, mouse moves, and mouse button press

It defines the following methods
 * deactivate(self, event): Called when the tool is untoggled

The following methods are defined and called if the tool locks the event from navigation by calling self.navigation.movelock/presslock/releaselock/keypresslock
 * mouse_move(self, event): Receives the motion_notify event
 * press(self, event): Receives the button_press event
 * release(self, event): Receives the button_release event
 * key_press(self, event): Receilves the key_press event

**Available Tools**
 * ToolZoom
 * ToolPan

### NavigationBase


Defines the following attributes
 * canvas: 
 * toolbar: Instance of the toolbar or None
 * views: Stack of view limits
 * positions: Stack of positions
 * keypresslock: Lock for the key_press_event
 * movelock: Lock for the motion_notify_event
 * presslock: Lock for the button_press_event
 * releaselock: Lock for the button_release_event
 * canvaslock: Lock for the canvas drawing

Defines the following new/modified methods
 * unregister(self, name): Removes the instance associated with `name` from the persistent tools
 * remove_tool(self, name): Removes tool from the navigation control
 * add_tool(self, callback_class): Add a tool to the Navigation
 * toolbar_callback(self, name): Called by the toolbar when button associated with `name` is pressed
 * list_tools(self): List the available tools with corresponding keymaps
 * active_toggle(self): **Property** The currently toggled tool or None
 * instances(self): **Property** dictionary with the persistent tools instances that are registered
 * get_tool_keymap(self, name): Return a list of keys that are associated with the tool
 * set_tool_keymap(self, name, *keys): Set the keys for the given tool
 * click_tool(self, name): convenient method to programatically click on Tools

Methods from old NavigationToolbarBase
 * update(self)
 * release(self, event)
 * press(self, event)
 * draw(self)
 * dynamic_update(self)
 * set_cursor(self, cursor)
 * update_view(self)
 * push_current(self)
 * draw_rubberband(self, event, x0, y0, x1, y1)

### ToolbarBase


The basic methods are
 * add_toolitem(self, name, description, image_file, position, toggle): Add a toolitem to the toolbar
 * add_separator(self, pos): Add a separator to the toolbar
 * set_message(self, s): (From old NavigationToolbar)
 * toggle(self, name, callback=False): Toggle a toggle button, if callback==False don't call navigation.toolbar_callback when toggling the button
 * remove_toolitem(self, name): Remove toolitem from toolbar
 * move_toolitem(self, pos_ini, pos_fin): Move a toolitem from pos_ini to pos_fin
 * set_toolitem_visibility(self, name, visible): Toggle the visibility of a toolitem


Backward compatibility
----------------------

For backward compatibility added a 'navigation' key to `rcsetup.validate_toolbar`, that is used for Navigation classes instantiation instead of the NavigationToolbar classes

With this parameter, it makes it transparent to anyone using the exisiting backends.


Alternatives
------------





