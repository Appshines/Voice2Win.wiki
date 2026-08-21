# Dictée vocale

La Dictée vocale est le déroulement normal de la saisie. Voice2Win enregistre tant que son raccourci global est actif, transcrit l’audio localement, améliore éventuellement le résultat avec une IA locale et insère le texte final dans l’application qui était active au début de l’enregistrement.

## Modes d’enregistrement

Le mode est commun aux raccourcis Dictée vocale et Commandes vocales.

| Mode | Fonctionnement |
| --- | --- |
| Maintenir | Maintenez le raccourci pendant que vous parlez. Le relâcher termine l’enregistrement et lance la transcription. |
| Verrouiller | Appuyez et relâchez une fois pour commencer, parlez, puis appuyez et relâchez à nouveau pour arrêter. |
| Hybride avec double pression | Maintenez normalement le raccourci ou appuyez deux fois brièvement pour activer le mode verrouillé. Appuyez encore une fois pour arrêter. |

Le mode se sélectionne dans **Paramètres → Combinaison de touches**.

## Déroulement normal

1. Basculez vers l’application cible et placez le curseur.
2. Démarrez l’enregistrement avec le raccourci configuré.
3. Parlez naturellement. L’indicateur d’enregistrement confirme que Voice2Win écoute.
4. Terminez l’enregistrement. Selon les paramètres, un texte provisoire peut déjà être visible.
5. Voice2Win transcrit, met en forme, améliore éventuellement et insère le résultat.

Appuyez sur `Échap` lorsqu’une transcription ou une opération d’IA prend anormalement longtemps et que l’indication d’annulation est visible.

## Sélection de la langue et termes spécialisés

Sélectionnez la langue que vous parlez principalement et dans laquelle le texte doit être écrit. Ce choix reste approprié même si la dictée contient des mots étrangers courants. La détection automatique est utile si vous changez souvent de langue, mais une langue fixe est généralement plus fiable.

Utilisez **Termes spécialisés et noms personnalisés** dans **Paramètres → Transcription audio** pour ajouter des noms, des abréviations, des produits ou des graphies inhabituelles. Ces entrées orientent la reconnaissance Whisper ; elles ne remplacent pas automatiquement le texte.

## Mise en forme de la dictée

Les paramètres de Transcription audio peuvent appliquer les transformations suivantes avant l’insertion :

- **Convertir la ponctuation prononcée** remplace des mots comme « point », « virgule » et « nouvelle ligne » par des signes de ponctuation. Les commandes allemandes et anglaises sont reconnues simultanément.
- **Supprimer le point en fin de texte** convient aux champs de recherche et aux formulaires courts.
- **Première lettre en minuscule** aide à poursuivre une phrase à la position du curseur.
- **Relier les dictées consécutives** ajuste les espaces initiaux et les majuscules en fonction de l’insertion précédente dans la même application.

## Historique des transcriptions

Voice2Win conserve un historique quotidien sur l’appareil. Vous pouvez :

- Consulter un autre jour et rechercher ses entrées.
- Copier une entrée ou afficher le texte complet fusionné.
- Lire l’enregistrement lorsque le fichier audio WAV correspondant a été sauvegardé.
- Retranscrire avec le modèle actuel et remplacer l’entrée ou en créer une nouvelle.
- Supprimer des entrées individuelles.

Les enregistrements proches peuvent être affichés comme un groupe fusionné. Enregistrer les fichiers WAV permet leur lecture et leur retranscription, mais utilise davantage d’espace. Leur suppression conserve le texte, tout en supprimant définitivement la lecture et la retranscription de ces enregistrements.

## Méthodes d’insertion du texte

Voice2Win prend en charge trois méthodes :

- **Presse-papiers** — rapide et fiable pour les textes longs et les caractères spéciaux. Voice2Win remplace temporairement son contenu et le restaure normalement ensuite.
- **Unicode** — indépendant de la disposition du clavier et utilisé par défaut sous macOS et Linux, mais certaines applications Windows ne traitent pas correctement l’Unicode simulé.
- **Code de balayage** — ressemble à une saisie physique au clavier et peut aider avec les applications Windows difficiles, mais dépend de la disposition active.

Si des caractères manquent, augmentez le **Délai de simulation du clavier**. Les applications de bureau à distance peuvent nécessiter des codes de balayage, Unicode ou un autre raccourci de collage. Consultez [Dépannage](https://github.com/Appshines/Voice2Win/wiki/Francais-Depannage).

## Indicateur d’enregistrement et signaux sonores

L’indicateur d’enregistrement reste visible au-dessus des autres applications et propose différents styles, couleurs, emplacements et tailles. Les sons de démarrage et d’arrêt peuvent être activés séparément pour la Dictée vocale et les Commandes vocales, avec des réglages individuels de son, de durée et de volume. Des signaux synthétiques personnalisés sont également pris en charge.

Pour afficher du texte pendant que vous parlez, continuez avec [Transcription en temps réel](https://github.com/Appshines/Voice2Win/wiki/Francais-Transcription-en-temps-reel).
