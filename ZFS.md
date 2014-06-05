ZFS is the default disk-based filesystem used in OSv. ZFS has outstanding features that makes it a perfect fit for the cloud environment, such as self-healing and self-tuning. It was originally developed for Solaris but is now also available in other operating systems such as FreeBSD.

## Resources

* [The Zettabyte File System](http://users.soe.ucsc.edu/~scott/courses/Fall04/221/zfs_overview.pdf) (Jeff Bonwick, Matt Ahrens, Val Henson, Mark Maybee, Mark Shellenbaum) - ZFS Internals - Overview - very good paper!
* [ZFS trivia: metaslabs and growing vdevs](http://dtrace.org/blogs/ahl/2012/11/08/zfs-trivia-metaslabs/) (Adam Leventhal, 2012)
* [ZFS fundamentals: transaction groups](http://dtrace.org/blogs/ahl/2012/12/13/zfs-fundamentals-transaction-groups/) (Adam Leventhal, 2012)
* [ZFS fundamentals: the write throttle](http://dtrace.org/blogs/ahl/2013/12/27/zfs-fundamentals-the-write-throttle/) (Adam Leventhal, 2013)
* [relationship between ARC and page cache](http://comments.gmane.org/gmane.os.solaris.opensolaris.zfs/44329) (2010)
* [Some insight into the read cache of ZFS - or: The ARC](http://www.c0t0d0s0.org/archives/5329-Some-insight-into-the-read-cache-of-ZFS-or-The-ARC.html) (2009)
* [Activity of the ZFS ARC](http://dtrace.org/blogs/brendan/2012/01/09/activity-of-the-zfs-arc/) (Brendan Gregg, 2012)
* [How many uberblock copies ZFS writes on transaction group commits](http://utcc.utoronto.ca/~cks/space/blog/solaris/ZFSUberblockWrites) (2010)
* [Reliability Analysis of ZFS](http://pages.cs.wisc.edu/~kadav/zfs/zfsrel.pdf) - has diagram with ZFS internal data structures.
* [Things Nobody Told You About ZFS](http://nex7.blogspot.ch/2013/03/readme1st.html) (Andrew Galloway, 2013)