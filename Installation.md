## Installation über das Installationsskript

Lade dir das Installationsskript mit 
`wget https://raw.githubusercontent.com/jjk4/energiezaehler/main/install.sh`
herunter und führe es mit
`sudo bash install.sh`
aus. Das Skript fragt dich nun ein paar Dinge, die du beantworten musst:
1. **In welchem Ordner soll sich der Energiezähler befinden?**
    Beispiel: Wenn du **/energie** eingibst, wird der Energiezähler unter http://IP_DEINES_RPI/energie erreichbar sein
2. **Soll eine lokale oder entfernte Datenbank verwendet werden**
    Bei der lokalen Datenbank werden die Daten direkt auf dem Gerät gespeichert, auf dem auch der Energiezähler läuft. Bei einer entfernten Datenbank kann das auch ein anderer Server sein. Dabei musst du aber selbst influxdb installieren und eine Datenbank erstellen
### Bei lokaler Datenbank:
3. **Wie soll die Datenbank heißen?**
    Das ist der Name der Datenbank. du brauchst sie nicht zu erstellen. Das passiert automatisch
### Bei entfernter Datenbank
3. **Gib die IP oder den Hostname des Servers der Datenbank ein**
    Die IP des Servers
4. **Gib den Port des Servers der Datenbank ein**
    Standard: 8086
5. **Erstelle auf dem Server eine Datenbank und gib den Namen der Datenbank ein**
   Name der Datenbank, die du erstellt hast


Das war's. Du kannst jetzt den Energiezähler verwenden und [einrichten](https://github.com/jjk4/energiezaehler/wiki/Konfiguration)