# Transcription en temps réel

La Transcription en temps réel affiche le texte reconnu sous l’indicateur d’enregistrement pendant que l’enregistrement est encore en cours. Activez-la dans **Paramètres → Transcription en temps réel**, puis choisissez exactement un mode.

## Transcription par blocs

La Transcription par blocs réutilise le modèle principal Whisper ou Parakeet sélectionné. Pendant l’enregistrement, elle transcrit des fenêtres audio qui se chevauchent, fusionne les mots reconnus à l’aide de leurs horodatages et considère le texte comme stable lorsqu’il est resté inchangé. À la fin de l’enregistrement, Voice2Win ajoute la partie finale manquante ou effectue une transcription de secours complète si des lacunes ont été détectées.

Avantages :

- Utilise le même modèle principal et la même sélection de langue que la transcription finale.
- Rend les longues dictées exploitables plus tôt, sans charger un autre moteur de reconnaissance en continu.
- Peut exécuter des vérifications supplémentaires décalées autour des limites de phrase afin de corriger les résultats précédents.

Exigences et compromis :

- Conçue pour l’accélération par carte graphique et parfois indisponible lorsque la transcription audio est affectée au processeur principal.
- Nécessite suffisamment de mémoire graphique pour le modèle sélectionné et les traitements superposés.
- Des fenêtres plus fréquentes ou plus grandes augmentent l’utilisation des ressources.

### Paramètres des blocs

| Paramètre | Valeur par défaut | Effet |
| --- | ---: | --- |
| Taille de fenêtre | 10 secondes | Durée audio maximale traitée par une exécution du modèle principal. Les grandes fenêtres ajoutent du contexte, mais prennent plus de temps. |
| Intervalle de progression | 3 secondes | Temps entre de nouveaux instantanés. Les valeurs faibles actualisent plus souvent et lancent davantage de traitements. |
| Chevauchement/contexte | 20 secondes | Audio précédent inclus à nouveau pour fournir du contexte et fusionner les résultats. |
| Délai de stabilité | 6 secondes | Durée pendant laquelle le nouveau texte doit rester inchangé avant de devenir stable. |
| Limite pendant le silence | 1 000 millisecondes | Accepte le texte stable en attente après cette période sans parole détectée. |
| Vérifications supplémentaires aux limites de phrase | 2 | Vérifications décalées supplémentaires par limite ; zéro les désactive. |
| Facteur de décalage | 20 pour cent | Détermine le décalage des fenêtres de phrase supplémentaires. |

Utilisez **Restaurer les valeurs par défaut** si vos réglages ralentissent la sortie ou la rendent moins stable.

## Transcription en continu

La Transcription en continu exécute un moteur de reconnaissance en ligne Sherpa-ONNX séparé, parallèlement à l’enregistrement. Elle produit très tôt des phrases provisoires que le modèle principal affine ensuite par groupes superposés.

Avantages :

- Fournit les premiers résultats provisoires visibles le plus rapidement possible.
- Peut s’exécuter sur le processeur principal ou, sous Windows, avec l’accélération graphique DirectML.

Compromis :

- Prend uniquement en charge les langues pour lesquelles un modèle continu existe dans le catalogue actuel.
- La reconnaissance provisoire brute peut être moins précise que le résultat final du modèle principal.
- Télécharge et met en cache un modèle supplémentaire pour chaque langue ou variante sélectionnée.

### Paramètres du mode continu

- **Environnement d’exécution** — choisissez le processeur principal pour la compatibilité ou une carte graphique Windows pour la vitesse.
- **Modèle audio continu** — **Plus rapide** minimise la latence et le temps de chargement ; **Plus précis, mais plus lent** utilise davantage de ressources pour améliorer la qualité.
- **Nombre de phrases affinées ensemble** — définit la fenêtre superposée d’affinage par le modèle principal, de 1 à 8 phrases ; la valeur par défaut est 2.
- **Modèles audio continus chargés** — répertorie les modèles en cache et permet de les supprimer. Un modèle supprimé est téléchargé à nouveau si nécessaire.

## Paramètre d’affichage commun

**Hauteur maximale du texte sous l’indicateur d’enregistrement** limite le texte en temps réel à 10–90 pour cent de la hauteur de l’écran ; la valeur par défaut est 50 pour cent. Un texte plus long reste défilable et suit le dernier résultat jusqu’à ce que vous remontiez manuellement.

## Quel mode choisir ?

- Choisissez **Transcription par blocs** pour bénéficier du comportement du modèle principal si la carte graphique dispose de suffisamment de performances et de mémoire.
- Choisissez **Transcription en continu** si l’apparition la plus rapide possible du texte provisoire est importante et que votre langue est prise en charge.
- Désactivez la transcription en temps réel si vous préférez le traitement le plus simple et avez uniquement besoin du résultat final après l’enregistrement.
