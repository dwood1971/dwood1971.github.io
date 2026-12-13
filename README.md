# William Douglas Wood | Technical Writer: portfolio site

This folder is a complete, ready-to-publish website. It uses **GitHub Pages** with the **Minima** theme, which GitHub builds automatically. You don't need to install or run anything on your computer. You write in Markdown, and GitHub turns it into web pages.

This README is for you. It is not shown on the website.

## What's in the folder

```
_config.yml                  Site title, theme, and top menu
index.md                     Home / About page
samples.md                   Writing Samples page (three samples)
approach.md                  "How I Work" page
samples/
  first-time-user.md         Web-article (Markdown) version of "Logging in as a First Time User"
assets/
  main.scss                  Colors and layout tweaks (you can ignore this)
  images/
    first-time-user-security-code.png   Screenshot used in the web article
  samples/
    Doug-Wood-Sample-MFA-Quick-Reference.pdf
    Doug-Wood-Sample-Getting-Started-Guide.pdf
    Doug-Wood-Sample-Logging-in-as-a-First-Time-User.pdf
README.md                    This file
```

## How to publish it (using only the GitHub website)

1. Sign in to GitHub and click **New** (or the **+** menu, then **New repository**).
2. Name the repository **`<your-username>.github.io`**, using your exact GitHub username. For example, if your username is `dougwood`, the repository is `dougwood.github.io`. Make it **Public**. Click **Create repository**.
3. Unzip `portfolio-site.zip` on your computer. Open the unzipped folder.
4. In your new repository, click **uploading an existing file** (or **Add file**, then **Upload files**).
5. Select **everything inside** the unzipped folder, including the `assets` and `samples` folders, and drag it all into the browser window. Drag the contents, not the outer folder, so that `_config.yml` and `index.md` end up at the top level of the repository. Wait for the uploads to finish.
6. At the bottom, click **Commit changes**. (A "commit" just saves the upload as a version.)
7. Go to **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Choose branch **main** and folder **/ (root)**, then click **Save**.
8. Wait one to three minutes. GitHub shows the address at the top of the Pages screen: **https://<your-username>.github.io**. You can check progress on the **Actions** tab.

Optional: in `_config.yml`, remove the `#` in front of the `url:` line and put in your username. The site works without it.

## How to edit a page later

1. In your repository, click the page file (for example `index.md`).
2. Click the **pencil icon** (Edit this file).
3. Make your changes in the text box. The `---` block at the very top of each file is page settings; leave it as it is.
4. Click **Commit changes**. The site refreshes in about a minute.

### Markdown quick reference

| You type | You get |
|---|---|
| `## Heading` | A section heading |
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `- item` | A bullet |
| `1. step` | A numbered step |
| `[link text](https://example.com)` | A link |

For links to your own pages and files, keep the pattern already used in the files, for example `{{ '/samples/' | relative_url }}`. Copy an existing link and change only the path.

## Common tasks

- **Add a writing sample:** Upload the PDF to `assets/samples/` (open that folder in GitHub, then **Add file**, then **Upload files**). Then copy one of the `<div class="sample">` blocks in `samples.md` and update the text and file name.
- **Add a new web article:** Copy `samples/first-time-user.md` to a new file in the same folder, change the `title` and `permalink` at the top, and replace the text.
- **Notes and warnings in an article:** Put the text in a quote, then add the label on the next line:
  ```
  > **Note:** Your text here.
  {: .note}
  ```
  Use `{: .warning}` for an Important or Warning box.
- **Change the top menu:** Edit the `header_pages` list in `_config.yml`.
- **Contact details:** They're at the bottom of `index.md`.

## Before you publish: things to double-check

- **Privacy:** Your phone number and home address are not on the site and your resume is not included. Keep it that way, because a public repository is visible to everyone.
- **Employers named:** Safe-Guard and Vertafore are named on the home page. Your previous HR and payroll SaaS employer is described generically, and the samples don't name the company. Edit `index.md` if you want to change any of that.
- **Samples:** Before you replace any PDF, check it for company names, logos, and copyright lines.
