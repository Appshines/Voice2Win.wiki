# Modèles d’IA et matériel

Voice2Win distingue trois types de tâches effectuées par des modèles. Comprendre leurs différences facilite grandement le choix des paramètres de modèles d’intelligence artificielle (IA) et de matériel.

| Tâche | Objectif | Technologie |
| --- | --- | --- |
| Transcription principale | Dictée normale, commandes vocales, transcription par blocs et retranscription | Whisper ou Parakeet |
| Transcription en continu | Résultats provisoires très précoces pendant l’enregistrement | Modèle en ligne Sherpa-ONNX séparé |
| Amélioration par IA | Révise ou transforme le texte | Modèle Gemma intégré, Ollama, LM Studio ou instance Voice2Win partagée |

Parakeet est un moteur principal de transcription, et non un modèle de transcription en continu.

## Whisper ou Parakeet

### Whisper

OpenAI Whisper offre une très bonne reconnaissance hors ligne dans de nombreuses langues. Il utilise plus de ressources et est généralement plus lent que Parakeet. L’accélération graphique est recommandée pour les grands modèles et la transcription par blocs en temps réel.

### Parakeet

NVIDIA Parakeet V3 est nettement plus efficace et fonctionne bien sur le processeur principal. Il peut commettre légèrement plus d’erreurs que Whisper et prend en charge moins de langues. Choisissez-le lorsque la vitesse et la faible utilisation des ressources sont plus importantes que la couverture multilingue maximale.

Les paramètres **Modèles d’IA** affichent uniquement les modèles du moteur sélectionné. Utilisez **Gérer les modèles** pour télécharger ou supprimer des fichiers. La liste Modèle actuel de la fenêtre principale permet ensuite de choisir parmi les modèles téléchargés.

## Affectation de l’environnement d’exécution

Le tableau **Processeur principal (CPU)/cartes graphiques (GPU) et affectation des modèles d’IA** attribue indépendamment la Transcription audio et l’Amélioration par IA.

- Le **Processeur principal (CPU)** est le choix le plus compatible, mais peut être plus lent.
- Une **Carte graphique (GPU)** accélère les tâches prises en charge et affiche un avertissement si elles risquent d’être lentes ou si la mémoire graphique est insuffisante.
- **Ollama ou LM Studio** peuvent fournir l’Amélioration par IA depuis un serveur local. Saisissez l’hôte et le port, recherchez éventuellement sur le réseau local utilisant le protocole Internet version 4 (IPv4), actualisez la liste et sélectionnez un modèle détecté.
- Une **instance Voice2Win partagée** peut fournir la transcription audio, l’Amélioration par IA ou les deux depuis un autre ordinateur.

Changer d’environnement recharge le modèle concerné en arrière-plan et peut prendre un certain temps.

## Accélération selon la plateforme

- Whisper et l’Amélioration par IA intégrée utilisent l’accélération graphique Vulkan sous Windows et Linux ; macOS utilise son parcours graphique natif.
- Parakeet et la transcription en continu sous Windows utilisent DirectML pour l’accélération graphique.
- Le processeur principal reste disponible comme solution de secours.

Voice2Win évite volontairement d’inclure les environnements CUDA en raison de la taille de leurs paquets. Il est plus important de disposer d’un pilote graphique récent compatible avec Vulkan ou DirectML que d’installer CUDA séparément.

## Planifier l’utilisation de la mémoire

Les modèles vocaux et d’IA peuvent résider en mémoire simultanément. Leur consommation combinée est importante :

- Si la mémoire graphique dédiée est insuffisante, choisissez des modèles plus petits ou davantage quantifiés.
- Affectez une tâche au processeur principal et l’autre à la carte graphique.
- Évitez de charger un modèle dont l’avertissement estime une consommation supérieure à la mémoire système ou graphique disponible ; une pagination intensive peut bloquer tout l’ordinateur.
- Utilisez l’autre emplacement de stockage des modèles d’IA lorsque la limite concerne l’espace disque plutôt que la mémoire.

## Serveurs d’IA externes

Ollama utilise par défaut le port `11434` et LM Studio le port `1234`. Voice2Win interroge la liste des modèles du serveur sélectionné et envoie les prompts d’amélioration uniquement à ce serveur. Sa disponibilité, sa confidentialité et le comportement de ses modèles relèvent de cette installation.

## Partager un environnement Voice2Win

Un ordinateur Voice2Win peut mettre ses modèles vocaux et d’IA chargés à la disposition d’autres instances :

1. Dans **Paramètres → Modèles d’IA**, activez le partage de l’environnement.
2. Choisissez un port et éventuellement un mot de passe.
3. Sur l’autre ordinateur, ajoutez une instance Voice2Win partagée et saisissez son nom ou son adresse IPv4, son port et son mot de passe, ou recherchez sur le réseau local.
4. Affectez la Transcription audio et/ou l’Amélioration par IA à la ligne distante.

L’ordinateur qui partage affiche les clients connectés et leur dernière utilisation. Utilisez des versions identiques ; une différence peut provoquer des problèmes de compatibilité. Une instance qui consomme elle-même un environnement partagé ne peut pas le retransmettre.

Cette fonction envoie les données des tâches par la connexion réseau configurée. Utilisez un réseau fiable et un mot de passe si d’autres personnes peuvent atteindre le port.
