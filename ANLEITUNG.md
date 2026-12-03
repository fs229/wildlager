# Waidsicht – Einrichtung (ca. 20 Minuten)

Du brauchst: ein Google-Konto, ein GitHub-Konto (oder Netlify) und die Datei `Code.gs` für Google und für GitHub `index.html` samt Logo-Dateien (`apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon.svg`, `manifest.webmanifest`).

Aufbau: **Google Sheet** = Datenbank, **Apps Script** = Schnittstelle, **index.html** = die Scan-Seite, die auf den Handys läuft.

---

## Teil A – Google Sheet und Schnittstelle

1. Öffne <https://sheets.new> und benenne die Tabelle **Wildlager**.
2. Menü **Erweiterungen > Apps Script**. Lösche den vorhandenen Code und füge den kompletten Inhalt von `Code.gs` ein. Speichern (Diskettensymbol).
3. Wähle oben die Funktion **setup** und klicke **Ausführen**.
   - Google fragt nach Berechtigungen: **Berechtigungen prüfen**, dein Konto wählen, bei „Nicht verifiziert" **Erweitert > Weiter zu … (unsicher)**, **Zulassen**.
   - Danach hat die Tabelle fünf Blätter: Einstellungen, Artikel, Lagerorte, Nutzer, Bestand.
4. Im Blatt **Einstellungen**: den **Zugangscode** ändern (steht dort zufällig vorbelegt). Diesen Code bekommen deine Kollegen.
5. Im Blatt **Nutzer**: die vier Namen eintragen (je ein Name pro Zeile).
6. Im Blatt **Artikel** stehen zwei Beispiele aus deinem Screenshot (01001, 01003). Überschreiben, ergänzen oder löschen, wie du willst. Neue Artikel kannst du später auch in der App anlegen.
7. Zurück im Apps-Script-Editor: **Bereitstellen > Neue Bereitstellung**.
   - Zahnrad neben „Typ auswählen" > **Web-App**
   - **Ausführen als: Ich**
   - **Wer hat Zugriff: Jeder**
   - **Bereitstellen**, dann die **Web-App-URL kopieren** (endet auf `/exec`).

„Jeder" heißt: jeder, der die URL **und** den Zugangscode kennt. Der Code ist der Schutz, also nicht öffentlich posten.

---

## Teil B – Scan-Seite ins Netz stellen (GitHub Pages, kostenlos)

Die Kamera funktioniert nur auf einer eigenen HTTPS-Seite, nicht direkt in Google Apps Script.

1. In `index.html` die Zeile
   `const CONFIG = { API_URL: '' };`
   ändern in
   `const CONFIG = { API_URL: 'https://script.google.com/macros/s/…/exec' };`
   (deine URL aus Schritt A7). Dann müssen die Kollegen die URL nie eingeben.
   *Alternativ leer lassen: dann fragt die App einmal pro Gerät nach der Adresse.*
2. Auf <https://github.com/new> ein Repository **wildlager** anlegen (Public), **Add file > Upload files**, `index.html` und alle Logo-Dateien (`apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon.svg`, `manifest.webmanifest`) gemeinsam hochladen, **Commit**. Alle liegen im Hauptordner des Repositorys, nicht in einem Unterordner.
3. **Settings > Pages > Source: Deploy from a branch > Branch `main` / `/ (root)` > Save**.
4. Nach 1–2 Minuten ist die Seite unter `https://DEINNAME.github.io/wildlager/` erreichbar. Das ist der Link für alle.

Hinweis: Ein öffentliches Repository ist für jeden einsehbar, die Server-URL steht dann im Quelltext. Der Zugangscode schützt trotzdem. Willst du das nicht, lass `API_URL` leer und gib die URL in der App ein, oder nimm ein privates Hosting wie Netlify (<https://app.netlify.com/drop>, Ordner mit `index.html` hineinziehen).

---

## Teil C – Auf den Handys einrichten (jeder der vier)

1. Link öffnen, **Zugangscode** eingeben, **Weiter**, den eigenen **Namen** antippen.
2. Beim ersten Scan die **Kamera-Erlaubnis** zulassen.
3. Als App-Symbol ablegen:
   - Android (Chrome): Menü ⋮ > **Zum Startbildschirm hinzufügen**
   - iPhone (Safari): Teilen > **Zum Home-Bildschirm**

---

## Teil D – Bedienung

**Scannen**
- Oben **Einbuchen / Ausbuchen / Umlagern** wählen.
- **Lagerort (Standard)** wählen. Er wird pro Handy gemerkt und bei jedem Einbuchen automatisch verwendet. Beim Umlagern ist es der Ziel-Lagerort.
- **Dauerscan** an: Die Kamera bleibt an, du hältst ein Etikett nach dem anderen davor. Jeder Treffer gibt einen Piepton und zeigt Artikel und Gewicht an. Die Daten werden im Hintergrund gespeichert, du musst nicht warten.
- Nach jedem erkannten Etikett pausiert die Kamera **1 Sekunde** (Piepton), damit kein Etikett doppelt zählt. Zwei Packungen mit exakt gleichem Etikett hintereinander: Kamera kurz vom ersten Etikett wegnehmen, dann das zweite zeigen. Oder bei gleichem Code **+1 nochmal** tippen. Das Kamerafenster ist bewusst klein und passt auf das Etikett.
- **Ausbuchen:** Zuerst oben den **Kunden** wählen (Antippen öffnet eine Liste mit Suche, die zuletzt benutzten stehen oben; oder **+ Neu**), dann scannen. Ohne Kunden wird nicht ausgebucht. Der Preis jeder Packung (Gewicht × Preis pro kg, auf Cent gerundet) wird dabei festgehalten und oben als **Summe** mitgezählt.
- **Rechnung erstellen:** Wenn der Verkauf fertig ist, **Rechnung erstellen** antippen. Es kommt keine Rückfrage, die Rechnung entsteht sofort (`R-2026-0001`). Unten erscheint kurz die Meldung mit Knopf **Rückgängig** (ca. 4 Sekunden): Er löscht die Rechnung wieder, die Packungen stehen dann unter „Noch nicht abgerechnet“. Danach ist die Ansicht zurückgesetzt: Summe 0, Kunde leer, Liste und Meldung geleert, damit du direkt mit dem nächsten Kunden starten kannst und nichts versehentlich beim falschen Kunden landet.
- **Eigenbedarf und Drückjagd:** Buchst du an einen dieser beiden Kunden aus, kostet die Packung 0,00 € und es entsteht **sofort** eine fertige Rechnung über 0,00 €, schon als *bezahlt* und *eingezahlt* markiert. Alle Packungen eines Scan-Vorgangs landen auf einer gemeinsamen Rechnung. Du musst nicht auf **Rechnung erstellen** tippen, der Knopf ignoriert diese Packungen. Die Kundennamen müssen genau so in den Stammdaten stehen. Weitere Kunden dieser Art trägt man im Code in `FREI_KUNDEN` ein.
- Falsch gescannt? In der Liste **Rückgängig**. Das geht nur, solange noch keine Rechnung erstellt ist. Ausnahme Eigenbedarf/Drückjagd: Dort nimmt **Rückgängig** die Packung aus der automatischen Rechnung und legt sie zurück ins Lager. Die Rechnung verschwindet, wenn keine Packung mehr darauf ist.
- **Schlechter Empfang:** Jeder Scan wird zuerst auf dem Gerät gemerkt und dann gesendet. Ohne Verbindung steht er in der Liste mit „wartet auf Verbindung“, oben in der Kopfzeile zeigt ein Symbol die Zahl der wartenden Scans. Sobald wieder Netz da ist, wird automatisch nachgesendet, auch nach einem App-Neustart. Der Server erkennt wiederholte Sendungen desselben Scans und bucht nie doppelt. Mit **Rechnung erstellen** wartest du, bis alle Scans gespeichert sind. Neue Daten laden und Rechnungen erstellen brauchen weiterhin Verbindung.
- Artikelcode unbekannt: Die App öffnet das Formular „Neuer Artikel". Wildart, Fleischart und Preis eintragen, dann wird die Packung eingebucht.
- Geht die Kamera nicht (oder hast du einen Bluetooth-Handscanner): Code im Feld **manuell** eingeben und OK.

**Bestand**
- Filter nach Lagerort, Wildart, Suche. Oben stehen Packungen, Gesamtgewicht und Wert (Gewicht × Preis pro kg).
- Artikel antippen **oder** den Pfeil-Knopf rechts (Pfeil nach unten = aufklappen, nach oben = zuklappen) öffnet die Einzelpackungen mit Datum, Uhrzeit, Nutzer, dazu **Ausbuchen** oder **Löschen**. Die ganze Gruppenzeile ist antippbar. Lässt sich eine Gruppe nicht öffnen, erscheint jetzt unten eine Meldung „Details nicht darstellbar“ mit Artikelcode, bitte genau diese Meldung melden.
- **Ausgebuchte zeigen**: die letzten 300, mit **Zurück ins Lager**. Das ist der Weg, wenn ausgebuchte Packungen unter „Noch nicht abgerechnet“ stehen und gar nicht verkauft wurden.

**Reservierungen** (im Bestand)
- Gleiche Packungen (gleicher Artikel, gleiches Gewicht) sind nicht unterscheidbar. Deshalb reservierst du pro Code eine **Anzahl für einen Kunden**: Gruppe im Bestand aufklappen, bei einer Packung das **Lesezeichen-Symbol** antippen, Kunde und Anzahl wählen. Es lassen sich nur freie Stücke reservieren (Bestand minus bereits Reserviertes).
- In der Gruppe steht oben „reserviert: n", aufgeklappt „Reserviert für Meier: 2 × 1,6 kg" mit **Ändern** (Anzahl, Kunde, **Aufheben**). Reicht der Bestand nicht mehr, steht dort „Nur n auf Lager" (z. B. „Nur 0 auf Lager", wenn die reservierte Packung fehlt oder schon ausgebucht ist). Das ist nur ein Hinweis, die Reservierung bleibt gültig.
- **Beim Scannen im Ausbuchen-Modus:** Solange noch freie Packungen da sind, passiert nichts Besonderes. Sind nur noch reservierte übrig, wird **nicht** ausgebucht, stattdessen erscheint „Reserviert für Meier (2)" mit dem Knopf **Trotzdem**. Ist oben im Dropdown der Kunde gewählt, für den reserviert wurde, gilt der Scan als Erfüllung: keine Warnung, seine Reservierung sinkt um 1 und verschwindet bei 0. Dasselbe gilt für **Ausbuchen** per Knopf im Bestand (dort entscheidet der gewählte Kunde).
- Ein „Trotzdem"-Verkauf lässt die Reservierung bestehen, sie ist dann nur nicht mehr gedeckt, bis Nachschub kommt.

**Rechnungen** (eigener Tab)
- **Noch nicht abgerechnet:** Verkäufe, die ausgebucht, aber noch ohne Rechnung sind (z. B. vergessen), mit Knopf **Rechnung erstellen**. Rechnung erstellen geht ohne Rückfrage, mit Knopf **Rückgängig** in der Meldung. Der Pfeil-Knopf links daneben (**Alle zurück ins Lager**) bucht sämtliche Packungen dieses Kunden mit einer Rückfrage zurück in den Bestand, wenn es Fehlbuchungen waren. Einzelne Packungen gehen weiter im Bestand über **Ausgebuchte zeigen > Zurück ins Lager**.
- Filter nach **Kunde** und **Zeitraum** (Alle, Letzte 30 Tage, Dieses Jahr), nebeneinander. Oben stehen Anzahl, Gewicht und Umsatz der Auswahl.
- **Pro Kunde:** Rechnungen, Gewicht, Umsatz und letzter Kauf, absteigend nach Umsatz.
- Rechnung antippen: alle Positionen mit Gewicht und Preis. **Text kopieren** legt eine Zusammenfassung zum Einfügen (z. B. WhatsApp) in die Zwischenablage. Bei nicht bezahlten Rechnungen gibt es zwei Wege: **Stornieren und zurück ins Lager** löscht die Rechnung und legt alle Packungen wieder in den Bestand (Kunde und Preis werden geleert, mit Rückfrage), **Nur Rechnung stornieren** löscht nur die Rechnung, die Packungen bleiben beim Kunden ausgebucht und erscheinen wieder unter "Noch nicht abgerechnet". Eine durch das Ausbuchen erfüllte Reservierung und ein abgehakter Wunsch werden dabei nicht wiederhergestellt.
- **Zahlstatus (nur Bargeld):** *nicht bezahlt* (rot) → *bezahlt, noch nicht eingezahlt* (gelb: Kunde hat bar an dich gezahlt, das Geld hast du noch) → *eingezahlt* (grün: Geld ist in der zentralen Kasse). In der Liste setzt der Knopf rechts (Geldschein bzw. Sparschwein) mit einem Tipp den nächsten Schritt.
- **Detail:** Pfeile oben wechseln zur vorherigen/nächsten Rechnung der aktuellen Liste. Der große Knopf (**Als bezahlt markieren und weiter** bzw. **Als eingezahlt markieren und weiter**) setzt den Status und springt zur nächsten Rechnung. Mit dem unteren Knopf geht es einen Schritt zurück.
- **Filter Zahlung:** Drei Chips mit Icon und Anzahl: **Offen** (rote Uhr, nicht bezahlt), **Bezahlt** (gelber Geldschein, noch nicht eingezahlt) und **Eingezahlt** (grünes Sparschwein). Tippen schaltet sie ein oder aus, mindestens einer bleibt aktiv. Standard: Offen und Bezahlt an, Eingezahlt aus. Die Kacheln zeigen Umsatz, die Summe der nicht bezahlten Rechnungen und das Bargeld, das noch in die Kasse einzuzahlen ist.
- Nur nicht bezahlte Rechnungen lassen sich stornieren, bezahlte zuerst auf „nicht bezahlt“ zurücksetzen. Automatische Rechnungen für Eigenbedarf und Drückjagd (0,00 €) sind schon bezahlt und eingezahlt. Im Blatt „Rechnungen" stehen zusätzlich „Bezahlt am", „Eingezahlt am" und wer es erfasst hat (nur dort sichtbar).
- Preise einer Rechnung ändern sich nie nachträglich, auch wenn du später den Preis pro kg im Blatt "Artikel" änderst.

**Wünsche** (eigener Tab)
- **+ Wunsch:** Kunde, Artikel und Menge. Neben dem Mengenfeld wählst du die Einheit **kg** (eine Nachkommastelle, 0,1 bis 99,9) oder **Stück** (ganze Zahl, 1 bis 999). Ein Stück entspricht einer Packung. Zum selben Artikel kann ein Kunde Wünsche in beiden Einheiten haben. Wünschbar sind nur aktive Artikel aus den Stammdaten. **Speichern + weiterer Wunsch** erfasst mehrere Zeilen für denselben Kunden hintereinander.
- **Nach Artikel:** der Bedarf je Wildart und Artikel: gewünschte Menge (kg und Stück getrennt), aktueller Lagerbestand (kg und Anzahl Packungen) und Fehlmenge. Stück-Wünsche werden für die Fehlmenge mit dem Durchschnittsgewicht einer Packung dieses Artikels in kg umgerechnet (erst aus dem Lager, sonst aus den zuletzt ausgebuchten Packungen) und mit ≈ gekennzeichnet. Gibt es kein Durchschnittsgewicht, steht dort "Fehlt ≥ …" und die Stück zählen nicht mit. Antippen zeigt, welche Kunden was wollen. Damit planst du Zerlegungs- und Wurstbereitungstermine. Diese Übersicht gibt es nur in diesem Tab.
- **Nach Kunde:** offene Wünsche je Kunde mit **✓** (erfüllt) und **Bearbeiten**. **Text kopieren** legt die Wunschliste für WhatsApp in die Zwischenablage.
- **Erledigt:** erfüllte und verworfene Wünsche. Über **Bearbeiten** kannst du sie wieder öffnen.
- **Abhaken beim Ausbuchen:** Buchst du an einen Kunden aus und er hat einen offenen Wunsch zu diesem Artikel, schlägt die App das Abhaken vor. Bei Stück-Wünschen zählt die App die ausgebuchten Packungen. Im Scan-Tab erscheint dafür die Karte **Passende Wünsche** mit Knopf **Erfüllt**, im Bestand-Tab ein Auswahlfenster. Nichts wird automatisch abgehakt.
- Wünsche reservieren nichts im Lager und haben keine Termine.

**Stammdaten**
- Kunden anlegen, umbenennen (Bestand und Rechnungen werden mit umbenannt), deaktivieren.
- Lagerorte anlegen, umbenennen (Bestand wird mitgezogen), deaktivieren.
- Artikel anlegen oder ändern (Preis, Bezeichnung, aktiv/inaktiv).
- Kirrungen anlegen und ändern (siehe Revier > Karte).
- **PDF-Export des Bestands:** Wurstfleisch bleibt draußen, Sorten mit mehr als 5 Packungen erscheinen in einer Zeile mit Anzahl und Gewichtsbereich.
- Alles liegt auch direkt im Google Sheet und kann dort bearbeitet werden. Die Blätter-Überschriften nicht ändern.

**Schnelleres Laden (Zwischenspeicher)**: Die App merkt sich die zuletzt geladenen Daten auf dem Gerät. Beim Öffnen und beim Tabwechsel erscheinen sie sofort, im Hintergrund holt die App den aktuellen Stand und tauscht ihn bei Änderungen aus. Der Start holt alle Daten in einem einzigen Serveraufruf. Innerhalb von 30 Sekunden fragt die App nicht erneut beim Server nach. Nach eigenen Änderungen (Scannen, Speichern, Abhaken) zeigt sie nie den alten Stand, sondern wartet auf die frischen Daten. Beim Abmelden werden die gespeicherten Daten gelöscht. Für die Anzeige ohne Netz gilt: Listen sind lesbar, Scans werden gemerkt und später gesendet (siehe Schlechter Empfang), alles andere braucht Verbindung. Bei Zeitüberschreitung versucht die App Abrufe mehrfach, ohne zu blockieren. Die Datei `sw.js` (Version `waidsicht-v7`) gehört neben `index.html` ins GitHub-Repository, sie speichert die Seite selbst, die Icons und die Symbolschrift. Beim Start der Seite lädt sie zuerst aus dem Gerätespeicher und prüft im Hintergrund auf Neues, nach einem Update ist daher oft ein zweites Neuladen nötig. Mit „Zum Home-Bildschirm hinzufügen" läuft Waidsicht dann wie eine App.

**Navigation**: Die App hat fünf Tabs: **Bestand** (Startansicht), **Scannen**, **Verkauf** (Rechnungen | Wünsche, Startansicht sind die Rechnungen), **Revier** und **Stammdaten**. Die Umschaltung steht jeweils oben im Tab, die App merkt sich je Tab die zuletzt geöffnete Ansicht. Weiter unten in dieser Anleitung ist mit „Tab Scannen“, „Bestand“, „Wünsche“ und „Rechnungen“ die jeweilige Ansicht gemeint.

**Tab Revier** hat sechs Ansichten: **Karte** (Startansicht), **Wetter**, **Strecke**, **Plan**, **Aufgaben** und **Ansitz** (Belegung). Das Wetter liegt nicht in der Kopfzeile, sondern hier: aktuelle Temperatur (gefühlt), Wetterlage, Regen, Bewölkung, Luftfeuchte und Luftdruck, dazu Windrose mit Richtung, Stärke und Böen, die nächsten 6 Stunden (Temperatur, Regenwahrscheinlichkeit, Wind), Sonnenauf-/-untergang, Mondphase mit Beleuchtung sowie Mondauf-/-untergang (berechnet, ± ca. 10 Minuten) und eine 3-Tage-Vorschau mit Temperatur, Regenmenge, Wind und Mond. Per Knopf auch für den eigenen Standort. Quelle: Open-Meteo.

**Revier > Ansitz (Belegung)**: Hier tragt ihr ein, wer wann auf welchem Ansitz sitzt, damit niemand doppelt hinfährt. Oben stellst du mit **‹ ›** oder dem Datumsfeld den Tag ein (nur heute und später). Die Kacheln zeigen, wie viele Ansitze morgens und abends noch frei sind und wie viele Belegungen du hast. Mit dem Suchfeld findest du einen Ansitz schnell.
- Jede Zeile hat zwei Knöpfe, **Morgen** und **Abend**. **frei** (weißer Rand) antippen öffnet die Belegung: **Schicht** wählen (Morgen, Abend oder **Ganztägig**) und mit **Belegen** speichern. Dein eigener Eintrag ist grün, die Einträge anderer grau mit ihrem Namen. Ganztägig zeigt auf beiden Knöpfen **ganztägig** und den Namen.
- **Doppelbelegung ist gesperrt.** Ein belegter Ansitz lässt sich in dieser Schicht nicht nochmal vergeben, Ganztägig geht nur, wenn der Ansitz an dem Tag ganz frei ist. Gesperrte Schichten sind im Fenster ausgegraut.
- **Jagdgast:** Im Fenster **Für einen Jagdgast** ankreuzen und den Namen eintragen. Der Ansitz steht dann auf den Namen des Gasts, eingetragen von dir.
- **Freigeben:** Auf einen belegten Knopf tippen und **Freigeben**. Das darf jeder, auch bei Einträgen anderer. Unter **Meine Belegungen** stehen alle deine kommenden Belegungen, Antippen öffnet sie.
- Nur aktive Ansitze erscheinen (Stammdaten > Ansitzeinrichtungen). Vergangene Belegungen bleiben im Blatt „Ansitzbelegung", werden in der App aber nicht mehr gezeigt.

**Revier > Karte**: Karte des Reviers (OpenStreetMap, per Knopf Satellit von Esri). Jeder aktive Ansitz ist ein Marker, Antippen öffnet **Belegen/Ändern**. Ein Marker ist als belegt markiert, wenn heute eine Belegung eingetragen ist.
- **Chips oben:** Kanzel, Leiter, DJ-Bock (standardmäßig aus), Wind und Kirrungen blenden Typen ein oder aus. **Wind** zeigt nur Sitze, deren Blickrichtung zum aktuellen Wind passt (Abweichung bis 45°).
- **Knöpfe in der Karte:** Satellit, Standort, Ringe (Entfernungsringe), Reviergrenze zeichnen, Kirrung hinzufügen. Der Standardzoom zeigt alle Sitze eng.
- **Reviergrenze (rot):** Eckpunkte antippen, **Zurück** nimmt den letzten weg, **Fertig** fragt nach einem Namen und speichert die Grenze für alle Nutzer. Antippen der roten Linie öffnet **Löschen**. Einzelne Punkte lassen sich nicht ändern, die Grenze wird gelöscht und neu gezeichnet.
- **Kirrungen:** Marker mit Ähre. Das Popup zeigt Futterart und „befüllt vor N Tagen", dazu **Befüllt heute** und **Bearbeiten**. Anlegen und ändern geht auch unter Stammdaten > Kirrungen (Name, Futterart, letzte Befüllung, Bemerkung, Position per Karte oder Standort, aktiv).

**Revier > Strecke**: Streckenliste der Erlegungen. Mit **+ Erlegung erfassen** gibst du Datum, Uhrzeit, Wildart (Auswahl mit Symbolen, auch Fuchs und Dachs ohne Plan), Geschlecht, Alter in Jahren (ganze Zahl, optional), Erleger und optional Gewicht (kg) und Wildmarke ein. Oben filterst du nach Jagdjahr (1. April bis 31. März) und Wildart und siehst Stückzahl, Gewicht und die Zahl je Wildart. Antippen einer Erlegung öffnet sie zum Bearbeiten oder Löschen. Löschen geht nicht, solange Packungen daran hängen.

**Revier > Aufgaben**: Aufgabenliste für die Revierarbeit (z. B. Kanzel reparieren, Kirrung auffüllen). Mit **+ Aufgabe** legst du Titel, optional Notiz, Verantwortlichen und Fälligkeitsdatum an. Das Kästchen links hakt eine Aufgabe ab, nochmal antippen öffnet sie wieder. Antippen des Titels öffnet Bearbeiten und Löschen. Oben wechselst du zwischen **Offen** und **Erledigt** und filterst nach Verantwortlich (Alle, Meine, Ohne Zuständigen oder eine Person). Offene Aufgaben sind nach Fälligkeit sortiert, überfällige stehen rot markiert oben. Erledigt zeigt, wer wann abgehakt hat.

**Stammdaten > Ansitzeinrichtungen**: Kanzeln, Leitern und Drückjagdböcke mit Typ, Blickrichtung (mehrere möglich), Dach, Zustand und Bemerkung. Beim ersten Öffnen legt die App das Blatt „Ansitze" selbst an und füllt es mit den 46 Einrichtungen aus deiner Reviereinrichtungen-Liste (Bodenstände, Kirrungen und Salzlecken bewusst weggelassen). Inaktive Einrichtungen bleiben erhalten, tauchen aber nicht mehr in der Auswahl auf.

**Ansitz in der Strecke**: Beim Erfassen gibt es das optionale Feld **Ansitzeinrichtung**. Bei Erlegungen von heute lädt die App den aktuellen Wind am Revier und sortiert die Auswahl: **Passt zum Wind** (Wind kommt von vorn, bis 45° zur Blickrichtung), **Bedingt** (Seitenwind, bis 90°), **Wind ungünstig** (Wind von hinten, trägt den Geruch ins Wild) und **Ohne Blickrichtung**. Bei anderen Datumsangaben gibt es keinen Windvorschlag, dann ist die Liste einfach alphabetisch. Im **Wetter**-Tab steht zusätzlich die Liste „Passende Ansitze" für den aktuellen Wind. Einrichtungen ohne Blickrichtung (alle Drückjagdböcke) werden nie vorgeschlagen.

**Revier > Plan** (Abschussplan): Soll und Erfüllung je Jagdjahr (1. April bis 31. März). Kategorien Rehwild: Geiß, Schmalreh, Bock, Kitz. Rotwild: Alttier, Schmaltier, Hirsch Klasse 1, 2, 3, Kalb. Mit **Soll bearbeiten** trägst du die Zahlen aus dem Plan ein (leer = kein Soll, grau steht das Vorjahr). Pro Kategorie siehst du „x von Soll", wie viele noch fehlen und einen Balken; Überschreitungen sind rot markiert. In der Strecke wählst du beim Erfassen unter **Zählt ein auf** die Kategorie. Bei Rehwild und Rotwild ist die Auswahl Pflicht, bei anderen Wildarten gibt es sie nicht. Ältere Erlegungen ohne Kategorie zählen im Plan nicht mit, der Plan weist sie als Hinweis aus, und sie lassen sich nur mit Kategorie neu speichern. Das Jagdjahr ergibt sich aus dem Datum der Erlegung.

**Herkunft der Packungen**: Im Tab Scannen gibt es beim **Einbuchen** das Feld **Erlegung (optional)**. Wählst du dort eine Erlegung, bekommen alle folgenden Packungen diese Herkunft, bis du die Auswahl änderst oder auf „keine" stellst. Mit **+ Neu** legst du die Erlegung gleich an. Die Wahl gilt nur für die aktuelle Sitzung und wird beim nächsten Anmelden zurückgesetzt. Im Bestand steht die Herkunft bei jeder Packung, in der Strecke siehst du je Erlegung, wie viele Packungen und wie viel kg eingelagert sind. Der Prozentwert dort ist das eingelagerte Gewicht im Verhältnis zum erfassten Gewicht des Stücks.

**Stammdaten > Statistik** (Umschalter oben im Tab Stammdaten): Jahresauswertung mit Pfeilen zum Wechseln des Jahres. Oben Eingang, Ausgang und Umsatz mit Vergleich zum Vorjahr und Durchschnittspreis je kg. Darunter Diagramme für Eingang/Ausgang und Umsatz je Monat, die Auswertung nach Wildart sowie die Top-Artikel und Top-Kunden nach Umsatz. Antippen eines Balkens zeigt die genauen Werte, unten gibt es alle Monate als Tabelle. Der Eingang zählt nach Scandatum, Ausgang und Umsatz nach Ausbuchdatum. Gelöschte Packungen tauchen nicht mehr auf.

**Datenfelder je Packung (Blatt „Bestand")**: ID, EAN, Artikelcode, Gewicht (g), Lagerort, Scandatum, Scanuhrzeit, Eingebucht von, Status, Ausbuchdatum, Ausbuchuhrzeit, Ausgebucht von, Kunde (Verkauf), Preis (€), Rechnungsnr.

**Blatt „Strecke"**: ID, Datum, Uhrzeit, Wildart, Geschlecht, Alter in Jahren (ganze Zahl, optional), Erleger, Gewicht (kg), Wildmarke, Erfasst von, Plankategorie, Ansitz. Im Blatt „Bestand" gibt es dazu die Spalte Erlegung mit der ID der Erlegung.

**Blatt „Ansitze"**: ID, Name, Typ, Blickrichtung, Dach, Zustand, Bemerkung, Breite, Länge, Aktiv.

**Push (ntfy)** bei Sitz-Reservierung ist standardmäßig aus. Einschalten im Sheet über Menü **Waidsicht > Push einschalten** (legt `ntfy-Basis` und `ntfy-Push = ja` in „Einstellungen" an und zeigt die Themen je Nutzer), ausschalten über **Push ausschalten**. Jeder abonniert in der App „ntfy" sein eigenes Thema auf ntfy.sh. Der Reservierende selbst wird nicht benachrichtigt. Kommt bei „Push testen" HTTP 429 („daily message quota"), ist das ntfy.sh-Tageslimit der gemeinsam genutzten Google-Adresse erreicht. Abhilfe: kostenloses Konto auf ntfy.sh anlegen (Account > Access tokens > Token erzeugen) und den Token im Blatt „Einstellungen" als Zeile `ntfy-Token` eintragen. Ebenso bekommt eine Person einen Push, wenn ihr eine Aufgabe zugeordnet wird (neu oder bei Wechsel der verantwortlichen Person), außer sie hat sie sich selbst zugeordnet.

**Blatt „Kirrungen"**: ID, Name, Futterart, Letzte Befüllung, Bemerkung, Breite, Länge, Aktiv. Das Blatt legt das Backend selbst an.

**Blatt „Grenzen"**: ID, Name, Punkte, Geschlossen. Das Blatt legt das Backend selbst an.

**Blatt „Ansitzbelegung"**: ID, Datum, Ansitz-ID, Schicht (Morgen, Abend, Ganztägig), Nutzer, Jagdgast, Erstellt am. Das Blatt legt das Backend beim ersten Aufruf nach dem Update selbst an.

**Blatt „Abschussplan"**: Jagdjahr (Startjahr), Wildart, Kategorie, Soll.

**Blatt „Aufgaben"**: ID, Titel, Notiz, Verantwortlich, Fällig, Status, Erfasst von/am, Erledigt von/am.

**Blatt „Wünsche"**: ID, Datum, Kunde, Artikelcode, Menge, Status (offen, erfüllt, verworfen), Erledigt am, Erfasst von, Einheit (kg oder Stk; leer gilt als kg).

**Blatt „Reservierungen"**: ID, EAN, Artikelcode, Gewicht (g), Kunde, Anzahl, Erstellt am, Erstellt von.

**Blatt „Rechnungen"**: Rechnungsnr, Datum, Uhrzeit, Kunde, Packungen, Gewicht (g), Summe (€), Erstellt von, Bezahlt am, Bezahlt erfasst von, Eingezahlt am, Eingezahlt erfasst von. Die einzelnen Positionen findest du im Blatt „Bestand" über die Spalte Rechnungsnr. Das Blatt **Kunden** (Name, Aktiv, Notiz) kannst du auch direkt im Sheet pflegen.

---

## Teil E – Erster Test (bitte unbedingt)

1. Ein echtes Etikett einbuchen und im Blatt **Bestand** prüfen: **Artikelcode** und **Gewicht (g)** müssen zum Etikett passen (Beispiel: 01001 und 432).
2. Ist das Gewicht um den Faktor 10 oder 100 daneben, im Blatt **Einstellungen** den Wert **Gramm pro Gewichtseinheit** ändern (Gramm = 1, 10-g-Schritte = 10, 0,1 kg = 100). Es gilt sofort, nach dem nächsten Öffnen der App.
3. Wird ein Etikett immer als „Ungültig" gemeldet: Entweder wurde der Code schlecht gelesen (nochmal scannen), oder das Präfix stimmt nicht (Blatt Einstellungen, **EAN-Präfix**, muss `28` sein).

Aufbau des Codes (13 Stellen, nach deinen Etiketten): `28` + Wildart (2) + Fleischart (3) + Gewicht in Gramm (5) + Prüfziffer (1). Beispiel: `2801001004329` = Artikel 01001, 432 g.

---

## Automatisches Backup (einmalig einrichten)

Das Backup legt eine Kopie des gesamten Google Sheets im Drive-Ordner **Waidr Backups** ab. Es bleiben die letzten 12 Kopien, ältere werden automatisch in den Papierkorb verschoben.

1. Neuen `Code.gs` einspielen und neue Version bereitstellen (siehe Update unten).
2. Google Sheet **neu laden** (F5). Es erscheint das Menü **Waidsicht**.
3. **Waidsicht > Wöchentliches Backup einschalten**. Beim ersten Mal fragt Google nach Berechtigungen (Zugriff auf Drive und Trigger). Mit deinem Konto **Zulassen**. Bei "Google hat diese App nicht überprüft" auf **Erweitert > Weiter** gehen, denn das Skript gehört dir.
4. Ab jetzt läuft das Backup sonntags gegen 3 Uhr. Mit **Waidsicht > Backup jetzt erstellen** erzeugst du sofort eine Kopie, mit **Wöchentliches Backup ausschalten** stoppst du es.

Zurückspielen: die gewünschte Kopie aus dem Ordner öffnen, die Blätter bei Bedarf in das Original kopieren. Die Zeitplanung gilt nur für die Tabelle, an die das Skript gebunden ist.

---

## Update einer bestehenden Installation (zuletzt: Karte, Reviergrenze, Kirrungen, Umbenennung in Waidsicht, Ansitzbelegung, Schlechter Empfang, doppelte Scans, 0-€-Rechnungen, Storno mit Rückbuchung)

1. Im Apps-Script-Editor den **kompletten Code ersetzen** durch den neuen `Code.gs`, speichern.
2. **Bereitstellen > Bereitstellungen verwalten > Bearbeiten (Stift) > Version: Neue Version > Bereitstellen**. Die URL bleibt gleich.
3. Neue `index.html`, die neue `sw.js` (`waidsicht-v7`) und die Logo-Dateien (`apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon.svg`, `manifest.webmanifest`) auf GitHub hochladen (ersetzen bzw. neu hinzufügen). Wer die App schon auf dem Homescreen hat, entfernt das alte Symbol und legt es neu an, damit Name und Logo übernommen werden.
4. Prüfen: Die Server-URL (`.../exec`) im Browser öffnen, sie zeigt den Stand (zuletzt `2026-11-28-1`). Zeigt sie den alten, wurde keine **neue Version** bereitgestellt.
5. App auf dem Handy neu laden, bei Bedarf zweimal. Beim Öffnen legt das Backend automatisch fehlende Blätter an (**Kunden**, **Rechnungen**, **Wünsche**, **Strecke**, **Reservierungen**, **Ansitzbelegung**, **Kirrungen**, **Grenzen**) sowie die Spalten für Kunde, Preis, Rechnungsnr und Erlegung im Blatt **Bestand**. Vorhandene Daten bleiben unverändert. Alte Ausbuchungen haben keinen Kunden und erscheinen nicht unter "Noch nicht abgerechnet".

---

## Hinweise und Fehlersuche

| Problem | Lösung |
|---|---|
| „Zugangscode falsch" | Code im Blatt Einstellungen prüfen. |
| Nach Änderung von `Code.gs` ändert sich nichts | Apps Script: **Bereitstellen > Bereitstellungen verwalten > Bearbeiten (Stift) > Version: Neue Version > Bereitstellen**. Die URL bleibt gleich. |
| Kamera startet nicht | Kamera-Erlaubnis im Browser prüfen. Die Seite muss über `https://` geöffnet sein. Auf dem iPhone Safari verwenden. |
| „Keine Verbindung zum Server" | Scans gehen nicht verloren: Sie stehen in der Liste als „wartet auf Verbindung" und werden automatisch nachgesendet. Internet prüfen, notfalls **Erneut**. |
| Packungen tauchen unter „Noch nicht abgerechnet" auf, obwohl nicht verkauft | Pfeil-Knopf **Alle zurück ins Lager** beim Kunden, einzelne Packungen im Bestand über **Ausgebuchte zeigen > Zurück ins Lager**. |
| Scan wurde doppelt gezählt | Sollte nicht mehr vorkommen (1 s Pause plus Doppelschutz am Server). Zwei echte Packungen mit gleichem Code zählen bewusst einzeln. |
| Etikett wird schlecht erkannt | Mehr Licht, 15–25 cm Abstand, Etikett glatt halten. Notfalls Code manuell eingeben. |
| Gleiche Packungen (gleicher Artikel, gleiches Gewicht) | Haben denselben Code. Beim Ausbuchen wird die **älteste** zuerst ausgebucht (FIFO). |

Die Scan-Seite lädt den Scanner (Bibliothek und Decoder) von `cdn.jsdelivr.net`. Dafür braucht das Handy Internet.
