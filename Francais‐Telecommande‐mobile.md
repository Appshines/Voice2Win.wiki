# Télécommande mobile

L’onglet **Connecter un appareil mobile** crée une télécommande utilisable dans un navigateur. Scannez son code de réponse rapide (QR) avec un téléphone ou une tablette. Aucune application mobile Voice2Win n’est nécessaire.

La page distante peut :

- Déclencher la Dictée vocale en mode Maintenir ou Verrouiller.
- Déclencher les Commandes vocales et afficher la liste configurée.
- Utiliser le microphone sélectionné de l’ordinateur.
- Capturer éventuellement le son de l’appareil mobile et le proposer comme source d’enregistrement active de Voice2Win.

## Types de connexion

### Réseau local

Le téléphone et l’ordinateur doivent se trouver sur le même réseau local. Ce mode offre une faible latence et maintient la connexion à l’intérieur de votre réseau.

1. Activez **Autoriser la connexion à distance**.
2. Sélectionnez une carte réseau ou laissez Voice2Win la choisir automatiquement.
3. Si Windows vous y invite, utilisez une fois **Ouvrir les ports du pare-feu** avec des droits élevés.
4. Scannez le code QR ou ouvrez l’adresse affichée sur l’appareil mobile.

Si l’ordinateur possède plusieurs cartes réseau, choisissez celle qui dessert le même réseau local que le téléphone. **Utiliser cette carte réseau de façon permanente** conserve ce choix.

### Internet avec Tailscale Funnel

Ce mode publie une adresse chiffrée utilisant le protocole sécurisé de transfert hypertexte (HTTPS) par l’intermédiaire de Tailscale Funnel, afin que la page distante soit accessible depuis un autre réseau.

Conditions requises :

- Installer Tailscale sur l’ordinateur Voice2Win.
- Se connecter à un compte Tailscale gratuit et établir la connexion.
- Autoriser Funnel dans la page d’administration de Tailscale lorsque cela est demandé.
- Attendre que l’adresse publique soit disponible ; la première publication peut prendre plusieurs minutes.

L’accès est protégé par le lien de sécurité intégré au code QR. Le trafic utilise l’infrastructure Tailscale ; ce mode n’est donc pas exclusivement local et nécessite de faire confiance à Tailscale.

## Sécurité du lien

- **Régénérer le code QR et le lien à chaque démarrage** fournit un nouveau jeton d’accès à chaque exécution. Les liens enregistrés cessent de fonctionner après un redémarrage.
- **Code QR et lien statiques** permet d’enregistrer la page dans les favoris, mais toute personne obtenant le lien peut le réutiliser jusqu’à ce que le paramètre de sécurité change.

Traitez l’adresse complète comme un mot de passe. Ne la publiez pas et ne la partagez pas publiquement.

## Utiliser le microphone mobile sur le réseau local

Les navigateurs n’autorisent la capture du microphone que dans un contexte sécurisé. Pour une connexion locale sans nuage, Voice2Win crée son propre certificat d’autorité de certification (CA) locale et un certificat HTTPS.

1. Activez la connexion locale chiffrée.
2. Ouvrez ou scannez l’adresse séparée d’installation du certificat.
3. Installez le certificat CA généré sur le téléphone et marquez-le explicitement comme fiable.
4. Scannez à nouveau le code QR principal de connexion.
5. Autorisez l’accès au microphone lorsque le navigateur le demande.
6. Activez **Capturer l’audio par l’intermédiaire de l’appareil mobile** et sélectionnez l’appareil mobile dans la liste Périphérique d’enregistrement de Voice2Win.

Un seul appareil mobile peut fournir du son à la fois. La page distante indique si un autre appareil possède déjà la connexion audio.

Installer un certificat CA accorde votre confiance à cette autorité sur l’appareil. Installez uniquement le certificat généré par votre propre ordinateur Voice2Win et supprimez-le lorsque vous n’utilisez plus la fonction.

## Résoudre les problèmes de connexion

1. Fermez la page distante et scannez à nouveau le code QR actuel.
2. Utilisez **Reconstruire la connexion** dans le panneau d’aide.
3. En mode local, vérifiez que les deux appareils utilisent le même Wi-Fi et désactivez temporairement les données mobiles pour le test.
4. Actualisez la liste des cartes réseau et essayez celle qui porte l’adresse locale active de l’ordinateur.
5. En mode Funnel, vérifiez l’accès à Internet sur les deux appareils, la connexion Tailscale, l’autorisation de Funnel et la [page publique d’état de Tailscale](https://status.tailscale.com/).

Autres solutions générales : [Dépannage](https://github.com/Appshines/Voice2Win/wiki/Francais-Depannage).
