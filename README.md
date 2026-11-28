# Precognition HUD assets

Upload the `hud` and `spark` folders unchanged to the root of your public GitHub repository. Send the repository URL to the Lua developer. These files are image assets only: GitHub does not play animations or connect to the game.

## Files
- `hud/crest_border.png` and `hud/crest_inner.png`: complementary cut from the same image. Draw both at the SAME position and size. The interior can be transformed independently; keep the frame still.
- `hud/crest_full.png`: original assembled version for reference or fallback.
- `hud/nameplate_cyan.png`, `hud/nameplate_gray.png`: aligned color variants; gray variant preserves warm lettering where possible.
- `hud/coin_gold.png`, `hud/coin_gray.png`: same dimensions and alignment.
- `hud/eye_tendrils.png`: full transparent eye artwork. Mask/clip it to the crest interior and tune its placement in the renderer.
- `spark/spark_00.png` through `spark_09.png`: transparent 512x512 frames with a common pivot at (256,256). Display in order around 35–45 ms each, adjusting by eye. `spark_master.png` is the extracted still. These frames are abrupt size/brightness flicker variations of ONE generated still, not a hand-animated effect.

## Notes
The supplied crest, plate, coin and eye derive from the user's reference images and are upscaled, not newly high-resolution redraws. The spark is newly AI-generated and extracted onto transparency. Use straight-alpha PNG compositing; load and cache textures once, not every frame. Test how GameSense handles PNG transparency and frame performance. Public hosting does not itself grant rights to use third-party reference artwork.
