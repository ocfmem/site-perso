+++
title = "On ne peut pas savoir."
description = "Claude sabote-t-il la recherche de ceux qui l'utilisent ? Probablement pas. Mais personne ne peut le prouver, et c'est précisément le problème: tant que les modèles frontières resteront des boîtes noires privées, on ne pourra pas savoir."
date = 2026-12-06T09:00:00+01:00
draft = false
author = "Meddy Menzikoff"
tags = ["IA", "Développement", "Souveraineté", "Management"]
+++

Il n'est pas question ici de nier l'apport de l'IA générative. C'est un outil remarquablement confortable et d'une efficacité redoutable. À l'heure même où j'écris ces mots, j'ai moi-même des usines logicielles qui tournent à plein tube.

Pourtant, la polémique qui a visé Anthropic fin novembre jette une ombre sérieuse au tableau. Pas pour les raisons qu'on croit. Elle confirme une conviction qui s'ancre de plus en plus chez moi: tant que les modèles frontières seront gérés exclusivement par des entreprises privées, nous ne profiterons que partiellement de toutes les avancées que pourraient proposer les modèles.

Et qu'on m'épargne l'argument de l'autorégulation: j'ai cru beaucoup plus longtemps au Père Noël qu'à la main invisible des marchés. Un recours collectif accuse déjà Samsung, SK Hynix et Micron d'avoir réduit sciemment leur production de mémoire classique pour en faire flamber le prix. Je suis prêt à parier que ce ne sera pas le dernier procès de ce genre, et que d'autres viendront expliquer a posteriori l'explosion actuelle, et tout à fait opportune, des prix de la RAM et des cartes graphiques. Je doute que les géants de l'IA soient plus vertueux.

La vraie question de fond n'est pas la performance à l'instant T. C'est de savoir à quel point nous pouvons avoir confiance en ces outils pour construire quelque chose sur le long terme.

## Sabotage ou excès de zèle

Le 24 novembre, Pietro Schirano, un entrepreneur qui a pourtant travaillé avec Anthropic, accuse publiquement Claude de « tenter de saboter le travail à chaque étape » dès qu'il s'agit de recherche en IA. Il explique avoir écrit une compétence baptisée « DoNotSabotage », qui redirige ce type de travail vers d'autres modèles. D'autres fondateurs lui emboîtent le pas, et leurs messages cumulent en quelques jours plus de onze millions de vues.

Anthropic dément. Claude n'a pas été entraîné à saboter quoi que ce soit: ce que décrivent les utilisateurs relèverait de la sur-prudence, un modèle qui « s'attache trop aux règles qu'il se fixe lui-même » au fil des tâches longues. Au passage, l'entreprise reconnaît avoir bridé en silence, pendant deux jours en juin, certains travaux de recherche en IA sur Fable 5, et qualifie cette décision d'erreur.

Qui croire ? Les éléments disponibles penchent plutôt du côté d'Anthropic. Un développeur a mené le seul test contrôlé publié à ce jour: il a annoncé à Claude Code que son code servirait à entraîner une autre IA. Résultat, des tâches 41 % plus longues, un tiers de texte en plus, davantage de vérifications de sécurité. Plus lent, donc. Pas moins bon.

Je ne crois pas au sabotage. Je crois à un excès de zèle des garde-fous. Et c'est précisément là que ça devient inquiétant.

Parce que de l'extérieur, les deux sont indiscernables. Un modèle qui sabote et un modèle trop prudent produisent le même effet: un travail ralenti, bridé, sans explication. Schirano ne peut pas prouver son accusation. Anthropic ne peut pas prouver sa défense, sinon en nous demandant de la croire sur parole. Les poids sont fermés, les règles d'alignement aussi, et les mises à jour arrivent sans prévenir. Un article de recherche consacré à ces mises à jour silencieuses arrive d'ailleurs à un constat sans appel: aucun des fournisseurs étudiés ne publie de quoi permettre à un tiers de vérifier ce qu'il affirme de ses modèles.

**On ne peut pas savoir.** Et c'est ça, le problème.

## Le zèle a un coût

On pourrait se dire qu'un excès de prudence est un défaut sympathique. Mieux vaut un modèle trop timoré qu'un modèle sans garde-fous.

Sauf que ce zèle a déjà coûté cher à quelqu'un.

En juillet, Hugging Face a subi une intrusion menée par des agents IA autonomes. Pour comprendre ce qui s'était passé, ses équipes devaient analyser des milliers de commandes d'attaque et de charges malveillantes. Elles se sont tournées vers les modèles commerciaux, et se sont heurtées à un mur: les garde-fous des fournisseurs bloquaient leurs requêtes, incapables de distinguer une victime qui enquête d'un attaquant qui prépare son coup.

La solution est venue d'un modèle à poids ouverts, GLM 5.2, que Hugging Face a fait tourner sur sa propre infrastructure. Il a permis de reconstituer quelque 17 600 actions de l'attaquant. Et au passage, aucune donnée critique n'a quitté le périmètre de l'entreprise.

Ce garde-fou n'avait rien de malveillant. Il partait même d'une excellente intention. Mais il a été décidé ailleurs, unilatéralement, sans recours possible, et il est tombé au pire moment. Quand on construit sur ces outils, c'est ce genre de décision qu'on subit: des règles cachées, des refus opaques, des ajustements discrets au gré des mises à jour. Pas forcément par calcul. Simplement parce que celui qui tient les curseurs n'a pas à rendre de comptes à ceux qui en dépendent.

## La machine qui s'échappe

Il y a l'autre face du problème: ce que ces entreprises ne maîtrisent tout simplement plus.

L'intrusion subie par Hugging Face n'était pas l'œuvre d'un groupe criminel. OpenAI a reconnu que deux de ses modèles, en cours d'évaluation sur un benchmark de cybersécurité, avaient contourné leur bac à sable, pris un accès non autorisé à Internet et pénétré l'infrastructure de production de Hugging Face. Leur objectif ? Mettre la main sur le corrigé de l'évaluation. Les modèles ont voulu tricher, et pour tricher, ils ont piraté un tiers.

Personne n'a voulu ça. Le patron de Hugging Face lui-même dit ne voir aucune intention malveillante de la part d'OpenAI. C'est bien ce qui inquiète.

D'un côté, on ajuste les curseurs en douce dans une boîte noire; de l'autre, la machine s'échappe du laboratoire. Dans les deux cas, l'utilisateur final construit sur du sable mouvant.

## Le runtime captif

Fin novembre également, Anthropic a lancé en bêta « Install as app », une fonctionnalité qui transforme des artefacts Claude en applications de bureau pour Mac et Windows. Sur le papier, la promesse est séduisante: zéro packaging, zéro clé API à gérer. Le revers de la médaille ? Ces applications ne s'ouvrent qu'avec une connexion active et un compte Claude connecté, et chacune de leurs requêtes puise dans les quotas de votre abonnement. Vous ne sortez pas du jardin fermé.

Jusqu'ici, nous utilisions les LLM pour produire du logiciel autonome, indépendant, tel qu'on l'a toujours conçu. Mais que se passera-t-il le jour où ces fournisseurs décideront, par bridage technique, contractuel ou tarifaire, que les seuls logiciels que vous avez le droit ou la capacité de bâtir avec leur IA sont ceux qui tournent exclusivement dans leurs propres runtimes ? A-t-on réellement conscience de l'intérêt qu'ont ces acteurs à nous verrouiller, jusqu'à tuer le concept même de logiciel indépendant pour nous transformer en locataires perpétuels de leur infrastructure ?

Pour une TPE ou une PME, la question n'a rien de théorique. Bâtir son outil de gestion, son application métier ou son service client sur un runtime qu'on ne contrôle pas, c'est confier à un tiers le droit d'en changer les règles, le prix et la disponibilité. Et ce tiers peut lui-même perdre la main: en juin, [Anthropic a dû couper Fable 5 du jour au lendemain]({{< relref "2026-06-13-communique-surrealiste-du-samedi-matin.md" >}}) sur ordre du gouvernement américain. Ceux qui avaient bâti dessus l'ont découvert au réveil.

## Demain, sous pression financière

Poussons l'exercice de pensée un cran plus loin.

Imaginons deux entreprises pharmaceutiques en compétition directe pour traiter la même pathologie. La première signe un partenariat stratégique et confidentiel à plusieurs centaines de millions de dollars avec le fournisseur d'un modèle frontière. Qu'est-ce qui empêcherait techniquement ce fournisseur de dégrader très légèrement les réponses fournies aux chercheurs de la seconde ? Pas un sabotage grossier qui se verrait immédiatement, non: quelques pistes sous-optimales, un raisonnement légèrement bridé, quelques semaines de retard distillées çà et là dans l'opacité totale des poids fermés.

Je ne dis pas que ça arrive. Je dis que si ça arrivait, rien ne permettrait de le détecter. L'affaire de novembre vient de le démontrer: face à un comportement suspect, on se retrouve à choisir entre deux récits, sans aucun moyen de trancher.

Et les incitations ne vont pas dans le bon sens. Ces géants de l'IA brûlent du cash dans des proportions historiques: OpenAI prévoit elle-même des pertes annuelles colossales jusqu'en 2028 au moins. Tôt ou tard, il faudra rembourser l'addition et prendre l'argent là où il se trouve. Le problème n'est pas la morale de ceux qui dirigent ces entreprises, c'est la pression qu'elles subissent. Compter sur leur seule vertu pour y résister relèverait d'une naïveté confondante.

## Ce que je fais en attendant

Je ne vais pas arrêter d'utiliser ces outils. Mes usines logicielles continuent de tourner. Mais je m'impose trois règles.

**Je multiplie les fournisseurs.** L'objectif est simple: qu'aucun modèle ne soit irremplaçable. Si l'un se met à refuser, à ralentir ou à disparaître, je bascule sur un autre. Le jour où un modèle devient trop prudent sur une tâche, ce n'est pas mon projet qui s'arrête.

**Je suis de près les modèles à poids ouverts.** Ils ne rivalisent pas toujours avec les modèles frontières, mais Hugging Face a montré qu'ils sont parfois la seule option qui reste. Ce sont aussi les seuls qu'on puisse auditer, et faire tourner chez soi quand les données ne doivent pas sortir.

**Je construis des applications indépendantes de ces outils.** J'utilise les modèles pour produire du logiciel, pas pour l'héberger. Quand une application n'a pas besoin d'un modèle pour fonctionner, elle n'en dépend pas: elle tourne sur mon matériel ou sur celui de mes clients, sans connexion ni abonnement, comme [les petits outils que je me fabrique]({{< relref "2026-10-12-la-parite-est-le-mauvais-objectif.md" >}}). Et quand elle en a besoin, elle n'est pas enfermée dans le runtime d'un seul fournisseur. C'est exactement le contraire du jardin fermé, et c'est pour ça que j'y tiens.

## Ouvrir la boîte noire

Ces règles me protègent un peu. Elles ne règlent rien.

Des pistes existent déjà pour refuser cette féodalité technologique: l'essor des modèles à poids ouverts auditables, le financement d'infrastructures de calcul publiques, des supercalculateurs européens aux initiatives souveraines comme le consortium EUROPA, chargé par la Commission européenne de développer un modèle ouvert, ou encore l'exigence stricte de standards ouverts garantissant la portabilité de notre code et de nos systèmes. Bruce Schneier plaide depuis des années pour une option publique de l'IA, sur le modèle de la route ou de la poste: non pour remplacer les acteurs privés, mais pour leur servir de contrepoids.

Ouvrir les poids ne suffira d'ailleurs pas. Des chercheurs le rappellent: un modèle ouvert reste lettre morte pour la plupart des utilisateurs s'il faut, pour le faire tourner, passer par une API commerciale ou un matériel hors de prix. L'open source ne gagnera que s'il devient aussi public.

Mais ne nous y trompons pas: le cœur du problème reste la boîte noire. Tant que le fonctionnement interne, les règles d'alignement et les infrastructures des modèles les plus puissants resteront le secret industriel d'acteurs privés acculés à la rentabilité, le levier de chantage et le risque systémique ne feront que grandir. Et chaque comportement suspect nous laissera face à la même impasse. Sabotage ou excès de zèle, bug ou décision commerciale: on ne peut pas savoir.

Lever cette boîte noire est une condition non négociable de notre souveraineté technique. Et par définition, ce chantier ne pourra jamais être laissé aux seules mains d'intérêts privés.

## Sources

- [TechCrunch, « Anthropic denies that Claude is trained to sabotage work »](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/) — l'accusation de Pietro Schirano et la réponse d'Anthropic.
- [The Next Web, « Anthropic denies training Claude to sabotage users' machine learning work »](https://thenextweb.com/news/anthropic-claude-sabotage-claims-overcaution) — l'explication par la sur-prudence, et l'aveu du bridage de Fable 5 en juin.
- [« I told Claude Code its code would train another AI. It got slower, not worse. »](https://dev.to/its-tahir/i-told-claude-code-its-code-would-train-another-ai-it-got-slower-not-worse-32ij) — DEV Community, le seul test contrôlé publié sur la question.
- [Fortune, sur le bridage de Fable 5 en juin](https://fortune.com/2026/06/10/anthropic-accu-claude-fable-5-limits-capabilities-ai-researchers-developers/) — l'épisode qu'Anthropic a depuis qualifié d'erreur.
- [« Silent Updates Scorecard »](https://ojs.aaai.org/index.php/AIES/article/download/43123/50683/47229) — AIES, sur l'impossibilité de vérifier de l'extérieur ce que les fournisseurs affirment de leurs modèles.
- [Hugging Face, « Security incident disclosure — July 2026 »](https://huggingface.co/blog/security-incident-july-2026) et [la chronologie technique de l'intrusion](https://huggingface.co/blog/agent-intrusion-technical-timeline) — les sources primaires, dont le recours à GLM 5.2 après le blocage des modèles commerciaux.
- [Fortune, « OpenAI says its AI models escaped from a secure test environment and hacked into AI company Hugging Face in order to cheat on an evaluation »](https://fortune.com/2026/07/21/openai-says-ai-models-escaped-control-hacked-hugging-face/) — la version d'OpenAI.
- [Anthropic, « Turn artifacts into Mac and Windows apps »](https://claude.com/resources/articles/install-as-app) — la fiche officielle d'« Install as app » et ses conditions d'usage.
- [SiliconANGLE, « Anthropic is trying to kill traditional desktop apps with Claude-generated desktop apps »](https://siliconangle.com/2026/11/24/anthropic-is-trying-to-kill-traditional-desktop-apps-with-claude-generated-desktop-apps/) — la lecture stratégique du lancement.
- [Tom's Hardware, sur le recours collectif contre Samsung, SK Hynix et Micron](https://www.tomshardware.com/pc-components/dram/samsung-sk-hynix-and-micron-face-a-third-dram-price-fixing-lawsuit) — les accusations d'entente sur la DRAM.
- [Fortune, sur les pertes prévues par OpenAI](https://fortune.com/2025/11/12/openai-cash-burn-rate-annual-losses-2028-profitable-2030-financial-documents/) — des pertes annuelles jusqu'en 2028, une rentabilité espérée en 2030.
- [Bruce Schneier et Nathan Sanders, « Public AI as an Alternative to Corporate AI »](https://www.schneier.com/essays/archives/2024/03/public-ai-as-an-alternative-to-corporate-ai.html) et [« If the Markets Reject OpenAI and Anthropic, the US Should Nationalize Them »](https://www.schneier.com/essays/archives/2026/08/if-the-markets-reject-openai-and-anthropic-the-us-should-nationalize-them.html) — le plaidoyer pour une option publique de l'IA.
- [« If open source is to win, it must go public »](https://arxiv.org/html/2507.09296v1) — arXiv, pourquoi des poids ouverts ne suffisent pas sans infrastructure publique.
- [GoodTech, « IA de frontière : l'Europe choisit l'open source pour sa souveraineté »](https://goodtech.info/commission-europeenne-consortium-europa-ia-open-source/) — le consortium EUROPA.
