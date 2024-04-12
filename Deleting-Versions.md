`oclif` does not provide any built in method to delete old versions from S3 storage. To remove previous versions from the update server, use the following command:

```bash
./scripts/delete-s3-version.sh <version>
```

Where `<version>` is the version number to delete (e.g. `1.0.0`).

You must have `jq` and `aws` installed to run this script, and your S3 credentials must be set in the `AWS_` environment variables as described above.

Note that this does not remove the latest version from the public / beta release channels or the apt repo, it only removes the ability for users to update to that specific version from the CLI.