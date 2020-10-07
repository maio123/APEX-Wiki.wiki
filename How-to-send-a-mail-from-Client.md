Link erzeugen 



```
mailto:beispiel@example.org?subject=&PX_SUBCECT.&body=&PX_MAIL_BODY. 

Parameter:
cc = sichtbarer Kopienempfänger
bcc = unsichtbarer Kopienempfänger
subject = Betreff
body = Nachrichtentext

Erster Parameter: ?   restliche: &

```

Empfänger kann weggelassen werden:
```
mailto:?subject=&PX_SUBCECT.&body=&PX_MAIL_BODY. 
```

Wenn man Zeilenumbrüche in body braucht, über Dynamic Action (Javascript):


```
var formattedBody = "&P2_ALERT_NUMBER. \n\n Title:\n&P2_TITLE.\n\n Absract:\n&P2_ABSTRACT.";
var mailToLink = "mailto:?subject=&P2_ALERT_NUMBER.&body=" + encodeURIComponent(formattedBody);
window.location.href = mailToLink;
```

Siehe auch:
[Verweise auf Mailadressen](https://wiki.selfhtml.org/wiki/HTML/Tutorials/Links/Verweise_auf_Mailadressen)