# Controllo remoto del dispositivo mobile

La scheda **Connetti dispositivo mobile** crea un controllo remoto basato su browser. Scansiona il codice QR (Quick Response) con un telefono o un tablet. Non è richiesta l'app mobile Voice2Win.

La pagina remota può:

- Attiva la voce in testo in modalità attesa o latch.
- Attiva il comando vocale e visualizza l'elenco dei comandi configurati.
- Utilizza il microfono selezionato del computer.
- Facoltativamente, acquisisci l'audio dal dispositivo mobile e offrilo come sorgente di registrazione Voice2Win attiva.

## Tipi di connessione

### Rete locale

Il telefono e il computer devono trovarsi sulla stessa rete locale. Questa modalità offre una bassa latenza e mantiene la connessione all'interno della tua rete.

1. Abilita **Consenti connessione remota**.
2. Seleziona un adattatore di rete o lascia che Voice2Win scelga automaticamente.
3. Se richiesto su Windows, utilizzare **Apri porte firewall** una volta con diritti elevati.
4. Scansiona il codice QR o apri l'indirizzo visualizzato sul dispositivo mobile.

Se il computer dispone di più adattatori di rete, scegli quello che supporta la stessa rete locale del telefono. **Utilizza questo adattatore di rete in modo permanente** mantiene questa scelta.

### Internet con imbuto Tailscale

Questa modalità pubblica un indirizzo HTTPS (Hypertext Transfer Protocol Secure) crittografato tramite Tailscale Funnel in modo che la pagina remota possa essere raggiunta da un'altra rete.

Requisiti:

- Installa Tailscale sul computer Voice2Win.
- Accedi a un account Tailscale gratuito e collegalo.
- Approva l'imbuto nella pagina di amministrazione di Tailscale quando richiesto.
- Attendere che l'indirizzo pubblico sia disponibile; la prima pubblicazione può richiedere diversi minuti.

L'accesso è protetto dal collegamento di sicurezza incorporato nel codice QR. Il traffico utilizza l'infrastruttura Tailscale, quindi questa modalità non è solo locale e richiede la fiducia in Tailscale.

## Sicurezza del collegamento

- **Rigenera il codice QR e il collegamento a ogni avvio** fornisce a ogni esecuzione un nuovo token di accesso. I collegamenti salvati smettono di funzionare dopo il riavvio.
- **Codice QR e collegamento statici** ti consentono di aggiungere la pagina remota ai preferiti, ma chiunque ottenga il collegamento può riutilizzarlo finché non cambiano le impostazioni di sicurezza.

Tratta l'indirizzo completo come una password. Non pubblicarlo o condividerlo pubblicamente.

## Utilizza il microfono mobile sulla rete locale

I browser Web consentono l'acquisizione dal microfono solo in un contesto sicuro. Per una connessione locale senza cloud, Voice2Win crea il proprio certificato CA (Certificate Authority) locale e il certificato HTTPS.

1. Abilita la connessione locale crittografata.
2. Aprire o scansionare l'indirizzo di installazione del certificato separato.
3. Installa il certificato CA generato sul telefono e contrassegnalo esplicitamente come attendibile.
4. Scansiona nuovamente il codice QR della connessione principale.
5. Consenti l'accesso al microfono quando richiesto dal browser.
6. Abilita **Cattura audio tramite il dispositivo mobile** e seleziona il dispositivo mobile nell'elenco dei dispositivi di registrazione di Voice2Win.

Solo un dispositivo mobile alla volta può fornire audio. La pagina remota segnala quando un altro dispositivo possiede già la connessione audio.

L'installazione di un certificato CA conferisce all'autorità di certificazione l'attendibilità del dispositivo. Installa solo il certificato generato dal tuo computer Voice2Win e rimuovilo quando non utilizzi più la funzionalità.

## Risoluzione dei problemi di connessione

1. Chiudi la pagina remota e scansiona nuovamente il codice QR corrente.
2. Utilizza **Ricostruisci connessione** nel pannello della guida.
3. In modalità locale, verifica che entrambi i dispositivi utilizzino lo stesso Wi-Fi e disabilita temporaneamente i dati mobili per il test.
4. Aggiornare l'elenco degli adattatori di rete e provare l'adattatore con l'indirizzo locale attivo del computer.
5. In modalità Funnel, verificare l'accesso a Internet su entrambi i dispositivi, l'accesso a Tailscale, l'approvazione della Funnel e la [pagina di stato di Tailscale](https://status.tailscale.com/) pubblica.

Correzioni più generali: [Risoluzione dei problemi](https://github.com/Appshines/Voice2Win/wiki/Italiano-Troubleshooting).


