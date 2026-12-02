> **Note: Télécommande 4 is in French only** (both the app and its installer).

# Télécommande 4 <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f1eb-1f1f7.png" alt="drapeau français" width="32" height="32">

Vos applications, adresses, scripts et commandes, à portée d'un clic. Un menu s'ouvre aussi au clavier, là où se trouve la souris (Alt + T proposé d'abord, à activer dans les Paramètres ; la combinaison se choisit).

**Gratuite.** © 2026 Laurent. Le code est réservé.

Pour Windows 64 bits. En français.

**[Télécharger la dernière version](../../releases/latest)**



https://github.com/user-attachments/assets/ae81289e-226a-4bf1-8151-45d69f5595f7



*Les quatre images montrent l'interface avec des raccourcis d'exemple, inventés. Faites dans un navigateur, ce ne sont pas des captures de l'application en marche. Les cercles roses, leurs numéros, les traits qui les relient et les marges noires de chaque côté sont ajoutés ; l'heure (09:41) est la même partout. Sous chaque image, la légende numérotée a les numéros des cercles.*

## En images

### Écran principal

<img src="apercu.png" alt="L'écran principal de la Télécommande 4, avec quatre zones numérotées" width="560">

**Légende**

1. **Les raccourcis** : la liste. Un clic sur une ligne lance le raccourci (application, adresse web, script ou commande). Un clic droit propose Lancer, Modifier, Dupliquer, Supprimer ; on change l'ordre en faisant glisser la poignée, à droite de la ligne (elle apparaît quand la souris passe dessus).
2. **Les groupes** (barre « GRP ») : un bouton par groupe, et « + Groupe » pour en créer un. Un clic sur le bouton d'un groupe ouvre sa page (bloc « Un groupe ») ; un second clic sur le même bouton revient à la liste.
3. **Les filtres par type** : TOUS, APPS, URL, SCRIPTS, CMD. Ils ne montrent que les raccourcis du type choisi ; ce n'est pas un tri (l'ordre se règle en faisant glisser la poignée, à droite de chaque ligne).
4. **Les gros boutons** : « Ajouter » (ouvre la fenêtre « Nouveau raccourci »), « Chercher » (ouvre ou ferme la barre de recherche au-dessus de la liste), « Param. » (ouvre la page des Paramètres).

***

**Plusieurs choses d'un coup.** Réunissez des raccourcis dans un groupe (« + Groupe ») : son bouton « Tout lancer » les lance tous. La première fois, si le groupe ou l'un de ses raccourcis vient d'un fichier, la Télécommande montre d'abord ce qui va partir et demande votre accord.

### Un groupe

<img src="apercu-groupe.png" alt="Un groupe ouvert : les zones 1 à 4 de l'écran principal, le bouton du groupe, « Tout lancer » et les autres boutons de la page du groupe" width="560">

**Légende**

1. **Les raccourcis du groupe**, et seulement eux (comme la zone 1 de l'écran principal).
2. **Les groupes**, comme sur l'écran principal.
3. **Les filtres par type** : un clic dessus quitte le groupe et revient à la liste.
4. **Les gros boutons**, comme sur l'écran principal.
5. **Le bouton du groupe** (ici « Matin »), allumé tant que sa page est ouverte ; un clic dessus ferme la page.
6. **Retour** (la flèche) : revient à la liste.
7. **« Tout lancer »** : lance tous les raccourcis du groupe (éteint si le groupe est vide).
8. **« Modifier »** (le nom, la couleur et les raccourcis du groupe) et **« Exporter »** (enregistre ce groupe seul dans un fichier .json).
9. **La corbeille** : supprime le groupe, après confirmation ; les raccourcis, eux, ne sont pas supprimés.

***

**Ajouter un raccourci est facile**, de plusieurs façons :

1. dans la fenêtre « Nouveau raccourci », glissez un fichier .exe ou .lnk sur la zone prévue (cercle 1 du bloc « Ajouter un raccourci ») ;
2. ou choisissez le type (application, adresse, script ou commande), puis saisissez ou collez vous-même (cercle 2) ;
3. pour une application ou un script, vous pouvez aussi choisir le fichier avec « Parcourir » (cercle 3) ;
4. dans les Paramètres, « Ajouter un fichier à ma liste » ajoute les raccourcis et les groupes d'un fichier .json (par exemple un export de la Télécommande) : rien n'est retiré ni modifié (cercle 4 du bloc « Les Paramètres », plus bas).

### Ajouter un raccourci

<img src="apercu-ajout.png" alt="La fenêtre « Nouveau raccourci » : 1 la zone où glisser un fichier, 2 le choix du type, 3 « Parcourir »" width="560">

**Légende**

1. **La zone de dépôt** : glissez-y un fichier .exe ou .lnk (elle n'existe qu'à la création d'un raccourci).
2. **Le type** : APP, URL, SCRIPT ou CMD.
3. **« Parcourir »** : choisir le fichier au lieu de saisir son chemin (pour une application ou un script).

***

### Les Paramètres

La fenêtre est allongée sur cette image pour montrer toute la page ; dans la vraie fenêtre, on la fait défiler.

<img src="apercu-parametres.png" alt="La page des Paramètres, avec sept zones numérotées" width="560">

**Légende**

1. **Apparence** : la couleur d'accent, à choisir parmi quatre.
2. **Menu contextuel**, « Raccourci global » : on choisit la combinaison (Win, Ctrl+Win, Ctrl+Shift ou Alt, plus une lettre de A à Z ; Alt + T est proposée d'abord), puis « Activer ». Tant qu'on ne l'active pas, la section dit « inactif ». Actif, le raccourci ouvre un menu des groupes et des raccourcis là où se trouve la souris. Pour changer de touches : « Désactiver », choisir, puis « Activer ». Windows peut refuser une combinaison déjà prise par un autre programme.
3. **Données** : le nombre de raccourcis et de groupes, et « Exporter tout », qui enregistre toute la liste dans un fichier .json.
4. **« Ajouter un fichier à ma liste »** (bouton « Ajouter… ») : ajoute les raccourcis et les groupes d'un fichier .json ; rien n'est retiré ni modifié, et une copie datée de la liste d'avant est gardée.
5. **« Remplacer toute ma liste »** (bouton « Tout remplacer… », en rouge) : remplace tout par le contenu du fichier, après confirmation (sans question si la liste est déjà vide) ; une copie datée de la liste actuelle est gardée.
6. **Démarrage** : « Lancer au démarrage de Windows » (interrupteur) ; la Télécommande démarre alors cachée, près de l'horloge.
7. **Le bas de la page** (ce n'est pas un réglage) : la version, la licence, et le dossier où se trouvent LICENCE.txt et MENTIONS.txt.

***

## Télécharger

**[Télécharger la dernière version](../../releases/latest)**

**Version 4.0.0** pour Windows 64 bits. Fichier : Telecommande4_Installateur_4.0.0.exe, 8 305 152 octets (environ 7,9 Mo).

Empreinte SHA-256 : CA1B7F7D08D717855675A86E74EB68D86BD33EAFC384163595E63D70953218E0

## Installation

- Pour votre compte Windows seulement. L'installateur ne demande pas les droits d'administrateur.
- En installant ou en mettant à jour, vous acceptez la licence. L'installateur la montre avant (bouton « Licence ») et dit quel clic vaut acceptation.
- Le démarrage avec Windows n'est activé que si vous cochez la case.
- La fenêtre utilise le composant Microsoft Edge WebView2. S'il manque, l'installateur le dit et propose d'ouvrir la page de Microsoft.
- Si l'ancienne version 2.0.0 est là, la nouvelle s'installe à côté et peut reprendre une copie de vos raccourcis. L'ancienne n'est pas modifiée.
- La désinstallation retire le programme et garde vos raccourcis sur le disque.
- La licence et les mentions se lisent dans l'installateur (bouton « Licence »). Il les pose aussi dans le dossier du programme, `%LOCALAPPDATA%\Programs\Telecommande 4` (LICENCE.txt, MENTIONS.txt) ; constaté une fois, après une mise à jour sur l'ordinateur de l'auteur.

### L'avertissement de Windows

La Télécommande **n'est pas signée**. Windows ne peut donc pas confirmer qui l'a faite, et il faut vous attendre à un avertissement :

- votre navigateur peut mettre en garde au moment du téléchargement ;
- à l'ouverture, Windows peut afficher « Windows a protégé votre ordinateur », avec un éditeur inconnu. Le lancement passe alors par « Informations complémentaires », puis « Exécuter quand même » ;
- sur certains PC, une protection de Windows ou de votre antivirus peut bloquer le programme sans proposer de passer outre.

Ne passez outre que si le fichier vient de cette page. Vous pouvez comparer son empreinte avec celle ci-dessus (dans PowerShell : `Get-FileHash .\Telecommande4_Installateur_4.0.0.exe`).

## Licence

Vous ne pouvez pas rediffuser le programme ni l'installateur. Pour le partager, donnez l'adresse de cette page :

https://github.com/91laurent/telecommande-4

- [Licence](LICENSE)
- [Mentions des composants écrits par d'autres](MENTIONS.txt)
