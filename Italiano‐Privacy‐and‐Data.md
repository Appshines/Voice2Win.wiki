# Privacy e dati

Voice2Win è progettato attorno all'elaborazione locale. Le normali registrazioni del microfono, il riconoscimento vocale, la cronologia delle trascrizioni e il miglioramento dell'intelligenza artificiale (AI) integrato vengono eseguiti sul tuo computer.

## Ciò che rimane locale per impostazione predefinita

- Audio del microfono.
- Riconoscimento vocale con i modelli Whisper, Parrocchetto e stream scaricati.
- Modelli e prompt di miglioramento dell'intelligenza artificiale integrati.
- Testo di trascrizione, registrazioni, impostazioni e registri opzionali in formato WAV (Waveform Audio File Format).
- La connessione remota mobile alla rete locale quando è selezionata la modalità di rete locale.

Non è richiesto l'accesso per il normale utilizzo locale. I download dei modelli e gli aggiornamenti delle applicazioni richiedono l'accesso a Internet.

## Funzionalità che possono comunicare all'esterno del computer

| Caratteristica | Percorso dati |
| --- | --- |
| Download del modello e controllo dell'aggiornamento | Si collega alla fonte di download o aggiornamento pertinente. |
| Telecomando mobile in modalità rete locale | L'audio e i comandi rimangono sulla rete locale selezionata. |
| Telecomando mobile con imbuto tailscale | Il traffico utilizza un percorso Internet crittografato fornito da Tailscale. |
| Controllo dei fatti della conversazione | L'IA locale elabora il testo della conversazione; a Wikipedia vengono inviati brevi termini di ricerca dell'enciclopedia, ma non la conversazione completa. |
| Ollama o LM Studio | Le richieste di miglioramento vengono inviate all'indirizzo del server configurato. |
| Runtime condiviso di Voice2Win | I dati del carico di lavoro di trascrizione audio e/o miglioramento vengono inviati al computer Voice2Win configurato. |
| Cliente associato | L'audio del microfono e le azioni di scelta rapida viaggiano sulla stessa rete locale fino all'host desktop. |

Se un server AI o un runtime condiviso si trova su un altro computer, "AI locale" significa locale per l'ambiente di rete configurato, non necessariamente il computer su cui si detta.

## Posizione dei dati predefinita

Su Windows, la radice dei dati dell'applicazione predefinita è:

```text
%LOCALAPPDATA%\Appshines\Voice2Win
```

Questa radice contiene impostazioni e file di supporto. Le trascrizioni vengono impostate automaticamente nella cartella `Transcriptions`. Anche l'archiviazione del modello viene impostata per impostazione predefinita nell'area dei dati dell'applicazione, a meno che non venga selezionata una posizione diversa.

Il client complementare memorizza le sue impostazioni indipendenti su Windows in:

```text
%LOCALAPPDATA%\Appshines\Voice2Win.Client\clientsettings.json
```

## Spostamento o separazione dei dati

In **Impostazioni → Generali → Posizioni di archiviazione** puoi:

- Seleziona una cartella di trascrizione dedicata.
- Selezionare una cartella dedicata al modello principale.
- Seleziona una cartella alternativa specifica per i modelli di miglioramento AI.
- Sposta tutti i dati dell'applicazione in una cartella sotto il tuo profilo utente, ad esempio `.appshines\Voice2Win`.

Lo spostamento della radice dei dati dell'applicazione richiede un riavvio. Lo spostamento viene eseguito nelle prime fasi dell'avvio in modo che i lavoratori modello e i file di registro non mantengano aperti i dati. Se i singoli elementi non possono essere spostati, Voice2Win li segnala e riprova in un secondo momento.

## Conservazione della cronologia

- Il salvataggio delle registrazioni WAV consente la riproduzione e la ritrascrizione ma aumenta l'utilizzo dello spazio di archiviazione.
- **Elimina file WAV esistenti** rimuove l'audio e conserva il testo.
- **Elimina vecchie trascrizioni** rimuove automaticamente le voci più vecchie del numero di giorni configurato.
- Le singole voci della cronologia e i passaggi della conversazione possono essere eliminati dalle rispettive visualizzazioni.

La cancellazione può essere permanente. Conserva un backup prima di rimuovere l'audio o riposizionare i dati se la cronologia è importante.

## Guida alla sicurezza della rete

- Mantieni i servizi per dispositivi mobili e client associati disabilitati quando non utilizzati.
- Tratta gli indirizzi di abbinamento e codice QR come segreti perché contengono token di accesso.
- Preferire una rete locale affidabile; utilizzare una password opzionale per l'accesso al runtime condiviso.
- Installa solo il certificato CA mobile generato dal tuo computer e rimuovilo quando non è più necessario.
- Mantieni le versioni di Voice2Win allineate tra i computer con runtime condiviso.


