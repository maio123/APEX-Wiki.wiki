1. Add a normal link column with the desired page link
1. Add an invisible column that contains conditionally the icon used for the link 
1. Use the column conditionaly containing the icon as `Link Text` value in the link column    
  
Example:

_Only the user that created the comment should be able to open it for editing._

Region SQL:

```
select 
  remark_id
, case when CREATED_BY = :APP_USER then '<img src="#IMAGE_PREFIX#app_ui/img/icons/apex-edit-pencil.png" class="apex-edit-pencil" alt="Edit">' end link_display   
, alert_id
, text as remark
, created_by
from PVI_REMARKS
where alert_id = :P2_ID
order by created_at 
;

```

Link column
```
REMARK_ID
```
Link Text
```
#LINK_DISPLAY#
```

Important: 

Unset `Escape Special Characters` for column `LINK_DISPLAY`.