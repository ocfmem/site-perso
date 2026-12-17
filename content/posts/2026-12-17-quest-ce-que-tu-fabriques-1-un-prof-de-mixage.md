+++
title = "Qu'est-ce que tu fabriques ? #1: un prof de mixage"
description = "Une extension pour REAPER qui lit ma session, mesure chaque piste et m'explique le mixage et le mastering sans jamais toucher à mes réglages. Premier épisode d'une petite série sur les jouets que je me fabrique."
date = 2026-12-17T10:30:00+01:00
draft = false
author = "Meddy Menzikoff"
ogImage = "/img/prof-de-mixage-ia-reaper-og.jpg"
tags = ["Qu'est-ce que tu fabriques ?", "IA", "Musique"]
+++

Ça fait des années que je m'essaye au mixage. Pas celui du DJ qui enchaîne des titres: celui qui consiste à équilibrer les pistes d'un morceau, instrument par instrument, puis à masteriser le tout. Sans grand succès.

Alors je me suis fabriqué un prof.

C'est une fenêtre de chat dans REAPER, reliée à un modèle qui lit l'état réel de mon projet. Je pose une question, il regarde ma session, il m'explique. Il ne touche jamais à mes réglages: c'est moi qui tourne les boutons.

**Le but n'est pas qu'on mixe à ma place. C'est que je comprenne ce que j'entends, pourquoi je l'entends et comment le changer.**

<img src="/img/prof-de-mixage-ia-reaper.webp" alt="Le prof de mixage IA dans REAPER: à gauche les pistes et la table de mixage, à droite la fenêtre de chat où le prof explique les mesures de la caisse claire, avec le spectre du master en dessous" width="2000" height="1467" loading="lazy" decoding="async" style="height:auto">

## Il regarde par-dessus mon épaule

Avant, je faisais des captures d'écran de mes effets et je les collais dans un assistant. C'était lent, et l'assistant ne voyait qu'un bout du problème.

Le prof, lui, lit le projet directement. À chaque question il reçoit une vue d'ensemble: les pistes, les volumes, les panoramiques, le routing, le nom des effets. Ensuite c'est lui qui va chercher le détail dont il a besoin, avec un outil: les réglages du compresseur de la caisse claire si la question porte sur la caisse claire, pas ceux des douze autres pistes.

Sous chaque réponse, une ligne dit ce qu'il a consulté. Je sais sur quoi il s'appuie.

Pour le mastering, il lit l'état complet d'Ozone 11: l'ordre des modules, tous leurs réglages, ce que le Master Assistant a choisi. Cet état est un bloc compressé de près de 800 Ko que l'extension décode avant de le présenter au modèle. C'est ce qui lui permet de m'expliquer à quoi sert chaque module et comment le régler, au lieu de me réciter la documentation.

## Il n'entend rien, alors il mesure

Un modèle n'entend pas la musique. Je lui donne donc des chiffres.

Quand je coche « Analyse audio », l'extension pose un petit plugin de mesure en fin de chaîne sur chaque piste et sur le master. Il ne modifie pas le son, et il est retiré dès que je décoche la case. Je lance la lecture du passage qui me pose question, et il relève sur les dix dernières secondes: les crêtes, le niveau moyen, le LUFS, la corrélation stéréo, la part de signal sur les côtés, et le spectre découpé en 60 bandes.

C'est avec ces spectres que le prof confronte les pistes entre elles. Il voit que la basse et le kick occupent la même zone, qu'un piano traîne du grave inutile, qu'un morceau est presque entièrement mono. Il me dit où poser un passe-haut, où un passe-bas, quelle piste prend la place d'une autre.

Là aussi, c'est lui qui décide de consulter les mesures, quand la question porte sur le son.

## Il ne s'appuie pas que sur le modèle

Je n'ai pas voulu d'un prof qui improvise. Avant d'écrire la première ligne de code, j'ai constitué une base documentaire à partir de contenus en accès libre: la documentation de REAPER et de ses effets, les cours vidéo d'iZotope sur le mastering, les règles de normalisation publiées par Spotify, la norme de mesure du loudness, et une trentaine d'articles sur le mixage du hip-hop et de l'électro, les deux genres que je pratique.

J'en ai tiré des repères, et j'ai noté pour chacun sa fiabilité. La cible de -14 LUFS de Spotify est officielle. Le niveau réel des sorties commerciales en hip-hop, entre -10 et -7, vient de blogs qui ne sont pas d'accord entre eux. Le prof a pour consigne d'expliquer ce compromis plutôt que d'imposer un chiffre.

Ce sont des points de départ à confronter à des morceaux de référence, pas des règles.

## Ce qu'il ne fait pas

Il n'agit pas. Il n'entend pas la musique comme nous et n'a aucun avis artistique. Si j'aime la façon dont ma caisse claire frappe, il n'a rien à y redire: il peut seulement me dire si elle pose un problème technique au reste du mix.

Il ne voit pas non plus l'automation, ni les effets posés sur les items, ni l'état interne des plugins tiers autres qu'Ozone.

## Sous le capot

Le script qui tourne dans REAPER est écrit en Lua, et le Lua de REAPER ne sait pas faire d'appels réseau. Il écrit donc la question dans un fichier, lance un petit processus Python qui décode Ozone, met le projet en forme et appelle le modèle, puis relit la réponse au fil de l'eau.

Le modèle se choisit dans les réglages: Anthropic, OpenAI, Google Gemini, ou un modèle local. Le plugin de mesure est un JSFX, le format d'effets scriptés de REAPER.

Les tests font tourner le vrai script face à un faux REAPER et à un faux serveur de modèle. C'est un jouet, mais un jouet que je peux modifier sans le casser.

## Ce que ça change

Le résultat s'entend. Entre les morceaux que j'ai mixés et masterisés avant cet outil et ceux que j'ai faits avec, la différence est nette. Ça ne vaut pas le travail d'un ingénieur du son expérimenté. À mon niveau, c'est suffisant pour sortir mes propres titres.

On peut trouver bien des défauts à l'IA, et [je ne m'en prive pas](/posts/2026-12-06-on-ne-peut-pas-savoir/). C'est quand même une époque formidable pour progresser dans ce qu'on aime. Je n'avais pas vu une telle ouverture depuis l'arrivée d'Internet, quand une simple recherche s'est mise à donner accès à des tonnes de documents.

Je vais essayer d'en faire une petite série: les jouets que je me suis fabriqués à titre personnel, totalement en dehors de mes activités habituelles. En espérant que ça inspire ceux qui me lisent pendant les fêtes.

## Sources

- [ReaScript API](https://www.reaper.fm/sdk/reascript/reascripthelp.html) — la référence officielle des fonctions qui permettent de lire un projet REAPER.
- [ReaEffects Guide](https://www.reaper.fm/guides/ReaEffectsGuide.pdf) — le guide officiel des effets fournis avec REAPER.
- [iZotope, « Are You Listening? »](https://www.izotope.com/en/lp/are-you-listening) — la série vidéo gratuite de Jonathan Wyner sur le mastering.
- [Spotify, normalisation du volume](https://support.spotify.com/artists/article/loudness-normalization/) — la source officielle de la cible à -14 LUFS.
