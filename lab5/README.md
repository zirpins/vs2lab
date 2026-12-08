# **Labor 5** - Mutex-Koordination mit logischen Lamport-Uhren

Im fünften Labor steht die Koordination von Prozessen im Mittelpunkt. Konkret
wird ein Algorithmus für den wechselseitigen Ausschluss (engl. *Mutual
Exclusion*, kurz **Mutex**) bei kritischen Sektionen behandelt.

Die gezeigte Variante setzt (einfache) *logische Uhren* ein, um eine eindeutige
Reihenfolge von Anfragen und Genehmigungen für den Eintritt in eine *kritische
Sektion* zu schaffen. Der Algorithmus wurde zuerst von *Leslie Lamport* entwickelt
und stellt eine Erweiterung seines *total geordneten Multicast* dar.

Sie untersuchen den Algorithmus zunächst und erweitern ihn dann. Allgemeine
**Ziele** dieses Labors:

- Eigenschaften und Anwendungen logischer und physikalischer Uhren erkennen
- Wechselseitigen Ausschluss anhand eines voll verteilten Ansatzes verstehen
- Mit Absturzausfällen in partiell synchronen Systemen umgehen

## 1. Vorbereitung

### 1.1. Software installieren

Für diese Aufgabe werden keine neuen Installationen benötigt. Sie arbeiten in der
Umgebung aus den vorherigen Aufgaben (optimalerweise Visual Studio Code mit dem
Dev Container, in dem Redis bereits installiert ist). Wir brauchen aber wieder
eine laufende Redis-Instanz. Der Redis-Server wird wie folgt gestartet:

```bash
redis-server
```

Außerhalb des Dev Containers orientieren Sie sich zur Einrichtung an der
[Beschreibung im VS2Lab README](../README.md#222-redis-erst-ab-aufgabe-2).

### 1.2. Projekt aktualisieren

Aktualisieren Sie die Kopie des VS2Lab-Repositorys auf Ihrem Arbeitsrechner (alle Beispiele für Linux/Mac):

```bash
cd ~/git/vs2lab # angenommen hier liegt das vs2lab Repo
git add . # ggf. eigene Änderungen vormerken
git commit -m 'update' # ggf. eigene Änderungen per Commit festschreiben
git checkout main # Branch auswählen (falls nicht schon aktiv)
git pull # aktualisieren
```

Bei Problemen siehe Troubleshooting im [VS2Lab README](../README.md#25-tipps-und-troubleshooting).

### 1.3. Python-Umgebung installieren

Wechseln Sie in das Verzeichnis des Repositorys. In Visual Studio Code tun Sie dies bitte im Dev Container (d.h. Sie führen für den Ordner `vs2lab` vorher „Reopen in Container“ aus). Im Container liegt das Repository unter `/workspaces/vs2lab`; verwenden Sie dort diesen Pfad statt `~/git/vs2lab`. Die Umgebung hat sich gegenüber den vorherigen Aufgaben nicht geändert. Führen Sie `pipenv install` aus, falls Sie dies noch nicht getan haben oder die Pipfile durch das Update geändert wurde:

```bash
cd ~/git/vs2lab # angenommen hier liegt das vs2lab Repo
pipenv install
```

### 1.4. Beispielcode für diese Aufgabe

Wechseln Sie auf Ihrem Arbeitsrechner (bzw. im Dev Container) in das Unterverzeichnis dieser Aufgabe:

```bash
cd ~/git/vs2lab # angenommen hier liegt das vs2lab Repo
cd lab5/mutex
```

## 2. Beispiel: Implementierung des Lamport-Mutex-Algorithmus

Als Startpunkt des Labors dient die Implementierung konkurrierender Peer-Prozesse
eines Systems mit wechselseitigem Ausschluss im Verzeichnis `vs2lab/lab5/mutex`.
Hier sind zwei Skripte interessant:

- `process.py` ist die eigentliche Implementierung der Peers.
- `doit.py` organisiert mehrere Peers als Mutex-Anwendung.

Die Struktur der Implementierung ähnelt Aufgabe 4.

### Mutex-Peers `process.py`

Die Klasse `Process` verwendet wieder das `lab_channel`-Framework, [das wir schon aus
Aufgabe 2
kennen](https://github.com/zirpins/vs2lab/tree/main/lab2#221-kommunikation-per-lab_channel).
Hier wird *Redis* als Message-Oriented-Middleware verwendet. Alle Prozesse melden
sich an der Gruppe `proc` an, die vom zentralen Channel abgefragt werden kann.

Prozesse führen die Hauptschleife aus, in der sie periodisch in eine gemeinsame
kritische Sektion eintreten und sich dabei untereinander abstimmen. Dabei wird
jedem Prozess ein zufälliges Verhaltensmuster zugeordnet. Neben aktiven Prozessen,
die um die kritische Sektion konkurrieren, existieren passive Prozesse, die sich
lediglich an der Koordination beteiligen.

Alle Prozesse verfügen jeweils über eine logische Uhr, die bei eigenen Aktivitäten
oder beim Empfang von Nachrichten angepasst wird. Prozesse verfügen zudem über
eine Warteschlange (Queue) zur Anordnung von Nachrichten zum Ein- und Austritt
aus der kritischen Sektion, die nach ihren logischen Zeitstempeln geordnet sind.

#### Nachrichten

Die Prozesse tauschen Nachrichten der Form `(Zeitstempel, Prozess-ID, Typ)` aus.
Der Typ ist `ENTER` (Anfrage zum Eintritt in die kritische Sektion), `ALLOW`
(Genehmigung) oder `RELEASE` (Austritt aus der kritischen Sektion). `ENTER` und
`RELEASE` gehen an alle anderen Prozesse, `ALLOW` nur an den jeweils Anfragenden.
Die Warteschlange ist nach Zeitstempel und bei gleichem Zeitstempel nach
Prozess-ID sortiert. Die Prozess-IDs sind Zeichenketten (Strings) und werden
auch so verglichen (z.B. `'10'` vor `'9'`). Da alle Prozesse gleich vergleichen,
bleibt die Reihenfolge eindeutig.

Die genaue Funktion entnehmen Sie bitte der kommentierten Implementierung.

### Mutex-Anwendung `doit.py`

Das zweite Skript nutzt die Implementierung von Peer-Prozessen zum Aufbau eines
Mutex-Systems mit simuliertem Knotenausfall. Hierzu können die Größe des
Adressraums in Bit (`m`, Standard 8) und die Anzahl der Peers (`n`, Standard 4)
als Kommandozeilenparameter angegeben werden (`doit.py [m n]`). Es muss
`2 <= n <= 2^m` gelten.

Das Skript verwendet wieder das [Python-`multiprocessing`-Modul](https://docs.python.org/3/library/multiprocessing.html),
um die Peers als separate Prozesse per `spawn` zu starten, was auch unter Windows
funktioniert. Zwei Barrieren (`Barrier`) sorgen dafür, dass zuerst alle Prozesse am
Channel angemeldet und dann alle Peers initialisiert sind, bevor sie ihre Arbeit
beginnen.

### Starten des Systems

`doit.py` baut im aktuellen Zustand ein P2P-System aus koordinierten Prozessen
auf. Jeder Peer ist zufällig *aktiv* oder *passiv*; sind zufällig alle Peers
passiv, tritt niemand in die kritische Sektion ein (starten Sie das System dann
neu). Der Ein- und Austritt der kritischen Sektion wird auf der Konsole
ausgegeben (`CS <- Proc-N` bzw. `CS -> Proc-N`).

Nach 10 Sekunden simuliert das Skript den Absturz eines zufällig gewählten
Prozesses durch dessen Terminierung. Das voll verteilte Mutex-System kann dann
nicht mehr zu einer Einigung kommen und bleibt stehen; die Peers melden dann
alle 3 Sekunden einen Timeout beim Empfang (`timed out on RECEIVE`) mit ihrer
lokalen Warteschlange. Durch Deaktivierung (Auskommentieren) der Terminierung
können Sie das Mutex-System kontinuierlich bei der Abstimmung beobachten.

Das System läuft endlos und wird mit Strg-C beendet. Dabei erscheinen in allen
Prozessen Meldungen zum Abbruch (`KeyboardInterrupt`).

Einen Test führt man wie folgt aus (Beispiel für Linux/Mac OS; nicht
vergessen, vorher Redis zu starten):

```bash
cd ~/git/vs2lab/lab5/mutex # angenommen hier liegt das vs2lab Repo
pipenv run python doit.py
```

Mit zwei Parametern lassen sich `m` und `n` vorgeben, z.B. für 4 Bit und
3 Peers:

```bash
pipenv run python doit.py 4 3
```

## 3. Aufgabe

Sie sollen nun den Mutex-Algorithmus erweitern.

### 3.1. Übersicht

Aktuell kann der Algorithmus nicht mit Absturzausfällen umgehen. Das System
bleibt beim Ausfall eines Prozesses nach kurzer Zeit stehen.

Die Aufgabe besteht in der Erweiterung des Mutex-Algorithmus zur Maskierung von
Absturzausfällen. Das System soll trotz des simulierten Ausfalls eines Prozesses
kontinuierlich weiterarbeiten.

### 3.2. Aufgabe und Anforderungen kurz und knapp

- Erweitern Sie das Skript `process.py` so, dass es Absturzausfälle anderer
  Teilnehmer bemerkt (woran kann man dies erkennen?).
- Ändern Sie den Koordinationsmechanismus dann so ab, dass ausgefallene Prozesse
  ignoriert werden.
- Durch die zufallsbedingte Ausführung des Systems können sich vielfältige
  Situationen ergeben. Führen Sie das Skript mehrfach aus, um die
  Stabilität zu testen. Stellen Sie insbesondere sicher, dass Ihre Lösung für
  Prozesse mit aktiven und passiven Verhaltensmustern gleichermaßen funktioniert.
- Verwenden Sie Log-Ausgaben, die die Funktionsweise Ihres Systems zeigen.

### 3.3. Tipps

- Beobachten Sie zunächst das System ohne Änderungen. Die Konsole zeigt Meldungen
  ab dem Level INFO; in der Datei `vs2lab.log` im Verzeichnis `lab5/mutex` finden
  Sie zusätzlich die DEBUG-Meldungen (z.B. jeden Nachrichtenempfang).
- Die Verhaltensmuster der Peers und der abstürzende Peer werden zufällig
  gewählt. Testen Sie daher mit unterschiedlichen Gruppengrößen (z.B.
  `doit.py 4 3`) und führen Sie jede Variante mehrfach aus.
- Prozess-IDs sind Zeichenketten (Strings), keine Zahlen. Beachten Sie dies beim
  Vergleichen, Sortieren und Adressieren von Prozessen.
- Die Wartezeit von 10 Sekunden in `doit.py` vor dem simulierten Absturz hat
  einen Grund: Zu diesem Zeitpunkt müssen alle Peers gestartet sein. Bei einer
  sehr kurzen Wartezeit hängt das System bereits beim Start.
- `doit.py` leert beim Start die Redis-Datenbank. Nach fehlerhaften Abläufen
  können alte Nachrichten oder Zustände im Channel zu Problemen führen; beenden
  Sie dann alle Prozesse und starten Sie `doit.py` neu, im Zweifel auch den
  Redis-Server.

### 3.4. Abgabe

Laden Sie den kompletten Code vor dem Abgabetermin als Zip-Archiv in ILIAS hoch. Die Abgabe erfolgt dann durch persönliche Abnahme im Labortermin (Zeitslot über den ILIAS-Buchungspool); ohne Upload erfolgt keine Abnahme. Bei der Abnahme muss jedes Gruppenmitglied den Code erklären können. Den Abgabetermin finden Sie im Ablaufplan.
