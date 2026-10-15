# Mesh and Texture
 
Back to the [repository](https://github.com/HangyBoi/rendering-engine) | Next: [Shader](Shader)
 
## What they do
 
- A **Mesh** holds the data of a 3D shape (points and triangles) and the three buffers on the graphics card (GPU) that store it.
- A **Texture** loads an image file and stores it on the GPU, so a shape can be painted with it.

Both classes own something that lives on the GPU. Owning it means they are responsible for giving it back.
 
## The problem: handles are tickets
 
OpenGL does not give you the GPU data itself. It gives you a **handle**, which is just a number, like a ticket from a coat check. You must hand the ticket back (`glDelete...`) when you are done.
 
Two things can go wrong:
 
- **Forgetting to hand it back.** The GPU memory is never freed (a leak).
- **Two objects holding the same ticket.** Both hand it back, and the second one deletes something that may already belong to someone else, because OpenGL reuses numbers.

The second one is easy to cause by accident. In C++ a copy is made silently, and a copy of a `Mesh` holds the same numbers as the original.
 
<img src="https://raw.githubusercontent.com/HangyBoi/rendering-engine/main/docs/images/copy_vs_move.png" width="980" alt="A copy gives two objects the same handle, so both delete the same buffer. A move hands the handle over and leaves the old object with handle 0.">

## The design in one sentence
 
**One owner per GPU object. It is created in the constructor, freed in the destructor, and ownership can be handed over (moved) but never duplicated.**
 
```cpp
Mesh(const Mesh&) = delete;                 // copying is a compiler error
Mesh& operator=(const Mesh&) = delete;
Mesh(Mesh&& other) noexcept;                // moving is allowed
Mesh& operator=(Mesh&& other) noexcept;
~Mesh();                                    // frees the GPU buffers
```
 
`Texture` has the same five functions. Together they are called the "rule of five": if a class needs one of them, it usually needs all five.
 
## Design decisions
 
**1. The destructor frees the buffers (RAII).**
Cleanup is tied to the life of the object, so nobody has to remember it. I considered a `cleanup()` function, but it is easy to forget and easy to call twice.
 
**2. Copying is deleted.**
A deep copy (new GPU buffers, copied data) would work, but nothing in this program needs a second copy of a mesh, and a hidden slow copy is a bad surprise. With the copy deleted, the compiler tells me if I ever copy by accident. I also considered `std::shared_ptr`, but this program only ever needs one owner, so a plain owner is simpler to follow.
 
**3. The move is written by hand, and the moved-from object is left with 0.**
A defaulted move (`= default`) would copy the three numbers and leave both objects holding the same tickets. So the move sets the old object's handles to 0. OpenGL never hands out 0 as a real handle, and `glDelete...` ignores it, so 0 safely means "owns nothing".
 
```cpp
Mesh::Mesh(Mesh&& other) noexcept {
    VAO = other.VAO;
    VBO = other.VBO;
    EBO = other.EBO;
    other.VAO = 0;   // other owns nothing now
    other.VBO = 0;
    other.EBO = 0;
    vertices = std::move(other.vertices);
    indices  = std::move(other.indices);
}
```
 
**4. Move assignment frees the old buffers first, and checks for `a = std::move(a)`.**
Without the first step, whatever the object owned before would leak. Without the check, moving an object into itself would free its own data.
 
**5. The moves are `noexcept`, and `Model` needs no special functions.**
`noexcept` promises that a move never throws, which containers like `std::vector` rely on. It costs nothing here, because a move only copies a few numbers. `Model` just stores a `std::vector<Mesh>`, and the vector already moves and destroys its elements correctly. This is the "rule of zero", and it is the reason to keep the ownership code in the smallest possible class.
 
**6. `Texture` only asks OpenGL for a handle after the image has loaded.**
If the file is missing, the constructor prints a message and `id` stays 0, so there is no half-created texture to clean up.
 
```cpp
if (unsigned char *data = stbi_load(path.c_str(), &width, &height, &nrComponents, 0)) {
    glGenTextures(1, &id);          // only now do we ask OpenGL for a ticket
    // ... upload the pixels ...
    stbi_image_free(data);
} else {
    printf("Failed to load texture from %s.\r\n", path.c_str());
}
```
 
## One more rule: destroy before the window goes away
 
The destructors call OpenGL, which only works while the window and its OpenGL context still exist. So every Mesh, Texture and Shader must be destroyed **before** `glfwTerminate()`. In `main.cpp` they are local variables of `runScene()`, so they are destroyed when that function returns. Only after that does `main()` shut down the UI and the window.
 
## Trade-offs
 
- **The destructor needs a live OpenGL context.** A `Mesh` cannot be destroyed after the window is gone. OpenGL calls also belong to one thread, which matters for the idea of loading models on a worker thread.
- **Mesh keeps a copy of its data in normal memory** (`vertices`, `indices`), not only on the GPU. That keeps drawing simple, but it uses extra memory.
- **Move-only objects are less flexible.** They cannot be used where a copy is required.
- **Texture is basic:** no mipmaps and one fixed filtering setup.
## Next steps
 
- Load models on a worker thread: read the file and build the vertex data there, then create the GPU buffers on the main thread, where the OpenGL context lives.
- Mipmaps for textures.
Back to the [repository](https://github.com/HangyBoi/rendering-engine) | Next: [Shader](Shader)