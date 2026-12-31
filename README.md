<img src="docs/logo.png" width="96" alt="">

# RLsync

Installe les maps custom de Rocket League et les synchronise avec tes potes, pour jouer ensemble avec [BakkesMod](https://bakkesmod.com) et Rocket Plugin. Fini les « Content mismatch (Error: 40) ».

**English:** a small Windows app, in English and French, that installs Rocket League custom maps in the right folders, lets you open a server for your friends without a VPN, and explains "Content mismatch" errors. Download the `.exe` below and run it. The language and the help are in **Settings**.

## [Télécharger RLMapSync.exe](https://github.com/thesmartnath095/rl-map-sync/releases/latest/download/RLMapSync.exe)

Rien à installer : lance le fichier.

### Windows affiche un avertissement ?

L'appli n'est pas signée, donc Windows peut afficher « Windows a protégé votre ordinateur » au premier lancement. Télécharge-la seulement depuis cette page, puis :

1. Fais un clic droit sur `RLMapSync.exe`, puis **Propriétés**.
2. En bas, coche **Débloquer**, puis clique sur **OK**.
3. Lance l'appli.

Tu peux aussi cliquer sur **Informations complémentaires**, puis **Exécuter quand même**, dans l'avertissement.

Si ton antivirus supprime le fichier ou affiche un nom de menace, ne force pas : préviens l'auteur avec le nom de l'antivirus et le message.

**English:** the app is not signed, so Windows may show "Windows protected your PC" the first time. Download it only from this page, then:

1. Right-click `RLMapSync.exe` and choose **Properties**.
2. At the bottom, tick **Unblock**, then click **OK**.
3. Run the app.

You can also click **More info**, then **Run anyway**, in the warning.

If your antivirus deletes the file or names a threat, do not force it: tell the author which antivirus you use and what it says.

![Fenêtre principale](docs/app.png)

## Ce qu'elle fait

**Jouer ensemble**

- **Ton serveur** : crée-le en un clic, donne ton code ou appelle tes amis. Tu acceptes chaque personne qui veut entrer (de 2 à 64 joueurs, au choix). Rien à installer d'autre, pas de VPN.
- **L'hôte décide** : lui seul choisit les maps, l'ordre et les mutateurs. Il peut passer son rôle à quelqu'un (qui pourra le lui repasser), nommer des co-hôtes ou exclure un joueur. S'il ferme son serveur, il garde son code et sa file ; si son appli se coupe, un joueur prend le relais.
- **Rejoindre** : les serveurs de tes amis et les serveurs publics sont sur la même page. L'appli prend les maps qui manquent sur modifyapp.com, puis entre dans le match, et suit l'hôte quand il change de map.
- **Entre amis ou public** : un inconnu ne voit que le match, ni tes maps, ni tes amis, ni les autres joueurs.
- **Amis** : un code de 8 chiffres par personne, toujours le même. Il faut encore accepter chaque demande.
- **Events** : des serveurs annoncés par les créateurs, avec leurs maps et leurs mutateurs. Ils s'affichent en haut de **Rejoindre**.
- **Même version pour tous** : l'appli refuse de rejoindre si vos versions sont différentes. Une mise à jour peut attendre, mais il la faut pour jouer en ligne.

**Les matchs**

- **File d'attente** : clique sur des maps pour les ajouter, fais-les glisser pour changer l'ordre. Le match suivant part tout seul. La file est gardée d'une fois à l'autre.
- **Mutateurs** : chaque match a les siens, avec des préréglages et des conseils selon la map. Pendant un match, presque tout change en direct ; pour le reste, l'appli propose de relancer la map.
- **Mutateurs par équipe** : boost, puissance du boost, taille des voitures et force de frappe, pour les bleus ou les orange. F8 les affiche par-dessus le jeu en « Sans bordure ».
- **1 à 20 balles** : au-delà des choix du jeu, l'appli pose un petit plugin BakkesMod, `rlmapsync.dll`. Il est installé chez l'hôte, et chez les autres seulement si l'hôte change la taille des voitures.
- **Raccourci en jeu** : F7 affiche l'appli par-dessus Rocket League (en « Sans bordure »).

**Les maps**

- **Ajouter des maps** : recherche, tri et filtres sur [modifyapp.com](https://modifyapp.com/rocket-league/maps), ou glisse un `.zip`, `.udk` ou `.upk` sur la fenêtre.
- **Vote pour la prochaine map** : l'hôte propose les trois premières maps de sa file, chacun vote d'un clic. L'hôte peut toujours lancer sans attendre.
- **Mes maps** : recherche (Ctrl+F), filtres par genre, favoris, images, grille ou liste. « Voir ses maps », dans la fiche d'un ami, montre celles qui te manquent et les télécharge. « Proposer à un ami » lui envoie seulement le nom de la map : son appli la télécharge sur le site.
- **Maps Steam** : les maps de ton Workshop Steam apparaissent toutes seules, et « Réparer les maps » les ajoute au jeu.
- **Aucun fichier ne passe d'un PC à l'autre** : les maps viennent toujours de modifyapp.com.

**Réglages et réparation**

- « Vérifier à nouveau » contrôle le dossier du jeu, les textures, les maps, la connexion, BakkesMod et la version, avec un bouton pour réparer chaque partie.
- **Connexion au choix** : lien direct entre vos PC (par défaut), ou même Wi-Fi / VPN, sans aucun serveur, si une box bloque.
- **La dernière connexion a échoué ?** L'appli lit le journal du jeu et explique pourquoi.
- **Mise à jour en un clic** : elle télécharge, vérifie le fichier et redémarre.
- **Légère** : dessinée sans la carte graphique, elle rend presque toute sa mémoire au jeu quand elle est réduite.
- **Français et anglais.**

## Pourquoi « Content mismatch » avec la même map ?

Pour héberger, le jeu charge la map depuis `CookedPCConsole\mods`. Pour rejoindre, il doit la retrouver seul, et il lui faut un `.upk`, présent avant le lancement du jeu : une copie dans `CookedPCConsole\rocketplugin`. Si la map est déjà en `.upk` dans `mods`, pas de copie : le jeu afficherait « Ambiguous package name ». L'appli s'occupe des deux.

## Anti-triche

BakkesMod ne marche que sans Easy Anti-Cheat, un mode de lancement proposé par le jeu lui-même.

- **Epic** : trois petits points de Rocket League, puis « Lancer sans anti-triche ».
- **Steam** : choisis « sans anti-triche » au lancement et retiens le choix.

Sans anti-triche, pas de matchs en ligne ni de classé. L'appli ne contourne rien : elle vérifie seulement le mode utilisé.

## Commande du jeu

L'appli passe par l'accès RCON de BakkesMod, local et protégé par mot de passe. Avec ton accord, elle ajoute `exec` à `data\rcon_commands.cfg` et écrit sa commande dans `cfg\rlmapsync.cfg`. Pour annuler, retire la ligne `exec`.

## Réseau et vie privée

- Serveur public : la liste montre à tous ton pseudo, le nom de ton serveur, ta map et le nombre de joueurs. L'hôte et chaque joueur peuvent voir leurs adresses Internet. Un inconnu n'atteint que le port du jeu : ni tes maps, ni tes amis, ni les autres joueurs. Une map manquante vient seulement de modifyapp.com.
- Serveur entre amis : les PC se parlent directement, avec chiffrement (AES-128 et HMAC-SHA256). Un petit serveur (Cloudflare Workers) les met en contact ; le jeu passe directement entre vos PC. Il voit les adresses Internet et une empreinte du code, jamais le code ni le contenu. Les membres voient ton pseudo, ton adresse Internet et la liste de tes maps. Seuls le port du jeu (UDP 7777) et cette liste leur sont accessibles. Aucun fichier ne passe d'un PC à l'autre.
- Un ami enregistré voit ton pseudo et, s'il la demande, la liste de tes maps, celles de Steam comprises. Elle est chiffrée : notre serveur ne peut pas la lire.
- La liaison directe est chiffrée et authentifiée (AES-CTR et HMAC-SHA256). Sa clé vient du code de réseau et des clés des deux joueurs (ECDH P-256) : avoir le code sans être accepté ne suffit pas. Ce protocole est fait maison et n'a pas été audité. Donne les codes de réseau et d'ami seulement à tes potes.
- L'appli contacte modifyapp.com pour la recherche, les téléchargements et les images, et GitHub au démarrage pour les mises à jour. La liaison directe demande ton adresse publique aux serveurs STUN de Google et Cloudflare. 
- L'appli compte combien de personnes l'utilisent : un numéro au hasard, ta version, ta langue et ton pays, sans pseudo ni adresse Internet. Pour un event, elle dit aussi une seule fois que tu l'as vu, que tu es venu et que tu es resté 10 minutes : notre serveur ne garde que des totaux. Elle prévient avant le premier envoi, et ça se coupe dans **Réglages**.
- Un message envoyé avec **Signaler un bug ou proposer une idée** part avec ton pseudo, ta version de l'appli, celle de Windows et l'état du jeu. La fenêtre le montre avant l'envoi.
- Les réglages sont dans `%LocalAppData%\RlMapSync`.

## Licence

Gratuit, tous droits réservés : voir [LICENSE](LICENSE). Projet de fan, sans lien avec Psyonix, Epic Games, BakkesMod, Rocket Plugin ou Modify. Les maps appartiennent à leurs auteurs.
