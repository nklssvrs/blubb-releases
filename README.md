# Blubb

Blubb ist eine kleine Mac-App für die Menüleiste. Sie startet ein Sprachmodell, das komplett auf dem eigenen Mac läuft
(Qwen 3.8 27B über llama.cpp), und bringt ein Chatfenster, ein Schnellfenster für markierten Text und eine Aufgabenliste mit.

Hier liegt nur die fertige App zum Laden. Blubb aktualisiert sich von hier aus selbst: Gibt es eine neue Fassung,
erscheint in der Karte ein Hinweis mit dem Knopf „Aktualisieren“.

## Was der Mac braucht

- Apple-Chip (M1 oder neuer)
- 32 GB Arbeitsspeicher oder mehr. Das Modell belegt wach rund 22 GB.
- macOS 11 oder neuer, etwa 25 GB freier Platz

## Einrichten

1. **llama.cpp installieren.** Dafür muss [Homebrew](https://brew.sh) da sein. Im Terminal:

   ```bash
   brew install llama.cpp
   ```

2. **Die zwei Modell-Dateien laden** (zusammen etwa 21 GB, das dauert). Sie kommen von Hugging Face aus dem Repo
   [ggml-org/Qwen3.8-27B-GGUF](https://huggingface.co/ggml-org/Qwen3.8-27B-GGUF) und müssen im Ordner `~/llama-models` liegen:

   ```bash
   mkdir -p ~/llama-models && cd ~/llama-models && for f in Qwen3.8-27B-Q4_K_M.gguf mtp-Qwen3.8-27B-Q4_0.gguf; do curl -L -C - --fail -o "$f" "https://huggingface.co/ggml-org/Qwen3.8-27B-GGUF/resolve/main/$f"; done
   ```

3. **Blubb laden.** Unter [Releases](../../releases/latest) die Datei `Blubb.app.tar.gz` laden, doppelklicken und die
   entpackte `Blubb.app` in den Ordner „Programme“ ziehen.

4. **Beim ersten Start freigeben.** Die App ist nicht bei Apple beglaubigt, macOS blockt sie deshalb einmal.
   Systemeinstellungen → Datenschutz & Sicherheit → nach unten scrollen → „Dennoch öffnen“.

5. **Blubb in der Menüleiste anklicken** und unter „Modell“ Qwen starten.

## Zuhören und Diktieren (optional)

Ab Fassung 0.4.0 kann Blubb mitschreiben, was der Mac abspielt (Reiter „Notizen“ → „Zuhören“), und Sprache
ins Schnellfenster schreiben (⌘< gedrückt halten und reden). Beides braucht die Spracherkennung Whisper auf dem
Mac; alles andere läuft auch ohne.

1. **whisper.cpp installieren:**

   ```bash
   brew install whisper.cpp
   ```

2. **Das Whisper-Modell laden** (1,6 GB). Es kommt von Hugging Face aus dem Repo
   [ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp) und muss im Ordner `~/llama-models/whisper` liegen:

   ```bash
   mkdir -p ~/llama-models/whisper && curl -L -C - --fail -o ~/llama-models/whisper/ggml-large-v3-turbo.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo.bin
   ```

Fehlt eines von beiden, sagt Blubb das beim ersten Versuch. Der Ton wird nie gespeichert und verlässt den Mac nicht.

## Freigaben, je nachdem, was du nutzt

- **Schnellfenster** (⌘<, liest markierten Text und setzt das Ergebnis ein): Systemeinstellungen →
  Datenschutz & Sicherheit → Bedienungshilfen → Blubb einschalten.
- **WhatsApp lesen:** braucht die WhatsApp-App für den Mac und Systemeinstellungen → Datenschutz & Sicherheit →
  Festplattenvollzugriff → Blubb einschalten. Blubb liest nur; senden oder löschen kann es nicht.
- **Diktieren:** Beim ersten Mal fragt macOS, ob Blubb das Mikrofon nutzen darf. Später zu finden unter
  Systemeinstellungen → Datenschutz & Sicherheit → Mikrofon.
- **Zuhören:** Beim ersten Mal fragt macOS, ob Blubb den Systemton aufnehmen darf. Später zu finden unter
  Systemeinstellungen → Datenschutz & Sicherheit → Bildschirm- & Systemaudioaufnahme → „Nur Systemaudioaufnahme“.

## Gut zu wissen

- Alles bleibt auf dem eigenen Mac: Unterhaltungen, Gedächtnis, Aufgaben. Das Modell braucht kein Internet.
- Ins Netz geht Blubb nur für die Update-Prüfung hier und, falls eingerichtet, für PM-Pilot.
- Updates sind signiert: Blubb installiert nur Fassungen, die mit dem Schlüssel des Herausgebers unterschrieben sind.
