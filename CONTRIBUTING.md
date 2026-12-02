# Contributing to releases

## Set up and verify

Install Node.js and run `node --test tests/*.test.mjs` for automation changes. To verify release binaries, download the assets and their published checksum manifest into one directory, then run `sha256sum -c checksums.txt` if the manifest is named `checksums.txt`.

## Submit a change

Fork the repository and create a branch from the default branch. Keep the change focused. Use a short commit subject such as `docs: clarify local setup` and sign off with `git commit -s`.

Open a pull request against the default branch. Explain what changed, link the issue, and list the checks you ran.
