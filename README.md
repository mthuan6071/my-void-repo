# GitHub-hosted runner x86-64-v4 probe

This repository checks whether individual `ubuntu-24.04` GitHub-hosted
runners can execute x86-64-v4 software.

Each workflow run allocates eight independent runner samples and performs
three checks on every sample:

1. Verify the five CPU features required by x86-64-v4:
   `AVX512F`, `AVX512BW`, `AVX512CD`, `AVX512DQ`, and `AVX512VL`.
2. Verify that glibc reports the `x86-64-v4` hardware capability as supported.
3. Start the `cachyos/cachyos-v4` container and run its v4 userland.

## Run the probe

Push the repository to GitHub. A workflow run starts automatically on the
`main` branch. It can also be started from **Actions > Check GitHub-hosted
runners for x86-64-v4 > Run workflow**.

Example:

```sh
git remote add origin git@github.com:YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Open the workflow run and inspect its job summary. A successful sample proves
that the VM allocated to that job supports x86-64-v4. It does not guarantee
that future GitHub-hosted runner VMs will expose the same CPU features.

## Why every matrix job checks again

GitHub allocates a separate ephemeral VM to each matrix job. CPU support found
in one job therefore says nothing definitive about the VM assigned to another
job. A real x86-64-v4 package build must keep this check inside each build job.
