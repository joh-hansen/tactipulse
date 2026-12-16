# TactiPulse Web deployment

The Unity editor does not need to be installed on the developer's computer to produce the browser build. GitHub Actions runs the pinned Unity Editor version in the cloud using GameCI.

## What the workflow does

- Builds the booth scene for WebGL using the repository's `TactiPulseWebBuild.Build` method.
- Uses Unity `6000.6.12f1` and the project's committed build settings.
- Adds Vercel response headers for Unity's Gzip/decompression-fallback files.
- Rejects individual files over 100 MB because Vercel Hobby deployments have a per-file upload limit.
- Stores a downloadable `tactipulse-webgl` artifact for 14 days.
- Deploys to Vercel production automatically on pushes to `main`, once all required secrets are configured.

## One-time setup (account access required)

### 1. Unity Personal license

GameCI requires a Unity license for cloud builds. A Unity Personal license is free, but its license file must be activated once. This does not require installing the Unity Editor or the full WebGL module locally.

Use a computer where Unity Hub can be run (it can be a trusted second computer):

1. Sign in to Unity Hub with the Unity account to be used for CI.
2. Open **Preferences → Licenses → Add → Get a free Personal license**.
3. Locate the generated license file:
   - Linux: `~/.local/share/unity3d/Unity/Unity_lic.ulf`
   - Windows: `C:\\ProgramData\\Unity\\Unity_lic.ulf`
   - macOS: `/Library/Application Support/Unity/Unity_lic.ulf`
4. In GitHub, open **Settings → Secrets and variables → Actions → New repository secret**.
5. Add:
   - `UNITY_LICENSE`: the complete contents of `Unity_lic.ulf`
   - `UNITY_EMAIL`: the Unity account email
   - `UNITY_PASSWORD`: the Unity account password

Never commit the license file or credentials to the repository. Do not send them in chat. Follow Unity/GameCI license terms and return/sign out of the Personal license on the activation computer if required by Unity's seat policy.

### 2. Vercel project and token

1. Sign in at https://vercel.com/.
2. Create a project named `tactipulse`. It can be created without importing/building the Unity source; this workflow uploads the already-built static WebGL output.
3. Create a Vercel access token at https://vercel.com/account/tokens.
4. Find the Vercel Team/Account ID (Org ID) and Project ID in the project's settings or its linked `.vercel/project.json`.
5. Add these GitHub Actions repository secrets:
   - `VERCEL_TOKEN`
   - `VERCEL_ORG_ID`
   - `VERCEL_PROJECT_ID`

Keep these values private. The workflow uses them only for the production deployment.

## Run it

After adding the secrets, open the repository's **Actions → Build and deploy TactiPulse WebGL → Run workflow** and select `main`.

A successful run:
- uploads the `tactipulse-webgl` artifact;
- deploys the static site to the Vercel project;
- displays the production deployment URL in the Vercel CLI output.

Subsequent pushes to `main` that modify `TactiPulse/**` rebuild and redeploy automatically.

## Limits and troubleshooting

- The first Unity build can take a while while packages and the editor image are prepared.
- If the workflow stops at activation, verify the three Unity secrets and the Personal license file.
- If the build fails, inspect the Unity build step logs before treating the site as deployable.
- If a generated file exceeds Vercel's 100 MB per-file limit, deployment is stopped deliberately. The WebGL build must then be reduced or hosted on a platform with a higher file limit.
- A successful deployment is not the same as browser QA. Test loading, keyboard focus, audio, and gameplay in the deployed URL before sharing it as the final demo.
