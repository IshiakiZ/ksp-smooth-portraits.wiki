# Limits

* Tried with one and two kerbals in stock pods and one kerbal outside, on the launch pad. Not yet with
  a full three-seat pod's three portraits at once, in the cockpit view, or with parts from other mods.
* The game still takes a picture of its own for each portrait every two seconds. It is left that
  way so that nothing of the game's has to be replaced or switched off for good.
* If a later version of the game keeps its portraits differently, the mod says so in the log and on its
  page, and leaves them to the game.
* **Windows:** tried on Windows 11 (KSP 1.12.5, Direct3D 11, an NVIDIA GeForce RTX 4080 SUPER, 2026-10-09)
  with one kerbal in the Kerbal X's pod on the pad: its page reported "1 portrait inside at 60 a second each
  (0.37 ms a picture); 0.13 ms a frame, 2.2% of the time, at 177 frames a second", and the log had nothing
  from it. Not tried there: several portraits, kerbals outside, a long flight.
* **Linux:** it is plain C# and asks only the game itself for things (no shader, no library of its own), so
  it should work there as on a Mac and Windows; it has never been run there.
