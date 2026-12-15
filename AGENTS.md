# Project

The marketing website. It is plain HTML and CSS. GitHub Pages serves the repository root from `main`.

- Keep the site free of a build step, unless a task asks for one.
- `404.html` is the page for a missing address. Its links start with `/`, because GitHub Pages serves it at any path. Keep it out of `sitemap.xml`.
- `llms.txt` gives AI assistants a short summary of Symly and links to the pages. Change it when a fact in it changes on a page.
- `index.html` is the marketing page. `flow.html` follows one fictional Monday through the five parts of Symly. `about.html` is the page about the company. `compliance.html` gives the security and NHS standards and the security contact. `privacy.html` is the privacy notice. `complaints.html` is the complaints procedure. `accessibility.html` is the accessibility statement. `styles.css` holds the shared styles.

## Legal documents

The site shows three legal documents as pages. Each page repeats the text of a Word master. The masters are in Google Drive, in `My Drive/Symly/03 Compliance & Security/05 Privacy Notices & Terms/Website`. Each version of a master is its own file, named `<Name> v<version>.docx`. The file with the highest version is the newest. Never delete or overwrite an old version. These are the current masters:

- `privacy.html` is the privacy notice. Its master is `Privacy Notice v2.1.docx`.
- `complaints.html` is the complaints procedure. Its master is `Complaints Procedure v1.1.docx`.
- `accessibility.html` is the accessibility statement. Its master is `Accessibility Statement v1.0.docx`.

To change a legal document, do these steps:

1. Save the Word master as a new file with the next version in its name. Change the text in the new file.
2. In the master, set the "Last updated" date and update the "Document control" and "Version history" tables.
3. Get the owner to approve the new version in the master.
4. Make the page repeat the same text, sentence for sentence.
5. Set the version and the "Last updated" date on the page. Use the values from the master.
6. Add a row to the "Version history" table on the page. Use the version, the date and the change from the master.
7. Keep the heading ids, because other apps link to them, for example `privacy.html#symly-administrators`.
8. Set the `<lastmod>` of the page in `sitemap.xml`.

- Do not write a page in a different text from its Word master.
- Do not put the "Document control" table of a master on its page.
- Do not put the "Author" or "Approved by" columns of the version history on a page.

## How to work

Do these steps for each change:

1. Create a branch and a worktree in `../worktrees/dental-website/`. Do not work in the main checkout.
2. Make the change. Follow the rules in the sections below.
3. Run the checks in [Verification](#verification).
4. Start two adversarial review agents to review the change. Fix each issue that they find.
5. Do an aggressive cleanup pass on the changes.
6. Report what you ran, what failed, what is not finished, and what you skipped and why.
7. After the merge, clean up as [Branches and worktrees](#branches-and-worktrees) says.

- Change only what the task needs. Leave other work alone, and commit only your files.
- When you replace markup or styles, delete the old markup or styles.
- After a CSS change, update the `styles.css?v=` hash in every page. The hash is the first 10 characters of the SHA-256 of `styles.css`. Run this command:

  ```sh
  H=$(shasum -a 256 styles.css | cut -c1-10); sed -i '' "s/styles\.css?v=[0-9a-f]*/styles.css?v=$H/" *.html
  ```

- When a page changes, set its `<lastmod>` in `sitemap.xml` to the date of the change. Any change to the file counts.
- The `dateModified` in the JSON-LD of a page follows a change to the visible content only.
- When you move an asset, update its references.

## Branches and worktrees

Put each worktree in `../worktrees/dental-website/<name>`. The shared `worktrees` folder is next to the main checkout. Do not put a worktree in the repo folder, because tools scan it. Do not put a worktree loose next to the repo folder.

- In the main checkout, create one with `git worktree add -b <branch> ../worktrees/dental-website/<name> main`.

When your work merges into `main`, clean up after it at once. Do not ask the user first:

1. Delete the branch locally and on the remote.
2. Remove each worktree that you made.
3. Run `git worktree prune`.

- Do not delete a branch or worktree that has unmerged commits or uncommitted changes.
- Do not remove a locked worktree. Another session uses it.
- Do not delete `main`. GitHub Pages serves the site from it.

## Destructive actions

Ask the user before each destructive action. Do it only after a clear yes, or when the request already allows it.

- These git actions are destructive: delete a branch, force-push, rewrite or amend pushed history, and `git reset --hard`.
- These actions are also destructive: delete files, worktrees or data, and drop or change a database.
- Name the action and its targets. Say if you can undo it.
- A yes for one action does not apply to the next action.
- The cleanup after a merge needs no yes. [Branches and worktrees](#branches-and-worktrees) gives its steps and limits.

## Writing

Write docs, code comments, commit messages and PR descriptions as a TLDR:

- Give only the short summary: what it is, what it does, or what changed.
- Leave out background, history and detail that the reader does not need.
- Add more detail only when someone asks for it.

Code, commands, file names and page copy are not in this rule.

## Design and content

- Use the CSS variables and shared styles that exist. Do not make new ones for the same purpose.
- Keep the warm paper, plum and mint palette, the system fonts and the responsive product illustrations consistent.
- Use `assets/symly-logo-512.png` for the brand mark in the header and footer, and `assets/symly-wordmark.svg` for the wordmark. `favicon.svg` is the browser icon and the mark in the illustration on `index.html`. Keep other artwork in `assets/`.
- When you edit `assets/symly-dental-social.svg`, generate the 1200×630 sharing PNG again.
- Keep illustrations true to the app, and use fictional data only. Never include secrets or real patient data.
- The primary action is "Book a demo" through `hello@symlydental.com`. Pricing is by enquiry.
- Wrap the `<body>` content of every page in `<!--email_off-->` … `<!--/email_off-->`.
- The CSP blocks the email-decoding script of Cloudflare. Without the wrapper, addresses show as "[email protected]".
- `.well-known/security.txt` gives the security contact. `.nojekyll` lets GitHub Pages serve the dot-folder.
- The owner renews `security.txt` each year.
- `compliance.html` gives the status of Cyber Essentials, the DSPT and DCB0129. Check each status change with the owner.
- When `compliance.html` changes, set its "Last updated" date and the `dateModified` in its JSON-LD.
- The compliance summary at the top of `compliance.html`, the FAQ on `index.html`, the standards on `flow.html` and `llms.txt` repeat the compliance dates. Change all of them together.
- The DSPT is the NHS Data Security and Protection Toolkit. DCB0129 is the NHS clinical risk management standard for health IT manufacturers.
- The security text on the site may only repeat the security measures in the data processing agreement. Change the agreement first, then the page.
- Do not use absolute words such as "never", "every" or "at any time" in security text.
- You can use an absolute word only for a measure that is verified in production.
- The DSPT assessment is valid to 30 June 2028. Publish a new assessment before then, or remove the claim from `compliance.html`, `index.html`, `flow.html` and `llms.txt`.
- The Cyber Essentials certificate expires on 18 November 2027. Renew it before then, or remove the claim from `compliance.html`, `index.html`, `flow.html` and `llms.txt`.
- The company is Symly Ltd. The product is Symly. Do not use "Symly Dental" as a name.
- Check new product claims with the owner.
- Do not invent prices, testimonials, guarantees or certifications.
- Keep the company details and the privacy link.
- When data collection or providers change, update the privacy notice.
- Keep the metadata, canonical URLs and the sitemap consistent with `https://symlydental.com/`.
- Keep `data-nosnippet` on fictional previews.

## Verification

- Check the changed layouts at desktop and mobile widths. Also check the links and assets.
- Run `git diff --check`.
- A change to documentation only needs a review of the diff.
- Do not report a blocked check as passed.
