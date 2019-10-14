## Migrating Repositories

For an environment with multiple clusters you can ensure consistency with repositories across all clusters using the repository sync options in accord. The following describes the process for synchronizing repositories across multiple AE5 clusters.

### Requirements
- Two running clusters where one will be the source and the other the destination
- On the source cluster have the mirroring completed on that system
- Have ssh access between the source and the destination
- Allow password-less sudo on the destination
- Accord is [installed and setup](https://github.com/oldarmyc/accord#setup-conda-environment-and-install-accord) on both the source and destination cluster masters

### Process

On the **source** cluster we want to run the accord backup with the ``--repos-only`` flag, and the ``DESTINATION-IP`` and ``USERNAME`` to use. This will backup the repository database, and start syncing the repositories from the source cluster to the destination cluster.
```sh
accord -a backup --repos-only -u USERNAME -n DESTINATION-IP
```

**Note:** If this is the first sync between the source and destination cluster it could take quite a bit of time depending on the number of channels and packages.

Once the backup is completed, we need to go to the **destination** cluster and run the following restore command with the ``--repos-only`` flag to complete the sync.
```sh
accord -a restore --repos-only
```

**WARNING:** Any repository that was setup on the destination cluster before the restore is started will no longer be valid after the restore completes. Only the repositories on the source cluster that have been synced to the destination cluster will be valid once the restore process completes.

Once completed then the destination cluster is ready to serve out the packages from the repositories.

**Note:** If this is the first time syncing the repositories, then an update to the platform configuration file will be needed to tell the destination cluster to use the synced repositories. You can find more information on that process in the [documentation](https://enterprise-docs.anaconda.com/en/latest/admin/chan-pkg/mirror.html#configuring-anaconda-enterprise).
