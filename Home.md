# Raw Engine Wiki
 
Raw Engine is a small 3D renderer written in C++20 with OpenGL. This is a code sample, and the Wiki explains the thinking behind it: what each class does, why it is built the way it is, which other options I rejected, and what the trade-offs are.
 
You do not need to know OpenGL. Each page explains the few words it uses.
 
## Pages
 
| Page | What it is about |
|---|---|
| [Mesh and Texture](Mesh-and-Texture) | Classes that own graphics-card memory. Destructors, deleted copies and hand-written moves. Start here, the other pages use the same ideas. |
| [Shader](Shader) | Compiling and linking shader programs, reporting errors without exceptions, and caching lookups. |
| [Camera](Camera) | Turning a position and two angles into view and projection matrices, with fly controls that stay outside the class. |
 
## The idea that connects them
 
Each class does one job and hides how it does it:
 
1. **Ownership:** an object that gets a resource is the one that gives it back.
2. **Encapsulation:** callers say what they want (`setMat4("mvpMatrix", ...)`) and never touch handles or slot numbers.
3. **Clear interfaces:** a class does not know about things outside its job. The Camera does not know about the keyboard.
The source code and build instructions are in the [repository](https://github.com/HangyBoi/rendering-engine).
 