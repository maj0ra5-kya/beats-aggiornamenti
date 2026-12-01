# Beats

Beats è un'app per Windows che ho fatto per ascoltare Apple Music fuori dal browser. Dentro c'è Apple Music vero e proprio, con il tuo account e la tua libreria, ma in una finestra pensata per stare aperta tutto il giorno: temi, un lettore grande con i testi, la coda dei brani, AirPlay, le statistiche di ascolto e qualche effetto che si muove a tempo di musica.

Non è un'app ufficiale e Apple non c'entra niente. Per ascoltare serve comunque un abbonamento ad Apple Music.

Questo repository non contiene il codice da compilare, ma solo gli aggiornamenti: è da qui che le copie installate scaricano le versioni nuove.

## Installazione

Ti serve un PC con Windows 10 o 11 a 64 bit, una connessione a Internet e un Apple Account con l'abbonamento attivo.

L'installatore, `Beats-Setup-<versione>.exe`, non lo trovi qui perché è troppo grande per questo repository: te lo passa direttamente chi ti ha consigliato Beats. Basta aprirlo e seguire i passaggi. Beats si installa solo per il tuo utente, quindi non chiede i permessi da amministratore. Alla prima apertura accedi con il tuo Apple Account, esattamente come faresti sul sito di Apple Music.

Può darsi che Windows mostri l'avviso «Windows ha protetto il PC», perché l'installatore non ha una firma commerciale. Se succede, clicca su «Ulteriori informazioni» e poi su «Esegui comunque».

Per toglierlo si passa dalle impostazioni di Windows, in App › App installate, come per qualsiasi altro programma.

## Cosa sa fare

Il cuore di Beats è il lettore grande: copertina, testi sincronizzati e comandi, anche a schermo intero. Da lì apri la coda, dove puoi riordinare i brani trascinandoli, saltare a quello che vuoi o toglierne uno, e la cronologia di quello che hai ascoltato. Con AirPlay mandi la musica su HomePod e Apple TV di casa.

Brani, album e artisti della tua libreria hanno delle viste apposite, ordinate per data di aggiunta, così ritrovi subito le ultime cose che hai salvato. C'è anche una pagina di statistiche con i brani e gli artisti che ascolti di più e il tempo passato ad ascoltare.

L'aspetto si può cambiare parecchio. Ci sono alcuni temi completi (Cyber, Gengy, Steampunk), la modalità chiara o scura e il colore d'accento. Si può regolare il vetro sfocato dei pannelli, mettere uno sfondo tuo e scegliere il carattere e gli angoli delle copertine. I temi si possono anche esportare e passare agli amici.

Nel lettore grande, dietro i comandi, può girare un effetto che segue la musica: onde, spettro, costellazione, matrice, linea, scintille, fuochi, aurora o un semplice bagliore. Si sceglie, o si spegne, nelle impostazioni del lettore grande.

Poi ci sono le comodità di tutti i giorni:
- scorciatoie da tastiera che funzionano anche con Beats in secondo piano;
- l'icona nell'area di notifica;
- l'avvio insieme a Windows;
- la notifica quando cambia brano;
- la pausa automatica se stacchi le cuffie;
- un timer per fermare la musica dopo un po'.

Quando Beats non è la finestra in primo piano, le animazioni si fermano, così non rubano risorse ai giochi.

Se vuoi, Beats può anche mandare i brani che ascolti al tuo profilo Last.fm e mostrare su Discord cosa stai sentendo.

## Aggiornamenti

Non devi fare niente: Beats controlla da solo all'avvio e poi ogni sei ore. Quando c'è una versione nuova compare un avviso con il pulsante «Installa ora», e in pochi secondi Beats si aggiorna e si riapre. Se vuoi controllare subito, trovi il pulsante nelle impostazioni, alla voce Aggiornamenti.

Ogni aggiornamento è un file zip di poche centinaia di KB. Prima di installarlo, Beats ne confronta l'impronta digitale (SHA-256) con quella pubblicata e lo scarta se non coincide.

In questo repository ci sono tre file. In `latest.json` ci sono il numero dell'ultima versione, il nome dello zip, la sua impronta, le note e la data. Accanto c'è lo zip dell'ultima versione (`beats-<versione>.zip`), e infine questa pagina. Le versioni precedenti restano nella cronologia del repository.

## Privacy

L'accesso ad Apple Music avviene sul sito di Apple, quindi Beats non vede e non salva la tua password. Impostazioni, statistiche e cronologia restano sul tuo PC. Beats non ha server suoi: parla con Apple Music, con GitHub per gli aggiornamenti e, solo se lo attivi tu, con Last.fm e Discord.

## Se qualcosa non va

Se la musica non parte, o compare un messaggio sui contenuti protetti, di solito basta chiudere e riaprire Beats. Se il problema resta, aggiorna Windows e reinstalla Beats con l'installatore più recente.

Se un aggiornamento sembra non arrivare, fai un controllo a mano dalle impostazioni.

Se mentre giochi Beats ti sembra pesante, attiva l'opzione che ferma le animazioni quando Beats non è in primo piano.
