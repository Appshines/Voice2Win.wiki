# Risoluzione dei problemi

## Il modello non verrà scaricato

- Verificare l'accesso a Internet e lo spazio disponibile su disco.
- Tieni Voice2Win aperto fino al termine del download.
- Scegli una cartella di archiviazione del modello diversa o la cartella del modello AI alternativa quando l'unità corrente è piena.
- Elimina un modello incompleto in **Gestisci modelli** e riprova.

## Un modello non viene caricato o il computer diventa lento

- Scegli un modello più piccolo o più fortemente quantizzato.
- Controlla i requisiti di memoria combinati del riconoscimento vocale e del miglioramento AI.
- Assegna un carico di lavoro al processore principale e l'altro alla scheda grafica.
- Aggiorna il driver grafico in modo che Vulkan o DirectML siano disponibili.
- Se viene selezionato un server remoto, controllarne l'indirizzo, la porta, il nome del modello e lo stato della connessione.

## Il microfono è mancante o silenzioso

- Conferma l'autorizzazione del microfono del sistema operativo per Voice2Win.
- Seleziona nuovamente il dispositivo di registrazione desiderato e parla mentre guardi l'indicatore di livello.
- Assicurati che il microfono non sia disattivato nel sistema operativo o sul dispositivo.
- Ricollegare un microfono USB (Universal Serial Bus) rimosso e attendere la reinizializzazione automatica.
- Se non esiste un microfono locale, utilizzare il [Controllo remoto del dispositivo mobile](https://github.com/Appshines/Voice2Win/wiki/Italiano-Mobile-Device-Remote-Control) o un [Client complementare](https://github.com/Appshines/Voice2Win/wiki/Italiano-Companion-Client).

## Il testo non è inserito

- Posiziona il cursore in un campo modificabile prima di avviare la registrazione.
- Su Windows, se l'applicazione di destinazione viene eseguita con diritti elevati, esegui anche Voice2Win con privilegi elevati. L'opzione di avvio automatico dell'Utilità di pianificazione può farlo automaticamente.
- Prova prima l'inserimento negli Appunti, quindi Unicode o Scan Code.
- Aumenta il **ritardo della simulazione della tastiera** quando i caratteri mancano o sono fuori ordine.
- Per gli strumenti desktop e terminale remoti, prova un altro collegamento per incollare o la modalità Scansione codice.
- Non modificare la finestra attiva o la posizione del cursore durante l'esecuzione della trascrizione o della sostituzione AI.

## L'inserimento negli appunti cambia o perde il contenuto degli appunti

- Mantieni abilitato **Ripristina appunti precedenti**.
- Aumenta il **Tempo di attesa prima dell'inserimento** se il target incolla vecchi contenuti.
- Aumenta il **Tempo di attesa prima del ripristino** se la destinazione non incolla nulla o testo incompleto.
- Altre applicazioni di monitoraggio degli appunti possono vedere il contenuto temporaneo durante l'inserimento; utilizzare Unicode o Scan Code se ciò non è accettabile.

## Il riconoscimento dice "Nessun parlato rilevato"

- Parla più vicino al microfono e riduci il rumore di fondo.
- Ridurre la **Sensibilità di rilevamento del parlato** in modo che venga accettato il parlato a voce più bassa.
- Riduci **Ripulisci l'inizio della registrazione** se le registrazioni molto brevi perdono la prima parola.
- Selezionare la lingua di trascrizione fissa corretta.
- Aggiungi nomi e termini di dominio importanti in **Termini e nomi specialistici personalizzati**.

## Le scorciatoie globali non funzionano

- Assicurati che la scorciatoia sia definita e non assegnata a un'altra azione Voice2Win.
- Controlla se la registrazione delle conversazioni è attiva; disabilita temporaneamente altre scorciatoie.
- Alcune combinazioni riservate dal sistema non possono essere catturate in modo affidabile; scegli un'altra combinazione.
- Su Linux, utilizzare una sessione X11. Le sessioni Pure Wayland possono bloccare lo stato della chiave globale e l'inserimento di testo.
- In una build macOS sandbox, le restrizioni del sistema operativo possono nascondere funzionalità che richiedono l'automazione globale.

## La trascrizione in tempo reale non è disponibile

- La trascrizione a blocchi richiede che il carico di lavoro audio principale utilizzi un'accelerazione della scheda grafica adeguata e una memoria grafica sufficiente.
- La trascrizione del flusso richiede una lingua supportata e il download del modello separato.
- Su Windows, DirectML deve essere disponibile per la trascrizione del flusso della scheda grafica; selezionare il processore principale quando non lo è.
- Utilizzare **Ripristina impostazioni predefinite** dopo un'ottimizzazione aggressiva dei parametri di blocco.

## L'elaborazione e la sostituzione dell'intelligenza artificiale (AI) non funziona

- Abilita il miglioramento dell'intelligenza artificiale e scarica o seleziona un modello funzionante.
- Seleziona il testo modificabile prima di premere il collegamento sostitutivo.
- Verificare che la destinazione supporti le normali scorciatoie di copia e incolla.
- Mantieni la selezione e il cursore invariati fino al completamento della sostituzione.
- Rendi l'istruzione vocale più lunga della lunghezza minima di trascrizione configurata.

## Il dispositivo mobile non può connettersi

- Scansiona nuovamente il codice QR corrente; un collegamento di sicurezza rotante cambia dopo il riavvio.
- In modalità locale, collega entrambi i dispositivi allo stesso Wi-Fi e disattiva temporaneamente i dati mobili.
- Scegli l'adattatore di rete corretto e apri la porta del firewall quando richiesto.
- Per utilizzare il microfono del telefono, installa e attendi il certificato CA generato, riapri l'indirizzo protetto e consenti l'accesso al microfono del browser.
- Nella modalità Funnel di Tailscale, verifica l'installazione, l'accesso, l'approvazione del Funnel e l'accesso a Internet di Tailscale su entrambi i dispositivi.
- Utilizza **Ricostruisci connessione** dal pannello di aiuto per la connessione.

## Il client complementare non può connettersi

- Confermare che le connessioni client siano abilitate sull'host.
- Copia un nuovo indirizzo di connessione protetto da token.
- Verificare che l'adattatore host e il client selezionati siano sulla stessa rete.
- Consentire la porta configurata attraverso il firewall host.
- Abilita almeno il trasferimento del microfono o del collegamento nel client.

## Sei ancora bloccato?

Raccogli lo stato esatto o il testo dell'errore, la versione di Voice2Win, il sistema operativo, il modello selezionato e l'assegnazione dell'hardware pertinente, quindi apri un [problema GitHub](https://github.com/Appshines/Voice2Win/issues). Non allegare registrazioni private, token di accesso, password o file di registro completi senza prima esaminarli.


