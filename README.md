# Mode d'emploi de l'écran énergie

Cet écran affiche en direct ce que produit et consomme la maison. Il n'y a rien à programmer : on le branche, on choisit le Wi-Fi, et on touche l'écran avec le doigt.

> Les passages marqués **(pas encore testé sur le matériel)** ont été essayés seulement dans le simulateur sur ordinateur, pas encore sur la vraie carte.

## 1. Premier démarrage : choisir le Wi-Fi

1. Branchez l'écran (câble USB-C, prise d'alimentation). Il s'allume tout seul.
2. Il essaie de se connecter au Wi-Fi déjà enregistré pendant 15 secondes. S'il n'y arrive pas, la page **Wi-Fi** s'ouvre toute seule. (On peut aussi l'ouvrir plus tard : **Réglages 1 → Wi-Fi → Modifier**.)
3. Touchez le nom de votre réseau dans la liste (plus il y a de barres, plus le signal est bon ; le cadenas veut dire « mot de passe demandé »).

![Liste des réseaux Wi-Fi](ecrans/wifi.png)

4. Tapez le mot de passe sur le clavier de l'écran. Le bouton en forme d'**œil** (à droite du champ) montre ou cache ce que vous tapez. **Maj** met une majuscule, **123** donne les chiffres. Touchez **Se connecter**.

![Mot de passe du Wi-Fi](ecrans/wifi_mot_de_passe.png)

5. Quand l'écran est connecté, le nom du réseau apparaît en vert en haut à droite. Touchez **Fermer**.

**Secours : « Configurer avec le téléphone ».** Si l'écran ne trouve pas votre réseau, touchez ce bouton. L'écran crée alors son propre Wi-Fi, nommé **Ecran-Setup**. Avec votre téléphone, connectez-vous à ce réseau, puis ouvrez dans le navigateur l'adresse **192.168.4.1**. Choisissez votre Wi-Fi et tapez son mot de passe. Sur certains téléphones Samsung, la page ne s'ouvre pas dans Chrome : utilisez **Samsung Internet**.

## 2. Les 9 pages

On change de page en touchant les noms en haut de l'écran. Un bandeau rouge peut s'afficher tout en haut et **décale alors toute la page vers le bas** : voir §4.

| Page | Ce qu'elle montre | Ce qu'on peut toucher |
|---|---|---|
| **Accueil** | Production solaire, consommation de la maison, réseau (prélevé ou injecté), batteries, et un graphique de la journée. | Les boutons Jour / Mois / Année et les flèches ‹ › pour changer de période. |
| **Flux** | Le trajet de l'électricité : du côté du réseau et du côté de l'onduleur WKS. | Rien (affichage seul). |
| **Kaco** | L'onduleur solaire : puissance, tensions, courants, température, énergie du jour. | Rien. |
| **WKS** | L'onduleur hybride : d'où vient son énergie (soleil, batterie ou réseau), sortie, charge. | Rien. |
| **Batteries** | Les 3 batteries : charge en %, énergie restante, temps estimé avant d'être vides, et ce qui est entré / sorti des batteries aujourd'hui avec le rendement (déchargé ÷ chargé). En dessous, le même bilan sur les 7 derniers jours (le plus parlant pour décider de couper les batteries en hiver ; « — » si la carte SD manque ou s'il y a trop peu de données). | Rien. |
| **Compteur** | Le compteur électrique (HomeWizard P1) : index jour et nuit, puissance par phase, tarif. | Rien. |
| **Chauffage** | L'état du gestionnaire de surplus (les 3 chauffages électriques). | Rien. |
| **Historiques** | Les courbes du passé, les alarmes et les données brutes (voir §3 et §4). | Beaucoup de choses. |
| **Réglages** | Deux pages, au choix avec les boutons **Réglages 1** / **Réglages 2** en haut. **Réglages 1** : Wi-Fi, compteur P1, saison hiver, SOC minimum, carte SD, écran la nuit, fond d'écran, modules. **Réglages 2** : mise à jour. Une petite pastille orange signale qu'une nouvelle version est disponible (§7). | Les boutons à droite de chaque ligne. |

![Accueil](ecrans/accueil.png)

Le fond d'écran suit le vrai soleil : bleu le jour, orangé au crépuscule, étoilé la nuit.

Quand une valeur n'est pas reçue, l'écran écrit « — » : il n'invente jamais de chiffre.

## 3. La page Historiques

L'écran enregistre toutes les valeurs toutes les 15 minutes sur une carte micro-SD (voir §5).

![Page Historiques](ecrans/historiques.png)

1. **Choisir le module** (barre du haut) : Compteur P1, Kaco, WKS, Batteries, Chauffage ou Calculs (les valeurs calculées, comme la consommation de la maison). Pour Batteries, on peut choisir le total ou une batterie.
2. **Cocher les valeurs** à afficher dans la liste de droite. La case prend la couleur de la courbe. **Deux échelles au maximum** (une à gauche, une à droite) : quand deux sont déjà utilisées, les autres cases se grisent. Vos cases cochées sont retenues.
3. **Jour / Mois / Année** et les flèches **‹ ›** : on avance ou recule dans le temps. On ne peut pas aller dans le futur.
4. **Toucher le graphique** : une ligne verticale apparaît avec la date, l'heure et les valeurs à cet endroit. En Mois et Année, les énergies sont dessinées en barres.
5. Si la carte SD manque, un message remplace le graphique.

**Données brutes** (troisième sous-onglet) : en haut, les dernières valeurs reçues avec l'heure de réception et l'état du module ; en dessous, les 50 dernières réceptions. Le bouton **Pause** fige la liste pour pouvoir la lire.

![Données brutes](ecrans/historiques_brutes.png)

## 4. Les alarmes

Une alarme prévient quand une valeur sort des limites que vous avez choisies (par exemple une batterie trop chaude).

![Alarmes du module](ecrans/historiques_alarmes.png)

1. Allez dans **Historiques**, choisissez le module, puis le sous-onglet **Alarmes**.
2. Mettez l'interrupteur **« Alarmes du module »** sur marche. Au départ, tout est désactivé.
3. Pour chaque valeur : activez son interrupteur, puis touchez **Min** et/ou **Max** et tapez la limite au clavier. Une case vide (« — ») veut dire « pas de limite ». Le compteur de droite compte les alarmes ; **RAZ** le remet à zéro.
4. La ligne **« Module hors ligne »** prévient quand un module ne répond plus.
5. Une alarme se déclenche quand la valeur reste hors limites **pendant 30 secondes**. Elle se termine quand la valeur revient un peu en dedans des limites (2 % de marge). Rien ne sonne pendant la minute qui suit le démarrage, le temps que les données arrivent. En saison hiver, WKS et Batteries n'ont pas d'alarme.
6. Quand une alarme se déclenche, un **bandeau rouge** s'affiche tout en haut de toutes les pages (nombre d'alarmes, module, valeur, heure) et **pousse la page vers le bas** : tout reste visible, mais un peu plus serré. **Touchez le bandeau** : la page Alarmes du module concerné s'ouvre.

![Bandeau rouge d'alarme](ecrans/reglages_2_pastille_alarme.png)

7. Touchez **Acquitter** (dans la page Alarmes du module) pour dire « j'ai vu » : le bandeau disparaît. (Si vous redémarrez l'écran, les alarmes non acquittées sont oubliées ; les compteurs restent.)
8. **Journal** : chaque alarme et chaque acquittement sont écrits sur la carte SD (`/alarmes/journal.csv`). On le télécharge depuis la page web (§6). *(pas encore testé sur le matériel)*

## 5. La carte micro-SD

- Format **FAT32**, **32 Go au maximum**. Choisissez de préférence une carte de gamme **Endurance** (faite pour écrire en continu).
- Place utilisée : environ **37 Mo par an**. Une petite carte suffit donc pour de très nombreuses années.
- L'enregistrement ne commence que quand l'écran connaît l'heure exacte (reçue par internet).
- Dans **Réglages 1**, la ligne **Carte SD** indique l’état (« Enregistre », « Absente », « Pleine », « Attente heure ») et la place utilisée / libre. Le bouton **Gérer** ouvre la fenêtre d'effacement :

![Effacer l'historique](ecrans/reglages_historique.png)

  - **Effacer avant cette date** : réglez jour, mois et année avec les rouleaux, puis touchez le bouton. Tout ce qui est plus ancien disparaît.
  - **Tout effacer** : supprime tout l'historique.
  - **Effacer le journal des alarmes** : supprime le journal (il s'efface à part).
  - Une fenêtre vous demande toujours de **confirmer** : l'effacement est définitif.
- Tout ce qui touche à la carte SD réelle (écriture, effacement) n'est **pas encore testé sur le matériel**.

## 6. La page web : télécharger et effacer depuis l'ordinateur ou le téléphone

Quand l'écran est connecté au Wi-Fi, ouvrez dans un navigateur (sur un appareil connecté au même Wi-Fi) l'adresse :

**http://ecran-energie.local**

(Si le nom n'est pas reconnu, utilisez l'adresse IP de l'écran, écrite dans le moniteur série.)

- On y voit l'état de la carte et la place libre, puis on choisit **l'année → le mois → le jour**.
- **Télécharger** : un jour, un mois entier (les fichiers des jours sont regroupés en un seul), ou le résumé d'une année ; ainsi que le journal des alarmes. Chaque module a son fichier.
- Les fichiers sont des **CSV prêts pour Excel ou Numbers en français** : séparateur « ; » et **virgule** décimale. Il suffit de double-cliquer dessus.
- **Effacer** : le bouton « Effacer… » permet d'effacer avant une date, tout l'historique ou le journal des alarmes. Il faut **taper le mot EFFACER** pour confirmer.
- Cette page ne marche que si le Wi-Fi est connecté, et se coupe quand le portail « Ecran-Setup » est ouvert. *(pas encore testé sur le matériel)*

## 7. Mises à jour, saison hiver, coupure de réseau

**Mise à jour de l'écran** : tout se passe dans **Réglages → Réglages 2**.

![Réglages 2](ecrans/reglages_2_pastille.png)

- Touchez **Vérifier** : l'écran interroge GitHub. S'il existe une nouvelle version, une **petite pastille orange** apparaît sur l'onglet **Réglages** (sur toutes les pages) et sur le bouton **Réglages 2**, et le bouton devient **Installer**. Il n'y a **jamais d'installation sans votre accord**.
- Touchez **Installer** : une fenêtre **« Mise à jour disponible »** montre la version installée, la nouvelle version et les notes (zone défilante). **Plus tard** la ferme sans rien changer ; **Installer** lance la mise à jour.
- **L'écran redémarre, affiche un avertissement 5 secondes, puis s'éteint complètement pendant le téléchargement (environ 1 minute)** : c'est voulu. Ne coupez pas le courant. Il se rallume tout seul avec le résultat. L'historique de la carte SD et les réglages sont conservés ; un petit trou dans les graphiques est normal ; les modules continuent seuls.
- **Retour à l'ancienne version** : si le fichier est incomplet ou non authentique, ou si la nouvelle version ne démarre pas correctement, l'écran garde ou retrouve tout seul l'ancienne version et l'écrit dans Réglages 2 (« Dernière installation échouée… », « Mise à jour annulée… »).
- **Installation refusée** (bouton grisé, raison en rouge dans la fenêtre) : alarme non acquittée ; Wi-Fi coupé ; autre opération en cours ; compteur **P1 hors ligne** (« mise à jour reportée » : le P1 s'éteint en cas de coupure du réseau électrique) ou pas encore trouvé au démarrage. Réglez la cause, puis réessayez.
- **Vérification automatique** : l'interrupteur **« Vérifier les mises à jour automatiquement »** (activé au départ) vérifie une fois au démarrage puis chaque nuit vers 3 h, sans rien afficher si Internet manque. Désactivez-le pour ne vérifier qu'avec le bouton. *(pas encore testé sur le matériel)*

**Mise à jour d'un module** (Kaco, WKS, Batteries) : dans **Réglages 1**, à droite de la liste « Modules ESP-NOW », touchez **Maintenance** à côté du module. Le module se connecte alors à votre Wi-Fi pendant 10 minutes pour recevoir la nouvelle version depuis l'ordinateur, puis redémarre tout seul. Si la connexion échoue, un message en clair l'explique. Le module Chauffage n'a pas encore ce bouton (« non disponible »).

**Saison hiver** : dans **Réglages 1**, ligne « Saison hiver », touchez **Activer** quand le WKS et les batteries sont arrêtés pour l'hiver. L'écran affiche « installation à l'arrêt » pour eux et ne déclenche plus leurs alarmes. Touchez **Désactiver** au printemps.

**Coupure de courant ou de réseau** :
- Les modules parlent à l'écran sans passer par la box (ESP-NOW) : si la box est éteinte, les modules et l'écran continuent à se parler.
- Le compteur P1 passe par le Wi-Fi : sans box, il apparaît « hors ligne ».
- Sans internet, l'écran n'a plus l'heure exacte : il n'enregistre plus l'historique tant qu'elle manque.
- Au retour du courant, tout redémarre et se reconnecte seul ; comptez environ une minute.

## 8. Petit dépannage

| Ce que vous voyez | Ce que ça veut dire | Que faire |
|---|---|---|
| **« hors ligne »** (un module) | L'écran ne reçoit plus aucun message de ce module depuis 15 secondes. | Vérifiez que le module est alimenté (petite lumière / écran du module). Patientez : il se retrouve tout seul. |
| **« connecté – sans données »** | Le module est allumé et parle à l'écran, mais son appareil (onduleur, batterie…) ne répond pas. Normal la nuit pour le Kaco. | Vérifiez le câble entre le module et l'appareil ; pour le Kaco, attendez le lever du soleil. |
| **« Carte SD absente »** | L'écran ne trouve pas de carte. | Éteignez, insérez une carte FAT32 (32 Go max), rallumez. Il réessaie aussi toutes les 5 minutes. |
| **« Carte SD pleine »** | Moins de 1 Mo libre. | Effacer les vieilles années (§5) ou changer de carte. |
| **« En attente de l'heure internet »** | L'écran n'a pas encore l'heure exacte, il n'enregistre pas. | Vérifiez que le Wi-Fi est connecté (Réglages 1 → Wi-Fi). |
| **Wi-Fi « non connecté »** | Le réseau est introuvable ou le mot de passe a changé. | Réglages 1 → Wi-Fi → Modifier ; en dernier recours « Configurer avec le téléphone ». |
| **Un module est introuvable** (n'apparaît jamais) | Le module n'a pas trouvé l'écran. | Il cherche tout seul, sans réglage : patientez une minute. Sinon, débranchez puis rebranchez le module. Les modules n'ont pas besoin d'être « appairés ». |
| **Compteur P1 « hors ligne »** | L'écran ne joint pas le compteur HomeWizard. | Vérifiez que le P1 est allumé et sur le même Wi-Fi. Réglages 1 → Compteur P1 permet de mettre son adresse à la main. |
| **Installation refusée** (bouton Installer grisé) | Une condition manque : alarme non acquittée, Wi-Fi coupé, P1 hors ligne… | Lisez la raison en rouge dans la fenêtre, réglez-la, puis réessayez (§7). |
| **Écran noir pendant une mise à jour** | Normal : l'écran est éteint pendant le téléchargement. | Attendez 2 minutes sans couper le courant ; il se rallume seul. Sinon, débranchez puis rebranchez. |
