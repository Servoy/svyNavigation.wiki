## Overview

**Table of Contents**

* [Quick Start](#quick-start)
  - [Init the Menu](#init-the-menu)
  - [Init the Navbar](#init-the-navbar)
* [Global Search](#global-search)
* [Navigate API](#navigate-api)

The svyNavigation module provides API and UX patterns for navigation.

This module svyNavigationUX provides ready to use single page navigation templates; is also extensible to allow for custom UI and even other UX patterns.

# Quick Start

Include the module svyNavigationUX as module of your solution.
Navigation templates are available as base forms within the svyNavigationUX  module.

* Create your single page navigation form extending one of the forms available in svyNavigationUX module
* Set the first form to be viewed as the containedForm of the _sidenav _element.
* [Optional] Customize the _navbar _element adding your own brandlogo.

![Extend Nav Template](https://content.screencast.com/users/paronne/folders/Jing/media/00b0dc25-ddd5-43d1-88ef-f9eada55ca0a/2019-11-26_1119.png)

![Single Page Navigation](https://content.screencast.com/users/paronne/folders/Jing/media/627394f5-6a7a-4909-9c7d-b3a7dd2f664c/2019-11-26_1147.png)

### Init the Menu

* Populate the menu items by overriding the base function _loadMenuItems_ and return your menu items list.

```
function loadMenuItems() {
	var menuItems = [];

	/** @type {CustomType<servoyextra-sidenav.MenuItem} */
	var menuItem = new Object();
	menuItem.id = "homeDashboard";
	menuItem.text = "DASHBOARD"
	menuItem.iconStyleClass = "fa fa-th-large";
	menuItems.push(menuItem);

	// Customer page
	menuItem = new Object();
	menuItem.id = "customersTableView";
	menuItem.text = "CUSTOMERS"
	menuItem.iconStyleClass = "fas icon-contacts";
	menuItems.push(menuItem);
		
	// Order page
	menuItem = new Object();
	menuItem.id = "ordersTableView";
	menuItem.text = "ORDERS"
	menuItem.iconStyleClass = "icon-box";
	menuItems.push(menuItem);

        // return the menu items
	return menuItems;
}
```

### Init the Navbar

* Populate the navbar items by overriding the base function _loadNavbarItems_ and return your navbar items list.
* [Optional] Add the INPUT or INPUT_GROUP with itemId DEFAULT_NAVBAR_ACTIONS.SEARCH to enable the default global search.
* Override the onNavbarMenuItemClicked to handle custom actions from the navbar.

```
function loadNavbarItems() {
	var menuItems = [];

        // add default global search
	/** @type {CustomType<bootstrapextracomponents-navbar.menuItem>} */
	var menuItem = elements.navbar.createMenuItem('Search', DEFAULT_NAVBAR_ACTIONS.SEARCH, 'RIGHT');
	menuItem.displayType = 'INPUT_GROUP';
	menuItem.inputButtonStyleClass = "btn-default";
	menuItem.iconName = "fa fa-search";
	menuItems.push(menuItem);

	// user menu item
	menuItem = elements.navbar.createMenuItem('User', 'USER-SETTINGS', 'RIGHT');
	menuItem.displayType = 'MENU_ITEM';
	menuItem.iconName = 'fas fa-user';
	menuItems.push(menuItem);

        // add a sub-item
	var logoutMenuItem = elements.navbar.createMenuItem('Logout', 'LOGOUT');
	menuItem.subMenuItems = [logoutMenuItem];
	menuItems.push(menuItem);

	return menuItems;
}

// handle the custom actions event for the navbar
function onNavbarMenuItemClicked(event, menuItem) {

	switch (menuItem.itemId) {
	case 'LOGOUT':
		scopes.svySecurity.logout();
		break;
	default:
		break;
	}
}
```

# Global Search

The Navbar may include an input field to be used as global search (see Init the Navbar above); the visible can register a listener for a global search trigger, this way the visible form can react to any user input from the search box in Navbar.

Make sure to remove the listener when the form is hidden.

```
function onShow(firstShow, event) {
	// listen for a global search event
	scopes.svyNavigationUX.addGlobalSearchListener(globalSearchListener);
}

function globalSearchListener(searchText) {
	// perform a search
}

function onHide(event) {
	// stop listening when hiding the form
	scopes.svyNavigationUX.removeGlobalSearchListener(globalSearchListener)
	return true
}
```

# Navigate API
