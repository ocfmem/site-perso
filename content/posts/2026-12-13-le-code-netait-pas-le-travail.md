+++
title = "Le code n'était pas le travail."
description = "Nous avons automatisé la prospection d'une TPE avec un système d'agents. Le code est ce qui a pris le moins de temps. Le travail s'est fait à côté de leur équipe, avant le code, et surtout après: observer, alerter, reprendre la main, évaluer."
date = 2026-12-13T09:00:00+01:00
draft = false
author = "Meddy Menzikoff"
tags = ["IA", "Développement"]
+++

Chaque matin, avant l'arrivée de l'équipe, un système dépose trois à cinq opportunités commerciales qualifiées dans l'outil de travail d'une TPE de services numériques. Sept étapes s'enchaînent pour y arriver: collecter des signaux, écarter ce qui ne correspond pas, analyser, trouver le bon interlocuteur, préparer une approche. Rien n'est envoyé automatiquement. Ce sont eux qui décident de la suite.

Nous avons construit ce système pour eux, et avec eux.

Le code de ces sept étapes a été écrit en grande partie par des agents, et c'est la partie du projet qui a pris le moins de temps. On pourrait en conclure que l'automatisation est devenue simple. Je comprends qu'on tire cette conclusion: ce qu'on voit, c'est du code qui s'écrit tout seul.

J'en tire la conclusion inverse. Le code a cessé d'être le goulot, et tout le reste est devenu visible.

**Le travail n'a pas diminué. Il s'est déplacé avant le code, et surtout après. Et dans les deux cas, il s'est fait à côté du client.**

## Ce qu'on automatise, c'est leur savoir

Le premier livrable du projet ne contenait pas une ligne de code. C'était un cahier des charges, et un document de décisions qui prime sur lui, validé par le gérant.

Ces décisions, nous ne les avons pas prises. Nous les avons fait sortir.

Quelle taille d'entreprise vaut la peine d'être approchée, et que faire quand l'effectif est inconnu, ce qui est fréquent chez les startups. Quels territoires. Quels signaux annoncent vraiment un besoin, et lesquels font perdre une matinée. Ce qui disqualifie une piste d'emblée. Aucune de ces réponses n'est dans un modèle. Elles sont dans la tête de ceux qui prospectent, sous la forme d'années de rendez-vous qui n'ont rien donné et de quelques-uns qui ont tout changé.

Il a fallu des allers-retours pour les obtenir, parce qu'un bon commercial ne sait pas toujours dire pourquoi il écarte une entreprise en dix secondes. Il le sait, c'est tout. Notre travail a consisté à lui poser la question assez de fois, sur assez de cas réels, pour que la règle apparaisse.

Et elle bouge. Sur la question de savoir qui contacter, la première réponse était le dirigeant. Après avoir vu les premières fiches, l'équipe a corrigé: non, le responsable du sujet, celui qui vivra le problème. Aucune spécification n'aurait pu le prévoir, il fallait voir le résultat pour le savoir. J'ai déjà écrit que le besoin ne se recueille que [par la conversation](/posts/2026-09-06-le-tunnel-a-change-de-cote/): c'en est l'illustration.

C'est le point que je veux tenir jusqu'au bout de cet article. Nous n'avons pas remplacé le jugement de cette équipe. Nous l'avons mis en œuvre de manière automatisée.

Je ne m'étends pas sur le reste de l'amont, j'en ai déjà parlé: l'accès aux outils internes [que la démo ne montre jamais](/posts/2026-08-23-ce-que-la-demo-ne-peut-pas-montrer/), et le parcours [qu'on dessine](/posts/2026-08-02-agents-autonomes-lautonomie-nest-pas-une-fonctionnalite/) au lieu de le laisser au modèle. C'est de l'autre côté que je veux aller, celui qui commence quand la démo est finie.

## Une boîte vide ne dit rien

Chaque matin, le système remplit une boîte de réception. Un matin, elle sera vide.

Vide parce qu'aucune entreprise ne méritait l'attention de l'équipe ce jour-là, ou vide parce qu'une étape est tombée à 5 h 04 ? Vu depuis leur bureau, les deux se ressemblent trait pour trait. Et la confiance d'une équipe dans un outil ne survit pas longtemps à ce doute.

Les gens qui font tourner de grands systèmes connaissent ce piège depuis longtemps. Le chapitre que Google consacre à la supervision, dans son livre sur la fiabilité, distingue les erreurs explicites des erreurs implicites: une réponse marquée comme réussie, avec le mauvais contenu dedans. Un agent passe sa vie dans cette catégorie. Il ne plante pas. Il rend quelque chose de plausible.

Observer un agent, ce n'est donc pas vérifier qu'il a tourné. C'est pouvoir répondre à trois questions le lendemain: qu'a-t-il reçu, qu'a-t-il décidé, qu'a-t-il rendu. Les outils existent, et OpenTelemetry est en train de donner une forme commune à ces traces: une exécution d'agent, dessous chaque appel au modèle, dessous chaque appel d'outil.

Mais l'outil ne restitue que ce qu'on a pensé à produire. Ici, chaque étape écrit ce qu'elle a retenu et ce qu'elle a écarté, avec la raison, dans des mots que l'équipe comprend: hors zone, trop grande, filiale d'un groupe. Pas pour faire joli. Pour que le client puisse lire pourquoi une entreprise qu'il connaît n'est pas remontée, et nous dire si le système a eu raison.

## Une alerte qui ne demande rien n'en est pas une

Le même chapitre contient une règle que je trouve plus utile que tous les tableaux de bord: chaque alerte doit appeler une action. Si personne n'a rien à faire en la recevant, elle ne prévient pas, elle fait du bruit.

Nous en avons tiré trois choses.

D'abord, on alerte sur le symptôme. Peu importe qu'un fournisseur ait répondu lentement, si les fiches sont là à l'ouverture. Ce qu'il faut savoir, c'est qu'elles n'y sont pas.

Ensuite, le silence doit parler. La solution que nous retenons est une huitième étape, qui s'exécute quoi qu'il soit arrivé aux sept autres et écrit une ligne de bilan. Une ligne par jour: voilà ce qui distingue « rien à signaler » de « rien n'a tourné ».

Enfin, certaines limites ne préviennent pas, elles coupent. Chaque étape a un budget de temps et s'arrête avant la limite de la plateforme, en écrivant ce qu'elle a déjà fait. Datadog, dans son rapport sur les systèmes d'IA en production, recommande exactement cela: des budgets qui forcent une boucle à se terminer. Le même rapport relève que 5 % des appels aux modèles échouaient en février, dont 60 % pour dépassement de quota. Ce chiffre vient de leurs propres clients, mais il rappelle une chose simple: la panne la plus fréquente d'un agent n'a rien d'intelligent.

Et il y a l'alerte la plus bête de toutes: l'argent. Le plafond de dépense chez l'un des fournisseurs de données était de 19 dollars par mois. Le système en consomme entre 25 et 40. Sans ce calcul, fait avant la mise en service, il se serait arrêté vers le quinze du mois, en silence. Pour une TPE, ce n'est pas un détail: c'est la différence entre un outil et une surprise sur la facture.

## Reprendre la main

Une alerte suppose que quelqu'un puisse agir. Relancer ce qui a échoué. Couper la planification le temps de comprendre. Retrouver ce que l'étape fautive a reçu ce matin-là.

C'est là qu'une plateforme d'exécution rend service. Ce système tourne sur [HollowHost](/projets/hollowhost/), que j'ai construit en partie pour ça. Chaque exécution y laisse une trace, avec son statut, sa durée, son coût et ses logs. Un échec déclenche un e-mail. Une étape ne tourne jamais deux fois en parallèle, et aucune ne dépasse quinze minutes. Ce sont des garde-fous que nous n'avons pas eu à écrire, et qu'une TPE n'a pas à maintenir.

Mais je préfère être précis sur ce qu'elle ne fait pas. Elle dit qu'une étape a échoué. Elle ne dira jamais que les cinq fiches du matin étaient médiocres. Ça, seule l'équipe peut le dire.

## Évaluer sans fin, avec eux

C'est la partie que presque tout le monde saute.

LangChain a interrogé 1 340 professionnels fin 2025. 89 % déclarent une forme d'observabilité sur leurs agents. 52 % évaluent leurs résultats hors production, 37 % en production. L'éditeur vend un outil d'observabilité et son échantillon s'est choisi lui-même, mais l'écart est parlant: **on regarde bien plus qu'on ne mesure.**

Anthropic, dans un article sur l'évaluation des agents, donne un calcul qui remet les idées en place. Un agent qui réussit trois fois sur quatre a 42 % de chances de réussir trois fois de suite. Et un conseil sans aucune technologie dedans: lisez les transcriptions. Rien ne remplace quelqu'un du métier qui lit ce que l'agent a réellement produit.

Quelqu'un du métier. Pas nous.

Dans ce système, l'évaluation est donc le travail quotidien de l'équipe, sans qu'elle ait à y penser. Chaque fiche est validée ou rejetée, avec un motif. Ces retours, nous les analysons avec le client: pourquoi cette piste était mauvaise, ce qu'on aurait dû voir, si c'est un cas isolé ou une règle qui manque. C'est cette analyse, et rien d'autre, qui fait évoluer le produit.

Le système y prend sa part, mais une part bornée. Quand plusieurs rejets vont dans le même sens, il propose une règle. Il la propose seulement: elle n'entre en vigueur que si le client l'active, son poids est plafonné, et les règles posées au départ ne sont pas modifiables par cette boucle.

Un système qui apprend des retours de l'équipe, oui. Un système qui réécrit seul les critères de prospection d'une entreprise pendant qu'elle dort, non.

Il faut y ajouter une raison qui ne dépend de personne ici. [Le modèle peut changer sans prévenir](/posts/2026-12-06-on-ne-peut-pas-savoir/). Ce qui passait en novembre peut ne plus passer en janvier, sans qu'une ligne de code ait bougé. Seule une équipe qui lit ses fiches tous les matins le verra.

## Ce qui reste quand le code est bon marché

Je ne regrette pas le temps où écrire ces sept étapes aurait occupé une équipe pendant des mois. Que le code coûte moins cher est une excellente nouvelle, d'abord pour les TPE, qui n'auraient jamais pu s'offrir un tel système.

Mais ce qui a fait la valeur de celui-ci n'a jamais été dans le code. C'était de décider qui contacter, ce qu'une boîte vide doit vouloir dire, à quel moment prévenir quelqu'un, et ce que le système a le droit d'apprendre seul. Aucune de ces décisions n'était la nôtre. Elles appartenaient à des gens qui connaissent leur marché, et notre métier a été de les leur faire formuler, puis de vérifier avec eux, semaine après semaine, que la machine les applique comme ils l'auraient fait.

Le jour de la mise en production, la liste de ce qu'il restait à trancher ne contenait pas une seule ligne de code.

## Sources

- [Google, *Site Reliability Engineering*, chapitre 6: « Monitoring Distributed Systems »](https://sre.google/sre-book/monitoring-distributed-systems/) — les quatre signaux d'or, l'erreur implicite, et la règle selon laquelle chaque alerte doit appeler une action.
- [Anthropic, « Demystifying evals for AI agents »](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — janvier 2026: la place de la surveillance en production, le calcul des essais consécutifs, et le conseil de lire les transcriptions.
- [OpenTelemetry, « Inside the LLM Call: GenAI Observability with OpenTelemetry »](https://opentelemetry.io/blog/2026/genai-observability/) — la forme d'une trace d'agent. Les conventions sont encore en cours de développement.
- [LangChain, « State of Agent Engineering »](https://www.langchain.com/2026-state-of-agent-engineering) — 1 340 réponses, enquête de fin 2025. Source d'éditeur, échantillon auto-sélectionné.
- [Datadog, « State of AI Engineering »](https://www.datadoghq.com/state-of-ai-engineering/) — 2026: taux d'erreur des appels aux modèles et recommandation de budgets. Données issues des clients de l'éditeur.
- [Étude de cas HollowHost](/projets/hollowhost/) — la plateforme sur laquelle ce système tourne.
