Der Datenimport ist nicht für absolute Anfänger geeignet. Es wird in einer späteren Version noch die Möglichkeit geben, die Daten direkt grafisch per Webinterface zu setzen.

***

Daten können von energiesparkonto.de importiert werden. 
Dazu müssen sie zuerst dort exportiert werden. Das geht folgendermaßen:

Dann muss die Datei ins Webverzeichnis (/var/www/html/energie) kopiert werden.
Um die Daten dann in die Datenbank zu schreiben,  mit `cd /var/www/html/energie` ins Verzeichnis wechseln und dann folgendes eingeben: 

`sudo -u www-data python3 energiesparkonto.py localhost 8086 file.csv zähler`

Dabei ist localhost und 8086 der Host/die IP und der Port der Datenbank. Wenn bei der Installation "lokal" gewählt wurde, ist es wie hier localhost und 8086. Zähler ist der technische Name des Zählers. File.csv ist der Name der Datei. Nach wenigen Sekunden ist der Datenimport fertig. Damit die Daten auch zu 100% korrekt angezeigt werden, muss evtl. noch auf Zwischenberechnungen warten, die nach jetzigem Stand einmal am Tag um 12 Uhr stattfinden.