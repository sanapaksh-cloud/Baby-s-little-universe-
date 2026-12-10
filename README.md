# A Little Universe About Her
Static site, no build step.
## Deploy on GitHub Pages
1. Create a new GitHub repository.
2. Upload everything from this folder (not the folder itself) to the repo root.
3. Settings > Pages > Source: "Deploy from a branch", branch main, folder / (root). Save.
4. After a minute your site is live at https://USERNAME.github.io/REPO/
## Personalise
Edit js/content.js (letters, hidden notes, reminders, reel tasks) and the page text in the .html files.
## Music
A soft generated pad plays by default. To use your own licensed track, add assets/ambient.mp3.

## Deploy on Vercel
This is a static HTML/CSS/JavaScript site and does not need a build step.
1. Import the repository into Vercel.
2. Choose **Other** as the framework preset.
3. Set the Root Directory to the folder that directly contains `index.html`, `css/`, and `js/`.
4. Leave the Build Command empty / set it to **None**. Use `.` as the Output Directory if Vercel asks for one.
5. Deploy. No `vercel.json` is required for this structure.
