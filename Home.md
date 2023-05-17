Welcome to the pharo-sdl-experiments wiki!

This repository has a collection of experiments around "layer composition" in Pharo FFI bindings to SDL2 library.
The 'SDLExperiments-FFI' package contains improvements to regular Pharo 11's SDL2 bindings.


## Running

First, you should use the README's snippet to load the code in a fresh Pharo 11 image.

Then:

Demos with benchmarks:
- Browse subclasses of `BenchmarkingDemo` and evaluate scripts in both instance- and class-side. Open Transcript to check printed benchmark outputs.

Demos with focus on interaction:
In a bash-like command-line, do any of:
- `./pharo Pharo.image eval --no-quit "SceneDragAndDropDemo new open"` and draw with your mouse cursor the square from a window to another.
- `./pharo Pharo.image eval --no-quit "ScenePositionDemo new open"` and use the arrow keys and mouse wheel to move the square with sub-pixel precision. There are extra options to start the window with a non-default SDL2 backend, to see variations in your system.
You can use control+q to quit the process.

