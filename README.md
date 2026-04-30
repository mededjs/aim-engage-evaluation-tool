# AIM-ENGAGE Faculty Evaluation Tool

This is a static, GitHub Pages-ready version of the AIM-ENGAGE faculty evaluation mockup.

## What this site does

- Opens as a standalone web tool outside Canvas
- Preserves the interactive tabs, AI draft simulation, rating selection, and documentation quality scoring
- Requires no backend, database, or server setup

## Deployment steps using GitHub Pages

1. Create a new GitHub repository, for example: `aim-engage-evaluation-tool`.
2. Upload these files into the repository root:
   - `index.html`
   - `.nojekyll`
   - `README.md`
3. Commit the files to the `main` branch.
4. Go to repository **Settings**.
5. Select **Pages** in the left sidebar.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select:
   - Branch: `main`
   - Folder: `/root`
8. Save.
9. Your site will publish at:

   `https://YOUR-GITHUB-USERNAME.github.io/aim-engage-evaluation-tool/`

## Canvas launch button

After the GitHub Pages URL is live, paste this into a Canvas page using the HTML editor and replace the href URL:

```html
<a href="https://YOUR-GITHUB-USERNAME.github.io/aim-engage-evaluation-tool/" target="_blank" rel="noopener noreferrer"
   style="display:inline-block;padding:14px 22px;background:#1a2340;color:white;text-decoration:none;border-radius:8px;font-weight:500;font-family:Arial,sans-serif;">
   Launch AIM-ENGAGE Evaluation Practice Tool
</a>
```

## Important privacy note

This version is a frontend-only simulation. It does not save learner/faculty entries anywhere. Do not include real trainee names, patient details, or protected health information unless the tool is later moved into an approved institutional environment with appropriate privacy, security, and IRB review.

