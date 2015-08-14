Loading EBSD data from text file and convertion to MTEX format takes a lot of time. To speed up the process caching is used. After first loading EBSD data saved in special directory (see page Installation).

To disable caching use next command: `setpref('ebsdam','caching', 0);`

If you modify data loader don't forget to cleanup the cache. Use command: `cleanCache`.

EBSD data formats are different in different MTEX version. Migration from 3.3.2 to 3.5 (especially to 4.0) may require cache cleaning.