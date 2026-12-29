# Prompt Keywords V3

This extension is for stable-diffusion-webui Forge-Neo from Haoming02: https://github.com/Haoming02/sd-webui-forge-classic

It adds keywords using the extra networks syntax. They let you set generation parameters from inside the prompt, and allow randomization of those parameters when combined with the [Dynamic Prompts](https://github.com/abzaloff/sd-dynamic-prompts) extension.

## Install

Go to the `extensions` folder of the WebUI and run:

```
git clone https://github.com/Git-Maniac/sd-forge-prompt-keywords-neo-v3.git
```

Then restart the WebUI.

## Example

When used with Dynamic Prompts, this prompt will pick a random checkpoint each batch:

```
{<checkpoint:animefull-latest>|<checkpoint:wd15-beta1-fp32>}
```

And you can use random choices inside keywords too:

```
<width:{512|768}>, <height:{512|768}>
```

You can also assemble a wildcard list containing text like sampler names to choose from, and deploy it inside the keywords:

```
<sampler_name:__samplers__>
```

## List of Keywords

The extension adds the following special keywords to be used in prompts:

- `<checkpoint:animefull-latest.ckpt>` - SD Checkpoint
- `<cfg_scale:7>` - CFG Scale
- `<distilled_cfg_scale:2.5>` - Distilled CFG Scale (Flux)
- `<seed:1>` - Seed
- `<subseed:1>` - Subseed
- `<subseed_strength:0.5>` - Subseed Strength
- `<sampler_name:Euler a>` - Sampler Name
- `<scheduler:Automatic>` - Scheduler Name
- `<steps:20>` - Sampling Steps
- `<width:512>` - Width
- `<height:512>` - Height
- `<tiling:true>` - Tiling
- `<restore_faces:true>` - Restore Faces
- `<s_churn:0>` - Sigma Churn
- `<s_tmin:0>` - Sigma Min
- `<s_tmax:0>` - Sigma Max
- `<s_noise:1>` - Sigma Noise
- `<s_min_uncond:0>` - Minimum Uncond Sigma
- `<eta:0.5>` - Eta
- `<ddim_discretize:quad>` - DDIM Discretize
- `<denoising_strength:0.7>` - Denoising Strength
- `<hr_scale:2>` - Hires. Fix Upscale By (txt2img)
- `<hr_upscaler:Latent>` - Hires. Fix Upscaler (txt2img)
- `<hr_second_pass_steps:10>` - Hires. Fix Steps (txt2img)
- `<hr_cfg:3>` - Hires. Fix CFG Scale (txt2img)
- `<hr_distilled_cfg:3.5>` - Hires. Fix Distilled CFG Scale (txt2img)
- `<hr_sampler_name:Euler>` - Hires. Fix Sampler (txt2img)
- `<hr_scheduler:Karras>` - Hires. Fix Scheduler (txt2img)
- `<hr_resize_x:1024>` - Hires. Fix Resize Width To (txt2img)
- `<hr_resize_y:1024>` - Hires. Fix Resize Height To (txt2img)
- `<mask_blur:2>` - Mask Blur (img2img)
- `<inpainting_mask_weight:2>` - Inpainting Mask Weight (img2img)

## Compatible extensions

Prompt Keywords is compatible with these four post-processing extensions by [sca-285](https://github.com/sca-285). They are optional. If you use them, you can choose their presets in the prompt:

| Extension | GitHub | Example keyword |
|---|---|---|
| Auto Color Corrector | [sca-285/sd-forge-auto-color-corrector](https://github.com/sca-285/sd-forge-auto-color-corrector) | `<auto_color_corrector:natural>` |
| Living Skin | [sca-285/sd-living-skin](https://github.com/sca-285/sd-living-skin) | `<living_skin:real>` |
| Optical Realism | [sca-285/sd-forge-optical-realism](https://github.com/sca-285/sd-forge-optical-realism) | `<optical_realism:real>` |
| Digital Mastering | [sca-285/sd-webui-digital-mastering](https://github.com/sca-285/sd-webui-digital-mastering) | `<digital_mastering:clean>` |

Each keyword only exists if its extension is installed and enabled. This is checked when the WebUI starts, and the console lists the keywords that are off. A keyword that is off is not suggested and has no effect.

A preset keyword switches its extension on, even if the panel is switched off, and replaces the sliders of the panel. A preset from an XYZ plot axis (`[ACC]`, `[LS]`, `[OR]`, `[DM]` Preset) wins over the keyword. The image info contains the settings of the extension instead of the keyword. An unknown word prints a warning in the console and changes nothing.

Each preset has one short word (the full preset name works too):

`<auto_color_corrector:...>` (Auto Color Corrector):

`standard` Standard, `natural` Natural, `gentle` Gentle, `full` Full Fix, `mood` Keep the Mood, `repair` Repair Only, `tone` Tone Only, `scan` Old Photo Scan, `portrait` Portrait, `night` Night & Low Light, `landscape` Landscape, `product` Product & Studio, `cast` Cast Only, `straighten` Straighten Only

`<living_skin:...>` (Living Skin):

`natural` Natural, `clean` Clean Even Tone, `soft` Soft Beauty, `editorial` Editorial Detail, `matte` Matte Studio, `flash` Flash Fix, `real` Real Skin Restore, `mature` Mature Skin, `body` Body Skin, `sun` Sun-Kissed, `freckles` Freckled, `rugged` Rugged Texture, `glass` Glass Skin, `dewy` Dewy Glow, `warm` Warm Healthy, `porcelain` Cool Porcelain

`<optical_realism:...>` (Optical Realism):

`real` Subtle Real Camera, `portrait` Portrait 85mm f/1.8, `dreamy` Portrait f/1.2 Dreamy, `street` Street 35mm f/5.6, `macro` Macro Close-up, `vintage` Vintage Lens, `film` Film Camera 35mm, `grain` Heavy Film Grain, `promist` Pro-Mist Cinema, `anamorphic` Anamorphic Flare, `city` Night City Glow, `aerial` Landscape Aerial Haze, `fog` Foggy Morning, `backlight` Backlit Rim Light, `dusty` Dusty Night Film, `flash` Digital Flash, `streaks` Anamorphic Night, `star` Star Filter Night, `cathedral` Cathedral Light, `miniature` Miniature World, `swirl` Swirly Vintage Portrait, `bubble` Soap Bubble Bokeh, `vhs` VHS Home Video, `crt` CRT Screen, `hexagon` Hexagon Night Bokeh, `glitch` Glitch Art, `retro` Retro Glass, `retrodeep` Retro Glass Deep, `panning` Panning Motion, `disposable` Disposable Camera, `fisheye` Fisheye Action Cam, `telephoto` Telephoto Compression, `haze` Golden Hour Haze, `glamour` Soft Focus Glamour, `candle` Candlelit Room, `concert` Concert Smoke, `cctv` Security Camera

`<digital_mastering:...>` (Digital Mastering):

`clean` Natural: Clean Polish, `vivid` Natural: Vivid Pop, `matte` Natural: Soft Matte, `crisp` Natural: Crisp Clear, `hdr` Natural: HDR Detail, `night` Natural: Night Clean, `food` Natural: Food Warm, `studio` Portrait: Studio Skin, `glamour` Portrait: Soft Glamour, `skin` Portrait: Golden Skin, `editorial` Portrait: Editorial Crisp, `lowkey` Portrait: Low-Key, `boudoir` Portrait: Boudoir Warm, `porcelain` Portrait: Porcelain, `portra` Film: Portra Golden, `olive` Film: Olive Signature, `amber` Film: Tungsten Amber, `emerald` Film: Emerald, `ektar` Film: Travel Ektar, `crimson` Film: Red Neon Night, `kodachrome` Film: Kodachrome, `velvia` Film: Velvia, `slide` Film: Cool Slide Stock, `faded` Film: Faded Vintage, `bleach` Film: Bleach Bypass, `cross` Film: Cross Process, `instant` Film: Instant Photo, `superia` Film: Superia Green, `summer` Film: Summer Gold, `tungsten` Film: Tungsten 800, `pastel` Film: Pastel Negative, `teal` Cinema: Teal & Orange, `blockbuster` Cinema: Blockbuster, `moody` Cinema: Moody Dark, `digital` Cinema: Digital Green, `neonoir` Cinema: Neo-Noir Blue, `dusty` Cinema: Dusty Night, `daynight` Cinema: Day for Night, `desert` Cinema: Desert Heat, `western` Cinema: Bronze Western, `clinical` Cinema: Clinical Cold, `chungking` Auteur: Chungking Neon, `love` Auteur: Mood for Love, `fallen` Auteur: Fallen Angels, `2046` Auteur: 2046, `happy` Auteur: Happy Together, `hongkong` Auteur: Hong Kong 90s, `saigon` Auteur: Saigon Rain, `street` Auteur: Matte Street, `anamorphic` Auteur: Golden Anamorphic, `thriller` Auteur: Sickly Thriller, `nordic` Auteur: Nordic Noir, `symmetry` Auteur: Pastel Symmetry, `golden` Mood: Golden Hour, `bluehour` Mood: Blue Hour, `lavender` Mood: Lavender Dusk, `cyberpunk` Mood: Cyberpunk Neon, `autumn` Mood: Autumn Warmth, `arctic` Mood: Arctic Cold, `flash` Mood: Flash Snapshot, `anime` Mood: Anime Vivid, `candle` Mood: Candlelight, `fog` Mood: Foggy Morning, `vaporwave` Mood: Vaporwave, `tropical` Mood: Tropical Summer, `silver` B&W: Classic Silver, `noir` B&W: Hard Noir, `infrared` B&W: Infrared, `sepia` B&W: Sepia, `selenium` B&W: Selenium, `cyanotype` B&W: Cyanotype, `greymatte` B&W: Soft Matte, `red` Splash: Red Accent, `yellow` Splash: Golden Yellow, `blue` Splash: Neon Blue, `green` Splash: Emerald Green, `pink` Splash: Pink Bloom, `subject` Splash: Subject in Colour

## Behavior

- Keywords are applied *per batch*, not per prompt. Only the first prompt of a batch is evaluated.
- If the same keyword appears several times, only the first one counts.
- `<checkpoint:...>` is loaded first, wherever it sits in the prompt, before LoRAs and all other keywords.
- Boolean keywords (`tiling`, `restore_faces`) accept `1`, `true`, `yes` and `on`. Any other value means off.
- Numeric values are clamped to a minimum: `steps` >= 1, `cfg_scale` >= 1, `width`/`height` >= 64 (rounded down to a multiple of 8), and so on.
- Names of samplers, schedulers, upscalers and checkpoints are case-sensitive.
- All keyword tags are removed from the prompts once they are applied (positive, negative and hires prompts, and the infotext). Other tags, such as LoRA tags, are kept in the infotext.

## Autocomplete

Type `<` in a prompt box (positive or negative, txt2img or img2img) to get a list of all keywords. Typing more letters filters the list, e.g. `<cf` shows `cfg_scale`. Some keywords also suggest their values, e.g. `<sampler_name:` lists the samplers, `<checkpoint:` your checkpoints.

- This needs [Tag Autocomplete](https://github.com/DominikDoom/a1111-sd-webui-tagcomplete). The keywords are added to **its** list: your LoRAs come first, the keywords follow. There is only one list, nothing is drawn on top of anything. The LoRAs keep their normal order and look. Without Tag Autocomplete there are no suggestions (the keywords themselves still work).
- `<checkpoint:` shows your checkpoints in blue (like LoRAs) with their preview image (the same image as in the Checkpoints tab: `name.png` or `name.preview.png` next to the model file).
- The list comes from the script itself, so new keywords appear without any extra work.
- Can be switched off in the settings. Reload the page after changing it.

## Settings

Settings section `Prompt Keywords` (key `prompt_keywords`) contains the options `prompt_keywords_debug` ("Print debug messages") and `prompt_keywords_autocomplete` (keyword suggestions when typing `<`).

## FORK

I'm not a Python expert but I fixed some issues as best as I could.

1. `width` and `height` keywords are working again.
2. Keywords are updated and applied once per batch. They were applied per batch, but updated per prompt before.
3. Keywords are updated and applied once per `XYZ Plot` despite `Batch Count`. Use `Infinite Generation` instead of setting `Batch Count`, so keywords are updated and applied per generation.
4. Keywords are removed from the prompt once they are applied. They used to stay in the prompt before, distracting you.
