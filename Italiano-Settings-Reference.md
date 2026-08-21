# Riferimento alle impostazioni

Apri Impostazioni con il pulsante a forma di ingranaggio. **OK** convalida e salva le modifiche; **Annulla** annulla le modifiche apportate nella finestra di dialogo. Alcune modifiche ricaricano i modelli o riavviano i servizi di rete in background.

## Trascrizione audio

### Linguaggio e inserimento

- **Lingua di trascrizione**: lingua principale parlata e di output. Una scelta fissa è normalmente più affidabile di Automatica.
- **Ritardo simulazione tastiera**: 0–50 millisecondi tra gli eventi chiave simulati; aumentarlo quando un'applicazione di destinazione perde o riordina i caratteri.
- **Simulazione tastiera**: Appunti, Unicode o Scansione codice. Gli Appunti sono l'impostazione predefinita di Windows; Unicode è l'impostazione predefinita di macOS e Linux.
- **Tempo di attesa prima dell'inserimento**: ritardo nella stabilizzazione degli appunti, 0–2000 millisecondi; predefinito 40.
- **Incolla combinazione di tasti**: seleziona la scorciatoia per incollare. Le alternative possono aiutare il desktop remoto o le applicazioni terminali.
- **Raccogli l'output AI e inseriscilo in un unico passaggio**: impedisce l'inserimento parziale mentre il testo AI è ancora in arrivo; disabilitato per impostazione predefinita.
- **Ripristina appunti precedenti**: ripristina gli appunti dopo averli incollati; abilitato per impostazione predefinita.
- **Tempo di attesa prima del ripristino**: predefinito 120 millisecondi.
- **Utilizza appunti per applicazioni target problematiche**: preferisce automaticamente il robusto percorso degli appunti per obiettivi difficili noti; abilitato per impostazione predefinita.

### Formattazione della dettatura

- Converti la punteggiatura parlata.
- Rimuovere un punto finale.
- Minuscolo la prima lettera.
- Collega dettati consecutivi nella stessa applicazione.

### Registrazione

- **Sensibilità rilevamento vocale**: 0–100%; valori più bassi rilevano un parlato più tranquillo. Predefinito 35%.
- **Pulisci inizio registrazione**: ignora i primi 0–500 millisecondi per rimuovere i tasti e il rumore di manipolazione. Predefinito 250 millisecondi.
- **Normalizza automaticamente la registrazione audio**: abilitato per impostazione predefinita, livello target 85%.
- **Salva registrazioni come file WAV (Waveform Audio File Format)** — abilitato per impostazione predefinita; necessari per la riproduzione e la ritrascrizione.
- **Elimina file WAV esistenti**: elimina l'audio salvato ma conserva il testo della trascrizione.
- **Termini e nomi specialistici personalizzati**: guida Whisper verso ortografie, nomi e termini di dominio insoliti.

## Combinazione di tasti

- Selezionare il comportamento di registrazione Hold, Latch o Hybrid con doppio tocco.
- Disattiva l'audio globale mentre viene premuta una scorciatoia; abilitato per impostazione predefinita.
- Definire scorciatoie separate per la sintesi vocale e per i comandi vocali.
- Abilita i segnali di avvio e arresto in modo indipendente per ciascuna scorciatoia.
- Scegli un segnale integrato o personalizzato e regola la durata e il volume.
- I collegamenti globali duplicati vengono rifiutati, quindi due azioni non possono competere.

## Generale

### Visualizza

- **Lingua** cambia la lingua dell'interfaccia utente.
- **Utilizza tema scuro** passa dall'aspetto chiaro a quello scuro.
- **Stile indicatore di registrazione**: Livello semplice, Onda, Barre dell'onda, Livello dell'onda o Spettro.
- **Schema colori**: corallo, oceano, viola, smeraldo, tramonto, cielo, rosa, menta, ambra o ardesia.
- **Posizione e dimensione**: in alto, al centro o in basso combinato con piccolo, medio o grande.

### Comportamento dell'applicazione

- **Avvio automatico**: specifico della piattaforma. Windows offre la disattivazione, l'avvio ritardato di Esplora risorse/registro, l'Utilità di pianificazione o l'impostazione di accesso dell'app in pacchetto. Linux utilizza lo standard di avvio automatico XDG di freedesktop.org; macOS utilizza un elemento di accesso.
- **Inizia sempre con diritti elevati**: opzione dell'Utilità di pianificazione di Windows per inserire testo in applicazioni che vengono eseguite anch'esse con diritti elevati.
- **Mostra finestra di dialogo di avviso per consentire l'immissione di testo all'avvio automatico**: aiuta con il comportamento di sicurezza di Windows.
- **Mostra schermata iniziale durante il caricamento del modello**: mostra l'avanzamento dell'avvio durante l'avvio automatico.
- **Riproduci suono quando il modello viene caricato**: abilitato per impostazione predefinita; scegli suono, durata e volume.
- **Riduci a icona il programma alla chiusura**: abilitato per impostazione predefinita.
- **Controlla automaticamente gli aggiornamenti**: abilitato per impostazione predefinita.

Su Linux, lo stato **Scorciatoie da tastiera globali e inserimento testo** indica se la sessione corrente di X11 o Wayland supporta l'automazione dell'input.

### Posizioni di archiviazione

- **Salva trascrizioni in**: testo giornaliero e cronologia WAV opzionale.
- **Elimina vecchie trascrizioni/Età massima in giorni**: rimuove automaticamente la cronologia precedente all'età configurata; disabilitato per impostazione predefinita.
- **Salva modelli in**: trascrizione principale e archiviazione del modello di flusso.
- **Crea o sposta tutti i dati dell'applicazione nella mia cartella utente**: riposiziona impostazioni, registri, modelli e cronologia in una root di proprietà dell'utente selezionata. Lo spostamento avviene durante il riavvio.

## Trascrizione in tempo reale

- Abilita o disabilita il testo preliminare durante la registrazione.
- Scegli Trascrizione a blocchi o Trascrizione in streaming.
- Limitare l'altezza di visualizzazione del testo al 10–90% dell'altezza dello schermo; predefinito 50%.
- Configura i valori di finestra di blocco, hop, sovrapposizione, stabilità, silenzio e riparazione delle frasi.
- Configura il runtime del flusso, il modello veloce o accurato, la finestra di perfezionamento della frase e i modelli di flusso memorizzati nella cache.

Vedere [Trascrizione in tempo reale](https://github.com/Appshines/Voice2Win/wiki/Italiano-Real-Time-Transcription) per effetti dettagliati e impostazioni predefinite.

## Modelli di intelligenza artificiale

- Seleziona Whisper o Parrocchetto e un modello scaricato.
- Gestisci i download per ciascun motore di trascrizione.
- Assegna la trascrizione audio e il miglioramento AI al processore principale, una scheda grafica, un server AI o un altro computer Voice2Win.
- Aggiungi i profili Ollama e LM Studio e scopri i server sulla rete IPv4 locale.
- Condividi il runtime locale con altre istanze di Voice2Win utilizzando una porta e una password opzionale.
- Configura la dimensione del contesto AI, i token massimi, la temperatura, la lunghezza minima della trascrizione, il prompt del sistema e l'archiviazione del modello alternativo.

Vedere [Modelli e hardware AI](https://github.com/Appshines/Voice2Win/wiki/Italiano-AI-Models-and-Hardware) e [Miglioramento AI](https://github.com/Appshines/Voice2Win/wiki/Italiano-AI-Enhancement).

## Registrazione delle conversazioni

- Scegli e gestisci il modello di riconoscimento del relatore.
- Imposta la sensibilità di separazione degli altoparlanti da Bassa a Molto alta.
- Imposta la sensibilità del rilevamento vocale dallo 0 al 100%.

## Connessioni client

Questa scheda è visibile solo in modalità sviluppatore. Controlla il server separato della stessa rete utilizzato dal client complementare Windows:

- Consenti connessioni client.
- Scegli la porta e l'adattatore di rete.
- Copia l'indirizzo di connessione protetto da token.
- Esamina i client connessi e se ciascuno offre un microfono, scorciatoie da tastiera o entrambi.

Vedere [Client complementare](https://github.com/Appshines/Voice2Win/wiki/Italiano-Companion-Client).


