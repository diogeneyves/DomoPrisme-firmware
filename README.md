# Écran énergie : installation et mode d'emploi

> **Un écran dédié pour votre énergie solaire, sans serveur ni abonnement**
>
> Écran tactile de 7 pouces qui affiche en direct la production solaire, le réseau (via le port P1), les batteries et le compteur avec tarif Jour/Nuit. Il fonctionne seul : tout est lu en local, sans cloud. Il garde l'historique sur carte micro-SD et dispose d'une page web et d'alarmes.
>
> **Pour qui ?** Pour ceux qui veulent un affichage dédié, sans installer ni faire tourner de serveur. Si vous utilisez déjà Home Assistant, des projets comme [SmartPhoton](https://smartphoton.ch) offrent une supervision très complète d'onduleurs Voltronic et de batteries Pylontech ou JK BMS.
>
> **À savoir :** projet pour bricoleurs. Le port P1 doit être activé chez votre gestionnaire de réseau, et un module ou un adaptateur est nécessaire pour l'onduleur et les batteries.
>
> 🖥️ **Essayez l'interface sans le matériel** : [télécharger le simulateur (Mac et Windows)](https://github.com/diogeneyves/DomoPrisme-simulateur)

Cet écran tactile de 7 pouces affiche en direct ce que produit et consomme la maison : production solaire, consommation, réseau (prélevé ou injecté), batteries, compteur avec tarif jour / nuit, historique sur carte micro-SD et alarmes. Il fonctionne seul : pas de serveur, pas de cloud.

![Accueil](ecrans/accueil.png)

**Sommaire**
- **Installation** : matériel, première mise en route, brancher les équipements (modules ESP-NOW ou convertisseurs Elfin EW10A), mises à jour, dépannage.
- **Utilisation** : les pages de l'écran, historiques, alarmes, carte SD, page web, mises à jour, dépannage.

> Les passages marqués **(pas encore testé sur le matériel)** ont été essayés seulement dans le simulateur sur ordinateur, pas encore sur la vraie carte.

---

# Installation

**Légende**
- ✅ **Validé** : essayé sur le vrai matériel.
- ⚠️ **À confirmer** : donné par une notice ou l'usage habituel, pas encore mesuré. Vérifiez avant de brancher.
- *Non essayé* : écrit, mais jamais branché sur le vrai appareil.

## I.1. Le matériel

**Indispensable**
- L'écran : carte **Waveshare ESP32-S3-Touch-LCD-7** (7 pouces, tactile), livrée déjà programmée.
- Une alimentation USB-C 5 V.
- Un Wi-Fi (la box) avec accès internet : il donne l'heure exacte et permet les mises à jour.
- Un compteur électrique avec **port P1** et son **câble P1**, relié à un module **HomeWizard Wi-Fi P1** sur le même Wi-Fi.

**Recommandé**
- Une **carte micro-SD** (FAT32, 32 Go maximum, gamme *Endurance* de préférence) : sans elle, pas d'historique ni d'alarmes enregistrées. Insérez-la avant d'allumer.

**Facultatif : un équipement à lire (batteries, onduleurs)** : pour chacun, **une** des deux voies :
- **A. Un module ESP32** (ESP32-WROVER-E + convertisseur RS232 ou RS485) qui envoie ses mesures à l'écran par radio (ESP-NOW) ;
- **B. Un convertisseur Elfin EW10A** (RS232 vers Wi-Fi), qui envoie ses mesures à l'écran par le Wi-Fi (pas pour le Kaco, voir § I.3).

Un équipement = une seule source (voir § I.5).

## I.2. Première mise en route

1. **Brancher** l'écran en USB-C : il s'allume seul.
2. **Choisir le Wi-Fi** : au bout de 15 secondes sans réseau connu, la page **Wi-Fi** s'ouvre. Touchez votre réseau, tapez le mot de passe (l'œil montre ou cache le texte), touchez **Se connecter**, puis **Fermer**.

   ![Liste des réseaux Wi-Fi](ecrans/wifi.png)

   *Secours* : **Configurer avec le téléphone**. L'écran crée un Wi-Fi nommé **Ecran-Setup** ; avec un téléphone, connectez-vous dessus puis ouvrez **192.168.4.1** dans le navigateur et choisissez votre Wi-Fi.
3. **L'heure** : elle arrive toute seule par internet. Tant qu'elle manque, l'écran n'enregistre pas l'historique.
4. **Le compteur P1** : l'écran le trouve tout seul s'il est sur le même Wi-Fi. La page **Compteur** se remplit. Sinon : **Réglages 1 → Compteur P1 → Modifier**, et tapez son adresse à la main.
5. **Le relevé de facture** (facultatif) : page **Compteur → Nouveau relevé**, tapez la date et les 4 index de votre dernière facture pour obtenir les Delta Jour / Nuit.

## I.3. Brancher un équipement

Pour chaque équipement, choisissez la voie A (module ESP-NOW) ou B (Elfin EW10A). **Toujours un convertisseur de niveau** : jamais de RS232 ou de RS485 branché directement sur un ESP32. Coupez l'alimentation de l'équipement quand la notice le demande.

### I.3.1 Batteries Pylontech (3 × US5000) — prise **Console**

**Câblage validé avec l'EW10A** (vu côté Elfin) :

| Broche RJ45 « Console » | Vers l'EW10A |
|---|---|
| **3** | **RX** de l'Elfin |
| **6** | **TX** de l'Elfin |
| **8** | GND |

Broches 4 et 5 (réveil, 5 à 12 V) : **ne pas brancher**.

**Voie module ESP32 + MAX3232** (pas encore câblée) : sens des broches **à vérifier au multimètre avant branchement**.

- Se branche sur la batterie **maîtresse**. La prise Console est libre : ce n'est ni la prise B/RS485 (liaison avec l'onduleur WKS), ni les Link Port entre batteries.
- Vitesse : **115200 bauds**, 8N1.
- **Voie B (Elfin EW10A)** : ✅ **validée sur le matériel le 10 décembre.**
- **Voie A (module ESP32 + MAX3232)** : *non essayée* sur la vraie batterie.

### I.3.2 Onduleur WKS — prise **COM**, **pas** la prise BMS

La prise **COM** (RS232, n° 14 du manuel) est la bonne. La prise **BMS** est déjà occupée par la liaison avec les batteries : n'y touchez pas.

**Câblage validé avec l'EW10A** (vu côté Elfin) :

| Broche RJ45 « COM » | Vers l'EW10A |
|---|---|
| **1** | **TX** de l'Elfin |
| **2** | **RX** de l'Elfin |
| **8** | GND |

**Voie module ESP32 + MAX3232** (pas encore câblée) : sens des broches **à vérifier au multimètre avant branchement**.

- Le manuel du WKS ne donne **ni le brochage de la prise COM, ni la vitesse**. Le brochage ci-dessus vient de l'essai sur le matériel ; **2400 bauds**, 8N1, est validé sur le matériel le 10 décembre (données WKS valides reçues par l'EW10A, CRC vérifié).
- L'écran n'envoie que deux questions de **lecture** (`QPIGS` et `QMOD`) : jamais de commande de réglage.
- **Voie B (Elfin EW10A)** : ✅ **validée sur le matériel le 10 décembre.**
- **Voie A (module ESP32 + MAX3232)** : *non essayée* sur le vrai onduleur.

### I.3.3 Onduleur solaire Kaco Powador 3500xi — **RS485**

- Sur l'onduleur, dans le menu, choisir l'interface **RS485** (sinon il parle en RS232) et l'adresse **1** (notice p. 8).
- Brancher les bornes **A / B** de la carte de commande, au dos de la porte : A sur A, B sur B (notice p. 27). Si rien n'arrive, inversez A et B.
- Mettre la résistance de fin de ligne de **330 Ω** entre A et B (fournie avec l'onduleur, notice p. 27).
- Vitesse : 9600 bauds. Le Kaco ne parle que lorsqu'on l'interroge ; il est éteint la nuit, ce qui est normal.
- **Voie A uniquement** (module ESP32 + MAX3485) : *non essayée* sur le vrai onduleur. ⚠️ Les broches A/B et la vitesse sont donnés par la notice, pas mesurés.
- La voie B n'existe **pas encore** pour le Kaco : la page Elfin de l'écran ne propose que Pylontech et WKS.

### I.3.4 Le module ESP32 (voie A)

- Alimentation : câble USB 5 V.
- Liaison avec l'appareil : **GPIO26 = RX**, **GPIO25 = TX**, plus la masse. **Jamais GPIO16 ni GPIO17** (reliés à la mémoire du WROVER).
- Convertisseur alimenté en 3,3 V : MAX3232 (RS232) ou MAX3485 (RS485, broches DE et RE reliées ensemble sur GPIO4).
- Le module est fourni déjà programmé. Il trouve l'écran tout seul : **rien à appairer, pas de Wi-Fi à régler**. Il apparaît dans **Réglages 1 → Modules ESP-NOW**.

## I.4. Voie B : le convertisseur Elfin EW10A

### I.4.1 Régler l'EW10A (avant de le brancher sur l'équipement)

Avec l'outil de configuration de l'EW10A, branché sur votre Wi-Fi :

| Réglage | Valeur |
|---|---|
| Liaison série | **RS232** |
| Vitesse | **115200 bauds** pour la Pylontech ; **2400 bauds** pour le WKS |
| Format | **8 bits, pas de parité, 1 bit d'arrêt (8N1)** |
| Mode réseau | **TCP Server** |
| Port | **8899** (ou un autre : le même sur l'écran) |
| Adresse IP | **fixe**, ou **réservation DHCP** dans la box |

- L'EW10A n'accepte **qu'un seul client à la fois** : ne le lisez pas en même temps avec un autre outil.
- Sans IP fixe, l'écran ne le retrouve plus après un changement d'adresse.
- Un EW10A par équipement.
- Câblage : voir les tableaux du § I.3.

### I.4.2 Le déclarer sur l'écran

**Réglages → Elfin** → ligne libre → **Modifier**.

![Réglages Elfin](ecrans/reglages_elfin.png)

![Saisie d'un Elfin](ecrans/reglages_elfin_saisie.png)

1. Tapez l'**adresse IP** (4 cases ; la touche **.** passe à la case suivante) et le **port**.
2. Choisissez l'**équipement** : **Pylontech** ou **WKS**.
3. Touchez **Enregistrer** : la connexion s'ouvre aussitôt.

Refus avec un message : adresse 0.0.0.0, port hors de 1 à 65535, ou équipement déjà pris par un autre Elfin.

### I.4.3 Ce que vous devez voir

- La ligne passe de **Hors ligne** à **Connecté – sans données**, puis à **Données valides** (quelques secondes).
- La page **Batteries** (ou **Onduleur › WKS**) affiche « **Source : Elfin N** ».

  ![Batteries, source Elfin](ecrans/batteries_source_elfin.png)

- **Réglages 1** indique « ignoré : Elfin N » pour le module ESP-NOW de cet équipement.
- Pour revenir au module ESP-NOW : remettre l'équipement sur **Aucun** dans la fenêtre Elfin.

## I.5. Règle d'or : un équipement = une source

Un équipement est lu **par un seul chemin à la fois**. Si un Elfin lui est attribué, le module ESP-NOW de cet équipement est **ignoré** (même s'il est allumé). On peut mélanger : par exemple la Pylontech par Elfin et le Kaco par module.

## I.6. Vérifier que tout marche

| Page | À voir |
|---|---|
| **Compteur** | index et puissances par phase, « dernière réception il y a 0 s » |
| **Batteries** | les 3 batteries, charge en %, source |
| **Onduleur** | Kaco (le jour) et WKS, « données valides » |
| **Accueil** | production, consommation, réseau, batteries |

Quand une valeur n'est pas reçue, l'écran écrit « — » : il n'invente jamais de chiffre.

## I.7. Mises à jour

Tout se passe dans **Réglages → Réglages 2** : **Vérifier**, puis **Installer** (jamais sans votre accord).

![Réglages 2](ecrans/reglages_2.png)

- Une petite pastille orange apparaît sur **Réglages** quand une nouvelle version existe.
- Pendant l'installation (environ 1 minute), l'écran s'éteint : **ne coupez pas le courant**. L'historique et les réglages sont conservés.
- Si le fichier est incomplet ou si la nouvelle version ne démarre pas, l'écran retrouve tout seul l'ancienne.
- Un **module ESP32** se met à jour à part : **Réglages 1 → Modules ESP-NOW → Maintenance**.
- Détails : § U.7.

## I.8. Dépannage par symptôme

| Symptôme | Cause probable | Que faire |
|---|---|---|
| Un module ou un Elfin est **« hors ligne »** | Plus de message depuis 15 s : appareil éteint, hors Wi-Fi, mauvaise IP ou mauvais port | Vérifier l'alimentation ; pour un Elfin, l'IP et le port dans Réglages → Elfin ; pour un module, patienter une minute puis le débrancher / rebrancher |
| **« Connecté – sans données »** | La liaison est établie, mais l'équipement ne répond pas | Câble TX/RX (essayer de les croiser), GND, **vitesse** (115200 Pylontech / 2400 WKS), 8N1 ; pour le Kaco, attendre le jour et vérifier A/B |
| Elfin **« Hors ligne »** alors que le voyant est allumé | Un autre outil est connecté à l'EW10A (un seul client) ; ou son IP a changé | Fermer l'autre outil ; fixer l'IP (réservation DHCP) |
| Un équipement lu **deux fois** / valeurs qui sautent | Elfin et module ESP-NOW attribués au même équipement | Voir § I.5 : le module est ignoré dès qu'un Elfin est attribué ; vérifier la ligne « ignoré » |
| Compteur P1 **« hors ligne »** | L'écran ne joint pas le HomeWizard P1 | P1 allumé et sur le même Wi-Fi ; adresse manuelle dans Réglages 1 → Compteur P1 |
| **Wi-Fi « non connecté »** | Réseau introuvable ou mot de passe changé | Réglages 1 → Wi-Fi → Modifier ; en dernier recours « Configurer avec le téléphone » |
| **« En attente de l'heure internet »** | Pas encore d'heure exacte | Vérifier le Wi-Fi et l'accès internet |
| **Carte SD absente / pleine** | Pas de carte FAT32, ou moins de 1 Mo libre | Éteindre, insérer une carte FAT32 (32 Go max), rallumer ; effacer les vieilles années si pleine |
| **Installation refusée** (bouton grisé) | Alarme non acquittée, Wi-Fi coupé, P1 hors ligne… | Lire la raison en rouge, la régler, réessayer |
| Écran noir pendant une mise à jour | Normal | Attendre 2 minutes sans couper le courant |

---

# Utilisation

## U.1. Premier démarrage : choisir le Wi-Fi

1. Branchez l'écran (câble USB-C, prise d'alimentation). Il s'allume tout seul.
2. Il essaie de se connecter au Wi-Fi déjà enregistré pendant 15 secondes. S'il n'y arrive pas, la page **Wi-Fi** s'ouvre toute seule. (On peut aussi l'ouvrir plus tard : **Réglages 1 → Wi-Fi → Modifier**.)
3. Touchez le nom de votre réseau dans la liste (plus il y a de barres, plus le signal est bon ; le cadenas veut dire « mot de passe demandé »).

![Liste des réseaux Wi-Fi](ecrans/wifi.png)

4. Tapez le mot de passe sur le clavier de l'écran. Le bouton en forme d'**œil** (à droite du champ) montre ou cache ce que vous tapez. **Maj** met une majuscule, **123** donne les chiffres. Touchez **Se connecter**.

![Mot de passe du Wi-Fi](ecrans/wifi_mot_de_passe.png)

5. Quand l'écran est connecté, le nom du réseau apparaît en vert en haut à droite. Touchez **Fermer**.

**Secours : « Configurer avec le téléphone ».** Si l'écran ne trouve pas votre réseau, touchez ce bouton. L'écran crée alors son propre Wi-Fi, nommé **Ecran-Setup**. Avec votre téléphone, connectez-vous à ce réseau, puis ouvrez dans le navigateur l'adresse **192.168.4.1**. Choisissez votre Wi-Fi et tapez son mot de passe. Sur certains téléphones Samsung, la page ne s'ouvre pas dans Chrome : utilisez **Samsung Internet**.

## U.2. Les 8 pages

On change de page en touchant les noms en haut de l'écran. Un bandeau rouge peut s'afficher tout en haut et **décale alors toute la page vers le bas** : voir § U.4.

| Page | Ce qu'elle montre | Ce qu'on peut toucher |
|---|---|---|
| **Accueil** | Production solaire, consommation de la maison, réseau (prélevé ou injecté), batteries, la carte **Tarif en cours** (JOUR en jaune ou NUIT en violet, lu sur le compteur ; grise si le compteur est hors ligne), et un graphique de la journée. | Les boutons Jour / Mois / Année et les flèches ‹ › pour changer de période. |
| **Flux** | Le trajet de l'électricité : du côté du réseau et du côté de l'onduleur WKS. | Rien (affichage seul). |
| **Onduleur** | En haut, un sélecteur **Kaco \| WKS**. **Kaco** : l'onduleur solaire (puissance, tensions, courants, température, énergie du jour). **WKS** : l'onduleur hybride (d'où vient son énergie : soleil, batterie ou réseau ; sortie, charge). L'écran retient votre dernier choix tant qu'il reste allumé ; au démarrage, c'est Kaco. | Les boutons **Kaco** / **WKS**. |
| **Batteries** | Les 3 batteries : charge en %, énergie restante, temps estimé avant d'être vides, et ce qui est entré / sorti des batteries aujourd'hui avec le rendement (déchargé ÷ chargé). En dessous, le même bilan sur les 7 derniers jours (le plus parlant pour décider de couper les batteries en hiver ; « — » si la carte SD manque ou s'il y a trop peu de données). Le bouton **Détail cellules** de chaque batterie ouvre les 15 cellules. | Bouton **Détail cellules** (puis **Retour**). |
| **Compteur** | Le compteur électrique (HomeWizard P1) : index jour et nuit, puissance par phase, tarif. En haut à gauche : deux grands champs **Delta Jour** et **Delta Nuit** depuis votre dernier relevé de facture, (celui du tarif en cours est entouré, et une pastille JOUR · T1 / NUIT · T2 est affichée dans « Registres du compteur »), et en dessous les 4 index de ce relevé (prélevé et injecté, Jour T1 et Nuit T2, avec leur date). Delta = (prélevé − prélevé du relevé) − (injecté − injecté du relevé), calculé séparément pour le Jour et pour la Nuit (ne jamais additionner les deux). **Positif** (« à facturer ») : vous avez prélevé plus qu'injecté. **Négatif** (« surplus perdu », en rouge) : vous avez injecté plus que prélevé ; en compensation, cet excédent est perdu : l'écran indique combien « consommer encore » pour l'équilibre. « — » : pas de relevé, index injectés pas encore saisis, compteur hors ligne, ou « index relevé incohérent » (un index du relevé est plus grand que celui du compteur : faute de frappe ?). | **Nouveau relevé** : tapez la date et les 4 index de votre dernière facture (début de période) : prélevé Jour, prélevé Nuit, injecté Jour, injecté Nuit. Le relevé actuel est proposé. |
| **Chauffage** | L'état du gestionnaire de surplus (les 3 chauffages électriques). | Rien. |
| **Historiques** | Les courbes du passé, les alarmes et les données brutes (voir § U.3 et § U.4). | Beaucoup de choses. |
| **Réglages** | Quatre pages, au choix avec les boutons **Réglages 1** / **Réglages 2** / **Elfin** / **Statistiques** en haut. **Réglages 1** : Wi-Fi, compteur P1, saison hiver, SOC minimum, carte SD, écran la nuit, fond d'écran, modules. **Réglages 2** : mise à jour. **Elfin** : convertisseurs Wi-Fi vers série (§ U.7 bis). **Statistiques** : mémoire et démarrage de l'écran. Une petite pastille orange signale qu'une nouvelle version est disponible (§ U.7). | Les boutons à droite de chaque ligne. |

![Accueil](ecrans/accueil.png)

Le fond d'écran suit le vrai soleil : bleu le jour, orangé au crépuscule, étoilé la nuit.

Quand une valeur n'est pas reçue, l'écran écrit « — » : il n'invente jamais de chiffre.

## U.3. La page Historiques

L'écran enregistre toutes les valeurs toutes les 15 minutes sur une carte micro-SD (voir § U.5).

![Page Historiques](ecrans/historiques.png)

1. **Choisir le module** (barre du haut) : Compteur P1, Kaco, WKS, Batteries, Chauffage ou Calculs (les valeurs calculées, comme la consommation de la maison). Pour Batteries, on peut choisir le total ou une batterie.
2. **Cocher les valeurs** à afficher dans la liste de droite. La case prend la couleur de la courbe. **Deux échelles au maximum** (une à gauche, une à droite) : quand deux sont déjà utilisées, les autres cases se grisent. Vos cases cochées sont retenues.
3. **Jour / Mois / Année** et les flèches **‹ ›** : on avance ou recule dans le temps. On ne peut pas aller dans le futur.
4. **Toucher le graphique** : une ligne verticale apparaît avec la date, l'heure et les valeurs à cet endroit. En Mois et Année, les énergies sont dessinées en barres. Les deux valeurs **Delta Jour / Delta Nuit depuis le relevé** (module Compteur P1) sont enregistrées aussi : la courbe peut passer sous zéro (ligne à 0 marquée) et repart de 0 à chaque nouveau relevé.
5. Si la carte SD manque, un message remplace le graphique.

**Données brutes** (troisième sous-onglet) : en haut, les dernières valeurs reçues avec l'heure de réception et l'état du module ; en dessous, les 50 dernières réceptions. Le bouton **Pause** fige la liste pour pouvoir la lire.

![Données brutes](ecrans/historiques_brutes.png)

## U.4. Les alarmes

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
8. **Journal** : chaque alarme et chaque acquittement sont écrits sur la carte SD (un fichier CSV). On le télécharge depuis la page web (§ U.6). *(pas encore testé sur le matériel)*

## U.5. La carte micro-SD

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

## U.6. La page web : télécharger et effacer depuis l'ordinateur ou le téléphone

Quand l'écran est connecté au Wi-Fi, ouvrez dans un navigateur (sur un appareil connecté au même Wi-Fi) l'adresse :

**http://ecran-energie.local**

(Si le nom n'est pas reconnu, utilisez l'adresse IP de l'écran, affichée dans la liste des appareils de votre box.)

- On y voit l'état de la carte et la place libre, puis on choisit **l'année → le mois → le jour**.
- **Télécharger** : un jour, un mois entier (les fichiers des jours sont regroupés en un seul), ou le résumé d'une année ; ainsi que le journal des alarmes. Chaque module a son fichier.
- Les fichiers sont des **CSV prêts pour Excel ou Numbers en français** : séparateur « ; » et **virgule** décimale. Il suffit de double-cliquer dessus.
- **Effacer** : le bouton « Effacer… » permet d'effacer avant une date, tout l'historique ou le journal des alarmes. Il faut **taper le mot EFFACER** pour confirmer.
- Cette page ne marche que si le Wi-Fi est connecté, et se coupe quand le portail « Ecran-Setup » est ouvert. *(pas encore testé sur le matériel)*

## U.7. Mises à jour, saison hiver, coupure de réseau

**Réglages · Statistiques** : page de lecture seule (rien à toucher), mise à jour toutes les 2 secondes ; elle repart de zéro à chaque redémarrage.

![Statistiques](ecrans/reglages_statistiques.png)

- **RAM interne libre** : mémoire rapide disponible maintenant.
- **RAM interne libre minimum depuis le démarrage** : le point le plus bas atteint ; s'il baisse sans cesse, il y a une fuite.
- **Plus gros bloc libre** : la plus grande zone d'un seul tenant ; s'il est très inférieur à la RAM libre, la mémoire est fragmentée.
- **PSRAM libre** : mémoire externe disponible (images, historiques).
- **Durée de fonctionnement** : temps écoulé depuis le dernier démarrage.
- **Dernier redémarrage** : cause du dernier démarrage (mise sous tension, logiciel ou mise à jour, chien de garde, plantage…).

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

## U.7 bis. Les convertisseurs Elfin (Réglages · Elfin)

Un **Elfin EW10A** relie un équipement à port série (RS232) au Wi-Fi. Pour l'instant, la **batterie Pylontech** et l'**onduleur WKS** peuvent être lus ainsi, à la place de leur module ESP-NOW. Les deux peuvent tourner en même temps (un Elfin chacun) ; le Kaco reste en ESP-NOW (RS485). Les pages **Batteries** et **Onduleur › WKS** affichent alors « Source : Elfin N ».

![Réglages Elfin](ecrans/reglages_elfin.png)

- 4 lignes **Elfin 1** à **Elfin 4**. Chaque ligne montre l'adresse IP, le port, l'équipement et l'état en direct (mis à jour chaque seconde) : *Non utilisé*, *Hors ligne*, *Connecté – sans données* ou *Données valides*.
- **Modifier** ouvre une petite fenêtre : 4 cases pour l'IP, une case pour le port (8899 proposé), le choix **Aucun | Pylontech | WKS** et un clavier. La touche **.** passe à la case suivante. **Enregistrer** applique tout de suite : la connexion se ferme ou se rouvre aussitôt, et un équipement passé à **Aucun** revient au module ESP-NOW.
- Refusé avec un message : adresse 0.0.0.0, port hors de 1 à 65535, ou équipement déjà pris par un autre Elfin (un Elfin par équipement).
- Quand un Elfin est attribué, **Réglages 1** indique « ignoré : Elfin N » pour le module ESP-NOW correspondant. La source n'est pas modifiable depuis les pages Batteries et Onduleur (lecture seule).

**Régler l'EW10A** : tout est expliqué dans la partie « Installation » (§ I.4) (mode TCP Server, port, vitesse **115200 bauds pour la Pylontech, 2400 bauds pour le WKS**, 8N1, IP fixe, un seul client à la fois). Pylontech et WKS par Elfin sont **validés sur le matériel le 10 décembre**.

## U.8. Petit dépannage

| Ce que vous voyez | Ce que ça veut dire | Que faire |
|---|---|---|
| **« hors ligne »** (un module) | L'écran ne reçoit plus aucun message de ce module depuis 15 secondes. | Vérifiez que le module est alimenté (petite lumière / écran du module). Patientez : il se retrouve tout seul. |
| **« connecté – sans données »** | Le module est allumé et parle à l'écran, mais son appareil (onduleur, batterie…) ne répond pas. Normal la nuit pour le Kaco. | Vérifiez le câble entre le module et l'appareil ; pour le Kaco, attendez le lever du soleil. |
| **« Carte SD absente »** | L'écran ne trouve pas de carte. | Éteignez, insérez une carte FAT32 (32 Go max), rallumez. Il réessaie aussi toutes les 5 minutes. |
| **« Carte SD pleine »** | Moins de 1 Mo libre. | Effacer les vieilles années (§ U.5) ou changer de carte. |
| **« En attente de l'heure internet »** | L'écran n'a pas encore l'heure exacte, il n'enregistre pas. | Vérifiez que le Wi-Fi est connecté (Réglages 1 → Wi-Fi). |
| **Wi-Fi « non connecté »** | Le réseau est introuvable ou le mot de passe a changé. | Réglages 1 → Wi-Fi → Modifier ; en dernier recours « Configurer avec le téléphone ». |
| **Un module est introuvable** (n'apparaît jamais) | Le module n'a pas trouvé l'écran. | Il cherche tout seul, sans réglage : patientez une minute. Sinon, débranchez puis rebranchez le module. Les modules n'ont pas besoin d'être « appairés ». |
| **Compteur P1 « hors ligne »** | L'écran ne joint pas le compteur HomeWizard. | Vérifiez que le P1 est allumé et sur le même Wi-Fi. Réglages 1 → Compteur P1 permet de mettre son adresse à la main. |
| **Installation refusée** (bouton Installer grisé) | Une condition manque : alarme non acquittée, Wi-Fi coupé, P1 hors ligne… | Lisez la raison en rouge dans la fenêtre, réglez-la, puis réessayez (§ U.7). |
| **Écran noir pendant une mise à jour** | Normal : l'écran est éteint pendant le téléchargement. | Attendez 2 minutes sans couper le courant ; il se rallume seul. Sinon, débranchez puis rebranchez. |
