# Pak Indie Game Devs: requests

This is where you ask for changes to the [Pak Indie Game Devs](https://pigd.example) game index. Nothing is built here. It only holds the request forms.

The website's own repository is **private**. Requests opened and approved here are applied to it automatically.

## What you can do

Open a new issue and pick a form:

- **Submit a game**: suggest a Pakistani game for the index.
- **Request an edit**: fix a title, studio, description, release date, genres, the Pakistan connection, or report AI use that was not disclosed.
- **Remove a game**: ask for a game to be taken out.

A maintainer reads every request by hand. Answers that do not match the Steam page or cannot be checked will not be applied. Lying on a form disqualifies it.

## What happens when a request is approved

1. A maintainer adds the `approved` label to the issue.
2. A workflow in this repo checks out the private website repo and reads your answers from the issue.
3. Submitted games are filled in from their Steam page. Edits and removals are written to the site's data files.
4. The site is built to check it still works, then the change is pushed to the private repo's `main` branch.
5. The site deploys, usually within a few minutes. The issue gets a comment and is closed.

If something cannot be applied automatically, the issue stays open and a maintainer picks it up by hand.

## How the website is built

- An [Astro](https://astro.build) static site with a CRT and VHS look, written in TypeScript.
- The home page has a 3D carousel of game cases (Three.js).
- Games come from a Steam curator list that is synced into a JSON file every day. Community submissions, maintainer edits and removals are small JSON files layered on top, so a sync never undoes them.
- AI use comes from the game's AI disclosure on its Steam page and from what the submitter answered on the form.

## Maintainers

The workflow needs a repository secret named `WEBSITE_REPO_TOKEN`: a token with write access to the private website repo. `DEPLOY_HOOK_URL` is optional and only needed when the host does not deploy on push. The labels `approved`, `submission`, `edit-request` and `removal-request` must exist.
