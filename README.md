# CSC173 Final Project Template

The template is the [`final-project/`](final-project/) folder. Copy it into the root of **the same CSC173 repository you already use for your activities** (where `activities/lecture03/` from the *Computer Vision on Your Own Photos* activity lives). Do not create a new repository.

```text
student-csc173-repository/
├── activities/
│   ├── lecture03/              # Computer Vision on Your Own Photos (already there)
│   └── ...
├── midterm/
│   └── individual-reflection.md
└── final-project/              # ← copy this folder
    ├── README.md               # final report: fill in every [bracketed] field
    ├── proposal.md             # project proposal
    ├── progress.md             # progress report
    ├── requirements.txt
    ├── notebooks/              # training and evaluation notebooks or scripts
    ├── results/                # figures, curves, demo GIFs used in the reports
    └── presentation-link.md    # slides and demo video links
```

## How to add it

1. Download this repository (Code → Download ZIP) and unzip it.
2. Copy the `final-project/` folder into the root of your CSC173 repository, next to `activities/`.
3. Commit and push:
   ```bash
   git add final-project
   git commit -m "Add final project template"
   git push
   ```
4. Keep all project work inside `final-project/`. Image links in the Markdown files are relative to that folder, so save figures in `final-project/results/`.
5. For each deliverable (proposal, progress, final), submit your repository URL and the commit hash on Moodle.
