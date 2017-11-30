**Database Compatibility**

[MariaDB](https://downloads.mariadb.org/) from version 10.1 and [MySQL Community Server](https://dev.mysql.com/downloads/mysql/) from version 5.7 may have compatibility issues, since these versions changed the auto-typecasting of inserted data from forgiving to strict mode. This means that if you try to insert a number enclosed in quotes (`"1"`) into an integer column, you'll get an error. There's a lot of such code within this project, although all is being tested on these versions as well and the game seems to work fine and right now.


***


**In-game Nuisances**
* crop consumption can be held at the same level at a certain speed using rapid page refreshes (see [Issue #253](https://github.com/Shadowss/TravianZ/issues/253))
* if a warehouse or granary is being built, then the player logs out and nobody logs back in to trigger automation script to finish building it, the building will be built on next player's login, although but resources will only start to accumulate to the new maximum from that moment on (even though that building could have been built 20 hours ago and the warehouse/granary should have been completely full by that login time) (https://github.com/Shadowss/TravianZ/issues/396)