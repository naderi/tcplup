# TCplup

[English](README.md) | **Deutsch**

Ein Updater für Plugins des [Total Commanders](https://www.ghisler.com). Er liest die Liste deiner Plugins, sucht auf [totalcmd.net](https://totalcmd.net), [ghisler.com](https://www.ghisler.com/plugins.htm) oder GitHub nach neueren Versionen und lädt sie herunter und installiert sie – mit einem Klick für alle.

![TCplup mit der Plugin-Liste einer Total-Commander-Installation mit ausgerollter Optionenleiste](docs/screenshot.png)

## Download

**[Neueste Version](https://github.com/naderi/tcplup/releases/latest)** – `TCplup.exe` herunterladen und starten. Eine Installation ist nicht nötig. `TCplup.zip` enthält dieselbe exe plus den Ordner `Languages` (mit der Vorlage `Template.lng`) für eigene oder korrigierte Übersetzungen.

- Oder mit [Scoop](https://scoop.sh):

  ```powershell
  scoop bucket add naderi https://github.com/naderi/scoop-bucket
  scoop install naderi/tcplup
  ```

**Voraussetzungen:** Windows 10 oder 11 mit .NET Framework 4.5 oder neuer (unter Windows 10/11 vorinstalliert), Total Commander 32 oder 64 Bit (installiert oder portabel).

## So funktioniert es

1. **Plugin-Liste.** TCplup findet die `wincmd.ini` des Total Commanders (Umgebung einer portablen Installation, laufender Total Commander, Registry, übliche Ordner – oder mit *Ändern …* wählen). *Plugin-Liste* bestimmt, was geprüft wird:
   - **Installierte Plugins (wincmd.ini)** – die Plugins, die der Total Commander eingetragen hat (auch wenn der Abschnitt per `RedirectSection` in eine andere Datei ausgelagert ist, wie bei `wincmd_plugins.ini`).
   - **Alle Plugins im Plugin-Ordner** – jedes Plugin im Plugin-Ordner, eingetragen oder nicht.
2. **Installierte Version.** Aus der Dateiversion des Plugins; hat es keine, aus der `pluginst.inf`, dann aus der Readme des Plugins. Nach einem Update durch TCplup merkt sich das Programm die Version, solange die Plugin-Dateien unverändert bleiben.
3. **Neueste Version.** Aus einer Quelle. Der *Update-Modus* bestimmt, wo Plugins ohne eigene Quelle gesucht werden:
   - **Automatisch** – zuerst [totalcmd.net](https://totalcmd.net) (`https://totalcmd.net/plugins/<name>`), dann die Plugin-Tabellen von [ghisler.com](https://www.ghisler.com/plugins.htm).
   - **totalcmd.net** oder **ghisler.com** – nur diese eine.

   Der Name ergibt sich aus Ordner- und Dateinamen des Plugins (auf totalcmd.net mit der Suche der Seite als Rückfall); eine Seite, die offensichtlich zu einem anderen Plugin gehört, wird ignoriert. Eine Quelle lässt sich auch **pro Plugin** festlegen (Rechtsklick → *Quelle festlegen …*): ein **GitHub-Repository** (`owner/repo` oder seine Adresse – genutzt wird das neueste Release), eine totalcmd.net-Seite oder ghisler.com. Auch ein GitHub-Repository ganz ohne Release wird angenommen (die Seite lässt sich öffnen, Updates kommen aber nicht daher). Eine so festgelegte Quelle gilt in jedem Modus zuerst. Leere Eingabe schaltet wieder auf automatisch.
4. **Update.** Das Archiv wird heruntergeladen, seine SHA-256-Prüfsumme geprüft, wenn die Quelle eine liefert (totalcmd.net, GitHub), und die Dateien werden in den Ordner des Plugins kopiert.

## Bedienung

| Element | Funktion |
|---|---|
| Liste **Plugins** | Jede Zeile zeigt in der Spalte **Letztes Update** das Datum der neuesten Plugin-Datei. Eine eigene Notiz steht kursiv neben dem Namen. Der Umschalter über der Liste zeigt die Plugins **Gruppiert** nach Typ – **Lister**-, **Content**-, **Packer**- und **Dateisystem**-Plugins – oder als eine nach **A–Z** sortierte Liste. Plugins mit Update stehen in beiden Ansichten oben. In der gruppierten Ansicht auf eine Gruppenzeile klicken (oder Links/Rechts bzw. Leertaste darauf), um sie zu- oder aufzuklappen; sie zeigt die Anzahl der Plugins und der Updates. **Orange** = Update verfügbar (standardmäßig angehakt), **grün** = aktuell, **grau** = unbekannt oder keine Quelle gefunden. Auf das Kästchen klicken (oder Leertaste), um ein Plugin an- oder abzuwählen. Mehrere Plugins wählst du mit Strg und Umschalt. |
| Kontrollkästchen über der Liste | Wählt viele Plugins auf einmal an oder ab. Jeder Klick geht einen Schritt weiter: **Aktualisierungen auswählen**, dann **Alles auswählen**, dann **Auswahl aufheben**; das Kästchen zeigt, was gerade angehakt ist (leer, Strich bei einigen, Haken bei allen), und der Text daneben sagt, was der nächste Klick tut. Es wirkt auf die angezeigten Plugins, bei einer Suche oder abgeschaltetem Filter also nur auf diese. |
| **Suche** (über der Liste) | Filtert die Liste beim Tippen nach Name, Dateiname, Typ, Quelle oder Notiz; bei mehreren Wörtern müssen alle passen. Zugeklappte Gruppen werden während der Suche offen angezeigt. Mit `Strg+F` springst du ins Feld, `Esc` leert es. |
| **Filter** (neben dem Umschalter) | Kontrollkästchen *Updates*, *Aktuell* und *Unbekannt* sowie das Menü **Benutzerdefiniert**: *Alle aus-/abwählen* schaltet alle Einträge des Menüs auf einmal an oder aus, *Ignoriert*, *Übersprungen* und *Markiert* sind deine eigenen Aktionen (siehe unten), und *GitHub-Repository* und *totalcmd.net-Seite* blenden Plugins nach der Quelle ein oder aus, von der sie ihre Updates bekommen – praktisch, um zu sehen, welche Plugins von GitHub abhängen. Standardmäßig sind alle an; wer ein Häkchen entfernt, blendet diese Plugins aus. Die Auswahl bleibt nach einem Neustart erhalten. In der Liste tragen Plugins mit einer Aktion von dir einen farbigen Hinweis: *ignoriert*, *übersprungen*, *als aktualisiert markiert*. |
| **Prüfen** | Liest die Plugins neu von der Festplatte ein (so fallen auch außerhalb von TCplup aktualisierte Plugins auf) und sucht für alle nach Updates. Solange etwas läuft, heißt der Button **Abbrechen**. |
| **Aktualisieren (n)** | Installiert die angehakten Plugins. Es zählen nur die, die Suche und Filter anzeigen; ausgeblendete behalten ihren Haken und bleiben unberührt. |
| **Herunterladen (n)** | Speichert die Archive der angehakten (und angezeigten) Plugins im Download-Ordner und lässt die installierten Plugins unverändert. |
| **Optionen** (unten links) | Rollt die Einstellungsleiste rechts neben der Liste aus oder blendet sie ein; das Fenster wird um deren Breite breiter oder schmaler, und TCplup merkt sich den Zustand. Die Einstellungen sind gruppiert in **Total Commander** (`wincmd.ini`, *Plugin-Liste*), **Updates** (*Update-Modus*, *Beim Start nach Updates suchen*, *Nicht öfter als*, *Update erzwingen*, *GitHub-Token*), **Dateien** (*Download-Ordner*, *Heruntergeladene Archive behalten*, *Nur Dateien der eigenen Bitness kopieren*, *Nur vorhandene Dateien aktualisieren*, *Ungenutzte 32-/64-Bit-Dateien löschen*) und **Allgemein** (*Design*, *Sprache der Oberfläche*, *„Herunterladen“ statt „Aktualisieren“ hervorheben*). |
| **Plugin-Liste** | Installierte Plugins oder alle Plugins im Plugin-Ordner. |
| **Update-Modus** | Automatisch (totalcmd.net, dann ghisler.com), nur totalcmd.net oder nur ghisler.com. |
| **Beim Start nach Updates suchen** | Sucht beim Start von TCplup nach Updates (installiert aber nie von selbst). |
| **Nicht öfter als** | *Bei jedem Start* (Standard) oder 1, 3, 6, 12, 24, 72 oder 168 Stunden: Die Suche beim Start entfällt, wenn die letzte Suche kürzer zurückliegt. Die Schaltfläche **Prüfen** fragt immer. |
| **Heruntergeladene Archive behalten** | Behält die heruntergeladenen Archive im Download-Ordner, unter dem Namen, den der Server vergibt; steht die Version nicht darin, wird sie angehängt (aus `eReader.zip` wird `eReader_1.2.3.zip`, aus `ereader123.7z` wird `ereader_1.2.3.7z`). |
| **Update erzwingen (auch wenn aktuell)** | Bietet jedes Plugin mit Download als Update an (angehakt), sodass die aktuelle Version erneut installiert wird. |
| **Nur Dateien der eigenen Bitness kopieren (32 / 64 Bit)** | Von einem 32-/64-Bit-Paar (`x.wfx` und `x.wfx64`) kopiert eine Installation oder ein Update nur die Datei, die dein Total Commander lädt. |
| **Nur vorhandene Dateien aktualisieren** | Ein Update ersetzt nur Dateien, die im Plugin-Ordner vorhanden sind; Dateien, die du gelöscht hast (andere Sprachen, Hilfe, Lizenz, `pluginst.inf` …), werden nicht erneut kopiert. |
| **Ungenutzte 32-/64-Bit-Dateien löschen** | *Aufräumen* verschiebt die Datei eines 32-/64-Bit-Paars, die dein Total Commander nie lädt, in allen Plugin-Ordnern in den Papierkorb (nach Rückfrage). |
| **Design** | Vier Symbole: **Windows folgen**, **Hell**, **Dunkel** und **TC folgen** (die Dark-Mode-Einstellung von Total Commander; folgt diese Windows, entscheidet Windows). |
| **Download-Ordner** | Wohin behaltene und heruntergeladene Archive kommen. Standard: der Ordner `downloads` neben TCplup; mit *Ändern …* wählst du einen anderen. In der `TCplup.json` darf der Pfad Variablen enthalten, zum Beispiel `%$Downloads%` oder `%COMMANDER_PATH%`. |
| **GitHub-Token** | Optionaler persönlicher Zugriffstoken für die GitHub-API (keine Berechtigungen nötig). Damit erlaubt GitHub 5.000 statt 60 Anfragen pro Stunde – nützlich bei vielen GitHub-Quellen. TCplup nutzt ihn auch bei der Suche nach eigenen Updates. Die Zeile zeigt den Zustand: *Kein Token*, *Aktiv* mit den noch freien Anfragen dieser Stunde oder *Von GitHub abgelehnt* (neuen Token eingeben). Ein von GitHub abgelehnter Token wird nicht mehr benutzt, TCplup arbeitet wie bisher ohne ihn weiter. Der Token wird verschlüsselt für dein Windows-Konto gespeichert (auf einem anderen PC oder von einem anderen Benutzer ist er nicht lesbar). Ein Token in der Umgebungsvariable `GITHUB_TOKEN` oder `GH_TOKEN` hat Vorrang – praktisch, wenn Total Commander zwischen PCs mitgenommen wird. Mit leerem Feld entfernst du den gespeicherten Token. |
| **„Herunterladen“ statt „Aktualisieren“ hervorheben** | Macht **Herunterladen** zum hervorgehobenen Knopf am rechten Rand – für alle, die die Archive lieber speichern als installieren. Standardmäßig aus. |
| **ⓘ** (unten links) | Info-Fenster mit Version, Entwickler, Website und Programm-Updates. |

Rechtsklick auf ein Plugin (oder die markierten Plugins): **Aktualisieren** – installiert sofort –, **Update erzwingen** (installiert auch ein aktuelles Plugin neu), **Als aktualisiert markieren** (für ein von Hand aktualisiertes Plugin: die angebotene Version gilt als installiert; bei einem Plugin, dessen Dateien keine Version tragen, heißt der Eintrag **Aktuelle Version von der Quelle übernehmen**), *Quellseite öffnen*, *Plugin-Ordner öffnen* (im laufenden Total Commander, sonst im Explorer), *Quelle festlegen …*, **Notiz …** (eine kurze Bemerkung neben dem Namen), *Diese Version überspringen* (nur diese Version wird ausgeblendet) und **Plugin ignorieren (nie aktualisieren)**. Ein ignoriertes Plugin bleibt abgeblendet und mit *ignoriert* in der Liste; es wird nicht geprüft, nicht angehakt und nicht aktualisiert, bis du *Plugin nicht mehr ignorieren* wählst. Jede dieser Aktionen lässt sich im selben Menü zurücknehmen (*Überspringen aufheben*, *Markierung „aktualisiert“ aufheben*), und der Filter **Benutzerdefiniert** zeigt, bei welchen Plugins du sie angewendet hast. Das Menü **Extras** enthält *Plugins neu einlesen* (F5), *Total-Commander-Konfiguration wählen …*, *Plugin-Ordner öffnen*, **Plugin-Liste exportieren (.md) …** (Strg+E: die Plugins, die Suche und Filter zeigen, als Markdown-Tabellen mit installierter und verfügbarer Version, Status, Quellen-Link und deinen Notizen; ein Fenster lässt vorher die Spalten und die Sortierung wählen), *Alle Updates auswählen* / *Auswahl aufheben* sowie *Alle Gruppen aufklappen* / *Alle Gruppen zuklappen*.

TCplup merkt sich Position und Größe seines Fensters. Das Programm erscheint auf Deutsch, wenn Windows auf Deutsch eingestellt ist, sonst auf Englisch. Es folgt dem hellen oder dunklen Windows-Design (oder der Einstellung von Total Commander, siehe *Design*) und der Akzentfarbe.

## Stilles Update über die Kommandozeile

`TCplup.exe --autoupdate` läuft ohne Fenster: Es liest die Plugin-Liste, sucht neue Versionen und installiert jedes veraltete Plugin, mit den in `TCplup.json` gespeicherten Optionen (Plugin-Liste, Update-Modus, …; mit `"downloadOnly": true` in dieser Datei wird nur heruntergeladen, nicht installiert), und beendet sich dann. Ignorierte und übersprungene Plugins bleiben unberührt, *Update erzwingen* wird nicht angewendet. Gedacht für geplante Aufgaben und Skripte (Aufgabenplanung, Chocolatey-/Scoop-Update-Skripte). Der Exit-Code ist `0`, wenn alles gut ging, `1`, wenn ein Plugin fehlschlug, und `2`, wenn keine Total-Commander-Konfiguration gefunden wurde.

## Gut zu wissen

- **Der Total Commander kann weiterlaufen.** Ein Plugin in Benutzung lässt sich nicht überschreiben; TCplup benennt die alte Datei um (`*.tcplup-old`) und legt die neue an ihre Stelle, die alten Dateien werden beim nächsten Start gelöscht. Für die neuen Versionen den Total Commander neu starten.
- **Ein Ordner, ein Eintrag.** Ein Plugin, das die `wincmd.ini` in zwei Schreibweisen desselben Ordners führt (Junction, virtuelles Laufwerk …), erscheint nur einmal. Echte Kopien in verschiedenen Ordnern bleiben getrennt und zeigen ihren Ordner.
- **Deine Einstellungen bleiben.** Vorhandene `.ini`-Dateien im Plugin-Ordner werden nie überschrieben.
- **Sicher installiert.** Archive mit Pfaden außerhalb des Plugin-Ordners werden abgelehnt, eine fehlgeschlagene Installation wird zurückgenommen, und ein Download mit falscher Prüfsumme wird nicht installiert.
- **Versionsnummern werden verglichen, nicht geraten.** `2.2.3` und `2.23` oder `2.0.0.4` und `2.04` gelten als dieselbe Version. Eine Seite, die älter ist als die installierten Dateien, wird nicht als Update angeboten.
- ZIP-Archive werden direkt installiert (ein ZIP, das Windows nicht entpacken kann, z. B. mit Deflate64, wird mit 7-Zip entpackt, falls installiert). Für **7z**- und **RAR**-Archive (manche Plugins werden so veröffentlicht) braucht TCplup [7-Zip](https://www.7-zip.org) (gefunden im `PATH`, in Programme oder in Scoop); ohne 7-Zip zeigt das Plugin *für dieses Archiv wird 7-Zip benötigt*.
- Nicht jeder Eintrag auf ghisler.com verweist direkt auf ein Archiv. TCplup folgt Links auf eine GitHub-Releases-Seite (dann wird das neueste Release genutzt) und auf eine Download-Seite (dann wird das erste dort verlinkte ZIP, 7z oder RAR genommen). Namen werden ohne angehängtes „plugin“ oder „plug“ verglichen, daher findet `sftpplug` den Eintrag *SFTP* und `cloudplugin` den Eintrag *Cloud*.
- Plugins ohne Quelle zeigen *keine Quelle gefunden*. Ein nicht gefundenes Plugin wird nach 7 Tagen erneut gesucht, oder sofort, wenn sein Name in der Liste der neuesten Plugins von totalcmd.net auftaucht. Plugins, die auf GitHub (oder einer anderen Seite) liegen, lassen sich von Hand mit ihrer Quelle versehen. GitHub erlaubt ohne Anmeldung 60 Anfragen pro Stunde, das reicht für einige Plugins; bei vielen GitHub-Quellen trage in den Optionen einen *GitHub-Token* ein (5.000 Anfragen pro Stunde).

## Programm-Updates

TCplup aktualisiert sich selbst aus seinen GitHub-Releases: einmal täglich (im Info-Fenster abschaltbar) und auf Wunsch; ein oranger Punkt am ⓘ-Knopf zeigt, dass ein Update vorliegt. Der Download wird nur installiert, wenn seine Signatur stimmt. Mit Scoop weist TCplup nur auf `scoop update tcplup` hin.

## Sprachen

TCplup gibt es auf Englisch, Deutsch, Spanisch, Französisch, Russisch, Ukrainisch, Chinesisch (vereinfacht), Hindi, Portugiesisch, Dänisch, Persisch und Italienisch. Es folgt der Windows-Anzeigesprache; eine andere Sprache wählst du über *Optionen* → *Sprache der Oberfläche* oder mit `"language"` in der `TCplup.json` (zum Beispiel `Persian` oder `fa`; `auto` folgt Windows, `tc` der Sprache von Total Commander – auch als Eintrag *Wie Total Commander*).

Die Texte sind in `TCplup.exe` eingebaut; eine einfache `.lng`-Datei in einem Ordner `Languages` neben der exe ersetzt sie oder fügt eine Sprache hinzu. Die Vorlage `Template.lng` für eine neue Sprache hängt an jedem Release.

Korrekturen und neue Übersetzungen von Muttersprachlern sind sehr willkommen – schick sie bitte als [Issue](https://github.com/naderi/tcplup/issues) in diesem Repository.

## Lizenz

Freeware – frei nutzbar, aber **nicht zum Verkauf**. Siehe [LICENSE](LICENSE).

## Unterstützung

Wenn TCplup dir Zeit spart, kannst du die Entwicklung auf Ko‑fi unterstützen. ☕

<a href='https://ko-fi.com/N7N123QIX0' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

---

© 2026 [Ali Naderi](https://github.com/naderi) · [digitalent.dev](https://digitalent.dev/de/)
