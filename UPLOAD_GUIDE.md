# Upload guide — putting this project on your GitHub

You do not need to be a Git expert. Option A (website upload) is enough.

## Before you start
- A free GitHub account (github.com → Sign up). Choose a professional
  username, e.g. `thahiya-mm` or similar — it will appear on your CV.
- This project folder (or the zip file) on your computer.

## Option A — upload through the GitHub website (easiest)
1. Log in to GitHub → click **+** (top right) → **New repository**.
2. Repository name: `student-success-early-warning`
3. Description (copy-paste):
   `Early-warning prediction of at-risk students (OULAD): fairness, calibration and false-alarm costs by prediction cutoff. Python, scikit-learn, Power BI-ready outputs.`
4. Choose **Public**. Do **not** tick "Add a README" (this project already has one).
5. Click **Create repository**.
6. On the next page click **uploading an existing file**.
7. Unzip the project zip on your computer, open the folder, select **everything
   inside it** (README.md, src, results, docs, data, notebooks, LICENSE,
   requirements.txt, .gitignore) and drag it into the browser window.
   - Do not upload the `data/raw` folder if you have it — it is large and the
     download script fetches the data. (The zip already excludes it.)
8. Scroll down, write a short message like `Initial commit: early-warning analysis`,
   and click **Commit changes**.
9. Open the repository page — your README should display with charts. 🎉

## Option B — upload with git commands (if you have git installed)
```bash
cd student-success-early-warning
git init
git add .
git commit -m "Initial commit: early-warning analysis"
git branch -M main
git remote add origin https://github.com/<your-username>/student-success-early-warning.git
git push -u origin main
```
GitHub will ask you to sign in (browser or personal access token).

## Add topics (helps people find it)
On the repository page, click the ⚙️ next to **About** and add topics:
`learning-analytics`, `machine-learning`, `education`, `fairness`,
`scikit-learn`, `python`, `institutional-research`, `early-warning`

## Pin it to your profile
1. Go to your GitHub profile page → **Customize your pins**.
2. Tick `student-success-early-warning` → **Save pins**.

## Profile README snippet (optional, recommended)
Create a repository named exactly your username (e.g. `thahiya-mm/thahiya-mm`),
add a README.md, and paste:

```markdown
# Hi, I'm Thahiya MM 👋

**AI + education + institutional data** — M.Tech Data Science (BITS Pilani),
academic trainer & IT HOD, institutional research and data analytics in UAE
higher education.

- 🔭 Building learning-analytics and generative-AI-in-education projects
- 🛠️ Python · SQL · Power BI · Tableau · scikit-learn · NLP
- 📌 Featured: student-success-early-warning — fairness-aware early-warning
  prediction on the public OULAD dataset
- 📫 Sharjah, UAE
```

## After uploading
Send Muse your GitHub username or profile link, and we will review the live
repository together and plan project #2 (`institutional-kpi-dashboard`).
