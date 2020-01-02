## Classes

<dl>
<dt><a href="#NavigationItem">NavigationItem</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#addNavigationListener">addNavigationListener(listener)</a></dt>
<dd></dd>
<dt><a href="#createNavigationItem">createNavigationItem([formName], [text], [tooltipText])</a> ⇒ <code><a href="#NavigationItem">NavigationItem</a></code></dt>
<dd><p>Creates a NavigationItem object to the given formName</p>
</dd>
<dt><a href="#getCurrentItem">getCurrentItem()</a> ⇒ <code><a href="#NavigationItem">NavigationItem</a></code></dt>
<dd></dd>
<dt><a href="#getVersion">getVersion()</a> ⇒ <code>String</code></dt>
<dd><p>Gets the version of this module</p>
</dd>
<dt><a href="#open">open(itemOrID, [dataToShow], [dataSelectionType])</a> ⇒ <code>Boolean</code></dt>
<dd><p>Opens the navigation item. 
If the item already exists in the stack, then all items after the specified item are closed
beforeClose event will be fired allowing a chance to react or cancel
afterOpen will fire allowing UIs to update</p>
</dd>
<dt><a href="#removeNavigationListener">removeNavigationListener(listener)</a> ⇒ <code>Boolean</code></dt>
<dd></dd>
</dl>

<a name="NavigationItem"></a>

## NavigationItem


* [NavigationItem](#NavigationItem)
    * [.getCustomData()](#NavigationItem+getCustomData) ⇒ <code>\*</code>
    * [.getFormName()](#NavigationItem+getFormName) ⇒ <code>String</code>
    * [.getID()](#NavigationItem+getID) ⇒ <code>String</code>
    * [.getText()](#NavigationItem+getText) ⇒ <code>String</code>
    * [.getTooltipText()](#NavigationItem+getTooltipText) ⇒ <code>String</code>
    * [.setCustomData(customData)](#NavigationItem+setCustomData) ⇒ [<code>NavigationItem</code>](#NavigationItem)
    * [.setFormName(formName)](#NavigationItem+setFormName) ⇒ [<code>NavigationItem</code>](#NavigationItem)
    * [.setText(text)](#NavigationItem+setText) ⇒ [<code>NavigationItem</code>](#NavigationItem)
    * [.setTooltipText(tooltipText)](#NavigationItem+setTooltipText) ⇒ [<code>NavigationItem</code>](#NavigationItem)
    * [.stringify()](#NavigationItem+stringify)
    * [new NavigationItem([formName], [text], [tooltipText])](#new_NavigationItem_new)


* * *

<a name="NavigationItem+getCustomData"></a>

### navigationItem.getCustomData() ⇒ <code>\*</code>

**Example**  
```js
<pre>
function onShow() {
  // get the current navigation item
   var item = scopes.svyNavigation.getCurrentItem();
   var customData = item.getCustomData();
   if (customData && customData.filter) {
      var filter = customData.filter;
      foundset.addFoundSetFilterParam(filter.dataprovider, filter.operator, filter.values);
      foundset.loadRecords();
   }
}
</pre>
```

* * *

<a name="NavigationItem+getFormName"></a>

### navigationItem.getFormName() ⇒ <code>String</code>
Gets the name of the form associated with this navigation item.



* * *

<a name="NavigationItem+getID"></a>

### navigationItem.getID() ⇒ <code>String</code>


* * *

<a name="NavigationItem+getText"></a>

### navigationItem.getText() ⇒ <code>String</code>


* * *

<a name="NavigationItem+getTooltipText"></a>

### navigationItem.getTooltipText() ⇒ <code>String</code>


* * *

<a name="NavigationItem+setCustomData"></a>

### navigationItem.setCustomData(customData) ⇒ [<code>NavigationItem</code>](#NavigationItem)


| Param | Type |
| --- | --- |
| customData | <code>\*</code> | 

**Example**  
```js
<pre>
var item = new scopes.svyNavigation.NavigationItem("ordersTableView");
item.setCustomData({ filter: { dataprovider: "orderdate", operator: "between", values: [startDate, endDate] } });
scopes.svyNavigation.open(item);
</pre>
```

* * *

<a name="NavigationItem+setFormName"></a>

### navigationItem.setFormName(formName) ⇒ [<code>NavigationItem</code>](#NavigationItem)
Sets the name of the form associated with this navigation item.



| Param | Type |
| --- | --- |
| formName | <code>String</code> | 


* * *

<a name="NavigationItem+setText"></a>

### navigationItem.setText(text) ⇒ [<code>NavigationItem</code>](#NavigationItem)


| Param | Type |
| --- | --- |
| text | <code>String</code> | 


* * *

<a name="NavigationItem+setTooltipText"></a>

### navigationItem.setTooltipText(tooltipText) ⇒ [<code>NavigationItem</code>](#NavigationItem)


| Param | Type |
| --- | --- |
| tooltipText | <code>String</code> | 


* * *

<a name="NavigationItem+stringify"></a>

### navigationItem.stringify()


* * *

<a name="new_NavigationItem_new"></a>

### new NavigationItem([formName], [text], [tooltipText])


| Param | Type |
| --- | --- |
| [formName] | <code>String</code> | 
| [text] | <code>String</code> | 
| [tooltipText] | <code>String</code> | 


* * *

<a name="NAVIGATION_EVENT"></a>

## NAVIGATION\_EVENT

**Properties**

| Name | Default | Description |
| --- | --- | --- |
| BEFORE_CLOSE | <code>before-close</code> | register for navigation event to listen for this event (@see addNavigationListener) beforeClose event will be fired before navigating allowing a chance to react or cancel |
| AFTER_OPEN | <code>after-open</code> | register for navigation event to listen for this event (@see addNavigationListener) afterOpen event will be fired when a navigation item has been opened; react to the after_open event to implement your navigation |


* * *

<a name="NAVIGATION_SELECTION_TYPE"></a>

## NAVIGATION\_SELECTION\_TYPE
Enumeration for the data selection type specified in the open function. 
The chosen selection type is passed to the open function [open](@link open) [afterOpen](@link afterOpen) and needs to be implemented accordingly. The Default value is LOAD_RECORDS


**See**: open(itemOrId, dataToShow, dataSelectionType)  
**Properties**

| Name | Default | Description |
| --- | --- | --- |
| LOAD_RECORDS | <code>load-records</code> | This is the DEFAULT selection type. Will run foundset.loadRecords(dataToShow) on the form to be shown.<br/> Load records into the form's foundset. If you load a relation into this foundset, then this foundset will not be a related foundset,  it will not automatically update its state of records are updated or added that belong to that relation.  It will only be a snapshot of that related foundsets state.  Foundset filter params are copied over from the source foundset and are merged with the existing filters on this foundset. |
| SET_FOUNDSET | <code>set-foundset</code> | Can be used only when the dataToShow is of type JSFoundSet. Will run controller.loadRecords(dataToShow) for the target form.<br/> Replace the default form's foundset with setting the (related) foundset into the form. The form will no longer share the default foundset with forms of the same datasource, use loadAllRecords to restore the default foundset. This will really update the foundset instance itself of the form, so now existing foundset is altered just the new foundset is shown.  When the form uses a seperate foundset, foundset filter params are copied over from the source foundset and are merged with the existing filters. |
| SELECT_RECORD | <code>select-record</code> | Can be used only when the dataToShow is a JSRecord. Selects the record with the given pk in the foundset even if the record is not loaded in foundset yet.  <b>Warning</b>: can be very expensive, as the entire foundset may needs to be loaded. Returns false if the record cannot be found in the entire foundset. |
| FORCE_SELECT_RECORD | <code>force-select-record</code> | Can be used only when the dataToShow is a JSRecord. Selects the record with the given pk in the foundset even if the record is not loaded in foundset yet.  <b>Warning</b>: can be very expensive, as the entire foundset may needs to be loaded. Returns false if the record cannot be found in the entire foundset. If the record is not present in the foundset will force the selection by loading all records into the foundset. If there are active foundset or table filters these won't be removed, they will still apply. |


* * *

<a name="addNavigationListener"></a>

## addNavigationListener(listener)


| Param | Type |
| --- | --- |
| listener | <code>function</code> | 

**Example**  
```js
<pre> // register for navigation event
scopes.svyNavigation.addNavigationListener(onOpen);

function onOpen(event) {
	var type = event.getEventType();
	if (type == scopes.svyNavigation.NAVIGATION_EVENT.AFTER_OPEN) {
		var item = event.getNavigationItem();
		var formName = item.getFormName();
		var dataToShow = event.getDataToShow();
		var dataSelectionType = event.getDataSelectionType();
		
		// get the form instance
		var form = forms[formName];
		
		switch (dataSelectionType) {
		case scopes.svyNavigation.NAVIGATION_SELECTION_TYPE.LOAD_RECORDS:
		// load the given data into the foundset form
		if (dataToShow instanceof JSFoundSet) {
			// load the passed foundset into the form's foundset
			form.foundset.loadRecords(dataToShow);
		} else if (dataToShow instanceof QBSelect) {
			// load the QBSelect into the form's foundset
			form.foundset.loadRecords(dataToShow);
		} else if (dataToShow instanceof JSRecord) {
			// load the record into the form's foundset
			scopes.svyDataUtils.loadRecords(form.foundset, dataToShow.getPKs());
		}
		break;
		case scopes.svyNavigation.NAVIGATION_SELECTION_TYPE.SET_FOUNDSET:
			form.controller.loadRecords(dataToShow);
			break;
		default:
			break;
		}
		
		// show the form
		application.showForm(form);
	} else if (event.getEventType() == scopes.svyNavigation.NAVIGATION_EVENT.BEFORE_CLOSE) {
     // cancel navigation if there are pending edits to be saved
     if (databaseManager.getEditedRecords().length) {
         return false;   // or ask in a dialog
     }
 }
	return true;
}

</pre>
```

* * *

<a name="createNavigationItem"></a>

## createNavigationItem([formName], [text], [tooltipText]) ⇒ [<code>NavigationItem</code>](#NavigationItem)
Creates a NavigationItem object to the given formName



| Param | Type |
| --- | --- |
| [formName] | <code>String</code> | 
| [text] | <code>String</code> | 
| [tooltipText] | <code>String</code> | 


* * *

<a name="getCurrentItem"></a>

## getCurrentItem() ⇒ [<code>NavigationItem</code>](#NavigationItem)


* * *

<a name="getVersion"></a>

## getVersion() ⇒ <code>String</code>
Gets the version of this module

**Returns**: <code>String</code> - the version of the module using the format Major.Minor.Revision  


* * *

<a name="open"></a>

## open(itemOrID, [dataToShow], [dataSelectionType]) ⇒ <code>Boolean</code>
Opens the navigation item. 
If the item already exists in the stack, then all items after the specified item are closed
beforeClose event will be fired allowing a chance to react or cancel
afterOpen will fire allowing UIs to update



| Param | Type | Description |
| --- | --- | --- |
| itemOrID | [<code>NavigationItem</code>](#NavigationItem) \| <code>String</code> |  |
| [dataToShow] | <code>JSRecord</code> \| <code>JSFoundSet</code> \| <code>QBSelect</code> | The data to show for the given navigation item. The data is passed to the afterOpen event |
| [dataSelectionType] | <code>String</code> | Determine the type of selection in the target navigation item with the given dataToShow [NAVIGATION_SELECTION_TYPE](#NAVIGATION_SELECTION_TYPE) enumeration options. The chosen selection type is passed to the afterOpen and needs to be implemented accordingly. Default NAVIGATION_SELECTION_TYPE.LOAD_RECORDS |

**Example**  
```js
<pre>//open a form
var item = new scopes.svyNavigation.NavigationItem(formName);
scopes.svyNavigation.open(item);

//open an item and pass data selection
var item = new scopes.svyNavigation.NavigationItem(formName);
scopes.svyNavigation.open(item,foundset.getSelectedRecord(),scopes.svyNavigation.NAVIGATION_SELECTION_TYPE.LOAD_RECORDS);

// open a form and pass custom data
var item = new scopes.svyNavigation.NavigationItem("ordersTableView");
item.setCustomData({ filter: { dataprovider: "orderdate", operator: "between", values: [startDate, endDate] } });
scopes.svyNavigation.open(item);
</pre>
```

* * *

<a name="removeNavigationListener"></a>

## removeNavigationListener(listener) ⇒ <code>Boolean</code>


| Param | Type |
| --- | --- |
| listener | <code>function</code> | 

**Example**  
```js
<pre>
scopes.svyNavigation.removeNavigationListener(onOpen);
</pre>
```

* * *

