# For Developers

## Requirements

- UNIX like operating system (BestGems.org is running on debian wheezy)
- SQLite3 (in development, in production BestGems.org uses PostgreSQL)

## Getting the source code

~~~~
git clone https://github.com/xmisao/bestgems.org.git bestgems.org
cd bestgems.org
~~~~

## Install gem packages dependencies

~~~~
bundle install
~~~~

## Migrating database schema

~~~~
sequel -m migrations sqlite://db/master.sqlite3
~~~~

## Download sample data

Sample data which includes one week data is available.

~~~~
wget http://bestgems.org.s3.amazonaws.com/bestgems_db_v5_sample_csv.tar.gz
tar zxvf bestgems_db_v5_sample_csv.tar.gz
cd  bestgems_db_v5_sample_csv
~~~~

## Import sample data to database

Connect to database.

~~~~
sqlite3 ../db/master.sqlite3
~~~~

Execute following command.

~~~~
.separator ,
.import gems.csv `gems`
.import values.csv `values`
.import rankings.csv `rankings`
.import reports.csv `reports`
.import report_data.csv `report_data`
.import statistics.csv `statistics`
.import master.csv `master`
.quit
~~~~

move to base path.

~~~~
cd ..
~~~~

## Running tests

~~~~
rake
~~~~

## Running BestGems.org

~~~~
rackup
~~~~
