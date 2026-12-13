# Setting up

You will have your own animated GitHub profile README in about five minutes.

1. **Create your copy.** Click **Use this template**, then **Create a new repository**.
   Name it **exactly your GitHub username** and make it **public**. That name is what makes
   GitHub show the repository's README on your profile.
2. **Run it once.** Open the **Actions** tab, choose **Starforge**, and click **Run workflow**.
   If GitHub asks you to enable workflows first, do that. The first run takes a few minutes: it
   draws the animation and the cards. The run also fills in your username and image links, so
   there is nothing to edit by hand.
3. **Look at your profile.** Open `github.com/<your username>`. After the first run your page is
   live, and it refreshes every day on its own.

## Make it yours

- **Pick other presets.** The template draws `atom`. Edit `presets` in `starforge.config.json` to
  change it or add more. The choices are `galaxy`, `tunnel`, `tree`, `atom` and `chess`. If you
  change which ones you use, change the matching `<picture>` blocks in `README.md` too: each preset's
  card is `<preset>-card.svg`, with a `<preset>-card-light.svg` twin.
- **Pick your info cards.** `infoCards` in `starforge.config.json` lists the plain data cards:
  `languages`, `heatmap`, `opensource`, `rhythm`, `graph`, `tech`, `links`, `quote` and `overview`. Each is written as `<card>-card.svg`, so if you
  add or remove one, add or remove the matching `<picture>` block in `README.md` too (copy an
  existing one and change the name; the light twin is `<card>-card-light.svg`). The `graph` card grows once when the page loads and then stands still.
- **Change the colour.** The template uses the cyberpunk skin. For the calmer `default` skin in your
  own accent colour, set `"skin": "default"` and `"skinAccent": "#ff2e88"` in `starforge.config.json`.
  The cyberpunk skin keeps its own colours, so `skinAccent` only works with `"default"`.
- **Motion.** The template runs in `"calm"` mode: the hero and the preset keep moving, in gentle
  steps, and the rest of the page is still, which keeps the page light on slower machines. Set
  `"motion": "full"` for the original smooth motion, or `"still"` for none.
- **Light and dark.** The template draws with no ground and no border, so the cards melt into the
  page whatever its colour instead of sitting on it like a slab, and `"theme": "both"` also writes a
  `-light` twin of every piece (`hero-light.svg` and so on). Each image in `README.md` is a
  `<picture>` that shows the dark file on GitHub's dark themes and the twin on its light theme. The
  twins exist only while `"blend": true` and `"theme": "both"` are both set. If you turn either
  off, replace each `<picture>` in `README.md` with one plain `<img>` of the dark file.
- **Your tech stack.** `techStack` in `starforge.config.json` lists the technologies on the tech
  card, either as a list (`["Python", "C#"]`) or in named groups. It is a list you chose, not a
  measurement. Names are matched however you write them (`C#`, `.NET`, `node.js`); a name with no logo
  is drawn as text and the workflow log warns about it. To remove the card, delete `"tech"` from
  `infoCards` and its `<picture>` block from `README.md`.
- **Your links.** `links` in `starforge.config.json` lists the links on the links card: a label and an
  address that starts with `https://` or `mailto:`, and, only if the site cannot be told from the
  address, an `icon` such as `"github"`. **A link inside an image cannot be clicked on GitHub**, so
  the one-line version under the footer in `README.md` is what makes your links work: every run
  writes the same line to `links.md` on the `starforge-assets` branch, and the workflow log prints
  it, so copy it from there when you change your links.
- **Your quote.** Add `"quote"` to `infoCards` and a `quote` to `starforge.config.json`, either a
  string or `{ "text": "...", "author": "...", "source": "..." }`, and copy one of the `<picture>`
  blocks in `README.md`, changing its name to `quote-card`. It is your text, shown as you wrote it:
  curly quotes become plain ones, accents are dropped, and a character the card font cannot draw
  (an emoji, say) is left out, with a warning in the workflow log.
- **Your private contributions.** By default the workflow can only see your public activity. To
  include private contributions, create a personal access token with the `read:user` scope and
  save it as a repository secret named `STARFORGE_TOKEN`.
- **Your own character.** `heroCharacter` points at `assets/character`, which holds the animation
  strip. To use your own, bake one from a rigged 3D model with the scripts in the
  [Starforge repository](https://github.com/ShyneChikwapulo/Starforge) (see its "Hero card"
  section), and replace the files in that folder. Check that your model's licence lets you publish
  renders of it, and replace `ATTRIBUTION.md` with the credit it needs. To drop the character
  entirely, remove `heroCharacter` from the config.
- **Lighter page.** The page is a few megabytes of animation. Lower `frames` or `quality` in the
  config to make it smaller, at some cost in smoothness.

## If something is wrong

- **My profile shows no README.** The repository must be public and named exactly like your
  username. The workflow prints a warning if it is not.
- **The images are broken.** The workflow has not finished yet. Check the Actions tab; the first
  run publishes the images to a branch called `starforge-assets`.
