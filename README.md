<div align="center">

<img src="assets/banner.png" alt="Polarfirn" width="100%" />

<br/>

**Ein aufgeräumtes Tuning‑ und Privacy‑Tool für Windows. Ohne Abo, ohne Werbung, ohne Konto.**

[![Release](https://img.shields.io/github/v/release/Liamro11/Polarfirn?label=Version&color=4CC9F5&style=for-the-badge)](https://github.com/Liamro11/Polarfirn/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Liamro11/Polarfirn/total?label=Downloads&color=5EEBB5&style=for-the-badge)](https://github.com/Liamro11/Polarfirn/releases)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-A98BFF?style=for-the-badge)

### [⬇️  Polarfirn für Windows herunterladen](https://github.com/Liamro11/Polarfirn/releases/latest/download/Polarfirn.exe)

<sub>Eine einzige `.exe` · kein Installer · keine .NET‑Runtime nötig</sub>

</div>

> **Neuer Name:** Polarfirn hieß früher **Zenith**. Bei den Versionen liegt deshalb auch eine `Zenith-dist.exe`. Das ist dieselbe Datei, nur für die Updates alter Versionen. Einstellungen und Verlauf werden übernommen.

<div align="center">
<img src="assets/overview.png" alt="Startseite" width="88%" />
</div>

---

## Yuki, dein kleiner Helfer

Frag einfach: **„Warum ist mein PC langsam?“**, **„Mach alles Empfohlene“** oder **„Räum auf“**. Yuki schaut nach, fragt bei Bedarf und erledigt es. „Rückgängig“ nimmt die letzte Änderung zurück.

- **Kennt nur deinen PC.** Yuki hat eine feste Liste von Aufgaben und kann nichts anderes. Tricks helfen nicht.
- **Läuft auf deinem PC.** Keine Cloud, kein Konto.
- **Hört auf den Namen, wenn du willst.** Von Haus aus ist das Mikrofon aus. Schaltest du es ein, lädt Polarfirn einmal etwa 60 MB. Ton wird nicht gespeichert und nicht verschickt.
- **Hat eine Stimme, wenn du willst.** Ruf „Yuki“ und sie antwortet mit deinem Wort oder einem Sound, weiblich oder männlich. Die Stimme ist von einer KI und läuft auf deinem PC (einmal etwa 380 MB laden).
- **Kontrolliert sich selbst.** Stimmt nach einer Änderung Bild, Ton, Internet oder Taskleiste nicht mehr, nimmt Yuki sie zurück und sagt es dir.
- **Stört nicht beim Spielen.** Eine kleine Karte unten rechts zeigt, was Yuki versteht.

<div align="center">
<img src="assets/yuki.png" alt="Yuki findet heraus, was den PC bremst" width="88%" />
</div>

---

## Was es kann

| | |
|---|---|
| 🎮 **Spielemodus** | Erkennt Spiele und startet von selbst. Bremst Programme im Hintergrund und stellt danach alles zurück. Anti‑Cheat, Ton und Grafiktreiber bleiben unangetastet. |
| 🚀 **Was bremst?** | Findet zu niedrige Hertz, langsame Kabel, falsche Buchsen, RAM ohne Profil und mehr. Behebt per Klick, was per Software geht. |
| 🖥️ **Grafik** | Auslastung, Temperatur, Belastungstest und Einstellungen passend zu deiner Karte. |
| 🛡️ **Privatsphäre** | Schaltet Telemetrie, Werbung, KI‑Funktionen und mehr ab. Bei jedem Schalter steht, was er bewirkt. |
| 🪟 **Windows** | Auflösung, Hertz, Dateiendungen, Schutz und Windows‑Updates an einem Ort. |
| 🧹 **Aufräumen** | Temp‑Dateien und alte Caches, auf Wunsch von selbst nach Plan. Dazu eine Karte der größten Platzfresser. |
| ⚙️ **System** | Prozesse mit Tipps, Autostart, Dienste und Treiber. Fehlercodes in einfachen Worten. |
| 🌐 **Netzwerk** | Zeigt, wo es hakt, und wechselt den DNS‑Server. |
| 🎨 **Dein Look** | Fünf Farben mit eigener Landschaft oder dein eigenes Hintergrundbild. |
| ⏪ **Rückgängig** | Änderungen an Einstellungen stehen unter „Backups“ und lassen sich zurücknehmen. |

Auf **Deutsch** und **Englisch**.

<div align="center">
<img src="assets/gpu.png" alt="Was bremst dich?" width="88%" />
<br/><br/>
<img src="assets/privacy.png" alt="Privatsphäre" width="88%" />
<br/><br/>
<img src="assets/windows.png" alt="Windows-Einstellungen an einem Ort" width="88%" />
</div>

---

## Läuft im Hintergrund

Polarfirn startet mit Windows und bleibt neben der Uhr, auch wenn das Fenster zu ist. Beides kannst du in den Einstellungen abschalten. **Beenden** im Symbol neben der Uhr stoppt alles.

---

## Installation

1. **[Polarfirn herunterladen](https://github.com/Liamro11/Polarfirn/releases/latest/download/Polarfirn.exe)**
2. Doppelklick. Windows kann jetzt warnen (**SmartScreen**), siehe unten. Weiter geht es mit **Weitere Informationen → Trotzdem ausführen**.
3. Die Abfrage nach Adminrechten bestätigen. Ohne sie kann Polarfirn keine Windows‑Einstellungen ändern.

### Warum warnt Windows?

Polarfirn ist noch **nicht signiert**. Windows kennt den Herausgeber deshalb nicht und warnt. Eine Signatur kostet Geld und kommt später. Bis dahin geht es nur so.

**Du musst mir nicht blind vertrauen, prüf es selbst:**
- **Virenscan:** Lade die Datei bei [VirusTotal](https://www.virustotal.com) hoch. Dort prüfen sie viele Virenscanner auf einmal. Einzelne können bei Tuning-Tools Fehlalarm geben.
- **Prüfsumme:** In PowerShell `Get-FileHash .\Polarfirn.exe` eingeben und mit dem Wert `sha256` in der `update-dist.json` beim Release vergleichen. Gleich heißt: Die Datei ist unverändert.
- **Nur von hier laden.** Kopien von anderen Seiten sind nicht von mir.

**Updates:** in der App unter **Einstellungen → Updates**. Polarfirn lädt nur von dieser Seite und prüft die Prüfsumme.

---

## FAQ

**Kostet das was?** Nein. Kein Abo, keine Pro‑Version.

**Sammelt Polarfirn Daten?** Nein. Ins Internet geht die App nur dafür:
- nachsehen, ob es hier auf GitHub ein Update gibt
- die Sprachpakete laden, falls du Yuki zuhören oder sprechen lässt
- Netzwerktest und Treibersuche, wenn du sie startest
- einmal mitzählen, aber nur wenn du beim ersten Start „Ja“ sagst (ab 0.9.2)

**Was heißt „mitzählen“?** Polarfirn lädt ein einziges Mal [eine winzige Textdatei](https://github.com/polarfirn/Polarfirn/releases/tag/zaehler-1) von GitHub und wirft sie sofort weg. GitHub zählt dabei eins dazu, so sehen wir, wie viele Leute Polarfirn wirklich benutzen. Über dich und deinen PC wird nichts mitgeschickt. GitHub sieht wie bei jedem Download deine IP‑Adresse, wir nicht. Bei „Nein“ passiert nichts, und alles funktioniert genauso.

Alte Versionen (bis 0.3.8) haben sich beim Start beim Entwickler angemeldet. Das ist seit 0.5.0 komplett entfernt.

**Warnt mein Virenscanner?** Das kann passieren: Die Datei ist nicht signiert, und Tuning‑Tools ändern Windows‑Einstellungen. Die Prüfsumme (SHA‑256) steht in der `update-dist.json` bei jedem Release.

**Läuft es auf Windows 10?** Gedacht für Windows 10 und 11 (64 Bit), getestet auf Windows 11.

---

<div align="center">
<sub>Hier liegen nur die fertigen Versionen. Der Quellcode ist privat. · <a href="NUTZUNGSBEDINGUNGEN.md">Nutzungsbedingungen</a></sub>
</div>
