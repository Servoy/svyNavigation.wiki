## Functions

<dl>
<dt><a href="#back">back()</a> ⇒ <code>scopes.svyNavigation.NavigationItem</code></dt>
<dd><p>Goes back one step in the navigation history from the current position</p>
</dd>
<dt><a href="#clearHistory">clearHistory()</a></dt>
<dd><p>Clears the history</p>
</dd>
<dt><a href="#getHistory">getHistory()</a> ⇒ <code>[ &#x27;Array&#x27; ].&lt;scopes.svyNavigation.NavigationItem&gt;</code></dt>
<dd><p>Returns the history of navigation items</p>
</dd>
<dt><a href="#getHistoryIndex">getHistoryIndex()</a> ⇒ <code>Number</code></dt>
<dd><p>Returns the current index when navigating through the history or -1, when not navigating</p>
</dd>
<dt><a href="#getNavigationItemFromHistory">getNavigationItemFromHistory(id)</a> ⇒ <code>scopes.svyNavigation.NavigationItem</code></dt>
<dd><p>Returns the item with the given ID from the history stack when found and null otherwise</p>
</dd>
<dt><a href="#hasNext">hasNext()</a> ⇒ <code>Boolean</code></dt>
<dd><p>Returns <code>true</code> when a historyNext can be performed</p>
</dd>
<dt><a href="#hasPrevious">hasPrevious()</a> ⇒ <code>Boolean</code></dt>
<dd><p>Returns <code>true</code> when a historyBack can be performed</p>
</dd>
<dt><a href="#next">next()</a> ⇒ <code>scopes.svyNavigation.NavigationItem</code></dt>
<dd><p>Goes forward one step in the navigation history from the current position</p>
</dd>
<dt><a href="#removeItemFromHistory">removeItemFromHistory(itemToRemove)</a></dt>
<dd></dd>
<dt><a href="#setMaxHistoryLength">setMaxHistoryLength(historyLength)</a></dt>
<dd><p>Sets the maximum number of items held in the navigation history
A maximum number of -1 means there is no limit to the number of items in the history</p>
</dd>
</dl>

<a name="back"></a>

## back() ⇒ <code>scopes.svyNavigation.NavigationItem</code>
Goes back one step in the navigation history from the current position



* * *

<a name="clearHistory"></a>

## clearHistory()
Clears the history



* * *

<a name="getHistory"></a>

## getHistory() ⇒ <code>[ &#x27;Array&#x27; ].&lt;scopes.svyNavigation.NavigationItem&gt;</code>
Returns the history of navigation items



* * *

<a name="getHistoryIndex"></a>

## getHistoryIndex() ⇒ <code>Number</code>
Returns the current index when navigating through the history or -1, when not navigating



* * *

<a name="getNavigationItemFromHistory"></a>

## getNavigationItemFromHistory(id) ⇒ <code>scopes.svyNavigation.NavigationItem</code>
Returns the item with the given ID from the history stack when found and null otherwise



| Param | Type |
| --- | --- |
| id | <code>String</code> | 


* * *

<a name="hasNext"></a>

## hasNext() ⇒ <code>Boolean</code>
Returns <code>true</code> when a historyNext can be performed



* * *

<a name="hasPrevious"></a>

## hasPrevious() ⇒ <code>Boolean</code>
Returns <code>true</code> when a historyBack can be performed



* * *

<a name="next"></a>

## next() ⇒ <code>scopes.svyNavigation.NavigationItem</code>
Goes forward one step in the navigation history from the current position



* * *

<a name="removeItemFromHistory"></a>

## removeItemFromHistory(itemToRemove)


| Param | Type |
| --- | --- |
| itemToRemove | <code>scopes.svyNavigation.NavigationItem</code> | 


* * *

<a name="setMaxHistoryLength"></a>

## setMaxHistoryLength(historyLength)
Sets the maximum number of items held in the navigation history
A maximum number of -1 means there is no limit to the number of items in the history



| Param | Type |
| --- | --- |
| historyLength | <code>Number</code> | 


* * *

