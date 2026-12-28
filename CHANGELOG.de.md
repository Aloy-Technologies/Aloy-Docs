# Aloy Changelog

Was sich in jedem Aloy-Release geändert hat, das neueste zuerst.

## v0.8.2 — 2026-12-28

Donna versteht die Slack-Nachrichten, die du ihr schickst.

Nutze **Send to Donna** bei einer Slack-Nachricht, und Donna legt sie am richtigen Account ab und notiert,
was als Nächstes zu tun ist. Wie bisher kommen nur die Nachrichten zu Aloy, die du auswählst.

### Neu

- **Donna findet den Account.** Sie schaut in die Nachricht, auf die Person, die sie geschrieben hat, und in
  deinen Kontext. Wenn nicht klar ist, um welchen Kunden es geht, fragt sie dich.
- **Kontext für interne Nachrichten.** Das Fenster von **Send to Donna** hat ein neues, freiwilliges Feld:
  **Context**. Nutze es, wenn eine Nachricht den Kunden nicht nennt, zum Beispiel "Acme, Verlängerung im März".
- **Tasks aus einer Nachricht.** Bittet die Nachricht um etwas, erstellt Donna dafür bis zu drei Tasks. Ein
  Admin wählt, ob sie das sofort tut, vorher fragt oder nie tut. Jede Nachricht, die sie auf Tasks liest,
  kostet 1 Credit. Warnungen bleiben kostenlos.

### Geändert

- **Add to Aloy hat zwei Listen.** Wähle die Art des Ortes und dann den Eintrag. Die Suche ist jetzt in der
  zweiten Liste: Öffne sie und tippe einen Teil des Namens. Wenn Donna dich nach dem Account fragt,
  funktioniert ihre Liste genauso, und deine Wahl zählt, sobald du auf **Confirm** klickst.

### Behoben

- **Bei schlechter Verbindung erscheint nicht mehr die Einrichtung.** Wenn Aloy sich beim Start nicht
  verbinden kann, sagt es das und bietet **Try again** an. Sobald du wieder online bist, geht es von selbst
  weiter.
- **Ein zurückgeholtes Issue bleibt.** Ein geschlossenes Issue, das du aus dem Archiv geholt hast, war nach
  der nächsten Nacht wieder weg. Jetzt beginnt die Zeit bis zum automatischen Archivieren von vorn, wenn du
  es zurückholst.
- **Feature Requests bleiben in deiner Firma.** Aloy schreibt den Thread eines Feature Requests nicht mehr in
  einen Slack-Channel, den eine andere Firma lesen kann, auch wenn sie erst später dazukam.

## v0.8.1 — 2026-12-28

Aloy sagt dir, wann ein Kunde dich braucht, und warum.

Aloy liest jetzt die neuen Nachrichten deiner Kunden und zeigt Warnungen, Zusagen und gute Zeichen in
ihren genauen Worten. Donna bringt dir jede offene Frage in einer Nachricht, und nichts geht von selbst
an einen Kunden.

### Neu

- **Warnungen in den Worten deines Kunden.** Wenn ein Kunde vielleicht geht, unzufrieden ist oder das
  Vertrauen verloren hat, siehst du die genauen Worte, die Person und einen Link zur Nachricht. Wenn
  Aloy nicht sicher ist, fragt es zuerst **Please check**. Der Owner des Accounts erfährt einmal von
  einer ernsten Warnung, in den Slack-Channels, die ein Admin bestätigt hat. Aloy liest die
  Nachrichten, die ab dieser Version ankommen.
- **Vibe, Risk und Health, mit den Gründen.** Ein Account zeigt in drei Zahlen, wie es dem Kunden geht,
  mit einer Linie über bis zu 12 Monate und den Worten hinter jeder Änderung. Die Personen zählen nach
  ihrer **Buying role**. Eine Zahl, die Aloy nicht kennt, bleibt unbekannt. Nutze alle drei in Listen und
  Segmenten.
- **Wer bei einem Kunden wichtig ist.** Der Tab **Humans** zeigt die Personen nach ihrem Einfluss. Die
  größere **Relationship map** zeigt jede Person bei ihrer Health und wie sie sich in 30 oder 90 Tagen
  bewegt hat.
- **Zusagen an Kunden.** Wenn du „Wir beheben das bis Freitag.“ schreibst, hält Aloy die Zusage mit
  Datum und Owner fest. Sie ist gehalten, wenn der Kunde Bescheid weiß, nicht wenn die Arbeit fertig ist.
- **Donna's message.** Alle Fragen zu deinen Kunden an einem Ort, die ernstesten zuerst, auch
  Zugriffsanfragen, Ankündigungen und Memories, die auf ein Ja warten. Ein Admin wählt die Zeiten, die
  Tage und was darin steht. Du kannst eigene Zeiten wählen oder sie ausschalten. Sie kostet keine Credits.
- **Gespräche und private Slack-Nachrichten.** Lade das Transkript eines Gesprächs hoch oder beantworte
  drei Fragen, und Aloy findet die Warnungen und deine Zusagen. In Slack holen **Send to Donna** und
  **Add to Aloy** eine Nachricht, die du wählst. Aloy sagt vorher, wer sie lesen kann.
- **Check-ins und Verlängerungen.** Der Owner eines Accounts erfährt, wann ein Check-in oder ein
  Strategiegespräch fällig ist, und 90 Tage vor der Entscheidung über die Verlängerung. Ein Admin legt
  fest, wie oft, auch für ein Segment.
- **SLA-Ziele.** Aloy misst die erste Antwort, die nächste Antwort, das Nachfassen und die Lösung in
  deinen Geschäftszeiten und warnt dein Team, bevor ein Ziel abläuft.
- **Ein neues Issue, das sortiert ist.** Aloy setzt Priorität, Issue type und Team, wenn die Worte des
  Kunden klar sind. Deine eigene Wahl gilt immer mehr. Ein Admin bestätigt die Slack-Channels für
  Triage, Alerts und Notfälle und wählt für jeden Teammate eine Vertretung.
- **Richtige Accounts und Contacts.** Führe zwei Accounts oder zwei Contacts zusammen, teile einen
  Account, setze einen übergeordneten Account, archiviere einen Account, markiere einen Kunden als
  verloren oder lösche die Daten einer Person endgültig. **Records to check** listet jeden Absender, den Aloy nicht zuordnen konnte.

### Geändert

- **Eine neue Kundennachricht öffnet sofort ein Issue** oder gehört zum Issue ihres Threads. Die Seiten
  **Needs triage** und **Issue Groups** gibt es nicht mehr: Ein Issue kann Child Issues haben, und eine
  gemeinsame Antwort geht an alle ihre Kunden. Unterhaltungen, die vorher gewartet haben, stehen unter
  **Messages to place**.
- **Die Suche liest den ganzen Text deiner Artikel,** auch in deinem Kundenportal, und zeigt die Stelle.
- **Eine Änderung in Slack zählt.** Das Issue zeigt den neuen Text. Nimmt der Kunde einen Satz zurück,
  endet seine Warnung.
- **Du siehst, wer einen Wert gesetzt hat.** Ein kleines Symbol dahinter sagt, warum, und ein Admin kann
  festlegen, wer eine Custom property ändern darf.
- **Der Trash behält Einträge 90 Tage,** nicht 30 (bei Accounts 14).

### Behoben

- **E-Mail.** Eine E-Mail, die zweimal ankommt, steht einmal da, und eine mit sehr langer ID kommt an.
  Deine Antwort aus deinem eigenen Postfach ist deine Antwort am Issue, wenn die Support-Adresse in Kopie
  ist.
- **Slack.** Jeder Channel bekommt einen Broadcast einmal. Die Fenster und der Post zu einem neuen Issue
  funktionieren auch in einem großen Workspace.
- **Issues und Listen.** Ein archiviertes Issue bleibt, wie es ist. Lange Listen öffnen schneller, und ein
  Tag stimmt auch bei der Zeitumstellung.
- **Donna.** Eine Session sagt, wenn eine Antwort entfernt wurde. Die Sicherheitsprüfung liest auch den
  Betreff eines Issues und die Nachrichten hinter dem Brief eines Accounts.

## v0.8.0 — 2026-12-27

Eine Ansicht für jeden Eintrag, klare Farben und Settings, die auf dich warten.

Issues, Tasks, Projects, Feature requests und Artikel öffnen sich jetzt in derselben Ansicht über
den ganzen Bildschirm. Farbe hat in der ganzen App eine feste Bedeutung, und Donna hat ein Panel,
das neben deiner Arbeit bleibt.

### Neu

- **Eine Fokusansicht für alle Einträge.** Ein Issue, ein Task, ein Project, ein Feature request
  und ein Artikel öffnen sich im selben Layout: die wichtigsten Felder in der Titelzeile, die
  Liste oder Queue links, rechts ein Panel, dessen Breite du änderst, und die Aktionen im Menü
  **•••**.
- **Ein Archiv ohne Ablauf.** Wenn du ein Issue entfernst, archiviert Aloy es. Es verschwindet
  vom Board und aus den Listen, behält seine Nachrichten und Links, und du findest es unter
  **Archived**. Es wird nie durch Zeitablauf gelöscht. Stelle es wieder her, um zu antworten oder
  eine Notiz zu schreiben. Einmal am Tag archiviert Aloy auch die Issues, die länger geschlossen
  sind als die Zeit unter **Settings › General**: 60 Tage, bis du sie änderst.
- **Dein Status.** Unten in der Sidebar siehst du dein Foto und deinen Status. Wähle **Set to
  away**, wenn du kurz weg bist; dein Team sieht das, bis du **Back online** wählst. Dasselbe
  Menü öffnet dein Profil und deine Benachrichtigungen.
- **Fehler und Wünsche direkt aus der Sidebar.** **Report a Bug** und **Request a Feature**
  öffnen unsere Formulare, und das Buch-Symbol öffnet die Dokumentation auf Deutsch oder
  Englisch.
- **Sieh, an wen eine E-Mail ging.** Eine neue Kunden-E-Mail in einem Issue zeigt die Adressen,
  an die sie gesendet wurde.
- **Attio beim Einrichten.** Du kannst Attio wählen, wenn wir nach deinem CRM fragen.

### Geändert

- **Eine Kundennachricht bringt ein Issue zurück zu On you, in jedem Kanal.** Slack, E-Mail und
  Formulare verhalten sich jetzt gleich. Eine Antwort auf ein geschlossenes Issue öffnet es
  wieder, auch per E-Mail. Ein Issue in New oder On hold kommt zurück, wenn jemand aus deinem
  Team schon geantwortet hat. Eine automatische Antwort, zum Beispiel eine Abwesenheitsnotiz,
  verschiebt nichts.
- **Settings ändern sich nur, wenn du speicherst.** Eine Leiste mit **Save changes** und
  **Discard** erscheint, solange etwas nicht gespeichert ist, und Aloy fragt nach, bevor du die
  Seite verlässt. Das gilt auch für Schalter, Rollen, Bilder und Slack-Channels. Ein Tool
  trennst du in der **Danger zone** am Ende seiner Seite.
- **Farbe hat eine feste Bedeutung.** Sie zeigt einen Status, die Art eines Eintrags oder das
  Logo eines Tools, und ein Status hat auf jeder Seite dieselbe Farbe. Ein Account oder eine
  Person behält in jeder Liste dieselbe Farbe. Hinweisboxen in Artikeln sind auch im Dark Mode
  gut lesbar.
- **Views und Filter stehen in einer Zeile.** Das ist bei Issues, Accounts, Contacts, Tasks,
  Projects und Segments gleich. Die neue Issue-Karte auf dem Board zeigt den Account, den
  Contact, die SLA-Zeit, das Alter und die Quelle. Wähle Karten mit einer Checkbox aus und
  ändere sie zusammen.
- **Das Donna-Panel bleibt neben der Seite.** Es verdeckt nie deine Arbeit und bleibt offen oder
  geschlossen, so wie du es verlassen hast. Öffne oder schließe es mit seinem Button oder der
  Taste **]**.
- **Donna nennt einen Link nur, wenn er aus einer Quelle kommt.** Jeder Link und jede
  E-Mail-Adresse stammt aus einer Unterhaltung, einem Artikel oder einer Seite, die sie gelesen
  hat. Ohne Quelle lässt sie die Angabe weg.
- **Integrations zeigt jedes Tool als Karte** mit seinem Logo und seinem Status.
- **Die Einrichtung sagt, wann ein Workspace genügt.** Nutze einen Workspace, wenn dasselbe Team
  dieselben Kunden betreut.
- **Der Browser-Tab zeigt das Aloy-Icon ohne Hintergrund,** in Schwarz oder Weiß passend zu
  deinem Browser.

### Behoben

- **Keine Nachricht geht verloren, wenn kurz etwas schiefgeht.** Wenn Aloy eine E-Mail oder
  Slack-Nachricht eines Kunden nicht sofort speichern konnte, konnte sie fehlen. Aloy nimmt sie
  jetzt beim nächsten Versuch an, und sie erscheint genau einmal. Ein Broadcast zeigt jetzt immer
  die neueste Antwort einer Person.
- **Kundenworte bleiben in deinen eigenen Channels.** Wenn du ein Issue oder eine Anfrage in
  Slack besprichst, bietet und nutzt Aloy jetzt nur Channels, die allein deine Firma lesen kann.
- **Ein Issue, das du schließt, hat eine Schließzeit.** Einem Issue, das auf dem Board oder in
  der Fokusansicht geschlossen wurde, fehlte sie, deshalb war seine Lösungszeit leer. Ein
  älteres geschlossenes Issue bekommt den Zeitpunkt seiner letzten Änderung.
- **Pick from Slack zeigt nur dein eigenes Team.** Gäste und Personen anderer Firmen in geteilten
  Channels sind nicht mehr in der Liste, so lädst du keinen Kunden aus Versehen ein.
- **Ein Problem auf einer Seite leert nicht mehr die ganze App.** Die Seite oder das Panel zeigt
  eine kurze Meldung mit einem Button für einen neuen Versuch, und der Rest von Aloy bleibt
  nutzbar.
- **Ein zweiter Klick auf eine Property schließt ihre Liste.** Vorher ging die Liste sofort
  wieder auf.

## v0.7.7 — 2026-12-17

Seiten laden ohne lange Wartezeit, und E-Mails aus einer Google-Gruppe sind sauber.

### Behoben

- **Seiten warten nicht mehr 10 Sekunden, wenn viele Teile gleichzeitig laden.**
  Manchmal zeigte eine Seite in Aloy einige Teile erst nach 10 Sekunden, und
  eine Seite im Kundenportal konnte einen Fehler zeigen. Aloy liefert jetzt alle
  Teile einer Seite sofort.
- **E-Mails aus einer Google-Gruppe zeigen die Fußzeile der Gruppe nicht mehr.**
  Wenn deine Support-Adresse eine Google-Gruppe ist, endete jede E-Mail in Aloy
  mit dem Text „To unsubscribe from this group…“. Deine Kunden sehen diesen Text
  nie, darum entfernt Aloy ihn jetzt aus neuen E-Mails.

## v0.7.6 — 2026-12-16

Eigene Domains sind schneller eingerichtet.

### Behoben

- **Record 2 einer eigenen Domain erscheint in etwa einer Minute.** Nachdem du
  eine eigene Domain hinzugefügt hast, erstellt Aloy den zweiten CNAME-Eintrag
  jetzt sofort, und er erscheint von selbst auf der Seite. Vorher konnte das
  bis zu 5 Minuten dauern, und du musstest die Seite neu laden.

## v0.7.5 — 2026-12-16

Eine kleine Korrektur in den Workspace-Einstellungen.

### Behoben

- **Die Workspace-Einstellungen zeigen die Adresse des Help Centers.**
  Settings › Workspace › General hat für den Workspace-Slug eine alte Adresse
  gezeigt. Jetzt steht dort die Adresse deines Help Centers, zum Beispiel
  `deinteam.portal.usealoy.com`.

## v0.7.4 — 2026-12-16

Dein Help Center, eine öffentliche Roadmap und Support-E-Mail in Aloy.

Jeder Workspace hat jetzt ein Help Center und eine öffentliche Roadmap, die deine Kunden
öffnen können, und Support-E-Mail kommt in Aloy an und geht von Aloy aus. Die Knowledge Base
und Feature requests haben neue Seiten, und du kannst Fotos und Logos hochladen.

### Geändert

- **Dein Help Center ist live.** Jeder Workspace hat ein Help Center unter
  `{workspace}.portal.usealoy.com`. Es zeigt deine veröffentlichten Artikel, deine Kunden
  können sich anmelden und die Artikel nur für Kunden lesen, und es hat ein Kontaktformular
  und ein Formular für Feature requests. Admins richten es in Settings › Portal ein: den
  Schalter für das ganze Portal und für jeden Teil, das Logo, das Favicon, die Schriften, die
  Links und die Sprachen. Die festen Texte des Help Centers erscheinen in sieben Sprachen.
- **Das Help Center auf deiner eigenen Domain.** Ein Admin kann es auf einer Subdomain deiner
  Firma zeigen, zum Beispiel `help.deinefirma.de`: Öffne Settings › Portal › General, wähle
  **Manage** neben **Custom domain** und lege die zwei CNAME-Einträge an, die Aloy zeigt. Aloy
  zeigt den Status der Domain und ihres Zertifikats, prüft die Domain jeden Tag und sagt den
  Admins per E-Mail Bescheid, wenn sie nicht mehr funktioniert.
- **Wähle, welche Contacts sich anmelden können.** Jeder Contact hat die Property Portal
  access: Enabled, Disabled oder Not set. Ein Contact mit einem Account kann sich sofort
  anmelden; setze Enabled für jeden anderen Contact oder Disabled, um einen zu stoppen. Jede
  Änderung erscheint auf der Timeline des Contacts.
- **Eine neue Knowledge Base.** Artikel erscheinen in einer Tabelle mit Filtern. Ein Teammate
  kann einen Artikel prüfen, bevor er veröffentlicht wird, ein Artikel kann Public oder
  Customers only sein, und Collections können andere Collections enthalten. Donna kann eine
  Übersetzung entwerfen, und eine Übersetzung zeigt Outdated, wenn sich das Original ändert.
  Gaps (vorher: Voids) gruppiert die Fragen, die kein Artikel beantwortet.
- **Eine Roadmap.** Product hat eine neue Seite Roadmap: ein Board mit fünf Stages, Areas und
  den Feature requests zu jedem Item, mit ihrer gewichteten Nachfrage und ihren Belegen. Die
  eingeschalteten Areas erscheinen auf deiner öffentlichen Roadmap, wo Kunden abstimmen und
  Items folgen. Ein Verschieben nach Done liefert ein Item aus, und Donna entwirft eine
  Ankündigung an die Kunden, die danach gefragt haben. Du prüfst sie und sendest sie; nichts
  geht von selbst raus.
- **Eine neue Seite Feature requests.** Jede Anfrage zeigt ihre gewichtete Nachfrage, die
  Accounts und die Kundennachrichten, die den Wunsch belegen. Verknüpfe eine Nachricht eines
  Issues als Beleg, führe Anfragen zusammen, besprich eine Anfrage mit einem Team in einem
  internen Slack-Channel und sieh mögliche Duplikate. Die Status sind New, Backlog,
  In progress, Done und Archived, und eine Anfrage kann einen Owner haben.
- **Support-E-Mail in Aloy.** Mail zwischen deinem Workspace und deinen Kunden hat eine eigene
  Adresse, `dein-slug@inbox.usealoy.com`. Leite deine Support-Adresse dorthin weiter: Jede neue
  E-Mail öffnet ein Issue, und deine Antworten gehen von Aloy aus. Sie teilt sich keinen
  Absender mit Aloys eigener E-Mail, damit ein Problem mit der einen die andere nicht in den
  Spam bringt.
- **Fotos und Logos hochladen.** Lade dein Profilfoto, das Workspace-Logo und das
  Organization-Logo hoch. Jeder Upload funktioniert gleich: Ziehe, füge ein oder wähle eine
  Datei, sieh die erlaubten Typen und Größen und schneide ein Bild zu, wo nötig. Das
  Portal-Logo und das Favicon können eine dunkle Version haben.
- **Das Workspace-Logo erscheint überall:** in der Sidebar, in den Workspace-Menüs, in Settings
  und auf den Organization-Seiten. Ein Workspace ohne Logo zeigt seine Initialen.
- **Schriftvorschau.** Jede Schrift in den Schriftmenüs des Portals zeigt ein kurzes Beispiel
  in dieser Schrift.
- **Schnellere Seiten.** Ein Issue öffnet mit weniger als der Hälfte der Daten von vorher, die
  Issue-Liste lädt etwa ein Viertel weniger, und große Listen von Accounts und Contacts laden
  ihre Properties mit weniger Anfragen.
- **Expansion ist pausiert.** Der Bereich Expansion und der Tab Expansion eines Accounts sind
  ausgeblendet, während wir sie verbessern. Deine Expansion-Daten bleiben.

### Behoben

- **E-Mail-Antworten bleiben in ihrem Issue.** Wenn ein Kunde auf eine Antwort deines Teams
  geantwortet hat, konnte Aloy ein neues Issue öffnen. Aloy findet das Issue jetzt über die
  Antwortadresse und die Thread-Header.
- **Support-E-Mail über eine Google Group.** Wenn Google die E-Mail eines Kunden „über" deine
  Gruppe weiterschickt, liegt das Issue jetzt beim Kunden, und deine Antwort geht an ihn.
- **Workflow-Antworten auf E-Mail-Issues** gehen jetzt an den Contact des Issues, mit „Re:" und
  dem Betreff des Issues.
- **Slack-Connect-Channels öffnen wieder Issues.** Aloy verknüpft einen Channel, den du mit
  einer anderen Firma teilst, jetzt mit dem Account dieser Firma, damit seine Nachrichten
  Issues öffnen.
- **Die Einrichtung eines Slack-Channels ist nur für deine Teammates.** In einem geteilten
  Channel bekommt eine Person der anderen Firma die Einrichtungskarte nicht mehr.
- **Übersetzungen der Knowledge Base speichern wieder** für eine neue Sprache.
- **Clear in einer Auswahl speichert wieder** auf den Seiten und in den Tabellen von Contacts
  und Accounts.
- **Ein bezahltes Upgrade bleibt.** Während ein Upgrade auf seine Zahlung wartet, lehnt Change
  plan ein neues Downgrade ab und sagt, warum.
- **Der Trial-Rückblick** zeigt Beispiele nur aus den Workspaces, in denen du Teammate bist.

## v0.7.3 — 2026-12-10

Neue Seiten für Support, Tasks, Projects und People, und eine schnellere App.

Support, Tasks, Projects und People haben ein neues Design. Teammates haben
jetzt Expertise, Working hours und Time off, und SLA-Timer zählen nur noch
deine Business hours. Außerdem öffnet Aloy schneller, und viele kleine Fehler
sind behoben.

### Geändert

- **Ein neuer Support-Bereich.** Issues nutzen dieselbe Seite wie Accounts und
  Contacts, mit einem Board- und einem Table-Layout in jeder gespeicherten
  Ansicht. Filtere, sortiere, gruppiere und wähle Issues aus, ändere viele auf
  einmal und mache ein Löschen für ein paar Sekunden rückgängig. Gruppiere das
  Board nach Assignee, Priority, Account Health oder einer anderen Property,
  und ziehe eine Karte in eine andere Zeile, um sie zu ändern.
- **Spalten setzen den Status.** Die Spalte eines Issues (New, On you,
  On customer, On hold, Closed) setzt seinen Status. Priority erscheint als
  P0 Urgent, P1 High, P2 Normal und P3 Low. Wenn du als Erste oder Erster auf
  ein Issue ohne Assignee antwortest, wird es dir zugewiesen.
- **Focus mode für Issues.** Ein geöffnetes Issue füllt den Bildschirm, links
  steht deine Queue. Drücke J und K für das nächste und das vorige Issue und
  Esc, um zurückzugehen. Donna ist in der rechten Leiste, und Reply sendet in
  deinem Namen an den Kanal des offenen Tabs. Du erstellst und bearbeitest
  Issues im Panel rechts.
- **Issue tags, Account labels und Contact labels.** Jede Liste steht für sich
  in Settings › Tags & labels, mit einer von acht Farben. Question types heißen
  jetzt Issue types. Die Tags auf Accounts sind entfernt; deine Tags bleiben
  in der Liste Issue tags.
- **Neue Seiten Tasks und Projects.** Tasks und Projects haben je eine Seite in
  der Sidebar, mit Nummern (T-12, P-4), derselben Liste wie Accounts und Issues
  und Focus mode. Du erstellst sie im Panel rechts. Ein Task kann Subtasks
  haben, ein Project gruppiert seine Tasks nach Phase, und ein Fälligkeitsdatum
  kann eine Uhrzeit haben.
- **Eine neue People-Seite.** People zeigt deine Teammates mit Verfügbarkeit,
  Rolle, Teams, Expertise und Ortszeit. Admins legen die Liste der
  Expertise-Bereiche an und verschieben im Tab Disabled die offene Arbeit eines
  deaktivierten Teammates zu anderen Teammates.
- **Working hours und Time off.** Jeder Teammate setzt Working hours und
  Time off in Settings › Profile › Preferences. Die Auswahl beim Zuweisen
  zeigt, wer verfügbar ist.
- **Business hours.** Admins setzen sie in Settings › Workspace › General.
  SLA-Timer zählen jetzt nur Business hours. Ein neuer Workspace startet mit
  Montag bis Freitag, 09:00 bis 17:00.
- **Contacts.** Bearbeite die Properties eines Contacts direkt, wie bei einem
  Account. Ein neuer Contact hat einen Vornamen und einen Nachnamen, gespeichert
  so, wie du sie eingibst.
- **Aloy lädt schneller.** Die erste Seite lädt etwa halb so viel wie vorher,
  und lange Listen kommen als viel kleinerer Download. Wenn eine Seite nicht
  lädt, sagt Aloy das und zeigt einen Reload-Button.
- **Ein Reply-Entwurf bleibt.** Der Text im Antwortfeld eines Issues bleibt beim
  Neuladen der Seite, bis du ihn sendest oder löschst.
- **Browser-Tabs nennen den Workspace,** zum Beispiel „Contacts · Acme Support".
- **Settings.** Eine Settings-Seite scrollt nur einmal, der gewählte Tab hat die
  farbige Linie, und ein Wert, den du nicht ändern kannst, zeigt ein Schloss.

### Behoben

- **Alle Issues.** Board, Tabelle, Suche und Zähler umfassen jedes Issue.
  Vorher sah ein Workspace mit mehr als 500 Issues nur die neuesten 500.
- **Fälligkeitsdaten.** Der Tag, den du als Fälligkeitsdatum wählst, wird in
  jeder Zeitzone so gespeichert.
- **Fehlgeschlagenes Laden.** Wenn eine Liste nicht lädt, sagt die Seite das
  und bietet „Try again" an, statt „No tasks yet" oder einer 0.
- **Lange Namen** von Accounts, Contacts, Teams, Projects und Teammates
  überlappen nicht mehr und schieben keine Buttons mehr aus dem Bild.
- **Teams.** Du kannst wieder einen Teammate zu einem Team hinzufügen, und ein
  neues Team behält seinen Lead als Mitglied.
- **Deaktivierte Teammates** bekommen keine neuen Tasks, Issues, Projects oder
  Accounts mehr. Ihre aktuelle Arbeit bleibt bei ihnen, bis du sie neu
  zuweist.
- **Contact-E-Mail.** Wenn ein retired oder gelöschter Contact die E-Mail schon
  hat, sagt Aloy dir das. Die E-Mail eines Contacts muss eine E-Mail-Adresse
  sein.
- **Workspaces.** Ein Workspace kann nicht den Namen eines anderen Workspaces
  deiner Organization bekommen, und ein Account zeigt nur die Labels seines
  eigenen Workspaces.

## v0.7.2 — 2026-12-01

Kleine Verbesserungen an der Login-Seite und der Einladungs-E-Mail.

### Geändert

- **„What's new in Aloy" listet Releases.** Die Login- und die Sign-up-Seite
  zeigen eine Zeile pro Release: die Version, das Datum und eine kurze
  Zusammenfassung. Wähle ein Release aus, um die vollständigen Release Notes
  auf der Aloy-Website zu lesen.
- **Die Einladungs-E-Mail zeigt das Aloy-Logo.** Vorher stand dort der Name
  als Text.

### Behoben

- Die Liste „What's new in Aloy" zeigt keine Formatierungszeichen mehr.

## v0.7.1 — 2026-12-01

Korrekturen an Setup, Einladungen und neuen Workspaces.

Wir haben sie bei den ersten Sign-ups mit v0.7.0 gefunden. E-Mails von Aloy
kommen jetzt von einer Aloy-Adresse.

### Geändert

- **E-Mails von Aloy kommen von einer Aloy-Adresse.** Einladungen,
  Benachrichtigungen für Collaborators und Anmelde-E-Mails kommen von
  `noreply@mail.usealoy.com`, und eine Antwort erreicht unser Support-Team.
- **Eine neue Einladungs-E-Mail.** Sie nennt, wer dich eingeladen hat und
  wozu, hat genau einen Button und sagt, mit welcher E-Mail-Adresse du dich
  anmeldest.
- **Zeitzone per Eingabe finden.** Gib im Setup und in den Settings eine Stadt
  oder eine Zeitverschiebung ein. Ohne Suchtext zeigt die Liste eine Stadt für
  jede gängige Zeitverschiebung.
- **Personen beim Erstellen eines Workspace hinzufügen.** Das Panel
  New workspace listet die Personen deiner Organisation. Wähle die Personen
  und ihre Rolle aus: Sie bekommen Zugriff, sobald der Workspace erstellt ist.

### Behoben

- Der Profil-Schritt im Setup nennt jetzt das Konto, mit dem du dich
  angemeldet hast, und eine Anmeldung mit Slack übernimmt dein Slack-Foto.
- Die Einladungsseite hat genau einen Button Continue und funktioniert mit
  jeder Anmeldemethode, nicht nur mit Google.
- Im Panel New workspace füllt das Namensfeld nicht mehr das ganze Panel.
- Unter Organization › Members bleiben die Spaltenüberschriften sichtbar,
  während das Panel Invite offen ist.

## v0.7.0 — 2026-12-01

Donna, Account Health, Credits und ein neues Sign-up.

Donna antwortet jetzt in deinen AI sessions, Account Health zeigt, wer bei
jedem Account wichtig ist, und du kannst Aloy mit Credits bezahlen. Das
Sign-up ist neu: Melde dich mit Google, Microsoft oder Slack an. Sobald wir
dein Unternehmen freigegeben haben, führt dich das Setup durch deine
Organisation, deinen ersten Workspace und dein Team.

### Neu

- **Donna antwortet in einer AI session.** Sie liest deinen Workspace
  (Accounts, Issues, Contacts, Segments, Feature Requests und die
  Wissensdatenbank), zeigt bei der Arbeit, was sie gerade liest, und nennt
  ihre Quellen. Sie ändert nichts und sendet nichts: Eine Antwort an einen
  Kunden ist ein Entwurf am Issue. Jede Anfrage zeigt, wie lange Donna
  gearbeitet hat und wie viele Credits sie kostet (1, 4 oder 12). An der
  Kostengrenze einer Anfrage macht Donna als neue Aktion weiter, und du kannst
  sie stoppen. Bei 60 Credits fragt sie vorher, und ein Admin kann diese Zahl
  senken.
- **Memory an vier Stellen.** Account Memory, Contact Memory, deine eigenen
  Präferenzen für Donna und Workspace Memory, die Admins für das ganze Team
  pflegen. Donna liest sie und schlägt neue Memory-Einträge vor, die du
  freigibst.
- **Help improve Donna.** Unter Workspace › General › Donna wählt ein Admin,
  ob Aloy die Daten des Workspace nutzen darf, um Donna zu verbessern. Die
  Option ist standardmäßig an, und die Daten bleiben in der EU.
- **Account Health.** Setze für jeden Account einen Health-Score, oder lass
  Aloy ihn aus den Personen berechnen, mit denen du sprichst: aus Vibe, Risk
  und Buying role jedes Contacts. Scores bekommen Labels (Healthy, At risk,
  Urgent), die du in Segments nutzen kannst, und einen Workflow-Trigger
  „Score changed".
- **Relationship map.** Der Tab Humans eines Accounts ordnet jede Person nach
  Einfluss und Health an, zeichnet ein, wer an wen berichtet und wer
  zusammenarbeitet, und zeigt, wie die Chemie ist. Wähle Retire für eine
  Person, die das Unternehmen verlassen hat: Sie bleibt 90 Tage auf der Karte
  und zählt nicht mehr für Health.
- **Signals.** Trage bei einem Contact einen Anruf, ein Meeting oder ein
  Ereignis ein, das Aloy nicht sehen kann, und bewerte es als Positive,
  Neutral oder Risk.
- **Mit Microsoft oder Slack anmelden.** Neben Google kannst du dich mit einem
  Geschäfts- oder Schulkonto von Microsoft oder mit Slack anmelden. Nimm bei
  jeder Anmeldung dieselbe Methode. Bei Microsoft schickt dir Aloy eventuell
  zuerst einen Link, um deine E-Mail-Adresse zu bestätigen.
- **Setup nach der Freigabe.** Vier Schritte: dein Profil, deine Organisation
  (Name, Zeitzone, Sprache und Join with a verified domain), dein erster
  Workspace und Einladungen für dein Team. Deine 14-tägige Testphase startet
  mit 1.000 Credits, sobald du das Setup abschließt.
- **Ein Slack-Channel mit dem Aloy-Team für jede Organisation.** Jedes
  Mitglied kann jederzeit beitreten, über **Settings** → **Organization** →
  **General** → **Join on Slack**. Slack schickt die Einladung per E-Mail, und
  die Zeile zeigt ihren Status.

### Geändert

- **Aloy mit Credits bezahlen.** **Billing** hat ein neues Layout: dein
  Guthaben nach Quelle und wann es abläuft, dein Plan mit **Change plan**,
  eine Credit history, die du filtern kannst, und deine Rechnungen. Jedes
  Mitglied kann ein Abo abschließen, solange es keinen bezahlten Plan gibt,
  und Extra Credits kaufen. Einen bezahlten Plan ändern Owner und Admins der
  Organisation. Zahlungsseiten öffnen sich in einem neuen Tab. Ein jährliches
  Upgrade gibt dir die Credits für den Rest des Monats sofort. Billing zeigt,
  wie du eine fehlgeschlagene Zahlung behebst. Wird eine Zahlung erstattet,
  laufen die Credits ab, die sie bezahlt hat, und eine offene
  Kartenrückbuchung pausiert die Workspaces, bis sie endet.
- **Sign-up, Login und Bewerbung sind neu.** Die Bewerbung ist eine einzige
  Seite und fragt nur nach dem Namen deines Unternehmens und ein paar
  Antworten. Während wir sie prüfen, kannst du dem gemeinsamen Slack-Channel
  mit unserem Team beitreten: Slack schickt dir die Einladung per E-Mail, und
  die Seite zeigt, wann du beigetreten bist. Mit der Freigabe öffnet sich Aloy
  sofort.
- **Beitreten.** Nachdem du eine Einladung angenommen hast, prüfst du dein
  Profil, und Aloy öffnet deinen Workspace. Eine Person ohne Workspace wählt
  Workspaces und sendet eine Anfrage für alle; Admins entscheiden in
  **Access requests** über jeden Workspace einzeln. Admins können eine Person
  auch ohne Workspace einladen und eine entfernte Person erneut einladen.
- **Settings.** Jede Seite gruppiert ihre Einstellungen in Blöcken und hat
  dieselbe Breite. Ein Admin der Organisation ohne Workspace öffnet die
  vollständigen Einstellungen der Organisation. **Settings** →
  **Organization** → **General** zeigt, wo deine Daten gespeichert sind: EU
  (Frankfurt). Der Name der Organisation lässt sich nach dem Setup nicht mehr
  ändern.

### Behoben

- Billing zeigt die Preise, die die Zahlungsseite berechnet.
- Extra Credits kosten bei einem jährlichen Plan den jährlichen Preis pro
  Credit.
- Ein geplantes Downgrade bleibt bestehen, wenn ein Upgrade nicht bezahlt
  wird.
- Die Seite für pausierte Workspaces nennt eine offene Kartenrückbuchung.
- Credit history zeigt Erstattungen und verlorene Kartenrückbuchungen als
  solche, nicht als abgelaufene Credits.
- Die Slack-Einladung von der Seite zur Prüfung deiner Bewerbung kommt per
  E-Mail an, und die Seite zeigt ihren Status.
- Wenn wir dein Unternehmen freigeben, während die Seite zur Prüfung offen
  ist, zeigt sie sofort **Start Setup**. Vorher konnte sie dunkel werden, bis
  du sie neu geladen hast.

## v0.6.0 — 2026-11-26

Organizations, eine neue Account-Seite und die Expansion Pipeline.

Dein Unternehmen ist in Aloy jetzt eine Organisation, die mehrere Workspaces
enthalten kann und ein gemeinsames Guthaben an Credits hat. Dieses Release
bringt außerdem eine neue Account-Seite, Segments, die immer aktuell sind, die
Expansion Pipeline, neue Settings und ein klareres Layout auf jeder Seite.

### Neu

- **Organizations.** Dein Unternehmen ist jetzt eine Organisation, die mehrere
  Workspaces enthalten kann, zum Beispiel einen für jedes Produkt. Unter
  **Settings** → **Organization** erstellen Admins Workspaces, laden Personen
  mit einer Rolle in der Organisation und Zugriff auf einen oder mehrere
  Workspaces ein, geben Zugriff und entfernen Personen. Der Owner kann die
  Inhaberschaft übertragen. Jedes Mitglied sieht die Workspaces und kann um
  Zugriff auf einen Workspace bitten.
- **Expansion.** Setze bei einem Account Potential (0 bis 100) und ein
  Sales tandem. Die Pipeline zeigt echte Opportunities als Table und als Board:
  Erstelle und bearbeite sie, zieh eine Karte, um ihre Stage zu ändern, wähle
  Keep oder Dismiss für das, was Aloy erkannt hat, und nimm jede Änderung mit
  Undo zurück. Der Tab Expansion eines Accounts listet seine Opportunities.
  Potential hat ein Label (High, Medium oder Low), das du in Segments nutzen
  kannst, und ein Workflow-Trigger „Score changed" läuft, wenn sich Potential
  ändert. Die Territory Map der Expansion Overview braucht Health. Health ist
  noch nicht verfügbar, deshalb zeigt die Overview vorerst einen Platzhalter.
- **Milestones.** Füge einem Account einen Milestone hinzu, mit Datum,
  Kategorie, Auswirkung und Notiz. Milestones erscheinen in Memory und in der
  Timeline des Accounts.
- **Direkt im Account erstellen.** Über das Menü New eines Accounts erstellst
  du in einem Seitenpanel einen Task, ein Issue, einen Contact, einen
  Milestone, einen Memory-Eintrag oder ein Callout.
- **Segments.** Filtere Accounts und Contacts nach einem oder mehreren
  Segments und füge ausgewählte Zeilen einer statischen Liste hinzu.
- **Pins.** Pinne jede Seite im neuen Bereich Pinned der Seitenleiste an. Der
  Breadcrumb ist jetzt ein Menü, über das du zu einem anderen Bereich oder zu
  einer gespeicherten Ansicht springst.

### Geändert

- **Ein Guthaben an Credits.** Alle Workspaces deiner Organisation verbrauchen
  Credits aus einem gemeinsamen Guthaben. **Settings** → **Organization** →
  **Billing** zeigt das Guthaben, wann jede Gruppe von Credits abläuft, und
  den Verbrauch jedes Workspace und jedes Teammitglieds. Owner und Admins der
  Organisation ohne Workspace können Billing ebenfalls öffnen.
- **Sign-up als Organisation.** Beim Sign-up fragt Aloy nach dem Namen deiner
  Organisation und deines ersten Workspace und danach, ob Kolleginnen und
  Kollegen mit deiner E-Mail-Domain automatisch beitreten. Sobald deine
  Organisation aktiv ist, tritt eine Person, die sich mit dieser Domain
  anmeldet, ohne Zugriff auf einen Workspace bei und bittet darum.
- **Dein Workspace steht in der Webadresse,** zum Beispiel
  `app.usealoy.com/acme/home`. Alte Links funktionieren weiter. Wenn du mehr
  als einen Workspace hast, wechselst du über den Namen oben in der
  Seitenleiste zwischen ihnen.
- **Eine neue Account-Seite** mit sieben Tabs: Overview, Timeline, Issues,
  Tasks, Requests, Memory und Humans. Bearbeite jede Property in der Liste
  rechts. Alte Links zu den früheren Tabs öffnen den passenden neuen Tab.
- **Contacts bekommen dieselbe Tabelle wie Accounts,** mit gespeicherten
  Ansichten, Filtern, Sortierung, Gruppierung, Bearbeiten direkt in der Zelle
  und einer Auswahlleiste. Neue Accounts und Contacts legst du in einem
  Seitenpanel an.
- **Segments sind immer aktuell.** Ein dynamisches Segment zeigt, wer in dem
  Moment passt, in dem du es öffnest. Es kann Accounts oder Contacts enthalten
  und Datumswerte relativ zu heute prüfen. Ein Segment öffnet sich als Tabelle
  seiner Mitglieder, und die Seite Segments zeigt eine Liste mit Vorschau. In
  einem großen Workspace laden die Listen der Accounts und Contacts um ein
  Mehrfaches schneller.
- **Dynamische Segments haben keine manuellen Ausnahmen mehr.** Dieses Release
  entfernt alle Einträge, die von Hand hinzugefügt oder ausgeschlossen wurden.
  Um eine feste Gruppe zu behalten, nutze eine statische Liste oder friere ein
  dynamisches Segment ein.
- **Neue Settings** mit eigener Seitenleiste: Organization, Workspace,
  Connections, AI & agents und Personal, dazu eine Suche. Slack, E-Mail und
  Formulare findest du unter **Connections** → **Channels**: Aloy liest einen
  neuen Slack-Kanal erst, wenn du seinen Typ wählst. Die Fragetypen stehen
  unter **Workspace** → **Tags & labels**, das automatische Archivieren unter
  **Workspace** → **General**. Ein Formular kann ein Feature-Request-Formular
  sein. Alte Links zu den Einstellungen öffnen die neuen Seiten.
- **KI-Arbeit ist in Sessions organisiert.** Eine Session hat eine eigene
  Seite, lässt sich über „@" mit Accounts, Issues und anderen Objekten
  verknüpfen und kann archiviert und wiederhergestellt werden. Donna antwortet
  noch nicht.
- **Ein klareres Layout.** Die Navigation, die Seite und das Panel für die
  KI-Arbeit sind getrennte Flächen. Jede Seite hat denselben Kopfbereich,
  dieselben Tabs und dieselben Karten. Der Text ist eine Stufe größer, und
  kleiner grauer Text und die Ränder von Bedienelementen sind besser lesbar.
  Dialoge, Menüs, Bedienelemente und Hinweise funktionieren überall gleich,
  auch mit der Tastatur.
- **Begriffe.** Eine Person in deinem Workspace heißt jetzt „teammate";
  „agent" meint nur noch einen KI-Agenten. Das „Brain" eines Accounts oder
  Contacts heißt jetzt „Memory".
- **Wissensdatenbank und kleinere Änderungen.** Erstelle und bearbeite eine
  Sammlung im Seitenpanel, mach ein Löschen ein paar Sekunden lang rückgängig
  und pinne die Seiten der Wissensdatenbank an. Eine neue Automatisierungsregel
  verlangt einen Filter und passt nicht mehr auf alles.

### Behoben

- „View in Aloy" in einer Slack-Nachricht öffnet das Issue im richtigen
  Workspace. Eine Einladung erneut zu senden funktioniert. Aloy sagt dir, wenn
  es eine Einladungs-E-Mail nicht senden konnte. Gespeicherte Issue-Filter
  bleiben für jeden Workspace einzeln erhalten.
- Unter **Channels** → **Email** verifiziert **Send one for me** die
  Support-Adresse. Wenn du die Standardadresse für den Support entfernst,
  bleiben Absenderformat und Signatur erhalten.
- Ein Workspace, der nach Juli 2026 aktiviert wurde, hat jetzt seine fünf
  Standardspalten im Issues-Board.
- Erfolgs- und Fehlermeldungen erscheinen auf jeder Seite.
- Browser-Tabs nutzen ein einheitliches Titelmuster („Issues — Aloy"), nennen
  Aloy und sind auf Englisch. Die Seite für die Slack-Verbindung und mehrere
  ältere Seiten sind jetzt auf Englisch.

## v0.5.0 — 2026-11-26

Ein neues Workspace-Layout und Properties für deine Datensätze.

Dieses Release bringt ein neues Workspace-Layout und ein einziges Wort für die
Werte, die deine Datensätze beschreiben: Property. Accounts und Contacts
zeigen jetzt nur noch die Properties, die Aloy braucht, und Workflows können
auf jede Property eines Accounts reagieren.

### Neu

- Eine Accounts-Ansicht kannst du nur für dich behalten oder mit dem ganzen
  Workspace oder mit ausgewählten Teams teilen, und du kannst ihr ein Icon
  geben. Wenn du eine geteilte Ansicht änderst, ohne sie zu speichern, bleibt
  die Änderung bei dir, bis du sie speicherst oder verwirfst.
- Die Contacts-Liste kannst du nach den Properties sortieren und filtern, die
  dein Workspace angelegt hat. Du hast dieselben Möglichkeiten wie bei den
  Standard-Properties: Text, Zahlen, Datumswerte, Ja/Nein und Auswahllisten.
  Leere Werte stehen beim Sortieren am Ende.
- Ein Workflow kann starten, wenn sich eine beliebige Property eines Accounts
  ändert, und du kannst ihn auf eine einzelne Property beschränken.
  Workflow-Bedingungen können auch die Properties prüfen, die dein Workspace
  angelegt hat.
- Die Details eines Contacts zeigen seine Slack-User-ID. So siehst du, warum
  Aloy eine Slack-Nachricht dieser Person zugeordnet hat. Partner steht jetzt
  beim Namen und bei der Domain eines Accounts.

### Geändert

- Aloy hat ein neues Layout: links eine Seitenleiste, die du andocken oder
  ausblenden kannst, eine Home-Seite und rechts ein Panel, das die laufende
  KI-Arbeit zeigt. Die Accounts-Seite ist jetzt eine Tabelle wie in einer
  Tabellenkalkulation, die du mit der Tastatur bearbeiten kannst: mit Filtern,
  Sortierung, Gruppierung, einer Auswahl der angezeigten Properties und einer
  Berechnungszeile.
- Aloy nutzt ein einziges Wort für die Werte, die einen Account, einen Contact
  oder ein Issue beschreiben: Property. In Menüs, Einstellungen und Meldungen
  steht jetzt „property", wo vorher „field" stand. Sonst ändert sich nichts.
- Accounts zeigen Status, Typ, Branche, MRR, ARR, Vertragswert,
  Vertragstermine und automatische Verlängerung nicht mehr. Contacts zeigen
  Telefon, Slack-E-Mail, LinkedIn, Zeitzone, Rolle und Einfluss nicht mehr.
  Lege eigene Properties für die Werte an, die dein Team davon nutzt. Ein
  neuer Account fragt nur noch nach dem, was Aloy braucht.
- Den Workflow-Trigger „MRR changed", die MRR-Bedingungen, die
  Workflow-Vorlagen für MRR und Verträge und die MRR-Summe bei Segments gibt
  es nicht mehr. Nutze stattdessen eine eigene Property und den neuen Trigger
  „Account property changed".

### Behoben

- Dezimalzahlen, Datumswerte und Werte mit Datum und Uhrzeit in deinen eigenen
  Properties werden jetzt gespeichert. Die Accounts-Tabelle zeigt die Werte
  deiner eigenen Properties, und Segment-Regeln auf Properties mit
  Mehrfachauswahl finden jetzt die richtigen Accounts. Die Account-Übersicht
  zeigt die richtige Zahl offener Issues.

## v0.4.0 — 2026-10-06

Ein einfacherer Weg, Aloy in Slack zu autorisieren.

Aloy fragt nur noch einmal nach allen Berechtigungen seiner Slack-App. Admins
können diese Autorisierung erneuern, ohne die Verbindung zu trennen.

### Neu

- Admins eines Workspace können Aloy unter Connected Services für den
  verbundenen Slack-Workspace erneut autorisieren. Wenn du die erneute
  Autorisierung abbrichst oder nicht abschließt, bleiben die bestehende
  Verbindung und ihre Kanäle erhalten.

### Geändert

- Wenn du Slack verbindest, muss ein Slack-Admin jetzt mehr Berechtigungen der
  App freigeben als bisher. Slack zeigt vor der Freigabe die vollständige
  Liste.
- Die erneute Autorisierung funktioniert nur für den Slack-Workspace, der schon
  verbunden ist. Um einen anderen Slack-Workspace zu verbinden, trenne zuerst
  die Verbindung.
