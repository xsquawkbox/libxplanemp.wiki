# libxplanemp: X-Plane Multiplayer Rendering/Integration Library

libxplanemp provides common infrastructure for multiplayer clients to:
* Render aircraft using CSL Models
* Send TCAS responses to player aircraft
* perform last resort correlation of aircraft to a near match when a perfect match isn't available.

without requiring the use of the X-Plane AI aircraft system

## Creating Models

There are three supported model formats and rendering paths in XSB 
* [[OBJ8 CSL]] - The New OBJ8 based CSL system
* [[LegacyCSL]] - the old (hacked OBJ7) format which is only supported for backwards compatibility reasons
* "Austins Planes" - a legacy method which involves using the AI system to render aircraft.  Not recommended for use.

If you want to create new models for model matching/rendering, please do not use LegacyCSL.
