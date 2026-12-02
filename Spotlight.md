# Spotlight

Spotlight can index ZFS datasets, but it needs two dataset properties set
first. Without them, macOS will create a Spotlight store on the dataset but
nothing in it will ever be searchable.

## Quick setup

```bash
# Present the datasets as HFS to macOS (inherited by children)
sudo zfs set com.apple.mimic=hfs tank

# Give each child dataset you want indexed its own /dev/disk node
sudo zfs set com.apple.devdisk=on tank/Documents
```

Remount the datasets (or export and import the pool) for the changes to take
effect. Spotlight then indexes them on its own; you do not need to run
`mdutil`.

## Why these properties are needed

### com.apple.mimic=hfs

Many parts of macOS, Spotlight included, refuse to work with a filesystem
that reports itself as `zfs`. Setting `com.apple.mimic=hfs` makes the dataset
report itself as HFS, which macOS is happy to index. `mount` will then show
the dataset as `hfs`; the data is still on ZFS.

### com.apple.devdisk=on

Spotlight tracks each volume through its disk device (`/dev/diskXsY`). APFS
gives every volume one, but ZFS only creates a device for the pool's root
dataset by default (`com.apple.devdisk=poolonly`), so that a pool with
hundreds of datasets does not fill `diskutil list` with hundreds of entries.

A child dataset without a device cannot be indexed: `mdutil -s` reports
`Error: unknown indexing state`. Set `com.apple.devdisk=on` on the datasets
you want Spotlight to search. Each one then gets its own `ZFS Dataset`
partition in `diskutil list`:

```
/dev/disk6 (disk image):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:      GUID_partition_scheme                        +520.1 MB   disk6
   1:                ZFS Dataset tank                    520.1 MB   disk6s1
   2:                ZFS Dataset Documents               520.1 MB   disk6s2
```

Set `devdisk` while the dataset is unmounted, or remount it afterwards, and
avoid changing it on a dataset Spotlight is busy indexing.

## Recommendations

- Keep the data you want searchable in child datasets with
  `com.apple.devdisk=on`, rather than in the pool's root dataset. Indexing of
  the root dataset has been unreliable across reboots in testing.
- After installing or upgrading OpenZFS on OS X, reboot before relying on
  Spotlight. macOS does not always pick up changes in
  `/Library/Filesystems/zfs.fs` until then.
- The 2.4.4 release candidates up to rc3 shipped a broken
  `/Library/Filesystems/zfs.fs` helper, which stopped macOS from recognising
  ZFS volumes at all, so Spotlight did not index them whatever the settings.
  If you used one of those, upgrade, reboot, and check the volume with
  `diskutil info /Volumes/<dataset>`: it should show the volume name and
  `File System Personality: ZFS`.

## Checking that it works

```bash
diskutil info /Volumes/tank/Documents | grep -E "Device Node|Volume Name"
echo "spotlighttestword" > /Volumes/tank/Documents/test.txt
mdfind spotlighttestword     # should list the file within a few seconds
```

## Keeping Spotlight off a dataset

If you do not want Spotlight writing to a dataset at all, for example a
backup target that receives snapshots, see
[Stopping Spotlight etc. from changing ZFS without permission](Stopping-Spotlight-etc.-from-changing-ZFS-without-permission).
