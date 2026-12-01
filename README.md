# Beats

**Beats** è un'app per Windows con cui ascolti Apple Music in una finestra tutta sua, più curata e più comoda del sito nel browser.
Ha temi, effetti che si muovono a ritmo di musica, un lettore grande a schermo intero con i testi, la coda dei brani, AirPlay, le statistiche di ascolto e molto altro.

Questo repository contiene solo gli **aggiornamenti** di Beats: le copie installate li trovano e li scaricano da qui da sole.

> Beats è un progetto personale, non ufficiale, e non è collegato in alcun modo ad Apple.
> Per ascoltare la musica serve un abbonamento Apple Music.

---

## Cosa serve

- Windows 10 o Windows 11 (64 bit)
- Un abbonamento ad Apple Music e il tuo Apple Account
- Una connessione a Internet

## Installazione

1. Ricevi il file **`Beats-Setup-<versione>.exe`** da chi ti ha passato Beats.
2. Fai doppio clic sul file e segui le istruzioni.
   Beats si installa solo per il tuo utente: non servono permessi da amministratore.
3. Apri Beats e accedi con il tuo Apple Account, come sul sito di Apple Music.

Windows potrebbe mostrare l'avviso «Windows ha protetto il PC», perché l'installatore non ha una firma commerciale.
In quel caso clicca **Ulteriori informazioni**, poi **Esegui comunque**.

### Disinstallare

Vai in **Impostazioni di Windows → App → App installate**, cerca **Beats** e scegli **Disinstalla**.

---

## Funzioni principali

### Ascolto
- Tutto il catalogo e la tua libreria di Apple Music, con l'accesso del tuo account.
- **Lettore grande** con copertina, testi sincronizzati e comandi, anche **a schermo intero**.
- **Coda e cronologia** nel lettore grande: riordini i brani trascinandoli, salti a un brano, ne togli uno.
- **AirPlay**: ascolti su HomePod e Apple TV della tua rete.
- Scelta dell'**uscita audio**, **qualità di streaming** e **dissolvenza** su play e pausa.
- **Pausa automatica** se scolleghi le cuffie.
- **Volume all'avvio** e niente sospensione del PC mentre suona la musica.
- **Timer di spegnimento** della musica.

### Libreria
- Viste di Beats per **Brani**, **Album** e **Artisti**, ordinate per data di aggiunta, accanto alla barra laterale.
- **Ricerca rapida**.
- **Statistiche di ascolto**: brani, artisti e tempo di ascolto.

### Aspetto
- Temi completi (tra cui **Cyber**, **Gengy** e **Steampunk**), modalità chiara o scura e colore d'accento.
- Vetro sfocato dietro i pannelli, riflessi, opacità di barra laterale, pannelli e player.
- Sfondo personalizzato, con sfocatura, luminosità, saturazione, velatura, vignettatura e grana da pellicola.
- Angoli di copertine e pannelli, intensità delle ombre, dimensione dell'interfaccia e carattere a scelta.
- Si possono esportare e importare i temi.

### Effetti a ritmo di musica
Nel lettore grande, dietro i comandi, un effetto si muove con la musica che stai ascoltando:
**Onde**, **Spettro**, **Costellazione**, **Matrice**, **Linea**, **Scintille**, **Fuochi**, **Aurora** e **Bagliore**.
Si scelgono, o si spengono, in **Impostazioni → Lettore grande**.
Dietro la colonna dei comandi l'effetto si attenua, così pulsanti e tempi restano leggibili.

### Finestra e sistema
- **Scorciatoie globali**: play/pausa, brano precedente e successivo, aggiungi ai preferiti, anche con Beats in secondo piano.
- Icona nell'area di notifica. Con la **X** scegli se chiudere Beats o lasciarlo in background.
- **Avvio con Windows** e finestra sempre in primo piano.
- **Notifica al cambio brano** e brano in ascolto nel titolo della finestra.
- Quando Beats non è in primo piano ferma le animazioni, per non pesare su giochi e altri programmi.

### Collegamenti
- **Last.fm**: invia i brani che ascolti al tuo profilo (scrobbling).
- **Discord**: mostra sul tuo profilo cosa stai ascoltando.

---

## Aggiornamenti

Beats controlla gli aggiornamenti da solo all'avvio e ogni 6 ore.
Quando ne esce uno compare un avviso: clicca **Installa ora** e Beats si aggiorna e si riapre in pochi secondi.
Puoi anche controllare a mano in **Impostazioni → Aggiornamenti → Controlla adesso**.

Ogni aggiornamento è un file zip di poche centinaia di KB.
Prima di installarlo, Beats ne controlla l'impronta digitale (SHA-256) e lo scarta se non coincide con quella pubblicata.

### Cosa c'è in questo repository

| File | A cosa serve |
| --- | --- |
| `latest.json` | Numero dell'ultima versione, nome dello zip, impronta SHA-256, note e data |
| `beats-<versione>.zip` | I file dell'app per quella versione |
| `README.md` | Questa pagina |

Qui resta solo l'ultima versione. Le precedenti sono nella cronologia del repository.

---

## Privacy

- L'accesso ad Apple Music avviene sul sito di Apple: Beats non vede né salva la tua password.
- Impostazioni, statistiche e cronologia d'ascolto restano sul tuo PC.
- Beats non ha server suoi: si collega ad Apple Music, a GitHub per gli aggiornamenti e, se li attivi tu, a Last.fm e Discord.

---

## Problemi comuni

**La musica non parte o dice che il contenuto è protetto.**
Chiudi Beats e riaprilo. Se succede ancora, controlla che Windows sia aggiornato e reinstalla Beats con l'ultimo installatore.

**Non vedo l'avviso dell'aggiornamento.**
Apri **Impostazioni → Aggiornamenti → Controlla adesso**.

**Beats occupa risorse mentre gioco.**
Attiva **Ferma le animazioni quando Beats non è in primo piano** nelle impostazioni.
