# CPR Training Mannequin — Olin HCI Fall 2026

This folder is a static GitHub Pages portfolio for our HCI project. It does not contain or run the NiceGUI training application. No JavaScript, packages, server, or build commands are needed.

## Files

- `index.html` — main portfolio website, all sections and text.
- `styles.css` — colors, typography, layout and responsive styling. Main colors are at the top under `:root`.
- `project-readme.html` — public-facing technical README based on the high-fidelity documentation.
- `assets/` — optimized WebP images from the team's existing assignments and a favicon.

## Preview locally

Unzip the download, open the extracted folder, and double-click `index.html`. Keep `assets/` in the same folder as the HTML files. The website works offline.

## Publish to GitHub Pages

1. Create a new **public** repository on GitHub (for example, `cpr-training-hci`).
2. Click **Add file > Upload files** (or the **uploading an existing file** link if empty).
3. Upload the *contents* of the extracted folder, including `assets/` itself, so that `index.html` is at the repository root. Do not upload the ZIP or a parent folder containing `index.html`. Drag the files and the assets folder into the upload area together.
4. Commit the files to the `main` branch.
5. Go to **Settings > Pages > Build and deployment**. Select **Deploy from a branch**, choose `main` and `/(root)`, and click Save.
6. After deployment succeeds, copy the URL shown in the Pages settings. Usually it is `https://YOUR-USERNAME.github.io/cpr-training-hci/`. Check it in a private/incognito window and on a phone. Submit that URL in Canvas.

## Before final submission

Search for `TODO` in `index.html` and `project-readme.html` to locate editable placeholders.

| Location | What to add or update |
|---|---|
| `hero-media` | Replace the current mannequin image with the best recent photo of the whole system, if available. |
| `final-ui` | Add a screenshot of the final training UI (setup, feedback, or summary). |
| `final-demo` | Add the final video, or a public video link with a still image. |
| `later-photo` | Add an approved photo from the later engagement or usability testing. |
| `usability-results` | Add actual participants/tasks, observations, resulting design changes, and any remaining limitations. |
| `working-artifact` | Replace the pending status with a public link to the hosted demo/test mode or the public code repository. |
| `project-readme.html` | Update integration status, installation instructions, limitations and artifact link after checking the latest build. |

Example: put `final-ui.webp` in `assets/`, then replace the entire `<div id="final-ui" ...> ... </div>` block in `index.html` with:

```html
<figure class="media-frame" id="final-ui">
  <img src="assets/final-ui.webp" alt="Final training interface showing feedback" loading="lazy">
  <figcaption>Final digital training interface.</figcaption>
</figure>
```

Example: put an approved compressed MP4 in `assets/` and replace the final-demo placeholder with:

```html
<figure class="media-frame" id="final-demo">
  <video controls playsinline preload="none" poster="assets/clothed.webp" style="display:block;width:100%">
    <source src="assets/final-demo.mp4" type="video/mp4">
    Your browser does not support embedded video.
  </video>
  <figcaption>Final prototype demonstration. Add a short description or captions for spoken content.</figcaption>
</figure>
```

Example: replace the `working-artifact` span with an actual public link (replace YOUR-PUBLIC-URL first):

```html
<a id="working-artifact" class="button light" href="YOUR-PUBLIC-URL">Try the training interface ↗</a>
```

GitHub Pages serves only static files, so NiceGUI needs a separate host or a public code repository with instructions. Use relative paths such as `assets/final-ui.webp` for files in this website. Avoid leading `/` in paths. Keep video sizes small and use descriptive alt text for images. Remove any remaining placeholder sections or fill them in before submission.

## Privacy and accuracy review

- This folder intentionally excludes raw transcripts, signed consent forms, the team chat, and private SharePoint links. Do not upload those to a public repository.
- The early engagement pictures are cropped to focus on hands/mannequin rather than faces. Confirm that the participant consent covers a public website before uploading those images or interview quotations. If permission is not clear, use team-only reenactment pictures and summarize findings without direct quotations instead.
- The original high-fidelity README describes a prototype still under development; the website distinguishes intended functionality from verified results. Verify all final technical claims against your latest build.
- The course assignment says Fall 2025, but all provided coursework is labeled Fall 2026. The site uses Fall 2026; confirm with the teaching team if needed.
- The green/neutral visual theme is provisional. Actual final UI screenshots were not available; match `styles.css` colors and typography to the final interface once supplied.

## Image sources (team deliverables)

- `brainstorming.webp`, `feedback-storyboard.webp`, `modularity-storyboard.webp`: Team Brainstorming PDF, pages 1 and 5.
- `sensor-mapping.webp`, `compression-testing.webp`, `fabric-components.webp`: IV Round 1 Engagements. The first two are cropped.
- `figma-setup.webp`, `figma-training.webp`, `figma-summary.webp`: IV Sketch and Further Develop Figma, pages 1–2. These are medium-fidelity visuals, not the final UI.
- `clothed.webp`, `breast-attachments.webp`, `foam-layer.webp`, `base-manikin.webp`, `side-extensions.webp`, `electronics.webp`: High Fidelity README.
