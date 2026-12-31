# Oleksandr Ivanov — personal website

This is a dependency-free static site for GitHub Pages. The CV is served from a GitHub Release so it can be updated without a website commit.

## Updating the downloadable CV

1. Open **Releases** in this repository and create a new release.
2. Attach the current PDF with the exact filename `Oleksandr-Ivanov-CV.pdf`.
3. Publish the release (not as a draft or prerelease).

The website's download button uses GitHub's `releases/latest/download/Oleksandr-Ivanov-CV.pdf` URL, so it follows the newest published release automatically. For a later update, publish another release with the same asset filename; no website change is needed.
