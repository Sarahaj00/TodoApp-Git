# TodoApp

TodoApp ist eine einfache Anwendung zur Verwaltung von Aufgaben.
Das Projekt dient dem praktischen Erlernen der Versionsverwaltung mit Git im Rahmen der Software-Engineering-Übung 4.

## Szenario 1: Ein neues Projekt erstellen

**Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?**
Das Working Directory ist der Ordner, in dem wir die Dateien bearbeiten. Die Staging Area ist ein Zwischenbereich, in dem wir vormerken, welche Änderungen in den nächsten Commit kommen. Das Repository (der versteckte .git-Ordner) enthält alle bisherigen Commits, also die gespeicherte Versionsgeschichte.

**Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?**
So können wir selbst auswählen, was in einen Commit kommt. Wir müssen nicht immer alle Änderungen auf einmal speichern, sondern können zusammengehörige Änderungen gemeinsam committen. Dadurch bleibt die Historie übersichtlich.

**Welche Informationen werden in einem Commit gespeichert?**
Ein Commit speichert den Stand der Dateien zu diesem Zeitpunkt (Snapshot), eine eindeutige ID (Hash), Autor mit E-Mail, Datum und Uhrzeit, die Commit-Nachricht und einen Verweis auf den vorherigen Commit.

## Szenario 2: Änderungen nachvollziehen

**Was zeigt git diff an?**
git diff zeigt die Unterschiede zwischen dem Working Directory und der Staging Area, also alle Änderungen, die schon gemacht, aber noch nicht mit git add vorgemerkt wurden. Hinzugefügte Zeilen sind mit + markiert, entfernte mit -.

**Worin unterscheiden sich git diff und git diff --staged?**
git diff zeigt nur Änderungen, die noch nicht in der Staging Area sind. git diff --staged zeigt die Änderungen, die bereits mit git add vorgemerkt sind und beim nächsten Commit gespeichert werden. Nach git add ist die Ausgabe von git diff deshalb leer, während git diff --staged dieselben Änderungen anzeigt.

**Warum sind aussagekräftige Commit-Nachrichten wichtig?**
Sie machen die Historie nachvollziehbar. Man sieht später in git log, was in welchem Schritt geändert wurde und warum, ohne jeden Commit einzeln öffnen zu müssen. Das hilft bei der Fehlersuche, beim Zurückgehen zu einem früheren Stand und bei der Zusammenarbeit im Team.

## Szenario 3: Einen Fehler rückgängig machen

**Was ist der Unterschied zwischen git restore und git restore --staged?**
git restore <datei> verwirft die Änderungen im Working Directory und stellt die Datei auf den Stand des letzten Commits zurück. git restore --staged <datei> nimmt eine Datei nur wieder aus der Staging Area heraus. Die Änderungen in der Datei bleiben dabei erhalten, sie sind dann nur nicht mehr für den nächsten Commit vorgemerkt.

**Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?**
Alle Änderungen, die seit dem letzten Commit gemacht und noch nicht committet wurden, gehen unwiderruflich verloren, weil Git sie nirgends gespeichert hat. Bereits committete Inhalte bleiben dagegen erhalten.

## Szenario 4: Ein neues Feature entwickeln (Branching)

**Warum verwendet man Branches?**
Ein Branch ist eine eigene Entwicklungslinie. Man kann darauf Änderungen machen, ohne die Hauptversion zu verändern. So bleibt main lauffähig, während an neuen Funktionen oder Fehlerkorrekturen gearbeitet wird, und mehrere Leute können parallel an verschiedenen Dingen arbeiten.

**Was passiert mit den Dateien beim Wechsel zwischen Branches?**
Git passt das Working Directory an den Stand des gewählten Branches an. Dateien, die sich unterscheiden, werden automatisch ausgetauscht. In unserem Fall steht in todo.txt auf feature-priorities die Liste mit Prioritäten, auf main wieder die ursprüngliche Liste.

**Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?**
Die stabile Version bleibt unverändert, unfertiger Code landet nicht versehentlich in main, Änderungen lassen sich einzeln prüfen und bei Bedarf wieder verwerfen, und später können sie gezielt mit einem Merge übernommen werden.