# Merge-Workflow for Git

to be translated into english

Hinweis für den Workflow damit sowas nicht passiert.

- im eigenen branch entwickeln (Kontext: team-branch)

- vor jedem push, der viele Änderungen beinhaltet, ein mal lokal mvn clean install und die EvaToolApp im InteliJ mal starten

- Alles muss funktionieren und die Anwendung soll starten

- vor jedem merge in den dev muss man:

    * git checkout dev
    * git pull
    * (für Super-Sicherheit) mvn clean install
    * git checkout <team-branch, den man reinmergen will>
    * git pull (zur Sicherheit, dass die Team-Mitglider in der Zwischenzeit nichts neues gepushed haben.)
    * git merge dev (Kontext: team-branch)
    * Konflikte ggf. beheben !!!
    * merge commiten git commit -a -m "<commit-message>" (noch nicht pushen!!!)
    * mvn clean install
    * Die Anwendung starten (EvaToolApp)
    * Wenn alles funktioniert ist es schon sehr gutes Zeichen
    * git push (Kontext: team-branch)
    * Damit seit ihr sehr sicher, dass es nach dem merge in dev weiterhin funktionieren soll.

- erts jetzt kann man den merge in den dev machen

    * git checkout dev
    * git pull (zur Sicherheit, dass andere Kommitlitonen in der Zwischenzeit nichts neues gepushed haben.)
    * git merge <team-branch> --no-ff
    * Es sollte keine Konflikte mehr geben, weil ihr diese schon oben behoben habt.
    * merge commiten (nicht puschen !!!)
    * mvn clean install
    * Die Anwendung starten (EvaToolApp)
    * Damit seit ihr auch sehr sicher, dass wenn alles bis hierhin erfolgreich war, auch nach dem push die GitHub-Action nichts "böses" sagt :slight_smile:
    * git push
    * GitHub web Seite öffnen, den dev branch auswählen und abwarten bis die GitHub-Action ein grünes Licht gibt.
    * Wenn dann noch etwas schiefgelaufen ist, werde ich überrascht sein. Aber dann musst man sich die Ausgaben von GitHub-Action anschauen und versuchen es zu lösen.

- erst jetzt!!! kann man in den main mergen

TBD

