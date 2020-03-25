### TRAM was installed, but I cannot run a report
Check that the data was loaded properly into the database. Upon install, `tram.db` should be created and pull in data based on the [config](https://github.com/mitre-attack/tram/wiki/TRAM-Configuration), to check: 
* `cd tram/database`
* `sqlite3 tram.db`
* `SELECT * FROM true_positives;`






