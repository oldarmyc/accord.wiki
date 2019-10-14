## Failover Strategy

For an environment that requires redundancy you can configure cluster failover fairly easily. Essentially you have to consistently backup and restore an existing cluster, and run health checks on the primary cluster. If those health checks fail over a certain period of time, then a failover occurs to a backup cluster. The following procedure outlines a possible way to setup the failover.

**Note:** Each environment is different and this is meant as a guide on how it could be setup.

### Requirements
- Two running clusters where one will be the **primary** and the other the **secondary** cluster
- Have ssh access between the **primary** and the **secondary** cluster masters
- Allow password-less sudo between the two cluster masters
- Accord is [installed and setup](https://github.com/oldarmyc/accord#setup-conda-environment-and-install-accord) on both the **primary** and **secondary** cluster masters
- Ability to change DNS entries for both the main and wildcard domain

**Note:** The **primary** and **secondary** clusters do not have to be have the same number or types of nodes. The only requirement for the cluster is that there is an AE5 master, and that it is in a running state. Cluster resources do matter when you are talking about user experience after failover, but is not a hard requirement for it to be successful.

### Setup

On the primary cluster we want to run the accord backup with the ``-s`` flag along with the ``SECONDARY-MASTER-IP`` and ``USERNAME`` to use. This will synchronize the backup from the **primary** to the **secondary** cluster.
```sh
accord -a backup -s -u USERNAME -n SECONDARY-MASTER-IP
```

**Note:** This does synchronize the repositories as well between the two clusters. So the first synchronize might take longer than normal depending on the number of packages that have been mirrored to the **primary** cluster.

Once the backup and synchronization has completed from the primary to the secondary we need to do a restore on the **secondary** cluster. From the **secondary** cluster we need to run a restore using the ``--ingress`` flag as follows.
```sh
accord -a restore --ingress
```

The ``--ingress`` flag ensures that the **secondary** cluster responds and is configured for the primary domain name.

**Note:** Any running session or deployment on the **primary** cluster will not be in a running state on the **secondary** cluster after the restore, and will need to be restarted.

**Suggestion:** In order to ensure that the restore worked as expected it is a good idea to change the DNS from the primary to the secondary cluster. Once changed login and validate that the projects, users, and all information from the primary cluster was successfully restored into the secondary cluster. Once validation completes you can switch the DNS back to the primary cluster.

### Automating backup and restore

Once everything has confirmed to be working in regards to back and restores, we can setup some cron jobs to automate the above processes. On the **primary** cluster we can do the following.

```sh
crontab -e
```

Add your crontab entry to utilize `conda run` in the editor. For example if you want to run backups every thirty minutes, the conda environment is called base, and has been installed in `/root/miniconda3` (which is the default) the command would look like the following example.
```sh
*/30 * * * * /root/miniconda3/bin/conda run -n base accord -a backup --sync --sync-user USERNAME --sync-node DESTINATION-IP
```

On the **secondary** cluster you can do something similar, but instead of backup you would use the restore option and would like the following.
```sh
15,45 * * * * /root/miniconda3/bin/conda run -n base accord -a restore --ingress
```

Depending on your requirements these run times can obviously change, but the examples above are meant to serve as a starting point for your environment.

### Handling failover

Failover can be done a variety of ways. You can use ping tests, HTTPS checks, or API checks on the system. If you have the ability to run synthetic checks that do tasks such as a login to the main UI, then that is a good option as well. However you decide to do the checks the failover, once it occurs, will interrupt the workflow of all users. Depending on the when the last good backup was completed end users might lose completed work on project sessions, and all deployments and projects will have been stopped on the **secondary** or failover cluster.

The other thing to watch out for is flapping, and a continual back and forth from primary to secondary cluster or secondary to primary cluster. This will constantly interrupt workflows on projects and deployments, and can result in unexpected results from a end user perspective. A good solution to this is to handle the failover manually. So that when an alert(s) generates, then a administrator can decide if it needs to failover or not.

**WARNING:** If you setup crontab to auto restore from backup on the **secondary** cluster, it is a good idea after a failover event to disable the cronjob from running. This prevents the restore from overwriting possible changes already made to the system, and downtime as the restore temporarily takes down the cluster for about five minutes.

### Recovery

After a failover has occurred and your users have been on the **secondary** cluster for a period of time, it is time to discuss how you fall back to the **primary** cluster..

- Ensure all users have saved and committed any work in projects on the **secondary** cluster. This ensures that the files have all been saved, and upon session restart all work completed to date will be in the project.

    **Note:** After a restore all projects and sessions are stopped, and have to restarted after the fail over. This is why the above step is very important to complete before the manual fall back to the **primary** cluster.

- Take a backup of the **secondary** cluster and use the primary as the sync node
```sh
accord -a backup -s -u USERNAME -n PRIMARY-CLUSTER-IP
```

- Now that the backup is done, on the **primary** cluster it is time to do a restore.
```sh
accord -a restore --ingress
```

- After the restore completes you can safely switch the DNS from the **secondary** to the **primary** cluster.

- Test and ensure everything is running properly, and if everything has been validated you can safely turn back on backup and restores on the proper clusters.
