---
title: "3D Game of Life"
categories: [Solo Projects]
image:
  path: assets/post_data/game-of-life/gol-showcase.gif
description: A 3D version of Conway's Game of Life in C++ and OpenGL, made as a self-study project during my third year at BUaS.
skills: [Solo, C++, OpenGL]
show_on_home_page: false
start_date: 2025-02-06
end_date: 2025-04-03
---

## Overview

I spent about 50 hours on this self-study project: a 3D version of Conway's Game of Life. In the Game of Life, every cell in a grid is either alive or dead, and a simple set of rules decides what happens to it based on its neighbors. I made it from scratch in C++ and OpenGL, starting with a single square on the screen, then a 2D simulation, and finally a full 3D world that you can fly through. After that, I spent my time on making it as fast as I could. I was able to practice optimizing memory layout for performance, and instanced rendering with OpenGL.

## General Takeaways From the Block

My biggest learning from this project was to measure before I optimize. I was inspired by [a video about making the Game of Life as fast as possible](https://www.youtube.com/watch?v=ndAfWKmKF34), and my plan was to simply apply the same optimizations that were shown there. Based on feedback from a lecturer, I decided to profile my own program instead. It turned out that my biggest problem wasn't in the simulation at all, but in how I was drawing the cubes. If I had followed my original plan, I would have left the most significant cost untouched.

Building off of that, the project was also a reminder for myself that my plan changing is not a bad thing, it's the whole point. I had set out to compare my simulation with a sparse version, which only stores the cells that are alive. During development, I got so fascinated by how much you can gain from using memory well, that I wanted to see how far I could push what I already had. It meant that I didn't reach one of the goals that I had set for myself, but I learned a lot from going deeper into this one approach.

## Technical Decisions

Below, I will go over: the what, the why, and my learnings. Starting with an in-depth look at one feature, and ending with a high-level view of the rest of the things I worked on.

### Profiling and Optimizing the Rendering

![movement](../assets/post_data/game-of-life/camera-movement.gif)
*The simulation running in 3D, with a free camera and simple shading.*

**What was I trying to solve?** Every living cell is drawn as a cube, so even a grid of 100x100x100 can mean that thousands of cubes need to be drawn. I used that grid size as my test case, and Superluminal as my profiler. After each change, I measured again to see what it did.

**The first profile.** My first version drew each cube with its own draw call. The profiler showed that `drawCube` was taking up the most time overall. Within that function, 27% of the time went into setting the color of the cube, even though all of my cubes had the same color. That one was easy to fix, as I only had to set it once, but the real problem was the number of draw calls.

![profile](../assets/post_data/game-of-life/opti-1-stack.png)
*The first profile, with drawCube taking up the most time.*

**Drawing everything at once.** The solution to this was instancing. Instead of telling the GPU to draw a cube thousands of times, I upload the shape of the cube once, together with a second buffer that holds the position of each living cell. A single call to `glDrawElementsInstanced` then draws all of them. What made it click for me was `glVertexAttribDivisor`, which tells OpenGL to move on to the next position for every cube, instead of for every vertex. This was by far the largest improvement.

**Collecting the positions.** With the draw calls out of the way, the profiler pointed me to the code that collects the positions of all the living cells. I made three changes there:

- I was reserving new memory for the list of positions each time, which took up a fifth of the time in the draw function. Now I keep the same list around, and only clear it.
- Checking if a cell is alive was a separate function call, and accounted for more than a third of the time. I replaced it with a direct check on the cell: `*cellPtr & 0x01`.
- I was rebuilding the list every frame, even when nothing had changed. Now it only happens when the simulation takes a step.

Here is the final output after all my changes:

```cpp
Grid *Grid::CreateGrid(const unsigned int d, const unsigned int w, const unsigned int h, const float gcs, Generation type) {
    return new Grid(d, w, h, gcs, type);
}

void Grid::RebuildOffsets() {
    offsets.clear();
    const unsigned char* cellPtr = cells;

    for (int z = 0; z < depth; z++) {
        for (int y = 0; y < height; y++) {
            for (int x = 0; x < width; x++) {
                if (*cellPtr &0x01) {
                    offsets.emplace_back(
                    static_cast<float>(x) * gridCellSize,
                    static_cast<float>(y) * gridCellSize,
                    static_cast<float>(z) * gridCellSize
                    );
                }
                cellPtr++;
            }
        }
    }
    offsetsDirty = true;
}
```

![profile](../assets/post_data/game-of-life/profile-3-offset.png)
*The profile after these changes, with most of the frame spent waiting.*

After this, the draw function went from the slowest function in the program to nearly free. For a 100x100x100 grid, the CPU was now mostly waiting for the frame to be presented.

### More Features and Challenges Summarized

- **Memory layout:** The whole 3D grid is stored in a single flat array, with `z*width*height + y*width + x` as the index. By looping over X on the innermost level, I visit the cells in the exact order that they are stored in memory. The next cell is always right next to the last one, so the CPU can load it ahead of time. This is also why simply moving on with `cellPtr++` was faster than calculating the index for each cell.
- **One byte per cell:** Each cell is a single byte. The first bit stores if it's alive, and the other bits store how many living neighbors it has. This way, I can decide what happens to a cell without having to look at its neighbors again. I didn't have much experience with setting bits, so I had to go back over my code quite often to get this right.
- **Multithreading:** I split the grid into slabs, and gave each one its own thread. This is safe without any locks, as the threads only read from the previous generation and write to their own part of the new one. To my surprise, it was slower at first. The real cost was in the work done for each cell, which I then optimized separately. It taught me that more threads doesn't automatically mean faster.
- **Going from 2D to 3D:** This meant converting most of my code, but the rules themselves were also a problem. The default ones didn't look very interesting in 3D, so I looked into other open source simulations and tried out several of their rulesets, until I found one that I liked.
- **Camera and shading:** I made a camera that you can move with the keyboard and mouse, and added simple diffuse shading to give the cubes a visible form. I'm still relatively new to the math behind this, so [LearnOpenGL](https://learnopengl.com/Introduction) was a great help to fill in the gaps.
- **Knowing what not to build:** I considered only drawing the cubes on the surface, only storing the living cells, or splitting the world up into chunks. These are mostly worth it for much larger or emptier worlds, and would have added a lot of complexity. The simple array gave me the best use of the cache, so I stuck with it. I would still like to explore chunks in the future, though!
