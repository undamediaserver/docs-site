---
title: "Publicités en squeeze-back et bandeau d'actualités"
description: "Des coupures publicitaires où le programme se réduit dans un cadre et l'habillage d'un annonceur remplit l'écran, et un bandeau défilant en bas de l'image, sur les chaînes 24h/24 et en direct."
---

# Publicités en squeeze-back et bandeau défilant

Deux façons d'ajouter du contenu à l'écran sans interrompre le programme :

- **Les publicités en squeeze-back.** Pendant une coupure, le programme se
  réduit dans un cadre et l'habillage d'un annonceur (une image ou une vidéo)
  remplit le reste de l'écran. Après la dernière publicité, le programme
  reprend tout l'écran. Les spectateurs entendent le programme pendant toute
  la coupure.
- **Le bandeau défilant.** Une ligne de texte défile de droite à gauche dans
  une bande en bas de l'image, comme un bandeau d'actualités.

Les deux sont dessinés dans l'image de la chaîne : les spectateurs les voient
partout où va la chaîne, le lecteur web, les applications, les rediffusions
vers YouTube ou Facebook et les sorties TV.

## Sur quelles chaînes {#which-channels-can-have-them}

- **Les chaînes 24h/24** (voir [Chaînes 24h/24](/fr/guide/playout)) : l'onglet
  **Graphics** de la page de la chaîne (le logo, le bandeau et les
  publicités), et les boutons **Squeeze-back** et **Crawler** de sa carte « à l'antenne ».
- **Les chaînes en direct dont les entrées sont en mode Seamless** (voir
  [Entrées de chaîne](/fr/guide/channel-inputs)) : l'onglet **Graphics**
  de la page du flux (le bandeau et les publicités). Ils sont dessinés sur toutes les sources que
  la chaîne montre : l'encodeur en direct, un flux récupéré ou la playlist de
  secours.

Une chaîne en direct en mode **Direct** envoie l'image de son encodeur telle
quelle : elle ne peut avoir ni l'un ni l'autre. Passez d'abord ses entrées en
mode Seamless.

Le propriétaire de la chaîne (un client qui gère sa propre chaîne) et
l'équipe du serveur peuvent ajouter des publicités, lancer des coupures et
régler le bandeau.

## Les publicités {#ads}

Une publicité est un habillage de la taille de l'image, avec un cadre
transparent là où passe le programme :

- **Une image (PNG)**, jusqu'à 16 Mo.
- **Une vidéo (MOV)**, jusqu'à 4 Go. Exportez-la en **ProRes 4444** ou en
  **QuickTime Animation** : ces formats gardent la transparence. Si votre
  logiciel demande le type d'alpha, choisissez « straight » (non prémultiplié).
  Le son de la vidéo n'est jamais utilisé, et sa cadence d'images est adaptée à
  celle de la chaîne.

Les deux doivent faire **1920×1080 ou 1280×720** (16:9). Les autres tailles
sont refusées, avec les tailles à exporter. Une publicité en 1280×720 sur une
chaîne en 1080p passe, mais paraît floue : l'onglet Graphics le signale.

### Les ajouter {#adding-them}

Dans l'onglet **Graphics**, sous **Ads**, déposez les fichiers sur **Add ads**
ou cliquez sur **choose files**.

- Unda trouve le cadre du programme grâce à la transparence de l'habillage.
  Pour une vidéo, Unda regarde l'habillage une fois ses éléments en place : ils
  peuvent donc glisser ou apparaître en fondu.
- Pour un habillage sans transparence, cliquez sur **Mark the box** et faites
  glisser le cadre à sa place, ou tirez un coin pour l'agrandir ou le réduire
  (il garde le 16:9), ou tapez sa position. L'aperçu montre l'image de la
  chaîne dans le cadre. La publicité ne peut pas passer tant que son cadre
  n'est pas marqué.
- Les vidéos sont envoyées par morceaux. Si la connexion coupe, choisissez de
  nouveau le même fichier : l'envoi reprend là où il s'était arrêté. Un envoi
  inachevé est affiché avec **Cancel** et est gardé un jour.

Chaque chaîne garde jusqu'à 50 publicités à elle. L'équipe du serveur peut
aussi ajouter des **publicités partagées**, que toutes les chaînes peuvent
utiliser : elle les dépose sur **Into the shared ads**, dans l'onglet Graphics de
n'importe quelle chaîne.

Les fichiers des publicités sont gardés dans le dossier `ads` du dossier de
données du serveur (`/var/lib/unda/state/ads` avec l'installateur,
`/data/state/ads` dans le volume Docker). Les
[sauvegardes](/fr/guide/install#8-backups-and-upgrades) du serveur contiennent
les images (jusqu'à 128 Mo au total, les plus récentes d'abord), pas les
vidéos, trop lourdes. Gardez vos vidéos d'origine, ou copiez aussi ce dossier,
comme vos fichiers média.

### Lancer une coupure {#running-a-break}

1. Cliquez sur **Squeeze-back** dans la carte « à l'antenne » d'une chaîne
   24h/24, ou ouvrez l'onglet **Graphics** d'une chaîne en direct.
2. Ajoutez les publicités dans l'ordre où elles passent, et donnez une durée à
   chacune : **15 s**, **30 s**, **1 min** ou **2 min**. Une vidéo plus courte
   que sa durée repasse ; une plus longue est coupée.
3. Cliquez sur **Start squeeze-back**.

Le programme se place dans le cadre de la première publicité en une seconde
environ, et chaque publicité suit la précédente. **Next ad** passe à la
suivante avant la fin de la durée, et **End now** remet tout de suite le
programme en plein écran. C'est ce qui est à l'antenne à la fin de la coupure
(l'élément suivant de la playlist, ou une autre source en direct) qui revient.

Pendant une coupure, le logo de la chaîne reste affiché et le bandeau est
masqué.

### Une coupure à un moment d'un programme {#a-break-at-a-point-in-a-programme}

Un élément de la playlist peut lancer des coupures tout seul : ouvrez
l'élément dans la playlist (d'une chaîne 24h/24, ou la playlist de secours
d'une chaîne en direct), puis sous **Squeeze-back breaks** cliquez sur **Add
a squeeze-back break**. Indiquez le moment du fichier où elle commence, par
exemple `0:23:10` (compté comme les points d'entrée et de sortie), et ses
publicités avec leur durée, puis **Save playlist**.

La coupure commence quand le programme atteint ce moment à l'antenne. Elle ne
passe pas si le programme est arrivé à l'antenne après ce moment (repris en
cours, après un redémarrage ou un saut), ni pendant une autre coupure. Une
publicité supprimée entre-temps, ou sans cadre du programme, est laissée de
côté, et les événements de la chaîne le signalent.

### Avec une coupure pour un insérateur de publicités (SCTE 35) {#with-an-ad-break-for-an-ad-inserter-scte-35}

Quand les sorties TV d'une chaîne envoient des repères publicitaires, sa
page d'aperçu a une carte **Ad break** (voir [Coupures publicitaires](/fr/guide/restreaming#ad-breaks-scte-35)) :
un insérateur de publicités en aval remplace le programme pendant la coupure.
Les spectateurs de la chaîne elle-même (le lecteur web, les applications,
les rediffusions) ne reçoivent pas ces publicités. Pour leur en montrer
aussi, cochez des publicités sous **Squeeze-back on the channel's own
picture** avant **Start ad break** : elles s'affichent autour du programme
quand la coupure le quitte (après le pré-roll de 4 secondes) et se partagent
la durée de la coupure. **End now** les arrête aussi, et une coupure retirée
avant de commencer ne les montre jamais.

### Des preuves pour les annonceurs {#proof-for-advertisers}

Chaque publicité passée à l'antenne est listée, avec son heure de début, sa
durée et si la coupure a été arrêtée avant la fin.

- Sur une chaîne 24h/24 : l'onglet **As-run log**, **Ads only**, puis
  **Download CSV**.
- Sur une chaîne en direct : **Ads played** en bas de l'onglet Graphics,
  **Download the list (CSV)**.

La liste des publicités montre aussi combien de fois chaque publicité est passée
aujourd'hui, et quand elle est passée pour la dernière fois.

## Le bandeau défilant {#the-crawler}

Dans l'onglet **Graphics**, sous **Crawler** :

- **Text from** (d'où vient le texte) :
  - **Typed** : un élément par ligne, jusqu'à 50 lignes.
  - **Text file** : un fichier texte `.txt`, un élément par ligne, jusqu'à
    64 Ko. Envoyez-en un nouveau quand l'actualité change.
  - **News feeds (RSS)** : les adresses de un à trois flux RSS ou Atom, de
    n'importe quel site d'information. Cliquez sur **Add another feed** pour le
    deuxième et le troisième. Unda les lit toutes les 5 minutes et affiche les
    5 à 30 titres les plus récents de chacun : tout le premier flux, puis le
    deuxième, puis le troisième. Un titre présent dans deux flux n'est affiché
    qu'une fois. Si un flux ne répond plus, la carte dit pourquoi, ses derniers
    titres restent et les autres flux continuent. Seules les adresses publiques
    d'Internet sont lues.

    Les nouveaux titres arrivent quand ceux de l'écran ont fini leur tour :
    gardez donc des listes courtes. À la vitesse Normal, 15 titres font le tour
    en 5 minutes environ, 30 en 10 minutes environ.

  Les éléments défilent dans l'ordre, séparés par un point.
- **Text size** : Small, Medium ou Large. La taille suit la hauteur de
  l'image.
- **Speed** : Slow, Normal ou Fast, soit environ 38, 26 ou 19 secondes pour
  qu'une lettre traverse l'écran.
- **Les couleurs** : celle de la bande et celle du texte, et une **étiquette**
  facultative à gauche (comme NEWS) avec sa propre couleur. Prenez une
  couleur prête, ou cliquez sur **Any colour** pour celle de votre chaîne.
- **Shows on** : les sources d'où vient l'image de la chaîne. Décochez-en une
  pour masquer le bandeau pendant qu'elle est à l'antenne, par exemple une
  émission en direct qui a ses propres habillages. Une chaîne 24h/24 propose
  son remplissage entre les programmes (et son entrée en direct, si elle en a
  une) ; une chaîne en direct en mode Seamless propose son encodeur en direct,
  son encodeur de secours, son flux tiré, sa playlist ou sa vidéo en boucle,
  et son écran de repli.

Pour masquer le bandeau pendant un seul programme, ouvrez-le dans la playlist
et cochez **Hide the crawler while it plays**. La ligne du programme affiche
alors **no crawler**. Cela fonctionne dans la playlist d'une chaîne 24h/24 et
dans la playlist de secours d'une chaîne en direct.

Quand le bandeau est masqué, son texte s'arrête là où il en est. Quand il
réapparaît, il reprend à partir de là, sans sauter de titre. L'onglet
**Graphics** indique quand il est masqué pour cette raison, et le bouton de la
carte « à l'antenne » affiche **Crawler: on, hidden now**.

L'aperçu montre le bandeau sur l'image de la chaîne à mesure que vous le
changez. Mettez **Crawler** sur **On** et cliquez sur **Save** pour le mettre à
l'antenne. Le bouton **Crawler** de la carte « à l'antenne » d'une chaîne
24h/24 l'affiche ou le masque sans changer ses réglages.

Le bandeau dessine l'alphabet latin, lettres accentuées comprises (comme en
français ou en espagnol), les chiffres, la ponctuation et le signe euro. Un
caractère absent de sa police, comme une lettre d'un autre alphabet, s'affiche
`?`.
