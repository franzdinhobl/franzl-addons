## 2.1.6

**Wallbox nicht erreichbar.** Bevor ich dir das melde, frage ich die Wallbox noch
einmal ab. Ist sie inzwischen wieder da, kommt keine Mitteilung mehr. Lädt dein Auto
gerade, melde ich mich weiter sofort.

## 2.1.5

**Ladestand beim Laden.** Bei VW, Audi, Škoda, SEAT, Cupra und Bentley bleibt der
Ladestand jetzt während des ganzen Ladens sichtbar. Bisher galt er nach einer
knappen Stunde oft als unbekannt.

**Auto steht länger.** Fährt und lädt dein Auto ein paar Tage nicht, melde ich das
nicht mehr als Störung.

## 2.1.4

**VW, Audi, Škoda, SEAT, Cupra und Bentley.** VW hat am 28. Dezember die
Anmeldung umgestellt, seitdem kam kein neuer Ladestand mehr. Ich melde mich jetzt
auf dem neuen Weg an.

**Geräte werden richtig erkannt.** Beim Hinzufügen ordne ich Sonne, Stromspeicher,
Netz und Verbrauch bei vielen Marken jetzt richtig zu. Zeigt ein schon
eingerichtetes Gerät falsche Werte, füg es einmal neu hinzu.

**SolarEdge mit Stromspeicher.** Lädt der Speicher aus der Sonne, zählt das jetzt
zum Solarstrom. Das gilt auch für Anlagen, die schon eingerichtet sind.

**Laden stoppen.** Start und Stopp funktionieren jetzt auch an Wallboxen, die in
Home Assistant keinen Schalter zum Ein- und Ausschalten haben.

## 2.1.3

**Schont den Rechner, auf dem ich laufe.** Bleibe ich einmal hängen, häufen sich
keine Prüfungen mehr im Speicher an. Home Assistant startet mich in diesem Fall
von selbst neu; den Schalter dafür (Watchdog) schalte ich einmal ein, danach
gehört er dir.

**Hauptsicherung und Bezugsgrenze.** Leistung aus dem Stromspeicher zähle ich nur
noch, solange sie wirklich kommt. Auch eine Ladesteckdose auf „Offen“ und eine
Wärmepumpe, die nur an oder aus kann, machen jetzt Platz. Fällt Home Assistant
aus, rechne ich den letzten bekannten Verbrauch deiner Geräte weiter mit.

**Weniger Schalten.** Wärmepumpe, Steckdosen, Filterpumpe und Heizstufen warten an
der Grenze ihre Pause ab. Lädt dein Auto auf der kleinsten Stufe, bricht eine
kurze Lücke am Netzzähler das Laden nicht mehr ab.

**Poolheizung.** Zieht die Pumpe keinen Strom, wartet die Heizung von Versuch zu
Versuch länger.

**Klimaanlage.** Fehlt die Raumtemperatur länger als eine Viertelstunde, schalte
ich einen Lauf, den ich gestartet habe, wieder ab.

**Schneller bei langsamem Home Assistant.** Die App zeigt deine Geräte sofort,
fehlende Werte kommen nach. Lange Berichte öffnen schneller.

## 2.1.2

**Speicherleistung und Hausverbrauch bleiben sichtbar.** Bei manchen Anlagen
fehlten diese Werte seit 2.1 stundenlang, obwohl alle Geräte gesendet haben.
Der Fehler ist behoben.

**Tage mit Messlücken sind gekennzeichnet.** Fehlt an einem Tag ein Teil der
Messung, steht das dabei, und der Tag verfälscht keine Vergleiche mehr.

**Neue Preise gelten ab dem Eintragen.** Trägst du einen neuen Einspeisepreis
oder eine neue Grundgebühr ein, bleiben vergangene Tage bei ihrem alten Preis.

**Pflegeladung des Stromspeichers.** Lädt ein Fronius-Speicher von sich aus zur
Kalibrierung aus dem Netz, zeige ich „Pflegeladung läuft“.

**Schutz und Regelung.** Der Schutz der Hauptsicherung rechnet eine Wallbox
mit, deren Werte gerade nicht lesbar sind. Rundet ein Gerät den eingestellten
Wert, halte ich das nicht mehr für eine Änderung von Hand. Eine verstellte
Systemuhr bringt Laufzeiten und Pausen nicht mehr durcheinander.

**Stabiler im Dauerbetrieb.** Abgebrochene Anfragen der App laufen nicht mehr im
Hintergrund weiter, und ein Fehlstart wiederholt sich nur noch mit Pausen.

**Absturzberichte.** Endet Franzl oder das ganze System unerwartet, kann ich
das beim nächsten Start melden, wenn du der Übermittlung zugestimmt hast.

## 2.1.1

**Franzl Gateway ersetzt: das alte erfährt es sofort.** Zieht dein Zuhause auf
ein neues Franzl Gateway um, fragt das alte gleich nach, sobald seine
Verbindung nach außen abgewiesen wird, statt bis zum nächsten Abgleich zu
warten. Danach steuert es nichts mehr.

## 2.1.0

**Netzzähler fällt aus: ich starte nichts Neues mit Sonne.** Liefert dein
Netzzähler gerade keine Daten, weiß ich nicht, ob Überschuss da ist. Was ich
gestartet habe, läuft noch bis zu fünf Minuten weiter, die Karte nennt die
Uhrzeit. Danach warte ich, bis der Zähler wieder Daten liefert. Das gilt auch,
wenn von zwei Zählern nur einer ausfällt.

**Die genannte Minute stimmt.** Steht auf einer Karte „Läuft bis 14:32
weiter“ oder „Kurze Pause bis 14:37“, schalte ich in genau dieser Minute.

**Stromspeicher, dessen Wert stillsteht.** Sendet dein Stromspeicher über
längere Zeit denselben Leistungswert, zeige ich „—“ mit dem letzten Stand und
rechne ihn nicht mehr in Hausverbrauch und Tagessummen.

**Netzanschluss mit Bezugsgrenze.** Unter Mehr → Netzanschluss stehen
Hauptsicherung und Bezugsgrenze getrennt. Die Karten sagen, welche der beiden
gerade bremst.

**Franzl Gateway ersetzt.** Zieht dein Zuhause auf ein neues Franzl Gateway
um, steuert das alte nichts mehr, auch nach einem Neustart oder Update. Die
App sagt, was passiert ist.

**Befehle, die spät ankommen.** Meldet ein Gerät erst nach einiger Zeit, dass
es geschaltet hat, gilt das nicht mehr als „nicht angenommen“.

**Nutzungsdaten nur mit deiner Einwilligung.** Nutzungsereignisse älterer
App-Versionen speichere ich nur noch, wenn deine Einwilligung bei mir belegt
ist. Widerrufst du, lösche ich sie sofort.

**Viele Korrekturen aus einer Gesamtprüfung.** Unter anderem: ein gelöschtes
Gerät hinterlässt nichts Gelerntes, eine gescheiterte Wiederherstellung
hinterlässt keine halbe Datenbank, hängende Planungs- und Mess-Schleifen
starten von selbst neu, Zugangsdaten stehen in keiner Adresse und keiner
Prozessliste mehr.

## 2.0.3

**Weitere Heizung am Speicher: nur noch passende Anzeigen zur Auswahl.** Fragst
du in der App nach einer weiteren Heizung, schlage ich keine Messwerte wie
Temperatur oder Leistung mehr vor.

## 2.0.2

**Fahrzeuge aus dem VW-Konzern: keine falsche Aufgabe mehr.** Antwortet das
Portal des Herstellers anders als erwartet, lege ich dort nichts an und bitte
dich um nichts. Das liegt dann bei uns.

**Wir erfahren es selbst.** Scheitert das Lesen eines Fahrzeugs länger als
einen Tag, bekommen wir eine Nachricht. Übertragen wird dafür nur, dass ein
Abruf scheitert und auf wessen Seite — keine Marke, kein Fahrzeug.

## 2.0.1

**Fahrzeuge aus dem VW-Konzern: Ladestand kommt wieder.** VW hat sein
Datenportal Mitte November auf eine neue Adresse verlegt. Ich habe noch die
alte gefragt und dir fälschlich gemeldet, im Portal fehle die Datenabfrage.
Du musst dort nichts neu anlegen.

**Protokoll bleibt lesbar.** Ein Hinweis zur Sonnenprognose stand zweimal pro
Minute im Protokoll. Er steht jetzt einmal da.

## 2.0.0

**Die neue Franzl-App 2.0 braucht diese Version.** Was die App auf Home,
Energie, Aktion und Geräte zeigt, kommt jetzt von mir: jede Gerätekarte mit
ihrem Zustand und dem Grund dafür, auf Deutsch und Englisch. Die bisherige App
läuft weiter; wo sie eine neue Frage nicht stellen kann, sage ich dir das
einmal in einer Meldung.

**Steuern erlauben, Gerät für Gerät.** Ein neu gefundenes Gerät beobachte ich
nur, bis du mir das Steuern erlaubst. Was ich einschalte, schalte ich wieder
ab, und was ich verstelle, gebe ich so zurück, wie ich es vorgefunden habe.
Änderst du etwas von Hand am Gerät, gilt deine Änderung.

**Wallbox neu.** „Offen“ startet das Laden sofort, den eigenen Knopf „Laden“
gibt es nicht mehr. Ohne angestecktes Auto schicke ich deiner Wallbox keinen
Befehl. Regelt deine Wallbox selbst mit einer eigenen Lade-Automatik, lese ich
das aus und sage es dir.

**Hauptsicherung und Netzbezug höchstens.** Beides trägst du in der App unter
Mehr → Strom & Anlage → Netzanschluss ein. Mit diesen Werten plane und regle
ich die Geräte, die ich steuern darf. Wird es knapp, warten zuerst meine
eigenen Starts, dann nehme ich die Wallbox zurück, einen Verdichter zuletzt.
Die Spitze rechne ich wie dein
Zähler in Viertelstunden. Deinen Netzzähler prüfe ich dabei selbst: Steht er,
misst er verkehrt herum oder an der falschen Stelle, sage ich das, statt mit
seinen Werten weiterzurechnen.

**Ein Planer, und „kein Plan“, wenn er nicht kann.** Ich plane nur noch mit
einem Verfahren. Kann ich keinen Plan rechnen, steht das mit dem Grund da,
statt eines Notplans.

**Klimaanlagen.** Heizen und Kühlen mit Grenzen, die du bestätigst. Teilen
sich mehrere Innengeräte ein Außengerät, schalte ich keines gegen die
Richtung, die du an einem anderen eingestellt hast.

**Wärmepumpe.** SG-Ready geht jetzt auch über zwei Schaltkontakte, ohne
passende Marke. Sperrt dein Netzbetreiber die Wärmepumpe zeitweise, frage ich
das beim Erlauben, und seine Sperre wird bei mir nie zum Anlaufbefehl. Einen
Verdichter lasse ich mindestens 20 Minuten laufen, bevor ich ihn wieder
ausschalte.

**Bei negativem Einspeisepreis abregeln.** Kostet Einspeisen gerade Geld,
kann ich deine Solaranlage auf null Einspeisung abregeln, vorerst bei
Hoymiles-Wechselrichtern über OpenDTU. Danach bekommt sie ihr vorheriges
Limit zurück.

**Neue Nutzungsbedingungen.** Die App fragt beim Start einmal danach. Lehnt
der Besitzer ab, beobachte ich nur noch: Der Hauptschalter geht aus, und ich
spiele im Zuhause keine Updates ein.

**Zuhause löschen und zurücksetzen.** Löscht der Besitzer das Zuhause in der
App, steuere ich im Haus nichts mehr, sobald ich davon erfahre, und lösche
frühestens einen Tag später die Daten dazu. Setzt du mich zurück, melde ich
mich auch bei der Cloud ab.

**Updates.** Auf Wunsch halte ich auch Erweiterungen aus HACS und die
Firmware deiner Geräte aktuell, frühestens sieben Tage nach Erscheinen.

**Befehlsprotokoll.** Ein Tipp, den ich nicht ausführe, steht jetzt auch im
Protokoll. Es bleibt zwölf Monate auf deinem Gerät.

**Der Hygienelauf entfällt.** Stell ihn bei Bedarf direkt an deinem Gerät
ein. Lief er beim Update gerade, schalte ich ihn einmal ab bzw. gebe deinem
Speicher den eingestellten Wert zurück. Hattest du ihn eingeschaltet, findest
du dazu einmal eine Meldung in der App.

**Antwortet meine Datenbank nicht, steht das im Protokoll.** Mit dem Grund,
seit wann und wie voll der Speicher ist, einmal zu Beginn und dann stündlich.
Liegt der Fehler bei mir und nicht bei der Datenbank, starte ich mich selbst
neu, höchstens einmal in sechs Stunden.

**Wird der Speicher knapp, melde ich mich.** Ist der Speicher deines Home
Assistant fast voll, bekommst du eine Meldung, einmal, bis wieder genug Platz
ist.

**„Franzl meldet sich nicht“ nennt den letzten bekannten Stand.** War der
Speicher zuletzt fast voll oder konnte ich meine Daten nicht lesen, steht das
in der Meldung, mit dem, was zu tun ist.

Dazu viele Fehlerbehebungen aus echten Häusern, und meine Bausteine sind auf
dem neuesten Stand, darunter die Verbindung für den Fernzugriff (cloudflared
2026.11.2).

## 1.12.1

**„Laden“ startet dein Auto beim ersten Tipp.** Hatte ich dein Auto kurz
vorher selbst gestoppt, habe ich seiner letzten Meldung „lädt“ geglaubt,
obwohl sie älter war als mein eigener Stopp, und keinen Startbefehl geschickt.
Jetzt zählt eine Meldung deines Autos nur, wenn sie nach meinem letzten Befehl
kam.

**Ich sage, was mit dem Startbefehl passiert ist.** Fließt nach „Laden“ noch
kein Strom, steht auf der Karte, ob ich deinem Auto den Startbefehl geschickt
habe, ob es ihn abgelehnt hat oder ob es nicht antwortet.

**Ein zweiter Tipp auf „Laden“ behält deinen Ladestrom.** Bisher hat er deinen
eingestellten Wert gelöscht, und dein Auto lud mit voller Leistung.

Dazu habe ich meine Bausteine auf den neuesten Stand gebracht.

## 1.12.0

**Die neue Franzl-App braucht diese Version.** Sie bringt alles mit, was die
neu gestaltete App anzeigt: woher der Strom eines laufenden Geräts gerade
kommt, wie viele Stunden ein Gerät heute mit Sonne gelaufen ist, und den
Verlauf von Speicher- und Raumtemperaturen, Ladeständen und meinen Eingriffen.

**Verbrauch auch ohne Leistungsmessung.** Hat ein Gerät nur einen
Energiezähler, rechne ich seinen Verbrauch aus den Änderungen des Zählers und
zeige eine durchschnittliche Leistung daneben. Meldet ein Zähler bei laufender
Anlage nie etwas, sage ich das, statt „0 kWh“ zu schreiben. Bei Klimaanlagen
ohne jede Verbrauchsmeldung messe ich die Leistung beim Ein- und Ausschalten
an deinem Hausanschluss und zähle die Stunden, die sie heute lief.

**Hauptsicherung.** Hast du sie noch nicht bestätigt, plane ich jetzt mit
3 × 35 A (80 % davon, 19 kW) statt mit 22 kW — dieselbe Zahl, die die App dir
zeigt.

**Ehrlichere Sätze.** Ein volles Auto nenne ich beim Namen („Tessi ist bei
80 % — am Ladelimit"), eine Temperatur steht nur noch einmal da, und Home
Assistant nenne ich bei einer Störung überall mit denselben Worten.

**Mitglieder.** Die E-Mail-Adressen der anderen Mitglieder sehen jetzt nur
noch Besitzer und Verwalter.

Dazu habe ich meine Bausteine auf den neuesten Stand gebracht, darunter die
Verbindung für den Fernzugriff (cloudflared 2026.10.3).

## 1.11.28

**Sicherheitsupdate für den Fernzugriff.** Über eine verschlüsselte
Verbindung zu Cloudflare erreicht dich die App, wenn du nicht zu Hause bist.
Cloudflare hat gemeldet, dass ältere Versionen dieser Verbindung Zertifikaten
einer Zertifizierungsstelle vertrauen, deren Schlüssel nicht mehr als sicher
gelten. Ich bringe jetzt die korrigierte Version mit, die diesen Zertifikaten
nicht mehr vertraut. Beim Update ist der Fernzugriff etwa eine Minute weg,
danach verbinde ich mich von selbst wieder. Zu Hause im WLAN ändert sich
nichts.

Dazu habe ich meine übrigen Bausteine auf den neuesten Stand gebracht,
darunter die Liste der vertrauenswürdigen Zertifizierungsstellen für meine
eigenen Verbindungen ins Internet.

## 1.11.27

**Mit Netzstrom halte ich nur noch die Untergrenze, wenn dein Strompreis fix
ist.** Habe ich ein Gerät noch nicht kennengelernt, habe ich bisher den ganzen
Bereich bis zur oberen Grenze aus dem Netz geheizt, etwa Warmwasser von 47 auf
55 °C mitten in der Nacht. Bei einem Fixpreis spart das nichts. Jetzt heize ich
aus dem Netz nur, wenn die Untergrenze unterschritten ist, und dann ein Stück
darüber hinaus, damit das Gerät nicht dauernd an der Grenze klebt: Warmwasser
5 °C, Heizung und Klima 1,5 °C, Pool 1 °C. Den Rest bis zur oberen Grenze
fülle ich mit Sonnenstrom oder in Stunden unter deiner Günstig-Grenze. Kenne
ich ein Gerät schon, rechne ich weiter selbst aus, wann sich Vorheizen lohnt.
Hast du einen Strompreis, der sich über den Tag ändert, bleibt alles wie
bisher: dann heize ich in den günstigen Stunden vor.

**Eine Hauptheizung auf „Nur Sonne“ hält ihre Untergrenze auch im Plan.**
Ich habe sie schon bisher nicht unter die Untergrenze fallen lassen, der
Tagesplan hat das aber nicht gezeigt. Jetzt stehen beide gleich da.

## 1.11.26

**Eine Klimaanlage auf „Heizen und Kühlen“ heize ich nicht mehr auf die obere
Grenze.** Hattest du für eine Klimaanlage „beides“ gewählt und einen Bereich
eingestellt, etwa 20 bis 28 °C, habe ich das als Heizen gelesen und die obere
Grenze als Zieltemperatur geschrieben, notfalls mit Strom aus dem Netz. Jetzt
gilt: Ist es draußen kälter als die untere Grenze, heize ich nur; ist es
wärmer als die obere, kühle ich nur. Mit Netzstrom halte ich den Raum nur an
der Grenze, also im Winter nicht unter 20 °C und im Sommer nicht über 28 °C.
Mit Sonnenstrom darf es in den Bereich hinein gehen, im Winter wärmer und im
Sommer kühler. Liegt die Außentemperatur dazwischen oder kenne ich sie nicht,
lasse ich die Anlage so, wie ihr sie eingestellt habt.

## 1.11.25

**Auch eine Änderung von kurz vor dem Update zählt.** In 1.11.24 fing mein
Gedächtnis dafür, was ich selbst eingestellt habe, nach dem Update leer an.
Hatte jemand ein Gerät kurz davor von Hand umgestellt, hätte ich das beim
nächsten Mal noch einmal überschrieben. Jetzt lese ich beim ersten Mal nach,
was ich in den letzten 24 Stunden selbst geschickt und am Gerät bestätigt
gesehen habe.

## 1.11.24

**Was du am Gerät selbst änderst, lasse ich so.** Wer eine Klimaanlage mit der
Fernbedienung umstellt, eine Steckdose an der Taste ausschaltet oder in der
App des Herstellers etwas ändert, bekam von mir bisher beim nächsten Durchgang
wieder meinen eigenen Wert zurück. Jetzt merke ich mir, was ich selbst
eingestellt habe. Steht am Gerät etwas anderes, war das jemand von euch, und
ich halte mich bis zum nächsten Tag heraus, mindestens aber vier Stunden. Die
Karte sagt dann „Von Hand geändert — ich lasse es bis morgen so“. Sobald du in
der App für dieses Gerät etwas einstellst, übernehme ich wieder. Das gilt für
alles, was ich über Home Assistant steuere: Klimaanlagen, Wärmepumpen,
Warmwasser, Pool, Lüftung und Steckdosen. Wallbox und Hausspeicher sind
ausgenommen: Dort stelle ich bewusst wieder her, was ein Gerät nach einem
Neustart vergessen hat.

## 1.11.23

**Ein Tesla kommt nach einer Wolke wieder schnell auf vollen Strom.** Reicht
die Sonne für 6 A nicht, stelle ich den Ladestrom im Auto selbst niedriger.
Danach durfte ich ihn über Home Assistant nur bis zu dem Wert anheben, den die
Tesla-Integration bei ihrer letzten Abfrage gesehen hatte, und die fragt nur
alle zehn Minuten. So blieb das Auto bei 6 A, während die Wallbox schon 11 A
anbot. Jetzt lasse ich die Daten einmal neu holen, sobald die Wallbox mehr
anbietet, und stelle das Auto gleich hoch.

**Neue Geräte ohne Home Assistant (noch ungeprüft).** Ich kann Sungrow SH,
Huawei SUN2000, SolarEdge, Shelly EM und die Fronius Solar API jetzt direkt im
Netzwerk lesen und finde sie bei der Suche selbst. An einer echten Anlage habe
ich diese Treiber noch nicht gesehen. Den Speicher von Sungrow, Huawei und
SolarEdge steuere ich erst, wenn du am Gerät „Experimentell“ einschaltest.

## 1.11.22

**Die Sonne zählt den Akku nicht mehr mit.** Bei einem Hybrid-Wechselrichter
mit Speicher, zum Beispiel einem Fronius GEN24 mit BYD, habe ich die Erzeugung
aus der Ausgangsleistung des Wechselrichters gelesen. Durch den Wechselrichter
fließt aber auch, was der Akku abgibt. Abends stand deshalb Sonne auf der
Startseite, und dein Hausverbrauch war um die Akku-Leistung zu hoch. Ich lese
jetzt die PV-Leistung, die die Anlage selbst ausweist. Bestehende Anlagen
stelle ich beim Start um.

**Deine Wallbox heißt nicht mehr „charger“.** Über OCPP angebundene Wallboxen
haben in Home Assistant oft den Standardnamen „charger“. Ich biete sie jetzt mit
Hersteller und Gerät an, etwa „Fronius Wallbox“. Bereits angelegte Geräte
benenne ich nicht um.

**Akku-Leistung bei einer übrig gebliebenen zweiten Batterie.** Hatte ein
früherer Scan neben dem Speicher eine leere zweite Batterie angelegt, bekam der
echte Speicher seine Leistung beim Start nicht. Das passiert jetzt auch dann.

## 1.11.21

**Meine eigene Netzwerksuche funktioniert wieder.** „Selbst im Netzwerk suchen“
ist seit Ende Juli bei jedem Aufruf an einem Programmfehler gescheitert. Ich
finde jetzt wieder Fronius-Wechselrichter über Modbus, Wattpilot, Ohmpilot und
Kostal. Die Fronius Solar API biete ich zum Einrichten in Home Assistant an, mit
schon eingetragener Adresse. Was in Home Assistant schon eingerichtet ist, biete
ich nicht ein zweites Mal an.

**Fronius mit BYD-Speicher über Home Assistant.**
- **Akku-Leistung:** Home Assistant liefert seit 2026.10 die Akku-Leistung mit
  Vorzeichen nur noch abgeschaltet. Ohne sie konnte ich deinen Hausverbrauch
  nicht ausrechnen. Ich nehme jetzt Ladeleistung minus Entladeleistung. Ein schon
  angelegter Speicher bekommt das beim Start, ohne neuen Scan.
- **Keine zweite Batterie mehr:** Wechselrichter und BYD hängen in Home
  Assistant nebeneinander. Daraus habe ich bisher eine zweite, leere Batterie
  gemacht. Das passiert nicht mehr.
- **Tagesertrag:** Er zeigte teils den Zählerstand seit Inbetriebnahme. Das
  korrigiere ich auch bei bestehenden Anlagen.
- **Smart Meter:** Er bekommt seine Einspeisung, und seine Rolle nehme ich aus
  seiner eigenen Ortsangabe.
- **Wattpilot über OCPP:** Er wird erkannt und bekommt den richtigen
  Energiezähler.

**Wenn mir ein Messwert fehlt, sage ich welcher.** Konnte ich deinen
Hausverbrauch nicht berechnen, stand auf der Startseite „kein Zähler“, auch wenn
dein Zähler einwandfrei lief. Jetzt nenne ich den Grund, etwa „mir fehlt, wie
viel dein Akku gerade lädt“, und führe dich mit einem Tipp zum Gerät. Dafür
braucht es die App ab 1.4.10.

**Steuerbar heißt: es gibt einen Weg dorthin.** Ein Speicher mit einem
Steuerungs-Profil, aber ohne eingetragene Adresse, galt bisher als steuerbar,
obwohl kein Befehl ihn erreichen konnte. Er ist jetzt nur lesbar, bis du ihn
über „Steuerbar machen“ verbindest. Deine Freigabe bleibt dabei erhalten.

**Diagnose-Abzug ohne Seriennummern.** Seriennummern, MAC-Adressen und
Ladekarten-Nummern werden im Abzug ersetzt.

## 1.11.20

**Ein Auto, das gestoppt wurde, ist nicht voll.** Steckt dein Auto kurz vor
seinem Ladelimit an der Wallbox und nimmt keinen Strom, habe ich das bisher als
„fertig“ gelesen. Das stimmt meistens, aber nicht, wenn das Laden vorher
unterbrochen wurde. Bei euch hatte ich Tessi beim Anstecken pausiert, weil die
Sonne noch in den Akku ging. Danach blieb sie bei 78 % von 80 % stehen, und
einen Startbefehl hat sie nie bekommen. Meldet das Auto selbst „gestoppt“ statt
„fertig“, schicke ich ihm jetzt den Startbefehl wie bei jedem anderen Auto, das
nicht lädt. Ohne diese Meldung ändert sich nichts.

**Das Ladeziel des ID.4 springt nicht mehr.** VW liefert das Ladeziel in mehreren
Einträgen, die sich bei euch widersprechen (80 und 90 %). Fehlte in einer Datei
einer davon, habe ich den anderen genommen, und beim nächsten Abruf war das
Ziel wieder unbekannt. Jetzt bleibt es unbekannt, bis eine Änderung in der
VW-App zeigt, welcher Eintrag zu deinem Auto gehört.

## 1.11.19

**Was ich über ein Gerät lerne, gehört zu dem Gerät, von dem ich es gelernt
habe.** Aus den Messwerten eines Geräts merke ich mir einiges: wie viel Leistung
ein Heizstab zieht, wann ein Speicher zuletzt 60 °C hatte, wann ein Akku zuletzt
voll war, welche Ladungen an einer Wallbox liefen, unter welchen Adressen ein
Gerät im Netz zu finden war. Bisher habe ich mir nicht gemerkt, woher ich das
weiß. Bekam ein Gerät andere Sensoren zugeordnet, etwa weil zwei Wallboxen
vertauscht und danach wieder richtiggestellt wurden, blieb das Gelernte der
falschen Hardware stehen. Jetzt prüfe ich bei jedem Regelschritt, ob ein Gerät
noch dieselben Sensoren liest, und vergesse genau das, was ich über die
geänderten gelernt habe. Ein paar Tage Neulernen sind besser als eine falsche
Zahl, die sich nie von selbst korrigiert.

**Eine Adresse gehört der Quelle, die sie gemeldet hat.** Der Adress-Verlauf
eines Geräts beginnt neu, sobald die Adresse aus einer anderen Quelle kommt. So
stand bei euch unter der ABB-Wallbox noch die Adresse der NRGkick, sechs Wochen
nachdem die Zuordnung repariert war.

**Zwei gleiche Geräte verwechsle ich nicht mehr beim Suchen.** Ändert ein direkt
angebundenes Gerät seine IP-Adresse, suche ich es im Netzwerk. Ohne gespeicherte
Seriennummer und mit einem zweiten Gerät desselben Typs im Haushalt suche ich
nicht mehr, denn ich könnte nicht sagen, welches von beiden ich gefunden habe.
Finde ich es, merke ich mir seine Seriennummer.

**Ein Hersteller-Profil, das ich selbst zugeordnet habe, nehme ich zurück, wenn
sein Grund weg ist.** Die Gerätesuche ordnet Geräten ohne Profil eines zu, wenn
sie dieselben Sensoren wie ein erkanntes Gerät lesen. Liest das Gerät keinen
dieser Sensoren mehr, entferne ich das Profil wieder, außer jemand hat es
inzwischen selbst geändert. Dabei habe ich einen Fehler behoben: Geräte mit
falschem Basis-Profil (etwa ein GEN24 Plus als einfacher GEN24) bekamen das
passendere Profil nie, weil die Suche sie gar nicht prüfte.

**Kabel, Ladestatus, Ladeleistung und Standort deines Autos müssen zu deinem
Auto gehören.** Steht einer dieser Sensoren nicht mehr beim Ladestand des Autos
in Home Assistant, lösche ich ihn und suche neu.

**Die Gerätestatistik zählt unter der Marke, die das Gerät beim Senden hatte.**
Bekommt ein Gerät später ein anderes Profil, wandern seine bisherigen Erfolge
und Fehlschläge nicht mehr mit zur neuen Marke.

## 1.11.18

**Deinen Fronius Wattpilot spreche ich jetzt direkt an.** Home Assistant kennt
den Wattpilot nicht von Haus aus, bisher brauchte es dafür eine Zusatz-
Integration aus HACS. Jetzt reichen seine IP-Adresse und das Passwort aus der
Solar.wattpilot-App: Ich lese Leistung, Ladestatus und geladene Energie, setze
den Ladestrom, pausiere und schalte zwischen ein- und dreiphasig um. Steht der
Wattpilot in seiner App auf Eco oder Next Trip, entscheidet er selbst, wann er
lädt; das sage ich dir, statt seinen Modus umzustellen. Dieser Weg ist neu und
noch an keinem echten Wattpilot gelaufen.

**Deinen BMW oder MINI verbinde ich über BMW CarData.** Das ist BMWs offizieller,
kostenloser Datenzugang. Du legst im BMW-Portal einmal einen Zugang an,
bestätigst einen Code in deinem BMW-Login, und ich bekomme Ladestand, Ladeziel,
Steckerzustand und Reichweite direkt vom Auto. Ein BMW-Passwort speichere ich
dabei nicht. BMW erlaubt nur eine solche Verbindung pro Konto, eine andere App,
die sie schon nutzt, muss sie abgeben. Auch dieser Weg ist neu und noch an
keinem echten Auto gelaufen.

**Ich melde mich bei VW so an, wie VW es von allen Apps verlangt.** VWs
Datenteam hat am 6. Oktober gebeten, die Anmeldung am Data-Act-Portal
umzustellen, weil Millionen unnötiger Anfragen dort ankommen. Ich frage die
Startseite des Portals nicht mehr vorab ab und lade nach der Anmeldung keine
Seite mehr, die ich nicht brauche. An einem echten ID.4 geprüft.

**Ein Auto ist kein Hausspeicher, auch wenn ich seine App nicht kenne.** Ein
Auto mit Ladestand und Ladeleistung sah für die Gerätesuche aus wie ein
Batteriespeicher, sobald seine Home-Assistant-Integration neu war (so bei Ford
und jetzt bei BMW CarData). Meldet ein Gerät zusätzlich eine Reichweite oder
einen Kilometerstand, ist es ein Fahrzeug, denn ein Speicher fährt nicht.

## 1.11.17

**Ein fremdes Auto an deiner Wallbox ist ein Gast, nicht dein Auto.** Steht
deine Wallbox fest auf einem Auto und lädt dort jemand anderes, habe ich bisher
trotzdem dein Auto angesprochen: Befehle an dessen Hersteller-Cloud, seine
Ladeziele, und sogar die Meldung, sein Ladestand bewege sich nicht. Jetzt
vergleiche ich, was die Wallbox liefert, mit dem, was dein Auto selbst meldet.
Ist es unterwegs, hat es das Kabel ab oder lädt es nicht, obwohl die Wallbox
mehr als 1 kW liefert, und bleibt das eine Viertelstunde so, dann lädt hier ein
fremdes Auto. Die Wallbox steuere ich weiter wie gewohnt, dein Auto lasse ich in
Ruhe, bis abgesteckt wird. Auf ein anderes deiner Autos wechsle ich dabei nie.
Mit der nächsten App-Version kannst du es auch selbst sagen („Ein Gast") oder
korrigieren („Doch Tessi").

**Ein Tipp auf den Lademodus hält nichts mehr auf.** Nach einem Moduswechsel hat
ein Hintergrund-Schritt eine Datenbank-Sperre bis zu vier Stunden lang
festgehalten. In dieser Zeit liefen keine Regelschritte. Der Schritt arbeitet
jetzt mit einer eigenen Verbindung, und die Datenbank beendet eine liegengebliebene
Sperre spätestens nach zehn Minuten.

**Die Daten deines VW kommen wieder an.** Das Data-Act-Portal von VW hat seit
dem 10. Oktober Anfragen abgewiesen, die sich als eine bestimmte Chrome-Version
ausgaben. Ich melde mich dort jetzt unter meinem eigenen Namen an, und Ladestand
und Ladeziel kommen wieder.

**Ein Router ist kein Zwischenstecker.** Die Suche hat eine FRITZ!Box und ihre
Repeater als schaltbare Steckdosen angeboten, weil sie WLAN-Schalter haben. Das
passiert nicht mehr.

**Ein Heizstab zeigt seine Temperaturgrenzen auch nach dem Umstellen.** Wurde
ein Heizstab über „Geräte-Zuordnung prüfen" oder über einen Wechsel der
Geräteart eingerichtet, fehlte die Karte mit Mindest- und Höchsttemperatur. Sie
folgt jetzt den zugeordneten Sensoren, auch bei schon eingerichteten Geräten.

**Pufferspeicher bis 85 °C, ohne Legionellenschutz.** Ein Pufferspeicher hält
Heizungswasser, kein Trinkwasser. Sagst du mir in der nächsten App-Version, dass
dein Speicher einer ist, darfst du ihn bis 85 °C einstellen, und der
Legionellenschutz entfällt dort. Für Warmwasserspeicher bleiben 65 °C die Grenze,
und die gilt jetzt auch, wenn ein Wert auf anderem Weg als über den Regler kommt.

**Aktualisierte Bibliotheken.** Die mitgelieferten Bibliotheken und die
Fernzugriffs-Komponente sind auf dem aktuellen Stand.

## 1.11.16

**Nimmt dein Auto eine Ampere-Vorgabe nicht an, ziehe ich daraus die
Konsequenz.** Unter 6 A kann nur das Auto selbst den Ladestrom begrenzen, und
diese Vorgabe läuft über die Cloud des Herstellers. Fällt die aus, zum Beispiel
weil zu Hause das Internet weg ist, lädt das Auto mit dem zuletzt eingestellten
Strom weiter. Das habe ich bisher bemerkt und trotzdem weitergeladen, auch wenn
die Sonne dafür nicht mehr gereicht hat und der Hausakku den Rest geliefert hat.
Jetzt gilt der gemessene Strom als das, was das Auto gerade mindestens zieht:
Reicht der Überschuss dafür, lade ich weiter. Reicht er nicht, pausiere ich über
die Wallbox.

**Ohne Internet läuft alles Lokale weiter, und das Protokoll bleibt lesbar.**
Wechselrichter, Zähler und Wallbox im Heimnetz brauchen kein Internet. Während
eines Ausfalls habe ich aber tausende gleiche Zeilen ins Protokoll geschrieben.
Jetzt steht dort einmal, dass das Internet weg ist, und einmal, dass es wieder
da ist.

**Eine verspätete Benachrichtigung sagt, von wann sie ist.** Konnte ich eine
Meldung nicht zustellen, kommt sie später an und beginnt dann mit ihrem
Zeitpunkt, zum Beispiel „Von gestern 17:09 Uhr". Die Meldung „Ladestand meldet
sich nicht" schicke ich nicht, solange ich selbst kein Internet habe. Dann liegt
es am Ausfall und nicht am Auto.

**Ein Gateway ohne Zuhause wartet still.** Ein noch nicht eingerichtetes Gateway
hat alle zehn Sekunden in der Cloud nachgefragt, auch wenn niemand den Code
angesehen hat. Jetzt fragt es nur, solange die Einrichtungsseite offen ist oder
der Code gerade gezeigt wurde. Wurde ein Zuhause in der App gelöscht, fragt das
zugehörige Gateway nur noch selten nach und beendet den Fernzugriff. Die
Statusseite sagt dann, dass es mit keinem Zuhause mehr verbunden ist.

**Aktualisierte Bibliotheken.** Die mitgelieferten Bibliotheken sind auf dem
aktuellen Stand.

## 1.11.15

**Ein Befehl geht nicht mehr mehrfach raus.** Wenn ein Gerät einen Befehl
ablehnt, habe ich ihn bisher mehrmals wiederholt, und zwar an drei Stellen
gleichzeitig. Bei einem Tesla wurden so aus einem Tipp auf „Laden" bis zu 18
Befehle, auch wenn das Auto längst lud oder schon voll war. Jetzt frage ich
zuerst die Wallbox und das Auto, ob überhaupt etwas zu tun ist. Lehnt ein Gerät
ab, ist das die Antwort. Nur wenn ein Auto noch nicht reagiert hat, etwa weil es
gerade aufwacht, frage ich mit Abstand noch ein- bis zweimal nach.

**Ein Netzwerk-Wechsel wird nicht mehr wochenlang gemeldet.** Nach einem
Router-Tausch habe ich den Umzug im Protokoll immer wieder als neu gemeldet.
Zwei Wochen nach dem Wiederfinden eines Geräts ist das Thema jetzt erledigt.

**Im Protokoll steht, warum ich eine Störung melde.** Die Gründe waren bisher
nur in der App sichtbar. Jetzt stehen sie bei jeder Änderung auch im Protokoll
des Add-ons.

**Sicherheits-Updates.** Zwei mitgelieferte Bibliotheken (urllib3, Mako) sind auf
die Versionen angehoben, die kürzlich gemeldete Schwachstellen beheben.

## 1.11.14

**Den Ladestand eines VW lese ich jetzt aus dem richtigen Wert.** Das VW-Portal
liefert den Ladestand mehrfach. Laut VWs eigenem Datenwörterbuch ist nur einer
davon der aktuelle Stand, die anderen sind der Stand zu Beginn einer Ladung. Ich
habe bisher manchmal den Startwert genommen. Daher kamen Zahlen wie „94 % bei
90 % Limit" oder ein Ladestand, der zwischen zwei Werten sprang.

**Beim Ladelimit eines VW rate ich nicht mehr.** Auch das Ladelimit steht mehrfach
in den Daten, und hier sagt VW nicht, welcher Wert der eingestellte ist. Stimmen
die Werte nicht überein, zeige ich „—", bis sich einer ändert. Stellst du das
Limit in der VW-App um, weiß ich danach, welcher Wert der richtige ist.

## 1.11.13

**Ein Heizstab läuft nicht mehr aus dem Akku weiter.** Wenn die Sonne kurz
nachlässt, lasse ich einen Heizstab, eine Steckdose oder eine Pumpe ein paar
Minuten weiterlaufen, damit sie nicht bei jeder Wolke schalten. Das galt bisher
auch dann, wenn gar kein Überschuss mehr da war und der Hausakku oder das Netz
für sie eingesprungen ist. Jetzt schalte ich in diesem Fall sofort ab, so wie
es die Wallbox schon länger macht. Nur wenn noch ein Teil der Sonne übrig ist,
warte ich die Wolke ab. Wärmepumpe, Klimaanlage und Poolheizung warten weiter
ab, weil jedes Aus- und Einschalten dort den Kompressor belastet.

**Das Ladelimit eines VW springt nicht mehr hin und her.** Das VW-Portal
liefert manchmal mehrere alte Werte für das Ladeziel in wechselnder
Reihenfolge. Ich habe dann bei jedem Abruf einen anderen genommen, und das
Ladelimit wechselte zwischen 90 und 100 %. Jetzt übernehme ich nur einen Wert,
der sich wirklich geändert hat.

## 1.11.12

**Ich halte ein ladendes Auto nicht mehr für voll.** Manche Autos melden ihren
Ladestand nur beim Anstecken und am Ladeende, und der Bericht beim Anstecken
kommt manchmal erst nach einer Weile. Bis dahin stand bei mir noch der Wert
vom letzten Laden, zum Beispiel 94 % bei 90 % Limit. Dann stand auf der Karte
„Ladelimit erreicht", obwohl das Auto gerade mit fast 7 kW lud, und in „Solar"
oder „Günstig" hätte ich gar nicht geladen. Misst die Wallbox echtes Laden,
gilt ein solcher Wert jetzt als unbekannt, bis das Auto einen neuen meldet.

## 1.11.11

**Was „günstig" heißt, stellst du jetzt an einer Stelle ein.** Unter Mehr →
Stromtarif steht „Was ist für dich günstig?". Normalerweise rechne ich es
selbst aus: günstiger als drei von vier Stunden der letzten 30 Tage. Im
Expertenmodus kannst du stattdessen eine feste Grenze in Cent setzen. Diese
eine Zahl gilt für alles, was günstigen Strom nutzt: der Modus „Günstig" an
der Wallbox lädt, sobald der Strom darunter liegt, auch ohne Ladeziel. Am
Auto gibt es den Schalter „Auch bei günstigem Strom laden" (im Modus Solar),
bei Heizstab, Wärmepumpe und Steckdosen „Auch bei günstigem Strom laufen".
Vorher hatte jedes Auto und jedes Gerät seine eigene Grenze. Wer schon eine
Grenze eingestellt hatte, behält sie: sie wird zur festen Grenze des
Haushalts. Das Wort „üblich" ist raus.

## 1.11.10

**Ich sage jetzt, worauf „Günstig" wartet.** Hast du „günstiger als üblich"
gewählt und ich kenne deine Preise noch keine sieben Tage, stand auf der Karte
„Ohne Ladeziel oder Preisgrenze lade ich nicht". Das stimmte nicht, du hattest
ja eine Grenze eingeschaltet. Jetzt steht dort, seit wie vielen Tagen ich deine
Preise kenne und ab wann ich lade. Und liegt gerade keine bekannte Stunde unter
deiner Grenze, nenne ich die Grenze, statt nur „Warte auf die günstigen
Stunden" zu schreiben. Im Tagesplan stehen Preise jetzt mit Komma.

## 1.11.9

**„Günstig mitnehmen" richtet sich jetzt nach deinen eigenen Preisen.** Bisher
hast du eine feste Grenze in Cent eingestellt. Die passt aber nie lange: im
Winter fällt der Preis kaum darunter, im Sommer fast jede Nacht. Jetzt lade ich
zusätzlich, wenn Strom bei dir günstiger ist als in drei von vier Stunden der
letzten 30 Tage. Die Grenze wandert mit deinen Preisen mit, und die App zeigt
dir, was das gerade heißt, zum Beispiel „unter 11,5 ct". In den ersten sieben
Tagen kenne ich deine Preise noch nicht gut genug und sage das auch, statt eine
Zahl zu raten. Bei einem Tarif mit Hoch- und Niedertarif sind es einfach die
Niedertarif-Stunden. Eine feste Grenze kannst du im Expertenmodus weiter
einstellen, und eine schon gespeicherte bleibt, wie sie ist.

## 1.11.8

**Ich verwechsle deine Autos nicht mehr.** An einer Wallbox mit zwei Autos im
Haushalt habe ich aus der Ladeleistung geschlossen, welches Auto dranhängt.
Ein Auto, das ich selbst gedrosselt hatte, galt deshalb als „kann nicht so
schnell laden", und bei voller Leistung habe ich es für das andere gehalten.
Dann habe ich mit dessen Ladeziel gerechnet und nachts aus dem Netz geladen,
obwohl „Nur Sonne" eingestellt war. Jetzt entscheidet die Ladeleistung nie
mehr, welches Auto dranhängt. Was du sagst, gilt vor jedem Signal, und hat
eine Ladung einmal ein Auto, bleibt es dabei, bis du absteckst.

**Welches Auto wo lädt, stellst du an der Wallbox ein, alles andere am Auto.**
In der Wallbox steht jetzt eine Frage „Wer lädt hier?" (immer dasselbe Auto
oder wechselnd). Ladeziele, Akkugröße und Kosten stehen beim Fahrzeug, in
einem einzigen Editor. Auf der ⚡-Karte bleiben nur Sofort-Eingriffe. Kenne
ich das Auto nicht sicher, rechne ich nicht mit seinen Zielen und schicke ihm
keine Befehle.

**Die Mindestladung hört bei deiner Zahl auf.** Stellst du 30 Prozent ein,
lade ich bis 30 Prozent und nicht bis 33. Neu gestartet wird erst, wenn das
Auto wieder deutlich darunter ist. Meldet dein Auto seinen Ladestand nur
selten, zähle ich die geladene Energie dazwischen mit.

**Deine Hausbilanz schlägt die Heimzone in Home Assistant.** Stand die
Heimzone falsch, galt dein Auto als unterwegs, während es zu Hause lud, und
ich habe alles verworfen, was es gemeldet hat. Jetzt sehe ich an deinem
eigenen Stromverbrauch, ob die Ladung in deinem Haus stattfindet, und zeige
den Widerspruch an.

**Die laufende Stunde plane ich als das, was von ihr übrig ist.** Um 03:15
bleiben von der Stunde 45 Minuten. Ich habe sie bisher wie eine ganze Stunde
verplant, und was nicht hineinpasste, fiel in spätere, oft teurere Stunden.

**Weitere Korrekturen.** Ein Auto, das nicht zu Hause ist, wecke ich nicht
mehr. Ein einzelner Messausreißer hebt die Leistung eines Geräts nicht mehr
dauerhaft an. Bei der Sicherung rechne ich mit der gemessenen Leistung, nicht
mit einem gelernten Wert. Ein Status, der sich seit über zwölf Stunden nicht
bewegt hat, zählt nicht mehr als „läuft gerade". Eine unlesbare PV-Leistung
ist für mich unbekannt, nicht null. Bei „Nur beobachten" zeige ich „Jetzt
heizen" nicht mehr an, denn der Knopf hätte dort nichts getan; stattdessen
sage ich, was dafür fehlt. Klimageräte haben eine aufgeräumte Detailseite, die
Geräteliste ist nach Erzeugung, Netz und Verbrauchern geordnet, und beim Scan
bekommen Geräte mit bloßer Seriennummer einen lesbaren Namen.

## 1.11.7

**Die Wallbox-Karte sagt jetzt, was wirklich passiert.** Tippst du auf
„Laden", steht da „Ich starte das Laden …", bis Strom fließt, und danach der
gemessene Ladestrom. Nimmt dein Auto weniger, als du eingestellt hast, steht
da, wie viel und warum. Nimmt es nichts, nenne ich den Grund: Ladelimit
erreicht, Auto fertig oder die Wallbox gibt nicht frei. Unter „Solar" siehst du
Ladestrom und Ziel. Lade ich aus dem Netz, damit dein Ladeziel oder deine
Mindestladung erreicht wird, schreibe ich das dazu. In „Günstig" steht das
nächste Ladefenster mit Preis, und neben deinem Ladeziel steht, ob es reicht
oder knapp wird.

**Ich drossle dein Auto nicht mehr aus Versehen.** Manche Auto-Integrationen
melden als „Maximum" nur, was die Wallbox zuletzt angeboten hat. Ich habe das
für die Grenze des Autos gehalten und dein Auto darauf heruntergestellt, obwohl
du mehr eingestellt hattest. Jetzt stelle ich ein Auto nur noch hinauf, nie
unter das, was du willst.

**„Laden" und „Offen" gleichzeitig bringen die Planung nicht mehr aus dem
Takt.** Übersteigen beide zusammen deinen Hausanschluss, plane ich trotzdem
normal weiter und kürze nur, was nicht mehr hineinpasst.

**„Günstig" ohne Auftrag sagt das jetzt.** Ohne Ladeziel oder Preisgrenze lade
ich in „Günstig" nicht, und statt „ich warte auf günstige Stunden" steht das
jetzt auch da. Gilt dein Ladeziel heute nicht, zum Beispiel am Wochenende,
sage ich das ebenfalls.

**Befehle, die nicht ankommen, melde ich einmal und verständlich.** Scheitert
ein Befehl und ich versuche es noch einmal, blinkt keine Fehlermeldung mehr
zwischendurch auf. Erst wenn der letzte Versuch scheitert, sage ich es.

## 1.11.6

**Wenn deine Anlage nicht alles einspeisen darf, weiß ich das jetzt.** Viele
Anlagen sind vom Netzbetreiber begrenzt: Nulleinspeisung, 70 Prozent oder ein
fester Wert. Dann regelt der Wechselrichter ab, sobald nichts mehr ins Haus oder
in den Speicher passt, und ich habe das bisher für eine Wolke gehalten. Meine
Prognose rechnete danach zu wenig Sonne, und bei Nulleinspeisung mit vollem
Speicher sah ich nie einen Überschuss. Die Grenze lese ich jetzt vom
Wechselrichter, wo er sie meldet, sonst frage ich dich in der App danach. Mit
bekannter Grenze lasse ich abgeregelte Messungen aus meiner Prognose heraus,
plane Sonne über der Grenze nicht mehr als Einspeisung, und bei
Nulleinspeisung schalte ich probeweise einen Verbraucher zu. Holt sich die
Anlage die Sonne dafür, bleibt er an. Entsteht Netzbezug, schalte ich sofort ab
und versuche es später wieder.

**Speicher halten erreicht jetzt auch ein E3DC.** Ich habe die Befehle unter
einem Namen geschickt, den die E3DC-Integration nicht kennt. Home Assistant hat
sie deshalb abgelehnt, und das Halten deines Speichers kam nie an.

**Eine wartende Wallbox bekommt ihr Aus nur noch einmal.** Wartete deine
Wallbox im Modus „Nur Sonne", schickte ich das Aus alle zwei Minuten erneut an
manche Boxen. Jetzt geht es einmal raus, und erst wieder, wenn die Box
tatsächlich Strom zieht.

**Push-Nachrichten: der letzte Schritt ist vorbereitet.** Ich melde der Cloud,
ob die Handys in deinem Zuhause schon eine App haben, die sich unter ihrem Konto
angemeldet hat (nur als Prüfsumme, nie das Handy selbst). Sobald das überall
so ist, nimmt die Cloud keine alten Anmeldungen mehr an. Ein Handy mit einer
App älter als 1.4.3 bekommt dann keine Push-Nachrichten mehr, bis die App
aktualisiert ist. In der App selbst stehen deine Meldungen weiter.

## 1.11.5

**Push-Nachrichten gehen nur noch an das Handy, dem sie gehören.** Bisher habe
ich geprüft, ob der Empfänger zu deinem Zuhause gehört, aber nicht, ob das
Gerät, an das ich sende, noch seins ist. Ein Handy, das inzwischen mit einem
anderen Konto angemeldet ist, hätte weiter deine Meldungen bekommen. Mit dem
App-Update meldet sich jedes Handy unter seinem eigenen Konto an, und ich
schicke nichts mehr an ein Gerät, das einem anderen Konto gehört.

**Mein Verlust-Lerner war zu pessimistisch.** Wie schnell dein Warmwasser
abkühlt, lerne ich aus den Stunden, in denen nichts heizt. Der Rest einer
Entnahme, der zu klein war, um als Entnahme zu zählen, landete bisher in genau
diesen Stunden und wurde als Wärmeverlust verbucht. Darum lag die gelernte Rate
in der Simulation dauerhaft etwa 14 Prozent zu hoch. Jetzt lasse ich die Stunde
direkt nach einer Entnahme aus. Nach zehn Tagen liegt die Rate innerhalb von
drei bis vier Prozent, mit Störungen innerhalb eines Viertels; an deinem
Komfort und deiner Rechnung ändert sich dadurch nichts Messbares.

**Zwei Befehle ohne Wert schreiben nichts mehr.** Ein Aufruf „Temperatur
setzen" ohne Temperatur schrieb bisher 20 °C an das Gerät, ein „Modus setzen"
ohne Modus schaltete auf Heizen. Beide werden jetzt abgewiesen. Dazu: ob ein
Gerät seine Leistung messen kann, gilt ohne Beleg als „nein" statt „ja", und
ein Kommando, dessen Antwort keinen Erfolg enthält, gilt nicht mehr als
gelungen.

## 1.11.4

**Ein Ladeziel ohne Menge ist jetzt eine Zusage, die ich planen kann.** „Bereit
bis 07:00, so viel wie geht" ging bisher als Bedarf über die ganze Akkugröße in
meinen Plan — 45 kWh an einer 3,7-kW-Wallbox passen in keine Nacht, und dabei
haben sie das bezifferte Ziel des zweiten Autos verdrängt. Jetzt rechne ich die
Menge selbst: aus dem Ladestand bis zum Ladelimit, sonst aus deinen letzten
Ladungen, sonst aus der Akkugröße wie bisher. Die Zeile sagt dir, womit ich
rechne („etwa 12 kWh bis zum Ladelimit"). Ein Ziel mit Zahl bediene ich zuerst;
ein „so viel wie geht" bekommt, was übrig bleibt. Mit zwei Autos an zwei
Wallboxen verfehlt das bezifferte Ziel seine 80 % in der Simulation nur noch um
drei Punkte statt um elf.

**Der Preisdeckel nimmt die günstigsten Stunden, nicht die ersten.** Im
Rückfall-Planer war der Deckel eine Schwelle ohne Rang: er hat jede Stunde unter
deiner Grenze genommen, egal wie günstig, und dabei mehr zugesagt, als in dein
Auto passt. Jetzt ordne ich nach Preis, höre an deiner Abfahrt auf und nie über
das Ladelimit hinaus. Und ohne „Voll bis" kenne ich keine Abfahrt — dann
schreibe ich die Bedingung dazu: „Wenn dein Auto dann angesteckt ist, lade ich
unter deiner Grenze". Vorher stand dort „ich lade" über einer Stunde, in der
niemand ein Auto wusste.

**Dein Warmwasser wird auch mit Festpreis nicht mehr zu früh abgeschaltet.** Ich
habe die Zieltemperatur einer Stunde mit dem Wert nach der erwarteten Entnahme
verglichen, dein Fühler misst aber davor. So habe ich bis zu drei Grad zu früh
aufgehört, und fast alle Minuten unter deiner Untergrenze lagen in der Stunde,
in der bei euch geduscht wird. Jetzt vergleiche ich, was der Fühler wirklich
sehen kann. In der Simulation: 13 statt 125 Minuten unter der Untergrenze.

**Zwei Autos, zwei Wallboxen, ein Umstecken.** Merkte ich mir an einer Wallbox
„das Auto ist fertig", galt das nach einem Umstecken für das nächste Auto mit —
es blieb bei fünf Prozent stehen. Ein bekannter Ladestand räumt diese Notiz
jetzt weg. Und was ich über eine laufende Ladung schon gesehen habe, überlebt
einen Neustart des Gateways.

**Zeitumstellung und Negativpreise.** In der Nacht der Umstellung auf Winterzeit
spannen zwei Tage 49 Stunden; mein Preisraster endete bei 48 und meldete sich
als unvollständig. Eine Abfahrt in der nicht existierenden Frühjahrs-02:00 war
bisher „nicht im Raster" und damit keine Grenze — ich habe die Ladung zehn
Stunden nach dem Versprechen gelegt. Beides ist behoben. Bei negativen
Strompreisen drehten meine Schwellen für „günstig" die Seite um; jetzt nicht mehr.
Und Eigenverbrauch ist nicht gratis: eine aus Sonne gedeckte Stunde kostet die
entgangene Einspeisung, auch in meiner Entscheidung.

**Aus dem Gesamt-Review des Projekts, 96 Funde behoben.** Die wichtigsten:
- Über den Kommandopfad der App konnte ein Haushaltsmitglied beliebige
  Home-Assistant-Dienste aufrufen; jetzt nur noch die Geräte-Aktionen, die
  Franzl selbst kennt. Ein Haushalt lässt sich nur noch als Besitzer oder
  Verwalter anlegen, jeder Geräte-Schreibpfad prüft die Rolle, und ein
  entferntes Mitglied verliert seine Verbindung sofort.
- Der 63-°C-Verbrühschutz liest den oberen Fühler immer, auch bei gewichteten
  Fühlern. Ein Hygienelauf überlebt einen Neustart, statt den Heizstab dauerhaft
  anzulassen.
- Ein An-Aus-An innerhalb von 30 Minuten wurde als „schon erledigt" verschluckt;
  der Phasen-Schaltschutz der Wallbox war nach jedem Tick vergessen. Beides
  behoben.
- Kleine Reste eines Tagesziels unter einer Ladestunde wurden ersatzlos
  verworfen; jetzt plane ich sie als eine Stunde. Preisdeckel und Session-Boden
  prüfen Stecker, Sperre und Freigabe in beiden Planern.
- Energie-Berichte: alle drei Datenstufen fließen additiv ein, ein leerer
  Zeitraum ist „unbekannt" statt 0, unlesbare Solar-Samples werden verworfen.
- „Fahrzeug entfernen" entfernt das Fahrzeug; die Stecker-Evidenz eines Autos
  gilt nur an seiner Wallbox; die Fahrzeugliste pollt keine Hersteller-Cloud mehr.
- Die Ersatzsuche für Entities schließt aus, was dasselbe Gerät schon nutzt; der
  DNS-Fix nach einem Router-Tausch leert bei DHCP die Liste immer und sagt es.
- Ohne Aktivierungs-Marker startet das Gateway immer im Setup-Modus, statt in
  eine Neustart-Schleife zu laufen; fehlgeschlagene Core-/OS-Updates werden nicht
  jede Nacht wiederholt.

## 1.11.3

**Keine „Laden unterbrochen"-Meldung mehr nach dem Anstecken.** Pausiere ich
eine Ladung, stoppe ich zuerst das Auto und erst danach die Wallbox, damit die
App deines Autos keinen Abbruch meldet. Direkt nach dem Anstecken hat das nicht
geklappt: Manche Auto-Integrationen fragen das Auto nur alle paar Minuten ab,
und in diesem Moment stand dort noch „lädt nicht" von vor dem Anstecken. Ich
habe das geglaubt und nur die Wallbox gestoppt. Jetzt frage ich zusätzlich die
Wallbox. Meldet sie eine laufende Ladung, stoppe ich das Auto trotzdem zuerst.

## 1.11.2

**Meine Solarprognose war mit Korrektur schlechter als ohne.** Die Korrektur,
die ich jede Nacht aus deinen gemessenen Werten lerne, hat bei einer echten
Anlage die Tagesprognose von 20 % auf 33 % Abweichung verschlechtert. Ich habe
sie neu gebaut: Sie gewichtet jetzt die Stunden, in denen wirklich Strom
entsteht, lernt aus allen Tagen statt nur aus den älteren, und rechnet keinen
Jahreszeiten-Trend mehr in die Zukunft weiter, den zwei Monate Daten gar nicht
hergeben. Auf derselben Anlage liegt sie jetzt bei 19,6 % am Tag. Liegt sie
über zwei Wochen gerechnet doch einmal mehr als 10 % schlechter als die rohe
Prognose, schalte ich sie von selbst ab, bis sie wieder besser ist. Nach dem
Update plane ich bis zur nächsten Nacht mit der rohen Prognose; ab 02:00 gilt
die neue Korrektur.

**Die nächsten drei Stunden plane ich mit dem, was deine Module gerade tun.**
Wann die Wolken kommen, weiß keine Prognose genau. Was deine Anlage in der
letzten Stunde geliefert hat, weiß ich aber. Lag sie deutlich unter oder über
der Prognose, passe ich die nächste Stunde fast ganz, die übernächste zur
Hälfte und die dritte ein wenig daran an. An echten Tagen liegt die Prognose
für die nächste Stunde damit rund ein Viertel näher an der Wirklichkeit.
Weiter voraus hilft das nicht mehr, dort bleibt die Prognose wie sie ist.

**Wallboxen, die beim Anstecken selbst losladen.** Manche Wallboxen (zum
Beispiel die ABB Terra AC) starten eine Ladung von sich aus, sobald das Auto
steckt. Im Modus „Nur Sonne" habe ich diesen Ladestrom bisher als normalen
Hausverbrauch gezählt, sah darum keinen Überschuss und habe die Ladung kurz
darauf gestoppt, um sie Minuten später selbst neu zu starten. Jetzt übernehme
ich eine solche Ladung. Reicht die Sonne nicht einmal für den kleinsten
Ladestrom deines Autos, pausiere ich sie sofort, statt sie erst aus Akku oder
Netz weiterlaufen zu lassen.

**Kleine Ladeströme über das Auto: ich prüfe am Zähler, ob sie ankommen.**
Unter 6 A kann nur das Auto selbst drosseln, die Wallbox nicht. Ein Tesla hat
bei uns den geschriebenen Wert zurückgemeldet und trotzdem mit 5 A statt 2 A
geladen, 17 Minuten lang. Jetzt vergleiche ich mit dem, was die Wallbox
wirklich misst, und schreibe den Wert neu, wenn das Auto deutlich mehr zieht.
Nach drei vergeblichen Versuchen höre ich auf und melde es. Außerdem rechne ich
mit dem kleinsten Ladestrom, den dein Auto wirklich annimmt, statt mit jedem
Wert über null.

**Der Ziel-Ladestrom auf der Karte** wird jetzt so gerundet, wie ich ihn auch
an die Wallbox schicke.

## 1.11.1

**Wenn ich nur beobachte, fasse ich nichts an — wirklich nichts.** Das war
nicht überall so, und das tut mir leid. Drei Dinge habe ich bisher auch dann
getan, wenn ein Gerät auf „Nur beobachten" stand oder ich insgesamt nur
zugeschaut habe: Hattest du bei einem Warmwasserspeicher den Legionellenschutz
durch mich eingeschaltet, habe ich den 60-°C-Lauf trotzdem gefahren. Hattest du
einen Temperaturbereich eingestellt, habe ich bei manchen Heizstäben die
Abschaltgrenze am Gerät darauf nachgezogen. Und bei OCPP-Wallboxen habe ich das
Mess-Intervall auf 30 Sekunden gesenkt. Alles drei passiert jetzt nur noch, wenn
das Gerät freigegeben ist und ich steuern darf. Deine Einstellungen bleiben
gespeichert und gelten, sobald du freigibst; die Karte sagt dir bis dahin, warum
der Legionellen-Lauf nicht stattfindet.

**Ich schalte nur noch ab, was ich selbst eingeschaltet habe.** Ein Heizstab an
einem Relais mit Temperaturfühler wurde von mir abgeschaltet, sobald das Wasser
über deinem „Höchstens" lag — auch wenn gar nicht ich ihn eingeschaltet hatte,
sondern du von Hand oder eine eigene Automation, etwa für einen Hygienelauf auf
60 °C. Das war falsch, egal in welchem Zustand. „Höchstens" heißt jetzt genau
das, was auf der Karte steht: darüber heize ich nicht. Was jemand anderes
einschaltet, gehört ihm.

**Ein Legionellen-Lauf, den du mittendrin abbestellst, hört auch auf.** Bisher
lief der Heizstab dann unter Umständen weiter, bis zur Sicherheitsgrenze bei
63 °C. Jetzt schalte ich ihn beim nächsten Durchgang ab, und wenn das Abschalten
nicht ankommt, versuche ich es weiter, bis es bestätigt ist.

**sonnen: ich lese den Zähler, an dem die Batteriepflege hängt.** Deine
sonnenBatterie zählt selbst, wie lange ihre letzte Vollladung her ist, und gibt
das über ihre lokale Schnittstelle heraus. Diesen Wert zeige ich jetzt als
„Zuletzt voll" und richte die regelmäßige Vollladung danach — statt nach meiner
eigenen Beobachtung des Ladestands. Hast du deine sonnen zusätzlich über Home
Assistant eingebunden, habe ich ihre laufende Batteriepflege bisher nicht
mitbekommen und hätte dagegen arbeiten können; das ist behoben. Und fällt die
Batterie nachts von selbst aus dem Modus, in dem sie meine Ladevorgabe annimmt,
merke ich das jetzt und gebe die Vorgabe erneut.

**Zwei Fühler am Pufferspeicher: du entscheidest, welcher zählt.** Wenn du
oben und unten einen Fühler zugeordnet hast, gibt es dafür jetzt einen Regler.
Warum das etwas ändert: Ein geschichteter Speicher ist oben heiß und unten
kalt. Der obere Fühler sagt dir, wie heiß das Wasser ist, das gerade ankommt —
der untere, wie viel überhaupt noch da ist. Sitzt dein Heizstab oben, merkt der
obere Fühler zu spät, dass es gleich ausgeht: In der Simulation lag ein solcher
Haushalt gut anderthalb Stunden am Tag unter seiner Wunschtemperatur, und den
Wert höher zu stellen half kaum. Mit beiden Fühlern zusammen war derselbe
Haushalt billiger dran und fast nie zu kalt. Sitzt dein Heizstab unten, mischt
sich der Speicher beim Heizen von selbst durch — dann bringt der zweite Fühler
nichts, und du lässt den Regler einfach, wo er ist. Die Karte zeigt dir beide
Messwerte und die Zahl, gegen die ich danach regle; auf diese Zahl stellst du
dein Band ein.


## 1.11.0

**Der Legionellen-Lauf richtet sich nach deinem Speicher, nicht mehr nach dem
Kalender.** Bisher lief er jeden Montag um drei Uhr früh aus dem Netz. Jetzt ist
er fällig, wenn seit der letzten Desinfektion dein Intervall vergangen ist — und
als Desinfektion zählt jede gemessene 60-°C-Phase, egal wer geheizt hat. In den
Tagen davor nehme ich die Sonne: reicht der Überschuss und trägt die Prognose
den ganzen Lauf, starte ich ihn am Nachmittag statt in der Nacht. Klappt das
nicht, läuft er am Fälligkeitstag in der günstigsten Nachtstunde. In der
Simulation hat das den Netzstrom für diese Läufe halbiert, ohne dass je mehr als
dein Intervall dazwischen lag. Wie oft und ab wann ich die Sonne nutzen darf,
stellst du mit dem nächsten App-Update selbst ein; bis dahin gelten sieben Tage
und zwei Tage Vorlauf.

**Wenn Tibber dein Auto lädt, zahlt dein Hausspeicher nicht mehr mit.** Hast du
„Beim Schnellladen: Speicher halten" eingeschaltet, galt das bisher nur, wenn du
selbst „Jetzt laden" getippt hast. Lud Tibber das Auto in einer
Grid-Rewards-Session, hielt niemand den Speicher, und er hat sich ins Auto
entladen. Derselbe Schalter gilt jetzt für beides. Ist er aus, bleibt alles wie
bisher.

**Ich merke mir, wann dein Speicher zuletzt voll war.** Das steht künftig auf
der Speicher-Karte. Für Speicher, die ich aus dem Netz laden kann, gibt es dazu
eine neue Einstellung: eine Vollladung spätestens alle paar Wochen. Ich warte
dafür zuerst auf einen sonnigen Tag, der den Speicher von selbst füllt. Erst
wenn der bis zur Frist ausbleibt, lade ich nachts zur günstigsten Stunde nach.
Die Einstellung ist aus, bis du sie einschaltest, und kommt mit dem nächsten
App-Update. Ob dein Speicher danach seine eigene Pflegeladung auslässt, weiß ich
nicht — das hängt vom Hersteller ab.

**Ein zweiter Fühler am Pufferspeicher.** Du kannst unter „Geräte-Zuordnung
prüfen" einen zweiten Temperaturfühler zuordnen, etwa unten im Speicher. Ich
zeige ihn an und beobachte, wie weit oben und unten auseinanderliegen. Meine
Entscheidungen treffe ich weiter nach dem oberen Fühler, denn das ist das Wasser,
das bei dir ankommt.

## 1.10.3

**Für deinen Komfort verlasse ich mich nicht mehr auf die Wettervorhersage.**
Wenn dein Warmwasserspeicher oder deine Heizung eine Untergrenze hat, die ich
halten soll, habe ich sonnige Stunden bisher schon als erledigt verbucht, bevor
die Sonne überhaupt da war — und in der billigen Nacht davor entsprechend nichts
eingekauft. Blieb die Sonne dann aus, war der Speicher zu kalt, und nachheizen
musste ich zur teuersten Zeit. Ab jetzt kaufe ich die günstige Stunde, die deine
Zusage braucht. Scheint die Sonne, kostet mich dieselbe Stunde ohnehin nichts —
ich muss sie mir vorher nicht gutschreiben. Gemessen über sechs Tage und vier
Wetterverläufe: nur noch gut ein Drittel der Minuten unter deiner
Wunschtemperatur, und dabei rund drei Euro weniger auf der Rechnung, bei genau
derselben gelieferten Wärme.

**Und ein Nur-Sonne-Fenster bleibt wirklich eins.** Hast du für eine Zeit „nur
Überschuss" eingestellt und direkt danach beginnt ein Fenster mit Untergrenze,
habe ich diese Untergrenze eine Stunde zu früh angesetzt — mitten in dein
Sonnen-Fenster hinein, in dem ich gar keinen Strom kaufen darf. Erfüllen konnte
ich sie dort nicht, melden schon. Jetzt gilt sie ab der Stunde, in der ich sie
auch einlösen darf.

## 1.10.2

**Ein Häkchen bedeutet wieder, dass etwas passiert ist.** Wenn du für deinen
Heizstab oder deine Wärmepumpe Leistungsstufen eingetragen hast — also die
Stufen, die das Gerät wirklich fahren kann —, dann habe ich manchmal weniger
angefordert, als die kleinste Stufe hergibt. Das Gerät bleibt dann aus, richtig
so, denn eine Stufe höher hätte Netzstrom gekauft. Nur habe ich die Stunde
danach als erledigt abgehakt und dazu „Heizt auf Vorrat" geschrieben. Ab jetzt
plane ich von vornherein nur Mengen, die dein Gerät liefern kann. Und falls es
doch einmal nicht geht, sage ich es und nenne die Grenze: „Ich wollte deinen
Warmwasserspeicher sanfter laufen lassen, als er kann — unter 1,0 kW geht bei
ihm nichts, also blieb er aus." Wer keine Stufen eingetragen hat, merkt keinen
Unterschied.

**Deinen Hausanschluss halte ich jetzt wirklich ein — wenn du ihn mir gesagt
hast.** Bei mehreren Klimageräten oder Splits an einem Anschluss habe ich zwar
gerechnet und gedrosselt, aber ein Klimagerät nimmt eine halbe Leistung gar
nicht an: es läuft oder es läuft nicht. Meine Drosselung stand also nur auf dem
Papier, und meistens habe ich nicht einmal gemerkt, dass ich über der Grenze
war. Jetzt rechne ich mit dem, was wirklich fließt, und schalte ein Gerät ganz
ab statt es halb zu drosseln — und zwar das Zimmer mit dem meisten Puffer, das
also am längsten warm bleibt. Das gilt nur, wenn du deinen Hausanschluss
eingetragen hast; auf eine Zahl, die ich bloß annehme, greife ich nicht härter
ein. Der Tagesplan sagt, welches Gerät es war und warum.

**Wenn die Sonne nicht für die kleinste Stufe reicht, sage ich das.** Zieht
eine Wolke durch, halte ich ein laufendes Gerät kurz weiter, statt es
flattern zu lassen — bei einem Gerät mit Stufen habe ich dabei manchmal 0 W
angefordert und trotzdem „Ich heize dein Wasser mit 1,0 kW Sonne" geschrieben.
Jetzt halte ich es auf seiner kleinsten Stufe, also mit dem wenigsten Netz, das
es kann, und die Zeile sagt es: „Die Sonne reicht nicht für die kleinste Stufe —
ich halte 1,0 kW (teils Netz)."

**Kleineres.** Mein Plan verspricht nichts mehr, was der Anschluss nicht
trägt — vorher konnte der Tagesplan bei mehreren Klimageräten mehr zusagen, als
gleichzeitig möglich ist. Ein abgeschaltetes Gerät heißt jetzt „abgeschaltet"
statt „gedrosselt", und diese Zeile gibt es auch auf Englisch (vorher stand
dort für englische Haushalte Deutsch). Hast du deinen Hausanschluss nicht
eingetragen, sagt sie außerdem, dass ich mit einer Annahme rechne.

## 1.10.1

**Beim Schnellladen halte ich deinen Speicher jetzt überall, wo er es annimmt.**
Der Schalter „Beim Schnellladen: Speicher halten" wirkte nur bei Speichern, die
ich direkt anspreche. Nimmt dein Speicher das Halten über einen
Home-Assistant-Dienst an — zum Beispiel ein E3DC —, dann stand der Schalter da,
ließ sich einschalten, und ich habe trotzdem nichts gehalten, während die Karte
„Solange ich halte, regelt dein Speicher nicht selbst" versprach. Jetzt frage
ich an derselben Stelle nach, an der auch die Planung nachfragt, und halte dann
wirklich. Wer den Schalter aus hat, merkt keinen Unterschied.

**Kleineres.** Für Autos ohne eigenen Ladestand gab es einen halb gebauten
Schätzwert: man konnte einen Startwert eintragen, und ich sollte ihn mit der
geladenen Energie hochrechnen. Gerechnet habe ich nie — der Wert blieb stehen,
wo er eingetragen wurde, während die Anzeige ihm mit der Zeit immer weniger
Gewissheit zusprach. Diese halbe Funktion ist entfernt. Für ein Auto ohne
Ladestand plane ich weiterhin in Kilowattstunden und nach Abfahrtszeit, und wenn
ein vorhandener Sensor stehen bleibt, rechne ich den Stand aus der geladenen
Energie hoch. Schon eingetragene Startwerte bleiben gespeichert.

## 1.10.0

**Was du einstellst, wird dort gespeichert, wo du es einstellst.** Das
Geräte-Detail ist über Monate Karte um Karte gewachsen, und zusammen ergab das
Widersprüche: ein Speichern-Knopf stand frei zwischen zwei Karten, obwohl unter
ihm noch fünf folgten, die sich alle sofort selbst speichern — man musste
raten, wofür er gilt. „Fahrzeug" und „Standard-Auto" waren zwei Karten
direkt untereinander, ohne dass jemand sagen konnte, worin sie sich
unterscheiden. Jetzt sitzt Speichern in der Karte, die es speichert; das Auto
hat eine Karte; Verknüpfung lösen und Fahrzeug entfernen liegen im Menü statt
als rote Zeile neben dem Verknüpfen-Knopf. Lange Regler-Beschriftungen brechen
nicht mehr mitten im Wort um, und die Korrekturen („Stimmt etwas nicht?")
stehen als eigener Abschnitt unten, mitsamt dem Vorzeichen-Flip des Speichers.

**Deine Klimaanlage sagt jetzt, worauf sie zielt.** Der Zielbereich stand nur
klein im Zeitplan-Balken; ein frisch angelegtes Klimagerät hatte dafür gar kein
Bedienelement, obwohl genau das der häufigste Fall ist. Neu ist die Karte
„Zieltemperatur". Legst du Zeiten fest, tritt sie zurück und verweist nach
unten — es bleibt bei einem Ort für Zeiten. Kenne ich den geltenden Bereich
nicht, zeige ich keinen Regler, statt eine Vermutung hinzustellen, die dein
erster Zug zur Antwort machen würde.

**Die Filterpumpe läuft, wenn die Sonne da ist — nicht, wenn die Uhr es sagt.**
Innerhalb der Sonnenstunden kosten alle Stunden dasselbe, und genau dort
entschied bisher eine Hilfsregel nach der Uhrzeit: die Pumpe lief die
aufsteigende Flanke des Vormittags, wo eine Wolke den Überschuss wegnimmt,
während die dicken Mittagsstunden frei blieben. In einem Haushalt, der
einspeist, war sie damit teurer als eine dumme Zeitschaltuhr. Jetzt entscheidet
der erwartete Überschuss — bei identischer Energie und identisch gehaltener
Laufzeit-Garantie, und in beiden Planern gleich.

**Fährt deine sonnenBatterie ihre Batteriepflege, halte ich mich raus.** sonnen
lädt den Speicher periodisch voll durch, um den Ladestand zu kalibrieren und
die Zellen auszugleichen. Dagegen zu steuern verlängert das nur; ich erkenne es
jetzt am Gerät und lasse ihm den Vortritt. Meldet dein Speicher das Feld nicht,
ändert sich nichts.

**Nach einem Neustart wartet nichts mehr ohne Grund.** Mehrere interne Sperren
rechneten „zuletzt getan" ab dem Systemstart statt ab dem letzten Mal. Auf
einer gerade gestarteten Box unterdrückte das die jeweils ERSTE Handlung, je
nach Sperre bis zu sechs Stunden — betroffen waren unter anderem das Anstupsen
eines schlafenden Autos, das Aufräumen eines blockierten Ladeprofils, das
Stundenbudget der Wärmepumpen-Schaltungen und die Reparatur der
VW-Datenabfrage.

**Kleineres.** Der Installer fragt die Home-Assistant-Kontextfelder jetzt selbst
(go-e-Ladename), und eine zweite Box macht die Frage für die erste sofort
sichtbar statt erst beim nächsten Verbinden. Fehlen die Börsenpreise für morgen,
trägt auch die Ersatz-Planung Wärme über das Rasterende hinaus, statt am
letzten bekannten Preis abzubrechen. Ein Raum, der abends von selbst wärmer
wird, verdirbt der Wärmepumpe nicht mehr die gelernte Auskühlrate. Und wer im
Haushalt keine Verwaltungsrechte hat, sieht bei „Leistung", „Elektrischer
Anschluss" und „Phasen" die Angabe als Text statt ausgegrauter Bedienelemente,
die ohnehin nichts tun.

## 1.9.2

**Beobachten heißt sehen, was ich getan hätte.** Auch ein Gerät, das du mir
nicht freigegeben hast, plane ich im Beobachtungsmodus als Schattenplan und
sage es im Konjunktiv. Neu im Tagesplan: der Schatten-Rückblick. Für jeden der
letzten sieben Tage siehst du je Gerät, was ich geladen oder geheizt hätte,
was das gebracht hätte, und daneben, was gemessen wurde.

**Der Plan reicht bis morgen Abend, und eine fehlende Börsenstunde ist keine
Fixtarif-Stunde.** Ich plane den Rest von heute plus den ganzen morgigen Tag.
Fehlt für eine Stunde noch der Börsenpreis, plane ich sie nicht mit einem
erfundenen Preis. Liegt dein Ladeziel dann außerhalb der bekannten Stunden,
sage ich das („Preise für morgen fehlen noch“) und lade nicht vorschnell heute
Abend. Tibber ist als Preisquelle dabei (persönlicher Token von
developer.tibber.com); Tibbers Preis ist schon der Haushaltspreis, ich rechne
nichts obendrauf.

**Wenn der Speicher noch hält, heize ich nicht gegen die Nachmittagssonne.**
Hat dein Warmwasser oder deine Wärmepumpe gelernt, wie schnell sie auskühlt,
und braucht der Plan im ganzen Horizont keine Wärme, bleibt das Gerät aus,
auch bei Sonne. Der Live-Regler folgt dem. Warmwasser bekommt dazu einen
Wochentag-Zeitplan, damit du sagen kannst, wann es warm sein muss.

**Nichts schaltet ungefragt.** „Speicher halten, wenn du schnell lädst“ ist ein
Schalter, der aus steht, bis du ihn stellst. Gefragt wirst du beim Hinzufügen
des Autos, wenn dein Speicher das kann; danach im Speicher- und im
Fahrzeug-Detail. Fährt dein Speicher ein eigenes Programm (sonnen Grid
Rewards), wählst du die Entity aus einer Liste, und ich lasse ihn in Ruhe,
solange sie „an“ ist. Zwei Netzzähler: die Frage „eigener Zählpunkt oder
derselbe Anschluss“ steht jetzt auch im Geräte-Detail, und „derselbe
Anschluss“ zählt in keine Summe. Und wenn ich neu starte, merke ich mir, in
welchem Modus die sonnenBatterie vorher stand, statt sie auf Eigenverbrauch
zurückzusetzen.

**Statistik, die Rechenschaft gibt.** Neu: Jahres- und Gesamtbericht mit
tatsächlichen Stromkosten, Ersparnis nach Speicher, Auto und Wärme,
Eigenverbrauch, Einspeisung und entgangener Einspeisevergütung. Trägst du
einen Vergleichstarif ein, siehst du, was derselbe Bezug bei einem Fixtarif
gekostet hätte. „Wie ich rechne“ erklärt die Baseline je Kategorie. Am Auto
trägst du Verbrenner-Verbrauch, Spritpreis und kWh/100 km ein und loggst
öffentliche Ladebelege; ohne diese Zahlen steht dort nichts.

**Ford über FordPass, EMH CASA am HAN.** Ladezustand, Ladeleistung und
Standort eines Ford zählen jetzt als zweite Wahrheit, wenn die Wallbox
verstummt. EMH CASA spricht HTTPS mit Benutzer und Passwort, nicht das
DLMS-Zertifikat; das Profil bleibt unverifiziert, bis ein echtes Gerät die
Momentanleistung bestätigt.

## 1.9.1

**Ein Cloud-Kontingent beschreibt einen Zugang, kein Gerät.** Manche
Hersteller-Clouds erlauben nur eine feste Zahl Aufrufe pro Tag, und wer sie
überzieht, sperrt sich aus seiner eigenen Hersteller-App aus. Ich deckle
deshalb meine automatischen Kommandos für solche Geräte. Nur habe ich den
Deckel am PROFIL festgemacht statt am Weg: dieselbe Klimaanlage kostet über die
Hersteller-Cloud Aufrufe und über eine lokale Anbindung nichts, wurde von mir
aber trotzdem auf 36 Kommandos am Tag gebremst. Jetzt gilt der Deckel nur, wenn
das Gerät wirklich über den Cloud-Weg hängt. Weiß ich es nicht sicher, bleibt
er stehen: sich aus der eigenen App auszusperren ist schlimmer als ein zu
vorsichtig geregeltes Gerät.

## 1.8.4

**Der Steckerstatus, den niemand liefern muss.** Die meisten Wallboxen melden
nicht, ob ein Auto hängt, und viele Autos haben keinen Kabelsensor — ohne
dieses Signal konnte der Rückfall bei einer toten Wallbox gar nichts tun.
Der Hausverbrauch beantwortet die Frage aber selbst: Was hier lädt, steht in
der eigenen Bilanz. Meldet das Auto 6 kW und das Haus zieht 6,9 kW, hängt es
hier; meldet es 6 kW und das Haus zieht 0,3 kW, lädt es woanders — und das
schlägt jeden Kabelsensor, denn der meldet an einer öffentlichen Säule genau
dasselbe. Ohne Netzzähler ändert sich nichts.

## 1.8.3

**Das Auto steht nicht immer an deiner Wallbox — und darf nur dann für sie
einstehen.** Seit 1.8.1 springt bei einer nicht erreichbaren Wallbox das Auto
mit seinen eigenen Meldungen ein: Ladekabel, Ladezustand, Ladeleistung. Die
beschreiben aber das Auto, nicht deine Wallbox. Lädt es gerade woanders — beim
Arbeitgeber, an einer öffentlichen Säule —, meldet es genau dasselbe, und
Franzl hätte eine fremde Ladung als deine angezeigt und im schlimmsten Fall
sogar hineingeregelt. Ab jetzt fragt er zuerst, ob das Auto zu Hause ist: Home
Assistant vergleicht die Position mit deiner Zone und sagt „home" oder nicht,
wir sehen dabei keine Koordinate. Ist es nachweislich woanders, gilt es als
unbekannt — die Wallbox bleibt bei ihrer eigenen Auskunft. Autos ohne
Standort-Meldung verhalten sich unverändert.

**Und Franzl kann eine Ladung jetzt auch über das Auto STARTEN.** Bisher konnte
er bei toter Wallbox nur bremsen oder stoppen, weil wir annahmen, nur die Box
könne eine Ladung eröffnen. Sie kann es nicht allein: hängt das Kabel und
bietet die Box noch Strom an, ist der Schalter im Auto das einzige geschlossene
Tor. Franzl macht ihn jetzt auf — aber nur, wenn das Auto zu Hause ist und wir
seine Ladestärke selbst regeln können. Ohne diesen eigenen Regler bleibt es
beim Bremsen: eine Ladung zu starten, die wir nicht drosseln können, würde in
„Nur Sonne" Netzstrom kaufen.

## 1.8.2

**Unverändert heißt nicht unbekannt — und ein toter Zähler darf keine Null
behaupten.** Wenn die Wallbox nicht erreichbar ist, ist das Auto die einzige
Quelle, die noch misst. Franzl hat diese Messung bisher verworfen, sobald der
zugehörige Wert eine Weile unverändert war: die offizielle Tesla-Integration
schreibt einen Wert nur, wenn er sich ändert, also stand "lädt" seit Stunden
still, während der Ladestand desselben Autos jede Minute frisch ankam. Über das
Auto gelesen heißt das schlicht: unverändert. Gemessen wird jetzt der Kontakt
zum Auto — hören wir von ihm, gelten seine letzten Werte; schläft es, verfallen
sie wie bisher alle zusammen.

Dadurch zeigt die Karte bei toter Wallbox endlich, was wirklich fließt: statt
"Bereit · 0,0 kW" über einem ladenden Auto steht dort die Leistung, die das
Auto selbst meldet, samt passendem Ladestrom und Zustandswort. Auch der
Verlauf nach dem Neuverbinden und das Lernen typischer Ladevorgänge rechnen
mit dieser Zahl, statt den Ausfall als Ladung ohne Energie zu protokollieren.

## 1.8.1

**Eine nicht erreichbare Wallbox darf nicht behaupten, das Auto sei weg.** Verliert
eine OCPP-Wallbox ihre Verbindung, friert Home Assistant ihren letzten
Steckerzustand ein. Stand dort "frei", galt das Auto überall als abgesteckt: die
Karte zeigte "nicht angesteckt" über einem ladenden Auto, und "Jetzt laden"
antwortete "Ich lade, sobald du anschließt", ohne den Ladeschalter des Autos
auch nur anzufassen. Der Regler wusste es seit 1.8.0 besser, aber jede andere
Stelle hat die Frage noch einmal selbst an die eingefrorene Box gestellt. Jetzt
beantwortet sie eine einzige Stelle: solange die Wallbox spricht, gilt ihre
Antwort, und sobald sie verstummt ist, entscheidet das Auto mit seinem eigenen
Kabel-Signal. Betrifft Karte, Verlauf nach Neuverbinden, Tagesplanung und den
Modus-Knopf. Eine wirklich leere Wallbox verhält sich unverändert.

## 1.8.0

**Ladeziele gehören jetzt dem Auto, nicht der Wallbox.** Die meisten Wallboxen
kennen den Ladestand des Autos nicht, und Franzl hat bisher so getan, als
wüsste er ihn. Ab jetzt sagst du dem Auto, was es braucht: bis wann es voll sein
soll, wie viele Kilowattstunden dazukommen sollen, welchen Boden es nie
unterschreiten darf und bis zu welchem Preis es mitnehmen soll. Das gilt auch
für Autos, die ihren Ladestand nicht verraten. Ein "Bis morgen voll" gibt es
als Einmal-Auftrag direkt im Aktion-Tab. Jeder Ladepunkt hat immer ein Auto,
notfalls einen Platzhalter, und wenn zwei Autos dieselbe Box teilen, fragt
Franzl, welches gerade dran ist, statt zu raten. Eine Steckdose kann als
Ladepunkt eingerichtet werden. Und ein Auto ohne Ladestand gilt als fertig,
sobald es von selbst aufhört zu ziehen, statt alle paar Minuten neu geweckt zu
werden.

**Die Ladekarte und der Bordlader erkennen das Auto.** Eine RFID-Karte oder
Autocharge-Kennung, die du einem Auto zuordnest, gilt als Beweis, wer an der
Box hängt. Und was ein Auto beim Laden nachweislich zieht (3,7, 7,4, 11 oder
22 Kilowatt), schließt die Autos aus, die das nicht können. Beides erkennt
Franzl nur mit deiner Bestätigung, nie von allein. Der "Fertig"-Zustand eines
Autos ohne Ladestand überlebt jetzt einen Neustart des Gateways, vorher kostete
jeder Neustart auf Boxen ohne Stecker-Signal Dutzende Weckversuche pro Tag.

**Wenn die Wallbox nicht mehr antwortet, hört Franzl auf das Auto.** Verliert
eine OCPP-Wallbox ihre Verbindung, bleiben ihre Werte in Home Assistant
eingefroren und sehen gesund aus. Genau so hat ein Tesla an einer nicht mehr
erreichbaren Box eine halbe Stunde lang ungebremst geladen, während das Auto
selbst die ganze Zeit "lädt, 4 Kilowatt, Kabel steckt" gemeldet hat. Franzl
prüft die Verbindung zur Box jetzt aktiv, liest bei einem verknüpften Auto
dessen eigene Meldungen (Kabel, Ladezustand, Ladeleistung) und stoppt oder
drosselt das Laden notfalls über das Auto, wenn die Box es nicht mehr
annimmt. Gestartet wird über das Auto nie. Meldet das Auto, dass es gar nicht
angesteckt ist, schickt Franzl auch keine Startbefehle mehr an eine leere Box,
weckt das Auto nicht und schreibt ihm keine Ampere. Dazu zählt ein übersprungener
Befehl nicht mehr als Erfolg: vorher konnte eine Box stundenlang jeden Befehl
ablehnen, ohne dass Franzl sie je als nicht erreichbar gemeldet hat. Jetzt
kommt die Meldung, und der Netzwerk-Bericht erkennt, wenn sich die Box wieder
verbunden hat.

**Wort-Werte werden als Wörter gelesen.** Nach einer Reparatur der
Geräte-Zuordnung konnte der Stecker-Status einer Wallbox ("Available",
"charging") still als Zahl gelesen werden und war damit unbekannt. Die Folge
war die Wallbox, die aus der App verschwand, und ein Solar-Follower, der einen
leeren Stecker den ganzen Nachmittag für belegt hielt. Jetzt liest Franzl ein
Wortfeld immer als Wort, egal wer die Zeile geschrieben hat. Auf der Startseite
steht bei einer Wallbox, die nach einem Auto benannt ist, jetzt "Wallbox" dabei.

**VW-Konto: die Marketing-Frage beantwortet Franzl selbst.** Fragt das
VW-Portal nach dem Login nach einer Einwilligung in Werbung, drückt Franzl "Nicht
jetzt" und macht weiter. Alles andere (AGB, Datenschutz) bleibt bei dir, und
wenn so eine Frage offen ist, siehst du das jetzt auf der Startseite, in der
Fahrzeugzeile und einmalig als Nachricht, statt drei Wochen lang einen alten
Ladestand zu sehen. Ein Teil-Datensatz des Portals verdeckt den Ladestand nicht
mehr.

**Ein Messwert gehört genau einem Gerät, jetzt auch an den letzten drei Türen.** Das
SG-Ready-Relais einer Wärmepumpe lässt sich nicht mehr an eine zweite binden, die
automatische Status-Ergänzung einer Wallbox übernimmt keinen Wert, der schon einer
anderen gehört, und beim Fühler bleibt Teilen erlaubt (ein Raumfühler darf Heizung
und Klimagerät dienen), ein Leistungssensor als Fühler wird dagegen abgelehnt. Der
Wächter dazu meldet jetzt auch Ausnahmen, die keine mehr sind.

**Drei Datenbank-Schritte laufen beim Update mit** (Ziele am Fahrzeug,
Ladekarten und Fertig-Zustand, Fahrzeug-Meldungen). Alle drei fügen nur hinzu,
ändern keinen bestehenden Wert und sind gegen eine echte Postgres-Datenbank
vorwärts und rückwärts getestet.

## 1.7.0

**Wichtig: Franzl fragt ab jetzt bei jedem Gerät, ob er es steuern darf.** Der
Autopilot-Schalter aus 1.6.10 beantwortet nur "darf Franzl überhaupt" — welche
Geräte damit gemeint sind, erfuhr man erst hinterher. Jede Wallbox, jede
Heizung, jede Steckdose und auch der Hausspeicher hat jetzt eine eigene
Freigabe, und beides muss ja sein, bevor der Optimierer eingreift. Für den
Bestand ändert sich nichts: freigegeben wird, was heute schon einen Auftrag hat
(eine Wallbox mit Lademodus, eine Heizung mit Zeitplan oder Band, eine
Steckdose mit Laufzeit). Ein Gerät ohne Freigabe wird weiter gemessen und
geplant, aber nicht geschaltet, und sagt das auch. Deine Sofort-Befehle (Jetzt
laden, Jetzt heizen, Stopp) und alle Sicherheitsfunktionen laufen unverändert.

**Keine ungefragten Annahmen mehr in der Datenbank.** Der Hausanschluss stand
bei jeder Installation mit 25 kW drin, ohne dass ihn jemand genannt hat — und er
ist keine Anzeige, sondern die Schranke, gegen die beide Planer rechnen und die
Live-Drossel begrenzt. Ab jetzt ist er leer, bis jemand antwortet, und die Karte
sagt offen "Noch nicht eingestellt, ich rechne mit 25 kW. Steht auf deiner
Hauptsicherung im Zählerkasten." Dieselbe Regel gilt für die Wallbox-Absicherung,
die Leistung nicht messbarer Geräte und die Reihenfolge, in der der Überschuss
verteilt wird.

**Der Scan sieht jetzt das Haus, nicht die Entity-Liste.** Der wichtigste Teil
betrifft große Installationen: ab etwa 1600 Entities kam Home Assistants
Geräteliste nicht mehr vollständig an, und der Scan fiel still auf ein
Notverfahren zurück, das Kategorien aus Namen erriet — daher Vorschläge wie
"Solaranlage 2" bis "Solaranlage 8" und hunderte nicht zugeordnete Werte.
Genau die Haushalte, die nach etwas aussehen, waren betroffen. Dazu erkennt der
Scan Geräte jetzt an Signalen und Physik statt an Markennamen, nennt zu jedem
Vorschlag den Grund, markiert Doppelungen, fragt die Himmelsrichtung einer
Klimaanlage als Feld ab und stellt die restlichen Fragen (SG-Ready-Relais,
Wallbox-Absicherung, ungemessene Watt) direkt nach dem Hinzufügen.

**Der Scan zweifelt nicht mehr an, was normal ist.** Nachgefahren an einem
Haushalt ohne Photovoltaik zeigte sich, dass ausgerechnet dessen Netzzähler mit
"passt nicht zusammen, bitte prüfen" markiert wurde: ein Hausanschluss, der nur
bezieht und nie einspeist, ist dort der Regelfall und kein Widerspruch. Und
umgekehrt wird der Rückfluss jetzt an den Ausschlägen innerhalb der Stunde
gemessen statt am Stundenmittel: ein Haus mit Photovoltaik bezieht im Schnitt
und speist trotzdem zwischendurch ein, wurde bisher aber als reiner Verbraucher
gelesen. Dazu
wird das Außengerät einer Multisplit-Klimaanlage nicht mehr als Netzzähler
angeboten, ein Hilfssensor am selben Gerät (etwa "Boost läuft" am Heizstab)
nicht mehr als zweites Gerät, und Carport, Autostrom oder Mähroboter sind keine
Fahrzeuge mehr. Ein Vorschlag behauptet außerdem nicht mehr, Home Assistant habe
keine Geräteliste geliefert, wenn sie sehr wohl gelesen wurde.

**Neuer Router: Franzl erkennt den Umzug und räumt auf, so weit er darf.**
Bekommen alle Geräte neue Adressen, hat Franzl bisher nur "Netzzähler liefert
keine Daten" gemeldet und im alten Netz weitergesucht. Jetzt merkt er, dass die
Box selbst in einem anderen Netz steht, sucht seine direkt angebundenen Geräte
dort wieder (Seriennummer-geprüft), stellt Home-Assistant-Integrationen über
deren eigenen "Neu konfigurieren"-Weg um, sobald er das Gerät auf dem neuen Netz
eindeutig wiedererkennt, und sagt für den Rest, was zu tun ist: bei einer
Wallbox, die sich selbst bei Home Assistant meldet, die neue Adresse zum
Eintragen. Die Suche selbst hämmert nicht mehr, sondern wird bei Erfolglosigkeit
seltener (5 Minuten bis 6 Stunden) und hinterlässt jedes Mal eine Logzeile.

**Und wenn der Router den Namensdienst mitnimmt.** Nach einem Tausch steht in
der Box oft noch die Adresse des alten Routers als Namensserver. Dann wartet
jede Verbindung sekundenlang, bevor sie überhaupt beginnt: Home Assistant
verliert Integrationen beim Start, der Fernzugriff wird zäh, Preis- und
Wetterdaten kommen verspätet. Franzl prüft das jetzt mit einer echten Anfrage,
statt nur die Adresse anzusehen, meldet es zusammen mit dem Netzwerk-Wechsel und
räumt den toten Eintrag auf Wunsch mit einem Tipp weg. Entfernt wird er nur,
wenn ein anderer eingetragener Namensserver antwortet, und ein bewusst gesetzter
Filter-Server (Pi-hole, AdGuard) bleibt stehen.

**Ein Messwert gehört genau einem Gerät.** Beim Reparieren einer echten Anlage
kam heraus, dass "Geräte erneut suchen" bei zwei Wallboxen derselben Kategorie
die Werte der Nachbarbox übernehmen konnte, samt Steuerkanal — danach fuhr das
Ziel des einen Autos die Box des anderen, und keiner der beiden Karten sah man
etwas an. Weder die automatische Reparatur noch das erneute Suchen greifen jetzt
auf fremde Hardware zu, und wenn zwei Geräte doch auf denselben Wert zeigen,
wird das gemeldet statt still umgehängt. Dazu prüft Franzl, ob ein Gerät
überhaupt auf der Hardware steht, die sein Profil behauptet.

**Was du in der App tippst, bleibt sofort stehen.** Ein Moduswechsel oder ein
Zug am Ladestrom-Regler konnte bis zu einer Minute lang von der alten
Live-Entscheidung überschrieben werden: der Chip sprang zurück, der Regler
wanderte, und die Erklärzeile erzählte noch die Sonne, während schon geladen
wurde. Jeder Schreibvorgang verwirft jetzt die Entscheidung, die vor ihm
getroffen wurde.

**Jetzt filtern, jetzt lüften.** Filterpumpe und Lüftungsanlage haben im
Aktion-Tab einen Sofort-Lauf mit Dauer, danach gilt wieder der stehende Modus.
Der Tagesplan zeigt ihn nur so lange, wie der Timer wirklich läuft, statt ihn
über den Rest des Tages zu malen, und "Jetzt lüften" trifft auch Anlagen, deren
Stufe "Intensiv" oder "Stoßlüften" heißt.

**Kleinere Korrekturen.** Die Kennung eines OCPP-Ladepunkts gilt jetzt auf allen
Wegen, auch bei der Erkennung, ob es überhaupt ein OCPP-Charger ist — vorher
konnte eine von Hand gesetzte Kennung dort ignoriert werden und die Ladung auf
einen Weg fallen, den manche Ladegeräte ablehnen. Übernehmen das erneute Suchen oder
die automatische Selbstreparatur einen anderen Messwert, kommt jetzt auch dessen
Einheit mit; vorher konnte ein Kilowatt-Faktor auf einem Watt-Sensor
stehenbleiben und das Tausendfache melden. Eine Rollen-Zuweisung von Hand trägt
die Einheit des gewählten Werts, statt sie zu erraten. Und ein Zug am
Temperatur-Regler wirkt sofort, statt erst beim nächsten Planlauf.

**Zwei Datenbank-Schritte laufen beim Update mit** (Freigabe pro Gerät,
Hausanschluss darf leer sein). Beide sind verhaltensneutral und gegen eine echte
Postgres-Datenbank vorwärts und rückwärts getestet.

**Die Bildschirme zu einigen dieser Punkte kommen mit dem nächsten
App-Update** — die Freigabe-Frage am Gerät, die Netzwerk-Wechsel-Karte im
Geräte-Tab, die Begründungszeile im Scan und die Sofort-Lauf-Kacheln. Das
Gateway bringt die Grundlage mit; bis dahin verhält es sich ehrlich, aber ohne
die neuen Bedienelemente.

## 1.6.12

**Automatische Updates sind jetzt zwei getrennte Fragen — und beide fragt
Franzl, statt sie zu setzen.** Bisher hat sich das Add-on beim ersten Start
selbst in die automatischen Updates von Home Assistant eingetragen, und der
Schalter "Automatische Updates" in der App galt für Home Assistant, das
Betriebssystem und andere Add-ons, aber nicht für Franzl selbst. Wer ihn
ausschaltete, bekam das Gateway trotzdem weiter automatisch aktualisiert.
Ab jetzt sind es zwei Einstellungen, weil es zwei verschiedene Dinge sind:
ob sich Franzl selbst aktualisiert (das ist Home Assistants eigene Einstellung
für dieses Add-on, wir reichen deine Wahl nur durch) und ob Franzl deine
Home-Assistant-Installation aktualisiert (das ist unsere Arbeit, nachts im
Wartungsfenster). Beides wird bei der Einrichtung gefragt und lässt sich unter
Mehr, Software ändern. Was du in Home Assistant umlegst, steht sofort auch in
der App: für das Selbst-Update speichern wir keinen eigenen Wert. Die passenden
Schalter kommen mit dem nächsten App-Update.

**Seltener Startfehler behoben.** Beim ersten Start nach einem Update konnten
sich die Geräte-Überwachung und der Plan-Bau in der Datenbank gegenseitig
blockieren; der Plan-Bau fiel dann einmal aus und lief beim nächsten Durchgang
normal weiter. Ursache war die Reihenfolge, in der beide dieselben Zeilen
gesperrt haben.

## 1.6.11

**Behebt einen Startfehler von 1.6.10.** Auf 1.6.10 blieb das Add-on beim Start
im Notfallmodus stehen: eine interne Kennung des letzten Datenbank-Schritts war
zwei Zeichen zu lang für die Spalte, in der sie gespeichert wird. Die Umstellung
wurde dadurch komplett zurückgerollt, das Gateway startete ohne Steuerung. Die
Kennung ist jetzt kürzer, der Schritt läuft normal durch. An den Daten ist
nichts kaputtgegangen, der fehlgeschlagene Schritt wird einfach nachgeholt.
Alles aus 1.6.10 gilt unverändert, auch der neue Autopilot-Schalter.

## 1.6.10

**Wichtig: Franzl schaltet nach diesem Update erst wieder, wenn du es
einschaltest.** Der Autopilot ist ab sofort eine bewusste Entscheidung, und das
Update stellt ihn bei allen bestehenden Installationen auf "aus". Anlass war ein
Tester, bei dem Franzl ungefragt entdeckte Steckdosen geschaltet hat, an einer
hing sein Server. Entdecken heißt ab jetzt nur noch "ich kenne das Gerät", nicht
"ich darf es schalten". Einschalten kostet einen Tipp: Mehr, Optimierung,
Autopilot. Bis dahin misst und plant Franzl weiter, führt aber nichts aus, und
sagt das auch: der Tagesplan steht im Konjunktiv ("Ich würde ..."), oben liegt
eine Karte mit dem Schalter, auf der Startseite steht "Ich beobachte nur".
Deine Sofort-Befehle (Jetzt laden, Jetzt heizen, Stopp) funktionieren
unverändert, ebenso Sicherheitsfunktionen.

**Wärmepumpe: Anforderung für Raumwärme startete stattdessen eine
Warmwasser-Ladung.** Betrifft direkt angebundene IDM- und Nibe-Wärmepumpen. Bei
diesen Modellen liegt die SG-Ready-Anforderung auf Relais-Eingängen und lässt
sich nicht über Modbus schreiben. Franzl hat den fehlgeschlagenen Versuch als
"dann eben Warmwasser" gedeutet und alle 30 Minuten eine 60-minütige
Speicherladung angestoßen: Speicher heiß, Haus kalt. Die Anforderung geht jetzt dorthin,
wo sie hingehört, nämlich auf die SG-Ready-Relais.

**Ehrlichere Zahlen im Energie-Tab und in den Berichten.** Bisher rechneten
Tages- und Monatsansicht mit einem festen 5-Minuten-Raster, während die
Langzeit-Werte über die tatsächliche Messzeit integriert wurden. Derselbe Tag
konnte sich also ändern, sobald er älter wurde. Beide Seiten rechnen jetzt
gleich. Dazu: fehlt ein Messwert, steht dort ein Strich statt einer Null.
Vorher konnte ein ausgefallener Netzzähler zu 100 % Autarkie und 100 %
Eigenverbrauch führen, inklusive PDF-Export.

**Der Tagesplan verspricht nichts mehr, was die Wallbox gerade ablehnt.**
Sperrt die Box selbst (Sessionlimit erreicht, Freigabe fehlt), stand im Plan
weiter "Ich lade dein Auto", obwohl die Live-Steuerung das längst korrekt
verweigert hat. Der Plan nennt jetzt die Wallbox als Grund. Ebenso: eine
Wärmepumpe ohne eingestelltes Ziel wird nicht mehr als "auf Zieltemperatur"
erzählt, und Zeitplan-Fenster gelten jetzt auch im Plan über Mitternacht hinweg
(Freitagabend plante bisher den Freitags-Zeitplan in den Samstag hinein).

**Wallbox "Offen": die an der Box eingestellte Stromstärke bleibt stehen.** Der
Modus verspricht, dass du an der Wallbox selbst regelst. Auf nativ angebundenen
Boxen hat der Mindestladung-Boden diesen Wert trotzdem überschrieben. Außerdem
fragt Franzl bei Vollgas jetzt die Obergrenze der Box ab, statt aus einem
angenommenen Maximum eine Ampere-Zahl zu rechnen, die eine Stufe zu niedrig lag.

**Geräte heißen jetzt wie Geräte.** Neu gefundene Geräte bekommen einen echten
Namen statt einer technischen Kennung, bei mehreren gleichen Geräten kommt der
Raum dazu. Bestehende Geräte werden nicht heimlich umbenannt, du bekommst im
Geräte-Detail einen Vorschlag zum Übernehmen. Beim Scan sind Thermik, Klima und
Steckdosen nicht mehr vorausgewählt: die Liste ist ein Inventar, kein
Schaltauftrag.

**Und die Rolle "Gast" tut endlich, was die Einladung verspricht.** Sie durfte
bisher trotz "darf nur zusehen" schalten. Jetzt weist der Gateway jeden
Steuerbefehl eines Gasts ab, über beide Wege (App-Aufrufe und Live-Verbindung).

Kleinere Korrekturen: der wöchentliche Legionellen-Lauf wird nicht mehr mitten
im Zyklus abgeschaltet; eine reversible Wärmepumpe bekommt im Winter den
Heiz-Sollwert statt des Kühl-Werts; eine nie zugewiesene Steckdose steht als
"Nicht freigegeben" statt "Ausgeschaltet, von dir"; Wallboxen an der
OCPP-Anbindung werden zuverlässiger erkannt, sodass die Ladeleistung sauber
geregelt wird statt über ein Profil, das manche Boxen dauerhaft blockiert.

Der Schalter zum Einschalten kommt mit der App-Version 1.2.4, die gerade zur
Prüfung bei Apple und Google liegt. Bis sie da ist, beobachtet Franzl. Das ist
Absicht: die sichere Richtung ist die, in der nichts ungefragt schaltet.

## 1.6.9

**Lademodus lässt sich jetzt vorwählen, auch wenn kein Auto angesteckt ist.**
Bisher verschwanden die Modus-Kacheln (Solar, Jetzt laden, Offen, Stopp),
sobald der Stecker leer war — man musste den Modus immer direkt nach dem
Ankommen setzen. Jetzt bleibt die Wahl jederzeit möglich und gilt, sobald
angesteckt wird (die iOS/Android-Seite kommt mit dem nächsten App-Update).
Dabei drei Aufräumer: eine leere Box bekommt
keine sinnlosen Sofort-Kommandos mehr (deren Schreibkanal ist ohne Stecker
oft tot und meldete ein falsches „fehlgeschlagen"), ein vorgewähltes „Offen"
liefert seine Freigabe beim Anstecken nach (sonst bremste eine alte Drossel
die neue Session), und der Ladeschalter eines abwesenden Autos wird nicht
mehr angefunkt (vorher weckte ein Modus-Tipp das schlafende Auto, egal wo es
gerade stand).

## 1.6.8

**Kein Phantom-Ladeplan mehr für ein volles Auto.** Steht ein Auto an seinem
Ladelimit (z. B. angezeigte 99 % bei 100-%-Limit — viele Autos runden und
beenden knapp darunter), zeigte der Tagesplan trotzdem weiter „Ich lade dein
Auto um 19 Uhr", wenn der Modus „Jetzt laden" gewählt war — obwohl Franzl
live längst korrekt nichts mehr sendete. Der Plan nutzt jetzt dieselbe
Fertig-Erkennung wie die Live-Steuerung und sagt stattdessen ehrlich „schon
auf 99 %, Ladelimit (100 %) erreicht". Gilt auch für „Offen", das
Günstig-Fenster und den Preisdeckel; ein Auto ohne lesbaren Ladestand ist
davon unberührt (unbekannt heißt nie „voll").

## 1.6.7

**Franzl erkennt jetzt, wenn die Wallbox selbst die Ladung sperrt.** Manche
Wallboxen können eine Ladung von sich aus verweigern — etwa über eine in der
Hersteller-App gesetzte Energiegrenze pro Steckvorgang (NRGkick). Bisher bot
Franzl stundenlang Sonnenstrom an, das Auto nahm nichts, und die Karte konnte
nur raten („dein Auto nimmt gerade nichts"). Jetzt liest Franzl das
Freigabe-Signal der Wallbox: Statt sinnloser Startversuche steht ehrlich da,
was los ist — z. B. „Die Wallbox hat ihre eigene Energiegrenze erreicht —
einmal neu anstecken oder die Grenze in der Hersteller-App ändern." Kein
Schütz-Verschleiß mehr für Ladungen, die die Box gar nicht zulässt. Gibt es
kein solches Signal, bleibt alles wie bisher.

## 1.6.6

**OS-Updates schließen jetzt wirklich ab.** Home Assistant hat das Verhalten
geändert: Ein OS-Update wird nur noch vorbereitet, der nötige Neustart aber
nicht mehr automatisch ausgelöst — das Update blieb damit auf halber Strecke
liegen (so gesehen in der ersten Nacht: Core kam durch, das OS wartete
vergeblich). Franzl löst den Aktivierungs-Neustart jetzt selbst aus, wie
alles andere nur im nächtlichen Wartungsfenster. Ein bereits vorbereitetes
Update wird erkannt und direkt abgeschlossen statt neu angestoßen.

## 1.6.5

**Franzl hält jetzt das ganze System aktuell — nicht nur sich selbst.**

Bisher aktualisierte sich nur das Franzl Gateway automatisch; Home-Assistant-
Updates und fremde Add-ons blieben liegen und sammelten sich als Warteliste
in der HA-Oberfläche. Jetzt gilt „Automatisch aktualisieren" wirklich für
alles:

- **Home Assistant Core und OS** werden automatisch freigegeben, sobald eine
  neue Version rund 10 Tage stabil draußen ist (Frühausfälle bekommen ihre
  Korrektur-Version innerhalb dieses Fensters). Installiert wird wie gehabt
  nur nachts im Wartungsfenster, mit Gesundheitsprüfung und automatischem
  Rollback, wenn etwas nicht rund läuft.
- **Andere Add-ons** (z. B. File Editor) zieht Franzl jetzt ebenfalls im
  Nachtfenster nach — höchstens eines pro Nacht-Durchlauf, jedes protokolliert
  in der Update-Historie. Add-ons, die Home Assistant selbst verwaltet, bleiben
  unangetastet.
- **Geräte-Firmware bleibt bewusst Handarbeit** (mit Warnung in der App):
  ein Stromausfall während eines Firmware-Flashs kann Geräte beschädigen,
  dafür gibt es kein automatisches Zurück.

Nichts davon braucht einen Klick — weder von dir noch von uns. Abschaltbar
bleibt alles über den bekannten Schalter „Automatisch aktualisieren".

## 1.6.4

**Fahrzeug-Hinweise mit Handlungs-Klasse für die App.** Wenn die Verbindung
zu deinem Fahrzeug-Konto hakt, unterscheidet Franzl jetzt sauber: Braucht es
DICH (z. B. eine einmalige Bestätigung im VW-Konto, ein abgelaufener
Tesla-Login), bekommt die App die Info samt Direkt-Link bzw. Knopf zum
Neu-Verbinden. Ist es ein Problem auf unserer Strecke, kümmert sich Franzl
selbst — dir wird nie eine Aufgabe für unser Problem gestellt. (Sichtbar ab
App-Version 1.2.2.)

## 1.6.3

**Vier Ehrlichkeits-Reparaturen aus dem großen Zusagen-Audit.**

Wir haben systematisch geprüft, ob jedes Versprechen der App auf jedem
Gerätetyp und jeder Marke wirklich eingehalten wird. Vier Lücken sind zu:

- **Dein Ampere-Limit gilt jetzt wirklich immer.** Der Regler „Mit X A laden"
  deckelte bisher nicht jede Ladung — eine nächtliche Ziel-Ladung („voll bis
  07:00") und bestimmte Wallboxen konnten dein Limit übergehen. Jetzt wird es
  als letzter Schritt vor jedem Befehl erzwungen; nur Sonnen-Überschussladen
  bleibt bewusst ungedrosselt (gedrosselte Sonne wäre verschenkte Sonne).
- **Nächtliche Ziel- und Günstig-Ladungen werden richtig überwacht.** Zieht
  das Auto dabei keinen Strom (schläft, ist voll), merkt Franzl das jetzt wie
  bei jeder anderen Ladung — vorher erzählte die Karte notfalls die ganze
  Nacht ein Laden, das nicht stattfand, und die Ziel-Ampere fehlten in der
  Anzeige.
- **Heizungs-Modus-Taps funktionieren auf jedem Gerät.** Manche Wärmepumpen
  kennen nur den kombinierten Heiz-/Kühl-Modus; dein Tap auf „Heizen" wurde
  dort bisher abgelehnt, während Franzls eigene Steuerung funktionierte.
  Jetzt wird jeder Modus-Befehl an dem geerdet, was das Gerät wirklich kann.
- **Interne Zustands-Notizen können nie mehr als Befehl rausgehen.** Ein
  „Halte noch — Schaltschutz"-Zustand konnte als echtes Kommando auf dem
  Draht landen (bei Batterien mit driftenden Werten). Solche Erzähl-Zustände
  sind jetzt strukturell vom Senden ausgeschlossen — dieselbe Reparatur-Klasse
  wie der „Offen"-Fix in 1.6.2, diesmal für alle Gerätetypen.

Dazu: Warmwasser-/Pool-Solltemperaturen kommen jetzt auf allen Schreibwegen
aus dem Zeitplan (falls einer existiert), nicht mehr aus einem veralteten
Einzelwert.

**„Aus" merkt sich deine Wunschtemperatur.** Wer einen Warmwasser-/Pool-Heizer
auf „Aus" stellte, bekam intern die Frostschutz-Temperatur als Ziel gesetzt —
und beim Zurückschalten auf „Auto" oder „Nur Sonne" blieb die kleben: Das
Gerät heizte nie wieder, und „Jetzt heizen" zielte auf 5 °C statt auf deine
Komforttemperatur. Jetzt merkt sich „Aus" den vorherigen Wert und stellt ihn
beim Verlassen wieder her.

**Aus dem restlosen Prüf-Durchgang (alle offenen Befunde adversarial
verifiziert), vier weitere Reparaturen:**

- **Der Legionellen-Zyklus schaltete viel zu oft.** Wer den optionalen
  wöchentlichen Zyklus aktiviert hatte, bekam durch ein invertiertes
  Prüf-Gatter alle 30 Minuten rund um die Uhr einen Einschalt-Befehl statt
  einmal pro Woche — Schütz-Verschleiß ohne Nutzen. Gestoppt; die größere
  Überarbeitung des Zyklus (echte 60 °C mit gemessenem Abschluss) folgt.
- **Eine Wallbox-Pause gilt erst als erledigt, wenn sie bewiesen ist.**
  Auf OCPP-Wallboxen konnte „pausiert ✓" gemeldet werden, ohne dass je ein
  Stopp gesendet wurde (veraltete Messung direkt nach dem eigenen Start) —
  die Ladesitzung blieb offen und das Auto konnte gegen die Pause wieder
  anlaufen. Jetzt zählt nur der echte Schalter-Zustand; im Zweifel wird der
  Stopp wirklich gesendet.
- **„Jetzt heizen" hält jetzt wirklich, bis du stoppst.** Der Boost vom
  Aktion-Tab wurde von der eigenen Neuplanung binnen Sekunden zurückgesetzt —
  das Gerät heizte weiter, aber der Stopp-Knopf verschwand aus der App.
- **VW-Ladelimit-Änderungen kommen sofort an.** Ein Poll, der nur das
  im Auto gesetzte Ladelimit änderte (nicht den Akkustand), wurde verworfen —
  Franzl rechnete bis zur nächsten Akkustand-Änderung mit dem alten Limit.

**Der Legionellen-Zyklus ist jetzt ein echter Zyklus.** Bisher war er ein
einzelner Einschalt-Befehl, der sofort „erledigt" meldete — ohne je zu prüfen,
ob die 60 °C erreicht wurden (auf Geräten, deren eigene Abschaltung am
Komfort-Band hängt, wurden sie nie erreicht). Jetzt gilt: einschalten →
gemessene 60 °C erreichen → 60 Minuten halten → abschalten; erst dann zählt
der Lauf. Franzls eigener Band-Abschalter pausiert währenddessen (harte
Sicherheitsgrenze 63 °C bleibt), ein Gerät, dessen Temperaturband unter 60 °C
liegt, lehnt den Zyklus ehrlich ab statt zu heizen und zu lügen, der
Einschalt-Toggle prüft vorab, ob das Gerät überhaupt steuerbar ist, und der
„zuletzt gelaufen"-Stempel übersteht jetzt Neustarts.

**„Jetzt X Grad" wirkt jetzt auch mit Zeitplan.** Eine direkt gesetzte
Wunschtemperatur landete bei Geräten mit Zeitplan in einem Feld, das die
Regelung dort gar nicht liest. Jetzt hebt sie das gerade aktive
Zeitplan-Band an — und „Aus" schreibt dir umgekehrt nie den Frostschutz in
den Zeitplan.

## 1.6.2

**„Offen" heißt jetzt wirklich offen — und Vollgas ist wirklich Vollgas.**

Der Modus „Offen" verspricht, dass Franzl sich nicht einmischt — und setzte auf
manchen Wallboxen trotzdem alle 15 Minuten still ein eigenes Limit: 15 Ampere,
eine Stufe unter dem, was Auto und Box wirklich können. Wer vorher gedrosselt
hatte („Mit 6 A laden"), dessen Drossel blieb beim Wechsel auf „Offen" zudem
einfach stehen. Beides ist repariert: Beim Antippen von „Offen" gibt Franzl
die Box einmal ganz frei, danach schweigt er wirklich — was du an Wallbox oder
Auto einstellst, bleibt stehen.

Dahinter steckte ein tieferer Fehler, der auch andere Situationen betraf:
Überall, wo Franzl „volle Leistung" wollte (Mindest-Ladung, „Jetzt laden",
Sonnen-Vollgas), rechnete er mit einem geratenen Standardwert von 11 kW — und
landete durch Abrunden bei 15 statt 16 Ampere. Jetzt fragt Franzl die Wallbox
nach ihrer eigenen Obergrenze, statt zu raten; Box und Auto begrenzen sich
selbst auf das, was sie wirklich können.

**VW sagt dir nicht mehr fälschlich, dein Passwort sei falsch.**

Volkswagen hat seinem Portal eine neue Einwilligungs-Seite vorgeschaltet.
Franzl hielt das für ein falsches Passwort und meldete genau das — obwohl das
Passwort stimmt. Jetzt sagt die Meldung, was wirklich zu tun ist: einmal im
Browser bei VW einloggen und den Dialog beantworten; danach kommen die
Fahrzeugdaten von selbst wieder.

## 1.6.1

**Kleine Ehrlichkeits-Korrekturen an den Karten.**

Stand auf einer Wallbox-Karte ein Ladeziel für bestimmte Wochentage, blieb es
auch am Wochenende stehen — die Regeln hatten es längst abgeschaltet, nur die
Anzeige wusste nichts davon. Dasselbe galt für eine Preisgrenze, die du bei
einem Festpreistarif gar nicht mehr einstellen kannst: sie wurde weiter
angezeigt, obwohl nichts mehr darauf hört. Beides verschwindet jetzt zum
richtigen Zeitpunkt.

Wechselst du deinen Tarif, stellt sich die App sofort darauf ein, statt bis
zur nächsten Verbindung mit dem alten Bild weiterzulaufen.

## 1.6.0

**Wenn du mir schreibst, komme ich jetzt auch an.**

In der App gibt es unter **Mehr → Feedback** seit jeher einen Knopf. Was du
dort geschrieben hast, landete allerdings in der Datenbank auf deiner eigenen
Installation — du bekamst eine Bestätigung, und bei uns kam nie ein Wort an.
Das ist repariert: Deine Rückmeldung erreicht uns wirklich.

Damit ich aus „geht nicht" etwas machen kann, hänge ich automatisch an, was
zum Nachvollziehen nötig ist — die Versionsstände, deine Gerätemarken und den
technischen Störungszustand in dem Moment (ob Home Assistant erreichbar war,
wie viele Sensor-Zuordnungen hängen, wie viele Fehler in der letzten Stunde).
Keine Messwerte, kein Standort, keine Kontaktdaten. Was du schreibst,
entscheidest du; unter dem Feld steht jetzt, was mitreist. Einzelheiten in der
Datenschutzerklärung, Ziffer 6b.

Außerdem zähle ich ab jetzt mit, wie oft ich eine kaputte Sensor-Zuordnung
selbst repariert habe. Das mache ich längst — nur ließ sich hinterher nicht
mehr feststellen, ob es funktioniert hat oder nie nötig war.

## 1.5.1 – 1.5.5

**Fünf Runden Feinschliff aus dem echten Betrieb.**

- **Routinen & Alltag**: Der ⚡-Tab trennt „Jetzt" von „Routinen", Wünsche
  haben einen sichtbaren Lebenslauf, Wochentage gelten überall, und für
  Warmwasser gibt es Voreinstellungen.
- **Dein Auto flackerte nachts**: Das VW-Portal lieferte zwei verschiedene
  Ladestände in wechselnder Reihenfolge — die Mindestladung schaltete das
  Schütz mehrfach pro Nacht. Ich erkenne jetzt, welcher Wert der lebende ist,
  und steige erst drei Prozentpunkte über der Grenze wieder aus.
- **Ladestart bricht nicht mehr ab**: Direkt nach dem Start meldet die Wallbox
  noch null, während die Hausmesswerte den Zug längst sehen. Ich halte das
  Ziel jetzt kurz, statt meine eigene Ladung als „kein Überschuss" abzuwürgen.
- **Ein Aus wird nur gemeldet, wenn es gesendet wurde** — vorher konnte eine
  veraltete Messung ein nie abgeschicktes Kommando als erledigt buchen.
- **Tarifwechsel wirkt überall**: Preisgrenze und „günstig genug" steuerten bei
  einem Fixtarif rund um die Uhr weiter, obwohl die Regler dafür ausgeblendet
  waren. Verstecken ist kein Abschalten.

## 1.5.0

**Deine Preisgrenze und dein Hausakku verstehen sich jetzt.**

Wenn du fürs Auto eine Preisgrenze gesetzt hast („lade, wenn Strom unter X
Cent kostet"), stellt sich nachts eine Frage, die man nicht mit einer
Faustregel beantworten kann: Darf der Hausakku mithelfen — oder soll ich ihn
festhalten und lieber vom Netz kaufen? Die ehrliche Antwort hängt am nächsten
Tag. Füllt die Sonne den Akku morgen ohnehin wieder (und der Rest würde
exportiert), ist seine Energie nur die Einspeisevergütung wert — dann ist
Mithelfen die günstigste Entscheidung der Nacht. Kommt kein Nachschub, wird
jede entnommene Kilowattstunde am teuren Morgen nachgekauft — dann halte ich
ihn fest. Genau das rechne ich jetzt für jede Stunde durch, mit deiner
Solar-Prognose, deinen Preisen und dem Speicherstand in einem Rechenwerk.
In der Zwei-Wochen-Simulation gewinnt diese Rechnung in beiden Jahreszeiten —
bei identischer geladener Energie. Wir haben es davor auf unserer eigenen
Anlage mit echtem Börsenstrom getestet.

Dazu kauft die Preisgrenze jetzt die **günstigsten** Stunden unter deiner
Grenze statt einfach der ersten — auch ohne Hausakku ein paar Cent pro Nacht.

**Zwei Ehrlichkeits-Fixes im Rückblick.** Eine Ladung über die Preisgrenze
stand bisher für immer als „nicht reagiert" da, obwohl messbar Energie floss —
ich habe dem falschen Beweis geglaubt (der Ersparnis statt dem Zähler). Und
kurze Sonnen-Einsätze (ein Boiler, der 15 Minuten Überschuss heizt) bekamen
ihre Ersparnis nie gutgeschrieben — die Buchung tastete nur einmal pro Stunde
ab, und zwar immer im falschen Moment. Jetzt zählt die gemessene Zeit: jede
Minute, die wirklich lief, wird gutgeschrieben — nicht mehr und nicht weniger.

**Ein Planungsfehler, der eine Garantie still sterben lassen konnte.** Ein
nächtlicher Lade-Slot fürs Tagesziel hieß intern „Solar", wenn der Hausakku
ihn deckte — und auf „Solar"-Slots greift die Nacht-Ausführung nicht. Dein
„voll bis 06:00" wäre in dieser Konstellation nie ausgeführt worden. Gefunden
im Feldtest, gefixt, mit Regressionstest.

## 1.4.3

**Ein Hinweis, den ich nie geben konnte, funktioniert jetzt.**

Wenn ein Gerät im Netzwerk ständig seine Adresse wechselt, sollte ich dir das
sagen — bei so einem Gerät hilft nur ein fester Eintrag in deinem Router, und
ohne den verliere ich es immer wieder. Diese Meldung war seit ihrem Einbau
kaputt: die Prüfung brach jedes Mal sofort ab, noch bevor sie irgendetwas
ansehen konnte. Aufgefallen ist das erst im Logbuch einer laufenden Box.

Jetzt läuft sie. Für dich ändert sich nichts, außer dass du diesen Hinweis
bekommst, wenn er zutrifft.

## 1.4.2

**Wenn dein Strompreis sich stündlich ändert, kannst du mich jetzt endlich
dafür einspannen.**

Bisher gab es im Aktion-Tab nur „Solar" — und das hilft dir nichts, wenn du
keine Photovoltaik hast. Übrig blieben Laden und Stop: zwei Knöpfe, mit denen du
alles selbst machst. Ich stand daneben und habe zugesehen. Das war schlicht eine
Lücke.

Jetzt gibt es **„Günstig"**. Damit lade ich dein Auto in den billigsten Stunden
des Tages. Darunter sagst du mir in einer Zeile, worauf ich hinarbeiten soll:
**bis wann das Auto voll sein muss.** Das ist ein Versprechen, kein Versuch — was
bis dahin fehlt, hole ich aus dem Netz, aber aus den günstigsten Stunden davor.
Um sieben in der Früh losfahren heißt: um sieben ist es da.

Wer will, stellt zusätzlich eine **Preisgrenze** ein: fällt der Strom darunter,
lade ich mit. Dazu sage ich dir gleich ehrlich, was das nicht kann — allein ist
das keine Garantie. Fällt der Preis nie unter deine Grenze, lade ich auch nicht.
Deshalb steht die Uhrzeit oben und die Grenze darunter, nicht umgekehrt.

**Hast du Sonne UND einen flexiblen Tarif, bleibt alles, wie du es kennst:**
„Solar" lädt weiter mit deinem Überschuss und holt sich nur, was bis zu deiner
Uhrzeit fehlt. Die Preisgrenze gilt dort trotzdem — damit nehme ich dir das
billige Nachttal mit, wenn die Sonne längst weg ist.

Noch etwas, das dir vorher womöglich aufgefallen ist: eine Wallbox ohne
eingestelltes Tagesziel meldete gelegentlich „Ziel erreicht", obwohl es gar kein
Ziel gab. Das sagt sie nicht mehr.

## 1.4.1

**Dein Zugangsschlüssel steht nicht mehr in der Adresse.**

Wenn die App sich mit mir verbindet, weist sie sich mit einem Schlüssel aus,
der eine Stunde gilt. Der stand bisher mitten in der Verbindungsadresse — und
Adressen werden unterwegs überall automatisch mitprotokolliert. Er landete
dadurch in Logdateien auf der Box und bei dem Dienst, über den dein
Fernzugriff läuft. Wer so ein Log weitergibt, etwa an den Support, gibt einen
funktionierenden Schlüssel mit weiter, ohne es zu merken.

Jetzt holt sich die App vorher ein Wegwerf-Ticket: es gilt 30 Sekunden, lässt
sich nur ein einziges Mal verwenden und verrät nichts über dich. Der
eigentliche Schlüssel wandert dorthin, wo er hingehört und nicht
mitgeschrieben wird. Wer das Ticket später in einem Log findet, hält etwas
längst Verfallenes in der Hand.

Ältere App-Versionen verbinden sich unverändert weiter — der alte Weg bleibt
so lange offen, bis alle umgestellt sind.

## 1.4.0

**Ich heize jetzt vorausschauend — und lade dein Auto sauberer an der Sonne.**

Bisher habe ich Warmwasser und Heizung nur nachgeregelt: fällt die Temperatur
unter dein Minimum, heize ich — zu dem Preis, der gerade gilt. Jetzt behandle
ich dein Wohlfühl-Band als das, was es ist: ein Speicher. Ich lerne aus dem
Alltag, wie schnell deiner auskühlt und wann bei euch warmes Wasser gebraucht
wird, und lege die Wärme dann hin, wo der Strom günstig ist. Wie viel ich
vorlege, rechne ich aus statt zu raten — was zu früh eingelagert wird, kühlt
schließlich wieder weg.

Das zahlt sich nur bei einem zeitvariablen Tarif aus; mit einem Fixpreis
verhalte ich mich exakt wie vorher. Und ich fange erst an, wenn ich deinen
Speicher wirklich vermessen habe — bis dahin bleibt alles beim Alten. In
meiner Testreihe über zwei Wochen waren es rund ein Drittel weniger Kosten bei
gleicher Energiemenge und deutlich weniger Zeit unter deiner Wunschtemperatur.

**Beim Sonnenladen habe ich drei Dinge geradegerückt:**

- Wenn die Sonne langsam nachlässt, habe ich das Ladeziel manchmal zu hoch
  stehen lassen — die Differenz kam dann aus dem Hausakku, während ich
  „Sonnenüberschuss" behauptet habe. Das passiert nicht mehr.
- Ein Hausspeicher, der nichts mehr aufnimmt (weil er an einer Grenze steht,
  die ich nicht sehen kann), hat dem Auto die Sonne weggerechnet und es
  ständig an- und abgeschaltet. Jetzt merke ich mir, dass er nichts nimmt, bis
  er nachweislich wieder lädt.
- Nach einer Wolke warte ich nicht mehr unnötig lange mit dem Wiederanfahren,
  wenn die Vorhersage sagt, dass die Sonne bleibt.

Dazu Kleinkram: Im Rückblick stand bei fast jeder Ladung „nicht reagiert",
obwohl geladen wurde — das lag an den ersten Sekunden, in denen ein Auto noch
nichts zieht. Und an OCPP-Wallboxen hänge ich meine Ladevorgabe jetzt
ausdrücklich an die laufende Ladesitzung, weil manche Boxen sie sonst ablehnen.

## 1.3.1

**Nachbesserung an der neuen Aktivierung.**
Mit dem Schlüssel-Umbau aus 1.3.0 wartete meine Aktivierungs-Schleife noch
auf ein Feld, das die Cloud bewusst nicht mehr mitschickt — eine frische
Aktivierung wäre damit hängen geblieben. Jetzt schließe ich die Aktivierung
mit dem neuen Zuhause-Schlüssel ab; bestehende, bereits aktivierte Gateways
waren nie betroffen.

## 1.3.0

**Ein eigener Schlüssel für dein Zuhause.**
Bisher haben alle Franzl-Gateways denselben General-Schlüssel für die
Cloud-Verbindung benutzt. Ab jetzt bekommt jedes Zuhause bei der Aktivierung
seinen eigenen: Ich kann damit nur noch die Daten DEINES Haushalts
synchronisieren — nichts anderes, und beim Tausch des Gateways wird der alte
Schlüssel automatisch ungültig. Den General-Schlüssel lösche ich von der
Platte, sobald der neue nachweislich funktioniert; aus Backups halte ich ihn
ab sofort ganz heraus. Nebeneffekt: Die Anmeldung der App bei mir prüfe ich
jetzt lokal (offline-fähig) statt für jede Anfrage bei Google nachzufragen —
das macht jede Bedienung einen Tick schneller.

**Die Batterie bekommt nur noch, was sie wirklich aufnehmen kann.**
Bei der Überschuss-Verteilung habe ich für die Hausbatterie bisher notfalls
einen Pauschalwert eingeplant — der konnte alles unter ihr (etwa dein Auto)
aushungern. Jetzt lerne ich ihre echte Laderate aus der Messung, lese das
Typenschild, wo das Gerät eines hergibt, und eine volle Batterie reserviert
gar nichts mehr — der Überschuss läuft an ihr vorbei zu den nächsten
Verbrauchern statt ins Netz.

**Mindestladung mit deinem Tempo.**
Wenn ich dein Auto auf den Mindest-Stand bringe, galt bisher: Vollgas. Der
Ladestrom-Regler in der App greift jetzt auch hier — du kannst die
Grundladung drosseln, ohne den Solar-Modus zu verlassen.

**Robusterer Box-Tausch und reparierte Installateur-Einladung.**
Ein abgebrochener Gateway-Tausch lässt dein bisheriges Gateway jetzt sauber
weiterlaufen (inklusive Fernzugriff, den ich mir bei Bedarf selbst
zurückhole), und die Einladung, mit der dir dein Installateur dein Zuhause
übergibt, funktioniert jetzt zuverlässig und ist 30 Tage gültig.

## 1.2.122

**Ruhige Regelung auch, wenn ein Gerät vom Netz fällt.**
Als heute Abend der Ohmpilot vom WLAN verschwand, haben sich zwei meiner
internen Buchhalter (der Geräte-Gesundheits-Wächter und der Regel-Takt) beim
Vermerken der Ausfälle gelegentlich gegenseitig blockiert — ein Regel-Takt
fiel dann aus und der nächste übernahm 15 Sekunden später. Kein Schaden,
aber unnötig: Die beiden schreiben jetzt in einer festen Reihenfolge und
kommen sich nicht mehr in die Quere. Am Gerät selbst ändere ich nichts —
ein nicht erreichbares Gerät bekommt weiterhin genau einen sanften
Verbindungsversuch pro Stunde, nie mehr.

## 1.2.121

**Zwei Feinschliffe aus dem ersten Beobachtungstag.**
Beim Sonnen-Laden unter wechselhaften Wolken habe ich das Ladestrom-Ziel des
Autos bei jedem ±1-A-Wackler sofort nachgezogen — ein Cloud-Befehl pro Minute
für nichts. Kleine Erhöhungen sitze ich jetzt ein paar Minuten aus (Absenkungen
kommen weiterhin sofort, dein Auto zieht nie mehr als der Überschuss hergibt);
erst wenn die Sonne wirklich zurück ist, hebe ich das Ziel an. Und bei einer
Wolken-Pause, bei der dein Auto schon sauber über seinen eigenen Schalter
gestoppt wurde, wiederhole ich einen unbestätigten Wallbox-Stopp nicht mehr
minutenlang: Manche Wallboxen (live erwischt: ABB) parken die Ladesitzung dann
nur und bestätigen den Stopp nie — es fließt aber längst kein Strom mehr, also
ist die Pause erreicht und ich lasse es gut sein.

## 1.2.120

**Das Fundament für die neue App-Version liegt bereit.**
Die nächste App-Version bringt einen überarbeiteten Energie-Tab und eine
detailliertere Solar-Prognose — dieses Update trägt die Server-Seite dafür
aus, damit die neue App sie beim Erscheinen sofort vorfindet. Außerdem ist
der alte Sparen-Komfort-Regler auch serverseitig ausgebaut: Er hat nie in
meine Planung eingegriffen (die rechnet immer kostenoptimal innerhalb
deiner Komfort-Vorgaben), also täuscht er auch keine Wirkung mehr vor.

## 1.2.119

**Mein Gesundheits-Bericht an die Cloud kam nie an — jetzt tut er es.**
Beim Verifizieren der neuen Zuverlässigkeits-Statistik habe ich entdeckt, dass
mein halbstündlicher Status-Bericht an die Cloud (Geräteanzahl, Fehlerpegel,
Abo-Status, jetzt auch die Marken-Statistik) seit Langem still fehlschlug —
ein Datenbank-Zugriff im falschen Kontext, und die Fehlermeldung wurde auf
leisester Stufe verschluckt. Sichtbar war davon nichts: Die Box lief normal,
nur die Cloud wusste weniger über sie als gedacht. Der Zugriff ist repariert,
und wenn dieser Bericht künftig fehlschlägt, steht es laut im Protokoll statt
flüsternd.

## 1.2.118

**„Bis 6 Uhr auf 80 %" gilt jetzt wirklich — und ich rechne nur, was stimmt.**
Das Tagesziel deiner Wallbox („Regelmäßig laden bis zu einer Uhrzeit") ist ab
jetzt ein Versprechen: Ich nutze zuerst die Sonne, und was bis zur Deadline
fehlt, lade ich in den günstigsten Stunden davor aus dem Netz — bei
Börsenstrom-Tarifen typischerweise im Nachttal. Vorher konnte dieses Ziel im
Solar-Modus schlicht nicht liefern, wenn die Sonne nicht rechtzeitig schien.
Ohne gesetztes Ziel bleibt „Nur Sonne" strikt wie bisher. Dazu habe ich meine
Planungs-Rechnung an drei Stellen geerdet: Ein Warmwasserspeicher braucht fürs
Aufheizen die Energie eines Tanks, nicht die eines ganzen Gebäudes (vorher
plante ich das Neunfache und reservierte dafür stundenlang Netz-Fenster); die
Batterie entlädt im Arbitrage-Modus nur noch so viel, wie dein Haus gerade
verbraucht (mehr wäre Verlust-Export, den ich dir als Ersparnis angerechnet
hätte); und „günstige Stunde" sage ich nur noch, wenn die Stunde wirklich
günstiger ist als einfach sofort zu laden. Außerdem melde ich jetzt täglich
eine anonyme Zuverlässigkeits-Statistik pro Gerätemarke (wie viele meiner
Befehle ankamen — keine Messwerte, keine Zeiten, keine Namen), damit
Gerätefehler auffallen, bevor sie dich treffen; Details und Widerspruchsrecht
stehen in der Datenschutzerklärung, Ziffer 6a.

## 1.2.117

**Was dir gehört, fasse ich nicht an — und was ich einschalte, schalte ich auch wieder ab.**
Der wichtigste Fix zuerst: Steht deine Wallbox auf „Offen" oder „Jetzt laden",
gehört die Ladung dir — ich führe darüber keine eigene Buchhaltung mehr und
schicke ihr nie wieder einen Stopp-Befehl hinterher (zuletzt kam der 16
Sekunden nach einem „Jetzt laden"-Tipp, weil ich fälschlich glaubte, ICH hätte
die Ladung gestartet). Im Rückblick erzähle ich den Offen-Modus jetzt so, wie
er ist — „dein Auto lädt, sobald es will" — statt ihn mir als eigene Leistung
anzurechnen; bei zwei Autos steht dabei, welches gemeint ist, und eine
Stromquelle behaupte ich nur noch, wenn wirklich Energie geflossen ist.
Dasselbe Prinzip gilt jetzt auch fürs Heizen: Eine Wärmepumpe oder Klimaanlage,
die ich für Sonnenüberschuss hochgefahren habe, stelle ich danach zuverlässig
zurück — vorher konnte sie auf meinem Boost sitzen bleiben und nachts am Netz
weiterheizen. Dabei respektiere ich das Schaltlimit des Kompressors, und ein
einmal angestoßenes Warmwasser-Extra breche ich sauber ab statt es auslaufen zu
lassen. Bei dynamischen Tarifen rechne ich ehrlicher: Ein alter Börsenpreis
zählt nicht mehr als aktueller, die Ersparnis-Rechnung der Batterie
berücksichtigt jetzt auch ihre Ladeverluste, Strom aus dem Netz gibt es für
Zusatzverbraucher nur noch, wenn du eine Preisgrenze gesetzt hast — und stirbt
der Preis-Feed, sage ich dir das, statt still weiterzurechnen. E3DC-Speicher
kann ich jetzt vor teuren Stunden am Entladen hindern. Und einen alten
Test-Zugang, über den sich meine Regelung mit erfundenen Werten füttern ließ,
habe ich entfernt.

## 1.2.116

**Ich rede nur noch, wenn ich etwas zu sagen habe — und ich schaue hin, statt zu raten.**
Vier Dinge sind sauberer geworden. Erstens: Wenn ich deiner Wallbox eine
Ladeleistung vorgebe, wiederhole ich diese Vorgabe nicht mehr im
Zwei-Minuten-Takt. Stattdessen messe ich nach — nimmt dein Auto mehr, als ich
erlaubt habe, hat die Wallbox meine Vorgabe vergessen, und ich reagiere sofort
statt nach Ablauf einer Wartezeit. Das ist weniger Funkverkehr und trotzdem
schnellere Reaktion. Zweitens: Eine Wallbox „lädt" bei mir erst, wenn wirklich
Ladestrom fließt. Ein angestecktes, volles Auto zieht nur ein paar Watt für
seine Elektronik — das habe ich bisher als Ladevorgang angezeigt, obwohl kein
Auto so langsam laden kann. Drittens: Leistung, die ich gar nicht freigeben
kann, verspreche ich niemandem mehr. Eine garantierte Mindest-Ladung oder ein
von dir gestartetes „Jetzt heizen" gebe ich nicht her — also zähle ich sie
nicht mehr als verfügbaren Sonnenüberschuss für andere Geräte. Und viertens:
Die Gerätesuche läuft nur noch, wenn du sie auch nutzen darfst.

## 1.2.115

**Ich stoppe das Laden jetzt so, wie es dein Auto mag.**
Wenn eine Wolke den Sonnenüberschuss schluckt und ich das Laden pausiere,
habe ich bisher einfach der Wallbox den Strom abgedreht — dein Auto hat
das als unerwartete Unterbrechung gemeldet und dich mit „Ladevorgang
unterbrochen" angepingt. Jetzt bitte ich zuerst das Auto selbst, das Laden
zu beenden (wie ein Stopp in der Hersteller-App — ganz ohne Alarm), und
schalte erst danach die Wallbox ab. Das funktioniert bei jedem Auto, das
mir einen eigenen Stopp-Schalter anbietet; alle anderen verhalten sich
exakt wie bisher. Die Pause selbst bleibt immer Sache der Wallbox —
zuverlässig wie gehabt, nur eben ohne Schreck-Nachricht aufs Handy.

## 1.2.114

**Noch einmal gründlich ausgemistet: Ich wiederhole mich nicht mehr.**
Ein Tiefen-Audit hat dreizehn Stellen gefunden, an denen ich Befehle oder
Anfragen wiederholt habe, die nichts ändern — die größte: Eine
Mindest-Ladung hat ihr unverändertes Kommando jede Minute neu an die
Wallbox geschickt und dabei sogar die Schutzmechanismen gegen
Schütz-Flattern umgangen. Jetzt gilt überall dasselbe Prinzip: Gesendet
wird nur, was einen echten Zustand ändert — Batterie-Sollwerte,
Wärmepumpen-Befehle und Wallbox-Limits werden gehalten statt gehämmert,
ein schlafendes Auto wird nie durch eine Routine-Wiederholung geweckt,
und beim VW-Portal melde ich mich einmal an statt sechsmal pro Stunde
(das dürfte auch die nächtlichen Aussetzer der VW-Daten beheben).
Außerdem: Störungsmeldungen bleiben auch über einen Neustart hinweg auf
höchstens eine pro Tag, und ein fehlgeschlagenes Batterie-Kommando wird
ehrlich als Fehler gemeldet statt still als Erfolg verbucht.

## 1.2.113

**Ich funke nur noch, wenn es etwas zu sagen gibt.**
Ein volles Auto zieht von selbst keinen Strom — trotzdem habe ich bisher
brav „Abschalten" an die Wallbox geschickt, notfalls die ganze Nacht gegen
eine schlafende Box (und dich mit einer Störungsmeldung geweckt). Damit ist
Schluss: Ein Auto am Ladelimit wird erzählt („Ladelimit erreicht"), nicht
beschaltet — in jedem Modus. Und im Modus „Offen" schalte ich gar nichts
mehr: Die Box gehört dort dir, ich schaue nur zu.

**Der Batterie-Vorrang hält jetzt wirklich.**
„Batterie zuerst, bis X %" konnte bisher vom Auto ausgetrickst werden: Sein
eigener Ladestrom zählte als „Überschuss", die Batterie ging leer aus. Jetzt
reserviere ich unterhalb deiner Schwelle die volle Laderate für die
Batterie — das Auto ist dran, sobald sie versorgt ist, und die Karte sagt
ehrlich „Die Sonne lädt erst die Batterie".

**Fremde Verbraucher sind kein Sonnenüberschuss.**
Heizt der Warmwasserstab in seinem eigenen Programm (z. B. dem
wöchentlichen Legionellen-Lauf), habe ich das bisher als verteilbaren
Überschuss gezählt — und das Auto „mit Sonne" geladen, während real die
Batterie zahlte. Jetzt zählt nur noch, was ich selbst steuere. Das beendet
auch das Start/Stopp-Geflatter mit einer Tesla-Benachrichtigung pro Runde.

**Ehrlichere Karten.** Ein heizender Warmwasserstab heißt jetzt „Heizt"
(nicht „Bereit") und zeigt seine Leistung groß; das Wallbox-Ziel springt
nicht mehr zwischen zwei Werten; lädt der Mindest-Ladestand dein Auto,
obwohl „Solar" gewählt ist, erklärt die Karte warum; und Änderungen am
Auto-Ladestrom kommen prompt an, auch wenn die Cloud des Autos trödelt.

**Robustheit unter der Haube.** Geräte-Rückfall-Wartezeiten überleben jetzt
einen Neustart, Einheiten-Wechsel einer Integration (kW→W) heilen sich
selbst, dauerhaft stumme Sensoren erscheinen in der Diagnose, und ein
hängendes Gerät bremst die Kommandos der anderen nicht mehr aus.

## 1.2.112

**Meine Solar-Prognose lernt jetzt aus deiner Anlage.**
Die Wettervorhersage von Forecast.Solar lag für manche Anlagen dauerhaft
daneben — an einem wolkenlosen Tag habe ich 38 kWh angesagt, deine Anlage
hat 60 kWh erzeugt. Ab jetzt merke ich mir, was ich vorhergesagt habe und
was wirklich rauskam, und korrigiere die Prognose damit selbst: nach ein
paar Tagen um den gemessenen Faktor, nach zwei Wochen mit einem Modell, das
auch Tageszeit-Muster kennt. Die Korrektur überlebt Updates und startet für
jede Anlage individuell — änderst du deine PV-Flächen oder den Standort,
lerne ich ehrlich von vorn.

## 1.2.111

**Sonnenüberschuss heißt jetzt wirklich Überschuss — auch im Tagesplan.**
Der Planer rechnete bisher mit der rohen Solar-Prognose: Standen morgens
0,7 kW Erzeugung in der Vorhersage, galt das als „Überschuss", und ein
3-kW-Heizstab wurde eingeschaltet — der Strom kam dann größtenteils aus dem
Netz, erzählt als „Sonnenstrom". Jetzt zieht der Planer den gemessenen
Hausverbrauch ab, und ein Überschuss-Verbraucher wird nur noch eingeplant,
wenn die Sonne ihn wirklich ganz tragen kann.

**Zusatzheizungen schalten nur noch am Messwert.**
Heizstab, „Nur Sonne"-Heizer und Überschuss-Zeitfenster folgen keinem
Prognose-Plan mehr: Sie starten erst, wenn der Netzzähler den Überschuss
live bestätigt — genau wie das Überschussladen der Wallbox. Der Plan zeigt
weiterhin die Vorschau für den Tag; geschaltet wird nach der Wirklichkeit.
„Jetzt heizen" bleibt unverändert dein Befehl und läuft sofort.

## 1.2.108

**Ich sage dir immer, was WIRKLICH los ist — und warum.**
Großer Ehrlichkeits-Durchgang durch Home- und Energie-Tab: Jede Zeile im
Tagesplan nennt jetzt die echte Ursache statt einer Vermutung. Ein pausiertes
Auto heißt „Pausiert — von dir" (früher konnte da fälschlich „fertig
geladen" stehen), ein volles Auto „Ladelimit erreicht", ein Auto das nichts
annimmt bekommt die ehrliche Stall-Erklärung. Beim Wolkenloch behaupte ich
kein „mit Sonnenstrom" mehr, wenn der Strom messbar teils aus dem Netz kommt,
und ein unbestätigtes Kommando trägt „gesendet" statt „erledigt ✓".

**Gleiche Wörter überall, keine Fachbegriffe mehr.**
Geräte-, Aktion- und Home-Tab sprechen jetzt dasselbe Status-Vokabular
(eine leere Wallbox heißt überall „Kein Auto verbunden" — und sie
verschwindet nicht mehr aus der „Gerade jetzt"-Liste, sondern sagt es).
Rohe Technik-Wörter wie „unavailable" oder „paused_by_car" erreichen die
App nicht mehr. Die Kopfzeilen-Pille zeigt den echten Zustand (Gerät
offline, Verbindung wackelig, Hinweise) statt einem fixen „Alles läuft".

**Ehrliche Kurven und Zahlen im Energie-Tab.**
Die „Heute"-Kurve nutzt den gemessenen Netzbezug — Abende aus dem Akku sind
nicht mehr rot als „aus Netz" gefärbt, Messlücken sind echte Lücken statt
erfundener Null-Einbrüche, und „Eingespeist" hat eine eigene, klar
unterscheidbare Farbe. Die Woher/Wohin-Bilanz zählt netzgeladenen
Speicherstrom nicht mehr doppelt. Friert die Verbindung ein, merke ich das
jetzt binnen ~1 Minute und verbinde neu, statt alte Werte als aktuell zu
zeigen.

**VW-Ladestand wieder frisch.**
Ein VW konnte tagelang einen alten Ladestand zeigen (87 % bei echten
100 %) — ich lese jetzt den neuesten Datenkanal und stemple den Ladestand
mit seiner Messzeit, damit bei zwei Autos an einer Wallbox das richtige
gewinnt.

## 1.2.107

**Solar-Laden startet erst, wenn es sich lohnt.**
Ein neuer Ladestart braucht jetzt spürbaren Überschuss (mit feinregelbarem
Auto ab ~2,1 kW, sonst ab ~4,8 kW) — vorher habe ich in der Abenddämmerung
noch 1-2-Ampere-Ladungen gestartet, die nach wenigen Minuten wieder
pausierten (unnötige Schaltungen und Handy-Meldungen für ein paar Wattstunden).
Läuft das Laden bereits, regle ich wie gewohnt bis ganz hinunter mit, bevor
ich stoppe — es wird also keine Sonne verschenkt.

## 1.2.106

**Keine Lade-Unterbrechungs-Meldungen im Minutentakt mehr.**
Nach einem von mir ausgelösten Lade-Stopp starte ich frühestens nach
5 Minuten wieder — jetzt garantiert an der Stelle, an der das Kommando die
Wallbox verlässt. Vorher konnte ein nachlaufender Zähler-Messwert die
Wartezeit austricksen (Stopp und 58 Sekunden später wieder Start), und jede
solche Paarung schaltete das Schütz und schickte dir eine „Laden
unterbrochen"-Meldung der Tesla-App aufs Handy. Ein Tipp in der Franzl-App
wartet natürlich nie.

## 1.2.105

**Ehrlichere Worte im Offen-Modus.**
Die Begleittexte sagen jetzt, was der Offen-Modus wirklich tut: Ich halte die
Wallbox freigegeben, den Ladestrom regelst du an der Wallbox oder in der
Hersteller-App — ich behaupte keine „volle Leistung" mehr, die ich weder
erzwinge noch gemessen habe.

## 1.2.104

**„Frei laden" respektiert deine Einstellungen aus der Hersteller-App.**
Stellst du die Ladestromstärke direkt in der Wallbox-App (z. B. NRGkick) oder
in Home Assistant ein, lasse ich sie jetzt in Ruhe — vorher habe ich sie im
Frei-Modus binnen 2 Minuten wieder auf Vollstrom gestellt. Nur ein
hängengebliebenes 0 A (alte Pause) korrigiere ich weiterhin, damit jedes
angesteckte Auto sicher lädt. Stoppen willst du? Dafür ist der Pause-Modus da.

## 1.2.103

**Wichtig: Solar-Laden rechnet manuelles Laden jetzt richtig ein.**
- Lädt ein Auto manuell mit voller Leistung („Frei laden"), zählt dieser Bezug
  nicht mehr als verteilbarer Überschuss — vorher konnte das zweite Auto im
  Solar-Modus dadurch weiterladen und die Hausbatterie leerziehen.
- „Jetzt heizen" räumt sich nach Ablauf wieder auf: der Warmwasser-Boost-Modus
  blieb bisher dauerhaft „aktiv" hängen, sobald der 2-Stunden-Boost vorbei war
  (die App zeigte dann fälschlich „Stopp" statt „Jetzt heizen").

## 1.2.102

**Feinschliff der Wallbox-Regelung + stabilere Datenbank.**
- Nach einem Lade-Stopp zählt der kurz nachlaufende Zähler-Messwert nicht mehr
  als „lädt noch" — damit greift die 5-Minuten-Wartezeit vor dem Neustart jetzt
  lückenlos (vorher konnte eine Wolke in Einzelfällen doch einen 2-Minuten-
  Neustart auslösen).
- Auch Boiler, Pool und Steckdosen-Heizer schalten jetzt mit Mindestabstand
  (5 Minuten zwischen Aus und Wieder-Ein) — schont die Relais bei wechselhaftem
  Wetter, genau wie an der Wallbox.
- Ein Auto, das gerade nichts annimmt, füllt den Tagesplan nicht mehr mit
  Wiederholungszeilen.
- Ein seltener Datenbank-Konflikt zwischen zwei internen Abläufen (einmalig am
  12.07. aufgetreten) ist konstruktiv ausgeschlossen.

## 1.2.101

**Ruhigere Wallbox-Regelung: weniger Funkverkehr, kein Schaltungs-Flattern, kein Hängenbleiben.**
- Ich schicke Wallbox-Kommandos nur noch, wenn sich wirklich etwas ändern soll —
  vorher habe ich unveränderte Werte alle 2 Minuten neu geschrieben (eine Nacht
  am vollen Auto: über 300 unnötige Kommandos). Jetzt lese ich erst nach und
  schreibe nur bei Abweichung; App-Tipps wirken weiterhin sofort.
- Bei wechselhaftem Wetter warte ich nach einem Lade-Stopp jetzt 5 Minuten,
  bevor ich wieder starte — vorher konnte ein Wolkenmorgen das Wallbox-Schütz
  im Minutentakt schalten (unnötiger Verschleiß, hängende Ladefreigaben).
- Wenn ein Abschalt-Kommando fehlschlägt (z. B. Wallbox kurz nicht erreichbar),
  versuche ich es jetzt automatisch erneut — vorher konnte die Wallbox dann
  dauerhaft freigegeben bleiben.
- Ehrlichere Energie-Charts: Stunden, in denen ein Messwert komplett fehlte
  (z. B. Home-Assistant-Ausfall), zeigen jetzt eine Lücke statt einer falschen 0.

## 1.2.100

**Korrektur-Build: Laden startet nach einer Pause wieder zuverlässig.**
1.2.99 wurde versehentlich mit einem zurückgesetzten Teilstand gebaut — dadurch fehlte
der Fix, mit dem das Laden nach einer von mir ausgelösten Pause (z. B. Wolken im
Solar-Modus) wieder von selbst startet. Ohne ihn blieb die Wallbox nach einer Pause
hängen, bis das Kabel neu angesteckt wurde. 1.2.100 enthält alles aus 1.2.99 plus
diesen Wiederanlauf-Fix. Bitte direkt aktualisieren.

## 1.2.99

**Kein Blindflug mehr: Solar-Laden pausiert ehrlich, wenn der Netzzähler ausfällt.**
Anlass war ein echter Vorfall: Der Router hatte dem Wechselrichter eine neue IP gegeben,
Home Assistant verlor den Netzzähler — und das „Solarladen" lief stundenlang mit voller
Leistung aus Batterie und Netz weiter. Vier Fixes:

- **Solar-Modus pausiert, statt blind zu laden.** Liefert dein Netzzähler keine Daten
  (Integration gestört, IP geändert), lade ich nicht mehr stur nach Prognose-Volllast,
  sondern pausiere und sage warum: „Netzzähler liefert nicht — ich kann den Überschuss
  nicht messen."
- **Du bekommst eine Push-Nachricht, wenn der Netzzähler ausfällt** (nach 15 Minuten,
  höchstens 1× pro Tag) — inklusive Hinweis, wo ich deine Geräte im Netzwerk jetzt
  gefunden habe (z. B. „Fronius: 10.0.0.11"), damit du die Integration in Home
  Assistant schnell reparieren kannst.
- **„Jetzt laden mit X kW" wird nie mehr überschrieben.** Dein eingestellter Wert
  deckelt ab sofort jede automatische Entscheidung — vorher konnte die Mindestladung
  deinen 10-A-Wunsch still mit Volllast übersteuern.
- **Ehrlicher Batteriewert:** Kann ein Wechselrichter die Batterie-Leistung nicht
  liefern, zeige ich „unbekannt" statt fälschlich „0 W" zu speichern.

## 1.2.98

**Wallbox-Ehrlichkeit: dein Auto, dein Ladegerät, richtig angezeigt.**
Vier Dinge, die beim Testen mit zwei Wallboxen + zwei Autos schieflagen — jetzt sauber:

- **Eine zweite, über Home Assistant gesteuerte Wallbox (z. B. NRGKick) taucht wieder auf.**
  Sie wurde beim Start fälschlich als „nur lesen" abgestempelt, weil sie auch einen direkten
  Netzwerk-Anschluss anbietet, den sie gar nicht braucht — jetzt bleibt sie steuerbar und ein
  falsch gesetzter Zustand heilt sich beim nächsten Start selbst.
- **„Kein Auto verbunden", obwohl das Auto steckt — behoben.** Manche Wallboxen hatten ihren
  echten Steckerzustand nicht angebunden, sodass Franzl aus „0 W" fälschlich auf „kein Auto"
  schloss (obwohl das Auto nur voll/pausiert war). Der echte Stecker-Status wird jetzt
  automatisch verbunden — auch für schon eingerichtete Wallboxen.
- **Ladestrom-Regler geht wieder bis zum Wallbox-Maximum.** Ein verknüpftes Auto (Tesla)
  konnte den Regler fälschlich auf z. B. 5 A deckeln, während real 15 A flossen. Jetzt führt
  die Wallbox-Grenze, und die Auto-Feinregelung wird nur noch fürs Laden **unter** 6 A genutzt.
  Das „Ziel" zeigt nie mehr weniger an als tatsächlich fließt.
- **Solar-Pause sieht nicht mehr aus wie ein Defekt.** Pausiert Franzl mangels Sonne, wird das
  Ladeziel jetzt sauber auf 0 zurückgesetzt statt ein altes „15 A" stehenzulassen.

## 1.2.95

**Automatische Updates — und mehr Kontrolle über dein Zuhause.**
Ich halte mich, Home Assistant und das Betriebssystem ab jetzt selbst aktuell — im Hintergrund,
meist nachts. Du musst nie mehr in Home Assistant. Sichtbar und steuerbar unter Mehr → System
(Version, Auto-Update-Schalter, Wartungsfenster). Neu außerdem: ein klares Rollenmodell
(ein:e Eigentümer:in + beliebig viele Verwalter:innen pro Zuhause) und Zuhause-Teilen per
Einladungs-Link.

## 1.2.93

**Marken-Ehrlichkeit: läuft es bei dir, läuft es auch bei anderen — oder Franzl sagt's.**
Vor den ersten echten Tests mit fremden Anlagen hab ich alles durchgesehen, was auf meiner
eigenen Box gut läuft, auf einer anderen Marke nach simpler Installation aber still gebrochen
oder falsch gewesen wäre.

- **Wärmepumpe & Klima erreichen jetzt wirklich ihre Wunschtemperatur.** Der Zeitplan-Regler
  schreibt sein Temperaturband jetzt auch an die Anlage — vorher stellte Franzl nur an/aus und
  die Solltemperatur kam nie an (nur Warmwasser/Pool waren davon verschont). SG-Ready-Wärmepumpen
  ohne verdrahtete Relais werden ehrlich nur angezeigt, nicht mit einem toten Regler versehen.
- **Ehrliche Ersparnis.** Der Arbitrage-Modus (billig aus dem Netz laden, teuer entladen) wird nur
  noch bei Batterien angeboten, die das wirklich können (Sonnen/Huawei/Senec/AlphaESS) — sonst
  hätte der Plan Euro-Ersparnis für etwas gutgeschrieben, das die Hardware gar nicht ausführt.
  Auch die Berichte zeigen kein erfundenes „0 € gespart" / „0 % autark" mehr, wenn es dafür keine
  Datengrundlage gibt.
- **Mehr Wallboxen steuerbar.** Easee und Zaptec lassen sich wieder direkt in der App bedienen;
  der Ampere-Regler erscheint nur, wo die Wallbox den Strom auch wirklich feinregeln kann; 1- oder
  3-phasig ist jetzt wählbar (falsche Annahme verschenkte bei 1-phasigen Boxen Sonne).
- **Zähler-Rolle wird beim Einrichten klar gefragt.** Ein Sensor am Wechselrichter misst deine
  Erzeugung, einer am Netzanschluss den Bezug — das kann die App nicht raten, also fragt sie es
  jetzt am Live-Wert (statt still „Netzzähler" anzunehmen und Autarkie/Überschuss zu verfälschen).
- **Akku-Richtung in einem Tap.** Zeigt die App „entlädt", obwohl dein Akku gerade lädt (oder
  umgekehrt)? Ein Tipp im Akku-Detail dreht das Vorzeichen um — und meine automatische Kalibrierung
  kämpft nie gegen deine Entscheidung.
- **Sonnen lokal steuerbar** (IP + Auth-Token) und **Kostal findet sich nach einem IP-Wechsel im
  Netz selbst wieder.** HT/NT-Tarif ist beim Einrichten jetzt vollständig (Fenster + Wochenende).

Außerdem: die Zuhause-Zeile erfindet keine „keine Sonne"-Meldung mehr für Häuser ohne PV, und
sicherheitsseitig fällt die Grid-Zähler-Anbindung nicht mehr still auf eine ungeprüfte
TLS-Verbindung zurück.

## 1.2.92

**Frischere Live-Werte beim Laden — Franzl stellt den Zähler-Takt der Wallbox ein.**
OCPP-Wallboxen melden Ladestrom und Leistung nur in einem einstellbaren Takt — die
Home-Assistant-Integration setzt ihn bei jeder Verbindung auf ihren Standard (60 Sekunden)
zurück. Franzl gleicht das jetzt automatisch ab: einmal pro Stunde wird der ECHTE Wert am
Ladegerät gelesen und nur dann auf 30 Sekunden gesenkt, wenn er höher steht — ein schnellerer
Wert (vom Installateur oder aus der Integration) wird respektiert und nie verlangsamt.
Ehrlich bleibt's: Meldet das Ladegerät „erst nach Neustart aktiv", wird das so protokolliert
statt als erledigt behauptet; Nicht-OCPP-Wallboxen werden gar nicht erst angesprochen.
Abschaltbar pro Gerät (`ocpp_meter_sync: false`), Ziel-Takt einstellbar
(`ocpp_meter_interval_s`, Minimum 10 s).

## 1.2.91

**Laden spricht Ampere — und die Karte zeigt sofort, was passieren soll.**
Beim Ladestart zeigt die Wallbox-Karte jetzt sofort das Ziel („Ziel 6 A") mit ehrlichem
„Ladestrom 0 A", bis der Zähler wirklich Strom meldet — man sieht: es soll geladen werden, es
fließt nur noch nichts. Franzls Text behauptet dabei nichts mehr („Ich starte das Laden mit
Sonnenüberschuss"); erst ab echtem Fluss heißt es „Ich lade dein Auto mit 6 A Sonnenüberschuss"
— mit der GEMESSENEN Stromstärke, in Ampere statt kW (auch „am Minimum (6 A)" und „Ich biete
X A an"). Die Ersparnis wird konsequent nur noch für real fließenden Strom gutgeschrieben.
Außerdem folgen Ladelimit- und Ladestrom-Regler jetzt externen Änderungen (Tesla-App, andere
Session) statt auf dem zuletzt gezogenen Wert zu kleben.

**Du siehst jetzt, dass dein Befehl ankommt.**
Jeder Tap auf ein Bedien-Element (Laden, Stopp, Jetzt heizen …) zeigt direkt am getippten Knopf
einen kleinen Fortschritt: Kreisel solange der Befehl unterwegs ist, dann ✓ (angekommen) oder ✗
(fehlgeschlagen, mit Grund). Und die tiefere Wahrheit gleich mit: Das Gateway prüft jeden
User-Befehl am Gerät nach — schlägt diese Verifikation fehl, erscheint ehrlich „Befehl kam nicht
an" direkt auf der Karte (und verschwindet, sobald ein Befehl wieder bestätigt wird).

**Der Tagesplan-Rückblick behauptet keine unbestätigten Erfolge mehr.**
Manche Steuerwege (z. B. herstellereigene Dienste ohne Rücklesewert) liefern nur ein „Befehl
angenommen" — kein Beweis, dass wirklich geschaltet wurde. Solche Einträge standen im Rückblick
trotzdem als erledigt. Jetzt heißt es dort ehrlich „gesendet, konnte ich nicht bestätigen";
sobald der Zähler echten Fluss misst, wird der Eintrag automatisch zum bestätigten „erledigt"
hochgestuft. Batterie-Zwangsladen (Huawei) wird zusätzlich gegen die gemessene Batterieleistung
gegengeprüft. Und in den Geräte-Details verschwinden Fehler nicht mehr stillschweigend —
fehlgeschlagenes Verknüpfen/Entfernen (Fahrzeug, Zähler-Rolle, Fühler) zeigt jetzt eine
Fehlermeldung und stellt den vorherigen Zustand wieder her.

## 1.2.90

**Neu: „Batterie zuerst, bis X %" — Sonnen-Vorrang mit Puffer.**
In der Überschuss-Reihenfolge (Mehr-Tab) kann die Batterie jetzt eine Grenze bekommen: Bis z. B.
60 % füllt sie sich zuerst — als Puffer fürs Haus. Ab da lässt sie Auto, Warmwasser & Co den
Vortritt: Die bekommen die Sonne direkt, die Batterie lädt fertig, sobald die anderen versorgt
sind. Franzl erklärt die Übergabe ehrlich („Die Batterie hat ihre 60 % — dein Auto geht jetzt
vor."). Ohne Grenze bleibt alles wie bisher; bei unbekanntem Batteriestand wird nie umgeschaltet.

**Ersparnis zeigt jetzt den echten Sonnen-Wert (auch bei Fixpreis-Tarif).**
Bisher zählte die Ersparnis nur Preisunterschiede — bei einem Fixpreis-Tarif stand da immer 0 €,
obwohl jede selbst verbrauchte Sonnen-kWh real Geld spart (Netzbezug ersetzt statt für wenige Cent
eingespeist). Jetzt wird genau diese Differenz (Strompreis − Einspeisevergütung) gutgeschrieben —
im Tagesplan, in den Berichten und live beim Solar-Laden/Aufheizen. Ehrlich bleibt's: Ein Gerät,
das messbar nichts zieht, verdient auch nichts.

**Ehrlichere Live-Texte beim Aufheizen.**
„Ich heize dein Wasser mit 3,7 kW Sonne" behauptete einen Fluss, den der Zähler manchmal
widerlegte (Boiler am eigenen Temperatur-Limit, 0 W). Jetzt nennt Franzl nur noch GEMESSENE
Leistung („mit 2,9 kW Sonne"); solange nichts gemessen fließt, heißt es ehrlich „mit Sonne
(bis zu 3,7 kW frei)". Und statt „53 → 53 °C" steht da jetzt „fast 53 °C".

**Karten zeigen echte Zustände statt interner Codes.**
Sobald Franzl ein Gerät aktiv steuerte, stand auf den Karten das rohe interne Kürzel („off",
„charge", „solar") statt eines ehrlichen Zustands. Jetzt zeigt der Status immer den GEMESSENEN
Gerätezustand in verständlicher Sprache — was Franzl gerade vorhat, steht separat als Hinweis
daneben und wird nicht mehr als Zustand behauptet, bevor der Befehl bestätigt ist. Außerdem:
Die Tagesplan-Live-Zeile zeigt kein „Auto 0,0 kW" mehr, wenn gar kein Auto angesteckt ist
(wartendes Auto heißt ehrlich „wartet"); nach dem Lade-Stopp bleiben keine Geister-Werte stehen
(Ziel, Auto-Strom-Regler und der „Tagesziel pausiert"-Hinweis folgen live); und bei mehreren
Batteriespeichern ist der Haushalts-Ladestand jetzt kapazitätsgewichtet statt zufällig.

**Warmwasser & Heizung: Temperatur endlich auf der Aktion-Karte.**
Die thermischen Karten (Ohmpilot, Wärmepumpe, Pool) zeigten nur „Bereit" und einen Knopf — jetzt
stehen Ist-Temperatur und dein Komfort-Band groß darauf („Wasser 53 °C · Band 45–55 °C"), auch im
Ruhezustand. Beim aktiven Heizen kommt die gemessene Leistung als kleine Zeile dazu. Und überall,
wo Strom EINGESTELLT wird, heißt es jetzt einheitlich „Mit X A laden" — „Ladestrom" ist für den
gemessenen Wert reserviert (ein Wort, eine Bedeutung; Ampere statt kW im Lade-Kontext).

**Wallbox-Karte: Ladestrom & Ziel groß — und ehrlich.**
Die relevanten Live-Werte (Ladestrom, Zielstrom) stehen jetzt groß auf der Aktion-Karte; kW ist
nur noch eine kleine Kontextzeile. Franzls Erklär-Box erscheint nur noch, wenn es etwas zu
erklären gibt (kein Ladebedarf, warte auf Sonne, Auto nimmt nichts) — beim normalen Laden sagen
die Zahlen alles. Und das „Ziel" kommt jetzt von den tatsächlich kommandierten Auto-Ampere
(dieselbe Zahl wie in der Tesla-App), nicht mehr von der Wallbox-Entity, die auf OCPP-Ladegeräten
konstant den Nennstrom meldet (live: „Ziel 16 A", während das Auto mit 5–6 A geregelt wurde).

**Nachvollziehbarer Optimierer: Plan wird gespeichert.**
Der aktuelle 24-h-Plan wird jetzt stundengenau gespeichert (7 Tage rückwirkend eingefroren) und
ist pro Haushalt abrufbar — damit lässt sich erstmals sauber prüfen: Was war für 14:00 geplant,
was wurde ausgeführt, was wurde gemessen? Zusätzlich meldet der Optimierer seinen mathematischen
Plan-Güte-Wert im Health-Status.

## 1.2.89

**Ohmpilot zuverlässiger angebunden (ohne ihn öfter anzusprechen).**
Der Fronius Ohmpilot hat einen langsamen, empfindlichen eigenen Webserver — vereinzelt lief die
Verbindung in einen Timeout (u. a. schlug der stündliche Max-Temperatur-Abgleich fehl). Franzl
baut die Verbindung jetzt jedes Mal frisch auf (statt eine alte offenzuhalten) und versucht es bei
einem Aussetzer genau EINMAL erneut. Die Abfrage-Häufigkeit bleibt unverändert schonend
(Lesewerte kommen über Home Assistant, Steuerbefehle nur alle paar Minuten) — der Fix macht die
seltenen Zugriffe nur zuverlässiger, nicht häufiger.

## 1.2.88

**Mehr Geräte steuerbar: Easee-Wallbox & Huawei-Batterie über ihre HA-Dienste.**
- **Easee-Wallbox lädt jetzt gesteuert:** Die Easee-Integration bietet keine
  schreibbare Strom-Entität — der Ladestrom wird nur über einen Dienst gesetzt,
  der die Wallbox an ihrer Geräte-ID adressiert. Franzl spricht diesen jetzt an
  (0–32 A, 0 A = Pause), damit Easee-Boxen am PV-Überschuss teilnehmen statt nur
  zuzuschauen.
- **Huawei-Batterie: präzises Laden/Entladen für Arbitrage:** Statt nur den
  Betriebsmodus umzuschalten, kann Franzl die Huawei-/LUNA2000-Batterie jetzt mit
  einer Ziel-Leistung laden/entladen (und danach sauber ans Wechselrichter-EMS
  zurückgeben). Fällt automatisch auf den Modus-Schalter zurück, wenn die
  Geräte-ID fehlt.
- Beide Steuerwege sind gegen die offizielle Integrations-Doku verifiziert; ohne
  auflösbare Geräte-ID wird ehrlich nichts gesendet (kein Blindkommando).

## 1.2.87

**Feinregelung Solarladen: unter 6 A übers Auto, ehrliche Pause, Sicherungs-Deckel bleibt.**
Drei Verbesserungen beim PV-Überschussladen:
- **Unter 6 A laden:** Die Wallbox kann (3-phasig) nicht unter ~4,1 kW. Bei wenig Sonne fährt
  Franzl jetzt das verknüpfte Auto direkt auf den kleineren Strom herunter, statt auf dem
  Wallbox-Minimum zu kleben oder abzubrechen — so wird auch der letzte Sonnen-Rest genutzt.
- **Ehrliche Pause statt Netz/Akku anzapfen:** Reicht die Sonne nicht mehr und der Hausakku
  müsste einspringen, pausiert Franzl das Auto sofort — statt es 10 Minuten „am Minimum" weiter
  aus Akku/Netz zu speisen.
- **Sicherungs-Deckel bleibt respektiert:** Das Zurücksetzen eines hängengebliebenen 0-A-Limits
  passiert jetzt nur noch, wenn die echte Leistungsmessung „hängt" — ein legitim gesetzter
  Installations-/Sicherungs-Deckel wird nicht mehr überschrieben.
- **Pause richtig stoppen (behebt nächtliche „Set charging profile failed"-Warnungen):** Manche
  OCPP-Ladegeräte (z. B. ABB Terra AC) lehnen ein 0-Ampere-Ladeprofil ab — Franzl schickte es
  trotzdem alle 2 Minuten (Warnungs-Spam, und die Wallbox pausierte in Wahrheit nicht). Jetzt
  pausiert Franzl über den Lade-Schalter (Transaktion stoppen), und nur dann, wenn wirklich
  geladen wird — hat das Auto schon selbst gestoppt, bleibt es still.

## 1.2.86

**Smarter laden: Wallbox zuerst, Auto-API nur wenn nötig.**
Zum Ladestart bietet Franzl den Strom jetzt zuerst über die Wallbox an — moderne Autos starten
darauf von selbst, ganz ohne Fahrzeug-Befehl. Nur wenn das Auto nach kurzer Wartezeit trotz
angebotenem Strom nichts nimmt (z. B. im Auto-App gestoppt), schickt Franzl EINEN gezielten
Start-Befehl an die Fahrzeug-API. Das spart unnötige App-/Cloud-Aufrufe und beendet die
Fehlversuche. Außerdem ehrlicher: solange das Auto nichts zieht, steht „dein Auto nimmt gerade
nichts" statt „lädt X kW".

## 1.2.85

**Fix: Wallbox blieb auf 0 A „hängen" — Auto lud nie, obwohl „lädt" angezeigt wurde.**
Ein alter, überschriebener Steuer-Pfad hatte im Ladegerät ein dauerhaftes 0-Ampere-Limit
hinterlegt, das jede spätere Ladefreigabe auf 0 deckelte (Tesla meldete dann „kein Strom /
Wallbox nicht bereit"). Franzl räumt dieses Limit jetzt beim Ladestart automatisch weg —
danach fließt der Strom normal. Live verifiziert an einem echten ABB Terra AC.

## 1.2.84

**Fix: Wallbox-Laden über OCPP (z. B. ABB Terra AC) funktioniert jetzt wirklich.**
Der Ladestrom wird jetzt per OCPP-Ladeprofil gesetzt (`set_charge_rate`, TxProfile) statt
über den „Maximalstrom"-Regler — den manche Ladegeräte (ABB Terra AC) ablehnen, weshalb gar
kein Strom angeboten wurde und das Auto trotz „lädt"-Anzeige nichts zog. Zusätzlich liest Franzl
das echte Ladelimit des Autos jetzt live aus (statt es auf 100 % zu schätzen), damit er nicht
gegen ein bereits erreichtes Limit „lädt". Betrifft nur OCPP-Ladegeräte; andere bleiben unverändert.

## 1.2.83

**Fix: PV-Überschuss fürs Auto — Hausakku hat den Überschuss nicht mehr weg.**
Der Überschuss wird jetzt korrekt als „Sonne minus Hausverbrauch" berechnet (vorher fälschlich
nur der Netz-Export, der Auto, Warmwasser und Akku schon abgezogen hatte). Steht das Auto in der
Überschuss-Reihenfolge über der Batterie, bekommt es die Sonne zuerst — der Akku lädt dann aus dem
Rest, ganz von selbst. Betrifft Solar-Laden der Wallbox und das Aufheizen von Warmwasser/Heizung.

## 1.2.82

**Fix: „Steuerbar machen" für Hybrid-Wechselrichter-Batterien (z. B. Fronius GEN24).**
Der Verbindungstest beim Einrichten schlug fälschlich mit „Gerät hat nicht geantwortet" fehl,
wenn der native Zugang nur die Batterie liefert (PV kommt weiter über Home Assistant) —
jetzt wird eine unbekannte PV-Leistung ehrlich als „unbekannt" behandelt statt den Test
abstürzen zu lassen.

## 1.2.81

**Großer Optimierer- und Geräte-Verlässlichkeits-Release.** Ein vollständiger Audit der
Optimierer-Pipeline (Eingänge → Planung → Ausführung) und eine Doku-Verifikation aller
Hersteller-Anbindungen — vieles davon war „verdrahtet, aber wirkungslos" und ist jetzt echt.

**Optimierer:**
- **Was Franzl einschaltet, schaltet er auch wieder ab.** Relais-Heizstäbe, Smart-Plugs und
  Batterie-Vorgaben werden am Fenster-Ende aktiv beendet statt still liegengelassen. Was DU
  eingeschaltet hast, fasst Franzl nie an.
- **Deine Eingriffe schlagen den Plan — überall.** Pause/Aus/Urlaub gewinnen in Planung UND
  Live-Regelung; ein späterer Einmal-Wunsch (z. B. „heute noch Warmwasser") übersteuert ein
  Aus-Fenster bis zur Deadline. Wallbox-Pause ist absolut.
- **Der Plan denkt über Mitternacht hinaus:** „bereit bis 06:00" nutzt jetzt das günstige
  Nachttal statt abends teuer vorzuladen (rollierender 24-Stunden-Horizont).
- **Sofort-Laden, Frei-Modus und Mindestladung wirken jetzt auch im präzisen Planer** (vorher
  fiel er dafür still auf die einfache Logik zurück); unerfüllbare Wünsche werden ehrlich als
  „nicht vollständig erreichbar" erzählt.
- **Live-Prioritäten laufen auch ohne Plan:** Mindestladung, Solar-Überschussladen und
  Frei-Modus brauchen keinen frischen Plan mehr; ein veralteter Plan wird erkannt (/health).
- **Batterie: Franzl überstimmt dein Speicher-System nur noch bei echtem Mehrwert.** Im
  Eigenverbrauch regelt der Wechselrichter selbst; aktiv steuert Franzl nur Arbitrage (Opt-in)
  und die neue **Entlade-Sperre** („Zurückhalten" für teurere Abendstunden) — am Fronius GEN24
  live an echter Hardware verifiziert, mit eingebautem Failsafe.
- Wallbox-Elektrik (Phasen/Max-Ampere) ist jetzt einstellbar (Experten-Karte) und wird im
  Planer wirklich respektiert; Hausanschluss-Limit + Reserve neu konfigurierbar.

**Fahrzeuge:**
- Tesla-Kommandos laufen über EINEN signierten Pfad; der Kommando-Proxy ist als Add-on-Option
  `tesla_command_proxy_url` konfigurierbar. Ein schlafendes Auto wird nicht mehr alle zwei
  Minuten unnötig geweckt.

**Geräte-Anbindungen (Doku-Verifikation aller 19 Hersteller-Clients):**
- 13 Anbindungen gegen die offizielle Hersteller-Doku korrigiert — u. a. Kostal (Messwerte +
  Entlade-Sperre statt versehentlicher Dauer-Sperre), SMA (echtes SMA-Register-Profil), Nibe
  S-Serie (komplett korrigierte Register), IDM (Status-Read funktioniert jetzt), KEBA
  (Antworten kommen jetzt wirklich an), Heidelberg/Mennekes/ABL (korrekte Zustände, sichere
  Pausen-Semantik), openWB Pro/NRGkick (echte API-Felder), go-e (Fehler werden erkannt).
- Wallbox-Watchdogs laufen jetzt zuverlässig mit, solange Franzl eine Vorgabe hält.
- Steuer-Pfade ohne belegbare Freigabe-Semantik bleiben bewusst gesperrt statt riskiert.

**App-Hinweis:** Die zugehörige App-Version bringt den „Modbus am Wechselrichter aktivieren"-
Leitfaden im „Steuerbar machen"-Flow und Zeitzonen-korrekte Wunsch-/Urlaubs-Zeiten.

## 1.2.80

**„Dein Tag"-Jetzt-Zeile folgt in ruhigen Momenten dem echten Stromfluss.**
Wenn gerade nichts aktiv gesteuert wird (kein PV-Überschuss, kein Ziel zu erzwingen), erzählt die
Jetzt-Zeile jetzt ehrlich, **woher dein Haus gerade den Strom bezieht** — aus der gemessenen
Wirklichkeit, nicht geraten:
- Akku trägt das Haus → „Keine Sonne gerade — dein Haus läuft aus dem Akku. Alles versorgt."
- wenig Sonne + Akku → „…aus Akku und Restsonne."
- Netzbezug → „…dein Haus läuft aus dem Netz."
- Sonne deckt/überschüssig → „Die Sonne deckt gerade dein Haus." / „…es bleibt sogar Überschuss."

Das ersetzt die faktische, aber wenig hilfreiche Zeile „Dein Auto ist verbunden, nimmt gerade aber
keinen Strom.", wenn das Auto ohnehin nichts tut. Sobald wirklich etwas läuft (Laden/Heizen), zeigt
die Zeile wieder das Gerät. Große Verbraucher sieht man automatisch, weil sich damit der Fluss (Netz/
Verbrauch) ändert. Ohne Netzzähler bleibt es bei der Geräte-/Ruhe-Zeile (keine Fluss-Behauptung).

## 1.2.79

**Meldungs-Durchgang: restliche unehrliche/leere Formulierungen bereinigt.**
- **Volles Auto sagt nicht mehr „wartet".** Ein angestecktes Auto, das sein Ladelimit erreicht hat,
  zeigt jetzt „geladen" statt „wartet" (es wartet auf nichts — es ist fertig).
- **Kein „Ich pausiere dein Auto — Auto bei 85% …" mehr:** ein Grund, der schon ein vollständiger
  Satz ist (Live-Controller), steht für sich; nur Planner-Fragmente bekommen den „Ich pausiere"-Rahmen.
- **Ruhe-Schlagzeile ehrlich:** „Gerade läuft alles ruhig — alles ist versorgt." statt „… und warte
  auf den besten Moment." (Letzteres versprach eine Aktion, die evtl. nie kommt.)
- **Keine „?"-Platzhalter mehr** für Laien: fehlt eine Deadline/Preis, wird die Klausel weggelassen
  („Geplant — bereit" statt „… bereit bis ?").

## 1.2.78

**„Dein Tag" & Franzls Tipp: keine erfundenen Gründe, keine hohlen Meldungen mehr.**
Der Optimierer sagt jetzt überall den ECHTEN Grund, statt einen zu raten — abgeleitet aus den Daten,
die die Entscheidung ohnehin getroffen hat.
- **Kein falsches „warm genug" mehr.** Wenn das Warmwasser gerade nicht heizt, weil im Solar-Modus
  kein PV-Überschuss da ist, sagt „Dein Tag" das auch so („Warte auf Sonnenüberschuss") — statt
  fälschlich „warm genug" zu behaupten. „Auf Zieltemperatur" nur, wenn die Temperatur das Ziel
  wirklich erreicht hat. Betrifft Controller-Default, Planner-Aus-Zeiten und die Jetzt-Zeile.
- **Kaputte/irreführende Formulierungen raus:** „— Aus — kein PV-Überschuss" und „Pausiert —
  Pausiert —" (doppelte Wörter), Pool „zu teuer *oder* warm genug" (zwei Gründe), Wärmepumpe „Wartet
  auf ? — dann günstiger" (leerer Platzhalter).
- **Wallbox ehrlich:** manuell gestoppt heißt „manuell gestoppt" (nicht „Strom zu teuer"); im
  Solar-Modus ohne Überschuss heißt es „Kein Sonnenüberschuss" (die Wallbox lädt dann nie aus dem
  Netz, „zu teuer" war Unsinn).
- **Franzls Tipp gibt wieder echte Tipps.** Der tote Winkel „Nachmittag, Sonne lässt nach" fiel auf
  das nichtssagende „Alles im grünen Bereich — nichts zu timen"; jetzt schaut der Tipp voraus
  (morgen/günstige Stunden). Wo es wirklich keinen Zeitvorteil gibt, sagt er das ehrlich
  („Verschieben bringt gerade nichts — nutz Strom, wann's dir passt") statt einer Leerfloskel.

## 1.2.77

**Lese-/Steuer-Transport aufgeräumt + Ohmpilot lässt jetzt die Max-Temperatur setzen.**
Ein markenübergreifendes Prinzip: pro Gerät sind **Lesen** und **Steuern** getrennt — gelesen wird
zuerst aus der offiziellen Hersteller-Integration in Home Assistant (die das Gerät ohnehin abfragt),
nativ nur, wo HA es nicht kann.
- **Kein Poll-Stress mehr auf fragilen Geräte-Servern.** `read_device_state` liest jetzt HA-first
  pro Primärfeld (Thermik→Temperatur, Batterie→SoC, sonst Leistung): hat die HA-Integration den Wert,
  wird der native Client NICHT mehr nur zum Anzeigen gepollt. Konkret der Fronius Ohmpilot — sein
  eigenes kleines Webserverchen wurde alle 15 s abgefragt und ging dabei immer wieder in die Knie;
  jetzt kommen Temperatur/Leistung aus den Fronius-Sensoren, der Ohmpilot wird nur noch zum **Steuern**
  angesprochen.
- **Selbstgebaute HA-Helfer werden nie mehr fälschlich als Gerät gebunden.** Ein hand-gebauter
  `switch.<x>_boost` (Template), Skripte, `input_boolean`/Automationen tauchen bei der Einrichtung
  nicht mehr als Steuer- oder Sensor-Entity eines Geräts auf (ein normaler Nutzer hat sie nicht).
- **Ohmpilot: Maximal-Temperatur ist jetzt einstellbar** (nicht mehr nur Boost an/aus). Der im UI
  gesetzte Band-Max wird beim Speichern **exakt** (auf 0,1 °C, nicht gerundet) an den Ohmpilot
  geschrieben — über dessen lokale `set.cgi`, wobei ALLE anderen Einstellungen (Legionellenschutz,
  Mindesttemperaturen) unangetastet zurückgeschrieben werden. Live am echten Gerät verifiziert
  (idempotenter Echo-Write + reale Änderung, nur die Max-Temperatur ändert sich). So heizt der
  Ohmpilot auf genau den Wert, den du einstellst — statt auf sein eigenes, abweichendes Cap.

## 1.2.76

**Warmwasser/Thermik: der eingestellte Wert gilt jetzt überall (Ziel-Modell aufgeräumt).**
Ein Thermik-Gerät hat genau zwei Werte — die **Min/Max des Bands, das du im UI einstellst**; dazwischen
wird optimiert. Der Optimierer las bisher an einigen Stellen noch einen **alten, separaten
„Boost"-Wert** aus einem Uralt-Feld (Anlage-Default 60 °C beim Warmwasser), das die aktuelle UI gar
nicht mehr schreibt → er heizte am eingestellten Max (z.B. 55 °C) vorbei Richtung 60. Der Boost-Wert
ist für Thermik jetzt **ersatzlos gestrichen**: die Überschuss-Heizung stoppt am **Band-Max**, die
Karte zeigt das Band-Max, und beim Anlegen werden keine Fake-Defaults mehr gesetzt. Ein Regel-Test
nagelt fest, dass kein alter Wert je wieder das Ziel überschreibt. (Wallbox behält ihren echten
Boost-Wert = Ladelimit.)

## 1.2.73

**Steuerungs- & „Dein Tag"-Ehrlichkeit + IDM-Warmwasser.** Großer Durchlauf, damit die App nur
sagt, was real passiert:
- **Warmwasser-/Pool-Temperatur kommt jetzt am Gerät an.** Der Executor schrieb für Warmwasser/Pool
  bisher keinen Sollwert (nur Watt/Relais); jetzt geht der konfigurierte Komfort-Sollwert real ans
  HA-`water_heater`/`number`-Entity (DHW-Floor 40° erzwungen). Außerdem ein Verify-Bug behoben:
  Sollwerte galten bisher als „nicht bestätigt" (Verify prüfte den Modus statt der Temperatur).
- **IDM Navigator: Warmwasser-Solltemperatur nativ** über Modbus-Register 1032 (offizielle
  IDM-Doku), für IDM-Wärmepumpen ohne Home Assistant.
- **„Dein Tag" erzählt verifizierten Vollzug statt Absicht:** ein „erledigt" entsteht erst, wenn der
  Befehl wirklich durchging; die Jetzt-Zeile nennt nur Aktivität bei gemessener Leistung
  („… heizt gerade nicht — warm genug" / „nicht beobachtbar"); der Teaser zeigt keine geplante
  Zukunfts-Aktion als „jetzt" mehr.
- **Solarprognose-Stundenfehler behoben:** die lokal gespeicherte Forecast-Zeit wurde an zwei
  Stellen doppelt in Lokalzeit umgerechnet → Prognosekurve/Planung um den Zeitzonen-Offset
  verschoben. Auch die ML-Korrektur paart Prognose↔Ist jetzt auf derselben Stunde.
- **Rückblick entspammt:** ein kurzer Wolken-Wechsel solar↔Netz schreibt keinen Phantom-Eintrag mehr
  (Hysterese).
- Plus Optimierer-Härtung + die Backend-Anteile des laufenden UI-Sweeps.

## 1.2.72

**Installer: native Geräte-IP im Netzwerk suchen (ISU-04).** Das Setup-Schema markiert ein
scanbares Host-Feld jetzt markenneutral mit `scan_probe` (= Profil-ID, abgeleitet aus
`host_resolver._PROBES`). Der Installer-„Natives Gerät hinzufügen"-Dialog zeigt daneben einen
„Im Netzwerk suchen"-Button, der `POST /devices/{hid}/scan-native` aufruft und die IP automatisch
einträgt — statt sie vom Gerät abzulesen. Aktuell scanbar: Fronius Ohmpilot (HTTP). Spiegelt den
bestehenden Kunden-App-Upgrade-Flow.

## 1.2.71

**Installer-/Onboarding-/Mehr-Audit (19 Findings).** Zweiter App-weiter Audit auf den bisher
ungeprüften Flächen (Mehr/Settings, Onboarding, komplette Installer-App). Backend-Teil:
- **Fleet-Diagnose ehrlich:** `GET /installer/fleet` liefert jetzt `offline_device_count`,
  `has_unset_meter_roles`, `has_readonly_inverters` — die Installer-Fleet-Karte konnte diese
  Triage-Signale vorher nie anzeigen (Offline-Badge/Zähler-/Wechselrichter-Warnungen tot).

Der Rest sind App-Fixes (greifen beim nächsten App-Build): stille Speicher-Fehler → ehrliche
Fehlermeldung (Überschuss-Reihenfolge, Away-Modus, Routinen, Post-Join, Rescan); kein fabriziertes
„Free" für zahlende Pro-Nutzer bei Box-offline; Installer-Setup-Crash (Presets aus echten Geräte-
IDs statt Discovery-Liste); Diagnose-Health auf das richtige `/health`; ehrliche Verifizierungs-/
Ziel-Anzeigen; Tarif-Preis-Validierung. Report: `docs/qa/remaining-surfaces-audit-2026-06-30.md`.

## 1.2.70

**`power_w` ehrlich nullable (unknown ≠ 0).** Ist die Live-Leistung eines Geräts nicht
lesbar (Entity unavailable), liefert der Snapshot jetzt `null` statt einer erfundenen `0 W`;
die App zeigt „—". Schließt den letzten Audit-Edge-Case (#30) — auch online-Geräte mit
totem Power-Sensor. Dart `DeviceSnapshot.powerW` nullable (Arithmetik via `?? 0`, Anzeige „—").

## 1.2.69

**Audit-Restposten geschlossen.** Die vier im 1.2.68-Report zurückgestellten Findings:

- **Netz-geladener Akku korrekt zugeordnet** (Migration `0011`): die Aggregation rechnet jetzt
  die aus dem Netz geladene Akku-Energie heraus (`battery_charge_grid_kwh` in
  hourly/daily + Totals `battery_charge_solar_kwh`/`_grid_kwh`). Die „Woher/Wohin"-Karte zeigt
  nur noch SOLAR-geladene Energie unter „Erzeugung → in den Speicher", nicht mehr Netzstrom.
- **Modus-Chip live**: `charge_mode`/`battery_mode` reisen jetzt im per-Tick-`device_update` mit,
  sodass externe Moduswechsel propagieren.
- **Standalone-Fahrzeug-SoC** aktualisiert sich am Aktion-Tab alle 60 s (statt nur beim Öffnen).
- **Kein erfundenes „0 W"** mehr für offline Geräte (Home-Status-Karte zeigt „—").

## 1.2.68

**App-weiter Live-Zustand-Audit — systematischer Fix (29 Findings).** Ein Multi-Agent-
Audit fand eine durchgängige Fehlerklasse: die Geräte-Karten zeigten LIVE-Begründungen
neben EINGEFRORENEN Zahlen, und Schlagzeile/Tagesplan kamen aus dem 15-Min-Forecast statt
der Live-Entscheidung. Behoben (Backend):

- **Per-Tick-Broadcast generalisiert:** der `device_update` trägt jetzt für JEDE Kategorie
  (vorher nur Wallbox) die Live-Messwerte — Thermik (`current_temp_c`/`boost_active`),
  Batterie (`battery_soc_pct`), read-only Solar/Grid/Batterie (Leistung+Status), Auto-SoC
  auch im Leerlauf. Throttling pro Gerät verhindert einen Delta-Sturm. → „Ladestrom 0 A",
  „Stopp-Toggle eingefroren", „Batterie zeigt nie SoC" behoben.
- **Tagesplan/Schlagzeile sagt die Live-Wahrheit:** die aktuelle Stunde überlagert jetzt die
  Live-Controller-Entscheidung (reaktiver PV-Überschuss) statt des Forecast-Slots → keine
  „Ich pausiere dein Auto — zu teuer" mehr, während es aus Sonne lädt.
- **Ehrlichkeit bei offline:** ein offline/nicht-erreichbares Gerät wird NICHT mehr als
  heizend/ladend erzählt (Tagesplan + Schlagzeile); Snapshot-Key-Fixes (native Thermik-Temp
  `temp_c`/`temperature`, Batterie-SoC), sensorlose Off-Begründung ohne „(?°C)".

(App-Welle separat: Haus/Auto-Doppelzählung, Offline-Schlagzeile, Prognose-kWh-Integral.)

## 1.2.67

**Live-Messwerte erreichen die Geräte-Karten (systematisch).** Der per-Tick
`device_update` über WebSocket trug bisher NUR Aktion/Status/Begründung — die
gemessenen Werte (Ladestrom, Leistung, Auto-SoC, Auto-Ladelimit, Stecker-Status)
kamen ausschließlich im vollen Snapshot (nur beim Verbinden/Reconnect). Folge: die
Karte zeigte eine LIVE-Begründung („Ich lade dein Auto mit 7,3 kW") neben
EINGEFRORENEN Zahlen („Ladestrom 0 A", „wartet"), und der Ladelimit-Slider folgte
einer Änderung in der Hersteller-App nicht. Jetzt trägt der `device_update` die
Live-Messwerte mit (Client merged sie partiell über den letzten Stand), sodass
Ladestrom, Leistung, SoC, Ladelimit und Stecker-Status bei jedem Tick aktuell sind.

## 1.2.66

**Ehrlicher Tagesplan + konsistenter Auto-Ladestand (Folge-Fix zu 1.2.65).**

- **Tagesplan-Schlagzeile bei vollem Auto:** Auch der MILP-Planer (Live-Engine)
  benannte ein Auto über seinem Ladelimit nur mit „off" → die Home-Schlagzeile las
  sich als „Ich pausiere dein Auto — gerade nicht nötig". Jetzt sagt der Plan
  ehrlich „… — schon auf 92 %, Ladelimit (80 %) erreicht" (MILP + regelbasiert).
- **Ein Ladestand überall:** Der angezeigte Auto-SoC kam aus der DB, die nur für
  API-Autos (Tesla Fleet/VW) nachgeführt wird — bei einem HA-Entity-Auto lag der
  Wert fest (z. B. 90 %), während der Live-Regler den HA-Sensor las (92 %). Folge:
  zwei verschiedene Prozentwerte auf einem Screen (Karte/Geräte-Tab vs. Begründung).
  Der Snapshot liest den SoC jetzt live aus der HA-Entität (wie schon das Ladelimit),
  sodass Karte, Geräte-Tab und Begründung denselben Wert zeigen.

## 1.2.65

**Solar-Wallbox lud nicht mehr trotz Überschuss — Wurzel: invertierte Ziel-Erkennung.**
Eine `solar_only`-Wallbox mit eingeschaltetem Bereitschafts-Floor („Immer einsatzbereit",
mindest 40 %) aber ausgeschaltetem Tagesziel (komfort 0) wurde fälschlich als
Kühl-/invertierte Konfiguration erkannt (Werte-Ordnung 40 > 0). Folge: die MINDEST-
Sicherheitsstufe feuerte bei JEDEM SoC ≥ 40 % (auch bei 90 %!) und erzwang Netzladen mit
voller Leistung — und verdrängte dabei die gesamte Live-PV-Überschuss-Regelung.

- **Fix:** Ziel-Inversion gilt nur noch für `climate` (Kühlbetrieb). SoC-Geräte
  (Wallbox/Batterie) sind immer „höher = besser". `DeviceTargets` trägt jetzt die
  Kategorie; Controller, Planner und MILP erkennen die Richtung kategorie-sicher.
- **Ehrlicher Tagesplan bei vollem Auto:** Ist das Auto auf/über seinem eigenen Ladelimit
  (z. B. 90 % bei Limit 80 %), sagt der Plan jetzt „Ladelimit erreicht" statt „kein
  Überschuss", während der PV-Überschuss (Auto voll + Hausakku voll) ehrlich ins Netz geht.

## 1.2.61

**Solar-Start/Stopp markenuniversell abgeschlossen.** Aufbauend auf 1.2.60 die
restlichen Lücken geschlossen, damit Solar für JEDE Auto-Anbindung sauber
start/stoppt und ehrlich bleibt:

- **Tier-A-Cloud-Autos (Tesla Fleet) starten/stoppen jetzt autonom**: Der
  Solar-Loop ruft `start_charging`/`stop_charging` über die Vendor-API
  (`_sync_vendor_car_charging`, deduped/backoff). `set_charge_current` allein
  startet ein stehendes Tesla NICHT — vorher setzte Solar nur die Ampere und das
  Auto lud trotzdem nie. Gilt zusätzlich zum HA-Schalter-Pfad aus 1.2.60.
- **Ehrlicher Stopp, wenn das Auto voll ist**: Der Controller bekommt jetzt den
  Live-SoC + das Ladelimit des verknüpften Autos (aus dem Batch-States-Cache,
  frisch — Limit-Änderung wirkt sofort) und stoppt im Solar-Modus mit „Auto bei
  X %, Ladelimit Y % erreicht" statt fälschlich „Ich lade Z kW" bei 0 W zu melden.
- **Solar-Start ohne Verzögerung**: schon in 1.2.60, hier mit abgedeckt — der
  erste Ladebeginn wird nicht mehr vom Re-Assert-Throttle gehalten.

## 1.2.60

**Solar-Modus startet/stoppt jetzt wirklich — das verknüpfte Auto wird autonom
ladebereit gemacht.** Bisher regelte der Solar-Überschuss-Loop nur die
Wallbox-Stromstärke, fasste aber den eigenen Laden-Schalter des Autos (z. B.
Tesla via Tessie) nie an — das tat nur der „Jetzt laden"/„Stopp"-Tap. Folge:
Überschuss da, Wallbox auf 10 A gestellt, Auto aber deaktiviert → 0 W, der
Überschuss floss ins Netz (Entscheidung „Ich lade 7,2 kW" bei real 0 W).

- **Eine geteilte Auto-Koordination** (`devices/car_link.py`,
  `set_linked_car_charging`): schaltet den Laden-Schalter des verknüpften
  HA-Autos AN (weckt es bei Bedarf) bzw. AUS — deduped + Backoff, geteilt vom
  `/mode`-Tap (`force=True`, sofort) und vom autonomen 2-s-Loop
  (überschuss-getaktet). Tap und Loop teilen denselben Dedup-State, streiten also
  nie um den Schalter.
- **Autonomer Executor kann das Auto endlich erreichen**: Der Hintergrund-Loop
  baute den `ActionExecutor` ohne `vehicle_registry`/`tier_manager` → das
  verknüpfte Auto wurde nie aufgelöst, weder Strom- noch Schalter-Sync liefen
  autonom (nur über den Tap). Jetzt wie im `/mode`-Pfad verdrahtet.
- **Solar-START ist sofort**: Der Erst-Ladebeginn wird nicht mehr bis zu 2 min
  vom Re-Assert-Throttle gehalten (START ist nun wie STOPP eine prompte
  Transition).
- **Kein `receiveTimeout` mehr beim Moduswechsel**: Der Replan im `/mode` ist
  zeitlich begrenzt (4 s) — eine träge HA blockiert die Antwort nicht mehr.

## 1.2.31

**Wallbox „offline" obwohl online + „Laden" tat nichts — behoben.** Eine OCPP-
Wallbox (z. B. ABB Terra AC), die in HA voll erreichbar ist, wurde fälschlich als
offline geführt, lud auf Knopfdruck nicht, zeigte keine kW und meldete trotzdem
„Mach ich". Wurzel: ein einzelnes dauerhaft `unavailable`-Sensor-Entity kippte das
ganze Gerät auf offline — und das schaltete im Hintergrund die Steuerung ab.

- **Ehrlicher Online-Status**: Ein Gerät gilt nur als offline, wenn *kein* Entity
  mehr antwortet — ein einzelner toter Nebensensor (Leistung) kippt es nicht mehr,
  und der Status erholt sich selbst wieder auf „online" (vorher blieb er für immer
  offline).
- **Echte kW**: Bei Wallboxen wird die tatsächlich gelieferte Leistung
  (`power_active_import`) bevorzugt statt eines oft leeren Setpoints
  (`power_offered`).
- **Ehrlicher Lade-Status**: Der Stecker-/Ladezustand (z. B. „Verbunden · Auto
  pausiert") wird angezeigt statt „offline" — inkl. „Kein Auto verbunden". Der
  Status-Sensor wird korrekt erkannt (nicht der Stecker-Zähler).
- **„Laden"/„Stopp" wirkt wirklich**: Der OCPP-Lade-Schalter wird mitgeschaltet,
  und die App meldet das *echte* Ergebnis (angenommen / kein Auto / fehlgeschlagen)
  statt blind „Mach ich".
- **„Geräte neu erkennen" ergänzt fehlende Fähigkeiten**: ein Rescan übernimmt jetzt
  auch neu erkennbare Felder (Lade-Status, Lade-Schalter), nicht nur bestehende.

## 1.2.30

(intern: erste Fassung der Wallbox-Korrekturen — durch 1.2.31 ersetzt)

## 1.2.29

**Falsch erkannt? In wenigen Klicks korrigierbar (Spec 30, Korrektur-UI).** Auto-
Erkennung ist nie zu 100 % markenübergreifend — darum ist jetzt jede Fehl-Erkennung
ohne Löschen-und-neu reparierbar:

- **Fehlendes Feld ergänzen**: der Zuordnungs-Dialog zeigt jetzt alle Felder, die
  ein Gerät haben sollte (z. B. Batterie-Leistung) — fehlt eines, kann man es direkt
  zuordnen, nicht nur bestehende ändern.
- **Sensor von einem anderen Gerät wählen**: Kandidaten sind nicht mehr auf das eine
  HA-Gerät beschränkt — der passende Sensor (z. B. die Batterie-Leistung am
  Wechselrichter) ist mit Live-Wert wählbar und als „anderes Gerät" markiert.
- **Geräte-Typ ändern**: im Geräte-Detail (Experten-Modus) lässt sich ein
  fehlklassifiziertes Gerät auf den richtigen Typ umstellen — die Sensoren werden
  automatisch neu zugeordnet.

## 1.2.28

**Geräte-Erkennung hört auf zu raten (Spec 30).** Die Aufteilung aus 1.2.27 hat
in echten Fronius-Anlagen mehr kaputt gemacht als geholfen: das System-Gerät
„SolarNet" wurde in Solar/Batterie/Netz zerlegt und duplizierte die echten Geräte
(Wechselrichter, Batterie, Smartmeter) — die **Batterie zeigte 0 kW**, weil
Ladestand und Leistung in getrennte Geräte zerrissen wurden. Jetzt:

- **Ein HA-Gerät mit mehreren Rollen** (SolarNet-Aggregator) wird **nicht mehr
  zerlegt**. Es ergänzt nur, was fehlt — die Batterie-Leistung wandert zum echten
  Batterie-Gerät, sodass **Ladestand UND Leistung an einem Gerät** stehen.
- **Kein Raten mehr**: eine Wallbox/ein Auto, deren Sensoren „charge/export" im
  Namen haben, wird nie als Hausbatterie/Netz gelesen. Forecast- und selbstgebaute
  Hilfssensoren (Template/Scrape) landen unter „Erweitert", nicht als echtes Gerät.
- **Auto ↔ Wallbox nur noch auf Ansage**: ein Fahrzeug wird nicht mehr automatisch
  an „die" Wallbox gehängt — du verknüpfst es selbst (oder lässt es offen).
- Unsichere Vorschläge (z. B. zusammengeführte Batterie) sind mit **„bitte prüfen"**
  markiert.

Ersetzt die Rollen-Aufteilung aus 1.2.27. Abgesichert mit einem Test gegen einen
echten (anonymisierten) Haushalt.

## 1.2.27

Hybrid-Wechselrichter (PV + Batterie + Netz in EINEM HA-Gerät) werden bei der
Erkennung jetzt in **getrennte Geräte je Rolle** (Solar / Batterie / Netz)
aufgeteilt — wie im HA-Energie-Dashboard. So zeigt das Solar-Gerät die echte
PV-Leistung, die Batterie ihren Ladestand und das Netz Bezug/Einspeisung, statt
alles in einem Gerät zu vermischen. Entity-getrieben (markenunabhängig); reine
Solar-/Batterie-/Netz-Geräte bleiben unverändert.

## 1.2.26

Hotfix: **alle Geräte werden wieder gespeichert.** Mehrere Sensoren, die zusammen
EINEN Messwert ergeben (Batterie Laden+Entladen, Netz Bezug+Einspeisung, mehrere
PV-Strings/Phasen), kollidierten bei der Einrichtung und führten dazu, dass nur
ein Teil der Geräte angezeigt wurde. Behoben:
- Die Datenbank erlaubt diese **Summen-Sensoren** jetzt korrekt nebeneinander.
- Bei **Hybrid-Wechselrichtern** (PV + Batterie + Netz in einem Gerät) kapern die
  Batterie-/Netz-Sensoren nicht mehr den PV-Messwert — das Solar-Gerät zeigt
  wieder die echte PV-Leistung.

## 1.2.25

Geräte-Steuerung neu fundiert: **ein Control erscheint nur, wenn es am echten
Gerät verifiziert ist** — nie weil ein Markenprofil es behauptet (Spec 29).
Damit funktioniert die Steuerung herstellerübergreifend statt nur „auf dem Papier".

- **Steuer-Erkennung aus echten Metadaten statt Namen:** Eine Ladestrom-Grenze
  wird jetzt an ihrem Typ erkannt — egal ob sie „dynamic_charger_limit",
  „intensity" oder „Ladestrom" heißt. Custom-/HACS-Integrationen (Huawei, SMA,
  Solax, Sungrow …) finden ihr Profil endlich.
- **Keine toten Schalter mehr:** Bietet ein Gerät keine echte Steuer-Entität
  (und keinen Direkt-Client), zeigt die App nur noch Status — kein Regler, der
  ins Leere greift. Gilt für JEDES Gerät, auch bei schlampigem Profil.
- **Modi werden auf die echten Geräte-Optionen abgebildet:** „Laden"/„Entladen"
  trifft jetzt die real vorhandene Option (z. B. „Force Charge"), statt einen
  festen Wert blind zu senden. Lüftung, Batterie-Modus und Batterie-Schalter
  (Senec/AlphaESS) werden so herstellerübergreifend steuerbar.
- **Manuelle Zuordnung (Experten-Modus):** Wo die Auto-Erkennung unsicher ist,
  ordnest du eine Geräte-Rolle selbst der richtigen HA-Entität zu — mit Live-Wert
  zur Kontrolle.
- **Funktioniert-es-wirklich-Anzeige:** Jeder Steuerbefehl wird mitprotokolliert;
  die App zeigt pro Gerät, ob die Steuerung im Alltag funktioniert, unzuverlässig
  ist oder fehlschlägt — so lassen sich Probleme früh erkennen.
- **Robustere Aktivierung:** ein seltener Fehler beim Aufräumen alter Haushalte
  (fehlender Anzeigename) ist behoben.

## 1.2.24

Systemischer Audit (Onboarding · Steuerung · Tagesplan · Runtime) — `docs/qa/systemic-audit-2026-06-25.md`.

- **Messwerte stimmen jetzt unabhängig von der Einheit:** Die Geräte-Erkennung
  rechnet Energie- und Leistungssensoren einheits-richtig um — ein Zähler in
  **Wh/MWh** landet nicht mehr 1000× zu groß im kWh-Feld, ergänzend zu kW/mW.
- **Keine fragilen Helfer-Sensoren mehr unbemerkt gewählt:** Abgeleitete
  HA-Helfer (Template-/`simple_*`-Sensoren) werden in der Geräte-Erkennung als
  „abgeleitet" markiert, damit die echte Geräte-Entity bevorzugt wird; gewählte
  Entities, die keinem Messwert zugeordnet werden konnten, werden ehrlich gemeldet.
- **Fahrzeug-Ladestand wählt eine LIVE-Entity:** Schläft das Auto (Tesla/Tessie),
  wird nicht mehr eine `unknown`-Entity angezeigt, wenn ein verfügbarer Wert da ist.
- **Ladesteuerung lügt nicht mehr „Erfolg":** Ein Lade-Befehl (Start/Stopp,
  Limit, Strom) gegen ein schlafendes Auto meldet jetzt ehrlich „Auto nicht
  erreichbar — aufwecken" statt eines wirkungslosen Scheinerfolgs.
- **Kein doppeltes Fahrzeug mehr:** Ein HA-Auto erneut hinzufügen aktualisiert das
  bestehende statt ein Duplikat anzulegen.
- **Tagesplan nie mehr kopf-/inhaltslos:** Läuft gerade nichts (z. B. alles im
  Wohlfühlband), zeigt der Plan eine ehrliche Status-Zeile und eine Headline aus
  dem nächsten geplanten Ereignis statt einer leeren Ansicht.
- **„Degraded"-Fehlalarm behoben:** Der Loop-Watchdog nutzt jetzt pro Loop ein
  passendes Zeitfenster und jeder Loop sendet ein Lebenszeichen — die Box meldet
  nicht mehr fälschlich „degraded"/„stalled" im Normalbetrieb.
- Dazu: native Fronius-Ohmpilot-Anbindung (Modbus) + verifizierte Batterie-
  Vorzeichen-Kalibrierung (Sonnen/Tesla Powerwall).
- **Native Geräte überleben IP-Wechsel (DHCP):** Ändert der Router die IP eines
  nativ angebundenen Geräts (z. B. Fronius Ohmpilot), findet die Box es selbst
  wieder — Suche im LAN nach dem stabilen Fingerprint (Seriennummer), neue IP
  wird übernommen. Manueller Fallback: IP im Geräte-Detail setzen.

## 1.2.23

- **Ehrlich bei fehlenden Live-Daten (unknown ≠ 0):** Ist die HA-Entity eines
  Geräts gerade `unavailable` (z. B. ein Fronius-Ohmpilot, dessen Sensoren nicht
  liefern), meldet Franzl jetzt Status **„offline"** statt „idle" bei „0 W". Die
  App zeigt dann „—" und einen Offline-Punkt statt eines erfundenen 0-W-Werts,
  und im Temperaturfühler den aktuellen Wert bzw. „—" statt nur „verbunden".
- **Slider-Wertanzeige lesbar:** Die Wert-Tooltips an Schiebereglern waren
  schwarz-auf-schwarz (unleserlich) — heller Textstil ergänzt (alle Slider).

## 1.2.22

- **Mehr Marken steuerbar (Audit B):** Die Geräte-Erkennung mappt jetzt auch
  `number`/`select`-Steuer-Entities auf die Felder, die der Optimierer wirklich
  bedient — Wallbox-Ladestrom, Batterie-Modus, Lüftungs-Modus/-Stufe,
  Warmwasser-Leistung — und ein HA-`climate`-Gerät steuert auch Wärmepumpe + Pool.
  Damit sind viele Marken ohne Hersteller-Profil out-of-box steuerbar statt nur
  ablesbar (gerätezentriert + Namens-Heuristik, konservativ).
- **Keine toten Bedienelemente mehr (Audit C):** Ein Gerät gilt nur noch als
  steuerbar, wenn wirklich ein bedienbares Steuer-Feld erkannt wurde — sonst
  ehrlich nur Anzeige (kein Schieberegler, der ins Leere läuft).
- **Netz-Leistung korrekt (Audit D):** Zähler mit getrennten Import-/Export-
  Leistungssensoren werden jetzt zu einem signierten Netto-Wert verrechnet
  (Export negativ) statt summiert — sonst war Autarkie/Verbrauch verfälscht.

## 1.2.21

- **Fix (Laden starten/Ladelimit ging nicht — 500):** Die HA-Ladesteuerung warf
  `NameError: get_ha_client` (Import lag nur lokal) → 500 bei
  `/vehicles/{id}/charge` und `/charge-limit`. Import auf Modulebene gezogen.
- **Fix (Crash-Klasse):** `VehicleRepo.get_by_vin` nutzte `scalar_one_or_none`
  und wäre bei zwei Fahrzeugen mit derselben VIN abgestürzt — gibt jetzt das
  jüngste zurück (wie `get_by_device`).

## 1.2.20

- **Auto laden steuern (Fahrzeug über Home Assistant):** Ist ein Auto in HA mit
  Steuer-Entities integriert (Tesla via Tessie: Laden an/aus, Ladelimit,
  Ladestrom), erkennt Franzl diese beim Hinzufügen automatisch und macht
  **Laden starten/stoppen, Ladelimit und Ladestrom** steuerbar — ganz ohne
  Hersteller-Cloud-Login. Die Wallbox-Capability `can_control_charging` schaltet
  die Bedienelemente frei; die Charge-Endpoints (`/vehicles/{id}/charge`,
  `/charge-limit`, `/charge-current`) bedienen den HA-Pfad.

## 1.2.19

- **Batterie-Leistung wird gefunden (Fronius SOLAR.net & Co.):** Discovery hängt
  jetzt eine Netto-Speicherleistung (`*leistung_speicher*`/`*battery_power*`,
  `device_class: power`) an das Batterie-Gerät, auch wenn sie unter dem
  Wechselrichter-HA-Gerät liegt — Laden/Entladen erscheint endlich bei der
  Batterie statt als PV verbucht zu werden (Vorzeichen wie im Hybrid-Profil
  invertiert). Herstellerunabhängig.
- **Doppeltes Fahrzeug legt nicht mehr die ganze Geräteliste lahm:**
  `get_by_device` gibt bei mehreren Fahrzeugen an einer Wallbox das jüngste
  zurück statt zu crashen; der Geräte-Snapshot isoliert pro Gerät — ein kaputtes
  Gerät leert nie wieder die ganze Liste.

## 1.2.18

- **Eine Box = ein Zuhause (kein Müll mehr):** Bei jeder Aktivierung räumt die
  Box verwaiste Alt-Haushalte automatisch weg. Vorher legte „Zurücksetzen / Neu
  aktivieren" (Soft-Reset, der die DB behält) bei der Re-Aktivierung einen
  ZWEITEN Haushalt an — die Box meldete dann den falschen als primär, die App
  verband sich mit einem toten Tunnel, und Firestore/Cloudflare sammelten Leichen
  an. Jetzt bleibt nach jeder Aktivierung garantiert genau der eine aktivierte
  Haushalt übrig (inkl. aller abhängigen Daten der alten — metadaten-getrieben,
  deckt auch Tabellen ohne FK ab).

## 1.2.17

- **Land automatisch & korrekt:** Das Land (für den CO₂-Faktor) wird jetzt aus
  Home Assistants eigener Konfiguration übernommen (`GET /api/config`, dasselbe
  wie der Standort) statt aus der Zeitzone geraten — Letzteres lag falsch, sobald
  die Box-Zeitzone nicht zum Standortland passt (z. B. AT-Haushalt mit
  Zeitzone `Europe/Berlin`). Überschreibt nie eine manuelle Wahl; Zeitzone bleibt
  nur letzter Fallback.

## 1.2.16

- **Aufräumen:** Veraltete FastAPI-`regex`-Query-Parameter auf `pattern`
  umgestellt (Energie-Verlauf-Endpunkte) — entfernt zwei Deprecation-Warnungen
  beim Start, keine Verhaltensänderung. Bündelt den aufgelaufenen Backend-Stand
  (Capability-Grounding, entrauschtes Logging, Tagesplan-Rückblick,
  Wallbox-Teaser) in ein auslieferbares Image.

## 1.2.15

- **UX (ganzheitlicher Umbau):** Klare Trennung „Schauen / Jetzt tun /
  Einstellen". Wallbox-Karte zeigt den Lademodus als Status + Tagesziel/
  Mindestladung-Teaser (Umschalten im Aktion-Tab); Autopilot zog vom Home- in
  den Mehr-Tab („Wie Franzl optimiert"); „Haus & Strom"-Sektion bündelt Tarif +
  PV + Land; Onboarding fragt Land + Sprache; Karten-Fachbegriffe erklärt
  (Legionellenschutz, SG-Ready, Batterie-Modus) und entschärft (Tier → „Mit
  Auto-Daten"/„Standard", „Session" → „Geladen"). Read-only-Geräte zeigen keinen
  internen Roh-Datendump mehr.
- **Intern:** WS-Geräte-Snapshot trägt Wallbox-Tagesziel/Mindestladung;
  `GATEWAY_VERSION` wieder mit der Add-on-Version synchronisiert.

## 1.2.14

- **Ehrlicher (Geräte-Steuerung):** Franzl zeigt jetzt nur noch Bedienelemente
  für Geräte, die wirklich gesteuert werden können. Read-only-Geräte (z. B. ein
  Fronius Ohmpilot, den der Fronius-Wechselrichter selbst regelt, oder ein
  Speicher, den Home Assistant nur ausliest) erscheinen als reine Statusanzeige —
  keine Schieberegler oder Schalter mehr, die ins Leere laufen. Der Tagesplan
  plant ebenfalls nur noch steuerbare Geräte. Schlägt eine Steuerung trotzdem
  fehl, wird das jetzt protokolliert (sichtbar im Log-Viewer), damit die
  Erkennung gezielt verbessert werden kann. Experten/Installateure können die
  Steuerbarkeit eines Geräts im Detail-Bildschirm manuell korrigieren.

## 1.2.13

- **Werkzeug (Werksreset im Image):** `reset-box.sh` ist jetzt fest im Add-on
  enthalten. Ein vollständiger „von 0"-Reset (DB + Backup-Dumps + Cloud-Link +
  Aktivierungscode) ist damit **ein einziger Befehl** im Container
  (`reset-box.sh --yes`) statt das Skript hineinkopieren zu müssen.

## 1.2.12

- **Robuster (Aktivierung atomar):** Bei der Aktivierung schreibt das Gateway die
  Firebase-Zugangsdaten jetzt als **letzten** Schritt vor dem Neustart in den
  Running-Modus — Tunnel-Token/-URL und Haushalts-Verknüpfung werden davor
  gespeichert. Die Zugangsdaten-Datei ist der einzige Auslöser für den
  Running-Modus; schlägt ein vorheriger Schritt fehl, bleibt die Box sauber im
  Setup-Modus und versucht es erneut, statt halb auf „läuft" umzuspringen.
  Schließt eine seltene Falle, bei der das Add-on im Aktivierungs-Bildschirm
  hängen blieb.

## 1.2.11

- **Neu (PV-Anlage konfigurierbar):** Die Solarprognose rechnete bisher für jeden
  mit festen Annahmen (10 kWp, 30° Neigung, Süd-Ausrichtung) — falsch für jede
  Ost/West- oder anders dimensionierte Anlage. Jetzt erfasst Franzl pro Zuhause
  eine oder mehrere PV-Teilanlagen mit echter Leistung (kWp), Ausrichtung und
  Neigung; Ost/West-Dächer werden als getrennte Teilanlagen summiert. Einstellbar
  im Onboarding (mit „Ich habe eine PV-Anlage"-Auswahl) und unter Mehr →
  Solaranlage, mit Erklär-Hilfen statt Fachbegriffen.
- **Ehrlicher statt geraten:** Ohne hinterlegte Anlage (oder ohne Standort) zeigt
  Franzl keine erfundene Prognose mehr, sondern bleibt ehrlich still — statt wie
  bisher heimlich auf einen Wiener Standard-Standort zurückzufallen.
- **Standort:** kommt weiterhin automatisch aus Home Assistant; eine Änderung an
  der Anlage berechnet die Prognose sofort neu.
- **Fix (Aktivierungs-Panel — „Neuen Code generieren"):** Der Knopf war ein
  klassisches Formular und navigierte das Panel auf die rohe JSON-Antwort
  (`{"data":{"code":…}}`) statt den Code zu erneuern. Jetzt wird der Code per
  Hintergrund-Anfrage neu erzeugt und das Panel frisch geladen (inkl. passendem
  QR-Code für den neuen Code).

## 1.2.10

- **Fix (Solarprognose wurde nie aktiviert):** Nach dem Onboarding blieb die
  Solarprognose dauerhaft stumm, weil die Haushalts-Koordinaten nie gesetzt
  wurden — die Prognose-Schleife übersprang jeden Haushalt ohne Standort
  stillschweigend. Franzl holt den Standort jetzt automatisch aus Home Assistant
  (`GET /api/config`) und trägt ihn nach; der Nutzer muss nichts eingeben. Das
  wirkt auch rückwirkend für bestehende Haushalte und liefert die erste Prognose
  direkt nach dem Start statt erst nach 30 Minuten. Steht HA auf 0/0, bleibt der
  Standort bewusst leer.
- **Intern:** `GATEWAY_VERSION` (Anzeige im Ingress-Panel + `/health`) war auf
  1.2.6 stehengeblieben und wieder mit der Add-on-Version synchronisiert.

## 1.2.9

- **Fix (Wallbox-Aktionen — „Hat nicht geklappt"):** Die Sofort-Aktionen für die
  Wallbox (Solar / Sofort laden / Stopp) lösten einen Server-Fehler (HTTP 500)
  aus und wurden in der App fälschlich als „keine Verbindung" angezeigt. Ursache:
  die Datenbank-Session wurde in den Wallbox-Endpoints direkt statt über die
  FastAPI-Dependency geholt (`get_session()` statt `Depends(get_session)`) —
  dadurch landete ein Generator-Objekt statt einer echten Session im Repository.
  Behoben für alle Wallbox-Endpoints (Lademodus, Ziel-SoC, Fahrzeug-Verknüpfung).
- **App:** Fehlgeschlagene Aktionen zeigen jetzt die echte Ursache an (z. B.
  Server-Fehler vs. wirklich keine Verbindung), statt jeden Fehler pauschal als
  „keine Verbindung" zu melden.

## 1.2.8

- **Neu (Steckdose/Schalter als Warmwasser- oder Pool-Heizung):** Wer einen
  Heizstab über eine smarte Steckdose oder einen Shelly schaltet, kann diesen
  jetzt als **Warmwasser- oder Pool-Heizung** nutzen — meist als Zusatzheizung.
  Franzl plant sie standardmäßig **nur mit Sonnenstrom** (kein teurer Netzbezug).
  In den Geräte-Details lässt sich der Verwendungszweck wählen; optional ein
  **Temperaturfühler** (z. B. der Boiler-Fühler der Heizung) zuordnen — dann
  schaltet Franzl bei der Zieltemperatur ab. Ohne Fühler gibt es nur Ein/Aus +
  Nur-Sonne (keine wirkungslosen Regler).
- **Fix (Temperatur im Optimierer):** Die gemessene Temperatur thermischer
  Geräte kam intern nicht beim Optimierer an — dadurch konnte die Abschaltung
  am Zielwert nicht greifen. Jetzt korrekt verdrahtet; die Live-Karte zeigt
  Ist- und Ziel-Temperatur auch direkt über die Verbindung.

## 1.2.7

- **Neu (Geräte im Netzwerk finden):** Geräte, die im Netzwerk hängen aber in
  Home Assistant noch **nicht** eingerichtet sind, erscheinen jetzt im Scan unter
  „Im Netzwerk gefunden" — Home Assistant entdeckt sie selbst (zeroconf/DHCP/
  SSDP/Bluetooth/USB), und Franzl richtet sie per **„Einrichten" direkt aus der
  App** ein (HA-Config-Flow wird durchgereicht). Vorher fand der Scan nur bereits
  in HA eingerichtete Geräte. Geräte mit ungewöhnlichem Einrichtungs-Dialog
  zeigen einen ehrlichen Hinweis statt einer halben Maske.
  - Nur energierelevante Funde werden gezeigt — Drucker, Bluetooth-Beacons,
    Fernseher/Lautsprecher u. ä. werden ausgeblendet.
  - Einrichtungs-Fehler von Home Assistant werden in Klartext angezeigt (z. B.
    „lokale API des Geräts ist deaktiviert" statt eines kryptischen Codes).
  - Der Einrichtungs-Dialog zeigt jetzt Home Assistants **eigene Texte** —
    Schritt-Beschreibung inkl. Anleitung, Feld-Beschriftungen und Fehlertexte
    (in deiner App-Sprache), statt technischer Schlüssel.
- **Fix (Batterie-Leistung):** Speicher, die getrennte **Lade-/Entlade-Sensoren**
  liefern (z. B. Sonnen), zeigten nur den Ladestand (%), nicht die Leistung —
  es wurde nur einer der beiden Sensoren übernommen. Jetzt werden beide
  zusammengeführt (Laden +, Entladen −), die Leistung wird korrekt angezeigt.
  Hinweis: bestehende Speicher einmal neu hinzufügen (Gerät löschen → erneut
  scannen), damit die Zuordnung greift.

## 1.2.6

- **Fix:** Ein iPhone (HA-App mit Standort) wurde als „Fahrzeug" erkannt — jetzt
  werden Handys/Wearables ausgeschlossen (Fahrzeug nur bei echter Auto-Integration).
- **Fix:** Deutsch benannte Fronius-Geräte (Wechselrichter, Smartmeter, Ohmpilot)
  landeten in „nicht erkannt" — Keywords + Profil-Matching (auch ohne Hersteller
  in der HA-Registry, via Integration + Entity-Muster) erkennen sie jetzt.
- **Fix:** Beim erneuten Scan werden bereits hinzugefügte Geräte nicht mehr
  angeboten (kein doppeltes Hinzufügen).

## 1.2.5

- **Neu (Steuerung wirklich angebunden):** Beim Hinzufügen eines Geräts wird
  jetzt das erkannte **Hersteller-Profil mitgenommen** — damit weiß die Box, wie
  das Gerät zu **schalten** ist (HA-Services / Modbus / nativer Treiber / OCPP),
  und der Optimierer kann es tatsächlich steuern statt es nur zu beobachten.
  Vorher wurden so angelegte Geräte als „nur Monitor" registriert.

## 1.2.4

- **Neu (Erkennung von Grund auf):** Geräte werden jetzt **geräte-zentrisch**
  erkannt — die Box liest die Home-Assistant-Geräte-Registry (Hersteller/Modell)
  und ordnet **ein Gerät = eine Kategorie** zu, statt entity-weise zu raten.
  Folgen: ein Tesla erscheint **einmal als Fahrzeug** (nicht als „Klima" UND
  „Batterie"); Fronius-Netzzähler + Ohmpilot werden über die 139 Profile
  zuverlässig erkannt; Handy-/Sensor-Akkus werden **nicht** mehr als
  Hausspeicher klassifiziert. Fällt ohne Registry auf das alte Verfahren zurück.
- **Neu:** Ein in Home Assistant integriertes **Fahrzeug** (z. B. Tesla) speist
  jetzt seinen **Ladestand** direkt in die Wallbox-Ladeplanung ein — ohne
  separates Auto-Login. Der Optimierer plant die Ladung aus echtem SoC +
  Kapazität.
- **Neu:** Geräte lassen sich in der App umbenennen + der erkannte Typ ändern;
  nicht zugeordnete Entitäten manuell zuweisen.

## 1.2.3

- **Fix (kritisch):** Das Add-on durfte Home Assistant gar nicht auslesen — der
  Zugriff auf die HA-Core-API fehlte (`homeassistant_api`), HA antwortete mit
  401. Folge: Geräte-Erkennung fand nichts und alle Live-Energiedaten blieben
  leer. Berechtigung ergänzt — Erkennung + Energiedaten funktionieren jetzt.
- **Neu:** Geräte lassen sich jetzt direkt in der Kunden-App hinzufügen
  („Geräte"-Tab → „Geräte suchen") — Erkennung, Bestätigen und Registrieren
  inkl. Zähler-Rolle, ohne Installer-App.
- **Fix:** Aktivierungs-Panel wechselt nach erfolgreicher Aktivierung automatisch
  zum Dashboard (vorher blieb ein offener Tab am Code hängen).
- **Fix:** Mitglieder-Liste zeigt nie den internen Platzhalter
  (`<id>@pending.franzl`) als Namen.

## 1.2.2

- **Fix:** Tunnel-Status im Panel zeigte „nicht konfiguriert", obwohl der
  Fernzugriff lief — er hängt jetzt am tatsächlich laufenden Tunnel (Token), nicht
  an einem DB-Feld, und zeigt die Tunnel-Adresse an.
- **Fix:** Geräte-Erkennung beim Einrichten lief ins Leere („Keine
  Gateway-Adresse"), wenn die Box über den Tunnel verbunden war — die Erkennung
  nutzt jetzt die aufgelöste Verbindung; man bleibt nie mehr im Screen hängen.
- **Fix:** Mitglieder-Liste — du kannst dich nicht mehr versehentlich selbst
  entfernen (Knopf verschwindet auf der eigenen Zeile), und jede Person wird mit
  E-Mail statt generischem „Besitzer:in" angezeigt, damit Familienmitglieder
  unterscheidbar sind.
- **Fix:** Aktivierungs-Panel lud sich alle 5 Sekunden komplett neu (Log-Spam) —
  jetzt nur noch, wenn der Code wirklich abläuft.
- **Fix:** Reset löst zusätzlich die gespeicherte Tunnel-Adresse, damit nach dem
  Neu-Aktivieren keine veraltete Adresse hängenbleibt.
- Version wird im Add-on-Panel jetzt korrekt angezeigt (vorher immer „v1.0.0").
- Reset-Knopf protokolliert deutlich sichtbar im Log (`=== BOX RESET requested ===`),
  damit nachvollziehbar ist, ob er ausgelöst wurde.

## 1.2.1

- **Neu:** „Zurücksetzen / Neu aktivieren"-Knopf im Add-on-Panel — setzt die Box
  sauber in den Aktivierungs-Modus zurück (neuer Code), **nur auf Klick, nie
  automatisch**. Löst nur die Cloud-Anbindung; **lokale Energiedaten bleiben**.
- **Fix:** Gelöschte Haushalte werden nicht mehr versehentlich neu angelegt
  (Box meldet „online" nur noch für existierende Haushalte) — keine Zombie-
  Haushalte mehr.
- **Fix:** Mitglieder-Liste zeigt die echte E-Mail statt des internen
  Platzhalters (`…@pending.franzl`).

## 1.2.0

- **Fix (kritisch):** Aktivierung schlug bisher immer fehl — die Box bekam ihre
  Zugangsdaten nie und blieb im Setup-Modus. Behoben: Auslieferung der
  Credentials (service_account-Config-Form), robuster Aktivierungs-Poller (eine
  Code-Quelle, registriert immer den angezeigten Code, sichtbare Logs) und
  korrekter Wechsel in den Running-Mode nach der Aktivierung (Erkennung der
  Zugangsdaten direkt auf der Platte, unabhängig vom init-config-Lauf).
- **Neu:** Box-bestätigte Aktivierung — die Box meldet „online" zurück, die App
  zeigt echten Fortschritt statt blindem Warten; fehlgeschlagene Versuche werden
  automatisch aufgeräumt (keine Phantom-Haushalte mehr).
- **Neu:** Mehrere Boxen pro Konto (Haushalts-Wechsler), „Box ersetzen" für
  Hardware-Tausch, Multi-Home-Abo.

## 1.1.7

- **Neu:** Code-only Aktivierung — du gibst nur den 9-stelligen Code ein, der
  Rest (Haushalt-Anlage + Fernzugriff via Cloudflare-Tunnel) passiert
  automatisch. Box spiegelt den Haushalt lokal und startet den Tunnel selbst.

## 1.1.6

- **Fix:** Ingress-Panel war ungestylt — CSS/Logo/Formular nutzten absolute
  Pfade, die unter dem HA-Ingress-Pfad ins Leere liefen. Assets + Formular-Action
  werden jetzt mit `X-Ingress-Path` korrekt verlinkt.

## 1.1.5

- **Fix:** Setup-Mode startete nicht — das Ingress-Panel (Aktivierungscode) und
  der `/setup/status`-Endpoint waren mit der aktuellen FastAPI/Starlette-Version
  inkompatibel (TemplateResponse-Signatur + Response-Model). Lokal im echten
  Container end-to-end verifiziert (Boot → Migrationen → Setup-Panel rendert).

## 1.1.4

- **Fix:** Datenbank-Migrationen liefen beim Erststart nicht durch — mehrere
  Tabellen (u. a. Fahrzeuge, Abos, Geräte-Befehle) und Spalten (Entity-Health,
  OTA, Installer-Rolle) fehlten in der Migrations-Kette, ein veralteter Import
  brach den Start ab. Die Migrationen wurden auf ein sauberes, vollständiges
  Initial-Schema konsolidiert und end-to-end gegen PostgreSQL 16 verifiziert.

## 1.1.3

- **Fix:** PostgreSQL startete beim ersten Boot nicht (`/run/postgresql`
  Socket-Verzeichnis fehlte auf dem tmpfs). Wird jetzt beim Start angelegt.

## 1.1.2

- **Fix:** Interne Init-Schritte (Konfiguration + Datenbank-Migrationen) wurden
  unter s6-overlay v3 nicht korrekt als Shell-Skript ausgeführt — der Start
  brach ab. Init-Logik in eigene Skripte ausgelagert.

## 1.1.1

- **Fix:** Add-on startete nicht (`s6-overlay-suexec: can only run as pid 1`).
  `init: false` gesetzt, wie es die Home-Assistant-Basis-Images verlangen.

## 1.1.0

- **Neu:** Mathematischer Optimierer (MILP/HiGHS) für PV-Eigenverbrauch und
  Preis-Arbitrage — ersetzt die regelbasierte Kaskade (Fallback bleibt erhalten).
- **Neu:** Erweitertes Tarif-Modell — zeitvariables Netzentgelt, Gaspreis,
  Behandlung negativer Strompreise, Länder-Defaults (AT/DE/CH) mit Plausibilitäts-Guards.
- **Neu:** Geräte-Flexibilität — Batterie-Modus (Eigenverbrauch/Arbitrage) +
  Notstrom-Reserve, Wallbox Floor + Wunschladung, „günstig-genug"-Schwelle,
  sortierbare Überschuss-Reihenfolge, Heizstab als reiner Überschuss-Verbraucher,
  verschiebbare Lasten (N h/Tag in beste Fenster).
- **Verbessert:** Solar-Prognose-Korrektur läuft jetzt auf allen Architekturen.

## 0.1.0

- Erste Version
- Automatische Geräteerkennung via Home Assistant
- Echtzeit-Optimierung (PV, Batterie, Wallbox, Wärmepumpe)
- Aktivierungscode-Flow für einfaches Setup
- WebSocket Echtzeit-Updates
- Ingress-Panel in Home Assistant
