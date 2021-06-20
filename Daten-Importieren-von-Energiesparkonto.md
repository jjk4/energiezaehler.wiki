Der Datenimport ist nicht für absolute Anfänger geeignet. Es wird in einer späteren Version noch die Möglichkeit geben, die Daten direkt grafisch per Webinterface zu importieren.

***

Daten können von energiesparkonto.de importiert werden. 
Dazu müssen sie zuerst dort exportiert werden. Das geht folgendermaßen:
Zunächst geht man auf die entsprechende Seite (Stromseite, Wasserseite, ...) und wählt unter "Meinen Verbrauch entragen" den Punkt "Hier können Sie Daten importieren oder exportieren"

![](https://jojokorpi.ddns.net/wordpress/wp-content/uploads/2021/05/2021-05-25-10.54.24-www.energiesparkonto.de-7c6539aed2a9.png)

Im darauffolgenden Menü wählt man "Exportieren", seinen gewünschten Zähler und "Mac/Unix". Nachdem man auf Ausführen geklickt hat, wird die Datei heruntergeladen, die im nächsten Schritt auf dem Energiezähler hochgeladen wird.

![](https://jojokorpi.ddns.net/wordpress/wp-content/uploads/2021/05/2021-05-25-10.54.52-www.energiesparkonto.de-f22336dccc5e.png)


***

Die Datei muss ins Webverzeichnis (/var/www/html/energie) kopiert werden.
Um die Daten dann in die Datenbank zu schreiben,  mit `cd /var/www/html/energie` ins Verzeichnis wechseln und dann folgendes eingeben: 

`sudo -u www-data python3 energiesparkonto.py localhost 8086 datenbank benutzername passwort file.csv zähler`

Dabei ist localhost und 8086 der Host/die IP und der Port der Datenbank. Wenn bei der Installation "lokal" gewählt wurde, ist es wie hier localhost und 8086. Datenbank ist die Datenbank. Benutzername und Passwort sollten klar sein. Diese MÜSSEN angegeben werden. Wenn die Datenbank keinen Passwortschutz hat, ist es egal, was dort angegeben wird, aber es MUSS etwas stehen. Zähler ist der technische Name des Zählers. File.csv ist der Name der Datei. Nach wenigen Sekunden ist der Datenimport fertig. Damit die Daten auch zu 100% korrekt angezeigt werden, muss evtl. noch auf Zwischenberechnungen warten, die nach jetzigem Stand einmal am Tag um 12 Uhr stattfinden.