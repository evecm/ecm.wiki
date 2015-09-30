# EVE Online Static Data Export
ECM requires the data found in the EVE Static Data Export (SDE).  Dumps of this data are required during the ECM install/upgrade process.

The format that CCP distributes the data isn't ideal; we need full SQL dumps of the data.

You can download dumps from my site, make sure to download the correct version:

http://www.ggrog.com/

The JSON format works with all DB systems, but it takes *much* longer to import and does not automatically clean out the old data.  If you want to manually clear the old data, delete all the rows in the eve_ tables.

If you're running MySQL as your database backend you can load the latest directly from the Fuzzwork site with the -f flag.