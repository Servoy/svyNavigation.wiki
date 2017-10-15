## Classes

<dl>
<dt><a href="#NavigationContext">NavigationContext</a></dt>
<dd><p>Custom type which encapsulates the navigation context.</p>
</dd>
<dt><a href="#NavigationItem">NavigationItem</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#validateContextType">validateContextType(contextType)</a></dt>
<dd></dd>
</dl>

<a name="NavigationContext"></a>

## NavigationContext
Custom type which encapsulates the navigation context.



* [NavigationContext](#NavigationContext)
    * [.addNavigationItem(navItem)](#NavigationContext+addNavigationItem)
    * [.getContextID()](#NavigationContext+getContextID) ⇒ <code>String</code>
    * [.getContextType()](#NavigationContext+getContextType) ⇒ <code>String</code>
    * [.getLastNavigationItem()](#NavigationContext+getLastNavigationItem) ⇒ [<code>NavigationItem</code>](#NavigationItem)
    * [.getNavigationItems()](#NavigationContext+getNavigationItems) ⇒ [<code>Array.&lt;NavigationItem&gt;</code>](#NavigationItem)
    * [.getNavigationItemsCount()](#NavigationContext+getNavigationItemsCount) ⇒ <code>Number</code>
    * [.hasNavigationItems()](#NavigationContext+hasNavigationItems) ⇒ <code>Boolean</code>
    * [.removeLastNavigationItem()](#NavigationContext+removeLastNavigationItem) ⇒ [<code>NavigationItem</code>](#NavigationItem)
    * [new NavigationContext(contextType)](#new_NavigationContext_new)


* * *

<a name="NavigationContext+addNavigationItem"></a>

### navigationContext.addNavigationItem(navItem)


| Param | Type |
| --- | --- |
| navItem | [<code>NavigationItem</code>](#NavigationItem) | 


* * *

<a name="NavigationContext+getContextID"></a>

### navigationContext.getContextID() ⇒ <code>String</code>
Gets the unique context ID.

**Returns**: <code>String</code> - The unique context ID.  


* * *

<a name="NavigationContext+getContextType"></a>

### navigationContext.getContextType() ⇒ <code>String</code>
**Returns**: <code>String</code> - one of the NavigationContextType enum values  


* * *

<a name="NavigationContext+getLastNavigationItem"></a>

### navigationContext.getLastNavigationItem() ⇒ [<code>NavigationItem</code>](#NavigationItem)


* * *

<a name="NavigationContext+getNavigationItems"></a>

### navigationContext.getNavigationItems() ⇒ [<code>Array.&lt;NavigationItem&gt;</code>](#NavigationItem)


* * *

<a name="NavigationContext+getNavigationItemsCount"></a>

### navigationContext.getNavigationItemsCount() ⇒ <code>Number</code>


* * *

<a name="NavigationContext+hasNavigationItems"></a>

### navigationContext.hasNavigationItems() ⇒ <code>Boolean</code>


* * *

<a name="NavigationContext+removeLastNavigationItem"></a>

### navigationContext.removeLastNavigationItem() ⇒ [<code>NavigationItem</code>](#NavigationItem)


* * *

<a name="new_NavigationContext_new"></a>

### new NavigationContext(contextType)
**Throws**:

- <code>Error</code> If contextType is not one of the NavigationContextType enum options



| Param | Type | Description |
| --- | --- | --- |
| contextType | <code>String</code> | one of the NavigationContextType enum options |


* * *

<a name="NavigationItem"></a>

## NavigationItem


* [NavigationItem](#NavigationItem)
    * [.getCloseCallbackInfo()](#NavigationItem+getCloseCallbackInfo) ⇒ <code>Object</code>
        * [~res](#NavigationItem+getCloseCallbackInfo..res) : <code>Object</code>
    * [.getCustomData()](#NavigationItem+getCustomData) ⇒ <code>\*</code>
    * [.getFormName()](#NavigationItem+getFormName) ⇒ <code>String</code>
    * [.getText()](#NavigationItem+getText) ⇒ <code>String</code>
    * [.getTooltipText()](#NavigationItem+getTooltipText) ⇒ <code>String</code>
    * [.setCloseCallbackInfo(qualifiedMethodName, [arg])](#NavigationItem+setCloseCallbackInfo)
    * [.setCustomData(customData)](#NavigationItem+setCustomData)
    * [.setFormName(formName)](#NavigationItem+setFormName)
    * [.setText(text)](#NavigationItem+setText)
    * [.setTooltipText(tooltipText)](#NavigationItem+setTooltipText)
    * [new NavigationItem(formName, [text], [tooltipText])](#new_NavigationItem_new)


* * *

<a name="NavigationItem+getCloseCallbackInfo"></a>

### navigationItem.getCloseCallbackInfo() ⇒ <code>Object</code>
**Returns**: <code>Object</code> - The close callback information or null if a close callback is to assigned.  


* * *

<a name="NavigationItem+getCloseCallbackInfo..res"></a>

#### getCloseCallbackInfo~res : <code>Object</code>


* * *

<a name="NavigationItem+getCustomData"></a>

### navigationItem.getCustomData() ⇒ <code>\*</code>


* * *

<a name="NavigationItem+getFormName"></a>

### navigationItem.getFormName() ⇒ <code>String</code>
Gets the name of the form associated with this navigation item.



* * *

<a name="NavigationItem+getText"></a>

### navigationItem.getText() ⇒ <code>String</code>


* * *

<a name="NavigationItem+getTooltipText"></a>

### navigationItem.getTooltipText() ⇒ <code>String</code>


* * *

<a name="NavigationItem+setCloseCallbackInfo"></a>

### navigationItem.setCloseCallbackInfo(qualifiedMethodName, [arg])


| Param | Type | Description |
| --- | --- | --- |
| qualifiedMethodName | <code>String</code> | If null will clear the close callback information, otherwise must be a fully qualified method name (e.g. form.formname.methodname or scope.scopename.methodname). |
| [arg] | <code>Object</code> | Argument which should be passed to the close callback. |


* * *

<a name="NavigationItem+setCustomData"></a>

### navigationItem.setCustomData(customData)


| Param | Type |
| --- | --- |
| customData | <code>\*</code> | 


* * *

<a name="NavigationItem+setFormName"></a>

### navigationItem.setFormName(formName)
Sets the name of the form associated with this navigation item.



| Param | Type |
| --- | --- |
| formName | <code>String</code> | 


* * *

<a name="NavigationItem+setText"></a>

### navigationItem.setText(text)


| Param | Type |
| --- | --- |
| text | <code>String</code> | 


* * *

<a name="NavigationItem+setTooltipText"></a>

### navigationItem.setTooltipText(tooltipText)


| Param | Type |
| --- | --- |
| tooltipText | <code>String</code> | 


* * *

<a name="new_NavigationItem_new"></a>

### new NavigationItem(formName, [text], [tooltipText])


| Param | Type |
| --- | --- |
| formName | <code>String</code> | 
| [text] | <code>String</code> | 
| [tooltipText] | <code>String</code> | 


* * *

<a name="NavigationContextType"></a>

## NavigationContextType

**Properties**

| Name | Default |
| --- | --- |
| Standard | <code>STANDARD</code> | 
| Dialog | <code>DIALOG</code> | 
| ModalDialog | <code>ModalDialog</code> | 


* * *

<a name="validateContextType"></a>

## validateContextType(contextType)
**Throws**:

- <code>Error</code> if the contextType is not specified or is not one of the NavigationContextType enum options



| Param | Type | Description |
| --- | --- | --- |
| contextType | <code>String</code> | one of the NavigationContextType enum options |


* * *

