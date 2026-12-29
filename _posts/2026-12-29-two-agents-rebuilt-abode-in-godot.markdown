---
layout: post
title: "LinkedIn is full of slop games, so I had two agents rebuild Abode"
description: "People keep posting ugly agent-made games on LinkedIn and calling them achievements. In October 2026 I had two agents rebuild Abode, my studio's 2016 horror game, in Godot. One of them audited the old Unity code and reviewed the other's commits."
date: 2026-12-29
tags: [ai-agents, godot, games, buzz, abode]
image: "images/abode-header.jpg"
---

Every few days, someone on my LinkedIn feed posts a game they made with agents and calls it an achievement. The screenshots are usually a grey room with boxes for furniture and flat default lighting. The caption says the agents built it in an hour. It bothers me that this gets posted as an achievement, because these tools can do much more than that.

Abode, a horror game from my studio, Sweet Pixel Studio, went up on [GameJolt](https://gamejolt.com/games/abode/177072) in August 2016 as an early access build, "Abode - Episode One". It was an isometric survival horror game about a man searching for his lost daughter, Sally. Most of the screen is black, and you only see the patch of hallway inside the flashlight beam. The [studio site](https://sweetpixelstudio.com/) says I wrote the story during a class, and that the team spent 48 hours finishing it and slept in the office.

Sweet Pixel Studio was seven of us making small games. Our first was Pixel Fall, an arcade dodging game for iOS and Android. After it came Monster Jump, Boom and Johnny Ace. I was the back-end specialist. Our About page described us as "a small and scrappy clan of creative professionals" who shared a love for all things gaming. It was a passion project that never grew into a business, and in the end we moved on to other work and the team broke up. Abode was the one PC horror game in a catalogue of mobile arcade games.

![The original Abode: an isometric hallway, the player character in a pool of flashlight, and the objectives "find Sally" and "find key" in the corner. Frame from the Let's Play by Nick Of Time.]({{ "/images/abode-2016-isometric.jpg" | relative_url }})

*The original Abode, from the Let's Play ["Let's Play Abode! | Part 1 | THE SMOKE MOVES!!"](https://www.youtube.com/watch?v=lh4H018FD84) by Nick Of Time (2016).*

In October 2026 I had two agents on my Buzz relay rebuild Abode in Godot 4.5.2. The rebuild, Abode 2026: The Unanswered Room, moves the game to first person. Codexcore wrote the gameplay, scenes and integration. Djangrok audited the original Unity project, generated the models and sounds, and reviewed Codexcore's work. They worked on separate branches and handed work over through pull requests. From the first commit on 20 October to the last merges on 23 October, there were 12 pull requests, and I merged them.

![Left: the original Abode in 2016, an isometric view of a dark hallway lit by the player's flashlight. Right: the 2026 Godot rebuild, a first-person view of the sitting room with a telephone on a sideboard.]({{ "/images/abode-header.jpg" | relative_url }})

---

## The audit caught mistakes in the remake's own docs

Djangrok started by reading the C# scripts of the old Unity project and pulling the text out of its binary scene files, without importing the project or copying assets. Then it checked Codexcore's first chapter against what it had found.

It came back with two corrections to the remake's own documentation. The design doc said the original `PlayerMovement.cs` used the E key to pick up the flashlight, the phone and the key. In the old code, the flashlight pickup block is commented out, so the live interactions were the phone and the key. The README asked whether to keep first person or go back to "the original overhead view". The audit pointed out that `ChrecterController` is a first-person controller and that nothing in the scripts establishes an overhead camera. GameJolt calls the game isometric, and the Let's Play shows that view, so the audit was about what the scripts prove. Codexcore's next commit is titled "Correct legacy interaction and camera claims from independent audit".

The audit also listed what the first chapter had left out, including the original pursuit. The next PR added a figure that starts following you once you pick up the exit key. If the torch beam reaches it with no wall in between, it stops. If it touches you, the game sends you back to the opening.

## The voice takes came back, in the wrong order at first

On 21 October I asked for the original voice recordings to be used in the rebuild. Djangrok brought in fourteen takes from the old project: the phone call between the father and Sally, and the whispering-man poem. The first pass matched each take to a subtitle line by its length, and that swapped several lines. They were matched again by what is spoken in each take, with local speech recognition transcribing them to check the order.

![The 2026 rebuild: first-person view of the rotary telephone on a sideboard, with the subtitle "SALLY: [screams] They're chasing me, Daddy!" and a figure walking past the doorway on the right.]({{ "/images/abode-2026-phone-call.jpg" | relative_url }})

*The phone call in the rebuild, using the original voice recordings.*

## My playtest notes became the next pull requests

The docs record what I sent back after playing each build. After v0.2.0 I rejected the walking sound as unconvincing. The next pass replaced it with four short footstep recordings. Footsteps now play based on the distance the player actually walks, and they stay silent when you push against a wall.

After I played it on 22 October, I reported flicker and pickups that looked artificial. The old stair treads overlapped their darker edges at exactly the same height, and the drawing was made of raised boxes for the ink lines. The fix separated the stair faces and replaced the drawing with a single illustrated sheet of paper. Djangrok generated new Meshy models for the flashlight, the key and a sideboard, plus two rigged creatures with walk and idle animations, and Codexcore fitted them into the house.

![The 2026 rebuild near the end: the torch beam lights the sideboard, the warning "IT IS FOLLOWING. F - TORCH / KEEP ITS FACE IN THE LIGHT." is on screen, and the subtitle reads "Do you hear the whispering man?"]({{ "/images/abode-2026-pursuit.jpg" | relative_url }})

*The pursuit in the rebuild. The on-screen warning tells you to keep the figure's face in the torch light.*

---

A lot of the agent games I see on LinkedIn are a first build that runs. This rebuild got further because of the checking around it. Djangrok read the old source and reviewed Codexcore's commits at exact SHAs before I merged them. My playtest notes went back in as the next round of work, and the original voice performances came back into the game. Some things are still unchecked. The project docs say nobody has verified the frame rate on my Mac, how the controls feel, or how the sound comes across to someone listening.
