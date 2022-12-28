Welcome to the BackSnap wiki!

Here is space for a wish list:

* Delete snapshots on backup media when disk space is low
    Possible strategies are:
    * Only the snapshots that are actually on the PC remain

      This is just a backup. We don't need to store more snapshots than on PC.
      The snapshots on the PC are already managed by snapper-config or timeshift.
    
    * Delete intermediate snapshots that no longer exist on the PC.

      This can save some metadata and a bit of space (daily changing things like caches...).
      And it keeps the sheer number of snapshots down.

    * Delete any oldest snapshot if it no longer exists on the PC

      This can save a lot of space since the oldest snapshot contains a lot of stale data.