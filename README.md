# Pocket Beta website

The public pages for Pocket Beta, hosted with GitHub Pages:

- `index.html`: home page
- `privacy/`: Privacy Policy (linked from the app and the store listings)
- `terms/`: Terms of Use (linked from the app's sign-up screen)

To change a page, edit its `index.html`, commit and push. GitHub publishes it within a minute or two.
If the terms change in a way people must agree to again, also bump `TERMS_VERSION` in the app (`src/lib/legal.ts`).
