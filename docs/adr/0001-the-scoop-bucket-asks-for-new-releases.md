# 0001. The Scoop bucket asks for new releases

Date: 2026-12-25. Status: accepted.

## Context

`notify-scoop.yml` ran on every release and told [flisk-sh/scoop-bucket](https://github.com/flisk-sh/scoop-bucket) about it. It needs
a secret, `SCOOP_BUCKET_DISPATCH_TOKEN`, that was never set. All 22 runs that GitHub still lists, v1.4.70 to v1.4.94, failed for
that reason, so the default branch here always looked broken, and the task that repairs red branches looked at it again and again.

Nothing was lost by it. The bucket looks for the latest release itself on a schedule, tests it on Windows and publishes it with its own
token. It had 1.4.94 at 15:06 UTC, half an hour after the release.

## Decision

The bucket asks; this repository does not notify. The workflow and the test of its text are removed.

## Alternatives

- **Set the secret.** It would be a token with write access to another repository, to make, store and replace, for a faster update only.
- **Keep the workflow and let it pass without the secret.** A job that does nothing and looks green is worse than no job.

## Consequences

- `scoop update` can lag behind a release. The schedule is hourly, but GitHub skips runs: on 24 and 25 December the gaps were 4 to 8
  hours. If that is too slow, start the bucket's workflow by hand, or bring the notice back with a token from flisk-sh/secrets.
- The bucket still accepts the notice (`repository_dispatch`), so bringing it back needs a change only here.
