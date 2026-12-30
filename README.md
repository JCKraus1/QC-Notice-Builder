# QC Notice Builder (ITG · Tillman Markets 1 & 3)

Drag and drop Phase 1 and/or Phase 2 QC inspection reports (.docx). The tool writes the correction notice for the company you choose, fills the To/CC lines from the company directory, and opens it in Outlook.

## Files

| File | What it is |
|---|---|
| `index.html` | The tool. Runs entirely in the browser; reports are never uploaded. |
| `directory.json` | Company directory (names, To/CC addresses) and the Always CC list. Shared by everyone who uses the tool. |

## Publish on GitHub Pages

1. Put both files in a repo (root or a folder such as `qc-notice-builder/`).
2. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`. Save.
3. After a minute the tool is live at `https://<username>.github.io/<repo>/` (add `qc-notice-builder/` if you used a folder).
4. Send that link to supervisors, or add it to SharePoint with the Embed web part.

## First use (each supervisor)

Click **My signature** at the top and enter your signature. It's saved in your browser, so every notice you create is signed by you.

## Updating the company directory

- **For everyone:** edit `directory.json` in the repo (GitHub → file → pencil icon → commit). Everyone gets the change the next time they open the tool.
- **Easier way:** open the tool, click **Company directory**, make the changes, click **Save directory**, then **Copy directory.json** and paste it over the file in GitHub.
- Changes saved in the tool without updating GitHub apply to that browser only.

Separate multiple addresses with a semicolon. Companies marked **Internal** get the in-house punch-list wording with no back charge.

## Notes

- A GitHub Pages site on a public repo can be opened by anyone with the link, and `directory.json` can be read by anyone who finds it.
- Attach the QC reports in Outlook before sending; the tool can't attach files.
