# CV Website

Static single-page CV built with plain HTML and CSS.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Root entry — redirects to the CV |
| `cv.html` | The actual CV page (content, layout, print styles) |
| `vercel.json` | Vercel config — static output, clean URLs |

## Deploy

The repo is connected to Vercel, so any push to `main` triggers a redeploy.

```bash
git add .
git commit -m "Add index entry point for Vercel"
git push
```

## Local preview

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Notes

- No build step and no dependencies — plain static hosting.
- `vercel.json` sets `cleanUrls`, so `/cv` also resolves to the CV page.
- Printing the page (Ctrl/Cmd + P) produces a clean A4 CV layout.
