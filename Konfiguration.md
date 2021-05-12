Die Konfigurationsdatei ist config.php. In dieser lassen sich Zähler und die Datenbank konfigurieren. Eine Beispielkonfiguration wäre:
```
<?php
	return [
		'zaehler' => [
			'pv_garage' => [
				'displayname' => 'PV Garage',
				'unit' => 'kWh',
			],
			'wasser' => [
				'displayname' => 'Wasser',
				'unit' => 'm³',
			],
			'strom' => [
				'displayname' => 'Strom',
				'unit' => 'kWh',
			],
			'heizung' => [
				'displayname' => 'Heizung',
				'unit' => 'kWh',
			],
			'garten' => [
				'displayname' => 'Garten',
				'unit' => 'kWh',
			],
			'lueftung_heizraum' => [
				'displayname' => 'Lüftung Heizraum',
				'unit' => 'kWh',
			],
			'display_flur' => [
				'displayname' => 'Display Flur',
				'unit' => 'kWh',
			],
			'pv_haus' => [
				'displayname' => 'PV Haus',
				'unit' => 'kWh',
			],
		],
		'timezone' => '2',
		'database' => 'energietest',
		
	];
?>
```

Unter Zaehler werden die einzelnen Zähler konfiguriert. Zuerst kommt der technische Name. Dieser darf keine Leerzeichen und sollte am besten nur Zahlen, Kleinbuchstaben und Unterstriche (_) enthalten. Innerhalb dieses Arrays lassen sich die Einheit (z.B. kWh oder m³) und der Anzeigename (Kann Leerzeichen, Sonderzeichen, .. enthalten) einstellen. Database ist der Name der Datenbank, in der Daten gespeichert werden sollen. Da ich aktuell Probleme mit dem Einstellen der Zeitzone habe, gibt es hierfür auch noch eine Einstellung. 2 Steht in diesem Fall also für +2 Stunden also deutsche Sommerzeit. negative Zahlen funktionieren hier nicht, da es auch nur vorübergehend ist, bis ich eine Lösung dafür finde.

Es muss auch in JEDER python Datei in der Zeile
`client = InfluxDBClient(host='192.168.178.198', port=8086)`
Host und Port definiert werden. Das soll ab dem nächsten Update nicht mehr so sein.