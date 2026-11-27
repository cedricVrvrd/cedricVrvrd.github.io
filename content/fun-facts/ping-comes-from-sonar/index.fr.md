---
title: "Le « ping » vient du sonar"
description: "En décembre 1983, Mike Muuss a écrit ping en une soirée, après une remarque entendue lors d'une réunion en Norvège. Son nom vient du sonar, pas d'un acronyme."
date: 2026-11-27
draft: false
summary: "Une remarque entendue à une réunion de la DARPA en Norvège, un programme d'environ mille lignes écrit en une soirée, et un nom emprunté au sonar. L'acronyme « Packet InterNet Groper » est arrivé après."
tags: ["Friday Fun Fact", "Réseau", "Histoire", "Unix"]
---

**`ping` est l'une des commandes réseau les plus connues. Son auteur la décrivait comme un petit bricolage d'environ mille lignes, écrit en une soirée.**

## Une remarque en Norvège

En juillet 1983, Mike Muuss assiste à une réunion de la DARPA en Norvège. Un autre participant, David Mills, y décrit un travail réalisé sur ses systèmes Fuzzball : mesurer la latence d'un chemin réseau avec des paquets ICMP Echo chronométrés. Muuss travaille alors au Ballistic Research Laboratory de l'armée américaine, aujourd'hui US Army Research Laboratory.

## Une soirée de décembre

En décembre 1983, Muuss constate un comportement étrange du réseau IP de son laboratoire. Il se souvient de la remarque de Mills et code rapidement `ping` pour Unix BSD, autour d'un socket brut ICMP.

Le tout premier `ping` n'a pas servi à grand-chose : un collègue, Chuck Kennedy, avait déjà trouvé et réparé le matériel défaillant avant que Muuss puisse lancer son premier paquet.

## Un nom emprunté au sonar

Muuss a choisi le nom d'après le son d'un sonar, par analogie avec l'écholocation : on envoie une impulsion et on écoute l'écho. Pendant ses études, il avait beaucoup modélisé des systèmes sonar et radar. Ici, la requête ICMP Echo joue l'impulsion, la réponse joue l'écho, et le temps aller-retour donne la « distance » jusqu'à la machine.

L'acronyme « Packet InterNet Groper » est venu ensuite. Muuss précise que, de son point de vue, `ping` n'est pas un acronyme, mais qu'on lui a rapporté que Mills avait proposé cette expansion : peut-être avaient-ils donc raison tous les deux.

## Ce qu'on peut en retenir

- **Un `ping` qui répond ne prouve pas que le service fonctionne.** Il montre que la machine répond à l'ICMP, pas que le site web ou la base de données répondent.
- **Un `ping` qui échoue ne prouve pas que la machine est éteinte.** Un pare-feu peut simplement bloquer l'ICMP.
- **Un outil écrit en une soirée peut durer plus de quarante ans.**

Mike Muuss est mort dans un accident de la route le 20 novembre 2000, à 42 ans.

## Sources

- Mike Muuss, [« The Story of the PING Program »](https://ftp.arl.mil/mike/ping.html)
- Wikipedia, [« Ping (networking utility) »](https://en.wikipedia.org/wiki/Ping_%28networking_utility%29)
- Wikipedia, [« Mike Muuss »](https://en.wikipedia.org/wiki/Mike_Muuss)
- FOLDOC, [« ping »](https://foldoc.org/ping)
