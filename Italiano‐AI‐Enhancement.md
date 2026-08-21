# Miglioramento dell'intelligenza artificiale

Il miglioramento dell'intelligenza artificiale (AI) utilizza un modello linguistico locale per rivedere il testo trascritto. Può rendere più fluido il fraseggio, rimuovere ripetizioni che distraggono, migliorare la leggibilità e seguire istruzioni personalizzate. I modelli integrati vengono eseguiti sul tuo computer; il testo non viene inviato a un servizio cloud.

## Abilita e seleziona un modello

Apri la scheda **Miglioramento AI** e attiva il miglioramento AI. Seleziona un modello adatto alla memoria di sistema e alla memoria grafica disponibili, quindi scaricalo. Voice2Win mostra se il modello è disponibile localmente, in caricamento, attivo o in stato di errore.

I modelli più piccoli e maggiormente quantizzati si caricano più velocemente e utilizzano meno memoria. I modelli più grandi e le varianti con precisione più elevata possono produrre risultati migliori ma richiedono più memoria e richiedono più tempo. Se Voice2Win avvisa che i modelli vocali e AI selezionati sono vicini o superiori alla capacità della memoria grafica, scegli un modello più piccolo o assegna un carico di lavoro al processore principale.

## Miglioramento predefinito

L'**Istruzione standard (prompt predefinito)** viene eseguita automaticamente dopo il normale riconoscimento vocale quando è abilitata. Il suo comportamento predefinito è quello di rivedere la trascrizione senza cambiarne il significato e produrre solo il testo finale.

Se l'istruzione standard è disabilitata, viene inserita la dettatura normale senza miglioramento dell'intelligenza artificiale.

## Istruzioni IA personalizzate

Crea ulteriori richieste per flussi di lavoro specializzati. Ogni prompt può avere:

- Un titolo.
- Uno stato abilitato o disabilitato.
- La propria scorciatoia da tastiera globale.
- Testo di istruzioni inviato con la trascrizione.
- Un'opzione per copiare il testo attualmente selezionato nell'istruzione.
- Testo di istruzioni separato prima e dopo il contenuto selezionato.

Premendo una scorciatoia personalizzata per il prompt si registra il parlato come una normale dettatura, quindi si applica quel prompt specifico invece di quello predefinito. Gli esempi includono il riepilogo, il cambiamento di tono, la traduzione o la formattazione di una nota dettata.

## Elaborazione e sostituzione AI

Questo flusso di lavoro modifica il testo direttamente in un'altra applicazione:

1. Selezionare il testo modificabile nell'applicazione di destinazione.
2. Premere il collegamento configurato **Elaborazione e sostituzione AI**.
3. Pronuncia un'istruzione come "Traduci in inglese" o "Correggi l'ortografia".
4. Voice2Win copia la selezione, invia il testo selezionato e le istruzioni vocali al runtime AI configurato e sostituisce la selezione con il risultato.

L'applicazione di destinazione deve supportare le normali operazioni di copia e incolla. Non spostare la selezione o il cursore mentre l'operazione è in esecuzione. Se nessuna selezione può essere copiata, l'istruzione è troppo breve o il modello non restituisce alcun output, Voice2Win lascia invariato il testo originale e mostra un messaggio indicatore.

## Parametri di miglioramento dell'IA

Le impostazioni predefinite sono adatte alla maggior parte degli utenti:

| Impostazione | Predefinito | Effetto |
| --- | ---: | --- |
| Dimensione contesto | 4096| Quantità di testo che il modello può considerare contemporaneamente. Valori più alti richiedono più memoria. |
| Gettoni massimi | 512| Lunghezza massima di uscita. Valori più alti consentono risultati più lunghi. |
| Temperatura | 0,2 | I valori più bassi sono più contenuti e coerenti; valori più alti sono più creativi. |
| Lunghezza minima della trascrizione | 20 caratteri | Le registrazioni più brevi saltano il miglioramento dell'IA. |
| Richiesta di sistema | Ruolo e regole integrati | Inviato prima delle richieste di miglioramento ordinarie. Un valore vuoto non invia alcun prompt di sistema. |

La richiesta di sistema non si applica ai modelli di elaborazione e sostituzione AI perché contengono già le istruzioni complete.

## Archiviazione e autonomia

I modelli AI normalmente utilizzano l'area di archiviazione dei modelli. È possibile definire una cartella alternativa del modello AI, preferibilmente su un'altra unità, e copiare lì i download esistenti.

AI Enhancement può essere eseguito sul processore principale, su una scheda grafica compatibile, su Ollama, LM Studio o su un'istanza Voice2Win condivisa. Vedere [Modelli e hardware AI](https://github.com/Appshines/Voice2Win/wiki/Italiano-AI-Models-and-Hardware).


