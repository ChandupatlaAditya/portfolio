EDAGS Portfolio — GitHub Pages publishing package

Files:
  index.html                 Main homepage
  edags-case-study.html      Interactive case study
  assets/edags-workflow-enhanced-silent.mp4    Full 1:47, sound-free H.264 demo
  .nojekyll                  Tells GitHub Pages to host static files directly

This package has been optimized by excluding an additional, redundant
original-resolution video file. The included full-length 1600x1004 silent
video is ~64 MB. GitHub web uploads usually limit individual files to 25MB,
so use GitHub Desktop or git on your Mac to upload everything together.

Publishing via Git on macOS, in the extracted folder:
  git init
  git add .
  git commit -m "Publish EDAGS portfolio"
  git branch -M main
  git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
  git push -u origin main

Create a repository named 'portfolio' in GitHub first (preferably without
initial README, license or gitignore to avoid merge conflicts). Sign in
through GitHub CLI, Desktop, or your credential manager as needed.

Then GitHub repository > Settings > Pages > Build and deployment:
  Source: Deploy from a branch
  Branch: main
  Folder: /(root)
  Save

URL: https://YOUR-USERNAME.github.io/portfolio/
You may use any repository name, changing the URL to match.

Important: This site includes real store photos and operational comparisons.
Confirm permission and remove confidential details before making it public.
Financial comparison metrics are preliminary, not verified cost savings.
