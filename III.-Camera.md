# Camera
 
Back to the [repository](https://github.com/HangyBoi/rendering-engine) | Previous: [Shader](Shader)
 
## What it does
 
A **Camera** answers two questions for the shaders, and each answer is a matrix (a block of numbers that the GPU multiplies points with):
 
- **View matrix:** where am I and where am I looking?
- **Projection matrix:** how wide is my lens, and what shape is the window?

The class keeps a position and two angles, and turns them into those two matrices. It also has simple fly controls: move forward, sideways and up, and turn.
 
<img src="https://raw.githubusercontent.com/HangyBoi/rendering-engine/main/docs/images/camera_flow.png" width="980" alt="Keyboard and mouse go to main.cpp, which calls the Camera. The Camera gives view and projection matrices to the shader.">
 
The controls work like the Unreal Engine viewport: hold the right mouse button, move the mouse to look, and use W/A/S/D to fly (E up, Q down).
 
<img src="https://raw.githubusercontent.com/HangyBoi/rendering-engine/main/docs/images/fly-camera-small.gif" width="800" alt="Flying around the scene with the camera">

## How looking works
 
I store **two angles** instead of a direction:
 
- **yaw:** turning left and right,
- **pitch:** looking up and down.

From the angles I work out `front` (the direction I look in) and `right` (my right-hand side):
 
```cpp
void Camera::updateVectors() {
    const float yawRad = glm::radians(yaw);
    const float pitchRad = glm::radians(pitch);
 
    front = glm::normalize(glm::vec3(std::cos(yawRad) * std::cos(pitchRad),
                                     std::sin(pitchRad),
                                     std::sin(yawRad) * std::cos(pitchRad)));
    right = glm::normalize(glm::cross(front, worldUp));
}
```
 
A worked example: `yaw = -90`, `pitch = 0` gives `front = (0, 0, -1)`, which looks straight down the -Z axis. That is where the scene is. With `yaw = 0` the camera would look along +X.
 
<img src="https://raw.githubusercontent.com/HangyBoi/rendering-engine/main/docs/images/camera_top_view.png" width="600" alt="Top view: the camera at z = 10 looks down the negative Z axis. Front is (0, 0, -1) and right is (1, 0, 0).">
 
Moving is just adding to the position: forward is `position += front * amount`, sideways is `position += right * amount`.
 
The two matrices are then one line each:
 
```cpp
glm::lookAt(position, position + front, worldUp);                        // view
glm::perspective(glm::radians(fov), aspectRatio, nearPlane, farPlane);    // projection
```
 
"Stand at `position`, look at the point one step ahead." That is all the view matrix is.
 
## Design decisions
 
**1. The Camera does not read the keyboard or the mouse.**
`main.cpp` reads the input and calls `camera.moveForward(...)` and `camera.rotate(...)`. If the Camera asked GLFW (the window library) for keys itself, it would be tied to one window library and could not be reused or tested without a window. Unreal makes the same split: input is handled by the player controller, not by the camera.
 
**2. Two angles, not a stored direction or a quaternion.**
A fly camera needs only left/right and up/down. Two numbers are easy to understand and to clamp, and they give exactly the controls I want. Quaternions solve problems (such as rolling) that this camera does not have.
 
**3. Pitch is clamped to between -89 and +89 degrees.**
At exactly 90 degrees, `front` points along the "up" direction. Then `cross(front, worldUp)` is a zero vector, normalising it gives garbage, and the picture flips. The clamp keeps the camera away from that point.
 
```cpp
void Camera::rotate(float yawDelta, float pitchDelta) {
    yaw += yawDelta;
    pitch = std::clamp(pitch + pitchDelta, -89.0f, 89.0f);
    updateVectors();    // front and right are only recomputed when the angles change
}
```
 
**4. `front` and `right` are stored and updated only when the angles change.**
Moving uses them often and turning happens less often, so the sines and cosines run only when the camera turns.
 
**5. Up and down (E and Q) move along the world's up axis, not the camera's.**
That is how the Unreal viewport behaves: "up" always means up, even when you look down at the floor.
 
**6. Movement is multiplied by the time of the last frame (`deltaTime`).**
Without it, the camera flies faster on a faster computer. With it, the speed is "units per second" everywhere.
 
```cpp
const float step = moveSpeed * deltaTime;
if (down(GLFW_KEY_W)) camera.moveForward(step);
```
 
**7. The mouse is polled every frame instead of using a callback.**
Each frame I read the cursor position and use the difference to the last frame. A callback would need a global camera pointer, and the UI library (Dear ImGui) installs its own mouse callbacks already. Polling keeps all input code in one function.
 
```cpp
const float dx = static_cast<float>(x - g_look.lastX);
const float dy = static_cast<float>(g_look.lastY - y);   // screen y grows downwards, so flip it
camera.rotate(dx * mouseSensitivity, dy * mouseSensitivity);
```
 
**8. Looking only works while the right mouse button is held.**
While it is held, the cursor is hidden and locked. When it is released, the cursor comes back, so the UI stays usable. A right click on the UI panel does not start looking.
 
**9. `setAspectRatio()` keeps the picture correct when the window is resized.**
The old code built the projection once, so resizing the window stretched the picture. Now `main` passes the current window shape to the camera every frame, which costs one division. I did not use the resize callback for this, because it is a plain function and cannot reach a camera that lives inside `runScene()`. The camera ignores values of 0 or below, which happen when the window is minimised.
 
## Trade-offs
 
- **No roll, no smoothing, no acceleration.** The camera stops the moment you let go of a key.
- **World up is fixed to +Y.** This suits a fly camera but not a space ship.
- **The matrices are calculated on every request.** They are cheap, but they could be cached until something changes.
- **Speed and sensitivity are constants in `main.cpp`,** not settings you can change at run time.
- **The input code lives in `main.cpp`.** It is small, but a bigger program would move it into its own class.
## Next steps
 
- Change the flying speed with the mouse wheel.
- Smooth movement.
- An orbit mode that circles around the selected object.
- Showing speed and sensitivity as sliders in the UI.
Back to the [repository](https://github.com/HangyBoi/rendering-engine) | Previous: [Shader](Shader)