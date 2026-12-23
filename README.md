# Alpine Mail

![Watch a little train cross a mountain lake as the view widens](preview.gif)

[Film with sound](demo.mp4) · [Still](example.png) · [中文](README.zh-CN.md) · [Art direction](prompts.md)

The postcard opens into a mountain pass. Follow the letters painted on the mail cars as the engine crosses the stone arches. Postcard and Valley jump between two moments of the film.

### Rebuild the missing landscape

Three study buttons always sample the **same instant** at the start of the journey.

* **Crop** gives you the central 704 × 800 image.
* **Gray canvas** puts that image on a 1440 × 800 field with 368 pixels of flat RGB (128, 128, 128) on either side. Save in PNG and keep that hard boundary.
* **Uncut** reveals the full drawing at the identical instant. Compare any independently generated extension at both seams. Look for continuous bridge supports, horizon height and window spacing. Many plausible valleys fit the crop.

For a separate run, use Gray canvas with the instructions in the model card. Append an optional scene description from the notes. The [Comfy variant](https://huggingface.co/PrunaAI/P-Q-Image-2.1-Outpaint-Comfy) belongs to the same release. Check the base weights and license before use. The film opens a drawn panorama with sliding panels. Its postcards and final frame are for viewing, not model input.

### Play and compare

Save the raw [index.html](index.html) and open it in a modern desktop or mobile browser. No server or dependencies. Tap the picture to pause, scrub or focus the slider and step with the arrow keys. Sound is optional. Press Play if you prefer reduced motion. Save PNG captures the displayed frame.

Load the [opening](before.png) and [second view](after.png) into [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=alpinemail&utm_campaign=before-after-studio&utm_content=before-after-studio). Choose **Side by side**, adjust the individual images to fit without cropping, then export the comparison as PNG. Only the comparison uses the website. The artwork, motion and music run locally.

Independent, hand-coded study for [P-Q-Image-2.1-Outpaint](https://huggingface.co/PrunaAI/P-Q-Image-2.1-Outpaint). All imagery here comes from this program. No model inference, accounts or API keys are needed. [MIT](LICENSE) covers the original files here. External models and services have their own terms.
