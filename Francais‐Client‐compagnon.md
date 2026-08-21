# Client compagnon

> **Aperçu développeur :** les connexions client ne sont visibles que dans le mode développeur de Voice2Win. L'implémentation actuelle du client compagnon est destinée à Windows.

Le client compagnon permet à un autre ordinateur du même réseau local de fournir son microphone et ses raccourcis clavier à un ordinateur hôte Voice2Win. Il ne s'agit pas de la télécommande accessible dans le navigateur du téléphone, mais d'une application de bureau autonome prévue pour un second ordinateur.

Aucun relais dans le cloud n'est utilisé. Les deux ordinateurs doivent se trouver sur le même réseau local.

## Configurer l'ordinateur hôte Voice2Win

1. Activez le mode développeur afin d'afficher **Paramètres → Connexions client**.
2. Activez **Autoriser les connexions client**.
3. Sélectionnez l'adaptateur réseau permettant de joindre l'ordinateur client.
4. Choisissez le port d'écoute.
5. Copiez l'URL de connexion générée et protégée par un jeton.

L'hôte exécute ce service sur un port dédié, distinct du serveur de télécommande pour téléphone. Les clients connectés apparaissent dans la liste d'état avec leurs fonctions disponibles.

## Configurer l'ordinateur client

1. Démarrez Voice2Win Client.
2. Collez l'URL de connexion `v2wclient://...` fournie par l'hôte.
3. Activez au moins **Transférer le microphone** ou **Envoyer les raccourcis clavier à l'ordinateur hôte**.
4. Pour le transfert du microphone, sélectionnez le microphone local et vérifiez son activité sur l'indicateur de niveau.
5. Sélectionnez **Connecter**.

Une fois connecté, le client peut attendre que l'hôte sélectionne son microphone. Sur l'hôte, choisissez dans la liste **Périphérique d'enregistrement** l'entrée portant le nom de l'ordinateur distant et du microphone.

## Paramètres du client

- **Se connecter automatiquement** rétablit au démarrage la connexion avec l'adresse enregistrée.
- **Démarrer réduit** garde le client discret après son lancement.
- **Transférer le microphone** transmet le microphone sélectionné à l'hôte.
- **Envoyer les raccourcis clavier à l'ordinateur hôte** active le transfert des raccourcis locaux.
- **Actualiser les périphériques** recharge la liste des microphones locaux.

La dernière adresse, le microphone, les options de démarrage, les fonctions, les raccourcis, les actions annoncées par l'hôte et la position de la fenêtre sont enregistrés localement sur le client.

## Transférer des raccourcis clavier locaux

Après la connexion, l'hôte annonce les actions disponibles. Elles peuvent inclure la dictée vocale, les commandes vocales et les invites d'IA personnalisées activées.

1. Activez le transfert des raccourcis.
2. Sélectionnez une action de l'hôte.
3. Choisissez **Enregistrer un raccourci clavier**, puis appuyez sur la combinaison locale souhaitée.
4. Répétez l'opération pour les autres actions. Supprimez une entrée avec son bouton de suppression.

Le raccourci du client ne doit pas nécessairement correspondre à celui configuré sur l'hôte. Son utilisation déclenche l'action sélectionnée sur l'hôte dans le mode d'enregistrement configuré sur celui-ci.

## Sécurité et limitations

- L'adresse d'association contient un jeton d'accès ; ne la communiquez qu'à l'ordinateur client prévu.
- Le son et les actions transitent par le réseau local. Utilisez un réseau de confiance.
- L'hôte ne transmet que le son du client actuellement sélectionné comme périphérique d'enregistrement.
- Si l'adresse de l'hôte change, générez ou copiez une adresse de connexion actuelle, puis reconnectez-vous.
- La capture du microphone et l'énumération des périphériques du client compagnon ne sont actuellement implémentées que pour Windows.
