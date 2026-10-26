# Limits

* Tried with one and two kerbals in stock pods and one kerbal outside, on the launch pad, and in flight up
  to 14 km. In the cockpit view of a one-seat pod (tried 2026-10-19) the game shows no portrait, and the mod
  draws and holds nothing. With three in a three-seat pod (2026-10-19) the game's gallery shows two at once at
  1280 x 720, and those two are drawn; three at once, on a wider screen, not tried. Not yet with parts from other mods.
* The heads' ride (since 0.2.0) is for the crew inside the craft flown: a kerbal outside the ship is left as the
  game draws them.
* Nothing of the game's is replaced or switched off for good: its own timer for each portrait is stopped only
  while the mod draws that portrait, as the game stops it for a hidden one (since 0.2.0; until then the game still
  took a picture of its own of each every two seconds), and started again at once when the mod is off, or should
  the mod's pictures of a portrait stop for a second.
* If a later version of the game keeps its portraits differently, the mod says so in the log and on its
  page, and leaves them to the game.
* **Last moments** (since 0.3.0) are for the portraits showing when the kerbal dies: one scrolled out of the gallery's view goes
  as the game has it. The fire's side is guessed (below and to one side) when the pictures are taken ahead, as they are while a
  crash is near; a kerbal outside gets only their helmet camera's last picture, with no fire's light. Where only some of the
  crew die (crew in two cabins), the survivors' portraits may close up under the copies while they play: not tried. Made for
  crew in a Mk1 pod, a Mk1 Cockpit and a Mk1-3 pod in Fragmentation's crashes, and for a kerbal outside blown up the game's own
  way; filmed frame by frame with the Mk1-3 pod's two and the kerbal outside. Not tried with other mods' cabins, nor on Windows.
* **Windows:** tried on Windows 11 (KSP 1.12.5, Direct3D 11, an NVIDIA GeForce RTX 4080 SUPER, 2026-10-09)
  with one kerbal in the Kerbal X's pod on the pad: its page reported "1 portrait inside at 60 a second each
  (0.37 ms a picture); 0.13 ms a frame, 2.2% of the time, at 177 frames a second", and the log had nothing
  from it (that was 0.1.2). Not tried there: several portraits, kerbals outside, a long flight, and what 0.2.0 adds (smooth
  edges, the heads' ride).
* **Linux:** it is plain C# and asks only the game itself for things (no shader, no library of its own), so
  it should work there as on a Mac and Windows; it has never been run there.
