<img src="docs/logo.png" width="96" alt="">

# RL Map Sync

Installe les maps custom de Rocket League et les synchronise avec tes potes, pour jouer ensemble avec [BakkesMod](https://bakkesmod.com) et Rocket Plugin. Fini les « Content mismatch (Error: 40) ».

**English:** a small Windows app, in English and French, that installs Rocket League custom maps in the right folders, syncs them between friends, explains "Content mismatch" errors and can link two PCs without a VPN (beta). Download the `.exe` below and run it. The language follows Windows and can be changed under **More**. The **Help** button explains every feature.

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

- **Télécharger une map** : recherche et installe depuis [modifyapp.com](https://modifyapp.com/rocket-league/maps).
- **Partager des maps** : après un seul échange de code, vos applis se retrouvent. Les maps manquantes viennent de modifyapp.com, jamais du PC d'un autre joueur.
- **Créer une partie** personnalisée sur une map workshop ou un stade du jeu : mode, mutateurs et préréglages restent affichés à droite de tes maps. Rocket Plugin devient facultatif.
- **Rejoindre** un pote en deux clics, à travers BakkesMod.
- **Réseau entre potes**, en bas de la fenêtre : crée un réseau, donne son code, et vois qui est connecté (9 personnes au plus). Un VPN pour Rocket League, sans rien à installer.
- **Hosts** : dans un réseau, seuls les hosts peuvent héberger. Le créateur en nomme d'autres avec « + host » ; s'il part, le rôle passe tout seul à un autre membre. Il peut aussi exclure quelqu'un : le code du réseau change, et les autres reçoivent le nouveau tout seuls.
- **Connexion au choix** : lien direct entre vos PC (par défaut), par notre serveur Cloudflare si une box bloque, ou même Wi-Fi / VPN sans aucun serveur. L'appli ne change jamais toute seule.
- **Même version pour tous** : l'appli refuse de rejoindre une partie si vos versions sont différentes, et dit qui doit se mettre à jour.
- **Textures du workshop** : si elles manquent, l'appli propose de les installer depuis modifyapp.com. Chaque fichier est vérifié, et rien n'est remplacé.
- **Codes d'ami courts** : 8 chiffres, valables une fois pendant 15 minutes, et tu acceptes toi-même la demande.
- **Amis** : ta liste sous ton profil, avec « Inviter » en un clic, sans code. Un seul réseau créé par personne.
- **Réglages conseillés** : selon la map, ta dernière partie dessus, les conseils de son auteur ou une idée par type de map.
- **Mutateurs en pleine partie** : boost, gravité, balle, durée, score et plus changent en direct ; pour le reste, l'appli propose de relancer la map.
- **Mise à jour en un clic** : l'appli cherche les nouvelles versions toute seule, ou quand tu cliques sur « Chercher une mise à jour ». Pas besoin de revenir ici : elle télécharge, vérifie le fichier et redémarre. Une version dépassée est bloquée, jamais en pleine partie.
- **Parties en ligne** : ouvre ta partie à tous, ou rejoins celle de quelqu'un depuis la liste.
- **Appeler mes potes** : quand tu lances une map, tes potes connectés voient une fenêtre pour te rejoindre en un clic.
- **Rejoindre sans avoir la map** : clique sur un pote du réseau. L'appli prend les maps qui manquent sur modifyapp.com, relance le jeu et rejoint. Elle suit aussi l'hôte quand il change de map.
- **1 à 20 balles** : au-delà des choix du jeu (2, 4, 6), l'appli pose un petit plugin BakkesMod, `rlmapsync.dll`. Seul l'hôte en a besoin.
- **File d'attente** : la map suivante se lance à la fin de la partie. Le bouton « File d'attente », en bas, permet de changer l'ordre, d'ajouter, de retirer et de modifier les mutateurs de chaque map. Les autres membres du réseau peuvent télécharger d'un clic toutes les maps de la file du host.
- **Raccourci en jeu** : F7 affiche l'appli par-dessus Rocket League (en mode « Sans bordure »).
- **Mutateurs par équipe** : boost, puissance du boost, taille des voitures et force de frappe, séparément pour les bleus et les orange. F8 pendant la partie affiche ces réglages par-dessus le jeu en « Sans bordure » (hôte seulement).
- **Fenêtre à ta taille** : glisse le bord des parties gauche et droite pour les élargir ou les rétrécir.
- **Mutateurs visibles par tous** : clique sur un joueur qui héberge, ou sur une partie en ligne, pour voir son mode de jeu et ses mutateurs.
- **Chercher dans tes maps** : une barre au-dessus de la liste (Ctrl+F) filtre pendant que tu écris.
- **Vignettes ou liste** : tes maps et la recherche s'affichent avec leurs images, ou en liste.
- **Maps Steam** : les maps workshop de ton compte Steam apparaissent toutes seules, et s'ajoutent au jeu en un clic. Tes potes les reçoivent si elles sont aussi sur modifyapp.com.
- **Glisser-déposer** : installe un `.zip`, `.udk` ou `.upk`.
- **Réparer les maps** : crée les copies qui manquent pour pouvoir rejoindre, et retire celles en trop.
- **Problème de connexion** : lit les logs du jeu et explique pourquoi la connexion a échoué.
- **Gérer** : favoris, images, suppression dans les deux dossiers.
- **Mises à jour** : l'appli prévient quand une nouvelle version est disponible.
- **Anglais et français** : anglais par défaut, français dans « Settings ».

Le bouton **Aide** de l'appli détaille chaque fonction.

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

- Le partage utilise le port TCP 7791, en lecture seule, sur réseau local ou VPN. Les autres adresses Internet sont refusées.
- Partie publique : le serveur montre à tous ton pseudo, ta map et le nombre de joueurs. L'hôte et chaque joueur peuvent voir leurs adresses Internet. Un inconnu n'atteint que le port du jeu : ni tes maps, ni tes réseaux, ni les autres joueurs. Une map manquante vient seulement de modifyapp.com.
- Réseau entre potes : les PC se parlent directement, avec chiffrement (AES-128 et HMAC-SHA256). Un petit serveur (Cloudflare Workers) les met en contact et relaie les paquets si une box bloque. Il voit les adresses Internet et une empreinte du code, jamais le code ni le contenu. Les membres voient ton pseudo, ton adresse Internet et la liste de tes maps. Seuls le port du jeu (UDP 7777) et cette liste leur sont accessibles. Aucun fichier ne passe d'un PC à l'autre.
- Un pote enregistré voit ton pseudo et la liste de tes maps, celles de Steam comprises. Sur réseau local ou VPN, cette liste n'est pas chiffrée par l'appli.
- La liaison directe est chiffrée et authentifiée avec le secret du code de réseau (AES-CTR et HMAC-SHA256). Ce protocole est fait maison et n'a pas été audité. Donne les codes de réseau et d'ami seulement à tes potes.
- L'appli contacte modifyapp.com pour la recherche, les téléchargements et les images, et GitHub au démarrage pour les mises à jour. La liaison directe demande ton adresse publique aux serveurs STUN de Google et Cloudflare. Aucune statistique n'est collectée.
- Les réglages sont dans `%LocalAppData%\RlMapSync`.

## Licence

Gratuit, tous droits réservés : voir [LICENSE](LICENSE). Projet de fan, sans lien avec Psyonix, Epic Games, BakkesMod, Rocket Plugin ou Modify. Les maps appartiennent à leurs auteurs.
