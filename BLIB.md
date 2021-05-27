# BLIB
BLIB began as a collection of code from various projects over the years and has evolved into a core repository containing many useful and reusable components and systems. BLIB is now primarily my own personal game engine, but modules from it may be used without involving the use of the entire engine. Some feature highlights include:

- An Engine interface with state management and a configurable main game loop
- An Entity Component System
- A full GUI system as well as a Menu system suitable for controllers
- A full fledged logging system
- Animations, an animation editor, and a collection of custom renderable shapes
- Utilities for encoding and decoding formatted binary data and JSON
- A full script interpreter and a generic, reusable shift-reduce parser
- Thread safe resource management with automatic cleanup based on time since last used
- Support for asynchronous resource loading with progress callbacks
- Event queues with dispatches and scope guards
- A collection of utility classes such as Signal, Timer, random number generator, and more

See the [projects page](https://github.com/benreid24/BLIB/projects) for future development direction or the [code documentation](https://benreid24.github.io/BLIB) for specific features.