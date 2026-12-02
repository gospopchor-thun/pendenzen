# Pendenzen-Dashboard Gospopchor – Einrichtung

Das Dashboard ist eine einzelne Webseite (`index.html`). Sie meldet sich mit dem Microsoft-Konto an, lädt die Excel-Planung direkt aus OneDrive und speichert Änderungen dorthin zurück. Es braucht keinen Server und kein Abo.

Die Einrichtung wird einmal gemacht und dauert etwa 30–45 Minuten:

1. GitHub: eine Webadresse für das Dashboard
2. Microsoft: das Dashboard für die Anmeldung registrieren
3. OneDrive: die Excel für den Vorstand freigeben
4. Die zwei Werte in `index.html` eintragen und hochladen
5. Testen

---

## 1. GitHub Pages – die Webadresse

1. Auf <https://github.com> ein kostenloses Konto anlegen (z.B. `gospopchor-thun`).
2. Oben rechts auf **+** und dann **New repository** klicken.
   - Repository name: `pendenzen`
   - **Public** wählen (Pages ist nur für öffentliche Repos gratis; im Code stehen keine Chordaten)
   - **Create repository**
3. Im neuen Repository auf **Add file** → **Upload files** gehen, `index.html` hineinziehen und **Commit changes** klicken. Die Werte darin trägst du später ein.
4. Unter **Settings** → **Pages** einstellen:
   - Source: **Deploy from a branch**
   - Branch: **main**, Ordner **/ (root)**, dann **Save**
5. Nach 1–2 Minuten ist die Seite unter dieser Adresse erreichbar:
   `https://gospopchor-thun.github.io/pendenzen/`
   Diese Adresse brauchst du in Schritt 2 genau so, also mit `https` und mit dem `/` am Schluss.

## 2. Microsoft – das Dashboard registrieren

Microsoft verlangt seit 2024, dass jede Anwendung in einem eigenen «Verzeichnis» registriert ist. Ein privates Konto bekommt so ein Verzeichnis über ein kostenloses Azure-Konto.

### 2a. Kostenloses Azure-Konto (nur fürs Verzeichnis)

1. <https://azure.microsoft.com/free> öffnen und mit dem Microsoft-Konto anmelden, dem die Excel gehört.
2. Die Registrierung durchgehen. Microsoft verlangt eine Telefonnummer und eine Kreditkarte zur Identitätsprüfung.
3. Die App-Registrierung selbst kostet nichts. Das Guthaben der Testphase brauchst du nicht. Nach Ablauf der Testphase **kein** Upgrade auf «Pay-as-you-go» machen: Die App-Registrierung funktioniert trotzdem weiter.

### 2b. App registrieren

1. <https://entra.microsoft.com> öffnen (gleiches Konto).
2. Links **Anwendungen** → **App-Registrierungen** → **Neue Registrierung** wählen.
   - Name: `Gospopchor Pendenzen`
   - Unterstützte Kontotypen: **Nur persönliche Microsoft-Konten**
   - Umleitungs-URI: Plattform **Single-Page-Webanwendung (SPA)**, URL `https://gospopchor-thun.github.io/pendenzen/`
   - **Registrieren**
3. Auf der Übersichtsseite die **Anwendungs-ID (Client)** kopieren. Das ist der Wert `clientId`.
4. Links **API-Berechtigungen** → **Berechtigung hinzufügen** → **Microsoft Graph** → **Delegierte Berechtigungen** wählen und anhaken:
   - `Files.ReadWrite.All`
   - `offline_access`
   - (`User.Read` ist schon vorhanden)
   - **Berechtigungen hinzufügen**

   Eine Administratorzustimmung ist bei privaten Konten nicht nötig. Jede Person bestätigt den Zugriff beim ersten Anmelden selbst.

> Wichtig: Die Plattform muss **SPA** sein, nicht «Web». Sonst scheitert die Anmeldung mit dem Fehler `AADSTS9002326`.

## 3. OneDrive – Excel freigeben

1. In OneDrive auf die Datei `Gospopchor_Konzertplanung_optimiert.xlsx` → **Teilen** gehen.
2. Die Vorstandsmitglieder mit der E-Mail-Adresse ihres **Microsoft-Kontos** eintragen und **Bearbeiten** erlauben.
3. Auf **Link kopieren** klicken. Dieser Link ist der Wert `shareUrl`.

Das Gleiche gilt für die zweite Datei `Pendenzenliste Gosp-Pop-Chor Thun.xlsx` (Reiter «Vereinspendenzen»). Ihr Link steht in `shareUrl2`.

Hinweise:
- Wer kein Microsoft-Konto hat, legt unter <https://signup.live.com> eins an. Es geht auch mit einer bestehenden Gmail- oder Bluewin-Adresse.
- Die Datei nicht umbenennen oder verschieben, sonst passt der Link nicht mehr.

## 4. Werte eintragen

In `index.html` ganz unten diesen Block suchen und die beiden Werte einsetzen:

```js
window.DASH_CONFIG = {
  clientId: '1a2b3c4d-....',                 // aus Schritt 2b
  shareUrl: 'https://1drv.ms/x/c/....',      // aus Schritt 3 (Konzertplanung)
  shareUrl2: 'https://1drv.ms/x/c/....'      // Pendenzenliste Verein (optional)
};
```

Die Datei danach auf GitHub nochmals hochladen (**Add file** → **Upload files**, gleicher Name, die alte wird ersetzt). Die Client-ID ist kein Geheimnis. Der Link ist nur für die freigegebenen Personen nutzbar.

## 5. Testen

1. Die Adresse aus Schritt 1 öffnen, auf **Mit Microsoft anmelden** klicken und anmelden.
2. Beim ersten Mal fragt Microsoft nach der Zustimmung. Der Hinweis «nicht verifiziert» ist bei privaten Apps normal. Auf **Akzeptieren** klicken.
3. Die Pendenzen erscheinen. Eine Testpendenz auf «In Arbeit» setzen und auf **Speichern** klicken.
4. Die Excel in OneDrive öffnen: Der Status ist geändert. Die Änderung danach zurücksetzen.
5. Das Gleiche mit einem Vorstandsmitglied wiederholen.

Auf dem Handy: Seite öffnen, dann **Teilen** → **Zum Home-Bildschirm**. So wirkt das Dashboard wie eine App.

---

## Im Alltag

- **Gleichzeitiges Arbeiten:** Hat jemand anderes inzwischen gespeichert, überschreibt das Dashboard nichts. Es lädt die neue Version, übernimmt die eigenen Änderungen und bittet, nochmals zu speichern.
- **Excel offen:** Ist die Datei in der Excel-Desktop-App geöffnet, kann OneDrive sie sperren. Dann einfach etwas später nochmals speichern. Excel im Browser stört meist nicht.
- **Anmeldung:** Microsoft fragt ab und zu wieder nach dem Konto, meist ist das nur ein Klick.
- **Was das Dashboard schreibt:** Im Blatt «Aufgaben» nur die Spalten Status, Bemerkung, Erledigt_am und bei «manuell»-Aufgaben den Zieltermin. Alles andere bleibt unverändert. Excel rechnet beim nächsten Öffnen neu.

## Fehlerbehebung

| Meldung | Ursache / Lösung |
|---|---|
| `AADSTS50011` (Redirect URI mismatch) | Die Umleitungs-URI in Schritt 2b stimmt nicht genau mit der Adresse überein. Auf `https` und das `/` am Schluss achten. |
| `AADSTS9002326` | Die Plattform ist «Web» statt «SPA». In Schritt 2b unter **Authentifizierung** korrigieren. |
| «Kein Zugriff auf die Planungsdatei» | Die Person ist nicht oder mit einer anderen E-Mail freigegeben (Schritt 3). |
| «Du hast nur Leserechte» | Die Freigabe auf **Bearbeiten** ändern. |
| «Anmeldung ist noch nicht eingerichtet» | `clientId` oder `shareUrl` in `index.html` fehlt (Schritt 4). |
