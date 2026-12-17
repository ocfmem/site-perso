+++
title = "What are you building? #1: a mixing teacher"
description = "A REAPER extension that reads my session, measures every track and explains mixing and mastering to me without ever touching my settings. First episode of a short series on the toys I build for myself."
slug = "2026-12-17-what-are-you-building-1-a-mixing-teacher"
date = 2026-12-17T10:30:00+01:00
draft = false
author = "Meddy Menzikoff"
ogImage = "/img/prof-de-mixage-ia-reaper-og.jpg"
tags = ["What are you building?", "AI", "Music"]
+++

I have been trying my hand at mixing for years. Not the DJ kind, where you blend one track into the next: the kind where you balance the tracks of a song, instrument by instrument, and then master the whole thing. Without much success.

So I built myself a teacher.

It is a chat window inside REAPER, connected to a model that reads the actual state of my project. I ask a question, it looks at my session, it explains. It never touches my settings: I am the one turning the knobs.

**The goal is not to have someone mix for me. It is to understand what I hear, why I hear it and how to change it.**

<img src="/img/prof-de-mixage-ia-reaper.webp" alt="The AI mixing teacher inside REAPER: tracks and mixer on the left, on the right the chat window where the teacher explains the snare measurements, with the master spectrum below" width="2000" height="1467" loading="lazy" decoding="async" style="height:auto">

## It looks over my shoulder

I used to take screenshots of my effects and paste them into an assistant. It was slow, and the assistant only ever saw part of the problem.

The teacher reads the project directly. With each question it receives an overview: the tracks, the volumes, the pans, the routing, the names of the effects. Then it fetches the detail it needs by itself, with a tool: the settings of the snare compressor if the question is about the snare, not those of the twelve other tracks.

Under each answer, a line says what it looked at. I know what it is relying on.

For mastering, it reads the full state of Ozone 11: the order of the modules, all their settings, what the Master Assistant chose. That state is a compressed block of close to 800 KB, which the extension decodes before handing it to the model. This is what lets it explain what each module is for and how to set it, instead of reciting the manual.

## It hears nothing, so it measures

A model does not hear music. So I give it numbers.

When I tick "Audio analysis", the extension puts a small metering plugin at the end of the chain on every track and on the master. It does not alter the sound, and it is removed as soon as I untick the box. I play the passage that puzzles me, and over the last ten seconds it records: peaks, average level, LUFS, stereo correlation, the share of signal on the sides, and the spectrum split into 60 bands.

Those spectra are what the teacher uses to compare tracks with one another. It sees that the bass and the kick sit in the same range, that a piano carries useless low end, that a song is almost entirely mono. It tells me where to put a high-pass filter, where a low-pass, which track is taking another one's place.

Here too, it decides for itself when to look at the measurements: when the question is about the sound.

## It does not rely on the model alone

I did not want a teacher that improvises. Before writing the first line of code, I put together a body of reference material from freely accessible content: the documentation for REAPER and its effects, iZotope's video courses on mastering, the normalisation rules published by Spotify, the loudness measurement standard, and around thirty articles on mixing hip-hop and electronic music, the two genres I make.

I drew guidelines from it, and noted how reliable each one is. Spotify's -14 LUFS target is official. The actual level of commercial hip-hop releases, between -10 and -7, comes from blogs that do not agree with each other. The teacher is instructed to explain that trade-off rather than impose a number.

These are starting points to check against reference tracks, not rules.

## What it does not do

It does not act. It does not hear music the way we do and has no artistic opinion. If I like the way my snare hits, it has nothing to say about that: it can only tell me whether it causes a technical problem for the rest of the mix.

It does not see automation either, or effects placed on items, or the internal state of third-party plugins other than Ozone.

## Under the hood

The script running in REAPER is written in Lua, and REAPER's Lua cannot make network calls. So it writes the question to a file, starts a small Python process that decodes Ozone, formats the project and calls the model, then reads the answer back as it streams in.

The model is chosen in the settings: Anthropic, OpenAI, Google Gemini, or a local model. The metering plugin is a JSFX, REAPER's scripted effect format.

The tests run the real script against a fake REAPER and a fake model server. It is a toy, but a toy I can change without breaking it.

## What it changes

You can hear the result. Between the songs I mixed and mastered before this tool and the ones I made with it, the difference is clear. It is no match for the work of an experienced sound engineer. At my level, it is enough to release my own tracks.

There are plenty of faults to find with AI, and [I do not hold back](/en/posts/2026-12-06-there-is-no-way-to-know/). It is still a wonderful time to get better at the things we love. I had not seen an opening like this since the arrival of the Internet, when a simple search started giving access to tons of documents.

I am going to try to turn this into a short series: the toys I have built for myself, entirely outside my usual work. In the hope that it inspires those reading me over the holidays.

## Sources

- [ReaScript API](https://www.reaper.fm/sdk/reascript/reascripthelp.html) — the official reference for the functions that read a REAPER project.
- [ReaEffects Guide](https://www.reaper.fm/guides/ReaEffectsGuide.pdf) — the official guide to the effects shipped with REAPER.
- [iZotope, "Are You Listening?"](https://www.izotope.com/en/lp/are-you-listening) — Jonathan Wyner's free video series on mastering.
- [Spotify, loudness normalization](https://support.spotify.com/artists/article/loudness-normalization/) — the official source for the -14 LUFS target.
