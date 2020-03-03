The program consists of a presentation editor that responds to voice commands.

It consists of:

* a main "GUI" user interface. The program is desktop and portable in several operating systems.
* a "speech" interface to receive voice commands and translate them into text (instructions for the program).
* a user "editor" interface to edit text and insert boxes in the presentation space.
* a "screen" interface to show the presentation processed and transformed into images or audiovisuals.
* a plugin system "compile". Each plugin is a program that receives instructions through events, processes the content (compiles code in several languages, eg latex 2e, svg, mathml, tts, vrml) and produces a picture (image or audiovisual).
* a system of "render" plugins to position tables (and figures) of content in the (main) space of the presentation with properties of: coordinates, relative position, packaging, etc.
* a system of plugins "FX" to create effects of transformation of pictures (images to audiovisual).
* a system of plugins "events" to transmit and process events between the frames and the program.
* a common frame abstraction system that provides each frame with skills for the "events" system, and data for the "render" system.
* a system of plugins "ext" that receive content from events outside the program and include them in the presentation.
* a "play" system for playing presentations with speed controls.
* a "net" system of communication with other remote instances / servers for event transmission.
* a "detect" system to relate the data / code / images of the program and learn to recognize / classify / store in the "bd" system.
* a "bd" system to store search data.
* a "search" plugin system for web search, images, search in local data sources (files, texts), the "net" system, the "bd" system and the "ext" system.