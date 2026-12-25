# How the Hermann Park train moves

[Watch the model in motion](https://miguelartazos.me/projects/hermann-park-maquette) · [Back to my profile](https://github.com/miguelartazos)

My favorite part of this miniature of Houston’s Miller Outdoor Theatre is hidden under the track. The train rolls across the model with no motor or wiring on board.

<a href="https://miguelartazos.me/projects/hermann-park-maquette"><img src="https://miguelartazos.me/projects/hermann-park-maquette/maquette-internals-rear.jpg" width="680" alt="Inside the model, showing the drive mechanism and wiring below the scenery"></a>

## Moving the train from underneath

A 28BYJ-48 stepper motor turns a GT2 timing belt on 3D-printed pulleys. The belt moves a small carriage along an M3 guide rod. Magnets couple that carriage to the train through the thin surface above it.

The tricky part was getting everything to fit. The carriage had to stay lined up with the track, and the wiring had to clear it along the entire route. Before fitting everything into the box, I tested the controller, lights, buttons and stepper motor together on the bench.

## Keeping the rest of the model responsive

Opening the box brings the scene to life. A Seeed XIAO ESP32-S3 Sense runs separate FreeRTOS tasks so the buttons can still respond while the train moves, music plays and the lights fade.

| Part of the model | What’s inside |
| --- | --- |
| Train | A ULN2003 driver for the stepper motor and a 3D-printed carriage with neodymium magnets |
| Controls | Six buttons, a reed switch and an MCP23017 I/O expander |
| Sound | Audio from a microSD card over I²S to a MAX98357A amplifier |
| Display | An SSD1306 OLED |

[More photos of the mechanism and the finished model](https://miguelartazos.me/projects/hermann-park-maquette)
