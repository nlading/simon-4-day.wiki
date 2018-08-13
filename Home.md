# Description

---

Simon is a simple game that requires the player to remember and repeat and increasingly long series of commands. Often these commands are similar and repetitive. This project is intended to examine the psychology behind its mechanics and the break the game’s design into pieces identifying why components were and weren’t included.

# Contents

---

[Milestones](https://www.notion.so/4171e57f938340cdb469bc08d5ff090f)

# Background & Research

---

Memory games have likely been around since man first achieved the virtue of free time. The first iteration of an interactive product following the rules of Simon was released in 1974 by Atari, in the form of a stand-up, cabinet game called “Touch-Me”. Gameplay consisted of the same core features of Milton-Bradley's version of Simon you can buy today. A user is presented with four buttons they can press when playing. During a game, the computer devises an ever increasing sequence of button presses that the user must remember and repeat to continue playing. 

[Touch-Me - Arcade by Atari](https://www.arcade-museum.com/game_detail.php?game_id=12694)

For a bit of perspective, Touch-me did not entirely count as a "video game" as it did not display its game information in the . Pong, which is widely regarded as the first successful video game, had a soft release in 1972 but did not see a wide release until 1975. In 1971, Intel's 4004 microprocessor was released to the public, ushering in the age of digital electronics and allowing engineers to design products predominately with software rather than all hardware. Pinball machines, which were very much in vogue in the 1970's, were quick to take to the new technology and the new features digital processors could provide. Thus, as is often the case with technology, despite being brand new, Touch-me was already outdated. 

[Pong-Story : Main page](http://www.pong-story.com/intro.htm)

Atari was not left completely in the dark during this microprocessor age, however. In 1974 they released Touch Me (unhyphenated), a handheld version of their original stand-up cabinet. Soon after its release, Touch Me saw copycat designs come to market, such as Milton-Bradley and Ralph Baer's Simon, being the most popular, as well as the Tandy Pocket Repeat. Despite these many copy cats attempts to woo me, however, I always found Little Caesar's Brain Teaser as my favorite iteration. Mostly because I was good enough to always get a free soda or crazy bread with my hot & ready pizza.

[Touch Me (arcade game) - Wikipedia](https://en.wikipedia.org/wiki/Touch_Me_(arcade_game))

All of the games were designed with similar game mechanics. Four buttons, paired with four lights, comprised the entirety of the gaming interface. The basic rules are to follow the sequence of flashing lights by pressing the corresponding colored buttons. Each light is accompanied by one of four different electronic tones. Round one begins with a single tone that the player must repeat. Each round the sequence increases by one button press. If the player guesses a button press incorrectly at any time, or takes too long to make a selection, the game is over. 

[](https://www.notion.so/afaebd5abc5d49e6a0de3826905ff6bd#482089d7f4184a699d4a7af2cebe4d8f)

[](https://www.notion.so/afaebd5abc5d49e6a0de3826905ff6bd#3b1e9035896d46c1991e2509e7ddba99)

[](https://www.notion.so/afaebd5abc5d49e6a0de3826905ff6bd#1afd0418dcfb4349aa50303552953477)

# Design Goals

---

The goal of this project is to explore what design aspects create the game Simon and gain a better understanding why they were used. To do this, I will create versions of Simon in both software and hardware to evaluate the entire design process, excluding fabrication and production of course. By creating the game in software I can create multiple versions of the game, with multiple design choices that may be difficult to replicate in hardware. By creating the game in hardware I can explore the designs of portability and ergonomics that created the large amount of interest in the game in the first place. In the end, I will produce a functioning hardware implementation of Simon. Whether it will have a nice case and polished decals remains to be seen.

# Design Requirements

---

The design requirements for a basic implementation are as follows:

1. The user must be able to interact with buttons. Each button must be a unique color from the rest
2. Each button must have a unique tone played when the button selected by both the computer and the player
3. The computer must be able to begin a game with a single sequence item, every time. 
4. The computer must recognize when the player has successfully recreated the sequence and end the game once the player has entered a single incorrect entry or after a certain period of player inactivity
5. The game must be able to communicate significant events to the player: when a game has begun, when a player has lost the game, what the high score is

# Design Repo

---

[Software V0.0](https://www.notion.so/1bd512dd26db41ab9263eacb82941282)

[Software V1.0](https://www.notion.so/5824bc1ac6954b3d8fc4ef35d88421dd)

[Hardware 1 - Arduino](https://www.notion.so/4013bfd5b5a346aab42b084d06a15148)