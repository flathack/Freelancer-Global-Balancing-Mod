# Freelancer Global Balancing Mod · Einstieg für Windows

Du brauchst eine funktionierende **Freelancer HD Edition**. Starte sie einmal ohne diese Mod. Schließe dann das Spiel. Wenn du bereits v1.0.0 spielst, brauchst du nichts neu zu installieren. Die Spieldaten sind in v1.0.1 unverändert, nur die FLMM-Pakete wurden repariert.

## 1. Welcher Download passt?

- **Story** – Du spielst die Kampagne mit Trent und Juni. Gute Wahl, wenn du Freelancer zum ersten Mal spielst. Die Story bestimmt deinen Start.
- **OpenSP** – Du spielst ohne Kampagne. Standardstart ist Manhattan in Liberty. Mit der manuellen Version kannst du vor Spielbeginn eine andere Startwelt wählen.
- **Manual.zip** – Zum Kopieren und Einfügen. Dafür brauchst du keinen Mod Manager.
- **FLMM.zip.flmod** – Zum Aktivieren mit dem Freelancer Mod Manager. Die OpenSP-Version startet auf Manhattan.

Öffne die [Downloads auf GitHub](https://github.com/flathack/Freelancer-Global-Balancing-Mod/releases/tag/v1.0.1). Lade genau ein Spielpaket herunter. Für die Kampagne per Kopieren wählst du zum Beispiel die Datei mit der Endung Story-Manual.zip. Die beiden „Source code“-Archive enthalten das gesamte Projekt.

## 2. Spielordner finden und sichern

1. Klicke mit der rechten Maustaste auf die Verknüpfung, über die du die HD Edition startest. Wähle „Dateipfad öffnen“. Falls du jetzt im Ordner EXE bist, gehe eine Ebene nach oben.
2. Prüfe den Ordner. Dort müssen DATA und EXE nebeneinander liegen. In EXE liegt Freelancer.exe. Wenn du mehrere Installationen hast, prüfe den Pfad der HD Edition.
3. Gehe noch eine Ebene nach oben. Markiere den ganzen Spielordner, drücke Strg+C und füge ihn mit Strg+V an einem anderen Ort ein. Nenne die Kopie z. B. „Freelancer HD Sicherung“. Lass sie unverändert.
4. Öffne im Explorer „Dokumente“, dann „My Games“. Kopiere die vorhandenen Ordner Freelancer und gegebenenfalls FreelancerHDE ebenfalls an einen sicheren Ort. Einzelspielerstände liegen üblicherweise unter Accts\SinglePlayer. Wenn du deine Dokumente über OneDrive synchronisierst, prüfe dort den Ordner „Dokumente“.

## 3A. Installation durch Kopieren

1. Rechtsklick auf das heruntergeladene Manual.zip → „Alle extrahieren“ → „Extrahieren“.
2. Öffne den entpackten Ordner. Markiere DATA und EXE zusammen. Halte dafür Strg gedrückt und klicke beide an. Drücke Strg+C.
3. Öffne den ursprünglichen HD-Spielordner aus Schritt 2. Du siehst dort ebenfalls DATA und EXE. Drücke hier Strg+V. Bestätige das Zusammenführen und das Ersetzen gleichnamiger Dateien.
4. Kontrolliere den Pfad. Richtig ist z. B. Freelancer HD\DATA\SHIPS\shiparch.ini. Bei DATA\DATA oder EXE\EXE hast du eine Ebene zu tief eingefügt.
5. Starte die HD Edition wie gewohnt und wähle „Neues Spiel“. Für einen anderen OpenSP-Start lies zuerst Abschnitt 4.

## 3B. Installation mit dem Freelancer Mod Manager

1. Falls du FLMM noch nicht hast, findest du [Freelancer Mod Manager 1.31 bei ModDB](https://www.moddb.com/games/freelancer/downloads/freelancer-mod-manager-131). Installiere den Manager. Die Bedienung kann je nach Version abweichen.
2. Öffne FLMM und prüfe den eingestellten Freelancer-Pfad. Er muss auf die HD-Installation aus Schritt 2 zeigen. Falls nur die klassische Installation erkannt wird und du den Pfad nicht umstellen kannst, verwende stattdessen die manuelle Methode auf einer sauberen HD-Installation.
3. Deaktiviere andere Mods, die dieselben Dateien ändern. Öffne die heruntergeladene .zip.flmod per Doppelklick. Bei „Öffnen mit“ wähle Freelancer Mod Manager.
4. Falls das fehlschlägt, schließe FLMM und erstelle eine Kopie der Datei. Blende im Explorer die Dateinamenerweiterungen ein. Entferne bei der Kopie nur das letzte .flmod, sodass .zip übrig bleibt. Entpacke die ZIP. Kopiere den enthaltenen Mod-Ordner in den Ordner mods des Mod Managers. Im Mod-Ordner müssen script.xml, DATA und EXE direkt nebeneinander liegen. Öffne FLMM erneut.
5. Markiere „FL Global Balancing Mod“. Der Eintrag mit „Story“ startet die Kampagne, der ohne „Story“ das freie Spiel. Klicke auf „Activate“ bzw. „Aktivieren“. Bei Konfliktmeldungen abbrechen und die aktive Variante prüfen.
6. Starte die HD Edition und wähle „Neues Spiel“. Verwende für dieselbe Installation nur eine der beiden Methoden.

## 4. Startwelt wählen · nur OpenSP-Manual

Ohne Änderung startest du auf Manhattan. Die Wahl bestimmt deinen Startort und macht dich nicht automatisch zum Mitglied der örtlichen Fraktion.

1. Schließe das Spiel. Öffne im Spielordner EXE\starts. Blende im Explorer die Dateinamenerweiterungen ein.
2. Kopiere genau eine Datei aus der folgenden Liste in einen leeren Zwischenordner, z. B. auf dem Desktop. Benenne diese Kopie in newplayer.fl um. Achte darauf, dass der Name nicht auf .fl.fl endet.
3. Kopiere newplayer.fl nach EXE im Spielordner. Bestätige das Ersetzen. Starte ein neues Spiel. Bereits angelegte Charaktere wechseln dadurch nicht den Standort.

- newplayer_liberty.fl – Manhattan, New York. Vertrauter Ausgangspunkt für Kampagnenspieler.
- newplayer_bretonia.fl – New London. Die Suffolk verkauft den Crusader.
- newplayer_kusari.fl – Neu-Tokio. Für den Drachen findest du auf der Myoko in Shikoku einen Händler.
- newplayer_rheinland.fl – Neu-Berlin. Auf der Westfalen in Hamburg gibt es die Walküre.

## 5. Die ersten Flüge

Alle vier OpenSP-Starts bieten dir einen Starflier und 2.500 Credits. Wähle nach Umgebung oder Wunschschiff. Jedes House bietet leichte und schwere Jäger sowie Frachter.

1. Nimm in der Bar einen Kampfauftrag mit niedriger Schwierigkeit an. Bleibe anfangs im Hauptsystem. Reguläre Aufträge dort bringen laut Tabelle etwa 2.200 bis 3.919 Credits vor Kosten.
2. Verkaufe überschüssige Beute beim passenden Händler. Prüfe vor dem Start, ob deine Fracht legal ist. Halte Geld für Reparaturen, Nanobots und Schildbatterien zurück.
3. Auf allen vier Startplaneten gibt es den Startracker ab Level 1, einen örtlichen leichten Jäger ab Level 4 und einen Frachter ab Level 6. Die Hülle des leichten Jägers kostet 32.000 Credits. Prüfe beim Kauf den Gesamtpreis mit Ausrüstung.
4. Kontrolliere vor Angriffen den Rufbildschirm. Wer Polizei oder Marine verärgert, kann nahe Hauptwelten auf Kreuzer oder Schlachtschiffe mit Begleitjägern treffen. Brich den Kampf früh ab und weiche auf eine freundliche Basis aus.

## 6. Primus und Gammu finden · Spoiler

Reise gut ausgerüstet nach Omikron Gamma. Suche im Nordosten des Systems nach dem Sprungloch ins unbekannte System Ew06. Vom Ankunftspunkt aus liegt Primus nordwestlich und Gammu nordöstlich. Achte auf feindliche Kontakte und speichere vor der Reise.

- **Primus** hat eine Bar und einen Ausrüstungsraum mit Zoner-Waffen, Molekularschilden und Minenlegern.
- **Gammu** hat die Händler direkt am Landeplatz. Nur hier gibt es Nomadenjäger, Korvette und Schlachtschiff ab Level 22, 25 und 36. Beide Planeten bieten Nachschub, aber keine Baraufträge.

## 7. Deinstallieren oder die Variante wechseln

- **FLMM** – Spiel schließen, aktive Variante markieren und „Deactivate“ bzw. „Deaktivieren“ wählen. Vor dem Wechsel prüfen, dass sie nicht mehr aktiv ist.
- **Manuell** – Spiel schließen. Den veränderten Spielordner umbenennen, z. B. in „Freelancer HD mit Mod“. Die unveränderte Sicherung an den ursprünglichen Ort kopieren und den ursprünglichen Ordnernamen wiederherstellen. So bleiben keine zusätzlichen Mod-Dateien zurück.
- **Danach** – Bei einem Wechsel nur die gewünschte Variante installieren und neu anfangen. Alte Spielstände für ihre ursprüngliche Installation aufbewahren. Beim Zurückspielen einer Sicherung zuerst auch den aktuellen Spielstandordner sichern.

## 8. Häufige Fragen

**Woran erkenne ich, dass es funktioniert?** OpenSP beginnt ohne Kampagnenauftrag auf der gewählten Welt. Die Story beginnt mit Mission 1. Ein zusätzlicher Test auf Manhattan ist das Angebot aus Startracker, Patriot und Nashorn beim Schiffshändler.

**Ich habe Story gewählt und lande trotzdem direkt auf Manhattan.** Stelle die saubere HD-Version wieder her. Prüfe auch, ob in der HD-Installation ein eigener Modus ohne Kampagne aktiv ist. Installiere nur Story und beginne neu.

**FLMM zeigt die Mod nicht an.** Prüfe, ob script.xml genau eine Ordnerebene unter mods liegt. Ein doppelt verschachtelter Mod-Ordner verhindert die Erkennung. Siehe Abschnitt 3B. Die FLMM-Pakete aus v1.0.0 funktionieren mit FLMM 1.31 nicht. Lösche in diesem Fall den Ordner FL-Global-Balancing-Mod-v1 unter mods und installiere das Paket aus v1.0.1.

**Das Spiel startet nicht oder stürzt beim Laden ab.** Prüfe zuerst die Ordnerstruktur und die gewählte Installation. Teste ein neues Spiel ohne andere Mods. Falls das Problem bleibt, stelle die Sicherung wieder her und teste die HD Edition allein.

**Warum kann ich ein Schiff nicht kaufen?** Prüfe Level, Geld einschließlich Ausrüstung und Zugang zur Basis. Ein feindlicher Ruf kann schon das Andocken verhindern.

**Mein Großschiff steckt beim Andocken fest.** Die Originalmodelle sind sehr groß. Speichere vor dem Kauf in einem eigenen Spielstand. Lade ihn bei Problemen und nutze für enge Stationen oder Storymissionen ein kleineres Schiff.

Die Dateien wurden technisch geprüft. Aktivieren und Deaktivieren wurden mit FLMM 1.31 getestet. Ein vollständiger Spieltest steht aus.
