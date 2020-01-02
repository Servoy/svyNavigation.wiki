## Functions

<dl>
<dt><a href="#addGlobalSearchListener">addGlobalSearchListener(listener)</a></dt>
<dd></dd>
<dt><a href="#getVersion">getVersion()</a> ⇒ <code>String</code></dt>
<dd><p>Gets the version of this module</p>
</dd>
<dt><a href="#removeGlobalSearchListener">removeGlobalSearchListener(listener)</a></dt>
<dd></dd>
<dt><a href="#triggerGlobalSearch">triggerGlobalSearch(searchText)</a></dt>
<dd></dd>
</dl>

<a name="addGlobalSearchListener"></a>

## addGlobalSearchListener(listener)


| Param | Type |
| --- | --- |
| listener | <code>function</code> | 

**Example**  
```js
<pre>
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
}</pre>
```

* * *

<a name="getVersion"></a>

## getVersion() ⇒ <code>String</code>
Gets the version of this module

**Returns**: <code>String</code> - the version of the module using the format Major.Minor.Revision  


* * *

<a name="removeGlobalSearchListener"></a>

## removeGlobalSearchListener(listener)


| Param | Type |
| --- | --- |
| listener | <code>function</code> | 

**Example**  
```js
<pre>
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
}</pre>
```

* * *

<a name="triggerGlobalSearch"></a>

## triggerGlobalSearch(searchText)


| Param | Type |
| --- | --- |
| searchText | <code>String</code> | 


* * *

