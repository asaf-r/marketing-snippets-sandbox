# Marketing Snippets Sandbox

Public test repo for the Marketing Snippets Sync WordPress plugin.

## Layout

```
css/test-head-inline.css      → head + inline
css/test-footer-file.css      → footer + file
js/test-head-file.js          → head + file
js/test-footer-inline.js      → footer + inline
js/test-widget.js             → shortcode
sites/sandbox.json
```

## Plugin settings (no token)

Point the plugin at this repo after publishing to GitHub:

| Setting | Value |
|---------|-------|
| Owner | your GitHub username |
| Repo | marketing-snippets-sandbox |
| Branch | main |
| Packing list | sites/sandbox.json |

## Publish

```bash
cd sandbox
git init
git add .
git commit -m "Initial sandbox snippets"
gh repo create marketing-snippets-sandbox --public --source=. --push
```
