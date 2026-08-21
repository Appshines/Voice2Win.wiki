# Maintenance du wiki

Les wikis GitHub sont des dépôts Git distincts. L'interface en ligne de commande GitHub (`gh`) peut authentifier Git, activer ou ouvrir un wiki et fournir le contexte du dépôt, mais elle ne propose actuellement aucune commande native permettant de créer ou de modifier des pages de wiki.

## Configuration initiale

La première page doit exister avant que GitHub rende le dépôt du wiki clonable. Ce wiki est déjà initialisé ; les mainteneurs peuvent donc utiliser directement le flux de travail local.

Authentifiez-vous et configurez la gestion des identifiants Git :

```powershell
gh auth login
gh auth setup-git
```

Clonez le dépôt du wiki :

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## Modifier et publier

Chaque fichier Markdown correspond à une page. Le nom du fichier devient l'adresse de la page ; par exemple, `Francais-Premiers-pas.md` est publié sous `Francais-Premiers-pas`. Le fichier `_Sidebar.md` contrôle la barre de navigation latérale.

Après les modifications :

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

Seules les modifications envoyées vers la branche par défaut du dépôt du wiki deviennent visibles par les lecteurs.

## Commandes GitHub CLI utiles

Ouvrir le wiki :

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

Vérifier que la fonction est activée :

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

L'activer si nécessaire :

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## Conventions de contenu

- Regroupez les pages par langue et conservez des intitulés cohérents dans chacune d'elles.
- Gardez la page d'accueil courte et dirigez les informations détaillées vers des pages spécialisées.
- Mettez à jour `_Sidebar.md` chaque fois qu'une page est ajoutée, supprimée ou renommée.
- Préférez des descriptions durables aux captures d'écran propres à une version ou aux noms exacts des fichiers téléchargés.
- Documentez explicitement les différences entre les plateformes.
- Développez une abréviation lors de sa première utilisation sur une page.
- Ne publiez jamais de jetons d'association, mots de passe, journaux privés ou enregistrements personnels.
- Testez chaque lien interne après avoir renommé une page.

Guide officiel de GitHub : [Ajouter ou modifier des pages de wiki](https://docs.github.com/fr/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).
