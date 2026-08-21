# Amélioration par IA

L’Amélioration par intelligence artificielle (IA) utilise un modèle de langage local pour réviser le texte transcrit. Elle peut fluidifier les formulations, supprimer les répétitions gênantes, améliorer la lisibilité et suivre des instructions personnalisées. Les modèles intégrés s’exécutent sur votre ordinateur ; le texte n’est pas envoyé à un service en nuage.

## Activer et sélectionner un modèle

Ouvrez l’onglet **Amélioration par IA** et activez la fonction. Sélectionnez un modèle adapté à la mémoire vive et à la mémoire graphique disponibles, puis téléchargez-le. Voice2Win indique si le modèle est disponible localement, en cours de chargement, actif ou en erreur.

Les modèles plus petits et davantage quantifiés se chargent plus vite et utilisent moins de mémoire. Les modèles plus grands et les variantes de précision supérieure peuvent donner de meilleurs résultats, mais nécessitent plus de mémoire et de temps. Si Voice2Win avertit que les modèles de voix et d’IA sélectionnés approchent ou dépassent la capacité de la mémoire graphique, choisissez un modèle plus petit ou affectez l’une des tâches au processeur principal.

## Amélioration par défaut

L’**Instruction standard (prompt par défaut)** s’exécute automatiquement après la reconnaissance vocale normale lorsqu’elle est activée. Par défaut, elle révise la transcription sans en changer le sens et renvoie uniquement le texte final.

Si l’instruction standard est désactivée, une dictée normale est insérée sans amélioration par IA.

## Instructions d’IA personnalisées

Créez des prompts supplémentaires pour des traitements spécialisés. Chaque prompt peut comporter :

- Un titre.
- Un état activé ou désactivé.
- Son propre raccourci clavier global.
- Le texte d’instruction envoyé avec la transcription.
- Une option permettant de copier le texte actuellement sélectionné dans l’instruction.
- Des textes d’instruction distincts avant et après le contenu sélectionné.

Appuyer sur le raccourci d’un prompt personnalisé enregistre la voix comme une dictée normale, puis applique ce prompt au lieu de celui par défaut. Vous pouvez par exemple résumer, modifier le ton, traduire ou mettre en forme une note dictée.

## Traitement par IA et remplacement

Ce déroulement modifie directement du texte dans une autre application :

1. Sélectionnez du texte modifiable dans l’application cible.
2. Appuyez sur le raccourci configuré pour **Traitement par IA et remplacement**.
3. Prononcez une instruction, par exemple « Traduire en anglais » ou « Corriger l’orthographe ».
4. Voice2Win copie la sélection, envoie le texte sélectionné et l’instruction vocale à l’environnement d’IA configuré, puis remplace la sélection par le résultat.

L’application cible doit prendre en charge les opérations normales de copier-coller. Ne déplacez pas la sélection ni le curseur pendant l’opération. Si aucune sélection ne peut être copiée, si l’instruction est trop courte ou si le modèle ne renvoie rien, Voice2Win conserve le texte d’origine et affiche un message dans l’indicateur.

## Paramètres de l’Amélioration par IA

Les valeurs par défaut conviennent à la plupart des utilisateurs :

| Paramètre | Valeur par défaut | Effet |
| --- | ---: | --- |
| Taille du contexte | 4096 | Quantité de texte que le modèle peut prendre en compte simultanément. Les valeurs supérieures nécessitent plus de mémoire. |
| Nombre maximal de jetons | 512 | Longueur maximale de la sortie. Une valeur supérieure autorise des résultats plus longs. |
| Température | 0,2 | Les valeurs faibles sont plus sobres et cohérentes ; les valeurs élevées sont plus créatives. |
| Longueur minimale de transcription | 20 caractères | Les enregistrements plus courts ignorent l’amélioration par IA. |
| Prompt système | Rôle et règles intégrés | Envoyé avant les prompts d’amélioration ordinaires. Une valeur vide n’envoie aucun prompt système. |

Le prompt système ne s’applique pas aux modèles de Traitement par IA et remplacement, car ceux-ci contiennent déjà leur instruction complète.

## Stockage et environnements d’exécution

Les modèles d’IA utilisent normalement la zone de stockage des modèles. Vous pouvez définir un autre dossier, de préférence sur un autre disque, et y copier les téléchargements existants.

L’Amélioration par IA peut s’exécuter sur le processeur principal, une carte graphique compatible, Ollama, LM Studio ou une instance Voice2Win partagée. Consultez [Modèles d’IA et matériel](https://github.com/Appshines/Voice2Win/wiki/Francais-Modeles-IA-et-materiel).
