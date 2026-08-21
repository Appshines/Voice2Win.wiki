# Cliente associato

> **Anteprima sviluppatore:** Le connessioni client vengono visualizzate solo in modalità sviluppatore Voice2Win. L'attuale implementazione complementare è un client Windows.

Il client complementare consente a un altro computer sulla stessa rete locale di fornire il proprio microfono e le scorciatoie da tastiera a un host desktop Voice2Win. È diverso dal telecomando del browser del telefono: è un'applicazione desktop autonoma destinata a un secondo computer.

Non esiste un relè cloud. Entrambi i computer devono trovarsi sulla stessa rete locale.

## Configura l'host Voice2Win

1. Abilita la modalità sviluppatore in modo che **Impostazioni → Connessioni client** sia visibile.
2. Abilita **Consenti connessioni client**.
3. Scegli l'adattatore di rete che raggiunge il computer client.
4. Scegli la porta di ascolto.
5. Copiare l'URL di connessione protetto da token generato.

L'host esegue questo servizio su una porta dedicata separata dal server di controllo remoto del telefono. I client connessi vengono visualizzati nell'elenco degli stati con le relative funzionalità disponibili.

## Configura il computer client

1. Avviare il client Voice2Win.
2. Incolla l'URL di connessione `v2wclient://...` dall'host.
3. Abilita almeno **Trasferisci microfono** o **Invia scorciatoie da tastiera al computer host**.
4. Per il trasferimento del microfono, selezionare il microfono locale e confermare l'attività sul misuratore di livello del microfono.
5. Selezionare **Connetti**.

Una volta connesso, il client può attendere che l'host selezioni il suo microfono. Sull'host, scegli la voce che prende il nome dal computer e dal microfono remoti nell'elenco **Dispositivo di registrazione**.

## Impostazioni del cliente

- **Connetti automaticamente** si riconnette con l'indirizzo salvato all'avvio.
- **Avvia ridotto a icona** mantiene il client lontano dopo il lancio.
- **Trasferisci microfono** trasmette il microfono selezionato all'host.
- **Invia scorciatoie da tastiera al computer host** abilita l'inoltro delle scorciatoie locali.
- **Aggiorna dispositivi** ricarica l'elenco dei microfoni locali.

L'ultimo indirizzo, microfono, opzioni di avvio, funzionalità, scorciatoie, azioni host pubblicizzate e posizione della finestra vengono archiviati localmente sul client.

## Inoltra le scorciatoie da tastiera locali

L'host pubblicizza le azioni disponibili dopo la connessione. Possono includere sintesi vocale, comando vocale e prompt AI personalizzati abilitati.

1. Abilita l'inoltro della scorciatoia.
2. Selezionare un'azione dell'host.
3. Scegli **Registra scorciatoia da tastiera** e premi la combinazione locale desiderata.
4. Ripetere per ulteriori azioni. Rimuovere una voce con il relativo pulsante Elimina.

Il collegamento del client non deve corrispondere al collegamento configurato sull'host. Premendolo si attiva l'azione dell'host selezionata nella modalità di registrazione configurata sull'host.

## Sicurezza e limitazioni

- L'indirizzo di abbinamento contiene un token di accesso; condividerlo solo con il computer client previsto.
- L'audio e le azioni vengono inviati tramite la rete locale. Utilizza una rete affidabile.
- L'host trasmette l'audio solo dal client attualmente selezionato come dispositivo di registrazione.
- Se l'indirizzo host cambia, generare o copiare un indirizzo di connessione corrente e riconnettersi.
- Per il client complementare sono attualmente implementate solo l'acquisizione del microfono e l'enumerazione dei dispositivi specifiche di Windows.


