Build New York City (Manhattan) as a voxel city that builds itself, as ONE self-contained file named game.html, using three.js (load it from https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js, no other libraries, no external images, models or fonts). Do not ask questions.

It will be recorded as a 30 second video in a wide strip of 1080x360 pixels, placed next to the same city built by other AI models. Make yours the one people pick.

THE CITY
- It must be instantly recognizable as New York City, not a generic town and not an island fantasy city. Manhattan's long street grid sits between the Hudson and East rivers, with the skyline of Midtown and Lower Manhattan rising out of it.
- The Empire State Building is the landmark: the tall stepped Art Deco tower with its spire, clearly readable, standing above Midtown.
- Typical New York look: yellow taxis on the avenues, brownstone and brick blocks with water towers on the roofs, glass skyscrapers, Times Square with big glowing billboards (drawn from coloured blocks, no fonts), Central Park as a big green rectangle with trees, paths and a lake, the Brooklyn Bridge with its two stone towers and cables across the East River, the Statue of Liberty on her small island in the harbour, steam rising from manholes.
- The city has distinct, readable districts the camera will fly through: the harbour and Brooklyn Bridge at the southern tip, the avenues running up to Times Square, Central Park, and Midtown with the Empire State Building.
- At 0 s it is almost empty land with the street grid being laid out and the first construction already happening. Over the 30 seconds it grows into the full city: streets are laid first and buildings rise along them floor by floor. Construction must be clearly visible (cranes, blocks dropping into place, scaffolding, dust), not objects just popping in. The Empire State Building rises floor by floor through the video.
- At least 5 building types, plus trees and parks and the bridge. Taxis and cars drive on the finished streets and stay on them, people walk on the sidewalks, boats and ferries move on the rivers, pigeons or helicopters cross the sky.
- Day turns into evening, then night: during the final hero shot windows light up, Times Square billboards glow and the Empire State spire is lit.
- The spire of the Empire State Building is finished near the end.
- A small HUD in the top left corner: YEAR, PEOPLE, BUILDINGS, TAXIS. The numbers follow what happens on screen.

TIMING AND CAMERA
- 0 to 6 s: the whole of Manhattan and the harbour are in frame, the camera orbits slowly. Building is already going on at 0 s.
- 6 to 10 s: the camera swoops down past the Statue of Liberty to the Brooklyn Bridge.
- 10 to 15 s: fly up an avenue between the buildings into Times Square and its billboards.
- 15 to 20 s: pass over Central Park.
- 20 to 25 s: the camera rises up the side of the Empire State Building.
- 25 to 30 s: final hero reveal of the finished city at night, lights glowing, ending on the lit Empire State Building.

TECHNICAL RULES
- The page fills the window. Draw only the city and the HUD: no titles, buttons or captions.
- Keep the top right corner (530x80 px, inset 70 px from the right edge) and the bottom left corner (490x120 px, inset 70 px from the left edge) free of the HUD, labels will be placed there.
- Expose window.setTime(t), t in seconds from 0 to 30. It sets the whole scene (construction, traffic, people, camera, particles, light, HUD) for that moment. The same t must always give the same picture: simulate with a fixed time step and a seeded random generator, with no dependence on real time. It must work when called with increasing t in steps of 1/30.
- When setTime is not being called, play automatically and loop.

CHECK YOUR WORK
Run `python shot.py 0 6 10 15 20 25 29.9` in this folder. It renders game.html at those moments into shots/ and prints console errors. Look at the pictures with the Read tool, fix what is broken, ugly, hard to see, unrecognizable or empty, and check again. Stop when you are satisfied.

Everything not written above is your decision: art style details, colours, sky, lighting, effects, animation, extra life in the city. Make it as detailed, colourful and polished as you can.

Your city will look different from mine. Each run gives a new result.
