# White Canopy

A tiny flying squirrel has one letter to deliver to an old oak. Leap onto the high branch to glide across the valley, or take the lower path, double back up a crooked branch, and jump across. White Canopy is a side-scrolling game prototype for iPhone.

[![A white flying squirrel glides between the treetops](media/cover.jpg)](media/white-canopy-gameplay.mp4)

**[Watch the 27-second gameplay demo](media/white-canopy-gameplay.mp4)** · Both routes, captured in the Mac build.

### Design choices

- **Two-thumb controls.** Steer with your left thumb and jump with your right. Hold the jump button to glide on the way down, then release to land on a lower branch.
- **Readable landings.** The forest uses AI-generated artwork arranged in layers. Distant trees drift slowly across the screen. Each landing branch moves with the trunk that supports it, so you can pick your next foothold as you glide.
- **A reason to fly again.** The first delivery has no time limit. Once the letter arrives, you can linger at the oak or try the same route again for a personal best.

### How it was built

Unity 6 · C# · Universal Render Pipeline (URP) · Unity 2D Physics · Xcode for iOS

AI agents helped create artwork, implement routes, and review captured gameplay. Replaying each route's inputs in the running game made it possible to refine the turn on the lower branch and check that the squirrel could land where the artwork suggested.

<details>
<summary>Inside the private Unity project</summary>

| Source file | Responsibility |
|---|---|
| `CanopyMotor.cs` | Movement, jumping, gliding, and ground contact |
| `CanopyTrialDepth.cs` | Camera-relative parallax for the forest layers |
| `CanopyDeliveryState.cs` | Delivery completion and personal best times |

The source code and original artwork are kept in a private repository.

</details>
