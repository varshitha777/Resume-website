# Modern Resume & Bio-data Website

A responsive, multi-page personal website built with HTML, CSS and JavaScript.

## Pages
- `index.html` — Home / personal introduction
- `resume.html` — Resume with education, skills, projects and achievements
- `biodata.html` — Bio-data, educational qualifications, interests and declaration
- `style.css` — Shared styling, responsive layout, light/dark themes and animations
- `script.js` — Mobile menu, theme toggle, reveal animations and footer year

## Run in VS Code (step by step)
1. Download and extract this ZIP file.
2. Open Visual Studio Code.
3. Click **File → Open Folder**.
4. Select the extracted `modern_resume_biodata_website` folder.
5. In the Explorer panel, open `index.html`.
6. If you have the **Live Server** extension:
   - Open Extensions (`Ctrl + Shift + X`).
   - Search for **Live Server** by Ritwick Dey and install it.
   - Right-click `index.html` and choose **Open with Live Server**.
7. Your website opens in the browser. Use the top navigation to visit Resume and Bio-data.

You can also double-click `index.html` to open it directly in a browser. Live Server is recommended while editing.

## IMPORTANT: Personalise before submission
Search and replace the sample details in all three HTML files:
- `your.email@example.com`
- `+91 XXXXX XXXXX`
- `DD / MM / YYYY`
- `Your diploma college`, `Your school`, `YYYY`, `Enter result`
- `linkedin.com/in/your-profile`

Update education years, marks/CGPA, skills, achievements, project descriptions and contact information so they are accurate. Do not publish private details you do not want visible online.

## Change the name / colours
- Search for `Varshitha G.M.` in the HTML files to change the display name.
- Main colours are defined at the top of `style.css` under `:root`.
- Light mode can be selected using the sun/moon button in the navigation. The choice is remembered in the same browser.

## Host it online (GitHub Pages)
1. Create or sign in to a GitHub account.
2. Create a new public repository, for example `resume-website`.
3. Upload all files and the `assets` folder (if you add images later) to the repository root.
4. Open repository **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then click **Save**.
7. Wait for the published URL shown in the Pages section. Open it and test all three pages.

## Troubleshooting
- **CSS not loading:** Check that `style.css` is in the same folder as the HTML files and the filename is exactly `style.css`.
- **JavaScript not working:** Check that `script.js` is in the same folder and linked near the end of each HTML page.
- **Navigation gives 404:** Ensure all three HTML files are uploaded to the repository root with the exact names shown above.
- **Fonts look different:** The Google Fonts import needs an internet connection; the website still works with fallback fonts.
- **Mobile menu not opening:** Ensure `script.js` is present and refresh the page.

No backend or database is required.
