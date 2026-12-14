# Releasing

Merging into `master` deploys to staging at https://get.pulumi-staging.io.

## Deploy to production

1. [Open a release PR](https://github.com/pulumi/get.pulumi.com/compare/production...master?expand=1) with `production` as the base and `master` as the compare branch.
2. Select **Create a merge commit**. Do not squash or rebase. A merge commit preserves the shared history so Git can tell which changes have already shipped. Squashing or rebasing can cause conflicts in later releases.
3. After merging, verify that the [Production workflow](https://github.com/pulumi/get.pulumi.com/actions/workflows/production.yml) successfully deploys to https://get.pulumi.com.

## Cloudflare cache

If the release updates a cached file, sign in to Cloudflare using the credentials in 1Password.
In the `get.pulumi.com` account, open the `get-pulumi-com-mirror` R2 bucket and delete the cached copy of that file.
The [Cloudflare worker](infrastructure/cloudflare/mirror-worker/src/index.ts) fetches the updated file from the origin on the next request.

For example, after deleting the cached copy of `install.sh`, verify the updated script with `curl -v https://get.pulumi.com/install.sh`.
