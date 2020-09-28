1. Shared Folder mit Virtual Box einrichten
2. Installalationsskripte herunterladen und in den shared folxer legen (liegen dann im Ordner "apex")
3. Auf der VM mit dem Terminal in den shared folder/apex gehen
4. Skripte ausführen
   ```
   sqplus 
   sys as sysdba
   passwort

   @apexins.sql SYSAUX SYSAUX TEMP /i/

   (das Skript läuft ca. 10 Minuten)
   ```
 
5. Bilder installieren


   In `/home/oracle/bin` liegt u.a. `ords.sh` zum starten und stoppen des ORDS Services.
   In dem Skript gibt 
   ```
    APEXWARDEFAULT="/home/oracle/ords/ords.war"
   ```
   Auskunft, wo das ords Verzeichnis liegt. Im Unterorder params findet man in den Parametern:
   ```
   standalone.static.images=/u01/userhome/oracle/apex/images
   ```
   der zeigt, wo ORDS die Bilder haben will.
   Dahin kopieren mit:
   
   ```
   cd /shared folder/apex
   cp -r images/ /u01/userhome/oracle/apex/
   ```

6. Problem `REST Data Service 404 Not Found` beim Ausführen einer APEX Anwendung.
 
   Dies konnte dadurch behoben werden, dass in der APEX app user friendly URLS ausgeschaltet wurde (APP Einstellungen). 
    
7. Falls der REST Data Service neu gestartet werden soll:
   
   ```
   cd /home/oracle/bin
   sudo -s
   ./ords.sh start/stop/status/restart
   exit
   ```
