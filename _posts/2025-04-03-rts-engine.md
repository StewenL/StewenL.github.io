---
title: "Custom RTS Engine"
categories: [Group Projects]
image:
  path: assets/post_data/rts-engine/combat_showcase.gif
description: A custom engine developed in a team of 7 programmers during my second year at BUaS.
skills: [Group, Custom Engine, C++]
show_on_home_page: true
start_date: 2025-02-06
end_date: 2025-04-03
---

## Overview

Over the course of the 8 weeks, my group was tasked with creating a custom RTS engine that supported builds for PC and Switch. We had a basic starting point given to us from the lecturers but, most prominently, had to implement the cross platform support and gameplay from scratch. This was a challenging but satisfying block for me, I was able to learn to work in a team of programmers using Agile planning, how to use the switch dev-kit with my work on our input system, creating gameplay for the demo showcases, and I also enjoyed exploring formation algorithms for the units!

## General Takeaways From the Project

This was my first experience working in a team with just Programmers. We used Agile as our planning system and I enjoyed the process. With planning in mind, my biggest learning there was to not be afraid to have an imperfect plan. It's something that always gets better over time through the mistakes that you reflect on in retrospectives, or whatever moment you take to review. It's most important to be decisive and clear so that you can move forward, make your mistakes, identify them, and improve.

Another experience that will stick with me was the importance of keeping our task board up to date. On some sprints where this was not a priority, it became really difficult to understand what everyone was doing and, for me personally, was quite demotivating. I put forward a suggestion during one of our reviews to make a team effort in improving this, and the effect was almost immediately felt that sprint. This also gave me confidence to speak up and share improvement points on group work down the line.

## Technical Decisions

Below, I will go over: the what, the why, and my learnings. Starting with an in-depth look at one feature, and ending with a high-level view of the rest of the things I worked on.

### Formation Behavior

![formation-selection](../assets/post_data/rts-engine/formation_selection_showcase.gif)
*Demo of the formation changing size based on the player's selection.*

**What does the formation class do?** The formation class handles the calculation and upkeep of the positions that units need to move to, to maintain a certain shape. Units can be added dynamically and the formation will recalculate according to the new amount of units.

Below is my `AssignSlots()` function. I wanted to discuss this as I think it was a fun algorithm to implement. I discovered it after researching about formation algorithms in a [GDC talk from 2014](https://gdcvault.com/play/1020832/The-Simplest-AI-Trick-in)—Specifically the section from Cloderic Mars—for finding which unit should move to which organized slot in an unorganized group.

According to him, greedy won't work as units will consistently path into each other, and an optimal algorithm that calculates each route would be very complex—as one would imagine.

He proposed a simple solution that I quite liked: The general concept is that you order the target positions (slots) and split them into layers from front to back, and right to left. When you do the same with the unit positions, you can simply assign the Nth to the Nth and all is well in the world.

Give the code a quick read, and I'll explain some work I did with figuring out the time complexity below it.

```cpp
void Formation::AssignSlots()
{
    if (m_slots.empty())
        return;

    std::multimap<float, entt::entity> unitsByHeight;
    std::multimap<float, entt::entity> unitsInRow;

    for (std::int32_t y = 0; y < GetUnitCount(); ++y)
    {
        const auto& unitID = GetUnitByIndex(y);
        const auto& pos3D = Engine.ECS().Registry.get<Transform>(unitID).GetTranslation();
        const glm::vec2& unitPos{pos3D.x, pos3D.z};

        // Get the relative position to the Formation.
        const auto relativePosition = GetRelativePosition(unitPos);

        // Sort all units in order of relative Y-value (if they are in range).
        unitsByHeight.insert(std::make_pair(-relativePosition.y, unitID));
    }

    for (std::int32_t y = 0; y < m_rows; ++y)
    {
        while (static_cast<std::int32_t>(unitsInRow.size()) < m_columns && !unitsByHeight.empty())
        {
            // Pop the next Unit.
            const auto& begin = unitsByHeight.begin();
            const auto unitID = begin->second;
            unitsByHeight.erase(begin);

            const auto& pos3D = Engine.ECS().Registry.get<Transform>(unitID).GetTranslation();
            const glm::vec2 unitPos{pos3D.x, pos3D.z};

            // Get the relative position to the Formation.
            const auto& relativePosition = GetRelativePosition(unitPos);

            // Assign units to this row in order of relative X-value.
            unitsInRow.insert(std::make_pair(relativePosition.x, unitID));
        }

        // Row size changes as it loops over so we save the initial size.
        for (std::int32_t x = 0, initialSize = static_cast<std::int32_t>(unitsInRow.size()); x < initialSize; ++x)
        {
            // Pop the next Unit.
            const auto& begin = unitsInRow.begin();
            const auto unitID = begin->second;
            unitsInRow.erase(begin);

            // Calculate the slot index for this Unit.
            const auto& slotIndex = ((y * m_columns) + x);

            // Assign units to slots in the row by order of X-value.
            AssignUnitToSlot(unitID, slotIndex);
        }
    }
}
```

Overall, I calculated the time complexity to be `Nlog(N)`. This was mainly affected by the sort that needed to be done. One consideration I had at the time was that a vector sorted once at the end after insertion might be better than the multimap. Though, I saw that it did not change the time complexity and kept it the same.

Though, as of writing this, I was curious if this really was the better choice and took a deeper look into it. I can now see that while the time complexity would remain the same, the vector is far better suited for the task. It stores the elements back to back in memory and I do not benefit from multimap's strengths in an ever-changing sorted collection. I think at the time, I just liked that the multimap just did the sorting for you.

### More Features and Challenges Summarized

- **Keeping the formation class focused:** The formation only decides where units should stand, while the movement itself was handled by a teammate's system. Keeping that split clear made the API simple: you manage which units are in the formation, and ask it where they need to go. I also added a static `CreateFormation()` function that sets up the entity with all of its components, so that a formation could easily be created from anywhere in the engine or demo.
- **Combat with components:** When a unit attacks, the attack gets queued in an `Attacking` component on that unit. The component stores the attacks, but also acts as a flag for the combat system, which resolves them and then removes it. This fit really well with the ECS, as the system only has to look at the entities that are actually attacking.
- **Unit selection:** I made a system that lets the player click and drag over an area to turn the units inside of it into a formation. While testing it before my pull request, I noticed that the new formation wasn't placed at the center of the selected units. It turned out that I was converting the position from a `vec3` to a `vec2` incorrectly. It was a good reminder to test early, while the code is still fresh in my mind.
- **State machine for the demo:** Each part of the game loop is its own class, and its `Update()` returns either the next state or a `nullptr` to stay in the current one. This kept the demo code organized, and adding a new menu or scenario only meant creating a new child class.
- **Input on the Switch:** I was so focused on getting the Switch controls to work that I overlooked how they fit into the rest of the engine. After feedback from a teammate, I restructured them to match our other cross-platform code: a single header, with a separate cpp file for each platform. It made it clear which code belonged to which platform, and my teammates could use it the same way as the rest of our input.
- **Tracking the game state with events:** For the demo I made a `Clerk` class, which keeps count of the units, buildings and resources of each player. Other systems send out an event when something changes, and the right clerk updates itself. I would have liked to make it general enough for the engine, but as it was late in the last sprint, it stayed in the demo.

## Full Gameplay Showcase

[Click here to watch the showcase on Youtube.](https://www.youtube.com/watch?v=N8P9ODv35rA)
