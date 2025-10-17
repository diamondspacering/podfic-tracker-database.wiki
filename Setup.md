# Setup

What you will need:

- NodeJS (TODO: links) and a package manager installed (I use NPM (TODO: link))
- Either PostgreSQL installed (I use version 16 or 17) or a way to create a Postgres database online (I like [Neon](https://neon.com/) and have found the free tier sufficient for everything I need)
  - OPTIONAL but very helpful: A graphical database management tool. You can do everything you need for the database on the command line, but it's harder. I've used both [DataGrip](https://www.jetbrains.com/datagrip/) and [DBeaver](https://dbeaver.io/) and would recommend either. DataGrip is paid but has a good free trial, and DBeaver has both paid and free versions but the free version has been sufficient for anything I needed for this project
- Python 3.x if you want to use the script to fetch AO3 metadata or the script to create individual podfics from chapters of compilations. Any relatively recent version of Python should be fine, I am using 3.10.

## Database

(This is the most technical part that is required to use the tracker. I may add a walkthrough eventually, but in the meantime there are lots of good tutorials on the Internet for creating Postgres users and databases. This will be simpler if using an online service.)

Create a PostgreSQL database called `podfic-tracker-db` with an owner called `podfic-tracker-db_owner`. Use the DDL in `src/db` to set up the rest of the database structure.

Get the connection string to the database. Connection strings are generally in the format `postgresql://[user]:[password]@[hostname]:[port]/[databasename]`.

## Setup script

Run [TODO: link] the setup script with `npm run setup-data` to automatically set up some files. TODO: it actually doesn't work very well. Enter your database connection string when prompted.

If the setup script doesn't work correctly, create a file named `.env` in the root directory of the project with the variables explained later.

After the setup script runs, update `dataPersonal.ts` with your own data about mics, devices you use to record, locations you record in, and years you want to see stats for, instead of the sample data the script fills in.

## Environment variables

The basic database environment variables are set up by the setup script, but you may want to add or change some.

### Database variables

The project is currently set up to be able to switch between two databases, one of them being designated as a local database, since this is how I use it. It is not necessary to have two databases set up; both connection strings can be the same, or you can define just one of them and have `USE_LOCAL` point to it.

The relevant variables are:

- `CONNECTION_STRING` for non-local database connection string
- `CONNECTION_STRING_LOCAL` for local database connection string
- `USE_LOCAL` to designate which database should be used; set to `'0'` for non-local database, `'1'` for local database.

### AO3 Authentication

If you want to be able to log in to AO3 to get metadata for user-locked works, put the username in the `AO3_USERNAME` variable and the password in the `AO3_PWD` variable.

## Manual Setup

There are a few things that need to be manually set up:

- Create a podficcer in the `podficcer` table for yourself. You may be able to do this from within the application. Some things are going to assume that a podficcer with the id of `1` already exists and is the "default" podficcer, so this is why.
- I haven't thoroughly tested a clean install, and it is possible some pages will crash if there's nothing in the database; you may need to manually create some podfics or other things.
- If you want to use the Voiceteam-specific functionality, you need to manually create a `voiceteam_event` for each `event` that is a Voiceteam that you want to handle as such. If you don't do this, when you try to click into that Voiceteam from the Voiceteam tab the app will rerender infinitely and probably crash. Yes this is bad no I don't currently have plans to fix it.
  - COMING SOON: An example for what a `voiceteam_event` should look like. For now, look at the database structure and the `VoiceteamEvent` type.

## Starting the Application

Run `npm install` (or the relevant install command for whichever package manager you're using) in the project root folder. Create a build with `npm run build`, and then start it with `npm run start` (or run in development mode with `npm run dev`). When it says it's ready, you should be able to see the application at http://localhost:3001.
