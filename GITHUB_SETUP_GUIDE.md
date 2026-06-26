# GitHub Setup Guide — Varun's Portfolio

## Step 1: Create GitHub Account / Repo

1. Go to github.com → Sign in
2. Click **New Repository** (top right `+` button)
3. Repository name: `portfolio` (or `varun-engineering-portfolio`)
4. Set to **Public**
5. Do NOT initialize with README (we already have one)
6. Click **Create Repository**

---

## Step 2: Initialize and Push from Your Machine

Open terminal in the folder where you downloaded these files:

```bash
cd varun-portfolio

git init
git add .
git commit -m "Initial portfolio commit - all projects and READMEs"

# Replace YOUR_USERNAME with your GitHub username
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git branch -M main
git push -u origin main
```

---

## Step 3: Add Your Actual Code Files

For each project, add whatever code you have:

**Smart Parking System:**
```
smart-parking-system/src/parking_inference.ino
```

**Movie Revenue Predictor:**
```
movie-revenue-predictor/notebook/movie_revenue_predictor.ipynb
movie-revenue-predictor/src/predict.py
```

**RISC Processor:**
```
16bit-risc-processor/src/*.v
16bit-risc-processor/testbench/risc_tb.v
```

Just drag the files into the correct folders and push again:
```bash
git add .
git commit -m "Add source code for projects"
git push
```

---

## Step 4: Pin Your Best Repos

1. Go to your GitHub profile page
2. Click **Customize your pins**
3. Select your portfolio repo + any individual project repos
4. This is the first thing recruiters see

---

## Step 5: Update Your Resume Link

Change the GitHub link on your resume to:
`github.com/YOUR_USERNAME/portfolio`

---

## Pro Tips for ATI Robotics Application

- Add a screenshot or GIF of the parking system running to `smart-parking-system/` folder
- Export your Jupyter notebook as HTML and link it in the movie predictor README
- Add your Vivado waveform screenshots to `16bit-risc-processor/docs/`
- These visuals make a huge difference for hardware PM roles

---

*Questions? All READMEs are written in Markdown — GitHub renders them automatically.*
