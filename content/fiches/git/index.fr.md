---
title: "Git : 7 fiches de révision"
description: "De la première configuration au stash et aux tags : sept fiches A4 sur Git, à lire en ligne ou à télécharger en PDF."
date: 2026-12-01
draft: false
summary: "Sept fiches d'une page pour réviser Git : configuration, cycle de base, diff et log, branches, réécriture de l'historique, annulation, stash et tags. PDF téléchargeables, en français et en anglais."
categories: ["DevOps"]
tags: ["Git", "Versionnage", "Fiche de révision"]
---

**Git s'apprend mieux en le pratiquant, mais on oublie vite les options.** Ces sept fiches condensent ce que j'ai appris en travaillant les commandes une par une lors de travaux pratiques : une page A4 par fiche, avec des exemples, des pièges à éviter et un encadré « À retenir ».

Chaque fiche regroupe des notions qui vont ensemble : **aucun sujet ne commence sur une fiche pour finir sur une autre**. Quand deux fiches se touchent (par exemple `revert` et `--amend`), un renvoi les relie.

📥 **[Télécharger les 7 fiches en un seul PDF](/downloads/fiches/git/fiches-git-complet-fr.pdf)** · [English version](/downloads/fiches/git/cheatsheets-git-complete-en.pdf)

## Les 7 fiches

| # | Fiche | Ce qu'on y trouve | PDF |
|---|-------|-------------------|-----|
| 1 | Installer et configurer Git | vérifier l'installation, les 3 niveaux de configuration, identité, alias, réglages de confort | [PDF](/downloads/fiches/git/fiche-git-1-fr.pdf) |
| 2 | Le cycle de base | les 3 zones, `init`, états d'un fichier, `status`, `add` / `commit`, unstage, `.gitignore` | [PDF](/downloads/fiches/git/fiche-git-2-fr.pdf) |
| 3 | Observer : `git diff` et `git log` | lire un diff, comparaisons, formats et filtres du journal, statistiques | [PDF](/downloads/fiches/git/fiche-git-3-fr.pdf) |
| 4 | Les branches | créer, basculer, fusionner (fast-forward), `cherry-pick`, supprimer | [PDF](/downloads/fiches/git/fiche-git-4-fr.pdf) |
| 5 | Réécrire l'historique local | `--amend`, `rebase -i` et ses mots-clés, `--root` | [PDF](/downloads/fiches/git/fiche-git-5-fr.pdf) |
| 6 | Annuler et retrouver | `revert`, les 3 modes de `reset`, `reflog`, reset temporel | [PDF](/downloads/fiches/git/fiche-git-6-fr.pdf) |
| 7 | Ranger et jalonner : stash et tags | mettre de côté du travail inachevé, tags légers et annotés | [PDF](/downloads/fiches/git/fiche-git-7-fr.pdf) |

## Aperçu

![Fiche 1 : installer et configurer Git](/downloads/fiches/git/apercu-1-fr.jpg)

![Fiche 2 : le cycle de base](/downloads/fiches/git/apercu-2-fr.jpg)

![Fiche 3 : observer avec git diff et git log](/downloads/fiches/git/apercu-3-fr.jpg)

![Fiche 4 : les branches](/downloads/fiches/git/apercu-4-fr.jpg)

![Fiche 5 : réécrire l'historique local](/downloads/fiches/git/apercu-5-fr.jpg)

![Fiche 6 : annuler et retrouver](/downloads/fiches/git/apercu-6-fr.jpg)

![Fiche 7 : stash et tags](/downloads/fiches/git/apercu-7-fr.jpg)

## Pour bien les utiliser

- **Imprime-les en A4** : elles sont conçues pour tenir sur une seule page chacune.
- **Teste les commandes dans un dépôt jetable** (`mktemp -d`, puis `git init`) avant de les lancer sur un vrai projet : c'est surtout vrai pour `reset --hard`, `rebase -i` et `stash clear`.
- **Ne réécris jamais des commits déjà poussés** vers un dépôt partagé : c'est la règle d'or de la fiche 5.

Ces fiches sont un support de révision personnel, pas une documentation de référence. Pour le détail complet, la [documentation officielle de Git](https://git-scm.com/doc) reste la source.
