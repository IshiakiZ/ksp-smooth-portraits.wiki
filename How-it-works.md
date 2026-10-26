# How it works

The game draws each portrait with a camera of its own pointed at the kerbal in their seat, and lets
each of those cameras take a picture only every 0.10 to 0.15 seconds: seven to ten pictures a second
however fast the game runs, which is why the faces jerk. This mod has the pictures taken as often as
the screen is redrawn (up to a limit you can set) and tells the game's own timers to stand back.

Nothing about a picture is changed. Each is taken by the game's own code with the same camera at the
same size; only how often changes. Turn the mod off in its settings and the game's timers take over
again at once.

**The game's own picture left out (since 0.2.0).** Until 0.2.0 the game still took a picture of its own of
each portrait every two seconds, in the middle of a frame, the same as the one the mod had just taken. Now the
game's timer for a portrait is stopped while the mod draws that portrait, as the game itself stops it while a
portrait is hidden; if the mod's pictures of it ever stop for a second (all its share spent on the others for
long, or anything gone wrong), the game's timer is started again, and the game takes its own until the mod
draws that portrait again.

**Heads shaken by the ride (since 0.2.0).** The game moves only the crew's faces in their portraits (their
expressions, from the g they feel), never their heads. In film from real cockpits and capsules through launches,
staging and landings, a crew lying back in their seats are pressed into them under thrust, their heads held
against the headrests; when the engines stop, the heads swing forward and bob back; and through the roughest of
it (solid boosters above all, and the air near the speed of sound) everything buzzes, heads and the camera on its
mount alike, where liquid engines alone run smoothly. Here each kerbal's head is a weight on a spring and damper
on its neck (two swings a second, a third of the way to still in each, as a head on a neck goes), pushed by what
the craft does less the pull of gravity (as the crew feel it): it leans against the push, back into the headrest
by no more than the headrest gives, forward as far as its straps let, and swings when the push changes. And it
buzzes as the craft does: by its engines' thrust against its weight (a solid booster's three times a liquid
engine's, a jet's least), the air's pressure on it (most near the speed of sound), rough ground at speed. The
portrait's camera shakes a little with the buzz. The head is turned once a frame and put back once the frame's
portraits are taken. In the game (2026-10-19, the test rocket with two solid boosters, Bill in its pod): on the pad,
his head resting back against the headrest (2.5 degrees, all it gives); under the boosters 2.7 to 4 g, the buzz at
its most, his head held there and his face jittering a few pixels in the portrait (his eyes, it turned out: see
below); after they burnt out 1.4 to 1.7 g on the liquid engine alone, the buzz under half; at the engine's cut-off,
weightless, his head off the headrest and a little forward.

**The eyes kept in their sockets (2026-10-20).** The owner, of the crew's portraits at a launch: "eyes are not
attached. They're trying to be set back into the position they're originally at, but they keep falling out of place
and going back." Until then the head was turned only for its picture, at the very end of the frame. By then Unity had
already made the frame's skin of the face (a mesh on many bones) from the bones as they were, while the eyeballs and
pupils (each on a single bone) were drawn where the turned bones put them. So the eyes slipped out of a still face by
as much as the head leant and buzzed, and came back for the next frame. Now each head is turned once a frame, after
the face's animation (in LateUpdate), and the face's skin is made from its bones at each picture (the skinned meshes'
`forceMatrixRecalculationPerRender`). Measured on Bob's launch from the pad, every frame the recorder could take (about
16 a second): frames in which the eye's edge moved 2 px or more against the face's edge, 45 of 190 before, 11 of 140
after, as with the ride switched off (10 of 135). The face itself now moves with the buzz (0.64 px a frame, from 0.46).
Turning the head earlier alone halved it (24 of 139); the skin made at each picture did the rest. The kinds of thing
that were ruled out on the way (the game's expressions, which Smooth Portraits only draws more often; the seat camera;
Kerbal Skins' pupils) and the development build's probe of the faces (`SmoothPortraits.FaceProbe`: Faces, Joints, Tree)
are in TODO.md, "2026-10-20, 17:44".

## Last moments (since 0.3.0)

Asked for on 2026-10-25, with Fragmentation's cockpits that break up: "Have a cool explosion animation in the Kerbals' portraits when
they die and explode, to make it look cool." The game takes a dead kerbal's portrait away the instant they die (the gallery despawns
it, and the cabin the portrait's camera looks at goes with their part). Now, when a part with crew in it is about to go (the game's
`onPartWillDie`, before it kills them), each of them whose portrait is showing gets a copy of it, laid over it on the same canvas
(the picture in its mask and the tag with their name, none of the portrait's workings); the game's own is hidden and taken away as
ever, and the copy plays out what the cabin's camera saw, then goes. It plays on only once the game says the kerbal is dead
(`onCrewKilled`).

**What it shows**, from film of crashes from cockpit and dashboard cameras: the blow throws the picture about (the camera on its
mount, a few hundredths of the picture, dying away in a few tenths of a second) and their heads on their necks (thrown a little to
the side and forward, on top of what the ride already does to them, faster than a head can follow); a burst of fire floods the
cabin with its light, white at first and too bright for the camera, then orange, low and to one side, flickering as flames do, the
daylight through the windows half lost; the smoke gathers under the cabin's roof and comes down over the picture, darkening it;
then the camera's link goes: the picture tears sideways in bands, more and more, and rolls as it loses its timing, and the game's
own static (new noise every frame, as snow is) comes up through it until it is all; and the copy fades. About two seconds with
fire, a second and a quarter without (a cabin crushed with nothing burning, a kerbal outside struck: the jolt and the loss alone).
It runs on the game's clock: it waits while the game is paused, and keeps with the crash on the screen when the game slows.

**Fire or not:** a blast the game was asked for within 30 m of the part in the last second and a half (the game's `FXMonger`, through
which the game's and every mod's explosions go: its queue looked at after every step of the physics), or 5 kg or more of anything
that burns in the part.

**The light is the cabin's own.** The pictures are the game's own pictures of the kerbal, taken by its own routine with a lamp put
into the cabin and their head turned: for the flash a hard, white-hot light on the fire's side, between their face and the camera
(a lamp behind the seat or under the floor, where the fire may really be, lights nothing the camera sees); for the fire, twice, an
orange one, lower and from a little aside, with the cabin's sunlight and the scene's ambient light turned down for the smoke. The
two fire pictures are shown by turns, by a flicker of the flames' own pace, with the head as it was in both, so that only the light
flickers. So their faces are lit and shadowed by it, not tinted.

**Taken ahead.** A camera's picture taken in the middle of a frame holds the whole frame up while the scene is made ready for
drawing: taken when a kerbal died, the first picture of a frame took 11 to 17 ms, and the frame of a rehearsal was 45 ms against a
median of 25. So while the craft flown could be about to crash (faster than 12 m/s within two and a half seconds of the ground or
the sea, closing fast on another craft near it, or a part of it at more than 85 % of the heat it breaks at), each kerbal's four
pictures are taken again a few times a second, at the end of a frame, where a picture costs a fraction of a millisecond, the fire
guessed below and to one side; at a death they are only picked up (taken there and then only if there are none from the last 0.8 s).
Where the fire turns out to be on the other side, they are lit from the wrong side; that is all. A few seconds into a flight with
crew showing, one copy is made and put away unseen, so that the work done only the first time (36 ms of the first death's frame,
measured) is done there and not in a crash.

**A kerbal outside** (on EVA) has their helmet camera's last picture played out the same way, without the fire's light: there is no
cabin to light.

Three things that went wrong on the way, for whoever changes it: a copy given a canvas of its own was not drawn at all until it was
put on the interface's layer (the interface's camera draws only that one); the portrait's own picture element carries the portrait's
material, whose shader takes no colour, so made black it was drawn white, showed in every gap the shaking and tearing opened, and
did not fade with the rest (it is switched off, and a plain black layer laid under the feed instead); and the game's events take
only a method of an object (a static one throws as it is added).
