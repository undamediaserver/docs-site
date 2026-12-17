---
title: "Sources NDI®"
description: "Recevez les sources NDI de vMix, d'OBS, de caméras NDI et d'autres logiciels de votre réseau, et publiez-les comme flux Unda à regarder, rediffuser, enregistrer et envoyer vers la télévision."
---

# Sources NDI®

[NDI®](https://ndi.video/) transporte l'image et le son entre ordinateurs et caméras sur un réseau local : vMix, OBS (avec le module DistroAV), les caméras NDI et les outils de NDI en envoient. Unda reçoit une source NDI comme une [entrée récupérée](/fr/guide/pull-inputs) et la publie comme un flux : vous pouvez la regarder sur la page de lecture, la rediffuser, l'enregistrer, l'envoyer dans une [sortie TV](/fr/guide/udp) ou un [bouquet multi-chaînes](/fr/guide/mpts), ou la classer parmi les [entrées](/fr/guide/channel-inputs) d'une chaîne.

NDI® est une marque déposée de Vizrt NDI AB. Unda utilise la bibliothèque de NDI, sous la licence de NDI : [ndi.video](https://ndi.video/).

## Ce qu'il faut {#what-you-need}

- **Unda installé en service sur un serveur Linux Intel ou AMD 64 bits**, sur le même réseau que les sources NDI. Le [script d'installation](/fr/guide/install) ajoute de lui-même la prise en charge de NDI : le programme compagnon d'Unda `unda-ndi`, la bibliothèque de NDI et la bibliothèque cliente d'Avahi, dont NDI a besoin (`--no-ndi` les laisse de côté). Sur un serveur installé avant, relancez la commande d'installation.
- **Sous Windows**, faites tourner Unda dans WSL avec le réseau en miroir, pour qu'il voie les réseaux du PC ([Unda sous Windows](/fr/guide/windows)).
- **Ou Unda dans Docker sur une machine Linux Intel ou AMD 64 bits**, installé avec l'option `--docker` du script et sans domaine : son image porte la prise en charge de NDI, et cette configuration partage le réseau de la machine (avec un domaine, le réseau propre de Docker cache les annonces de NDI). Le réseau propre de Docker Desktop cache les annonces de NDI au conteneur : sous Windows, utilisez WSL.
- **Non disponible** sur les serveurs à d'autres processeurs (ARM) : NDI ne publie pas de bibliothèque Linux pour eux. Le tableau de bord le dit quand vous y cherchez des sources NDI.
- L'offre **Professional**, **TV Station** ou **Broadcast** (outil de licence `pull`). Les opérateurs, administrateurs et propriétaires ajoutent les sources NDI.

## Ajouter une source NDI {#add-an-ndi-source}

1. Activez la sortie NDI de l'émetteur : dans vMix, la sortie NDI du mixage ou d'une entrée ; dans OBS avec DistroAV, **Tools → DistroAV NDI Settings → Main Output** ; sur une caméra, son réglage NDI.
2. Dans le tableau de bord, ouvrez **Broadcast → Pull inputs** et cliquez sur **Find NDI sources**. Unda liste les sources qu'il trouve, chacune avec l'ordinateur où elle se trouve.
3. Choisissez-en une. Unda remplit son adresse (`ndi://` et le nom de la source, par exemple `ndi://STUDIO-PC (vMix - Output 1)`), un nom de flux et l'adresse de l'ordinateur. Changez le nom du flux si vous voulez, puis cliquez sur **Add pull input**.

Le flux passe en direct en quelques secondes.

### Quand une source n'est pas listée {#when-a-source-isnt-listed}

Unda cherche les sources de trois façons : la découverte de NDI sur le réseau, un balayage du réseau privé de chacune des cartes réseau du serveur (il frappe au port TCP 5960, auquel répond tout ordinateur NDI ; au plus 1 024 adresses par carte, jamais d'adresses publiques), et les ordinateurs que vous indiquez. Si une source manque :

- tapez l'adresse IP de son ordinateur dans **Computers to ask directly** et cliquez à nouveau sur **Find NDI sources** (jusqu'à 16 adresses, des adresses IP seulement, pas des noms) ;
- vérifiez le pare-feu de l'émetteur : sous Windows, autorisez vMix ou OBS sur les réseaux privés quand le pare-feu Windows le demande ;
- vérifiez que le serveur et l'émetteur sont sur le même réseau, ou sur des réseaux routés l'un vers l'autre.

Les adresses sont enregistrées avec l'entrée, et Unda interroge ces ordinateurs à chaque connexion.

## Ce qu'Unda en fait {#what-unda-does-with-it}

- **Les images** gardent la taille et la cadence de la source et sont encodées en H.264, au plus 8 Mb/s, une image clé toutes les 2 secondes et sans images B, pour que les spectateurs en [faible délai](/fr/guide/webrtc) les voient dans l'ordre. Les images entrelacées sont désentrelacées.
- **Le son** est encodé en AAC. Une source sans son reçoit du silence, pour que les lecteurs et les sorties TV aient toujours une piste son.
- **Synchronisation labiale :** chaque image est associée à son propre son. Mesuré sur une source de test, le son arrivait à moins de 4 ms de son image.
- **Processeur :** le processeur du serveur encode chaque entrée NDI. Sur un Mac récent, la sortie 1280×720 à 30 images/s d'OBS prenait environ un tiers d'un cœur ; une source 1080p ou un serveur plus lent en prend davantage. **Server → Status** montre le vrai chiffre une fois l'entrée en marche.

## Quand l'émetteur s'arrête {#when-the-sender-stops}

Si la source disparaît (l'émetteur ferme sa sortie, le réseau tombe), Unda garde le flux, avec sa dernière image, pendant 10 secondes (**Hold when the source drops**, sur l'entrée), puis l'arrête, et une chaîne qui l'utilise comme entrée passe à la suivante. Unda continue d'essayer, et le flux revient de lui-même quand la source revient.

## Par Internet {#over-the-internet}

NDI est fait pour les réseaux locaux. Pour un émetteur dans un autre bâtiment ou une autre ville, envoyez plutôt du SRT : vMix et OBS le font tous les deux, et Unda le reçoit directement ([SRT](/fr/guide/srt)).

## Ce qui a été vérifié {#what-has-been-checked}

Voir [Ce qui fonctionne avec Unda](/fr/guide/compatibility#sending-to-unda). Si votre équipement NDI est marqué « devrait fonctionner », dites-nous ce que c'est et nous pouvons le tester avec vous.
