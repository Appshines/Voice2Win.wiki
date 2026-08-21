# Référence des paramètres

Ouvrez les Paramètres avec le bouton en forme de roue dentée. **OK** vérifie et enregistre les modifications ; **Annuler** abandonne celles effectuées dans la boîte de dialogue. Certaines modifications rechargent les modèles ou redémarrent les services réseau en arrière-plan.

## Transcription audio

### Langue et insertion

- **Langue de transcription** — langue principale parlée et produite. Une sélection fixe est normalement plus fiable qu’Automatique.
- **Délai de simulation du clavier** — 0 à 50 millisecondes entre les événements de touche simulés ; augmentez-le si une application perd ou réordonne des caractères.
- **Simulation du clavier** — Presse-papiers, Unicode ou Code de balayage. Le Presse-papiers est utilisé par défaut sous Windows ; Unicode sous macOS et Linux.
- **Temps d’attente avant l’insertion** — délai de stabilisation du presse-papiers, de 0 à 2 000 millisecondes ; valeur par défaut : 40.
- **Combinaison de touches pour coller** — sélectionne le raccourci de collage. D’autres combinaisons peuvent aider dans les applications de bureau à distance ou les terminaux.
- **Collecter la sortie d’IA et l’insérer en une seule fois** — évite une insertion partielle pendant que le texte de l’IA arrive encore ; désactivé par défaut.
- **Restaurer le presse-papiers précédent** — restaure son contenu après le collage ; activé par défaut.
- **Temps d’attente avant la restauration** — valeur par défaut : 120 millisecondes.
- **Utiliser le presse-papiers pour les applications cibles problématiques** — privilégie automatiquement le chemin le plus robuste pour les cibles difficiles connues ; activé par défaut.

### Mise en forme de la dictée

- Convertir la ponctuation prononcée.
- Supprimer un point final.
- Mettre la première lettre en minuscule.
- Relier les dictées consécutives dans la même application.

### Enregistrement

- **Sensibilité de détection de la parole** — 0 à 100 pour cent ; les valeurs faibles détectent les voix plus discrètes. Valeur par défaut : 35 pour cent.
- **Nettoyer le début de l’enregistrement** — ignore les 0 à 500 premières millisecondes pour éliminer les bruits de touche et de manipulation. Valeur par défaut : 250 millisecondes.
- **Normaliser automatiquement l’enregistrement audio** — activé par défaut, niveau cible de 85 pour cent.
- **Enregistrer les enregistrements sous forme de fichiers WAV** — activé par défaut ; nécessaire pour la lecture et la retranscription.
- **Supprimer les fichiers WAV existants** — supprime l’audio enregistré, mais conserve le texte de transcription.
- **Termes spécialisés et noms personnalisés** — oriente Whisper vers les graphies, noms et termes inhabituels.

## Combinaison de touches

- Sélectionner le comportement Maintenir, Verrouiller ou Hybride avec double pression.
- Couper la sortie audio globale pendant qu’un raccourci est enfoncé ; activé par défaut.
- Définir des raccourcis séparés pour la Dictée vocale et les Commandes vocales.
- Activer indépendamment les signaux de démarrage et d’arrêt pour chaque raccourci.
- Choisir un signal intégré ou personnalisé et régler sa durée et son volume.
- Les raccourcis globaux en double sont refusés afin que deux actions ne se concurrencent pas.

## Général

### Affichage

- **Langue** modifie la langue de l’interface utilisateur.
- **Utiliser le thème sombre** bascule entre une apparence claire et sombre.
- **Style de l’indicateur d’enregistrement** — Niveau simple, Onde, Barres d’onde, Niveau d’onde ou Spectre.
- **Jeu de couleurs** — Corail, Océan, Violet, Émeraude, Coucher de soleil, Ciel, Rose, Menthe, Ambre ou Ardoise.
- **Position et taille** — haut, centre ou bas, combiné avec petit, moyen ou grand.

### Comportement de l’application

- **Démarrage automatique** — dépend de la plateforme. Windows propose : désactivé, démarrage différé par Explorer/Registre, Planificateur de tâches ou paramètre de connexion de l’application empaquetée. Linux utilise la norme XDG de freedesktop.org ; macOS utilise un élément d’ouverture de session.
- **Toujours démarrer avec des droits élevés** — option du Planificateur de tâches Windows permettant d’insérer du texte dans des applications également exécutées avec des droits élevés.
- **Afficher un avis pour autoriser la saisie au démarrage automatique** — facilite la gestion du comportement de sécurité de Windows.
- **Afficher l’écran de démarrage pendant le chargement du modèle** — indique la progression lors d’un démarrage automatique.
- **Émettre un son lorsque le modèle est chargé** — activé par défaut ; choisissez le son, sa durée et son volume.
- **Réduire le programme lors de la fermeture** — activé par défaut.
- **Rechercher automatiquement les mises à jour** — activé par défaut.

Sous Linux, l’état **Raccourcis clavier globaux et insertion de texte** indique si la session X11 ou Wayland actuelle prend en charge l’automatisation de la saisie.

### Emplacements de stockage

- **Enregistrer les transcriptions dans** — texte quotidien et historique WAV facultatif.
- **Supprimer les anciennes transcriptions/Âge maximal en jours** — supprime automatiquement l’historique plus ancien que la durée configurée ; désactivé par défaut.
- **Enregistrer les modèles dans** — stockage des modèles principaux et continus.
- **Créer ou déplacer toutes les données de l’application sous mon dossier utilisateur** — déplace paramètres, journaux, modèles et historique sous une racine choisie appartenant à l’utilisateur. Le déplacement s’effectue au redémarrage.

## Transcription en temps réel

- Activer ou désactiver le texte provisoire pendant l’enregistrement.
- Choisir Transcription par blocs ou Transcription en continu.
- Limiter la hauteur du texte à 10–90 pour cent de l’écran ; valeur par défaut : 50 pour cent.
- Configurer la fenêtre, la progression, le chevauchement, la stabilité, le silence et la réparation des phrases du mode par blocs.
- Configurer l’environnement continu, le modèle Rapide ou Précis, la fenêtre d’affinage des phrases et les modèles en cache.

Consultez [Transcription en temps réel](https://github.com/Appshines/Voice2Win/wiki/Francais-Transcription-en-temps-reel) pour connaître en détail les effets et valeurs par défaut.

## Modèles d’IA

- Sélectionner Whisper ou Parakeet et un modèle téléchargé.
- Gérer les téléchargements de chaque moteur de transcription.
- Affecter la Transcription audio et l’Amélioration par IA au processeur principal, à une carte graphique, à un serveur d’IA ou à un autre ordinateur Voice2Win.
- Ajouter des profils Ollama et LM Studio et détecter les serveurs sur le réseau IPv4 local.
- Partager l’environnement local avec d’autres instances Voice2Win à l’aide d’un port et d’un mot de passe facultatif.
- Configurer la taille du contexte, le nombre maximal de jetons, la température, la longueur minimale, le prompt système et l’autre emplacement de stockage.

Consultez [Modèles d’IA et matériel](https://github.com/Appshines/Voice2Win/wiki/Francais-Modeles-IA-et-materiel) et [Amélioration par IA](https://github.com/Appshines/Voice2Win/wiki/Francais-Amelioration-par-IA).

## Enregistrement de conversation

- Choisir et gérer le modèle de reconnaissance des locuteurs.
- Régler la sensibilité de séparation de Faible à Très élevée.
- Régler la sensibilité de détection de la parole de 0 à 100 pour cent.

## Connexions clientes

Cet onglet est visible uniquement en mode développeur. Il contrôle le serveur séparé du même réseau utilisé par le client compagnon Windows :

- Autoriser les connexions clientes.
- Choisir le port et la carte réseau.
- Copier l’adresse de connexion protégée par un jeton.
- Examiner les clients connectés et vérifier si chacun fournit un microphone, des raccourcis clavier ou les deux.

Consultez [Client compagnon](https://github.com/Appshines/Voice2Win/wiki/Francais-Client-compagnon).
