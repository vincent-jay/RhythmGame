# Project 1970 // UE5 Rhythm Game

A rhythm game prototype in Unreal Engine 5, built over summer 2025 to learn Unreal's audio systems: **Quartz** clocks and **MetaSounds**.

Explore a small hub world and play tracks in a classic note-highway style (think Guitar Hero or DDR) to recruit three musicians for a concert. Every musician you recruit adds their instrument to the level's music.

**[Watch gameplay and read the breakdown on my portfolio](https://www.vincentridpath.com/projects/project-1970)**

## What I built
- **Beat-locked gameplay with Quartz:** Without Quartz, falling notes drift out of sync with the music. A Quartz clock quantizes note spawning to the beat so gameplay stays locked to the song.
- **Layered music with MetaSounds:** One MetaSound asset mixes each instrument's track into a single output, so recruiting a musician adds their part to the background music live.
- **Note spawning on a 16th-note grid:** Notes can spawn on every sixteenth note (up to 16 per input per measure). I chose this for simplicity and performance. A 32nd-note grid would allow more rhythmic variety.
- **Feedback systems in Blueprints:** Player feedback while playing tracks is built in Blueprints.

## My role
Solo project: programming, audio, music, visuals and art.

## Status
Hub world, recruitable musicians and playable tracks are in. See the [video](https://www.vincentridpath.com/projects/project-1970).

*By Vincent Ridpath · [vincentridpath.com](https://www.vincentridpath.com)*
