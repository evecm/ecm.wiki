# EVE Online Static Data Export
ECM requires the data found in the EVE Static Data Export (SDE).  Dumps of this data are required during the ECM install/upgrade process.

The format that CCP distributes the data isn't ideal; we need full SQL dumps of the data.

You can download dumps from the following links or copy the link directly on the ecm-admin load command line:

* **MYSQL**:  http://www.ggrog.com/hyperion.my.sql.bz2
* **SQLite**: http://www.ggrog.com/hyperion.sqlite.db.bz2
* **PostgreSQL**: http://www.ggrog.com/hyperion.pg.sql.bz2
* **Database agnostic .json format**: http://www.ggrog.com/hyperion.json.bz2

The JSON format works with all DB systems, but it takes *much* longer to import and does not automatically clean out the old data.  If you want to manually clear the old data, delete all the rows in the eve_ tables.
