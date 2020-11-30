## Setup and usage

**Ruby version**

This example was made with Ruby `2.5.7`. If using `rbnev`, you can do: `rbenv install 2.5.7 && rbenv local 2.5.7`

**Gems and packages**

`bundle install && yarn install`. You may need to run this again when switching branches.

**Postgres**

Requires `postgresql` and a user with create permissions. Username and password can be set in the dotenv file (.env).

**Database and seed data**

`rails db:create && rails db:setup`. There's some useful seed data in `db/seeds.db`.