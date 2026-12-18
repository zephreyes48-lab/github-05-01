# Firebase Hosting and GitHub Actions

The static website is served from `public/` and deployed to the Firebase project
configured in `.firebaserc` (`jennica-808a9`).

## Deploy locally

From the repository folder in the VS Code terminal:

```powershell
firebase deploy --only hosting --project jennica-808a9
```

The live site is [https://jennica-808a9.web.app](https://jennica-808a9.web.app).

## Enable automatic GitHub deployment

The workflow in `.github/workflows/firebase-hosting-merge.yml` deploys each
push to `main`. The pull-request workflow creates a temporary preview URL.
Both workflows need a Firebase service-account JSON key stored as a GitHub
Actions repository secret:

1. In Firebase Console, open project `jennica-808a9`, then **Project settings
   > Service accounts > Generate new private key**.
2. In GitHub, open this repository's **Settings > Secrets and variables >
   Actions > New repository secret**.
3. Set the secret name to `FIREBASE_SERVICE_ACCOUNT_JENNICA_808A9` and paste
   the complete JSON key as its value. Never commit or share the key.
4. Push the workflow files to `main`, or run **Actions > Deploy to Firebase
   Hosting on merge > Run workflow**.

After a successful run, the live URL is available in the workflow summary and
at `https://jennica-808a9.web.app`.
