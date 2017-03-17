**Citation:** Ling, MHT. 2007. Firebird Database Backup by Serialized Database Table Dump. The Python Papers 2 (1): 12-16.

Link to [[Abstract](http://arxiv.org/abs/cs/0702075)] and [[PDF](http://arxiv.org/pdf/cs/0702075)].

Here is a permanent link to this [[PDF](https://github.com/mauriceling/mauriceling.github.io/blob/master/refereed_works/%5B3%5D%20FB%20Dumper.pdf)] in my own archive.

This paper presents a simple data dump and load utility for Firebird databases which mimics _mysqldump_ in MySQL. This utility, _fb_dump_ and _fb_load_, for dumping and loading respectively, retrieves each database table using _kinterbasdb_ and serializes the data using _marshal_ module. This utility has two advantages over the standard Firebird database backup utility, _gbak_. Firstly, it is able to backup and restore single database tables which might help to recover corrupted databases. Secondly, the output is in text-coded format _marshal_ module) making it more resilient than a compressed text backup, as in the case of using _gbak_.