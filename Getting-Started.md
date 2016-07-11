# Development Environment
The project is written for Ruby 2 with PostgreSQL used to store the data. The following instructions will help you get a development environment up. For a production environment, take a look at [our Unicorn config](https://github.com/opennebraska/ne_state_restaurant_inspections/blob/master/config/unicorn.rb) and [our nginx config](https://github.com/opennebraska/ne_state_restaurant_inspections/blob/master/setup/nginx.conf.example).

## Local Development
1. Install [Ruby 2.0](https://www.ruby-lang.org/) or newer. If you don't have a Ruby environment set up already, check out [RVM](http://rvm.io/).
2. Install [Bundler](http://bundler.io/), `gem install bundler`.
3. Install PostgreSQL 9.0 or newer. On Debian, `aptitude install postgresql-server`. On OS X, [either install a pre-built binary or use Homebrew](http://www.postgresql.org/download/macosx/).
4. Install [PostGIS](http://postgis.net). We use 1.5 as it's what is available in Debian repositories for the Vagrant setup. 2.0+ may or may not work.
5. Clone our code, `git clone https://github.com/opennebraska/ne_state_restaurant_inspections.git fi && cd fi`.
6. Install dependency gems, `bundle install`.
7. Copy `config/config.yml.example` to `config/config.yml`.
8. Set up the database (see below).
9. Start the server with `rackup`.
10. Visit the site at [http://localhost:9292](http://localhost:9292).

## VM Development (Vagrant)
1. Install [VirtualBox](https://www.virtualbox.org) and [Vagrant](http://www.vagrantup.com).
2. Clone our code, `git clone https://github.com/opennebraska/ne_state_restaurant_inspections.git fi`.
3. Change directories to our Vagrant folder, `cd fi/setup/vagrant`.
4. Build a new VM, `vagrant up`.
5. Connect to the VM, `vagrant ssh`. On first login, it will install Ruby, necessary gems, and import PostGIS data for you.
6. Since we haven't connected since RVM was setup, force it to load with `source ~/.rvm/scripts/rvm`.
7. Start the server with `rackup`.
8. Visit the site at [http://localhost:3000](http://localhost:3000). The Vagrant config automatically maps local port `3000` to VM port `9292`.

# Configuration
To run the project, you will need to create `config/config.yml`. We provide [an example file](https://github.com/opennebraska/ne_state_restaurant_inspections/blob/master/config/config.yml.example) showing the fields you need to fill out. If you run a local database as suggested above and use [our SQL script](https://github.com/opennebraska/ne_state_restaurant_inspections/blob/master/setup/inspections.sql) to set it up (see below), the base site should simply work. Third-party APIs will require the variables be configured.

# Database
Our [inspections.sql](https://github.com/opennebraska/ne_state_restaurant_inspections/blob/master/setup/inspections.sql) file will give you a copy of the inspection data.

1. If necessary, change to a user that has access the database, `sudo su - postgres`.
2. Create the database, `createdb inspections`.
3. Run the script, `psql inspections < /path/to/setup/inspections.sql`.
4. Set up PostGIS. See below.
5. Run the GIS import script, `/path/to/setup/gis.rb`.

The following commands are used in the VM to configure PostGIS. A local install may use different paths or a different PostgreSQL user, so  these will have to be modified to match your environment:

```
su -c 'psql -d inspections --file=/usr/share/postgresql/9.1/contrib/postgis-1.5/postgis.sql' postgres
su -c 'psql -d inspections --file=/usr/share/postgresql/9.1/contrib/postgis-1.5/spatial_ref_sys.sql' postgres
su -c 'psql -d inspections -c "GRANT Truncate, Insert, Select, Delete, Trigger, References, Update ON TABLE public.spatial_ref_sys TO inspections_user"' postgres
su -c 'psql -d inspections -c "GRANT Truncate, Insert, Select, Delete, References, Trigger, Update ON TABLE public.geometry_columns TO inspections_user"' postgres
su -c "psql -d inspections -c \"SELECT AddGeometryColumn('firms', 'coord', 4326, 'POINT', 2)\"" postgres
```

Also available is `setup/process.rb`, which uses `config/config.yml` to manually enter the data from [the input CSV file](https://github.com/opennebraska/ne_state_restaurant_inspections/blob/master/setup/State_restaurant_inspections.csv). This script hasn't been touched since it was initially used to set up our production environment, so YMMV. Also, it only covers the `firms` and `inspections` tables, ignoring the others.