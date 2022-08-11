The data from localStorage is stored in an SQLite database on the user's filesystem. Read operations are generally considered [very quick](https://stackoverflow.com/questions/8074218/speed-cost-of-localstorage).

Some [benchmarks](https://calendar.perfplanet.com/2011/localstorage-read-performance/) compare the speed of disk-based IO to the efficiency of reading and writing to memory. Even with SSD hardware, how will any filesystem be comparable to direct memory? In automotive terms, it's like comparing the performance of a Chevy Chevette to a Lamborghini, and then railing at the Chevette for [being slower](https://hacks.mozilla.org/2012/03/there-is-no-simple-solution-for-local-storage/). How could it be otherwise?

If the raw speed of localStorage by itself is unsatisfactory, you'll get no further joy using **locaDataStorage**. The convenience factor of data type tracking, string compression, etc. comes at a cost, and read/write times will be minimally slower compared to using the native API without a wrapper.

For ultimate speed, **localDataStorage** lets you use [Memory Keys](Memory-Keys) for the best performance. However, these do not currently trigger change [events](LocalStorage-Events).

Your own use-case must determine if this is an "either-or" proposition.

