## Functions

<dl>
<dt><a href="#closeContext">closeContext(navigationContext)</a> ⇒ <code>Boolean</code></dt>
<dd></dd>
<dt><a href="#closeCurrentForm">closeCurrentForm(navigationContext)</a> ⇒ <code>Boolean</code></dt>
<dd></dd>
<dt><a href="#contextIsRegistered">contextIsRegistered(context)</a> ⇒ <code>Boolean</code></dt>
<dd></dd>
<dt><a href="#getContextById">getContextById(contextId)</a> ⇒ <code>scopes.svyNavigationModel.NavigationContext</code></dt>
<dd></dd>
<dt><a href="#getDefaultController">getDefaultController()</a> ⇒ <code>scopes.svyNavigationController.NavigationController</code></dt>
<dd></dd>
<dt><a href="#getFormInstanceContext">getFormInstanceContext(formInstanceName)</a> ⇒ <code>scopes.svyNavigationModel.NavigationContext</code></dt>
<dd></dd>
<dt><a href="#hasDefaultController">hasDefaultController()</a> ⇒ <code>Boolean</code></dt>
<dd></dd>
<dt><a href="#initializeDefaultController">initializeDefaultController(handler)</a></dt>
<dd></dd>
<dt><a href="#openInExistingContext">openInExistingContext(navigationContext, navigationItem, [replaceCurrentItem], [addToRecentList])</a> ⇒ <code>scopes.svyNavigationModel.NavigationContext</code></dt>
<dd></dd>
<dt><a href="#openInNewDialogContext">openInNewDialogContext(navigationItem, useModalDialog, [addToRecentList])</a> ⇒ <code>scopes.svyNavigationModel.NavigationContext</code></dt>
<dd></dd>
<dt><a href="#openInNewStandardContext">openInNewStandardContext(navigationItem, [addToRecentList])</a> ⇒ <code>scopes.svyNavigationModel.NavigationContext</code></dt>
<dd></dd>
<dt><a href="#registerFormInstance">registerFormInstance(formInstanceName, context)</a></dt>
<dd></dd>
<dt><a href="#unregisterFormInstance">unregisterFormInstance(formInstanceName)</a></dt>
<dd></dd>
</dl>

<a name="closeContext"></a>

## closeContext(navigationContext) ⇒ <code>Boolean</code>


| Param | Type |
| --- | --- |
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="closeCurrentForm"></a>

## closeCurrentForm(navigationContext) ⇒ <code>Boolean</code>


| Param | Type |
| --- | --- |
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="contextIsRegistered"></a>

## contextIsRegistered(context) ⇒ <code>Boolean</code>


| Param | Type |
| --- | --- |
| context | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="getContextById"></a>

## getContextById(contextId) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>


| Param | Type |
| --- | --- |
| contextId | <code>String</code> | 


* * *

<a name="getDefaultController"></a>

## getDefaultController() ⇒ <code>scopes.svyNavigationController.NavigationController</code>


* * *

<a name="getFormInstanceContext"></a>

## getFormInstanceContext(formInstanceName) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>


| Param | Type |
| --- | --- |
| formInstanceName | <code>String</code> | 


* * *

<a name="hasDefaultController"></a>

## hasDefaultController() ⇒ <code>Boolean</code>


* * *

<a name="initializeDefaultController"></a>

## initializeDefaultController(handler)


| Param | Type |
| --- | --- |
| handler | <code>scopes.svyNavigationController.NavigationHandler</code> | 


* * *

<a name="openInExistingContext"></a>

## openInExistingContext(navigationContext, navigationItem, [replaceCurrentItem], [addToRecentList]) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
**Returns**: <code>scopes.svyNavigationModel.NavigationContext</code> - The context in which the item was opened or null if the item could not be opened. Note that the result context may be different from the specified input one.  


| Param | Type |
| --- | --- |
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| [replaceCurrentItem] | <code>Boolean</code> | 
| [addToRecentList] | <code>Boolean</code> | 


* * *

<a name="openInNewDialogContext"></a>

## openInNewDialogContext(navigationItem, useModalDialog, [addToRecentList]) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
**Returns**: <code>scopes.svyNavigationModel.NavigationContext</code> - The context in which the item was opened or null if the item could not be opened.  


| Param | Type |
| --- | --- |
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| useModalDialog | <code>Boolean</code> | 
| [addToRecentList] | <code>Boolean</code> | 


* * *

<a name="openInNewStandardContext"></a>

## openInNewStandardContext(navigationItem, [addToRecentList]) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
**Returns**: <code>scopes.svyNavigationModel.NavigationContext</code> - The context in which the item was opened or null if the item could not be opened.  


| Param | Type |
| --- | --- |
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| [addToRecentList] | <code>Boolean</code> | 


* * *

<a name="registerFormInstance"></a>

## registerFormInstance(formInstanceName, context)


| Param | Type |
| --- | --- |
| formInstanceName | <code>String</code> | 
| context | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="unregisterFormInstance"></a>

## unregisterFormInstance(formInstanceName)


| Param | Type |
| --- | --- |
| formInstanceName | <code>String</code> | 


* * *

