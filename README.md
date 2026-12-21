# DAA Portfolio

A responsive, multi-page portfolio for the Design and Analysis of Algorithms course.

## Styling approach
All styling is **inline CSS** written in each element's `style=""` attribute. There is no `css/` folder, no `<style>` block and no CSS framework.
Hover, open-menu and mobile/responsive variants are stored as `data-style-hover`, `data-style-open` and `data-style-max1050/900/600` attributes (inline declarations) and applied by `js/script.js` through `element.style`.
To change a colour or spacing, edit the `style` attribute of the element (and its `data-style-*` attribute if it has one).

## Run locally
1. Extract this ZIP folder.
2. Open `DAA-Portfolio` in Visual Studio Code.
3. Open `index.html` with the Live Server extension, or open it directly in a browser.

## Main sections
- Home: hero header, portfolio overview, featured algorithm topics, and navigation.
- Introduction: course introduction and learning outcomes.
- Self-Learning > Theory: seven theory topic pages.
- Self-Learning > Laboratory: six laboratory topic pages.
- Open-Ended Experiment.
- Learning Reflections.
- About Me.

## Personalize before publishing
- Replace `[Your Name]` and any sample profile details with your own information.
- Add your own profile photograph to `assets/images/` and update the image path on the About Me page if needed.
- Review each topic page and replace any instructional placeholders with your actual notes, code, screenshots, outputs, and observations.
- Add your email or professional links on the About Me page if you want them public.

## Deploy free with GitHub Pages
1. Create a GitHub repository and upload the contents of this folder.
2. Open repository **Settings > Pages**.
3. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. Wait for GitHub Pages to publish the site and open the provided URL.

All internal links use relative paths so the site can be hosted from the repository root or a GitHub Pages project site.
