---
title: "Voxel Ray Tracer"
categories: [Solo Projects]
image:
  path: assets/post_data/voxel-tracer/tracer_gameplay.gif
description: A voxel ray tracer, and a small stealth game made with it, developed during my first year at BUaS.
skills: [Solo, C++, Rendering]
show_on_home_page: true
start_date: 2024-02-07
end_date: 2024-04-03
---

## Overview

Over the course of 8 weeks, I built a voxel ray tracer in C++ on the CPU only and then used it to make a small game. We started from a template provided by our beloved lecturer, Dr. Jacco Bikker, which already included the basic voxel grid traversal. From there, I added the lights, shadows, materials, camera effects and gameplay on top. The final result is a short stealth game where you guide a sphere past sweeping spotlights to reach a castle, running at above 30 fps at a resolution of 512x256. This block really sticks out in my memory (even though I didn't end up getting super into graphics), I was able to learn how light and cameras work in a ray tracer, how to speed up the traversal of a voxel world, and how easily gameplay can come together once you have rays to work with! Seeing how the math translated to a beautiful render was always a big dopamine hit.

## General Takeaways From the Project

My biggest learning from this block was to set realistic expectations. The first weeks went really well and I was on track or slightly ahead, so my expectations for the project skyrocketed. Then I ran straight into the harder challenges at full speed. I wanted to add reprojection, and I spent most of a week on blue noise that didn't make it into the final game. Realizing that my project wouldn't match what I had in my head was quite demotivating. In the end I set both aside so that I could finish a complete game, and I think that was the right call. Going forward, I want to temper my expectations the most on the projects that I'm the most excited about, as that is what I think would keep me motivated until the end.

Another experience that will stick with me is that I learned the most from the topics that I found the most daunting. There were moments where it felt like I had gotten nothing done, because hours of reading and debugging don't give you anything to look at. What helped me through this was talking to my peers. A short conversation often got me moving again after being stuck for hours, and explaining topics like shadow rays or ray-sphere intersection to others in return was a great way to help them out too.

## Technical Decisions

Below, I will go over: the what, the why, and my learnings. Starting with an in-depth look at one feature, and ending with a high-level view of the rest of the things I worked on.

### Multi-Level Grid Traversal

![slower](../assets/post_data/voxel-tracer/DDA1.png)
![faster](../assets/post_data/voxel-tracer/DDA2.png)
*~1.6 times as fast after DDA.*

**What does multi-level grid traversal do?** To find out what a ray hits, the ray tracer steps through the world one voxel at a time until it finds one that is filled. This is done with an algorithm called DDA. The problem is that a lot of those steps are spent in empty space. With a second, coarser grid on top, where each cell (a "brick") only stores whether there are any voxels inside of it, a ray can skip over the empty areas in much larger steps.

Before writing anything, I wanted to understand the traversal that was already in the template. I went through [this overview of the algorithm](https://github.com/cgyurgyik/fast-voxel-traversal-algorithm/blob/master/overview/FastVoxelTraversalOverview.md) and [this video on DDA](https://www.youtube.com/watch?v=NbSee-XM7WA), and spoke to Jacco and a peer who had already implemented a multi-level version. The concepts are all relatively simple, but implementing them in my project was a lot tougher than I expected. It took me about a week.

My first version was faster, so I was on the right track, but it had an odd visual artifact.

![artifacts](../assets/post_data/voxel-tracer/artifacts-dda.png)

The cause was what happened after the voxel search failed. That search only stops without a hit once the ray has left the world, but my code would then go back to the brick grid and clamp the ray's position to the nearest edge. From there it could hit voxels that it never actually passed through. To fix this, I took the voxel search out of the brick loop and split everything up into its own functions. Now, if the voxel search finds nothing, the ray is simply a miss.

```cpp
void Scene::FindNearest( Ray& ray ) const
{
    // setup Amanatides & Woo grid traversal
    DDAState s;
    if (!Setup3DDDA( ray, s)) return;

    // start stepping
#ifdef TWOLEVEL
    SetBrickDDA(ray, s);
    if (SearchBrickGrid(ray, s))
    {
        SetVoxelDDA(ray, s);
        SearchVoxelGrid(ray, s);
    }
#else
    SetVoxelDDA(ray, s);
    SearchVoxelGrid(ray, s);
#endif
}

bool Scene::SearchBrickGrid(Ray& ray, DDAState& s) const
{
    // start stepping
    while (1)
    {
        const bool hasVox = brickGrid[s.X + s.Y * GRIDSIZE + s.Z * GRIDSIZE2];
        if (hasVox) return true;
        if (s.tmax.x < s.tmax.y)
        {
            if (s.tmax.x < s.tmax.z)
            {
                s.t = s.tmax.x, s.X += s.step.x;
                if (s.X >= GRIDSIZE) break;
                s.tmax.x += s.tdelta.x;
            }
            else
            {
                s.t = s.tmax.z, s.Z += s.step.z;
                if (s.Z >= GRIDSIZE) break;
                s.tmax.z += s.tdelta.z;
            }
        }
        else
        {
            if (s.tmax.y < s.tmax.z)
            {
                s.t = s.tmax.y, s.Y += s.step.y;
                if (s.Y >= GRIDSIZE) break;
                s.tmax.y += s.tdelta.y;
            }
            else
            {
                s.t = s.tmax.z, s.Z += s.step.z;
                if (s.Z >= GRIDSIZE) break;
                s.tmax.z += s.tdelta.z;
            }
        }
    }
    return false;
}
```

Once everything was in place, I wanted to compare my single-level DDA to the multi-level DDA. In my test scene, the average frame time went from around 80ms to around 50ms. Profiling further reinforced the trend: The function for searching the voxel grid went from about 54% of the total CPU time to about 32%.

But, there was still a limitation here. Once a ray finds a brick with voxels in it, it steps down to the voxel grid and stays there. So if it passes through a brick with voxels, but doesn't hit anything, it goes through the rest of the world one voxel at a time. Stepping back up to the bricks would be the complete version of this algorithm. Though, after consulting Jacco, it seemed the difference would be rather minimal. As I had already spent a week on it, I decided to leave it there and move on.

### More Features and Challenges Summarized

- **Glass (dielectrics):** My glass voxels were completely black at first. After stepping through with the debugger, I was sure that my math was correct, so the issue had to be outside of the material code. It turned out that my main trace function multiplied every bounce by the albedo of what it hit, even when that was air, which made everything 0. Moving the albedo into the materials that need it fixed it. I also learned to store a bool in the ray to keep track of whether it is inside of a material.
- **Anti-aliasing:** I was unsure of how to send out multiple rays per pixel, until I realized that I didn't have to. I was already averaging the color over multiple frames, so one ray with a small random offset per frame gives the same smooth result over time.
- **Panini projection:** This took me a lot longer than planned, as I was converting the final position instead of the point on the viewport. The solution was to map the viewport coordinates from a 0 to 1 range to a -1 to 1 range, and to apply the projection before calculating the position. It taught me a lot about how a camera works in a ray tracer.
- **Random numbers across threads:** All of my threads shared one random seed, which turned out to be a large bottleneck. Making it thread local sped things up a lot, but each thread then generated similar numbers, which was visible as noise. Giving each thread its own properly seeded `std::mt19937` fixed the noise and kept the performance.
- **Blue noise:** It gave my depth of field a jitter that I couldn't explain, until I found out that the image loading function I used was applying gamma correction to the noise texture. I got that working, but on diffuse materials it made the scene darker and slower. With the feature freeze a day away, I left it out of the final game.
- **Gameplay with rays:** The collision in the game reuses the ray tracer itself. The player shoots 100 rays outwards using the same `FindNearest()` function as above, and gets pushed back if a wall is closer than its radius. I was surprised by how easy the gameplay was to add once the rendering was in place.

## Render Showcase

![image](../assets/post_data/voxel-tracer/castle-lit.png)

![image](../assets/post_data/voxel-tracer/cover.png)

![image](../assets/post_data/voxel-tracer/castle.png)

![image](../assets/post_data/voxel-tracer/green.png)
