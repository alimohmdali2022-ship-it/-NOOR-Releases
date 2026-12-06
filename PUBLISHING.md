# Publishing NOOR v1.0.0

The development repository remains private. This repository contains only release documentation and compiled Windows binaries.

## Release assets

Upload these three files to the GitHub Release tagged `v1.0.0`:

1. `NOOR-Setup-x64.exe`
2. `NOOR-Windows-x64-portable.zip`
3. `SHA256SUMS.txt`

Create the release title `NOOR v1.0.0`, paste the contents of `RELEASE_NOTES_v1.0.0.md` as its description, and publish it as the latest stable release.

The release assets are not stored in Git history. Add them to the GitHub Release asset uploader so the website's `releases/latest/download` links work.

## Website

The private development repository contains a website PR with binary-only release links for all six maintained languages. Merge it and deploy the existing `noor-official` Vercel project only after the public release exists and the latest-download URLs have been checked.

Do not make the private development repository public and do not upload source files or secrets here.
