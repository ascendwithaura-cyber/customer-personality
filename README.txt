CUSTOMER SPENDING ANALYSIS - WEBSITE

Files
  index.html     the whole website (data is inside this file)
  chart.min.js   Chart.js library (so charts work without any CDN)
  vercel.json    small Vercel settings

Preview on your computer: double-click index.html (needs internet only for the fonts).

Deploy on Vercel (no build step needed)
  Option A - GitHub:
    1. Put these 3 files in a new GitHub repository (files at the top level).
    2. On vercel.com choose Add New > Project, import the repository.
    3. Framework Preset: Other. Leave Build Command and Output Directory empty. Click Deploy.
  Option B - Vercel CLI:
    1. Install Node.js, then run: npm i -g vercel
    2. Open a terminal inside this folder and run: vercel
    3. Press Enter on the questions, then run: vercel --prod
