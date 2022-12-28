Welcome to the BackSnap wiki!

This is the place for a wish-list:

* Deleting snapshots on backup-medium when the space gets low
  Possible strategies are:
  * only those snapshots remain that are actually on the pc

    This is backup-only. We do not need to hold more snapshots then on the pc. 
    The snapshots on PC are already managed by snapper-config.
    
  * Delete inter median snapshots that are not present on PC any more.

    This may save some metadata, and a little space (daily changing stuff like caches ...). 
    And it keeps the sheer number of snapshots down.

  * Delete every oldest snapshot, if it is not present on pc any more

    This may save a lot of space, because the oldest snapshot will hold a lot of outdated data.

