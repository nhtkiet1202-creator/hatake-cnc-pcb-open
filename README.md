# Hatake CNC PCB

A browser-based panel for CNC drawing and PCB milling workflows, developed as part of a CNC project. It includes simulation, Gerber and Excellon input, SVG/DXF input, toolpath preview and communication with compatible GRBL controllers.

## Getting started
Open `CNC-Draw-Panel.html` in Chrome or Edge. The panel starts in simulation mode. A real machine requires an explicit connection and a compatible controller.

## Status
This is a work in progress. Inspect toolpaths, coordinates and machine settings in simulation before use. No machining accuracy or validation results are claimed here.

## Credits and third-party licenses
Developed by Nguyen Hoang Tuan Kiet with AI assistance. The panel embeds JavaScript Clipper 6.4.2.2, a translation by Timo of Angus Johnson's Clipper, under the Boost Software License 1.0, and Tom Wu's JSBN. Original notices are retained in the source; license texts are in `licenses/`.

## License
The project's original code is licensed under MIT (see LICENSE). Embedded third-party components retain their own licenses and notices.

## Import fixtures
The cnc-import-fixtures folder contains small SVG, DXF, Gerber, drill and image samples, including bad.svg. These are test inputs, not verified manufacturing data.

## Manual simulation smoke check

Leave the panel in "Mô phỏng" (simulation). In the drawing import section, choose `cnc-import-fixtures/test.svg`. In one manual check the display reported 3 strokes and an approximately 32.1 x 21.0 mm area. The log said the lower-left boundary was moved to (0, 0); do not assume separately imported files retain a common origin.

Choosing `bad.svg` produced an unsupported SVG text message. The previous drawing remained visible, so check the log rather than treating the old preview as the new file. Convert SVG text to paths; the message also excludes embedded images, CSS, clip/mask and use.

`test.gbr` and `test.drl` alone are not a complete PCB set. When selected together in the PCB-set flow, the panel reported a missing Edge.Cuts or copper layer and did not load a board.

These are limited manual UI observations, not automated regression tests or proof of geometry, controller behavior or machining quality. No machine was connected or run during these checks.
