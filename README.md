# diretta_radio
Le stazioni radio italiane più ascoltate in diretta con mini-player integrato, equalizzatore live e Picture-in-Picture.

# Descrizione Approfondita — Radio Italia Live

## 1. Panoramica del Progetto
**Radio Italia Live** è una web app moderna, leggera e interamente autoportante (*single-file*), progettata con approccio **touch-first** per offrire l'ascolto immediato delle **18 emittenti radiofoniche italiane più seguite**.

L'applicazione nasce con una doppia vocazione architetturale:
* **Incorporamento nativo su Google Sites:** funziona interamente in un unico file HTML/CSS/JS senza dipendenze da `localStorage` o server esterni proprietari, evitando qualsiasi blocco di sicurezza negli `<iframe>` sandboxed.
* **Applicazione Desktop/Tablet per Windows 10 e Windows 11 (Microsoft Store):** integra al suo interno tutti i metadati PWA, un Service Worker ottimizzato per lo streaming continuo e un generatore automatico di pacchetti `.zip` pronti per **PWABuilder**.

---

## 2. Interfaccia Utente (UI) e Esperienza Touch (UX)

### Mini-Player Integrato Sovrapposto al Logo
Il cuore distintivo dell'interfaccia è la gestione della riproduzione **direttamente all'interno della cella della stazione selezionata**:
* Toccando o cliccando una radio, lo streaming parte all'istante e, sopra il riquadro del logo, compare con transizione fluida un **overlay vetro-smerigliato** (`backdrop-filter: blur(7px)`).
* Il mini-player lascia intravedere il logo dell'emittente sullo sfondo e mette a portata di pollice tutti i controlli essenziali:
  * **Equalizzatore animato a 4 bande** e badge di stato in tempo reale (*CONNESSIONE...*, *IN ONDA*, *BUFFER...*, *IN PAUSA*, *RIPROVA*).
  * **Pulsante centrale Play/Pausa** circolare con anello luminoso pulsante (`live-pulse-ring`) calibrato sul colore ufficiale dell'emittente.
  * **Controllo Volume touch** con slider continuo e tasto **Muto** rapido.
  * **Pulsante Picture-in-Picture** per sganciare il player in primo piano.
  * **Pulsante Chiudi (`✕`)** che interrompe lo streaming e ripristina la cella con il logo pulito.

### Doppia Visualizzazione: Griglia ed Elenco
Dalla barra superiore (*header sticky*) è possibile alternare istantaneamente tra due layout responsivi:
* **Vista Griglia:** card ad alto impatto visivo (da 2 colonne su smartphone fino a 5 colonne su schermi desktop ampi) con riquadro logo in formato `16:11`, titolo e slogan dell'emittente.
* **Vista Elenco:** righe orizzontali compatte ideali per la consultazione rapida su dispositivi touch, in cui il mini-player si adatta automaticamente alle dimensioni del riquadro logo laterale mantenendo controlli ergonomici e slider volume dedicato.

### Ricerca Istantanea e Filtri per Genere
* **Barra di ricerca in tempo reale:** filtra istantaneamente le stazioni per nome, slogan o categoria, con pulsante di cancellazione rapida (`✕`) e schermata dedicata di ripristino in caso di nessun risultato.
* **Pillole di categoria scorrevoli:** barra orizzontale ottimizzata per lo scorrimento touch con 7 filtri rapidi: *Tutte*, *Hit & Pop*, *Italiana*, *Rock*, *Dance & Urban*, *News & Talk* e *Rai*.

---

## 3. Catalogo Emittenti e Pipeline Resiliente per i Loghi
L'app include **18 emittenti nazionali** (RTL 102.5, RDS, Radio Deejay, Radio 105, Radio Italia, Virgin Radio, R101, Radio Kiss Kiss, Rai Radio 1, Rai Radio 2, Rai Radio 3, Radio 24, Radio m2o, Radio Capital, Radio Monte Carlo, Radio Subasio, Radiofreccia e Radio Zeta).

Per garantire che ogni stazione mostri sempre la propria icona senza immagini rotte, l'app adotta un **sistema di caricamento loghi a 4 livelli di fallback**:
1. **Sorgente Primaria (CDN):** immagini ad alta compatibilità dall'archivio GitHub `maginetweb-arch/TVITALIA` (cartella `RDL`) servite tramite rete CDN **jsDelivr**.
2. **Sorgente Secondaria (Raw GitHub):** fallback automatico diretto su `raw.githubusercontent.com`.
3. **Sorgente Terziaria (Archivio TV/Radio):** collegamento ai loghi PNG dell'archivio `Tundrak/IPTV-Italia` per le emittenti con simulcast televisivo.
4. **Paracadute Vettoriale Integrato:** loghi **SVG vettoriali personalizzati** con i colori ufficiali di ciascuna radio incorporati nel codice, attivi anche in totale assenza di connessione alle CDN esterne.

---

## 4. Motore Audio Multi-Mirror e Auto-Riparazione
Per superare le restrizioni dei browser moderni sull'autoplay e garantire continuità di ascolto, il motore audio implementa:
* **Avvio Sincrono al Gesto Utente:** la chiamata `audio.play()` viene eseguita in modo sincrono all'interno dell'evento `click`/`touch`, assicurando la partenza immediata su iOS, Android, Chrome, Edge e Safari.
* **Supporto Dual-Protocol:** riproduzione nativa HTML5 `<audio>` per i flussi Shoutcast/Icecast (MP3/AAC) affiancata dalla libreria **`hls.js`** per gli stream ufficiali adattivi in formato `.m3u8`.
* **Waterfall Failover con Watchdog:** ogni emittente dispone di più URL di streaming; se un flusso non risponde entro **4,5 secondi** o restituisce un errore, il watchdog passa automaticamente al mirror successivo senza intervento dell'utente.
* **Auto-Riparazione Silenziosa in Background:** durante l'avvio di una stazione, l'app interroga in modo asincrono le API HTTPS pubbliche di **Radio-Browser** (`de1.api.radio-browser.info`) per accodare ulteriori stream verificati come riserva dinamica.

---

## 5. Equalizzatore Ibrido in Tempo Reale (`EqualizerEngine`)
Per animare le barre dell'equalizzatore senza mai rischiare che un server radio privo di header CORS blocchi l'audio principale, è stato sviluppato un motore a doppio binario:
1. **Analisi Spettrale Reale (Web Audio API FFT):** un elemento audio secondario silenziato (`#audioAnalyserProbe`) collegato a un nodo `AnalyserNode` (`fftSize = 128`) analizza a 60 fps le reali bande di frequenza (bassi, medio-bassi, medio-alti e alti) sugli stream compatibili CORS.
2. **Simulazione Reattiva Intelligente:** per i flussi che non espongono header CORS, le barre vengono modulate dinamicamente in tempo reale in base al **volume impostato**, allo **stato Muto**, al **buffering** e a **profili ritmici specifici per genere** (es. maggiore spinta sulle basse frequenze per *Dance* e *Rock*, andamento più vocale per *News & Talk* e *Rai*).

---

## 6. Picture-in-Picture (PiP) Ibrido a 3 Livelli & Media Session API
L'app consente di continuare a controllare la radio mentre si usano altre schede o applicazioni grazie a un sistema **Picture-in-Picture** che si adatta automaticamente al dispositivo e al browser in uso:
1. **Livello 1 — Document Picture-in-Picture API (Desktop Chromium / Windows App):** apre una vera finestrella flottante *always-on-top* con il logo della stazione, stato live, equalizzatore sincronizzato, tasti *Precedente*, *Play/Pausa*, *Successiva* e pulsante *Muto* bidirezionale.
2. **Livello 2 — Offscreen Canvas + Video PiP Nativo (Smartphone, Tablet e Safari):** disegna in tempo reale a ogni frame su un `<canvas>` nascosto (`480×270`) il tema colore della radio, il logo, lo stato e un equalizzatore a 12 bande, trasmettendo il flusso video (`captureStream`) a un `<video>` proxy per attivare il PiP nativo del sistema operativo.
3. **Livello 3 — Mini-Player Flottante Trascinabile (Fallback per Google Sites):** qualora l'iframe di Google Sites blocchi per policy di sicurezza le API PiP di sistema, l'app attiva istantaneamente un widget flottante all'interno della pagina, trascinabile liberamente con il dito o il mouse.

In parallelo, l'integrazione con la **Media Session API** permette di visualizzare nome, slogan e logo della radio nella schermata di blocco dei dispositivi mobili e nel centro notifiche multimediale di Windows 10/11, abilitando i tasti fisici della tastiera (*Play*, *Pausa*, *Traccia precedente/successiva*, *Stop*).

---

## 7. Esportazione per Google Sites e Pacchetto Windows Store (PWA)
Nella barra superiore dell'applicazione sono integrati strumenti pronti per la distribuzione:
* **Scarica ZIP (`radio-italia-live-pwa.zip`):** un compressore ZIP puro sviluppato in JavaScript (senza librerie esterne, con calcolo CRC32 e intestazioni PKZIP standard) genera al volo un archivio completo pronto per **PWABuilder.com**, contenente:
  * `index.html` (pulito e predisposto con metadati PWA)
  * `manifest.json` (configurato con `display: "standalone"`, `id` univoco e icone `any` + `maskable`)
  * `sw.js` (Service Worker con cache offline dell'interfaccia e bypass automatico dei flussi audio live)
  * `icon-192.png` e `icon-512.png` (generate dinamicamente via Canvas)
  * `LEGGIMI-PWABUILDER.txt` con le istruzioni di pubblicazione su Microsoft Partner Center.
* **Resilienza negli Ambienti Ristretti:** il download supporta `showSaveFilePicker`, il download diretto tramite Blob URL, un link fallback in Base64 e un pulsante per copiare un **comando PowerShell** che genera lo `.zip` direttamente sul Desktop di Windows.
* **Adattamento Standalone Automatico:** quando l'app viene avviata come applicazione Windows installata (`display-mode: standalone`), i pulsanti di esportazione si nascondono automaticamente per offrire un'esperienza nativa pulita.
* **Incorpora su Google Sites:** permette di copiare l'intero codice sorgente HTML pulito con un solo tocco per incollarlo direttamente in *Inserisci → Incorpora → Incorpora codice*.
