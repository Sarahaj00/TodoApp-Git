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