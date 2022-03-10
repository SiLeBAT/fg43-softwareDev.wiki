# Deprecated?

For more extensive tickets it is recommended to use the following commit-review workflow.

# 1 Vorbereitungsphase

Braches erstellen

* Ticket branch von _develop_ erstellen: _story/123_
* Branch auf GerritHub pushen: `git push origin --set-upstream HEAD:story/123`

# 2 Entwicklungsphase

Entwickeln -> Committen -> Reviewen

* Loop
    * Nach jeder zusammenhängende Änderung während des Entwicklungsprozesses einen commit auf _story/123_ machen. Die einzelnen Commits müssen keinen funktionierenden Code enthalten sondern stellen den Work in Progress dar. Der Code sollte aber kompilierbar sein.
    * In der commit message kurz für den Reviewer beschreiben was sich geändert hat.
    * Commit pushen: `git push origin HEAD:refs/for/story/123`
    * Reviewer auf GerritHub festlegen (Der Reviewer kann jetzt, muss aber nicht mit dem Review anfangen)
* End Loop (Reviews und pushes können parallel erfolgen => Coder muss nicht auf den Reviewer warten um weiterzuentwickeln)
* Nach dem letzten Commit das Ticket auf ZenHub nach Review schieben und den Reviewer assignen. Spätestens jetzt muss der Reviewer mit den Reviews anfangen.

# 3 Finale Phase (nachdem alle reviews durch sind)

Squashen und Submitten

* Pull auf _develop_
* Alternative 1: Alle commits squashen mit `merge --squash`
    * Neuen branch von _develop_ erstellen: _squash/123_
    * Auf _squash/123_ die story mergen: `git merge --squash story/123` (dies ersetzt den Rebase, da der Ziel-Branch frisch von develop kommt)
    * Merge Konflikte beseitigen und schauen ob alles ok ist.
    * Stagen und dann committen: `git commit` (dies ist sozusagen die Fortsetzung des merge)
* Alternative 2: Manuell bestimmen was gesquasht werden soll mit `rebase --interactive`
    * Neuen branch von _story/123_ erstellen: _squash/123_
    * _squash/123_ auf _develop_ rebasen: `git rebase --interactive develop` (mit dem rebase kann flexibler gesquashed werden, z.B. können commits zu 
mehreren tickets zusammengefasst werden)
    * Merge Konflikte beseitigen.
    * Stagen und rebase fortsetzen: `rebase --continue`
* Commit message anpassen: In der Message stehen erst einmal alle Kommentare der einzelnen Commits von Phase 2. Hier kann man sich die für das Ticket relevanten rauspicken und hat noch einmal einen Überblick was man alles gemacht hat.
* Auf _develop_ pushen: `git push origin HEAD:refs/for/develop`
* Auf GerritHub submitten: Ein Review ist nicht mehr nötig, der Coder kann also die Änderung gleich submitten und schauen ob alles auf dem QA Server funktioniert.

# 4 Aufräumphase

Nach einer Weile oder gleich kann der Branch auf _story/123_ auf GerritHub und GitHub gelöscht werden:

* Auf GerritHub den neuesten Commit von _story/123_ submitten. Gerrit schlägt jetzt vor gleich alle Parent commits mit zu mergen, das ist toll, also ja klicken.
* Jetzt wo alles submitted ist kann man den Branch _story/123_ auf GerritHub löschen.
* Dann muss man noch den Branch _story/123_ auf GitHub löschen.
* Dann kann man auch gleich sein lokales Repo aufräumen und die 2 Branches _story/123_ und _squash/123_ löschen.

# Vorteile

* Kleine Reviews
* Fokussiertes Entwickeln kleiner Teilaspekte des Tickets
* Automatisch Sicherung des Entwicklungsprozesses auf GerritHub
* Kontinuierliche Reviews. Der Reviewer kann sich seine Zeit besser einteilen, da er schon während des Entwicklungsprozesses reviewen kann
* Fehlentscheidungen können frühzeitig vom Reviewer erkannt und korrigiert werden
* Der Entwickler hat jederzeit den Überblick was er wann gemacht hat und kann unproblematisch Änderungen rückgängig machen
* Der zusätzliche Branch auf GerritHub (_story/123_) kann jederzeit während des Entwicklungsprozesses mit Jenkins gebaut und auf einem Server getestet werden.