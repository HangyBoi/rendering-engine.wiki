# Shader
 
Back to the [repository](https://github.com/HangyBoi/rendering-engine) | Previous: [Mesh and Texture](Mesh-and-Texture) | Next: [Camera](Camera)
 
## What it does
 
A **shader** is a small program that runs on the graphics card (GPU). A **vertex shader** runs once for every point of a shape and decides where it ends up on the screen. A **fragment shader** runs once for every pixel and decides its colour.
 
The `Shader` class takes the paths of one vertex file and one fragment file and does everything needed to make them usable:
 
1. read the two files,
2. compile each one,
3. link them into one **program**,
4. let you switch to that program and send values to it (`use()`, `setMat4()`, `setInt()`).
<img src="https://raw.githubusercontent.com/HangyBoi/rendering-engine/main/docs/images/shader_pipeline.png" width="980" alt="Two files are read and compiled, linked into one program, then used with use() and the setters.">
 
In `main.cpp` this is one line per program:
 
```cpp
core::Shader modelShader("shaders/modelVertex.vert", "shaders/fragment.frag");
core::Shader textureShader("shaders/modelVertex.vert", "shaders/texture.frag");
```
 
Before this class, `main.cpp` contained the same compile-and-link code copy-pasted for each program, plus a loose variable for every uniform. Now that code exists once, and a new shader costs one line.
 
## Design in short
 
**A Shader owns its program, reports problems clearly, and remembers where its settings live.**
 
It follows the same ownership rules as Mesh and Texture: the program handle is created in the constructor, freed in the destructor, copying is deleted, and moving is allowed (see [Mesh and Texture](Mesh-and-Texture)).
 
## Design decisions
 
**1. Errors are printed and the object stays "invalid". No exceptions.**
If a file is missing or the shader code has a mistake, the constructor prints the file name and the reason from the driver, and the program handle stays 0. The caller checks `isValid()`.
 
```cpp
if (!modelShader.isValid() || !textureShader.isValid()) {
    printf("Failed to initialize shaders\n");
    return -1;
}
```
 
I chose this over exceptions because game engines are often built without them (Unreal is one example), and a message plus a check is easy to follow. Ignoring the error would be worse: the window opens, shows nothing, and gives no hint why.
 
**2. Every shader object that is no longer needed gets deleted.**
Each compiled shader is a GPU object with its own handle. If compiling fails, I delete it before returning, otherwise it leaks. After a successful link, the program keeps its own copy of the compiled code, so both shader objects can be deleted right away.
 
**3. Uniform locations are cached, including the "not found" answer.**
A **uniform** is a setting you send to a shader, for example a matrix. To send it, OpenGL needs the uniform's slot number, which it looks up by name. That lookup is slow, so the Shader asks once per name and remembers the answer in a map.
 
```cpp
GLint Shader::getUniformLocation(const std::string& name) const {
    auto it = uniformCache.find(name);
    if (it != uniformCache.end()) {
        return it->second;                      // seen before: use the saved slot
    }
    GLint location = glGetUniformLocation(program, name.c_str());   // first time: ask once
    if (location == -1) {
        printf("Could not find uniform location: %s\n", name.c_str());
    }
    uniformCache[name] = location;
    return location;
}
```
 
The value `-1` means "this name does not exist in the shader". OpenGL silently ignores it, so a misspelled name would do nothing and tell you nothing. I print a warning, and because the answer is cached, it appears **once** instead of 60 times a second.
 
I found this by testing. With a deliberately wrong name the picture still showed, because a texture sampler that is never set defaults to texture unit 0, which happened to be the right one. The warning makes this kind of bug visible.
 
**4. The cache is `mutable`, and it moves together with the program.**
The setters are `const`, because sending a value does not change what the Shader *is*. Filling the cache does change a member, so that one member is `mutable`. Slot numbers belong to one specific program, so both move functions also move `uniformCache`. If a move kept an old cache next to a new program, the saved slots would point at the wrong settings, and that would be very hard to spot.
 
**5. Setters do not call `use()` for you.**
`glUniform...` writes to whichever program is active at that moment, so the caller calls `use()` first.
 
```cpp
textureShader.use();
textureShader.setMat4("mvpMatrix", viewProjection * quadModel.getModelMatrix());
textureShader.setInt("diffuseTexture", 0);
```
 
Switching programs inside every setter would hide a change of global GPU state in something that looks harmless. I also looked at `glProgramUniform...`, which does not need `use()`, but it requires OpenGL 4.1 and this project asks for a 3.3 context.
 
**6. One Shader is one program, made of one vertex file and one fragment file.**
Two different looks need two objects. Both of mine use the same vertex file, so it is compiled twice. That is a small cost for a simple rule.
 
## Trade-offs
 
- **Every setter call does a string lookup in a hash map.** It is much cheaper than asking OpenGL, but not free. A faster design would turn names into small ids once, at start-up.
- **Only `mat4` and `int` setters exist.** I wrote what the scene needs. A new type is a new function of two lines.
- **No shader hot reload.** Changing a shader file needs a restart.
- **Messages go to the console only.**
- **The cache is not thread safe.** Even a `const` call may write to the map, so one Shader must be used from one thread. That is fine here, because all OpenGL work happens on the main thread.
## Next steps
 
- Setters for `float`, `vec3` and `vec4`.
- Resolving uniform names to ids once, instead of a map lookup on every call.
- Reloading shaders while the program runs.
Back to the [repository](https://github.com/HangyBoi/rendering-engine) | Previous: [Mesh and Texture](Mesh-and-Texture) | Next: [Camera](Camera)