# Contributing to releases

## Set up and verify

Install Node.js and run `node --test tests/*.test.mjs` for automation changes. To verify release binaries, use the assets on the [latest release](https://github.com/flisk-sh/releases/releases/latest). The manifest is always named `checksums.txt`. Download it and the binaries you want into one directory, then check them:

```bash
base=https://github.com/flisk-sh/releases/releases/latest/download
curl -fsSLO "$base/checksums.txt"
curl -fsSLO "$base/flisk-linux-amd64"   # or another binary from the release
sha256sum -c checksums.txt --ignore-missing   # macOS: shasum -a 256 -c checksums.txt --ignore-missing
```

## Submit a change

Fork the repository and create a branch from the default branch. Keep the change focused. Use a short commit subject such as `docs: clarify local setup` and sign off with `git commit -s`.

Open a pull request against the default branch. Explain what changed, link the issue, and list the checks you ran.
