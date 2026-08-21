# Comandi vocali

I comandi vocali associano una o più frasi pronunciate a un'azione. Attiva la scorciatoia globale del comando vocale, pronuncia una frase configurata e rilascia o interrompi la registrazione. Se la frase viene riconosciuta, Voice2Win esegue l'azione assegnata.

## Azioni supportate

- Avviare un programma normale.
- Esegui un programma da riga di comando con argomenti opzionali e directory di lavoro.
- Esegui un comando npm per un progetto Node.js.
- Apri una cartella.
- Apri un documento con la sua applicazione predefinita.
- Aprire un sito Web nel browser predefinito. Se non viene inserito alcuno schema, Voice2Win aggiunge `https://`.
- Invia una scorciatoia da tastiera globale.

## Crea un comando

Utilizza **Aggiungi comando** nella scheda Comando vocale. La procedura guidata prevede tre passaggi:

1. **Pronuncia o inserisci testi di comando**: aggiungi la frase principale ed eventuali alternative. Puoi anche registrare frasi con l'attuale modello di trascrizione.
2. **Seleziona tipo di comando**: scegli l'azione e se deve essere eseguita in modo silenzioso senza la piccola finestra di comando.
3. **Configura la destinazione**: seleziona il programma, la cartella, il documento, il sito Web o la scorciatoia da tastiera. Le azioni del programma possono includere parametri di avvio e una directory di lavoro.

Un comando può includere diciture alternative e riconoscimenti errati noti. L'aggiunta di varianti realistiche migliora la corrispondenza senza costringerti a ricordare una frase esatta.

## Azioni delle scorciatoie da tastiera

Puoi acquisire tutte le chiavi contemporaneamente o inserirle in sequenza. L'acquisizione sequenziale è utile quando premendo la combinazione completa si attiva immediatamente un'altra applicazione o si ruba lo stato attivo.

## Conferma di sicurezza

I comandi che avviano programmi o automatizzano l'input possono richiedere la conferma prima dell'esecuzione. Scegli una di queste modalità:

- Mostra una finestra di dialogo con un pulsante di conferma.
- Richiedere una seconda frase di conferma parlata.

È possibile separare più conferme vocali consentite con virgole. Una conferma in sospeso scade se non viene completata.

## Risultati del riconoscimento

- Un comando riconosciuto viene visualizzato prima o durante l'esecuzione dell'azione, a meno che non sia abilitata l'esecuzione silenziosa.
- Se non è possibile assegnare la voce a un comando, è possibile aggiungere la frase riconosciuta come nuovo comando o estendere l'elenco delle frasi di un comando esistente.
- È possibile eseguire ricerche nell'elenco dei comandi configurati e modificare o eliminare ciascun comando.

## Modalità e suoni di registrazione

Il comando vocale utilizza lo stesso comportamento di attesa, chiusura o doppio tocco ibrido configurato in **Impostazioni → Combinazione di tasti**. Ha i propri suoni di avvio e arresto, volume, durata e scorciatoia.

Mentre la registrazione della conversazione è attiva, i collegamenti globali alla sintesi vocale e ai comandi vocali sono disabilitati per impedire sessioni microfoniche concorrenti.

> Nota sulla piattaforma: i comandi vocali e le funzionalità di accesso remoto non sono disponibili nelle build macOS sandbox in cui il sistema operativo non consente l'avvio del processo richiesto o l'automazione globale.


