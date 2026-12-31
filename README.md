# NDR C++ / SFML Top-Down Racing Cars

A 2020 native C++/SFML game-programming exercise. It explores a game loop, 2D vehicle motion and waypoint-following virtual cars.

## Source guide
- `SFML/main.cpp`: rendering, player input, motion update, waypoint coordinates, steering for computer-controlled game cars and camera offsets.
- `SFML/SFML.vcxproj` and `Top Down Racing Cars.sln`: original Windows Visual Studio v142 project.
- `SFML/images/`: visual resources referenced by the program.

## Engineering value
A readable example of how vector geometry and trigonometry can drive a simple simulation. It keeps implementation small enough to discuss alternative approaches in an interview.

Use the original Windows Visual Studio solution with an appropriate SFML installation/library configuration, and preserve the application working directory for image loading. The current snapshot is not a verified build or commercial release. Historical learning exercises and third-party materials should not be represented as wholly original algorithms or assets without attribution.
