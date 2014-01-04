# Development Environment
The project is written for Ruby 2 (at time of writing, developed against 2.1) with PostgreSQL used to store the data. The following instructions will help you get a development environment up. For a production environment, take a look at [our Unicorn config](https://github.com/rnelson/ne_state_restaurant_inspections/blob/master/config/unicorn.rb) and [our nginx config](https://github.com/rnelson/ne_state_restaurant_inspections/blob/master/setup/nginx.conf.example).

## Local Development
1. Install [Ruby 2.0](https://www.ruby-lang.org/) or newer. If you don't have a Ruby environment set up already, check out [RVM](http://rvm.io/).
2. Install [Bundler](http://bundler.io/), `gem install bundler`.
3. Install development libraries for PostgreSQL. On Debian, `aptitude install postgresql-server-dev-all`. On OS X, [installing PostgreSQL](http://www.postgresql.org/download/macosx/) should work.
4. Clone our code, `git clone https://github.com/rnelson/ne_state_restaurant_inspections.git fi && cd fi`.
5. Install dependency gems, `bundle install`
6. Configure the site (see below).
7. Start the server with `rackup`
8. Visit the site at [http://localhost:9292](http://localhost:9292).

## VM Development (Vagrant)
1. Install [VirtualBox](https://www.virtualbox.org) and [Vagrant](http://www.vagrantup.com).
2. Clone our code, `git clone https://github.com/rnelson/ne_state_restaurant_inspections.git fi`.
3. Change directories to our Vagrant folder, `cd fi/setup/vagrant`.
4. Build a new VM, `vagrant up`.
5. Connect to the VM, `vagrant ssh`. (On first login, it will install Ruby 2.1 and Bundler for you.)
6. Go to the source directory, `cd /src`. `/src` in the VM is mapped to the root of the git checkout, which allows you to edit the files directly on your host OS but let the guest OS do all of the hosting.
7. Install dependency gems, `bundle install`
8. Configure the site (see below).
9. Start the server with `rackup`
10. Visit the site at [http://localhost:3000](http://localhost:3000). The Vagrant config automatically maps local port `3000` to VM port `9292`.

# Configuration
To run the project, you will need to create `config/config.yml`. We provide [an example file](https://github.com/rnelson/ne_state_restaurant_inspections/blob/master/config/config.yml.example) showing the fields you need to fill out.

# Database
We're working on simplifying database setup. For now, `setup/process.rb` will use `config/config.yml` to manually enter the data from [the input CSV file](https://github.com/rnelson/ne_state_restaurant_inspections/blob/master/setup/State_restaurant_inspections.csv), and the [other](https://github.com/rnelson/ne_state_restaurant_inspections/blob/master/setup/areas.csv) [CSV](https://github.com/rnelson/ne_state_restaurant_inspections/blob/master/setup/counties.csv) [files](https://github.com/rnelson/ne_state_restaurant_inspections/blob/master/setup/inspectors.csv) currently have no available scripts. We should have one script or one .sql file to run to set up a local database.