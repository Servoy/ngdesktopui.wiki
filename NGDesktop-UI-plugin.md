Welcome to the **ngdesktopui** wiki! This wiki provides comprehensive documentation to using the **ngdesktopui** web service. This service works with the NGDesktop Client as a bridge to execute client side calls dealing with UI from Servoy.


# Getting Started
First import the service using one of the release [binaries](https://github.com/Servoy/ngdesktopui/releases) or via Servoy's Web Package Manager.

# Example Usage

The following code snippet is create a sample menu for NGDesktop:

`
plugins.ngdesktopui.removeAllMenus();
plugins.ngdesktopui.addMenu("Menu_0");
plugins.ngdesktopui.addMenu("Menu_1");
plugins.ngdesktopui.addMenu("Menu_2");
	
plugins.ngdesktopui.addMenuItem("Menu_1", "Menuitem_0", callbackFunction);
plugins.ngdesktopui.addMenuItem("Menu_1", "Menuitem_1", callbackFunction);	
plugins.ngdesktopui.addMenuItem("Menu_1", "Menuitem_2", callbackFunction);
plugins.ngdesktopui.addSeparator("Menu_1");
plugins.ngdesktopui.addMenuItem("Menu_1", "Menuitem_3", callbackFunction);
plugins.ngdesktopui.addCheckBox("Menu_1", "CheckBox_1", true, callbackFunction);
plugins.ngdesktopui.addCheckBox("Menu_1", "CheckBox_2", false, callbackFunction);
plugins.ngdesktopui.addRadioButton("Menu_1", "Radio_1", false, callbackFunction);
plugins.ngdesktopui.addRadioButton("Menu_1", "Radio_2", true, callbackFunction);`


# API Documentation 

## Method Summary
### addMenu
Add new menu to existing menubar

**Params**
Type | Name | Summary | Required
--- | --- | --- | ---
string | menuName | Menu name to add | Required

### insertMenu
### removeMenu
### getMenuIndexByName
### getMenuNameByIndex
### getMenuCount
### addMenuItem
### insertMenuItem
### removeMenuItem
### removeMenuItemByIndex
### getMenuItemsCount
### removeAllMenuItems
### removeAllMenus
### setMenuBarVisibility
### addCheckBox
### addRadioButton
i### nsertCheckBox
### insertRadioButton
### addSeparator
### insertSeparator
