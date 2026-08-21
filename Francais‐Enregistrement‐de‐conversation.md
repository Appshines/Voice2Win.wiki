# Enregistrement de conversation

L’Enregistrement de conversation capture une discussion entre plusieurs personnes, transcrit les paroles et affecte les interventions aux locuteurs détectés. Cette fonction utilise des modèles distincts de reconnaissance des locuteurs, en plus du modèle normal de transcription.

## Préparer la fonction

1. Ouvrez **Paramètres → Enregistrement de conversation**.
2. Sélectionnez un modèle de reconnaissance des locuteurs.
3. Utilisez **Gérer les modèles** pour télécharger les fichiers nécessaires.
4. Revenez à l’onglet Enregistrement de conversation et activez l’enregistrement.

Les familles de modèles disponibles présentent des caractéristiques différentes en matière de licence et de qualité :

- **Standard** utilise Pyannote Segmentation 3.0 avec des représentations CAM++. Il est compact et emploie les licences permissives MIT/Apache 2.0, adaptées à un usage commercial.
- **Haute qualité** utilise Reverb Diarization avec des représentations NVIDIA TitaNet-Large pour mieux séparer les locuteurs. Sa licence autorise uniquement un usage non commercial.

Vérifiez la licence avant de choisir un modèle pour des enregistrements professionnels ou commerciaux.

## Pendant une conversation

- **Pause en secondes pour une nouvelle section** définit quand une pause commence une nouvelle section de conversation.
- **Locuteurs attendus** peut rester sur Automatique ou être défini sur un nombre connu.
- Les sections en direct et finalisées affichent leur état actuel.
- Les locuteurs détectés reçoivent des noms génériques comme Locuteur 1 jusqu’à ce que vous les renommiez.
- Vous pouvez renommer les sections et les locuteurs et réaffecter une intervention à une autre personne.

Les raccourcis globaux de dictée et de commandes vocales sont désactivés tant que l’enregistrement de conversation est actif.

## Paramètres de sensibilité

La **Sensibilité de séparation des locuteurs** modifie la facilité avec laquelle les voix similaires sont distinguées :

- Une sensibilité faible tend à regrouper les voix similaires.
- Une sensibilité élevée sépare plus vigoureusement les voix proches, mais peut créer des locuteurs supplémentaires.

La **Sensibilité de détection de la parole** définit le seuil sonore à partir duquel un bloc détecté est considéré comme de la parole. Les valeurs élevées rejettent mieux les clics et le bruit de fond ; les valeurs faibles détectent les voix plus discrètes.

## Exploiter le résultat

- Copier une intervention individuelle.
- Supprimer une intervention ou une section entière.
- Ouvrir la conversation complète et inclure éventuellement les horodatages.
- Effacer tout l’historique de la conversation lorsqu’il n’est plus nécessaire.

## Vérification facultative des faits

Activez la vérification des faits pour permettre au modèle local d’Amélioration par intelligence artificielle (IA) configuré d’identifier les affirmations vérifiables et de les comparer à des sources Wikipédia. Les verdicts peuvent être Exact, Partiellement exact, Inexact ou Invérifiable, avec une valeur de confiance et des liens vers les sources.

Limite de confidentialité : le texte de la conversation est traité par l’environnement d’IA configuré. Avec un modèle intégré, il reste local. Seuls de courts termes de recherche encyclopédique, et non la conversation complète, sont envoyés à Wikipédia. La vérification nécessite que l’Amélioration par IA soit configurée.

La reconnaissance des locuteurs est probabiliste. Considérez les affectations et les verdicts comme une aide, et non comme des enregistrements faisant autorité.
