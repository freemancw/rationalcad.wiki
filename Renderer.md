The renderer handles the details of how to render the [[scene]]. It provides an implementation of [[order-independent transparency]]. There are a number of different OpenGL contexts that the renderer manages - these are enumerated in `GL::Context`. Each `QGLWidget` is assigned its own context. There are certain objects that are shared between contexts, and some things are not (e.g. programs). 

* InitContext
* UpdateRenderGroup
* render_groups_
* Renderer()