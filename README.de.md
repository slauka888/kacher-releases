# Kacher — Video-, Audio- und Livestream-Downloader für Windows

[English](README.md) · [Русский](README.ru.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [中文](README.zh.md)

**Kacher** ist eine App für Windows 10/11 zum Speichern von Video, Audio und Livestreams, zum Sammeln von Links auf Webseiten und zur lokalen Medienverarbeitung. Eine klare Warteschlange, sichtbare Qualitätseinstellungen und ein geprüftes Ergebnis statt stiller Ersetzungen.

[Installer herunterladen](https://github.com/slauka888/kacher-releases/releases/latest) · [Chrome-Erweiterung](https://github.com/slauka888/kacher-releases/releases/latest/download/KacherExtension.zip) · [Website](https://kacher.vercel.app) · [Prüfsummen](https://github.com/slauka888/kacher-releases/releases/latest/download/SHA256SUMS.txt)

![Kacher — Video- und Audio-Downloader für Windows](https://kacher.vercel.app/static/brand/kacher-app-icon.png)

## Neu in 2.7.3

- P2P-Chat: Links in Nachrichten sind anklickbar und öffnen sich im Browser; Dateien lassen sich direkt aus dem Chat veröffentlichen, wobei der Link automatisch gesendet wird.
- Dateien: Freigabelinks mit Titel, Beschreibung, Ablaufzeit und Sichtbarkeit; klarerer Downloadstatus; Dateien, Katalog und Stimme laufen nicht über das Server-Relay.
- Gruppen und Freunde: Gruppenmitglieder erscheinen neben dem Gespräch, Freundeszeilen sind kompakter.
- Zugriff aus Russland: Kacher-Website und Downloadseite sind unter kacher.dpdns.org erreichbar.
- Editor und Filme: zoomabhängige Zeitleiste, Verschieben von V1-Clips und Rechtsklick-Aktionen, direkte Episodenauswahl und korrigierter Download-Dialog.
- Spielekatalog, stabilere Wiederverbindungen und kleinere Oberflächenverbesserungen.


## Auf einen Blick

- Video, Audio und Livestreams unter Windows speichern.
- Bereich „Musik“: offener Katalog, Internetradio, lokale Bibliothek und Favoriten — nur Anhören.
- Batch-Downloads: viele Links in einer Warteschlange.
- Links mit der Chrome-Erweiterung von Webseiten sammeln.
- Batch-Transkodierung, Audio-Extraktion und Untertitel.
- Lokale Verarbeitung: Dateien bleiben auf Ihrem Computer.
- Ein kostenloser Tarif und drei bezahlte Stufen ohne Tageslimit.

## Für wen

Kacher richtet sich an alle, die regelmäßig Medien am PC speichern und verarbeiten: Creator, Cutter, Forschende, Archivarinnen und normale Nutzer, die ein vorhersehbares Ergebnis statt dutzender Tabs und zufällig benannter Dateien wollen.

Kacher ist nicht dafür gedacht, DRM, bezahlten Zugang oder technische Beschränkungen von Diensten zu umgehen. Speichern Sie nur Inhalte, die Sie verwenden dürfen, und beachten Sie die Bedingungen der besuchten Websites.

## Kernfunktionen

### Ein Link, ein vorhersehbares Ergebnis

Link einfügen, verfügbare Varianten ansehen, Qualität, Format und Zielordner wählen. Kacher zeigt vor dem Start, was gespeichert wird, und prüft die echte Datei danach. Ist eine Variante nicht verfügbar, sehen Sie den Grund — kein stiller Fallback.

### Batch-Downloads und Link-Sammlung

Fügen Sie viele Links gleichzeitig hinzu und steuern Sie jede Aufgabe: Pause, Wiederholen, Abbrechen, Fortsetzen. Die Chrome-Erweiterung sammelt Medienlinks von einer Seite und übergibt die ausgewählten an die App — praktisch bei dutzenden Links.

### Batch-Transkodierung

Kacher kann mehr als herunterladen. Bei der Batch-Transkodierung werden Container, Codec, Auflösung, Bitrate und Zielordner vorab gewählt; nach dem Export wird die tatsächliche Datei geprüft. Audio-Extraktion, Tonspuren, Untertitel und Loudness-Normalisierung sind ebenfalls möglich.

### Formate und Qualität

MP4, MKV, MOV, WebM, MP3 und weitere gängige Container; Auswahl von Auflösung und Codec; eigener Ordner pro Ergebnis. HDR und professionelle Codecs stehen für anspruchsvolle Workflows bereit, ebenso spezielle Kameraformate wie RAW/BRAW. Das sind optionale Extras, keine Voraussetzung für alltägliche Downloads.

### Livestreams

Kacher zeichnet unterstützte Livestreams auf und zeigt Dauer, Fortschritt und Tariflimits vorab — damit ein Limit nicht erst hinterher auffällt.

### Browser-Erweiterung

Die optionale Chrome-Erweiterung sammelt Video-, Audio- und Stream-Links von einer Seite und übergibt sie an Kacher. Die Erweiterung lädt keine Dateien selbst herunter — Entscheidungen und Verarbeitung bleiben in der Desktop-App.

### Lokale Verarbeitung und Datenschutz

Links und Dateien werden auf Ihrem Computer verarbeitet. Kacher lädt keine Inhalte heruntergeladener Dateien auf den Lizenzserver. Absturzberichte bleiben lokal und werden nicht automatisch versendet. Konto und Tarif benötigen nur minimale Daten.

## Professionelle Kameras und Formate

Dieser Bereich ist für Schnitt, Farbe und Archivierung gedacht. Er ist optional und stört normale Downloads nicht.

**Blackmagic RAW (BRAW)** — nativer Decoder mit CUDA-, OpenCL- und CPU-Modus inklusive automatischem Fallback. Auflösungsskalierung: voll, 1/2, 1/4, 1/8. Mitgeliefert sind Blackmagic Film-to-Rec.709-LUTs für Gen 5, Gen 4, Gen 4 6K, Gen 3 und Gen 2; LUT-Auswahl automatisch, manuell oder kameraspezifisch. Audio bleibt erhalten.

**RED R3D** — Dekodierung über REDline (wird mit REDCINE-X PRO installiert). Die GPU-Plattform wird automatisch gewählt oder auf CUDA, OpenCL oder CPU festgelegt. Fehlt REDline, meldet Kacher einen klaren Fehler statt still zu scheitern.

**MXF-Quellen** — MXF wird als Eingabe akzeptiert und lokal dekodiert; ProRes-, DNxHD- und DNxHR-Quellen werden ebenfalls unterstützt.

**Professionelle Ausgabe** — Apple ProRes (Proxy, LT, 422, HQ), Avid DNxHD und DNxHR sowie verlustfreies FFV1, üblicherweise in MOV oder MKV. Remux / Stream Copy wechselt den Container ohne Neukodierung.

**HDR** — Metadaten für HDR10 (PQ / SMPTE ST 2084) und HLG (ARIB STD-B67) werden mit BT.2020-Farbprimären durchgereicht, wenn die Quelle sie liefert. SDR-Quellen bleiben bei BT.709.

**LUTs** — `.cube`-LUTs lassen sich aus DaVinci Resolve importieren oder manuell hinzufügen. Kameraprofile: ARRI LogC3, Sony S-Log3, Canon C-Log2, RED Log3G10, Panasonic V-Log, DJI D-Log, Olympus OM-Log400.

**Hardware-Encoding** — NVIDIA NVENC, AMD AMF, Intel Quick Sync und Media Foundation, wo verfügbar; CPU-Encoding mit H.264, H.265 und AV1. Die tatsächliche Geschwindigkeit hängt von GPU, Treibern und Codec ab.

**Audio** — AAC, Opus, FLAC, PCM und MP3 je nach Container; Mehrkanal-Audio bleibt in den Tarifen Pro und Max erhalten.

## Außerdem enthalten

Diese Funktionen sind vorhanden, aber für normale Downloads nicht nötig:

- integrierter Editor: Trimmen, Effekte, Bild-Overlay, Zuschneiden;
- Stille schneiden mit Vorschau und EDL-Export;
- Spracherkennung und Untertitelgenerierung;
- experimenteller P2P-Chat mit Dateitransfer und Sprache;
- Proxy-Sammlung und Prüfung für instabile Netze.

## So funktioniert es

1. **Kacher installieren.** Der Installer für Windows 10/11 (64 Bit) liegt in den Releases.
2. **Links hinzufügen.** Einen oder viele Links einfügen. Die Chrome-Erweiterung hilft beim Sammeln.
3. **Ergebnis wählen.** Qualität, Format, Codec und Ordner sind vor dem Start sichtbar.
4. **Datei behalten.** Warteschlange verfolgen und das geprüfte Ergebnis öffnen.

## Erste Schritte

![Setup-Assistent beim ersten Start](screenshots/first-launch.jpg)

![Kacher-Hauptfenster](screenshots/main-window.jpg)

Beim ersten Start läuft ein Setup-Assistent: Kacher prüft erforderliche Komponenten (FFmpeg, yt-dlp und zugehörige Helfer) und bietet an, sie von offiziellen Quellen mit Prüfsummenprüfung herunterzuladen. Ablehnen ist möglich — Funktionen mit fehlender Komponente erklären dann ehrlich, was nicht verfügbar ist, statt still zu scheitern.

- **Windows-Firewall-Abfrage:** beim ersten Start fragt Windows eventuell nach Netzwerkzugriff für `yggstack.exe` (P2P-Transporthelfer). Erlauben Sie es, mindestens für private Netzwerke, damit P2P-Chat und Dateiübertragung funktionieren; bei Ablehnung laufen lokale Funktionen weiter, Peers können aber unerreichbar sein.
- **Browser-Erweiterung:** `KacherExtension.zip` aus diesem Release herunterladen, entpacken, `chrome://extensions` öffnen, Entwicklermodus einschalten und „Entpackt laden“ wählen. Die Erweiterung sammelt nur Links von der Seite und schickt sie an die App — sie lädt selbst nichts herunter. Nach der Kacher-Installation liegt dieselbe Erweiterung auch im Programmordner (`extension\` neben Kacher.exe).
- **Musik:** nur Anhören — aus diesem Bereich wird nichts heruntergeladen. Wählen Sie Ihren lokalen Bibliotheksordner unter Musik → Meine Musik Einstellungen; Favoriten sind mit einem Stern markiert. Radio und offener Katalog brauchen eine Internetverbindung.
- **Spiele:** Kacher liefert keine Spiele und enthält keinen Emulator. Einmal „Emulator herunterladen“ drücken (Mesen, ~34 MB, mit SHA256-Prüfung) oder einen eigenen Emulator angeben, dann eigene ROM-Dateien mit „Spiel hinzufügen“ ergänzen — verwenden Sie nur Dateien, an denen Sie Rechte haben. Manche ROMs und Regionen laufen eventuell nicht; PS2 braucht zusätzlich Ihre eigene BIOS-Datei — Kacher lädt niemals ein BIOS herunter.
- **Kino:** Der Bereich kann einen Medienserver auf Ihrem eigenen PC starten. Kacher bietet an, den Server (Lampac, AGPL-3.0) erst nach Ihrer Bestätigung von der offiziellen Quelle zu laden (Prüfsumme wird geprüft), oder Ihren vorhandenen Server per Adresse in den Einstellungen zu verbinden. Der eingebaute Server lauscht nur auf Ihrem Computer, und 18+-Module sind standardmäßig aus.
- **Android-TV-Empfänger:** Die APK liegt in diesem Release (`kacher-receiver.apk`) und nach der Kacher-Installation unter `<Installationsordner>\resources\android-receiver\`. Kopieren Sie sie auf TV oder Handy (USB-Stick oder Netzfreigabe), erlauben Sie Installationen aus unbekannten Quellen, installieren Sie sie und öffnen Sie sie einmal. Beide Geräte müssen im selben Heimnetz sein: Wählen Sie Ihren Fernseher in Kacher (Bereich Cast/TV) und bestätigen Sie die Kopplung auf dem TV-Bildschirm. Spätere Updates kann Kacher selbst senden — ganz ohne Kabel.
- **Editor und Batch:** brauchen FFmpeg (der Assistent bietet den offiziellen Build an). GPU-Beschleunigung ist optional — ohne unterstützte GPU und Treiber kodiert die CPU.

## Tarife

| Tarif | Downloads | Qualität | Livestreams | Parallel |
|---|---|---|---|---|
| Free | 20 pro Tag | bis 480p | 10 Min. pro Tag | 1 Download |
| Starter | kein Tageslimit* | bis 720p | 2 Std. pro Tag | 2 Downloads |
| Pro | kein Tageslimit* | bis 1080p | 8 Std. pro Tag | 3 Downloads |
| Max | kein Tageslimit* | keine Qualitätsgrenze | 24 Std. pro Tag | 5 Downloads |

\* Fair Use: Die Tarife sind für persönliche Nutzung ohne Missbrauch gedacht.

Aktuelle Bedingungen und Zahlung auf der [Kacher-Website](https://kacher.vercel.app/#pricing).

## Systemanforderungen

- Windows 10 oder Windows 11, 64 Bit.
- Freier Speicherplatz für Dateien und temporäre Verarbeitung.
- Internet für Downloads und den ersten Start.
- Hardwarebeschleunigung hängt von GPU und Treibern ab.

## Installation

1. `KacherSetup-<Version>.exe` vom [letzten Release](https://github.com/slauka888/kacher-releases/releases/latest) herunterladen.
2. Installer starten und dem Assistenten folgen.
3. Beim ersten Start prüft und richtet Kacher die nötigen Komponenten automatisch ein.
4. Anmelden oder mit dem Free-Tarif starten.

Der Installer ist noch nicht codesigniert, daher kann Windows eine SmartScreen-Warnung zeigen. Das ist erwartbar; die Datei lässt sich per SHA256 prüfen.

<details>
<summary>SHA256 prüfen</summary>

1. `SHA256SUMS.txt` aus demselben Release herunterladen.
2. In PowerShell ausführen:

```powershell
Get-FileHash .\KacherSetup-<Version>.exe -Algorithm SHA256
```

3. Den Wert mit der Zeile für diese Datei in `SHA256SUMS.txt` vergleichen.

</details>

## Aktualisierungen

Kacher meldet eine neue Version und bietet den Installer an. Updates werden nie still installiert. Release Notes stehen bei jedem Release.

## Häufige Fragen

**Ist Kacher kostenlos?**
Ja, es gibt einen Free-Tarif mit Tageslimit. Bezahlte Tarife heben das Tageslimit auf und bieten mehr Qualität, längere Streams und mehr parallele Aufgaben.

**Welche Websites werden unterstützt?**
Öffentlich zugängliche Seiten und direkte Medienlinks, wenn Sie den Inhalt speichern dürfen und es die Bedingungen der Website nicht verletzt. Kacher umgeht kein DRM, keinen bezahlten Zugang und keine Dienstbeschränkungen. Die Unterstützung ändert sich; prüfen Sie den konkreten Link in der App.

**Wo werden Dateien gespeichert?**
Im gewählten Ordner. Kacher zeigt den Pfad vor dem Start und prüft die echte Datei danach.

**Kann ich viele Links gleichzeitig hinzufügen?**
Ja. Die Warteschlange ist für Batch-Downloads gebaut, die Chrome-Erweiterung hilft beim Sammeln.

**Gibt es einen Videokonverter?**
Ja, Batch-Transkodierung und Audio-Extraktion. Parameter werden vorab gewählt und nach dem Export geprüft.

**Können Livestreams aufgezeichnet werden?**
Ja, bei unterstützten Livestreams. Dauer und Tariflimits werden vorab angezeigt.

**Warum zeigt Windows SmartScreen?**
Der Installer ist noch nicht signiert. SHA256 prüfen und bei Übereinstimmung fortfahren.

**Wie verschiebe ich die Lizenz auf einen anderen PC?**
Über die Kontoseite auf der Website: Gerät wählen und Übertragung anfordern.

## Rechte und Bedingungen

Speichern und verarbeiten Sie nur Inhalte, die Sie besitzen oder nutzen dürfen. Beachten Sie die Bedingungen der besuchten Websites und geltendes Recht. Kacher ist nicht dafür gedacht, DRM, bezahlten Zugang oder Dienstbeschränkungen zu umgehen. Die Verantwortung für die Nutzung liegt beim Anwender.

Die Lizenzvereinbarung wird vor der Installation angezeigt.

## Support

Fragen zu Installation, Zahlung, Lizenz und Geräteübertragung über die [Konto- und Supportseiten](https://kacher.vercel.app). Rechteinhaber-Anfragen werden dort ebenfalls bearbeitet.
