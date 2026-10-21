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
