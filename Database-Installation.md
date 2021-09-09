## Installing PostgreSQL Database

### Windows

For windows the best way to install PostgreSQL is through a website called [Enterprise Database](https://www.enterprisedb.com/). It will ask you to create a free account, please do that because its easier to install this all prepackaged. The reason being is the company bundles PostgreSQL, pgAdmin and the companys own stack builder, which is only a few of the tools. Select the 64-bit version unless you have a 32-bit version of Windows. We are using PostgreSQL version 12.4 (13 also works).

1. Install the interactive installer from [Enterprise Database - PostgreSQL](https://www.enterprisedb.com/downloads/postgresql).
2. Run the installer as administrator and answer yes to allowing the program to make changes to your computer. When its asking to make changes to your computer it will be editing your path variable meaning when you open Windows Powershell or Command Line you can run the command psql.
3. Accept the default install location. (Unless you know what you are doing)
4. Click through until you hit the select components screen. At the select components screen select the boxes for pgAdmin, Stack Builder, and Command Line Tools.
5. It is then going to ask where to store the data. I would **heavily** suggest to use the default location unless you know what you are doing.
6. It is going to ask to set a password. Set it to something you can remember because this will be the password for the postgres user which is the root user.
7. Next it is going to ask you to select the port number. I would suggest using the default of **5432** unless you have another software running on that port. (Like a older version of PostgreSQL or MySQL. In this case use 5433.)
8. Select your locale, I suggest using the default one. Then click your way through the screens until the installation begins.
9. Once the installation is done it will ask you if you would like to obtain additional packages through Enterprise DB's stack builder, select the box and hit finish.
10. Once the stack builder launches hit the PostgreSQL installation on the drop down menu and click next.
11. Expand the spatial extentsions meny and select either the 32-bit or 640bit version of the PostGIS bundle for the version of PostgreSQL you installed. Then expand the add-ons, tools and utilites menu and select EDB Language Pack. Click though several times until all software is installed.
12. When the install for the files is finished click next to install both components. Agree to the liscense for PostGIS. Click through until you are asked to choose components. Makesure PostGIS and Create spacial database are selected. Click next and accept the default database location.
13. Enter the password you made for the postgres user that was prompted earlier in the installation. Then continue through the prompts until PostGIS is installed.
14. Answer yes when asked to register GDAL. Also yes to setting POSTGIS_ENABLE_DRIVERS and POSTGIS_ENABLE_OUTDB_RASTERS.
15. Installation is complete. Please view the portion on how to get the Outfoxdb created.

### MacOS

For MacOS the best place to install PostgreSQL is from [PostgreSQL App](https://postgresapp.com/). This includes all the same drivers that the windows install has but its compiled into an easier to install form. We are going to be installing version v12.4 or v13. In our case they both work.

1. Go to [PostgreSQL App](https://postgresapp.com/) website and install the app image which will end in .dmg.
2. Double click the .dmg file to oppen it, and then drag and drop the app icon into your applications folder.
3. Open PostgreSQL by double clicking the app icon. When it opens click Initialize to create and start a PostgreSQL database.

Hint - A small elephant icon will be in your menu bar indicating that you now have a database running. If you would like CLI tools follow the instructions at [PostgreSQL App CLI Tools](https://postgresapp.com/documentation/cli-tools.html).

Now we are going to install pgAdmin in order to manage our postgreSQL. This is why the command line tools are necessary. (Command line tools are more convenient if you are use to working with them). Since Postgres App does not include pgAdmin we will do that now.

1. Visit the [pgAdmin](https://www.pgadmin.org/download/pgadmin-4-macos/) website. This link will bring you to the macOS downloads automatically.
2. Select the latest version and download the installer. (The file extension is .dmg)
3. Double click the .dmg file and click through the prompt accepting the terms. Then drag pgAdmin's elephant app icon int your Applications folder.
4. Double click the app icon to launch pgAdmin. (May be called pgAdmin4 - the same thing)

Hint - Upon first opening pgAdmin a dialog might appear sayinh "pgAdmin.app can;t be opened because it is from an unidentified developer.". Right click the icon and select Open. The next dialog should give you the option to open the app. Your Mac will remember you've granted it permission.

### Linux

The best way to install postgresql on linux is to check your distrobutions documentation on it. So, I will only be covering the install for Ubuntu.

- Ubuntu

1. By default Ubuntu ships with PostgreSQL in the aptitude package manager.
2. Open up your terminal and run `sudo apt-get install postgresql postgresql-contrib`.
3. Restart your system after the install and the service will be run automatically.

Note - On Ubuntu pgAdmin typically isn't available. If you would like to try use [pgAdmin4 Apt Install](https://www.pgadmin.org/download/pgadmin-4-apt/)

## Creating the User and Database

### Windows and Mac (and linux if you installed pgAdmin)

1. Open pgAdmin and if asked put in the postgres user password you created during the install.
2. Hit the plus on servers. This will show you the PostgreSQL database currently running.
3. Right click on Login/Group Rules. Then hit create new role the name will be **sqlize**.
4. Go the the priviledges tab and click can login, superuser, create database, update catalog, and inherit rights from parent roles. Hit save.
5. Now right click the database called PostgreSQL and click create database.
6. A prompt will appear and where it says database right **outfoxdb**.
7. Underneath there will be a dropdown for owner and set the owner to **sqlize**.

### Linux (Only terminal)

1. Open the terminal and type `sudo -i -u postgres`. This will switch you over to the postgres user which is in charge of postgreSQL. 
2. Create the sqlize role in terminal -> `psql -c "CREATE ROLE sqlize WITH CREATEDB CREATEROLE LOGIN INHERIT PASSWORD 'yourpasswordhere';"`
3. In the terminal type `createdb -O sqlize outfoxdb`. This will create a database called outfox with sqlize as the owner.

## Allow logging into the database without a password.

This part is strictly for your local machine. In production this would not be a standard thing.

### Windows

1. Go to `C:/Program Files/postgresql/13/data` and open pg_hba.conf.
2. When opening the pg_hba.conf scroll to the bottom and you should see two lines. One will say `host all all 127.0.0.1/32 md5` and the other will be `host all all ::1/128 md5`.
3. Where it says md5 you will change them to trust. This allows connections from your local machine to your database to not require a password.

### Mac

1. Open the terminal and type `ps aux | grep postgres`. This only works if a postgreSQL server is running.
2. The output will look like `user 3391 0.0 0.0 2615032 804 ?? S 18Dec15 1:01.04 /usr/local/opt/postgresql/bin/postgres -D /usr/local/var/postgres -r /usr/local/var/postgres/server.log`. Most of this does not matter, the only important part is the part after `-D` so in this case `/usr/local/var/postgres`. This is where postgres is install on your mac machine.
3. Navigate to where you Mac has installed postgres using `cd [folder name here]` and `cd ..`.
4. Once you have reached the postgres folder you should be able to see the pg_hba.conf file.
5. Open it in a text editor and scroll down to the bottom. You will see `host all all 127.0.0.1/32 md5` and the other will be `host all all ::1/128 md5`. Change the md5 part to trust. This will allow you to connect your local machine to your local database with no password,

### Linux

1. Open the terminal and use postgres user to open up psql by running `sudo -u postgres psql`. This will make you enter the psql shell as postgres.
2. Run SHOW `hba_file;` in the psql terminal. This will show you the directory in which the pg_hba.conf is installed.
3. Switch to the postgres user by running `sudo -i -u postgres` and navigate to the directory that the pg_hba.conf is located. (In order to get there you need to be the user postgres)
4. Open the pg_hba.conf using vim, emacs, or nano(easiest) and scroll down until you see `host all all 127.0.0.1/32 md5` and the other will be `host all all ::1/128 md5`.
5. Switch where it says md5 to trust. This will allow our local machine to connect to the local database without a password.

# Testing the database by running the project

This part applies to every operating system.

1. Pull from master. Master will **always** work. So, in order to make sure out project works we will pull/clone from master.
2. In the outfox directory run `npm i`.
3. In the outfox/server directory run `npm i`.
4. In the outfox/client directory run `npm i`.
5. In the outfox directory run `npm run dev`. This will run the start script for both the front end and the back end.
6. Pay attention to the prompt to make sure all models sync to the database. You will get an error if you cannot connect to the database.
