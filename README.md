# Glitchbox — effetti glitch e retrò per i tuoi video

Un'app nel browser per dare ai video un look glitch, VHS, CRT o 8-bit. Carichi un video, accendi gli effetti, vedi il risultato in diretta ed esporti il video finito con l'audio originale. Tutto avviene sul tuo dispositivo: il video non viene caricato da nessuna parte.

- **7 moduli di effetti** combinabili, ognuno con i suoi parametri.
- **Preset pronti:** Pulito, VHS '89, Glitch, CRT arcade, 8-bit, Super 8, Vaporwave, più un tasto per combinazioni casuali.
- **Anteprima in tempo reale** con shader WebGL.
- **Esporta video** con l'audio originale e **Salva frame** come immagine.
- La durata nel file esportato è corretta, così i social non tagliano il video ai primi 3 secondi.

| File | Cosa contiene |
|---|---|
| `index.html` | l'app completa in un solo file (HTML, CSS, JavaScript e shader) |

---

## 1. Installazione

Non serve installare nulla.

- **Dal computer:** scarica `index.html` e aprilo con Chrome o Edge (puoi anche trascinare il video sulla pagina).
- **Online con GitHub Pages:** vai su **Settings → Pages**, scegli **Deploy from a branch**, branch `main` e cartella `/ (root)`, poi **Save**. L'app sarà su `https://drew1981.github.io/glitchbox/`.
- **Sul telefono come app:** apri il link con Chrome e scegli **⋮ → Aggiungi a schermata Home**.

## 2. Uso

1. All'apertura gli effetti girano già su delle barre di colore di prova.
2. **Carica video** (o trascinalo sulla pagina dal computer).
3. Scegli un preset oppure accendi i moduli e regola i cursori.
4. **Esporta video**: il video viene riprodotto e registrato in tempo reale con gli effetti. Alla fine premi **Salva video**.
5. **Salva frame** salva il fotogramma corrente come immagine.

Durante l'export resta sulla pagina con lo schermo acceso; dopo la registrazione compare per un attimo "Sto preparando il file…" mentre viene sistemata la durata.

## 3. Moduli ed effetti

| Modulo | Parametri |
|---|---|
| Separazione RGB | Intensità, Direzione |
| Glitch digitale | Quantità, Dimensione dei blocchi, Velocità |
| VHS | Ondeggiamento del nastro, Disturbo di tracking, Sbavatura del colore |
| Schermo CRT | Linee di scansione, Curvatura, Griglia RGB, Vignettatura |
| 8-bit | Dimensione dei pixel, Riduzione dei colori, Dithering |
| Pellicola e colore | Grana, Viraggio seppia, Sfarfallio, Saturazione, Tonalità |
| Scie | Persistenza, Deriva |

## 4. Note tecniche

- Gli effetti sono shader WebGL applicati fotogramma per fotogramma; l'export usa MediaRecorder sul canvas più la traccia audio del video.
- Un modulo di rimontaggio riscrive la durata nell'intestazione dei file MP4/WebM senza ricodificare, perché i file registrati dal browser riportano spesso una durata sbagliata.
- Font Archivo da Google Fonts.

---

Un progetto di **wired.velvet** · [Instagram](https://www.instagram.com/wired.velvet/)
