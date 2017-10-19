## Classes

<dl>
<dt><a href="#NavigationController">NavigationController</a></dt>
<dd></dd>
<dt><a href="#NavigationHandler">NavigationHandler</a></dt>
<dd><p>Used as interface for objects which can handle navigation requests (e.g. shell or main forms, etc.) to perform the actual opening, docking, closing, etc. of application forms.</p>
</dd>
</dl>

<a name="NavigationController"></a>

## NavigationController


* [NavigationController](#NavigationController)
    * [.closeContext(navigationContext)](#NavigationController+closeContext) ⇒ <code>Boolean</code>
    * [.closeCurrentForm(navigationContext)](#NavigationController+closeCurrentForm) ⇒ <code>Boolean</code>
    * [.contextIsRegistered(context)](#NavigationController+contextIsRegistered) ⇒ <code>Boolean</code>
    * [.getContextById(contextId)](#NavigationController+getContextById) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
    * [.getFormInstanceContext(formInstanceName)](#NavigationController+getFormInstanceContext) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
        * [~context](#NavigationController+getFormInstanceContext..context) : <code>scopes.svyNavigationModel.NavigationContext</code>
    * [.openInExistingContext(navigationContext, navigationItem, [replaceCurrentItem], [addToRecentList])](#NavigationController+openInExistingContext) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
    * [.openInNewDialogContext(navigationItem, useModalDialog, [addToRecentList])](#NavigationController+openInNewDialogContext) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
    * [.openInNewStandardContext(navigationItem, [addToRecentList])](#NavigationController+openInNewStandardContext) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>
    * [.registerFormInstance(formInstanceName, context)](#NavigationController+registerFormInstance)
    * [.unregisterFormInstance(formInstanceName)](#NavigationController+unregisterFormInstance)
    * [new NavigationController(handler)](#new_NavigationController_new)


* * *

<a name="NavigationController+closeContext"></a>

### navigationController.closeContext(navigationContext) ⇒ <code>Boolean</code>


| Param | Type |
| --- | --- |
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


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

<a name="NavigationController+getContextById"></a>

### navigationController.getContextById(contextId) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>


| Param | Type |
| --- | --- |
| contextId | <code>String</code> | 


* * *

<a name="NavigationController+getFormInstanceContext"></a>

### navigationController.getFormInstanceContext(formInstanceName) ⇒ <code>scopes.svyNavigationModel.NavigationContext</code>


| Param | Type |
| --- | --- |
| formInstanceName | <code>String</code> | 


* * *

<a name="NavigationController+getFormInstanceContext..context"></a>

#### getFormInstanceContext~context : <code>scopes.svyNavigationModel.NavigationContext</code>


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

<a name="NavigationController+registerFormInstance"></a>

### navigationController.registerFormInstance(formInstanceName, context)


| Param | Type |
| --- | --- |
| formInstanceName | <code>String</code> | 
| context | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="NavigationController+unregisterFormInstance"></a>

### navigationController.unregisterFormInstance(formInstanceName)


| Param | Type |
| --- | --- |
| formInstanceName | <code>String</code> | 


* * *

<a name="new_NavigationController_new"></a>

### new NavigationController(handler)


| Param | Type |
| --- | --- |
| handler | [<code>NavigationHandler</code>](#NavigationHandler) | 


* * *

<a name="NavigationHandler"></a>

## NavigationHandler
Used as interface for objects which can handle navigation requests (e.g. shell or main forms, etc.) to perform the actual opening, docking, closing, etc. of application forms.



* [NavigationHandler](#NavigationHandler)
    * [.closeContext(navigationContext)](#NavigationHandler+closeContext) ⇒ <code>Boolean</code>
    * [.closeCurrentForm(navigationContext)](#NavigationHandler+closeCurrentForm) ⇒ <code>Boolean</code>
    * [.openFormInApplication(navigationItem, navigationContext, navigationController)](#NavigationHandler+openFormInApplication)
    * [.openFormInDialog(navigationItem, navigationContext, navigationController)](#NavigationHandler+openFormInDialog)
    * [.openFormInModalDialog(navigationItem, navigationContext, navigationController)](#NavigationHandler+openFormInModalDialog)


* * *

<a name="NavigationHandler+closeContext"></a>

### navigationHandler.closeContext(navigationContext) ⇒ <code>Boolean</code>
Closes the specified context along with all forms currently opened in it.



| Param | Type |
| --- | --- |
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="NavigationHandler+closeCurrentForm"></a>

### navigationHandler.closeCurrentForm(navigationContext) ⇒ <code>Boolean</code>
Closes the current/active form which is loaded in the specified context.



| Param | Type |
| --- | --- |
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 


* * *

<a name="NavigationHandler+openFormInApplication"></a>

### navigationHandler.openFormInApplication(navigationItem, navigationContext, navigationController)
**Throws**:

- <code>Error</code> If the form could not be opened.



| Param | Type |
| --- | --- |
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 
| navigationController | [<code>NavigationController</code>](#NavigationController) | 


* * *

<a name="NavigationHandler+openFormInDialog"></a>

### navigationHandler.openFormInDialog(navigationItem, navigationContext, navigationController)
**Throws**:

- <code>Error</code> If the form could not be opened.



| Param | Type |
| --- | --- |
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 
| navigationController | [<code>NavigationController</code>](#NavigationController) | 


* * *

<a name="NavigationHandler+openFormInModalDialog"></a>

### navigationHandler.openFormInModalDialog(navigationItem, navigationContext, navigationController)
**Throws**:

- <code>Error</code> If the form could not be opened.



| Param | Type |
| --- | --- |
| navigationItem | <code>scopes.svyNavigationModel.NavigationItem</code> | 
| navigationContext | <code>scopes.svyNavigationModel.NavigationContext</code> | 
| navigationController | [<code>NavigationController</code>](#NavigationController) | 


* * *

