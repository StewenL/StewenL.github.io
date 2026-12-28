---
title: "Crow's Nest"
categories: [Group Projects]
image:
  path: assets/post_data/crows-nest/crows-gameplay.gif
description: A two player co-op ship game made in Unreal Engine with a multidisciplinary team during my first year at BUaS.
skills: [Group, Unreal Engine, Blueprints, C++]
show_on_home_page: true
start_date: 2024-04-17
end_date: 2024-06-12
---

## Overview

Over the course of 8 weeks, I worked in a team of 13 programmers, designers, and artists to make Crow's Nest, a local co-op game in Unreal Engine. Two players run around on the deck of the same ship, where they steer, fire the cannons, repair holes and fight off enemies while looking for treasure. The concept was based on an existing game, Lovers in a Dangerous Spacetime. Alongside the team work, each programmer also had their own research topic to bring into the game, and mine was fog as a post-process. I was able to learn how to work with other disciplines, how to use Unreal Engine for gameplay, UI and materials, and it was great to see people enjoy our game at the play-day on campus!

[**Click here to check out the game on itch.io.**](https://buas.itch.io/team-chili)

## General Takeaways From the Project

As it was everyone's first multidisciplinary project, there were a lot of early growing pains as we all learned how to work together. Our initial pitch went very poorly and it took a big hit on everyone's morale. I had some doubts about our direction and the presentation beforehand, but I didn't push hard enough to explain why. My biggest learning there was to be more assertive when I think that something is off, as there's the chance it could have made the difference. My teammates told me the same in our first peer review: they valued what I had to say, and wanted to hear it more often. I worked on this for the rest of the block, and by the second review they agreed that I had improved. The communication of the whole team grew a lot as well, and by the end we were functioning really well together.

Another experience that will stick with me is learning what to do when I get stuck. I tend to try to fix things by myself for too long before I reach out. With my fog, I spent a day or two on a bug that was solved soon after I walked through it with a teammate. When I later got stuck on the mini-map, I handled it differently and worked on other features in the meantime. I stayed productive for the team, and the time away from it helped me find the solution.

## Technical Decisions

Below, I will go over: the what, the why, and my learnings. Starting with an in-depth look at one feature, and ending with a high-level view of the rest of the things I worked on.

### Fog as a Post-Process

![fog](../assets/post_data/crows-nest/fog-example.gif)
*The final fog, rolling in around the edges of the screen.*

**What does the fog do?** It is a post-process material that blends fog over the edges of the screen, while keeping the area around the ship clear. The fog stays in place in the world as the ship sails through it, and the artists and designers can adjust how strong it is with a slider in the editor.

I started by looking into how others approach it, with videos on [cheap depth-based fog](https://www.youtube.com/watch?v=7TXe1rgpW2c) and [more advanced volumetric fog](https://www.youtube.com/watch?v=xNc1pJ9-L4o), and [a paper on fog as a post-process](https://cs.gmu.edu/~jchen/cs662/fog.pdf). The basic idea is quite simple: the further away something is from the camera, the more fog you blend over it. Adding a noise texture that moves over time then makes it look less flat.

My first version did exactly that, using the distance between the camera and the world together with a Perlin noise texture. It looked pretty good, but when I reviewed it with one of our artists, the feedback was that it covered too much of the screen. That makes sense, as our game is viewed from the top down and players need to see what is happening around their ship.

![first-fog](../assets/post_data/crows-nest/fog-first.png)
*The first version of the fog.*

**Clearing the center of the screen.** To keep the play area visible, I used a `SphereMask` that fades the fog out towards the center. This is where I got stuck, as the clear area was not actually in the center of the screen. After going through the nodes step by step with a teammate, we found that the problem was in how I was calculating the pixel position. We switched to the `ViewportUV`, which always goes from 0 to 1, so the center is simply (0.5, 0.5). This did turn the circle into an ellipse, since both axes go from 0 to 1 while the screen is wider than it is tall. I didn't mind that, so I kept it in.

![broken-fog](../assets/post_data/crows-nest/fog-broken.png)
*The off-center mask using the pixel position.*
![fixed-fog](../assets/post_data/crows-nest/fog-fixed.png)
*The fixed version using the viewport UVs.*

**Making it move with the world.** The last issue was that the fog texture did not scroll when the player moved. To achieve the slow rolling fog effect, I took the absolute world position of the camera and divided it by a value that exceeded the level size (larger or smaller for the speed of scrolling). This was then input as the texcoord.

![rolling-fog](../assets/post_data/crows-nest/rolling-fog.gif)
*The fog scrolling as the ship moves through the world.*

Overall, the final effect is simpler than what I had in mind at the start. My original pitch had fog that would part around ships, and areas with thicker fog as an obstacle. I didn't make much progress in the first weeks, and the longer I left it, the harder it became to start. I even considered switching to water simulation at one point. Still, I'm glad that I stuck with it. My takeaway for a next research project is to spend more time on a proper plan at the start, instead of simply diving in, so that I have a clear idea of what the next step is.

### More Features and Challenges Summarized

- **Mini-map:** I noticed early on that our design didn't include a mini-map, and convinced the designers that it was important for navigation. Later on, I took over the task when a teammate got blocked on it. It scrolls over a texture of the level based on the player's position, and shows the enemies as icons.
- **Stations:** I created a system that generalized the station class and allowed players to interact with stations on the ship.
- **Ship health:** The designers wanted holes to appear in the ship as it lost health, but were confused about when holes should appear. I suggested to make it so that a hole appears instantly on the first hit and another for every X hp after that, until a 30 hp minimum. This gave players more room to recover when they are close to losing as you couldn't get a hole at 10hp and instantly die.
- **Tools for designers:** For our treasure chest event, I made a spawn system where designers can add an enemy to a list, pick its type and drag its position around in the editor.
- **Camera:** I added a look-ahead that moves the camera in the direction that the ship is sailing. It scales with the speed of the ship, so the camera is centered again when you stop. I also made a trigger that moves the camera to a point of interest when the players enter an area.
- **Particle effects:** We had a gap in this area and I wanted to learn something new, so I made effects such as the wake behind the ship using Unreal's Niagara system. The team liked it, and similar effects ended up being used in multiple places in the game.
