
# TodoApp - Meine Aufgabenliste (Layout-Version)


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

## Szenario 5: Das neue Feature integrieren (Merge)

**Was passiert bei einem Merge?**
Beim Merge führt Git die Änderungen eines Branches in einen anderen zusammen. Haben sich beide Branches seit der Abzweigung weiterentwickelt, erstellt Git einen Merge-Commit mit zwei Vorgängern, der beide Entwicklungslinien verbindet. In unserem Fall wurden die Priorisierungs-Änderungen aus feature-priorities in main übernommen.

**Was versteht man unter einem Fast-Forward-Merge?**
Ein Fast-Forward-Merge ist möglich, wenn der Zielbranch seit der Abzweigung keine eigenen neuen Commits bekommen hat. Dann setzt Git den Branch-Zeiger einfach auf den neuesten Commit des anderen Branches vor, ohne einen Merge-Commit zu erzeugen. Bei uns war das nicht möglich, weil main inzwischen einen eigenen Commit hatte, deshalb entstand ein Merge-Commit.

**Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?**
Ein Branch ist nur ein Zeiger auf einen Commit. Alle seine Commits gehören nach dem Merge zur Historie von main und gehen deshalb nicht verloren. Mit git branch -d wird nur der Zeiger entfernt. Git verweigert das Löschen, wenn der Branch noch nicht gemergt ist.

## Szenario 6: Einen Merge-Konflikt lösen

**Wann entsteht ein Merge-Konflikt?**
Ein Merge-Konflikt entsteht, wenn zwei Branches dieselbe Stelle einer Datei unterschiedlich geändert haben und Git nicht entscheiden kann, welche Version gelten soll. In unserem Fall wurde die Überschrift in README.md auf feature-layout und auf main verschieden verändert.

**Wie kennzeichnet Git widersprüchliche Änderungen?**
Git schreibt beide Varianten in die Datei und markiert sie mit <<<<<<< HEAD, ======= und >>>>>>> Branchname. Zwischen <<<<<<< und ======= steht die Version des aktuellen Branches, zwischen ======= und >>>>>>> die Version des einzufügenden Branches. Mit git status werden solche Dateien als both modified angezeigt.

**Wie kann ein Merge-Konflikt aufgelöst werden?**
Man öffnet die Datei, entscheidet sich für eine Version oder kombiniert beide, löscht die Markierungen und speichert. Danach markiert man die Datei mit git add als gelöst und schließt den Merge mit git commit ab.

## Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

**Wie funktioniert git revert?**
git revert <commit> erzeugt einen neuen Commit, der die Änderungen des angegebenen Commits genau umkehrt. Die ursprüngliche Änderung bleibt in der Historie erhalten, ihre Wirkung wird aber wieder aufgehoben.

**Warum wird beim Revert ein neuer Commit erzeugt?**
Git verändert bereits vorhandene Commits nicht, sondern hängt nur neue an. Durch den neuen Commit bleibt die Historie vollständig und nachvollziehbar, und man sieht, dass und warum ein Fehler zurückgenommen wurde. Das ist besonders wichtig, wenn die Commits schon mit anderen geteilt wurden.

**Was ist der Unterschied zwischen git revert und git reset?**
git revert macht einen Commit durch einen neuen Gegen-Commit rückgängig und lässt die Historie unverändert. git reset verschiebt dagegen den Branch auf einen früheren Commit und entfernt dadurch spätere Commits aus der Historie. Bei bereits veröffentlichten Commits ist revert deshalb sicherer, weil es die Historie anderer nicht durcheinanderbringt.

## Szenario 8: Änderungen vorübergehend sichern (Stashing)

**Wozu dient git stash?**
git stash legt die aktuellen, noch nicht committeten Änderungen in einem Zwischenspeicher ab und setzt das Working Directory auf den Stand des letzten Commits zurück. Die Änderungen gehen dabei nicht verloren und können später wieder angewendet werden.

**Wann ist Stashing sinnvoll?**
Wenn man mitten in der Arbeit ist und kurzfristig den Branch wechseln oder etwas anderes erledigen muss, z. B. einen dringenden Fehler beheben, die unfertigen Änderungen aber noch nicht committen möchte.

**Was ist der Unterschied zwischen git stash apply und git stash pop?**
Beide stellen die gesicherten Änderungen wieder her. git stash pop entfernt den Eintrag danach aus der Stash-Liste, git stash apply lässt ihn dort stehen, sodass man die Änderungen z. B. auf mehreren Branches anwenden kann.

## Szenario 9: Mit einem Remote-Repository arbeiten

**Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?**
Das lokale Repository liegt auf dem eigenen Rechner, und man kann damit auch ohne Internet committen. Ein Remote-Repository liegt auf einem Server, z. B. bei GitHub, und dient als gemeinsame Ablage, über die mehrere Personen ihre Arbeit austauschen können.

**Worin unterscheiden sich git fetch und git pull?**
git fetch lädt neue Commits vom Remote-Repository herunter, verändert aber weder den aktuellen Branch noch die Dateien im Working Directory. git pull macht zuerst ein fetch und führt die Änderungen danach in den aktuellen Branch zusammen (merge).

**Was passiert bei git push?**
git push überträgt die lokalen Commits des aktuellen Branches an das Remote-Repository, sodass andere sie dort sehen und abholen können. Es wird nur abgelehnt, wenn im Remote-Repository neuere Commits liegen, die man lokal noch nicht hat.

## Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

**Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**
Jeder arbeitet auf einem eigenen Branch in einem eigenen lokalen Repository. Über ein gemeinsames Remote-Repository tauschen sie ihre Arbeit mit push und pull aus. Fertige Funktionen werden danach in main zusammengeführt.

**Welche Aufgabe haben Pull Requests bzw. Merge Requests?**
Ein Pull Request ist eine Anfrage, die Änderungen eines Branches in einen anderen, meist main, zu übernehmen. Andere Teammitglieder können die Änderungen vorher ansehen, kommentieren und freigeben (Code Review). So fallen Fehler früh auf, und es ist nachvollziehbar, wer was geändert hat.

**Warum sollte der Hauptbranch möglichst stabil bleiben?**
main ist die Version, auf der alle aufbauen und die ausgeliefert wird. Wenn dort unfertiger oder fehlerhafter Code liegt, ist die Arbeit aller im Team gestört. Deshalb wird neuer Code zuerst auf eigenen Branches entwickelt und geprüft und erst danach übernommen.