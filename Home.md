# ZFSsupport

## Overview
Use ZFS on local and remote backup servers to facilitate remote mirroring. At present backup clients are not using ZFS. Processing is intended to be performed once daily and that is presently baked into the scripts.

More detail TBD.

## Scripts

### update-snapshot.sh

Capture a current snapshot of the specified filesystem.
Dump an incremental ‘send’ of it to a disk.
Transmit the disk to the remote host.
Import ‘recv’ the snapshot into the remote filesystem.

### cleanup-zfs.pl

Identify old snapshots which should be deleted. (leave any that don’t match the naming strategy and also those dated the second of the month.)
Destroy the unneeded snapshots.
Delete any snapshot dump files related to these snapshots.

#### Snapshots to delete.

Snapshots are named by filesystem and date. For example the daily snapshot for `tank/Archive` is `tank/Archive@2018-03-22`. Snapshots older than a given number of days will be deleted with the following exceptions
* Any snapshot that does not match this pattern exactly such as `tank/Archive@initial` or ``tank/Archive@2018-03-22-05-43` would not be deleted.
* Any snapshots captured on the second of the month will also be left in place. The backup policy on the clients is to retain the backup for the first day of each month and overwrite daily backups thereafter. Retaining the snapshot on the second of each month will retain these. (This is probably not necessary...) Any snapshot dumps related to these retained snapshots will be deleted.

#### Snapshot dumps to delete

Snapshot incremental dumps are named according to the remote newest snapshot and the new local snapshot. (The script runs on 'local' and pushes to 'remote'.) Any '/' characters in the filesystem name are converted to '-' for file naming. The file containing the incremental dump for today would be `tank-Archive@2018-03-20-tank-Archive@2018-03-22.snap.xz`. (<remote snapshot>-<local snapshot>.snap.gz) The terms 'local' and 'remote' can also be thought of as 'to' and 'from' in terms of the differences in the ZFS filesystem represented by the snapshots.

#### Command line arguments
-t | --trial - Indicates that the actions should be reported instead of executed. default=execute
-d n | --days n - Indicates the maximum age of snapshots and dumps that are retained. default=5
-f <name> | --filesystem <name> - name the filesystem to cleanup. required



