# Low-Poly Frog

A battle-worn little frog with stitches, mittens and a prosthetic leg. Modeled in Blender from a friend's drawing.

| Original drawing | 3D model |
|:---:|:---:|
| <img src="original_art.webp" alt="Original drawing of the frog" height="420"> | <img src="preview.gif" alt="Low-poly frog turning and blinking" height="420"> |

## About

I liked my friend's drawing and wanted to practice on it: turn a 2D character into a 3D model that is ready to be animated. 
If you like her art, you can find her here:

- **TikTok:** [@scavelle_art](https://www.tiktok.com/@scavelle_art)
- **Instagram:** [@art_scavelle](https://www.instagram.com/art_scavelle?evlk=ZTMyMjQwN2MyazJr&utm_source=qr)
  
- Low-poly, flat-shaded style (about 6.8k triangles)
- Mirrored body, with the prosthesis on one leg only
- Looping blink animation
- Prosthesis built from two parts, so the knee can bend later

## Open the project

1. Download the repository (**Code → Download ZIP**) and unpack it.
2. Open `frog_lowpoly.blend` in **Blender 5.3** or newer.
3. Press **Space** to play the blink.

To blink by hand, select `Frog_body` and open **Object Properties → Custom Properties**. The `blink` slider goes from 0 (open) to 1 (closed). It is animated, so clear its keyframes first.

## Files

| File | What it is |
|---|---|
| `frog_lowpoly.blend` | Blender project |
| `original_art.webp` | Original drawing |
| `frog_front.png`, `frog_side.png` | Front and side reference sheets |
| `preview.gif` | Preview animation |

## Roadmap

- [x] Body, face and prosthetic leg
- [x] Mittens
- [x] Blink animation
- [ ] Shorts
- [ ] Cape
- [ ] Rig
- [ ] Idle and walk animations

## Credits

- **Character design and original drawing:** Scavelle. Used with permission; all rights to the drawing belong to the author.
- **3D model:** [tr2n-cicobuff](https://github.com/tr2n-cicobuff). I blocked out the base mesh by following [Grant Abbitt's character modeling course](https://www.youtube.com/watch?v=TwkcUYXK3yA).
