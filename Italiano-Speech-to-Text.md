# Discorso al testo

La sintesi vocale è il normale flusso di lavoro di dettatura. Voice2Win registra mentre la sua scorciatoia globale è attiva, trascrive l'audio localmente, facoltativamente migliora il risultato con l'intelligenza artificiale locale e inserisce il testo finale nell'applicazione che era attiva all'avvio della registrazione.

## Modalità di registrazione

La modalità è condivisa dalle scorciatoie Voce in testo e Comando vocale.

| Modalità | Come funziona |
| --- | --- |
| Tieni premuto | Tieni premuta la scorciatoia mentre parli. Rilasciandolo si termina la registrazione e si avvia la trascrizione. |
| Fermo | Premi e rilascia una volta per iniziare, parla, quindi premi e rilascia di nuovo per interrompere. |
| Doppio tocco ibrido | Tieni premuto normalmente o premi due volte brevemente la scorciatoia per accedere alla modalità di blocco. Premere ancora una volta per interrompere una registrazione bloccata. |

La modalità viene selezionata in **Impostazioni → Combinazione di tasti**.

## Flusso di lavoro normale

1. Passare all'applicazione di destinazione e posizionare il cursore.
2. Inizia la registrazione con la scorciatoia configurata.
3. Parla in modo naturale. L'indicatore di registrazione sullo schermo conferma che Voice2Win è in ascolto.
4. Termina la registrazione. A seconda delle impostazioni, il testo preliminare potrebbe già essere visibile.
5. Voice2Win trascrive, formatta, facoltativamente migliora e inserisce il risultato.

Premere `Escape` quando una trascrizione o un'operazione AI impiega insolitamente tempo e il suggerimento di annullamento è visibile.

## Selezione della lingua e termini specialistici

Seleziona la lingua che parli principalmente e in cui deve essere scritto il testo. Questa rimane la scelta giusta anche se il dettato contiene parole straniere comuni. Il rilevamento automatico può essere utile per le lingue che cambiano frequentemente, ma una lingua fissa è generalmente più affidabile.

Utilizza **Termini e nomi specialistici personalizzati** in **Impostazioni → Trascrizione audio** per aggiungere nomi, abbreviazioni, termini di prodotto o ortografie insolite. Queste voci guidano il riconoscimento del sussurro; non sono sostituzioni automatiche del testo.

## Formattazione della dettatura

Le impostazioni di trascrizione audio possono applicare la seguente formattazione prima dell'inserimento:

- **Converti punteggiatura parlata** converte parole come "punto", "virgola" e "nuova riga" in punteggiatura. I comandi tedeschi e inglesi vengono riconosciuti contemporaneamente.
- **Rimuovi il punto alla fine del testo** è utile per le caselle di ricerca e i campi di moduli brevi.
- **Prima lettera minuscola** aiuta a continuare una frase in corrispondenza del cursore.
- **Collega dettati consecutivi** regola gli spazi iniziali e le maiuscole in base all'inserimento precedente nella stessa applicazione.

## Cronologia della trascrizione

Voice2Win memorizza una cronologia giornaliera sul dispositivo. Puoi:

- Sfoglia un altro giorno e cerca le voci di quel giorno.
- Copia una voce o mostra il testo unito completo.
- Riprodurre la registrazione quando è stato salvato il file WAV (Waveform Audio File Format) corrispondente.
- Ritrascrivere con il modello corrente e sostituire la voce o crearne una nuova.
- Eliminare singole voci.

Le registrazioni vicine possono essere visualizzate come un gruppo unito. Il salvataggio delle registrazioni WAV consente la riproduzione e la ritrascrizione ma utilizza più spazio su disco. L'eliminazione dei file WAV conserva il testo rimuovendo in modo permanente la riproduzione e la ritrascrizione per tali registrazioni.

## Modalità di inserimento del testo

Voice2Win supporta tre metodi di inserimento:

- **Appunti**: veloce e affidabile per testi lunghi e caratteri speciali. Voice2Win sostituisce temporaneamente gli appunti e normalmente ripristina il contenuto precedente.
- **Unicode**: indipendente dal layout della tastiera e dall'impostazione predefinita su macOS e Linux, ma alcune applicazioni Windows non elaborano in modo affidabile Unicode simulato.
- **Scansione codice**: assomiglia all'input della tastiera fisica e può aiutare le applicazioni Windows difficili, ma dipende dal layout della tastiera attiva.

Se mancano dei caratteri, aumenta il **Ritardo simulazione tastiera**. Le applicazioni desktop remote potrebbero richiedere codici di scansione, Unicode o un collegamento alternativo per incollare gli appunti. Vedere [Risoluzione dei problemi](https://github.com/Appshines/Voice2Win/wiki/Italiano-Troubleshooting).

## Indicatore di registrazione e feedback sonoro

L'indicatore di registrazione rimane visibile sopra altre applicazioni e può utilizzare diversi stili di visualizzazione, colori, posizioni e dimensioni. I suoni di avvio e arresto possono essere abilitati separatamente per la sintesi vocale e il comando vocale, con impostazioni individuali di suono, durata e volume. Sono supportati anche i preset audio sintetici personalizzati.

Per il testo che dovrebbe apparire mentre parli, continua con [Trascrizione in tempo reale](https://github.com/Appshines/Voice2Win/wiki/Italiano-Real-Time-Transcription).


