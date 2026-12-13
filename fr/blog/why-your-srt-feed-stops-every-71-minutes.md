---
title: Pourquoi votre flux SRT s'arrête toutes les 71 minutes
description: "Un flux SRT qui casse toutes les 71 minutes et revient quand on le reconnecte, c'est généralement l'horloge de SRT et une latence beaucoup trop longue. Comment le repérer, et le chiffre à vérifier."
date: "2026-12-13"
---

# Pourquoi votre flux SRT s'arrête toutes les 71 minutes

*13 décembre 2026 · UndaMedia*

Une chaîne de télévision envoyait son programme à un fournisseur par SRT. Toutes
les heures environ, l'image du fournisseur se dégradait, puis s'arrêtait.
Quelqu'un mettait la sortie en pause puis la relançait, et tout allait bien,
pendant environ une heure encore. Le journal de la chaîne montrait la même chose
pendant des jours : chaque relance manuelle venait quelques minutes après que la
connexion avait tenu **71 minutes et 35 secondes**.

Ce chiffre est l'indice. Si vous exploitez des liaisons SRT, il vaut la peine de
le connaître.

## D'où viennent 71 minutes 35 secondes

Chaque paquet SRT porte un horodatage : les microsecondes écoulées depuis le
début de la connexion, dans un champ de 32 bits. Un compteur de microsecondes
sur 32 bits s'épuise après 2³² µs, soit 4 295 secondes, ou **71 minutes 35
secondes**. Il repart alors de zéro.

SRT est prévu pour cela. Émetteurs et récepteurs passent ce cap en permanence,
et sur une liaison normale personne ne le remarque. Un défaut qui revient 71
minutes 35 secondes après le début d'une connexion signifie que quelque chose
sur la liaison ne le gère pas, et la relance ne « répare » que parce qu'une
nouvelle connexion repart de zéro.

## La cause ici : une latence de 34 secondes

L'adresse de sortie de la chaîne se terminait par `latency=2000000`. Son auteur
voulait 2 secondes. L'option SRT de FFmpeg compte la latence en microsecondes,
donc dans une commande FFmpeg c'est juste. Mais dans une adresse `srt://` pour
Unda et pour les outils de libsrt, `latency` est en **millisecondes** : 2 000 000
ms, c'est plus d'une demi-heure.

SRT négocie la latence lors de la poignée de main, dans un champ de 16 bits en
millisecondes, qui contient au plus 65 535. Les 2 000 000 ont fait le tour pour
donner 33 920 : la liaison tournait avec une latence de **33,9 secondes**.

Nous avons reconstruit la liaison dans notre laboratoire avec libsrt 1.5.7, la
bibliothèque SRT de référence, comme récepteur, et un émetteur dont l'horloge
démarrait 40 secondes avant le passage à zéro :

- **À 33,9 s de latence**, le récepteur a cessé d'accuser réception et de
  livrer les paquets au moment où l'horloge est repartie de zéro. Son journal
  montrait des heures de lecture décalées de 71 minutes, puis « No room to store
  incoming packet » à mesure que sa mémoire tampon se remplissait. 43 secondes
  plus tard, l'émetteur abandonnait chaque paquet comme trop tardif, environ
  1 140 toutes les 5 secondes, et aucun n'était renvoyé.
- **À 2 s de latence**, le même récepteur a passé le cap sans rien perdre.

Cela correspondait exactement au tableau de bord de la chaîne : « 13 261 paquets
abandonnés comme trop tardifs dans la dernière minute · rien de renvoyé ». La
chaîne a corrigé l'adresse en `latency=2000`, et la sortie a tourné 10 heures
sans relance, à travers huit nouveaux passages à zéro.

## Un second défaut au même endroit

Le même chiffre était déjà apparu une fois, côté réception. L'encodeur SRT d'une
chaîne « perdait son image » environ 4 secondes toutes les 72 minutes. Le défaut
était dans la bibliothèque SRT qu'Unda utilise pour recevoir : au passage à
zéro, elle lisait une réponse de synchronisation comme datant de 71 minutes plus
tôt et corrigeait son horloge de 4,3 secondes. Nous l'avons corrigé dans cette
bibliothèque en novembre, et la correction est sortie dans la version 0.1.50.

Deux défauts différents, un seul chiffre. Quand vous voyez 71 minutes, regardez
d'abord l'horloge.

## Ce qu'il faut vérifier sur vos liaisons

1. **Mesurez le défaut depuis le début de la connexion.** S'il revient 71 à 80
   minutes après chaque reconnexion, et qu'une relance le fait toujours
   disparaître, soupçonnez le passage à zéro de l'horloge.
2. **Vérifiez l'unité de la latence.** Dans une adresse `srt://`,
   `latency=2000` vaut 2 secondes. Une valeur de plusieurs milliers de secondes
   est presque toujours des microsecondes écrites à la place de millisecondes.
3. **Gardez une latence raisonnable.** Quelques fois l'aller-retour de la
   liaison suffit : de 500 à 2 000 ms conviennent à la plupart des liaisons,
   même entre continents. Au-delà, plus de latence ne rend pas la liaison plus
   sûre, et à plusieurs dizaines de secondes le récepteur que nous avons testé
   s'arrêtait au passage à zéro.
4. **Regardez ce que rapporte l'émetteur.** Des paquets « abandonnés comme trop
   tardifs » sans aucun renvoi signifient que le récepteur ne répond plus, pas
   que le réseau les perd.

## Ce que fait Unda

Unda affiche déjà la latence que chaque liaison SRT a négociée avec son
récepteur. À partir de la version 0.1.51, la prochaine, il :

- signale une latence de 30 secondes ou plus par l'avertissement **Latency far too
  long**, en précisant qu'elle arrête la liaison toutes les 71 minutes ;
- refuse une adresse SRT nouvelle ou modifiée dont la `latency` ne tient pas
  dans la poignée de main, en citant la valeur et en proposant `latency=2000` ;
- refuse les options qu'il ne lit pas, si bien qu'une faute de frappe comme
  `lalency=800` est repérée à l'enregistrement au lieu de tourner sans bruit sur
  la valeur par défaut.

Voir [SRT](/fr/guide/srt) pour SRT dans Unda, et [Rediffusion](/fr/guide/restreaming)
pour envoyer du SRT à un fournisseur.
