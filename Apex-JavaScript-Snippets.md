### Show Page Success Message:
```
apex.message.showPageSuccess('Success!');
```

### Show an inline Item Error Message:
```
apex.message.clearErrors();

apex.message.showErrors([
 {
   type: 'error'
 , location: 'inline'
 , pageItem: 'P7_RAISE_PCT'
 , message: $v('P7_ERROR')
 , unsafe: false   
 } 
]);
```

### Trigger a document event that can be cought by a custom event handler:

```
$(document).trigger('my_important_event');
``` 

### Set Value in dynamic JavaScript action:

```
Action = Set Value
Set Type = JavaScript Expression
JavaScript Expression = this.triggeringElement.dataset.ename
Affected Elemets:
Selection Type : Item(s)
Item(s): P7_ENAME
```

Das Triggering Element ist dabei als Report Column/ Plain Text/ Wert Null.
Column Formatting / HTML Expression:

```
<button type="button" **data-ename="#ENAME#"** data-empno="#EMPNO#" 
class="give_raise_js t-Button t-Button--icon t-Button--hot t-Button--small t-Button--stretch t-Button--iconLeft">
<span aria-hidden="true" class="t-Icon t-Icon--left fa fa-dollar"></span>Give Raise</button>

```

Also `data-ename`wird mit `this.triggeringElement.dataset.ename`angesprochen.

Die Click Action auf dem Report Button kann mit Dynymic Action / Event = Click / Selection Type = jQuery Selector /
**jQuery Selector = .give_raise_js** / Event Scope = **Dynamic** (damit das Event auch nach nem Nachladen der Region noch funktioniert)
abgefangen werden.
 
## Show Loading Animation

Wenn asynchrone Aktion stattfindet:

Start:
```
var $wp = apex.widget.waitPopup()
```
Ende:
```
$wp.remove()
```
Über dynamische Aktionen auführen.  
Wenn man auf Page Reload wartet, dann reichtt 
```
$wp = apex.widget.waitPopup()
```
Nach dem Reload verschwindet die Animation.