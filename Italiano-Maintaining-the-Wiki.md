# Mantenimento del Wiki

I wiki GitHub sono repository Git separati. L'interfaccia della riga di comando di GitHub (`gh`) può autenticare Git, abilitare o aprire un wiki e fornire il contesto del repository, ma attualmente non include un comando nativo per la creazione o la modifica delle pagine wiki.

## Configurazione una tantum

La prima pagina deve esistere prima che GitHub esponga il repository wiki per la clonazione. Questo Wiki è già inizializzato, quindi i manutentori possono utilizzare direttamente il flusso di lavoro locale.

Autentica e configura la gestione delle credenziali Git:

```powershell
gh auth login
gh auth setup-git
```

Clona il repository wiki:

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## Modifica e pubblica

Ogni file Markdown è una pagina. Il nome del file diventa l'indirizzo della pagina; ad esempio, `Getting-Started.md` è pubblicato come `Getting-Started`. `_Sidebar.md` controlla la barra laterale di navigazione.

Dopo la modifica:

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

Solo le modifiche inviate al ramo predefinito del repository wiki diventano visibili ai lettori.

## Comandi utili della CLI GitHub

Apri la wiki:

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

Verifica che la funzione sia abilitata:

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

Abilitalo se necessario:

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## Convenzioni sui contenuti

- Raggruppa le pagine per lingua e mantieni etichette coerenti in ciascuna lingua.
- Mantieni la **Home** breve e indirizza le informazioni dettagliate alle pagine mirate.
- Aggiorna `_Sidebar.md` ogni volta che una pagina viene aggiunta, rimossa o rinominata.
- Preferisci descrizioni stabili rispetto a screenshot specifici della versione o nomi di file di download esatti.
- Documentare esplicitamente le differenze tra piattaforme.
- Spiegare un'abbreviazione la prima volta che appare su una pagina.
- Non pubblicare mai token di abbinamento, password, registri privati ​​o registrazioni personali.
- Testare ogni collegamento interno dopo aver rinominato una pagina.

Guida ufficiale di GitHub: [Aggiunta o modifica di pagine wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

