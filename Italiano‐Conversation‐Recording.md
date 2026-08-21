# Registrazione delle conversazioni

La registrazione delle conversazioni acquisisce una discussione con più persone, trascrive il discorso e assegna contributi agli oratori rilevati. La funzionalità utilizza modelli di riconoscimento del relatore separati oltre al normale modello di trascrizione.

## Prepara la funzione

1. Apri **Impostazioni → Registrazione conversazione**.
2. Selezionare un modello di riconoscimento del relatore.
3. Utilizza **Gestisci modelli** per scaricare i file richiesti.
4. Torna alla scheda Registrazione conversazione e abilita la registrazione.

Le famiglie di modelli disponibili hanno caratteristiche di licenza e qualità diverse:

- **Standard** utilizza Pyannote Segmentation 3.0 con incorporamenti CAM++. È compatto e utilizza licenze MIT/Apache 2.0 permissive adatte all'uso commerciale.
- **Alta qualità** utilizza la diarizzazione del riverbero con incorporamenti NVIDIA TitaNet-Large per una più forte separazione degli altoparlanti. La sua licenza modello consente solo l'uso non commerciale.

Controlla la licenza del modello prima di sceglierlo per registrazioni professionali o commerciali.

## Durante una conversazione

- **Pausa in secondi per una nuova sezione** controlla quando una pausa avvia una nuova sezione di conversazione.
- **Gli altoparlanti previsti** possono essere lasciati su Automatico o impostati su un numero noto, se appropriato.
- Le sezioni live e finalizzate mostrano il loro stato attuale.
- Gli altoparlanti rilevati ricevono nomi generici come Altoparlante 1 finché non li rinomini.
- Puoi rinominare sezioni, rinominare gli oratori e riassegnare un passaggio a un altro oratore.

La dettatura globale e le scorciatoie dei comandi vocali sono disabilitati mentre la registrazione della conversazione è attiva.

## Impostazioni della sensibilità

**La sensibilità alla separazione degli altoparlanti** modifica la facilità con cui le voci simili vengono divise:

- Una sensibilità inferiore tende a fondere voci simili.
- Una sensibilità più elevata distingue voci simili in modo più aggressivo ma può creare altoparlanti aggiuntivi.

**Sensibilità rilevamento parlato** controlla la soglia del volume per trattare un blocco rilevato come parlato. Valori più alti respingono più fortemente i clic e il rumore di fondo; valori più bassi rilevano un parlato più tranquillo.

## Lavorare con il risultato

- Copiare un contributo individuale.
- Eliminare un passaggio o un'intera sezione.
- Apri la conversazione completa e facoltativamente includi i timestamp.
- Cancella la cronologia completa delle conversazioni quando non ti serve più.

## Verifica dei fatti facoltativa

Abilita il controllo dei fatti per consentire al modello di miglioramento dell'intelligenza artificiale (AI) locale configurato di identificare affermazioni verificabili e confrontarle con le prove di Wikipedia. I verdetti possono essere accurati, parzialmente accurati, imprecisi o non verificabili e includono un valore di confidenza e collegamenti alla fonte.

Limite di privacy: il testo della conversazione viene elaborato dal runtime AI configurato. Con un modello integrato questo rimane locale. A Wikipedia vengono inviati solo brevi termini di ricerca nell'enciclopedia, non la conversazione stessa. Il fact-checking richiede la configurazione del miglioramento dell'intelligenza artificiale.

Il riconoscimento del parlante è probabilistico. Trattare gli incarichi dei relatori e i verdetti del fact-check come assistenza, non come documenti autorevoli.


