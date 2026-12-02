# Zusammenarbeit

## Problemstellung: Gemeinsamer Code

Wenn ihr in einem Projekt zu zweit oder mehr arbeitet, habt ihr gemeinsamen Code, den alle gleichzeitig ändern und testen wollen, ohne die Arbeit der anderen zu überschreiben. Wie geht das?

Es gibt diverse Tools und Workflows dafür, teure und kostenlose, komplexe oder einfache.&#x20;

**Empfehlung für dieses Modul:**

* **OneDrive** plus temporäre CSS-Dateien plus gute Absprache. Dies bietet keine totale Sicherheit gegen Überschreiben und die Synchronisierung mit OneDrive dauert immer einige Sekunden, aber dies ist sehr einfach und recht verlässlich.

Weitere Möglichkeiten:

* Dateien manuell z.B. per Teams **hin und her kopieren**: Ist möglich, aber mühsam, und die Ordner-Struktur wird nicht automatisch korrekt übernommen.
* Extensions in VS Code, z.B. "**Live Share**" und zum Testen "**Live Server**". Die beiden arbeiten leider nicht gut zusammen und "Live Share" macht oft Probleme. Daher eher nicht empfohlen, aber ihr könnt es ausprobieren.
* Gemeinsame **Code-Verwaltung mit Git**: Ist der Standard für grössere Projekte, jedoch recht komplex und synchronisiert nicht sofort oder automatisch.

## Workflow mit **OneDrive** plus eigener CSS-Datei

1. Erstellt das Projekt auf OneDrive und teilt es miteinander.
2. Besprecht, wie ihr sicherstellt, dass nicht beide gleichzeitig an der gleichen Datei arbeiten.
   * Erstellt zuerst zusammen ein `template.html`, welches eine HTML-Grundstruktur plus Header, Navigation, leeres `<main>` und Footer enthält. Kopiert diese Datei dann für alle geplanten Seiten (index.html, unterseite-xy.html...).
   * Bei HTML-Dateien könnt ihr euch nun leicht absprechen, wer aktuell an welcher arbeitet und wer nicht.
   * Bei einer zentralen CSS-Datei ist das schwieriger: Sie wird oft von beiden (fast) gleichzeitig bearbeitet. Eine Möglichkeit sind temporäre CSS-Dateien für weitere Team-Mitglieder:
     1. Die 1. Person kann an der Haupt-Datei (z.B. `styles.css`) arbeiten, die 2. (oder 3.) Person erstellt für sich eine temporäre zusätzliche Datei (z.B. `temp-styles.css` oder `temp-mein-name.css`) und arbeitet darin.
     2. In allen HTML-Dokumenten bindet ihr im `<head>` zuerst die `styles.css`, danach die `temp-styles.css` ein.
     3. Immer wenn die 2. (oder 3.) Person etwas fertig hat, könnt ihr zusammen den Code aus `temp-styles.css` an sinnvolle Stellen in `styles.css` rein kopieren und dann aus `temp-styles.css` löschen.
     4. Das `temp-styles.css` kann bei Projektabschluss gelöscht werden, wenn alles in die Haupt-CSS transferiert ist; danach müssen die Links in den HTML-Dateien entfernt werden.

## **🛠️** Aufgabe

Wähle ein Gegenüber und probiere diesen Workflow einmal aus:

* Gemeinsames Projekt auf OneDrive.
* 2 HTML-Dateien mit Grundgerüst erstellen.
* 2 CSS-Dateien wie oben beschrieben erstellen und in den HTML-Dateien verlinken.
* Sprecht euch ab, wer in welcher Datei arbeitet und fügt ein paar Tags (HTML) und ein paar Regeln (CSS) ein. Testet dann im Browser und schaut, ob ihr auch die Änderungen der anderen Person in eurem Browser seht.
* Kopiert die 2 CSS zusammen, löscht die temporäre Datei und entfernt den Link aus den HTML-Dateien.
