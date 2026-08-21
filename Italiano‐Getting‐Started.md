# Per iniziare

## Installazione

### Finestre

Installa Voice2Win da [Microsoft Store](https://apps.microsoft.com/). La versione Store riceve gli aggiornamenti tramite il normale meccanismo di aggiornamento di Microsoft Store.

###macOS

Scarica l'ultima immagine del disco Apple Silicon da [GitHub Releases](https://github.com/Appshines/Voice2Win/releases). Il nome del file segue lo schema `Voice2Win_macOS_x.y.z_arm64.dmg`.

###Linux

Scarica il pacchetto che corrisponde alla tua distribuzione da [GitHub Releases](https://github.com/Appshines/Voice2Win/releases):

| Pacchetto | Usalo per |
| --- | --- |
| Immagine dell'app | La maggior parte delle distribuzioni; nessuna installazione richiesta |
| `.deb` | Debian, Ubuntu e Linux Mint |
| `.rpm` | Fedora e openSUSE |
| `.tar.gz` | Archivio generico per altre distribuzioni |

Per AppImage, rendi eseguibile il file prima di avviarlo:

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

Linux funziona meglio in una sessione desktop X11. In una sessione Wayland pura, le scorciatoie da tastiera globali e l'inserimento automatico del testo potrebbero non essere disponibili. Per l'ingresso del microfono è richiesto PulseAudio o PipeWire con `pipewire-pulse`.

## Procedura guidata di configurazione iniziale

La procedura guidata di configurazione prepara l'applicazione in pochi passaggi guidati:

1. **Seleziona Microfono**: parla normalmente e osserva i misuratori di livello. Voice2Win propone il microfono con il segnale rilevato più forte, ma puoi scegliere un altro dispositivo.
2. **Seleziona lingua di trascrizione**: scegli la lingua che parli principalmente e che desideri come output. Le parole straniere comuni vengono generalmente gestite automaticamente. È disponibile il rilevamento automatico della lingua, ma una lingua fissa normalmente fornisce risultati più prevedibili.
3. **Scegli quando viene visualizzato il testo**: seleziona la trascrizione in tempo reale per il testo preliminare precedente o la trascrizione dopo la registrazione per il flusso di lavoro più semplice e accurato.
4. **Seleziona feedback audio**: decidi se l'altro audio deve essere disattivato mentre si tiene premuta una scorciatoia e se i segnali di avvio e arresto devono essere riprodotti.
5. **Esamina hardware**: la procedura guidata mostra il processore principale, la memoria, le schede grafiche e la memoria grafica rilevate.
6. **Selezione automatica del modello** — Voice2Win sceglie i modelli adatti all'hardware e alle opzioni selezionate, li scarica e li attiva.

I modelli possono essere grandi. Mantenere l'applicazione aperta finché ogni fase di preparazione non segnala che è stata completata. I download dei modelli richiedono l'accesso a Internet; il successivo riconoscimento vocale e l'elaborazione dell'intelligenza artificiale locale no.

## Il tuo primo dettato

1. Aprire l'applicazione di destinazione e posizionare il cursore del testo nel punto in cui dovrebbe apparire la dettatura.
2. Tieni premuta la scorciatoia da tastiera configurata per la sintesi vocale.
3. Parla chiaramente a un volume normale.
4. Rilascia la scorciatoia. Voice2Win trascrive la registrazione e inserisce il risultato nella posizione salvata del cursore.

Se hai selezionato la modalità latch, premi brevemente e rilascia la scorciatoia per avviare la registrazione, quindi premila di nuovo per interrompere. Vedere [Discorso in testo](https://github.com/Appshines/Voice2Win/wiki/Italiano-Speech-to-Text) per tutte le modalità di registrazione.

## Finestra principale in sintesi

- **Dispositivo di registrazione** seleziona un microfono locale, un dispositivo mobile connesso o un client associato connesso.
- **Modello corrente** seleziona il modello scaricato per il motore di trascrizione attivo.
- **Lingua di trascrizione** controlla la lingua principale parlata e di output.
- Le schede aprono Sintesi vocale, Registrazione conversazione, Comando vocale, Miglioramento AI e Connetti dispositivo mobile.
- Il pulsante della bacchetta magica riavvia la procedura guidata di configurazione.
- Il pulsante a forma di ingranaggio apre Impostazioni.

## Scelte iniziali consigliate

- Mantieni la selezione automatica del modello predefinita a meno che tu non conosca già i compromessi in termini di memoria e velocità.
- Scegli una lingua di trascrizione fissa.
- Inizia con la modalità di scelta rapida predefinita Mantieni per registrare.
- Mantieni abilitate la normalizzazione dell'audio e la pulizia del rumore di avvio.
- Mantieni l'inserimento negli appunti su Windows a meno che un'applicazione di destinazione non presenti un problema specifico.

Successivo: [Discorso in testo](https://github.com/Appshines/Voice2Win/wiki/Italiano-Speech-to-Text).


