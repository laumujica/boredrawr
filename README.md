![Boredrawr — Stop searching for inspo. Start making.](img/boredrawr-social.png)

# Boredrawr

**From a visual identity to a working creative tool.**

Boredrawr is a free prompt generator for short creative exercises. It started with a familiar experience: spending so much time looking for inspiration that it becomes difficult to begin.

The idea was to offer a small starting point—an unexpected prompt and a short amount of time to make something, without worrying about a polished result.

**[Open the web app](https://boredrawr.web.app/)** · **[Read the case study](https://lauramujica.com/pages/projects/boredrawr/)** · **[Explore the visual identity on Behance](https://www.behance.net/gallery/223417035/Boredrawr-Naming-Visual-Identity)**

![Boredrawr homepage with creative modes, time limits and the prompt generator.](docs/images/boredrawr-home.jpg)

## From brand to interface

I created Boredrawr’s concept, name, and visual identity, then explored how that identity could become an interactive experience.

The first interface included more ways to control randomness. As the project evolved, I simplified the experience around a few choices: select a creative mode, choose a timer, and get a prompt. The visual identity became the foundation for the interface and its components.

An early informal test revealed that it wasn’t clear where the activity was meant to happen: one person tried to draw directly on the screen. I used that feedback to clarify that people can create on paper or with their preferred tools.

## How I built it

I developed the visual identity manually and created a script to generate the presentation boards. Those boards later served as the visual reference for Claude to help produce the first version of the web app.

I used ChatGPT to help organize the code and prompt data, connect the project to Firebase Hosting, and make subsequent refinements. Throughout the process, I defined the direction, reviewed the outputs, and decided what belonged in the final experience.

The site is deployed through GitHub Actions and Firebase Hosting. I also added Google Analytics and registered the site with Google Search Console to support measurement and search monitoring.

The app combines words and templates from local JSON files to generate prompts. **It does not use AI to generate prompts during use.**

## What works today

- Four creative modes: Draw, Doodle, Write, and Free.
- Five time limits, from 15 seconds to 3 minutes.
- 896 possible prompt combinations.
- English and Spanish versions.
- A completion count stored in the browser.
- Responsive layout and an FAQ.

Boredrawr runs in the browser and does not store drawings or writing.

## What comes next

- Continue refining visual legibility.
- Expand and curate the prompt vocabulary.
- Gather user feedback to guide further improvements.

---

**Laura Mujica · 2026 ⚡**  
[lauramujica.com](https://lauramujica.com/)
