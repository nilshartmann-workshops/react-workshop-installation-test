# React Workshop

Dieses Repository enthält den Workspace, in dem wir während des Workshops arbeiten und die Übungen machen.

> [!WARNING]
> **Dieser Stand dient als Test der Installation.** In diesem Stand fehlen noch einzelne npm-Pakete. Mit der Installation prüfen wir, ob sich die Pakete auf den Schulungsrechnern grundsätzlich installieren lassen. Wenn das klappt, stelle ich Anfang des Jahres ein aktualisiertes Repository bereit. Die Installation muss dann vor der Schulung wiederholt werden. Ich gehe nicht davon aus, dass die aktualisierten oder zusätzlichen Pakete dabei Probleme machen.

> [!IMPORTANT]
> Bitte führe die Installationsanleitung unbedingt **einige Tage vor** dem Workshop aus, damit wir sicher sind, dass es keine (unlösbaren) technischen Probleme während der Schulung gibt.

## Gist zum Workshop

Alle wichtigen Links zum Workshop, zum Beispiel das Miro-Board, findest du im Gist zum Workshop. Den Link dazu bekommst du von mir.

Während des Workshops veröffentliche ich dort auch die Aufgabenbeschreibungen. Setz dir den Gist am besten als Lesezeichen.

## Technische Voraussetzungen

Für den Workshop brauchst du:

- **einen Editor oder eine IDE**
  - wenn du bei der Arbeit bereits eine IDE verwendest, die JavaScript und TypeScript unterstützt, kannst du diese auch im Workshop verwenden
  - ich würde nicht empfehlen, während der Schulung eine für dich neue IDE auszuprobieren. Nimm lieber die Werkzeuge, die du kennst.
  - bei JetBrains-IDEs (IntelliJ oder WebStorm) achte bitte darauf, dass du eine **Version von mindestens 2025** verwendest. Ältere Versionen haben Probleme mit der TypeScript-Version, die wir im Workshop verwenden.
  - IntelliJ IDEA ohne Ultimate-Abo unterstützt JavaScript und TypeScript erst ab Version 2026.1.
  - in jedem Fall empfehle ich, in der IDE die **KI-Unterstützung auszuschalten** (Copilot, AI Assistant und Ähnliches).
    - bei einer Schulung sind die Vorschläge meistens eher irritierend denn hilfreich
    - außerdem ist der Sinn der Schulung ja gerade, dass wir Code selbst schreiben, um zu lernen, und uns den Code nicht schreiben lassen
- **Node.js (mindestens Version 24.x)**
  - das ist eine "long-term support" (LTS) Version von Node.js. Du kannst sie hier für alle Betriebssysteme herunterladen: https://nodejs.org/en/download
  - mit `node -v` kannst du die installierte Version prüfen
  - in der Node.js-Installation ist der Node Package Manager (**npm**) enthalten, mit dem wir die Pakete installieren
  - wenn du keine Programme installieren darfst, sieh im Abschnitt [Fallstricke auf abgesicherten Rechnern](#fallstricke-auf-abgesicherten-rechnern) nach
- **einen Git-Client (empfohlen)**
  - damit du das Repository klonen und während des Workshops meine Änderungen mit `git pull` holen kannst. Ohne Git lädst du es als ZIP-Datei herunter (s.u.).
- **einen Webbrowser**
- **Internetzugang und Berechtigungen**
  - Du musst auf deinem Computer mit npm Pakete installieren können (dürfen)
  - Du musst dieses Repository von github.com klonen oder als ZIP-Datei herunterladen können (dürfen)
  - Du musst auf deinem Computer Node.js ausführen können (dürfen)
  - Du musst während des Workshops github.com im Browser öffnen können (dürfen), denn dort liegen der Gist mit den Aufgaben und mein Code
  - Wenn du an der Schulung nicht in deiner gewohnten Umgebung teilnimmst, denk dran, zu prüfen, ob es **Einschränkungen bzgl. VPN, Firewall etc.** gibt

> [!CAUTION]
> Wenn es Probleme mit Berechtigungen gibt und du die Werkzeuge oder Pakete nicht installieren darfst, kann ich dir leider nicht helfen. Deswegen stell bitte unbedingt vor der Schulung sicher, dass die Installation bei dir durchläuft 🙏

Die React Developer Tools sind für den Workshop nicht notwendig, können aber hilfreich sein. Links zum Installieren findest du in der React-Dokumentation: https://react.dev/learn/react-developer-tools

## Installation des Workspaces

### Repository-Struktur

Nach dem Klonen oder Auspacken des Repositories (s.u.) findest du diese Verzeichnisse:

- `backend`: eine kleine, in Node.js geschriebene Anwendung, die das Backend mit einer REST-API für unsere Anwendung zur Verfügung stellt. Hier machen wir keine Änderungen, wir starten nur das Backend.
- `workspace`: hierin befindet sich unsere React-Anwendung (bzw. der Ausgangspunkt davon). Hier arbeiten wir und machen die Übungen.

Wir arbeiten nur im Verzeichnis `workspace`. Öffne deshalb bitte **nur dieses** Verzeichnis in deiner IDE (**nicht** das _ganze_ Repository). In IntelliJ oder WebStorm geht das mit `File -> Open`.

> [!IMPORTANT]
> Bitte führe die untenstehenden Schritte **vor der Schulung** aus. Gerade fehlende Berechtigungen oder eingeschränkter Internet-Zugang lassen sich während der Schulung meist nicht kurzfristig beheben.

### Schritt 1: Repository klonen oder herunterladen

- **Klonen** mit Git (empfohlen). Damit kannst du während des Workshops bei Bedarf meine Änderungen mit `git pull` holen:
  - ```bash
    git clone https://github.com/nilshartmann-workshops/react-workshop-installation-test.git
    ```
- **Als ZIP-Datei herunterladen**, wenn du kein Git hast oder das Klonen nicht klappt:
  - Öffne https://github.com/nilshartmann-workshops/react-workshop-installation-test, klick auf den grünen Button **Code** und dann auf **Download ZIP**.
  - Pack die ZIP-Datei aus. Das Verzeichnis darin heißt `react-workshop-installation-test-main`.
  - Unter Windows: Pack die Datei mit "Alle extrahieren" aus, statt sie im Explorer nur zu öffnen.
  - Änderungen, die ich während des Workshops bereitstelle, musst du dann jeweils neu als ZIP-Datei herunterladen.

Leg das Repository in ein Verzeichnis mit kurzem Pfad, etwa `C:\workshop` unter Windows. Nimm dafür kein Verzeichnis, das mit OneDrive oder einem anderen Cloud-Speicher synchronisiert wird (unter Windows oft "Desktop" und "Dokumente"). Das Verzeichnis `node_modules` enthält zehntausende Dateien, und die Synchronisierung macht die Installation dann sehr langsam oder bricht sie ab.

### Schritt 2: Backend

- Öffne ein Terminal im Wurzelverzeichnis des Repositories und installiere im Verzeichnis `backend` die Pakete:
  - ```bash
    cd backend
    npm install
    ```

### Schritt 3: Frontend

- Wechsle aus `backend` in das Verzeichnis `workspace` und installiere dort die Pakete:
  - ```bash
    cd ../workspace
    npm install
    ```

### Schritt 4 (optional): Browser für die Tests

> [!NOTE]
> Dieser Schritt ist **optional**. Die Tests im Browser (Vitest Browser Mode mit Playwright) zeige ich nur, wir machen dazu keine Übung. Den Browser brauchst du nur, wenn du die Tests selbst ausprobieren willst.

- Lade im Verzeichnis `workspace` den Browser Chromium für Playwright herunter:
  - ```bash
    npx playwright install chromium
    ```
- Der Download ist einige hundert MB groß und kommt von Servern von Microsoft (`cdn.playwright.dev` und `playwright.download.prss.microsoft.com`). Der Browser landet in deinem Benutzerverzeichnis, Administratorrechte brauchst du dafür nicht.
- Lass die Option `--with-deps` weg. Sie installiert Systempakete unter Linux und braucht dafür Administratorrechte.
- Wenn der Download gesperrt ist, sieh im Abschnitt [Fallstricke auf abgesicherten Rechnern](#fallstricke-auf-abgesicherten-rechnern) nach.

## Starten der Anwendung (zum Prüfen, ob alles funktioniert)

### Schritt 1: Backend

- Das Backend läuft auf Port **7200**, dieser Port muss bei dir frei sein.
- Öffne ein Terminal im Wurzelverzeichnis des Repositories und starte das Backend im Verzeichnis `backend`:
  - ```bash
    cd backend
    npm start
    ```
- Ruf zum Testen im Browser http://localhost:7200/api/plants auf. Es sollte eine Liste von JSON-Objekten zurückkommen.

### Schritt 2: Frontend

- Das Frontend läuft auf Port **3000**, dieser Port muss bei dir frei sein.
- Lass das Backend weiterlaufen. Öffne ein **zweites** Terminal im Wurzelverzeichnis des Repositories und starte das Frontend im Verzeichnis `workspace`:
  - ```bash
    cd workspace
    npm run dev
    ```
- Öffne http://localhost:3000. Du solltest eine (fast) leere Seite mit "Hello React" sehen.

Du kannst Backend und Frontend jetzt bis zur Schulung wieder beenden 🙂

## Anpassungen an deine Umgebung

Einige Vorgaben können wir an eure Rechner anpassen. Melde dich in diesen Fällen bitte bei mir:

- **Die Ports 7200 oder 3000 sind bei dir belegt oder gesperrt.** Nenn mir die Ports, die bei dir funktionieren, dann stelle ich Backend und Frontend darauf um.
- **Node.js 24 macht bei dir Probleme.** Wir können auf Node.js 26 umstellen, die aktuelle LTS-Version.
- **Bei euch kommt pnpm statt npm zum Einsatz.** Dann passe ich das Repository darauf an.

## Fallstricke auf abgesicherten Rechnern

Auf Firmenrechnern scheitert die Installation oft an Einstellungen, die du mit deiner IT klären musst. Diese Probleme treten am häufigsten auf:

**Node.js lässt sich ohne Administratorrechte nicht installieren.** Lade auf https://nodejs.org/en/download statt des Installers das Archiv herunter (unter Windows die `.zip`-Datei "Standalone Binary"). Pack es in ein Verzeichnis in deinem Benutzerverzeichnis aus und trag dieses Verzeichnis in die Umgebungsvariable `PATH` deines Benutzers ein. Unter Windows geht das ohne Administratorrechte über "Umgebungsvariablen für dieses Konto bearbeiten".

**In der PowerShell meldet `npm` "Die Ausführung von Skripts ist auf diesem System deaktiviert".** Nimm stattdessen die Eingabeaufforderung (`cmd.exe`) oder stell das Terminal deiner IDE auf `cmd` um. In der PowerShell funktioniert auch `npm.cmd` statt `npm`, also zum Beispiel `npm.cmd install`.

**`npm install` bricht mit `ETIMEDOUT`, `ECONNREFUSED` oder `ENOTFOUND` ab.** Dein Rechner erreicht das Internet vermutlich nur über einen Proxy. Frag deine IT nach der Adresse und trag sie bei npm ein:

```bash
npm config set proxy http://proxy.example.com:8080
npm config set https-proxy http://proxy.example.com:8080
```

**`npm install` meldet `SELF_SIGNED_CERT_IN_CHAIN` oder `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`.** Der Proxy deiner Firma bricht die HTTPS-Verbindungen auf und verwendet dafür ein eigenes Zertifikat. Frag deine IT nach diesem Zertifikat als `.pem`-Datei und trag es ein:

```bash
npm config set cafile C:\pfad\zu\firmen-zertifikat.pem
```

Schalte die Prüfung der Zertifikate (`strict-ssl false`) nur nach Absprache mit deiner IT ab.

**Deine Firma erlaubt npm-Pakete nur aus einem eigenen Repository** (etwa Artifactory oder Nexus). Trag die Adresse ein, die dir deine IT nennt:

```bash
npm config set registry https://artifactory.example.com/api/npm/npm/
```

Fehlt in diesem Repository ein Paket, das wir brauchen, schick mir bitte die Fehlermeldung.

**`npm run dev` meldet "Cannot find native binding" oder einen Fehler beim Laden einer `.node`-Datei.** Einige Werkzeuge (Vite, Rolldown, Tailwind) bringen fertig übersetzte Programmteile mit, die npm als optionale Pakete installiert. Installiere im Verzeichnis `workspace` noch einmal mit `npm install --include=optional`. Hilft das nicht, blockiert vermutlich eine Sicherheitssoftware das Ausführen dieser Dateien aus deinem Benutzerverzeichnis. Das kann nur deine IT freischalten.

**Der Browser für die Tests (Schritt 4) lässt sich nicht herunterladen.** Playwright beachtet die Umgebungsvariable `HTTPS_PROXY`. Setz sie auf die Adresse deines Proxys und versuch es noch einmal. Klappt der Download trotzdem nicht, kann Playwright auch einen installierten Edge oder Chrome verwenden. Ändere dafür in `workspace/vite.config.ts` die Zeile mit `provider: playwright()`:

```ts
// für Edge "msedge", für Chrome "chrome"
provider: playwright({ launchOptions: { channel: "msedge" } }),
```

**Git kann das Repository nicht klonen.** Wenn du über HTTPS klonst und einen Proxy brauchst, trag ihn mit `git config --global http.proxy http://proxy.example.com:8080` ein. Klappt das Klonen trotzdem nicht, lade das Repository als ZIP-Datei herunter (siehe Schritt 1).

## Bei Fragen und Problemen

Wenn du Fragen oder Probleme bei der Installation hast, kannst du mich gerne kontaktieren. Meine Kontaktdaten findest du hier: https://nilshartmann.net/kontakt

Ich wünsche dir viel Spaß und Erfolg bei unserem Workshop!
