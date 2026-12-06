# Alkehbulan train

Playable demo: https://akhiyusuf.github.io/alkehbulan-train/

Works on a phone or a computer. On a phone, hold Throttle or Brake (or tap once to keep it on); tap Bell, Whistle, or Camera. Sound starts on the first tap.

Track: X (or the Switch button) throws the next switch ahead, G (New track) makes a new random layout, H returns to the demo layout, N toggles the map. Add `?seed=123` to the address to load a particular layout.

Structures (stage 2): stations (flag stop, board-and-batten depot, large depot with water tower, section house and stock pen), wooden water tanks, pile / framed / deck-truss trestles over ravines, and timber-framed or rock-cut tunnels under block hills. All of them are built from whole 1 m blocks with 16 px skins. Each new layout picks its variants at random. Tunnels are dark inside, with a headlamp, and the sound echoes off the lining.

Interiors (stage 3): ride in the engineer's cab or as a passenger. C (or Camera) cycles chase, side, cab, passenger and free views. E (or the context button) boards, sits by a window, stands up, or goes to the cab and back. Q or Esc leaves. In the coach, walk with WASD or the on-screen stick and drag to look; you can cross the end platforms into the next coach. In the cab, the throttle, reverser, brake, whistle cord and bell rope follow your controls; F holds the firebox door open. The outside of the train is unchanged.

Slopes (terrain): real hills and valleys on the same 1 m block grid. The line climbs and falls on a smooth profile (about 1 % normally, 2 % at most); stations stay level. The ground is cut back 1:1 in cuttings and filled 1:1.5 on embankments, and trestles cross valleys where the drop is more than about 3 m. Tunnels have one of three bores (square timber, round stone horseshoe, or octagon with 45-degree corner blocks) with either portal type. The HUD shows the grade; the train slows uphill, runs on downhill, and the exhaust works harder on a climb. Surface blocks are shaped once when the world is built and stored per cell, and everything underground is whole cubes. For testing, K mines the block you are looking at and J places a plain cube; the neighbouring blocks keep their shape.
