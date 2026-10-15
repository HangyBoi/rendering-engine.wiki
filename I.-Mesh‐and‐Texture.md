# Mesh and Texture
 
Back to the [repository](https://github.com/HangyBoi/rendering-engine) | Next: [Shader](Shader)
 
## What they do
 
- A **Mesh** holds the data of a 3D shape (points and triangles) and the three buffers on the graphics card (GPU) that store it.
- A **Texture** loads an image file and stores it on the GPU so a shape can be painted with it.
Both classes own something that lives on the GPU. Owning it means they are responsible for giving it back.
 
## The problem: handles are tickets
 
OpenGL does not give you the GPU data itself. It gives you a **handle**, which is just a number, like a ticket from a coat check. You must hand the ticket back (`glDelete...`) when you are done.
 
Two things go wrong with tickets:
 
- **Forget to hand it back:** the GPU memory is never freed (a leak).
- **Two objects hold the same ticket:** both hand it back. The second one can delete something that now belongs to a different object, because OpenGL reuses numbers.
The second problem is the sneaky one. In C++ a copy is made silently, and a copy of a `Mesh` holds the same three numbers as the original.
 
```
A copy (what I forbid)                 A move (what I allow)
 
 a: VAO=3 -----\                        before:  a: VAO=3    b: VAO=0
                >-- GPU buffer 3
 b: VAO=3 -----/                        b = std::move(a)
 
 both destructors delete buffer 3       after:   a: VAO=0    b: VAO=3
                                                 (empty)     (only owner)
```

<img width="2752" height="1536" alt="copy_vs_move" src="https://github.com/user-attachments/assets/7530b7e5-e062-4794-8ed2-b0b072195d7a" />
 
## The design in one sentence
 
**One owner per GPU object: it is created in the constructor, freed in the destructor, and ownership can be handed over (moved) but never duplicated.**
 
```cpp
Mesh(const Mesh&) = delete;                 // copying is a compiler error
Mesh& operator=(const Mesh&) = delete;
Mesh(Mesh&& other) noexcept;                // moving is allowed
Mesh& operator=(Mesh&& other) noexcept;
~Mesh();                                    // frees the GPU buffers
```
 
Texture has exactly the same five functions. This set is called the "rule of five": if a class needs one of them, it usually needs all five.
 
## Decisions, and what I rejected
 
**1. The destructor frees the buffers (RAII).**
The cleanup is tied to the object's life, so nobody has to remember it.
*Rejected:* a `cleanup()` function that the caller must call. It is easy to forget, and easy to call twice.
 
**2. Copying is deleted, not implemented.**
*Rejected:* a deep copy that creates new GPU buffers and copies the data. It works, but it is slow, and nothing in this program wants a second copy of a mesh. A compile error is cheaper than a hidden slow copy.
*Rejected:* `std::shared_ptr`. It would allow sharing, but it hides who is responsible, and I only ever need one owner.
 
**3. The move is written by hand, not with `= default`.**
A defaulted move just copies the three numbers, so both objects would still hold the same tickets. The move has to set the old object's handles to 0.
 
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
 
**4. The value 0 means "owns nothing".**
OpenGL never hands out 0 as a real handle, and `glDelete...` ignores 0. A moved-from Mesh holds zeros, so its destructor does nothing. In the destructor I still check `!= 0` to make that obvious to the reader.
 
**5. The move assignment frees the old buffers first, and guards against `a = std::move(a)`.**
Without freeing first, the old buffers would leak. Without the guard, moving an object into itself would free its own data.
 
```cpp
Mesh& Mesh::operator=(Mesh&& other) noexcept {
    if (this != &other) {
        if (VAO != 0) glDeleteVertexArrays(1, &VAO);   // free what I own now
        VAO = other.VAO;                                // take other's
        other.VAO = 0;
        // ... the same for VBO and EBO, then the two vectors
    }
    return *this;
}
```
 
**6. The moves are `noexcept`.**
This is a promise that the move never throws. Standard containers such as `std::vector` rely on that promise when they move elements around. It costs nothing here, because a move only copies a few numbers.
 
**7. `Model` needs no special functions at all.**
It stores a `std::vector<Mesh>`. The vector already moves and destroys its elements correctly, so `Model` gets all of that for free. This is called the "rule of zero", and it is the reason to keep the ownership code in the smallest possible class.
 
**8. `Texture` only creates its GPU object after the image really loaded.**
If the file is missing, the constructor prints a message and `id` stays 0. There is no half-created texture to clean up.
 
```cpp
if (unsigned char *data = stbi_load(path.c_str(), &width, &height, &nrComponents, 0)) {
    glGenTextures(1, &id);          // only now do we ask OpenGL for a ticket
    // ... upload the pixels ...
    stbi_image_free(data);
} else {
    printf("Failed to load texture from %s.\r\n", path.c_str());
}
```
 
## What deleting the copy revealed
 
As soon as I deleted the copy constructor, the compiler stopped at one line in `main.cpp`:
 
```cpp
core::Model quadModel({quad});   // error: attempting to reference a deleted function
```
 
An initializer list `{quad}` always copies its elements. The old code had been copying a Mesh here without anyone noticing. The fix is to build the vector with `push_back` of a temporary and hand it over with `std::move`. After that, the same pattern fixed `Model`'s constructor and the model loader: every place that used to copy now moves.
 
```cpp
std::vector<core::Mesh> quadMeshes;
quadMeshes.push_back(core::Mesh::generateQuad());   // the temporary is moved in
core::Model quadModel(std::move(quadMeshes));       // the vector is moved in
```
 
This is the main benefit of a deleted copy: the compiler finds every hidden copy for you.
 
## One more rule: destroy before the window goes away
 
The destructors call OpenGL. That only works while the window and its OpenGL context still exist. So all Meshes, Textures and Shaders must be destroyed **before** `glfwTerminate()`. In `main.cpp` they are local variables of `runScene()`, so they die when that function returns, and only then does `main()` shut down the UI and the window.
 
## Trade-offs
 
- **The destructor needs a live OpenGL context.** A `Mesh` cannot be destroyed after the window is gone. OpenGL calls also belong to one thread, which matters for the later idea of loading on a worker thread.
- **Mesh keeps a copy of its data in normal memory** (`vertices`, `indices`), not only on the GPU. It needs the index count to draw, and it keeps things simple, but it uses extra memory.
- **Move-only objects are slightly less flexible.** They cannot be put into anything that needs a copy.
- **Texture is basic:** no mipmaps, one fixed filtering setup.
## Next steps
 
- Load models on a worker thread: read the file and build the vertex data there, then create the GPU buffers on the main thread, where the OpenGL context lives.
- Mipmaps for textures.
Back to the [repository](https://github.com/HangyBoi/rendering-engine) | Next: [Shader](Shader)
 