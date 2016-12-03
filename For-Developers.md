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
bundle install --path vendor/bundle
~~~~

## Migrating database schema

~~~~
bundle exec sequel -m migrations sqlite://db/master.sqlite3
~~~~

## Download sample data

Sample data which includes one week data.

~~~~
wget http://bestgems.org.s3.amazonaws.com/bestgems_db_v5_sample_csv.tar.gz
tar zxvf bestgems_db_v5_sample_csv.tar.gz
~~~~

## Import sample data to database

Import to sample data using `import_db` tool.
RACK_ENV environment variable is required.

~~~~
RACK_ENV=development bundle exec tools/import_db bestgems_db_v5_sample_csv
~~~~

## Running tests

~~~~
bundle exec rake
~~~~

## Running BestGems.org

~~~~
bundle exec rackup
~~~~
