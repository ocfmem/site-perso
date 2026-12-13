+++
title = "Le code n'était pas le travail."
description = "Des agents ont écrit en dix jours un système de prospection en sept étapes. Le travail n'a pas diminué pour autant: il s'est déplacé avant le code, et surtout après. Observer, alerter, reprendre la main, évaluer."
date = 2026-12-13T09:00:00+01:00
draft = true
author = "Meddy Menzikoff"
tags = ["IA", "Développement"]
+++

Le 30 novembre, j'ai ouvert un dépôt vide. Le 9 décembre, il contenait un système de prospection complet: sept étapes enchaînées, qui tournent chaque jour ouvré à 5 heures et déposent trois à cinq opportunités qualifiées dans Notion, pour mes deux structures. Rien n'est envoyé automatiquement, c'est moi qui décide de la suite.

Dix jours. Je n'ai presque rien tapé moi-même, des agents de code ont écrit l'essentiel.

On pourrait en conclure que l'automatisation est devenue simple. C'est la conclusion naturelle, et je comprends qu'on la tire: ce qu'on voit, c'est du code qui s'écrit tout seul. J'en tire la conclusion inverse. Le code a cessé d'être le goulot, et tout le reste est devenu visible.

**Le travail n'a pas diminué. Il s'est déplacé avant le code, et surtout après.**

## Le premier commit ne contenait pas de code

Il contenait un cahier des charges, et un document de décisions qui prime sur lui.

Quelle taille d'entreprise viser, et que faire quand l'effectif est inconnu, ce qui est fréquent chez les startups. Quels départements. Qui contacter: le dirigeant légal, ou le responsable du sujet ? J'ai changé d'avis là-dessus le dernier jour. Quel compte LinkedIn le système a le droit d'utiliser, et la réponse est jamais le mien.

Aucun agent ne pouvait trancher ça à ma place, parce qu'aucune de ces réponses n'est dans un modèle. Elles sont dans la tête de celui qui connaît son marché.

Je ne m'étends pas, j'ai déjà écrit sur cet amont: le besoin qui ne se recueille que [par la conversation](/posts/2026-09-06-le-tunnel-a-change-de-cote/), l'accès aux outils internes [que la démo ne montre jamais](/posts/2026-08-23-ce-que-la-demo-ne-peut-pas-montrer/), et le parcours [qu'on dessine](/posts/2026-08-02-agents-autonomes-lautonomie-nest-pas-une-fonctionnalite/) au lieu de le laisser au modèle.

C'est de l'autre côté que je veux aller. Celui dont on parle moins, parce qu'il commence quand la démo est finie.

## Une boîte vide ne dit rien

Chaque matin, le système remplit une boîte de réception. Un matin, elle sera vide.

Vide parce qu'aucune entreprise ne méritait mon attention ce jour-là, ou vide parce qu'une étape est tombée à 5 h 04 ? De là où je suis, les deux se ressemblent trait pour trait. Je l'ai écrit noir sur blanc dans la liste des points à régler avant la mise en service, et c'est le plus gênant de tous.

Les gens qui font tourner de grands systèmes connaissent ce piège depuis longtemps. Le chapitre que Google consacre à la supervision, dans son livre sur la fiabilité, distingue les erreurs explicites des erreurs implicites: une réponse marquée comme réussie, avec le mauvais contenu dedans. Un agent passe sa vie dans cette catégorie. Il ne plante pas. Il rend quelque chose de plausible.

Observer un agent, ce n'est donc pas vérifier qu'il a tourné. C'est pouvoir répondre à trois questions le lendemain: qu'a-t-il reçu, qu'a-t-il décidé, qu'a-t-il rendu. Les outils existent, et OpenTelemetry est en train de donner une forme commune à ces traces: une exécution d'agent, dessous chaque appel au modèle, dessous chaque appel d'outil.

Mais l'outil ne restitue que ce qu'on a pensé à produire. Dans mon système, chaque étape écrit ce qu'elle a retenu et ce qu'elle a écarté, avec la raison. Pas pour faire joli. Pour que la boîte vide ait une explication.

## Une alerte qui ne demande rien n'en est pas une

Le même chapitre contient une règle que je trouve plus utile que tous les tableaux de bord: chaque alerte doit appeler une action. Si personne n'a rien à faire en la recevant, elle ne prévient pas, elle fait du bruit.

J'en ai tiré trois choses.

D'abord, on alerte sur le symptôme. Que m'importe qu'un fournisseur ait répondu lentement, si mes fiches sont là à 5 h 20. Ce que je veux savoir, c'est que les fiches n'y sont pas.

Ensuite, le silence doit parler. La solution que j'envisage est une huitième étape, qui s'exécute quoi qu'il soit arrivé aux sept autres et écrit une ligne de bilan. Une ligne par jour: voilà ce qui distingue « rien à signaler » de « rien n'a tourné ».

Enfin, certaines limites ne préviennent pas, elles coupent. Chaque étape a un budget de temps et s'arrête trois minutes avant la limite de la plateforme, en écrivant ce qu'elle a déjà fait. Datadog, dans son rapport sur les systèmes d'IA en production, recommande exactement cela: des budgets qui forcent une boucle à se terminer. Le même rapport relève que 5 % des appels aux modèles échouaient en février, dont 60 % pour dépassement de quota. Ce chiffre vient de leurs propres clients, mais il rappelle une chose simple: la panne la plus fréquente d'un agent n'a rien d'intelligent.

Et il y a l'alerte la plus bête de toutes: l'argent. Mon plafond chez un fournisseur de collecte était de 19 dollars par mois. Le système en consomme entre 25 et 40. Sans ce calcul, il se serait arrêté vers le quinze du mois, en silence.

## Reprendre la main

Une alerte suppose que quelqu'un puisse agir. Relancer une étape sans rejouer les six autres. Couper la planification le temps de comprendre. Retrouver ce que l'étape fautive a reçu ce matin-là.

C'est là qu'une plateforme d'exécution rend service, et c'est en partie pour ça que j'ai construit [HollowHost](/projets/hollowhost/). Chaque exécution y laisse une trace, avec son statut, sa durée, son coût et ses logs. Un échec déclenche un e-mail. Une étape ne tourne jamais deux fois en parallèle, et aucune ne dépasse quinze minutes. Ce sont des garde-fous que je n'ai pas eu à écrire.

Mais je préfère être précis sur ce qu'elle ne fait pas. Elle me dit qu'une étape a échoué. Elle ne me dira jamais que les cinq fiches du matin étaient médiocres.

## Évaluer sans fin

C'est la partie que presque tout le monde saute.

LangChain a interrogé 1 340 professionnels fin 2025. 89 % déclarent une forme d'observabilité sur leurs agents. 52 % évaluent leurs résultats hors production, 37 % en production. L'éditeur vend un outil d'observabilité et son échantillon s'est choisi lui-même, mais l'écart est parlant: **on regarde bien plus qu'on ne mesure.**

Anthropic, dans un article sur l'évaluation des agents, donne un calcul qui remet les idées en place. Un agent qui réussit trois fois sur quatre a 42 % de chances de réussir trois fois de suite. Et un conseil sans aucune technologie dedans: lisez les transcriptions. Chaque semaine. Rien ne remplace quelqu'un du métier qui lit ce que l'agent a réellement produit.

Dans mon système, cette lecture a une place prévue. Chaque fiche que je rejette ou que je valide est relue le lendemain par la première étape. À partir de trois rejets qui vont dans le même sens, elle propose une règle. Elle la propose seulement: une règle n'entre en vigueur que si je l'active, son poids est plafonné, et les règles de départ ne sont pas modifiables par la boucle.

Un système qui apprend de mes retours, oui. Un système qui réécrit seul ses critères pendant que je dors, non.

Il faut y ajouter une raison qui ne dépend pas de moi. [Le modèle peut changer sans prévenir](/posts/2026-12-06-on-ne-peut-pas-savoir/). Ce qui passait en novembre peut ne plus passer en janvier, sans qu'une ligne de mon code ait bougé. Seule une évaluation qui tourne en continu le verra.

## Ce qui reste quand le code est gratuit

Je ne regrette pas le temps où il fallait trois mois pour écrire ces sept étapes. Dix jours, c'est mieux, et je recommencerai.

Mais sur ces dix jours, le code n'a jamais été ce qui me retenait. Ce qui m'a retenu, c'est de décider qui contacter, ce qu'une boîte vide doit vouloir dire, à quel moment me réveiller, et ce que le système a le droit d'apprendre sans moi.

À l'heure où j'écris, il tourne encore sur ma machine. La mise en production est prête, et la liste de ce qu'il reste à trancher avant de l'activer ne contient pas une seule ligne de code.

## Sources

- [Google, *Site Reliability Engineering*, chapitre 6: « Monitoring Distributed Systems »](https://sre.google/sre-book/monitoring-distributed-systems/) — les quatre signaux d'or, l'erreur implicite, et la règle selon laquelle chaque alerte doit appeler une action.
- [Anthropic, « Demystifying evals for AI agents »](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — janvier 2026: la place de la surveillance en production, le calcul des essais consécutifs, et le conseil de lire les transcriptions.
- [OpenTelemetry, « Inside the LLM Call: GenAI Observability with OpenTelemetry »](https://opentelemetry.io/blog/2026/genai-observability/) — la forme d'une trace d'agent. Les conventions sont encore en cours de développement.
- [LangChain, « State of Agent Engineering »](https://www.langchain.com/2026-state-of-agent-engineering) — 1 340 réponses, enquête de fin 2025. Source d'éditeur, échantillon auto-sélectionné.
- [Datadog, « State of AI Engineering »](https://www.datadoghq.com/state-of-ai-engineering/) — 2026: taux d'erreur des appels aux modèles et recommandation de budgets. Données issues des clients de l'éditeur.
- [Étude de cas HollowHost](/projets/hollowhost/) — la plateforme sur laquelle ce système sera déployé.
