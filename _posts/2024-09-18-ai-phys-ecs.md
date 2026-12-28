---
title: "Custom Navmesh Pathfinding and 2D Physics with an ECS"
categories: [Solo Projects]
image:
  path: assets/post_data/ai-phys-ecs/ai-phys-showcase.gif
description: Navigation and physics systems built on top of an existing C++ ECS engine, developed during my second year at BUaS.
skills: [Solo, C++, AI, Physics, ECS]
show_on_home_page: true
start_date: 2024-07-24
end_date: 2024-09-18
---

## Overview

Over the course of 8 weeks, I built a custom navigation system and 2D physics system in C++, along with a small demo game that uses both. We started from an existing engine called BEE, which already came with an entity component system (ECS). The final demo is shown in the gif above! This block, I was able to take my pathfinding from a simple graph to a full navmesh, write my own collision detection and resolution, and learn how to work with an ECS. I also really enjoyed thinking about how to design code that is simple for others to use!

## General Takeaways From the Project

This block was the first time I *really* thought about the person that might have to use my code. My earlier projects were small, and it had never really crossed my mind that someone else might have to work with what I wrote. This time I had to separate the engine from the game, so for everything I made I had to ask myself: does the user need to know about this? It made me change quite a few things to be simpler and easier to read. Most of it did come at the end though, when I went back over my code. In future projects, I want to set aside time for this every week, so that I can use what I learn while I'm still writing the code.

Another experience that will stick with me is that it's best to just start. In the first week, the project looked like a huge amount of work, so I put it off. Once I finally began, it was not nearly as difficult as I had imagined. From then on I tried to dive in and experiment first, without the pressure of getting it right. It did mean that I had to clean up some messy code afterwards, but I would have had to do that either way, and it's a lot easier to improve something that already works.

## Technical Decisions

Below, I will go over: the what, the why, and my learnings. Starting with an in-depth look at one feature, and ending with a high-level view of the rest of the things I worked on.

### Pathfinding on a Navmesh

![pathfinding](../assets/post_data/ai-phys-ecs/pathfinding-debug.gif)
*Agents following their path towards the player.*

**What does the navigation system do?** It takes the boundaries and obstacles of a level, and turns the walkable area into a navmesh. Agents can then use this to find a path to the player and follow it. As a user, you only have to create the system with your level and how often it should update, the rest is handled for you. I'll break down how it works below.

**From a level to a graph.** The first step is to clean up the geometry. I used the Clipper2 library to merge all of the boundaries and all of the obstacles, and then subtract one from the other. What remains is the walkable area, with holes where the obstacles are. The CDT library then divides that area up into triangles. Finally, I turn those triangles into a graph: the center of each triangle is a point, and it is connected to the centers of its neighbors.

![alt text](../assets/post_data/ai-phys-ecs/debug-graph.png)
*Debug view of the triangulated level, with the graph and a path drawn on top.*

**Finding a path.** On this graph I run the A* algorithm, which explores the points that seem the most promising first, based on the distance traveled so far and an estimate of how much there is left to travel. I store the connections in an `unordered_map`, an approach I learned from Red Blob Games. The key is the point that you are at, and the value is a list of the points that you can go to from there. As this lookup happens for every point that gets explored, it was important for it to be fast.

**Following the path.** This was the part that I struggled with the most. An agent can get pushed around by the player and other agents, so it can't simply move from point to point. Instead, I first look for the closest position to the agent on its path. From there, I look a fixed distance further along the path, and that becomes the point that the agent moves towards.

I knew that my math was correct, but my loop had turned into a pile of if checks that I wasn't happy with, and I spent too long on it by myself. In the end, I asked a classmate how he had structured his, and I was able to fix mine quickly after that. Give the code a quick read, and I'll explain it below.

```cpp
// Calculate attraction point.
float target_distance = agent.path_spacing + distance_traveled;
for (int i = start; i < agent.path.size() - 1; i++)
{
    float segment_length = glm::distance(agent.path[i], agent.path[i + 1]);
    if (segment_length > target_distance)
    {
        glm::vec2 direction = glm::normalize(agent.path[i + 1] - agent.path[i]);
        agent.attraction = glm::vec3(agent.path[i] + (direction * target_distance), 0.0f);
        break;
    }
    else
    {
        target_distance -= segment_length;
    }

    if (i == agent.path.size() - 2)
    {
        agent.attraction = glm::vec3(agent.path[i + 1], 0.0f);
    }
}
```

At this point, `start` is the segment of the path that the agent is closest to, and `distance_traveled` is how far along that segment it is. If the distance I'm looking for fits within the segment, the attraction point is somewhere on it. If not, I subtract the length of the segment and continue with the next one. When there is no path left, the agent simply moves to the end.

### Other Learnings

- **Collision resolution:** I wrote the detection between disks and between disks and polygons, and learned the math for the resolution from material by Newcastle University. A classmate had a really nice way of organizing his body types, so I adopted it in mine. Dynamic bodies respond to everything, static ones never move, and when two different types collide, the lower one in the hierarchy acts as if it can't be pushed.
- **Fixed timestep:** The navigation updates 10 times per second and the physics 50 times. I based this on *Fix Your Timestep!* by Glenn Fiedler. Since the game updates more often than the physics, I also added a function to check if there has been a new physics step, so that the game never reacts to old collisions.
- **Custom collision handling:** Each physics body stores its collisions, along with which two entities were involved in. The game can then decide for itself what should happen. This is how a bullet bounces off a wall once, and destroys an agent when it hits one, without the physics system having to know what a bullet is.
- **Const correctness:** Clang-Tidy told me to make my integration functions `const`, which felt wrong to me as they do change data. After reading up on it, I learned that `const` is about whether the object itself changes from the outside perspective. My functions change the bodies in the ECS, but not the physics system.
