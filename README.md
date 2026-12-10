# Make a personal website - online CV and portfolio on GitHub pages

## Files in this template

| File | What it is |
| --- | --- |
| `index.html` |  homepage, with sections for your intro, projects, skills, experience and contact details |
| `projects/project-template.html` | Optional project page example. Make a copy for each project you write up, or delete  |
| `assets/style.css` | Styling - to change the main color, edit `--accent` at the top of the file |
| `assets/photo.svg` | A placeholder photo. Replace it with your own, or delete the image from `index.html` |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are (keep this) |

## This template - personal website

You're making a personal website that works as an online CV and a portfolio of your projects! You'll put the link on your CV, LinkedIn and GitHub profile.

There's no single right way to do this - look at other people's sites and style after any style you like (or come up with your own style). Spend most of your time on the content: your CV and your projects!

This template is at https://github.com/dsep-ethz/website-template. You can use it as it is, change it, or use something else! This is just a starting point.

## Setting up the site

1. Go to https://github.com/dsep-ethz/website-template and click **Use this template → Create a new repository**.
2. Name the new repository `YOUR-USERNAME.github.io` (for example `janedoe.github.io`). Make it Public, then click **Create repository**.
3. In your new repository, go to **Settings → Pages**. Set Source to **Deploy from a branch**, Branch to **main** and the folder to **/ (root)**. Click **Save**.
4. Wait one to two minutes, then go to `https://YOUR-USERNAME.github.io`. If you get a 404 error, wait a little longer, then check the **Actions** tab for errors.
5. To make changes, open a file on GitHub, click the pencil icon, edit the file and commit. The site updates each time you commit. You can also clone the repository and edit the files on your computer.

If you give the repository a different name, the site will be at `YOUR-USERNAME.github.io/repository-name`.

### Changing the address later

You can change the address at any time:

- **Custom domain:** buy one (for example `janedoe.dev`, about $10–15 a year) and add it under **Settings → Pages → Custom domain**. Follow GitHub's DNS instructions and tick **Enforce HTTPS**.
- **New username:** change your GitHub username under **Settings → Account**, then rename the repository to match. Links to the old address will stop working.

## What to put on it

Write the content first, then build the site. The site should have these parts:

| Part | What to include |
| --- | --- |
| Intro | Your name, programme, interests, and the kind of job you want |
| CV | Education, experience, skills, and a PDF to download |
| Projects | 3–5 projects, each with a short summary and links |
| Project pages | Optional: a longer write-up for one or more projects |
| Contact | Email, LinkedIn, GitHub |

### Intro

```markdown
I'm [NAME], a [PROGRAMME] student at ETH Zurich, graduating in [MONTH YEAR].
I'm interested in [AREAS, e.g. biodiversity, spatial data, climate policy].
Before this I [BACKGROUND, e.g. studied economics / worked as an analyst].
I'm looking for [ROLE TYPE] roles starting [DATE] in [LOCATION / remote].
```

### CV

- **Education:** degree, university, dates, relevant modules, thesis title
- **Experience:** role, organisation, dates, and what you did, with numbers where you have them
- **Skills:** grouped by type, listing only things you've actually used
- **A PDF of your CV:** name the file `Firstname_Lastname_CV.pdf`, put it in `assets/`, and update the **Download CV** link in `index.html`

### Projects

Write a short entry for each project:

```markdown
### [Project title]
[What question you answered and what data you used: 1 sentence]
[What you found or built, with a number if you have one: 1 sentence]
Tools: [Python, SQL, ...]
Links: [code] [write-up] [demo]
For group projects: [what you did]
```

Your DSEP work counts. For example: the NDVI analysis from STAC data in Module 1, the policy text analysis in Module 2, the spatial optimization in Module 3, the causal inference analysis in Module 4, and your final project.

### Project pages (optional)

If you want to go into more detail on a project, give it its own page. Otherwise, a link to the GitHub repository is enough. A project page could cover:

1. **Summary:** the problem and the result, in 2–3 sentences
2. **Problem:** why it matters
3. **Data:** where it came from and how you cleaned it
4. **Method:** what you tried and why, starting with a simple baseline
5. **Results:** numbers compared to the baseline, with a chart or table
6. **Limitations**
7. **Next steps**

There's a template at `projects/project-template.html`. Your module reflections (a figure, how it was calculated, its limitations, and a technical and critical insight) already follow this structure, so you can reuse them.

### Contact

Use a personal email address, because your university one will stop working after you graduate. Add links to your LinkedIn and GitHub.

### Optional

You can add blog posts, talks, posters or a Kaggle profile. Leave out any section you don't have content for yet.

## Examples and other styles

Look at other people's sites before you decide how yours should look:

- Search for `data science portfolio github.io`.
- Look at the websites of people whose work you follow.
- Ask classmates and graduates of the programme to share theirs.

You don't have to use this template. These options are all free on GitHub Pages:

| Option | Notes |
| --- | --- |
| This template (HTML/CSS) | Simple, with no software to install |
| [Academic Pages](https://github.com/academicpages/academicpages.github.io) (Jekyll) | A research-style site with pages for publications, talks and a CV. You fork it and edit text files. |
| [al-folio](https://github.com/alshedivat/al-folio) (Jekyll) | A minimal academic style that supports blog posts, maths and code |
| [Quarto website](https://quarto.org/docs/websites/) | Builds pages from your R or Python code. A good fit if you already work in RStudio or VS Code. |
| Your own design | Build it however you want |

Whichever you choose, make sure the site is easy to read and works on a phone.

### Turning another project repository into a website (optional/FYI)

Any public repository can have its own website, not just `YOUR-USERNAME.github.io`. It will be at `https://YOUR-USERNAME.github.io/REPO-NAME`. You can use this to publish a project report and link to it from your portfolio.

1. Render your report to HTML in a folder called `docs`, and name the file `index.html`.
   - **Quarto:** add this to `_quarto.yml`, then run `quarto render`:
     ```yaml
     project:
       output-dir: docs
     ```
   - **R Markdown:** run `rmarkdown::render("report.Rmd", output_file = "index.html", output_dir = "docs")`
2. Commit and push the `docs` folder.
3. In the repository, go to **Settings → Pages**. Set Source to **Deploy from a branch**, Branch to **main** and the folder to **/docs**. Click **Save**.
4. After one to two minutes, the report is live at `https://YOUR-USERNAME.github.io/REPO-NAME`.
5. On your portfolio, you can point the project's link to this address

If there's no `index.html`, GitHub shows the repository's `README.md` as the page instead (you might prefer this format, which also works!)

## Tips

### Content

- (optional but helpful) Show 3–5 good projects rather than many small ones. Your module work and final project are good starting points.
- Describe the problem and the result, not just the method. "Protected areas covered X% of priority habitat" tells the reader more than "Used prioritizr".
- Make sure every linked repository has a README, a list of the packages it needs (or an `renv.lock` file), and code that runs from start to finish.
- Keep your name, dates and job titles the same on your site, CV, LinkedIn and GitHub.

### Permissions and privacy

- Check the university's rules before you post solutions to assessed coursework.
- Get permission before you share work from an industry project or an internship.
- Don't publish personal data, confidential data, API keys or passwords. If you commit a key by accident, change the key. Deleting the file doesn't remove it from the Git history...
- Only claim work you did yourself.


Add new projects to the site as you finish them!
