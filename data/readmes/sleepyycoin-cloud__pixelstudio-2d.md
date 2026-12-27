# Pixelstudio 2D: kostenloser KI-Video-Generator für TikTok, YouTube Shorts und Reels

**Erstell KI-Videos auf Deutsch, lokal auf deinem eigenen PC. Aus einer Idee werden Skript, Stimme, Bilder, Untertitel und ein fertiges Kurzvideo.**

[English version](README.en.md)

Ich stelle dieses Programm kostenlos und mit offenem Code zur Verfügung. Du kannst es herunterladen, benutzen, umbauen und weitergeben. Es gibt kein Abo, keine Wasserzeichen und kein Konto, das du anlegen musst.

**Claude übernimmt die Einrichtung der lokalen KI.** Du gibst deinem Claude den Ordner und schreibst einen Satz. Claude prüft deinen PC, lädt die KI-Modelle und verbindet alles. Danach läuft die KI auf deinem eigenen Rechner.

Du wählst einen Stil und schreibst ein Thema dazu, oder du lässt das Feld leer. Pixelstudio schreibt das Skript, nimmt die Stimmen auf, macht die Bilder, lässt Figuren sprechen und schneidet alles zusammen. Am Ende liegt ein Hochkant-Video auf deinem Desktop, dazu ein Thumbnail und die Texte für TikTok und YouTube.

> **Stand: früh.** Ich baue und benutze das Programm auf einem [Shadow Neo](#mein-setup-und-die-modelle). Die automatische Einrichtung läuft bei einer Änderung auf einem frischen Windows-Rechner von GitHub durch: Downloads, Text-KI, Stimme und Start der Bild-KI. Dieser Rechner hat keine Grafikkarte. Ganze Videos auf anderen Grafikkarten sind deshalb noch nicht getestet. Wenn bei dir etwas hakt, schreib bitte ein [Issue](../../issues).

## So sieht es aus

Alle Bilder stammen aus fertigen Videos, die Pixelstudio gemacht hat. Links ist jeweils das Thumbnail. Die Personen sind von der KI erfunden.

**Realitäts-Drama:** „Die perfekte Lüge fällt in der Küche“

![Thumbnail und drei Szenen aus dem Realitäts-Drama: ein Paar streitet in der Küche](bilder/realitaets-drama.jpg)

**Frucht-Drama:** „Neunzehn Euro“

![Thumbnail und drei Szenen aus dem Frucht-Drama: eine Ananas und ein Pfirsich in der Bank](bilder/frucht-drama.jpg)

**Strichmännchen:** „Der Fahrer im letzten Bus hat ein dunkles Geheimnis“

![Thumbnail und drei Szenen aus dem Strichmännchen-Thriller in einem Nachtbus](bilder/strichmaennchen.jpg)

**Erklärvideo:** „Warum Brot im Kühlschrank schneller hart wird“

![Thumbnail und drei Szenen aus dem Erklärvideo über Brot im Kühlschrank](bilder/erklaervideo.jpg)

**Die Oberfläche:** Hier wählst du den Stil.

![Startseite von Pixelstudio mit Themenfeld und vier Stilen](bilder/oberflaeche-start.png)

Danach siehst du jede Szene und kannst Text und Bild ändern.

![Szenenansicht mit Bildern, Sätzen und fertigem Video](bilder/oberflaeche-szenen.jpg)

## Inhalt

- [So sieht es aus](#so-sieht-es-aus)
- [Warum ich das mache](#warum-ich-das-mache)
- [Was das Programm kann](#was-das-programm-kann)
- [Mein Setup und die Modelle](#mein-setup-und-die-modelle)
- [Was du brauchst](#was-du-brauchst)
- [Einrichten mit Claude](#einrichten-mit-claude)
- [Dein erstes Video](#dein-erstes-video)
- [So holst du mehr heraus](#so-holst-du-mehr-heraus)
- [Erweitern und verbessern mit Claude](#erweitern-und-verbessern-mit-claude)
- [Was im Hintergrund passiert](#was-im-hintergrund-passiert)
- [Wenn etwas klemmt](#wenn-etwas-klemmt)
- [Häufige Fragen](#häufige-fragen)
- [Mitmachen](#mitmachen)

## Warum ich das mache

Gute offene KI-Modelle für Text, Stimme, Bild und Video gibt es längst. Sie zusammen zu benutzen, ist aber kompliziert. Viele Werkzeuge können nur einen Schritt, kosten jeden Monat Geld oder klingen auf Deutsch schlecht.

Mein Ziel ist ein einziger Knopf: Stil wählen und ein Video bekommen, das du gern postest. Dafür habe ich drei Regeln:

1. **Alles läuft lokal.** Deine Ideen, Stimmen und Videos bleiben auf deinem PC.
2. **Jeder kann es benutzen.** Du musst weder programmieren noch schneiden können. Ein KI-Assistent richtet alles ein, und das Studio versucht Fehler selbst zu beheben.
3. **Die Geschichte zählt zuerst.** Schöne Bilder retten kein langweiliges Skript. Deshalb hat jeder Stil eigene Schreibregeln und ein fertig geschriebenes Drehbuch als Beispiel.

## Was das Programm kann

| Schritt | Was du bekommst |
|---|---|
| Skript | Einstieg, Handlung und Schluss, passend zum Stil |
| Stimmen | sechs deutsche Stimmen, jede Rolle behält ihre eigene |
| Bilder | ein Bild pro Szene, mit FLUX auch mit gleichbleibenden Figuren |
| Bewegung | in den Dramen sprechen die Figuren, sonst fährt die Kamera durchs Bild |
| Ton | Musik und Geräusche, automatisch gemischt |
| Schnitt | Untertitel, Übergänge und ein Follow-Knopf am Ende |
| Veröffentlichen | Thumbnail, Titel, Beschreibungen und Hashtags |

**Diese Stile sind dabei:**

- **Erklärvideo:** eine Alltagsfrage, einfach beantwortet. Mitgeliefertes Beispiel: „Warum hat das Flugzeugfenster ein Loch?“
- **Strichmännchen:** ein kurzer Thriller, in dem du die Hauptfigur bist. Beispiel: „Du wirst angerufen. Von deiner eigenen Nummer.“
- **Frucht-Drama:** eine Seifenoper mit Fruchtfiguren. Beispiel: „Der zweite Teller in der Spüle“
- **Realitäts-Drama:** zwei Menschen, ein Geheimnis, eine Wendung. Beispiel: „Wer schläft da, Ben?“

## Mein Setup und die Modelle

Ich mache das alles auf einem **Shadow Neo**. Das ist ein gemieteter Windows-PC in der Cloud, den ich von jedem Gerät aus steuern kann. Er hat eine NVIDIA RTX 2000 Ada mit 16 GB Grafikspeicher und 16 GB Arbeitsspeicher. Für KI-Videos ist das eher die untere Grenze.

**Mit einem besseren Setup bekommst du bessere Ergebnisse.** Mehr Grafikspeicher heißt: Du kannst größere Modelle nehmen, zum Beispiel ein stärkeres Textmodell für bessere Geschichten. Außerdem geht alles schneller, weil weniger ausgelagert werden muss.

Diese Modelle benutze ich:

| Aufgabe | Modell | Kommt bei der Einrichtung mit? |
|---|---|---|
| Skripte | Gemma 4 12B (Q8) | du wählst selbst ein Textmodell |
| Stimmen | Qwen3-TTS 1.7B VoiceDesign (Q8) | ja |
| Bilder | FLUX.2 Klein 4B (Q8) | nein, siehe unten |
| Bilder, Reserve | SDXL Lightning, 4 Schritte | ja |
| Sprechende Figuren | Kandinsky 6.0 Lite | auf Wunsch |
| Bewegung ohne Sprache | Wan 2.2 TI2V 5B (Q6) | nein, siehe unten |

Die Skripte der Beispiele „Neunzehn Euro“ und „Brot im Kühlschrank“ stammen noch von einem früheren Textmodell.

**Wichtig für den Vergleich:** Die Bilder oben sind mit FLUX.2 Klein entstanden. Die automatische Einrichtung lädt bisher nur SDXL Lightning. Damit sehen Bilder anders aus, und Figuren gleichen sich von Szene zu Szene weniger.

**So bekommst du FLUX und Wan dazu:** Installier die App Atomic Chat und lade dort FLUX.2 Klein und Wan 2.2. Pixelstudio erkennt beide automatisch und nimmt für Bilder dann zuerst FLUX. Du kannst auch deinen Claude darum bitten:

```
Hilf mir, FLUX.2 Klein und Wan 2.2 über Atomic Chat für Pixelstudio einzurichten.
```

## Was du brauchst

- Windows 11
- eine NVIDIA-Grafikkarte, am besten mit 16 GB Speicher
- etwa 40 GB freien Platz, je nach Modellwahl. Mit FLUX, Wan und sprechenden Figuren wird es deutlich mehr
- Internet für die Einrichtung

Mit weniger Grafikspeicher kann es mit einem kleineren Textmodell gehen. Getestet ist das noch nicht.

## Einrichten mit Claude

Das Paket ist absichtlich leer. Es enthält keine Modelle, keine Schlüssel und keine persönlichen Einstellungen.

**Die lokale KI richtet Claude für dich ein.** Claude übernimmt dabei:

- Grafikkarte, Speicher und freien Platz prüfen
- ein passendes Textmodell vorschlagen und laden
- Stimme und Sprach-Engine laden
- ComfyUI und das Bildmodell installieren
- auf Wunsch die Modelle für sprechende Figuren holen
- am Ende prüfen, ob alles bereit ist, und mit dir ein erstes Testvideo machen

1. Klick oben auf dieser Seite auf **Code** und dann auf **Download ZIP**.
2. Entpack die ZIP-Datei, zum Beispiel auf den Desktop.
3. Öffne den Ordner in einem Assistenten, der auf deinem PC Befehle ausführen darf, zum Beispiel in Claude Code. Die ZIP nur in einen normalen Chat zu ziehen, reicht nicht.
4. Schreib:

   ```
   Richte Pixelstudio für mich ein.
   ```

Der Assistent liest [CLAUDE.md](CLAUDE.md), prüft deinen PC und schlägt dir ein passendes Textmodell vor. Vor jedem großen Download soll er dich fragen. Je nach Internetleitung dauert das Laden eine Weile. Bricht es ab, geht es beim nächsten Versuch weiter.

Du willst alles selbst machen? Dann folge Schritt für Schritt [EINRICHTEN.md](EINRICHTEN.md).

## Dein erstes Video

1. Doppelklick auf `ZENTRALE.cmd`. Das Studio öffnet sich in einem eigenen Fenster.
2. Wähl einen Stil. Zum Testen ist das Erklärvideo am einfachsten.
3. Lass das Thema leer. Dann nimmt das Studio das mitgelieferte Drehbuch.
4. Klick auf **Short erstellen**. Nach und nach erscheinen Skript und Bilder.
5. Schau die Szenen durch und ändere, was dir nicht gefällt.
6. Klick auf **Video erstellen**.

Das Ergebnis liegt auf dem Desktop im Ordner `Pixelstudio Exporte`. Jedes Video hat dort einen eigenen Ordner mit `Final.mp4`, `Thumbnail.png` und den Texten zum Posten.

## So holst du mehr heraus

- **Gib ein konkretes Thema.** „Eine Zitrone erbt ein Hotel und verdächtigt ihre Schwester“ ergibt mehr als „Drama mit Zitrone“.
- **Nutz den Stern ✦.** Er steckt in jedem Textfeld. Leere Felder füllt er aus, vorhandene Texte verbessert er.
- **Schau dir einzelne Szenen an.** „Szene ansehen“ zeigt eine Szene mit Ton, bevor das ganze Video entsteht.
- **Tausch schwache Bilder aus.** Beschreib auf Deutsch, was zu sehen sein soll, und klick auf „Neues Bild“. Eigene Fotos und Clips kannst du auf die Szene ziehen.
- **Red mit dem Chat.** „Mach Szene 3 lustiger“ ändert den offenen Short direkt.
- **Nimm eigene Musik.** Leg MP3s in den Ordner `Programm\Musik\Eigene`. Achte darauf, dass du sie benutzen darfst.
- **Lass es allein laufen.** Mit „Ohne Pause bis zum fertigen Video“ arbeitet das Studio ohne Rückfrage durch.

## Erweitern und verbessern mit Claude

Dir fehlt etwas oder du willst etwas besser haben? **Beauftrag einfach deinen Claude damit.** Du musst nicht programmieren können. Öffne den Pixelstudio-Ordner in Claude Code und schreib in normalen Worten, was du willst, zum Beispiel:

```
Bau einen neuen Stil ein: kurze Weltraum-Geschichten mit ruhiger Erzählstimme.
```

```
Mach die Untertitel größer und gelb.
```

```
Ich habe eine Grafikkarte mit 24 GB. Such ein stärkeres Textmodell und richte es ein.
```

```
Beim Erstellen kommt diese Fehlermeldung: … Finde die Ursache und behebe sie.
```

Claude findet in [CLAUDE.md](CLAUDE.md), wie das Programm aufgebaut ist und wie man es testet. Drei Tipps dazu:

- Kopier den Ordner vor größeren Umbauten, dann kannst du immer zurück.
- Gib einen Auftrag nach dem anderen und schau dir danach ein Testvideo an.
- Bitte Claude am Ende, die Tests laufen zu lassen.

Ist etwas Gutes dabei herausgekommen? Dann teil es als Pull Request, damit alle etwas davon haben. Auch dabei kann Claude dir helfen.

## Was im Hintergrund passiert

Vier Arten von KI-Modellen arbeiten nacheinander: eins für Text, eins für Stimmen, eins für Bilder und eins für sprechende Figuren. Zusammen passen sie nicht auf eine normale Grafikkarte. Das Studio lädt sie deshalb einzeln, räumt sie wieder weg und macht mit dem nächsten weiter.

Lange Sätze teilt es in kurze Aufnahmen, weil Figuren in langen Clips ihr Aussehen verlieren. Danach vergleicht es jeden Sprechclip mit dem Startbild. Weicht er zu stark ab, wird er neu gemacht.

Vor dem Schnitt sucht das Studio nach schwarzen, eingefrorenen oder zu kurzen Clips und versucht, sie zu ersetzen. Offene Aufträge bleiben auch nach einem Neustart erhalten.

<details>
<summary>Aufbau für Entwickler</summary>

| Datei in `Programm/` | Aufgabe |
|---|---|
| `einrichten.py` | prüft den PC und lädt, was fehlt |
| `zentrale.py` | lokaler Server, Warteschlange, Ablauf |
| `autor.py`, `drehbuecher.py`, `stile.py` | Skripte, fertige Drehbücher, Stile |
| `ki.py` | Textmodell |
| `bilder.py`, `flux.py`, `comfy_lokal.py` | Bilder |
| `ton.py`, `sprechen.py` | Stimmen, Musik, Geräusche, Sprechclips |
| `film.py`, `follow.py` | Schnitt, Untertitel, Follow-Knopf |
| `web/` | Oberfläche |

Die Tests brauchen weder Grafikkarte noch Modelle:

```
pip install -r Programm/requirements.txt
python Programm/tests/test_ablauf.py
```

</details>

## Wenn etwas klemmt

- **Eine Meldung erscheint:** Dort steht meist, was zu tun ist. „Nochmal“ macht an derselben Stelle weiter.
- **Zu wenig Speicher:** Schließ Spiele und andere große Programme oder nimm ein kleineres Textmodell.
- **Etwas fehlt:** Bitte deinen Assistenten, `einrichten.py pruefen` auszuführen. Das zeigt genau, was noch nicht da ist.
- **Nichts hilft:** Schreib ein [Issue](../../issues) mit der Meldung, deiner Grafikkarte und dem Stil. Schick keine Passwörter oder Schlüssel mit.

## Häufige Fragen

**Kostet das wirklich nichts?**
Das Programm ist kostenlos, und die Videos entstehen auf deinem PC. Für den KI-Assistenten beim Einrichten brauchst du eventuell ein eigenes Abo. Von Hand geht es auch ohne.

**Werden meine Daten irgendwohin geschickt?**
Skripte, Bilder, Stimmen und Videos entstehen lokal. Ins Internet geht das Studio für die Modell-Downloads und für die Trend-Suche auf YouTube, wenn du sie benutzt.

**Darf ich mit den Videos Geld verdienen?**
Mein Code erlaubt das. Die Modelle haben aber eigene Lizenzen. Beim Paket für sprechende Figuren gilt der Ton-Teil als nicht kommerziell. Prüf das vorher, Hinweise stehen in [THIRD_PARTY.md](THIRD_PARTY.md).

**Gehen auch andere Sprachen?**
Oberfläche, Stimmen und Schreibregeln sind im Moment auf Deutsch.

**Muss ich die Videos kennzeichnen?**
Viele Plattformen verlangen das bei realistischen KI-Videos. Prüf außerdem Fakten vor dem Posten und ahm keine echten Personen nach.

## Mitmachen

Fehlerberichte, neue Stile, Tests auf anderen Grafikkarten und Übersetzungen helfen am meisten. Wie das geht, steht in [CONTRIBUTING.md](CONTRIBUTING.md). Ein neuer Stil braucht nur einen Eintrag in `Programm/stile.py` und ein Drehbuch in `Programm/drehbuecher.py`.

Wenn dir das Programm gefällt, lass einen Stern da und zeig, was du damit gemacht hast.

## Wie es entstanden ist

Ich leite und teste das Projekt und baue es mit KI-Assistenten (Claude und OpenAI Codex). Sie haben den Großteil des Codes geschrieben.

## Lizenz

Der eigene Code steht unter der [MIT-Lizenz](LICENSE). Du darfst ihn benutzen, verändern und weitergeben, solange der Lizenztext dabei bleibt. Schriften und mitgelieferte Bausteine behalten ihre eigenen Lizenzen, siehe [THIRD_PARTY.md](THIRD_PARTY.md).
