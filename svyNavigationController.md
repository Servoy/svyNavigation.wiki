## Classes

<dl>
<dt><a href="#NavigationController">NavigationController</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#NavigationHandler">NavigationHandler()</a></dt>
<dd></dd>
<dt><a href="#closeContext">closeContext(navigationContext)</a> ⇒ <code>Boolean</code></dt>
<dd><p>Closes the specified context along with all forms currently opened in it.</p>
</dd>
<dt><a href="#closeCurrentForm">closeCurrentForm(navigationContext)</a> ⇒ <code>Boolean</code></dt>
<dd><p>Closes the current/active form which is loaded in the specified context.</p>
</dd>
<dt><a href="#openFormInApplication">openFormInApplication(navigationItem, navigationContext)</a></dt>
<dd></dd>
<dt><a href="#openFormInDialog">openFormInDialog(navigationItem, navigationContext)</a></dt>
<dd></dd>
<dt><a href="#openFormInModalDialog">openFormInModalDialog(navigationItem, navigationContext)</a></dt>
<dd></dd>
</dl>

<a name="NavigationController"></a>

## NavigationController


* [NavigationController](#NavigationController)
    * [.closeCurrentForm(navigationContext)](#NavigationController+closeCurrentForm) ⇒ <code>Boolean</code>
    * [.contextIsRegistered(context)](#NavigationController+contextIsRegistered) ⇒ <code>Boolean</code>
    * [.openInExistingContext(navigationContext, navigationItem, [replaceCurrentItem], [addToRecentList])](#NavigationController+openInExistingContext) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
    * [.openInNewDialogContext(navigationItem, useModalDialog, [addToRecentList])](#NavigationController+openInNewDialogContext) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
    * [.openInNewStandardContext(navigationItem, [addToRecentList])](#NavigationController+openInNewStandardContext) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
    * [new NavigationController(handler)](#new_NavigationController_new)


* * *

<a name="NavigationController+closeCurrentForm"></a>

### navigationController.closeCurrentForm(navigationContext) ⇒ <code>Boolean</code>


| Param | Type |
| --- | --- |
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="NavigationController+contextIsRegistered"></a>

### navigationController.contextIsRegistered(context) ⇒ <code>Boolean</code>


| Param | Type |
| --- | --- |
| context | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="NavigationController+openInExistingContext"></a>

### navigationController.openInExistingContext(navigationContext, navigationItem, [replaceCurrentItem], [addToRecentList]) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
**Returns**: <code>scopes.svyNavigationModel.NavigationContext</code> - The context in which the item was opened or null if the item could not be opened. Note that the result context may be different from the specified input one.  


| Param | Type |
| --- | --- |
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| [replaceCurrentItem] | <code>Boolean</code> | 
| [addToRecentList] | <code>Boolean</code> | 


* * *

<a name="NavigationController+openInNewDialogContext"></a>

### navigationController.openInNewDialogContext(navigationItem, useModalDialog, [addToRecentList]) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
**Returns**: <code>scopes.svyNavigationModel.NavigationContext</code> - The context in which the item was opened or null if the item could not be opened.  


| Param | Type |
| --- | --- |
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| useModalDialog | <code>Boolean</code> | 
| [addToRecentList] | <code>Boolean</code> | 


* * *

<a name="NavigationController+openInNewStandardContext"></a>

### navigationController.openInNewStandardContext(navigationItem, [addToRecentList]) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
**Returns**: <code>scopes.svyNavigationModel.NavigationContext</code> - The context in which the item was opened or null if the item could not be opened.  


| Param | Type |
| --- | --- |
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| [addToRecentList] | <code>Boolean</code> | 


* * *

<a name="new_NavigationController_new"></a>

### new NavigationController(handler)


| Param | Type |
| --- | --- |
| handler | [<code>NavigationHandler</code>](#NavigationHandler) | 


* * *

<a name="NavigationHandler"></a>

## NavigationHandler()


* * *

<a name="closeContext"></a>

## closeContext(navigationContext) ⇒ <code>Boolean</code>
Closes the specified context along with all forms currently opened in it.



| Param | Type |
| --- | --- |
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="closeCurrentForm"></a>

## closeCurrentForm(navigationContext) ⇒ <code>Boolean</code>
Closes the current/active form which is loaded in the specified context.



| Param | Type |
| --- | --- |
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="openFormInApplication"></a>

## openFormInApplication(navigationItem, navigationContext)
**Throws**:

- <code>Error</code> If the form could not be opened.



| Param | Type |
| --- | --- |
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="openFormInDialog"></a>

## openFormInDialog(navigationItem, navigationContext)
**Throws**:

- <code>Error</code> If the form could not be opened.



| Param | Type |
| --- | --- |
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="openFormInModalDialog"></a>

## openFormInModalDialog(navigationItem, navigationContext)
**Throws**:

- <code>Error</code> If the form could not be opened.



| Param | Type |
| --- | --- |
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

