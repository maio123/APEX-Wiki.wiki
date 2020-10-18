Show Page Success Message:
```
apex.message.showPageSuccess('Success!');
```

Show an inline Item Error Message:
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

Trigger a document event that can be cought by a custom event handler:

```
$(document).trigger('my_important_event');
``` 