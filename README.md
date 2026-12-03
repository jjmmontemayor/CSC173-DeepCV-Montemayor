# CSC173 Final Project Template

The final project template lives in the [`final-project/`](final-project/) folder. Copy that folder into the root of your CSC173 course repository so your project sits beside your other course work:

```
<your-course-repo>/
├── ...               # your other course work
└── final-project/
    ├── README.md     # final report (fill in every [bracketed] field)
    ├── proposal.md   # project proposal
    ├── progress.md   # progress report
    ├── images/       # figures referenced by the markdown files
    ├── demo/         # demo GIF and video (CSC173_YourLastName_Final.mp4)
    └── models/       # weights or download scripts
```

## How to add it to your course repository

1. Download this repo (Code → Download ZIP) or clone it.
2. Copy the whole `final-project/` folder into the root of your course repository.
3. Commit and push:
   ```bash
   git add final-project
   git commit -m "Add final project template"
   git push
   ```
4. Put all project code, notebooks, images and demo files inside `final-project/`. Image links in the markdown files are relative to that folder, so keep the `images/` and `demo/` subfolders where they are.
