# Flowers for you — HD Web Bouquet

A self-contained browser port of the original LilyBouquet HD Python project. `index.html` contains all HTML, CSS, JavaScript, GLSL shaders, and procedural geometry. No Python, Node, npm, CDN, images, or build tools are needed.

## Preview on your Mac

Double-click `index.html` in Finder. It should open in Safari or your default browser. The page needs a browser with WebGL enabled.

## Publish to GitHub Pages

1. Create or open your public `flowers-for-you` repository at https://github.com/new.
2. Upload `index.html` to the repository root (not inside a subfolder). Optionally upload this README as well.
3. Commit to `main`.
4. In the repository, open Settings > Pages. Select Deploy from a branch, `main`, `/ (root)`, then Save.
5. After deployment, open the URL shown in Settings > Pages. Test it on your phone and Mac before sending the link.

GitHub Pages is publicly accessible. Avoid private information in the note or source.

## Personalize

Open `index.html` in a text editor. Search for `Real flowers may fade` to change the note, or `Flowers for you.` to change the heading. Save and commit again to update the site.

## Controls

Drag to orbit; scroll or pinch to zoom; Bloom again replays the bloom; Rotate toggles slow rotation; Reset view restores the initial camera; A little note opens the message. The R key replays the bloom. Escape closes the note. The page respects reduced-motion preferences for idle swaying and initial blooming.

## Rendering

The port preserves the HD Python petal surface equations, 128 x 80 grid per petal (20,480 triangles), 420 pigment spots and 750 luminous fibers per petal, three six-petal flowers, two buds, leaves and stamens. Geometry is generated locally. Native WebGL replaces PyOpenGL, with a responsive camera and touch controls. The appearance is not guaranteed pixel-identical to the Python application. The bloom uses staged scaling as in the original code, rather than independently unfolding petals.

## Validation

JavaScript syntax and finite geometry generation passed. Browser UI actions and resize were exercised with a mocked WebGL context. The test environment could not initialize a real WebGL context; actual GPU rendering and Safari/iPhone compatibility require local testing.
