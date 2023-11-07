# First Time Set Up
## Install Git
Git is a verison control software so multiple people can work on the same thing and you can easily revert to previous saves (versions) if something goes wrong overall. Open your web browser and navigate to the Git website: https://git-scm.com/.  From there you should be able to find a download for the installer. Run the downloaded installer and follow the on-screen instructions. You do not need to turn on any special settings and can install the default settings with no issue.

## Install Node.js and NPM
Node is a server environment that you can use to make JavaScript projects. Node Package Manager is a tool to download packages of useful code other people've written so you don't have to reinvent what already exists.  

Download Node from the Node.js website: https://nodejs.org/ and download the LTS (Long Term Support) version.  Run the downloaded installer and make sure that both "Node.js runtime" and "NPM package manager" options are selected during installation.

## Install NVM
Node Version Manager maintains what version of Node you have, to make sure your version stays up to date and/or you have the version of Node compatible with the coding project you're working on. 

For Windows: https://github.com/coreybutler/nvm-windows/releases
For Mac: https://github.com/nvm-sh/nvm

This way, if you ever run into an error that talks about Node versions you can use NVM to pick the right version. 

For this repo, if you type `node -v` and see a number that is '16.14.0' or higher, you are good to go.

## Get the Github repo!
Determine where you want the project to be located on your computer.  Right-click inside that location and select "Git Bash Here" from the context menu. In the opened terminal, type:
`git clone https://github.com/rockabetty/caveart.git`

## Install dependencies
Go to the folder you downloaded Caveart into and type `npm install`.  This is going to download a bunch of ancillary code that is needed for Caveart to work. 

## Set Up the PostgreSQL Database
PostgreSQL is a type of database language and you need to download it to make Caveart work since that's where the data for comics, etc. lives.  Go to https://www.postgresql.org/download and download the latest stable version for your computer. 

When you go through the intsaller, you want to check that PostgreSQL Server, pgAdmin 4, Stack Builder, and Command Line Utilities are selected to be installed.  Leave the default port number and locale if you are not familiar with PostgreSQL.  You're going to be asked to set and remember the password for the "postgres" user. This is your admin account or 'superuser' account so don't forget it!

The server provides the space for the data to live and be manipulated.  PgAdmin 4 is a graphical interface to manage and manipulate the PostgreSQL database. Stack Builder is a graphical tool that makes it easier to download and install additional tools that can enhance the PostgreSQL experience.  Command Line Utilities is a series of scripts that lets you control Postgres from your terminal.

Open pgAdmin. The first time you open it, you'll be prompted to enter the password for the "postgres" user. Once logged in, you'll see the "Servers" tab on the left side. Expanding it will show the PostgreSQL server.  You're going to want to right click on 'Database' in the left hand side, then 'Create', then make a database named 'caveart'.

When you do that, you will see a menu called "create database" with tabs.  In the general tab, name the database 'caveart'.  Then click on the last tab, 'SQL'. You should see 'CREATE DATABASE caveart...' 

Leave that in, but paste the contents of `core_schema.sql` (which you will find in `src/data`) after it. It should look like this: 

```
CREATE DATABASE caveart
    WITH
    OWNER = postgres
    ENCODING = 'UTF8'
    CONNECTION LIMIT = -1;

CREATE TYPE user_role AS ENUM ('Member', 'Creator', 'Moderator');

CREATE TABLE IF NOT EXISTS users (
  id SERIAL PRIMARY KEY,
  ...
```

## Configure the Next.js Application
Within the root of the project folder, you'll find ".env.example". This file provides an example of what environment variables (configurations, settings) that Caveart needs to run.  In order to tell your local version of Caveart what your postgres password is, make a file called `.env` (with the dot!) and put the following line in there: 

PG_PASSWORD=your_password

You can also just paste the entire .env.example in there and change up the numbers.

# Running The Application
Type `npm run dev` into your terminal, and the application should start up smoothly!
