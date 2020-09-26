1.  In `Application Properties`  `Use friendly URLS` aktivieren
2.  Application Alias definieren
3.  Page Aliase definieren

Beipiel URL:
https:\//apex.oracle.com/pls/apex/kuehl/r/mail_test/home?session=700420162944914

| URL Part | Meaning |
| --- | -- |
| kuehl | workspace |
| r | user friendly indicator, kann in den Instance settings / Path Pefix geändert werden |
| mail_test | application alias (or app number if not defined) |
| home  | page alias (or page number if not defined) |


Um die URL einer Seite in PL/SQL immer im richtgen Format zu bekommen:
```plsql
	select apex_page.get_url
	(
	    p_page 	=> 1
	,   p_items 	=> 'P1_X, P1_Y'	
	,   p_values	=> 'somevalue,othervalue'
	) f_url
	from DUAL;

        //oder :
        APEX_UTIL.prepare_url(...)
```

Video:
https://youtu.be/_Bb4awph2Zk
