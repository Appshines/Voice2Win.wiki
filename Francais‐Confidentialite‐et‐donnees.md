# Confidentialité et données

Voice2Win est conçu autour d’un traitement local. Les enregistrements ordinaires du microphone, la reconnaissance vocale, l’historique des transcriptions et l’Amélioration intégrée par intelligence artificielle (IA) s’exécutent sur votre propre ordinateur.

## Ce qui reste local par défaut

- Son du microphone.
- Reconnaissance vocale avec les modèles Whisper, Parakeet et continus téléchargés.
- Modèles et prompts intégrés d’Amélioration par IA.
- Texte des transcriptions, enregistrements WAV facultatifs, paramètres et journaux.
- Connexion mobile distante sur le réseau local lorsque ce mode est sélectionné.

Aucune connexion à un compte n’est nécessaire pour l’utilisation locale normale. Le téléchargement des modèles et les mises à jour de l’application nécessitent Internet.

## Fonctions pouvant communiquer hors de l’ordinateur

| Fonction | Chemin des données |
| --- | --- |
| Téléchargement de modèles et recherche de mises à jour | Se connecte à la source de téléchargement ou de mise à jour concernée. |
| Télécommande mobile en mode réseau local | Le son et les commandes restent sur le réseau local sélectionné. |
| Télécommande mobile avec Tailscale Funnel | Le trafic utilise une route Internet chiffrée fournie par Tailscale. |
| Vérification des faits d’une conversation | L’IA locale traite le texte ; de courts termes de recherche sont envoyés à Wikipédia, mais pas la conversation complète. |
| Ollama ou LM Studio | Les prompts d’amélioration sont envoyés à l’adresse de serveur configurée. |
| Environnement Voice2Win partagé | Les données des tâches de transcription et/ou d’amélioration sont envoyées à l’ordinateur Voice2Win configuré. |
| Client compagnon | Le son du microphone et les actions de raccourcis circulent sur le même réseau local jusqu’à l’hôte de bureau. |

Si un serveur d’IA ou un environnement partagé se trouve sur un autre ordinateur, « IA locale » signifie local à cet environnement réseau configuré, pas nécessairement à l’ordinateur depuis lequel vous dictez.

## Emplacement des données par défaut

Sous Windows, la racine par défaut des données d’application est :

```text
%LOCALAPPDATA%\Appshines\Voice2Win
```

Cette racine contient les paramètres et les fichiers auxiliaires. Les transcriptions sont enregistrées par défaut dans son dossier `Transcriptions`. Les modèles se trouvent également dans la zone des données de l’application, sauf si un autre emplacement est choisi.

Le client compagnon stocke ses paramètres indépendants sous Windows dans :

```text
%LOCALAPPDATA%\Appshines\Voice2Win.Client\clientsettings.json
```

## Déplacer ou séparer les données

Dans **Paramètres → Général → Emplacements de stockage**, vous pouvez :

- Sélectionner un dossier réservé aux transcriptions.
- Sélectionner un dossier réservé aux modèles principaux.
- Sélectionner un autre dossier spécialement pour les modèles d’Amélioration par IA.
- Déplacer toutes les données de l’application dans un dossier situé sous votre profil, par exemple `.appshines\Voice2Win`.

Déplacer la racine des données nécessite un redémarrage. L’opération est effectuée au début du démarrage afin que les processus des modèles et les journaux ne maintiennent pas les données ouvertes. Si certains éléments ne peuvent pas être déplacés, Voice2Win les signale et réessaie lors d’un démarrage ultérieur.

## Conservation de l’historique

- Enregistrer les fichiers WAV permet leur lecture et leur retranscription, mais utilise davantage d’espace.
- **Supprimer les fichiers WAV existants** retire l’audio et conserve le texte.
- **Supprimer les anciennes transcriptions** élimine automatiquement les entrées plus anciennes que le nombre de jours configuré.
- Les entrées individuelles de l’historique et les interventions de conversation peuvent être supprimées depuis leurs vues respectives.

Une suppression peut être définitive. Créez une sauvegarde avant de supprimer de l’audio ou de déplacer des données si l’historique est important.

## Recommandations de sécurité réseau

- Désactivez les services pour appareils mobiles et clients compagnons lorsqu’ils ne sont pas utilisés.
- Traitez les adresses d’association et les codes QR comme des secrets, car ils contiennent des jetons d’accès.
- Préférez un réseau local fiable et utilisez un mot de passe facultatif pour les environnements partagés.
- Installez uniquement le certificat CA mobile généré par votre propre ordinateur et supprimez-le lorsqu’il n’est plus nécessaire.
- Utilisez des versions Voice2Win identiques sur les ordinateurs qui partagent un environnement.
