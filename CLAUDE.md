# broom-landing-page

The `broom.video` landing page for Broom. Plain static HTML at the repo root, served by Firebase Hosting.

## This repo is PUBLIC

`98ChimpInc/broom-landing-page` is a public GitHub repo. An unlinked page is only unlisted: anyone can find it in the repo, and anything committed stays in public git history even after it's deleted.

Never commit internal docs, proposals, plans, tester or applicant data, keys, or anything else not meant for the public. For a page only the team should see, use a Firebase preview channel deployed from a scratch folder outside this repo.

## Where things deploy

| Site | Source | How |
|---|---|---|
| `broom.video` (and `www`, which redirects to it) | `main` | Firebase Hosting, the `landing` target. Owner-run: `firebase deploy --only hosting:landing` |

- Deploys are the owner's to run, never the agent's
- `firebase.json` publishes the repo root, so every file is served unless it is in its `ignore` list. A new file or folder that is not part of the site goes into that list in the same PR. Ignoring a file only stops it being served ... the repo is still public
- `firebase.json` here declares hosting only. Never add `firestore`, `storage` or `functions`: those live in `98ChimpInc/broom-backend`
- `.firebaserc` is gitignored. The owner binds the target once per clone: `firebase target:apply hosting landing <site id>`
- Share links and the player are not here: they are `app.broom.video`, served from `broom-backend`

## Repo

- Sibling repos, all under `98ChimpInc`: `broom-app-macos` (the Mac app) and `broom-backend` (Firebase). On disk they sit side by side in one `project broom` folder
- Project board: [Broom MVP](https://github.com/orgs/98ChimpInc/projects/10) (org project #10). Put the size (XS / S / M / L) in the issue body too
- Every issue and PR carries the `web` label
- PRs are opened with `gh-agent pr create`, from this checkout
- Legal copy ("Privacy Policy", "Terms") on any page links to the document
