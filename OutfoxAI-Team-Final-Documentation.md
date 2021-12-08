Since Github Wiki does not support images, all images can be viewed on the Atlassian Confluence pages or in the shared google drive folder

# Design Document

This design document currently includes our project plan, user requirements, and client interview
Q&A, and will eventually include use cases, ER diagrams, and wireframes + mockups.

## Objective

To create a recommendation AI that will further our goal of connecting users and research in
Outfox, a non-school affiliated LMS for everyone.

## Success Metrics

```
Goal Metric
```
Connecting users with
research that they might
be interested in

```
The recommendation AI suggests relevant groups, users, and
research to our users with accuracy
```
Take away the need to
actively look for
research

```
The recommendation AI will be created with a “continuous learning”
style so that it can always adapt and grow in order to recommend
research to the user without the need for them to look for groups,
user, or research themselves
```

## Assumptions

```
● Most users will not want to “opt out” of sharing their data with us, as it will allow the
recommendation AI to give them suggestions
● The recommendation AI will need to be always gathering information and continuously
learning, even after we have implemented it
● The main business goal is that we want to connect our users, their research, and groups so
that Outfox can be more of a community that just a place to upload your work - the goal
is connectivity, and the recommendation AI will be a big part in making that a reality.
```
## Project Plan & Milestones


## User Requirements

```
Requirement User Story
```
### 1

```
The user must be able to choose what type
of recommendations they will receive via
the buttons on the explore page
```
```
Susan is a student who wants to be
recommended groups, but does not really want
suggestions for friends or resources
```
### 2

```
The users must be able to add friends
based on the recommendations from the
explore page
```
```
Tommy was recommended some users and
feels he has a lot of common interests with
some of them, and he wants to connect by
becoming friends
```
### 3

```
The users must be able to favorite the
recommended groups and resources
```
```
John was really happy with the suggestions he
got when he used the explore page, and wants
to favorite a specific group so he can see it
whenever he wants on his account
```
### 4

```
The user must be able to easily understand
how the recommendations work, and how
they can connect with the suggested user,
groups, or research
```
```
Sarah is not very tech-savvy, but she wants to
get some recommendations based on what she
is interested in, and needs the UI to be easy to
understand
```
## Open Questions

```
Question Answer
```
What does the application do, and
how quickly does it do it?

```
The recommendation AI will recommend research, other
users, and groups to our users in real-time when they go
to the “explore” page in Outfox
```
How will the user make use of the
recommendations?

```
There will be a feature on the explore page that will
allow users to add friends, favorite groups, and favorite
resources
```
How will the user see more
information about the users, groups,
or resources that are being
suggested?

```
There will be buttons on the explore page to view “more
info” about the suggestions from the recommendation AI
```
How will the recommendation AI be
able to learn from what the user
posts, even after being deployed?

```
We are going to generate tags based on user’s uploads
and feed that to our recommendation AI, and we will
also ask new users to pick some tags that they are
interested in when they sign up for an account
```

## Out of Scope

```
● The recommendation AI will be continuously learning, so there will need to be upkeep in
the future
● If there are new forms of uploads, such as video media, the recommendation AI will need
to be updated to match these changes so that it can recommend this new form of upload
```
## Stale Branches:

```
● StaticSite branch has UserDocumentation (47 commits ahead and 153 behind master)
● quill branch is basically the same as StaticSite branch, but it has TextEditor.jsx and some
dependencies (52 commits ahead and 153 behind master)
● ManagedTransactions branch has changes to the controllers (7 commits ahead and 26
behind master)
● Deployment branch has changes to the friend controller, package, and it also has docker
stuff (4 commits ahead and 19 commits behind master)
● brian branch has changes to controllers, App.ts, styles, documentation, etc. (14 commits
ahead and 0 commits behind master)
```

# Installation/Deployment Guide

This is the document for how people in the future can install the code base, hardware, software,
etc. to get outfox and outfoxAI. Some of these instructions are in the general outfox github
repository, but I thought it would be beneficial to add the instructions here, in case the github
documentation changes.

# Installation

## PART I:

~ Getting github repository access
● The branch that our outfox ai work will be shown on is the explore-page branch, this is
because the explore page is where users will go to get recommended users, groups, or
resources from our AI.
● Github repository access for the outfox can be granted by Brian Gormanly, and this is the
link to the githubrepository
● Github repository access for the outfoxAI code can be granted by Griffin Puc, and this is
the link to the githubrepository

## PART II:

~ Installing PostgreSQL Database to get outfox on your local machine (created by Griffin):
**Windows:**
For Windows, the best way to install PostgreSQL is through a website called Enterprise
Database. It will ask you to create a free account,please do that because its easier to install this
all pre-packaged. The reason being is the company bundles PostgreSQL, pgAdmin and the
company's own stack builder, which is only a few of the tools. Select the 64-bit version unless
you have a 32-bit version of Windows. We are using PostgreSQL version 14 (13 also works).

1. Install the interactive installer from EnterpriseDatabase - PostgreSQL.
2. Run the installer as administrator and answer yes to allowing the program to make
    changes to your computer. When its asking to make changes to your computer it will be
    editing your path variable meaning when you open Windows Powershell or Command
    Line you can run the command psql.
3. Accept the default install location. (Unless you know what you are doing)
4. Click through until you hit the select components screen. At the select components screen
    select the boxes for pgAdmin, Stack Builder, and Command Line Tools.
5. It is then going to ask where to store the data. We would **heavily** suggest to use the
    default location unless you know what you are doing.
6. It is going to ask to set a password. Set it to something you can remember because this
    will be the password for the postgres user which is the root user.
7. Next, it is going to ask you to select the port number. We would suggest using the default
    of **5432** unless you have another software running onthat port. (Like a older version of
    PostgreSQL or MySQL. In this case use 5433.)
8. Select your locale, WE suggest using the default one. Then click your way through the
    screens until the installation begins.
9. Once the installation is done, it will ask you if you would like to obtain additional
    packages through Enterprise DB's stack builder. Select the box and hit finish.


10.Once the stack builder launches, hit the PostgreSQL installation on the drop down menu
and click **next**.
11.Expand the spatial extensions menu and select either the 32-bit or 64-bit version of the
PostGIS bundle for the version of PostgreSQL you installed. Then, expand the add-ons,
tools and utilities menu and select EDB Language Pack. Click though several times until
all software is installed.
12.When the install for the files is finished, click **next** toinstall both components. Agree to
the license for PostGIS. Click through until you are asked to choose components. Make
sure **PostGIS and Create spatial database** are selected.Click **next** and accept the
default database location.
13.Enter the password you made for the Postgres user that was prompted earlier in the
installation. Then continue through the prompts until PostGIS is installed.
14.Answer **yes** when asked to register GDAL. Also **yes** to
setting **POSTGIS_ENABLE_DRIVERS and
POSTGIS_ENABLE_OUTDB_RASTERS**.
15.Installation is complete. Please view the portion on how to get the Outfoxdb created.
**MacOS:**
For MacOS the best place to install PostgreSQL is from PostgreSQL App. This includes all the
same drivers that the windows install has but its compiled into an easier to install form. We are
going to be installing version v12.4 or v13. In our case they both work.

1. Go to PostgreSQL App website and install the app imagewhich will end in .dmg.
2. Double click the .dmg file to open it, and then drag and drop the app icon into your
    applications folder.
3. Open PostgreSQL by double clicking the app icon. When it opens click Initialize to
    create and start a PostgreSQL database.
Hint - A small elephant icon will be in your menu bar indicating that you now have a database
running. If you would like CLI tools follow the instructions at PostgreSQL App CLI Tools.
Now we are going to install pgAdmin in order to manage our postgreSQL. This is why the
command line tools are necessary. (Command line tools are more convenient if you are use to
working with them). Since Postgres App does not include pgAdmin we will do that now.
1. Visit the pgAdmin website. This link will bring youto the macOS downloads
automatically.
2. Select the latest version and download the installer. (The file extension is .dmg)
3. Double click the .dmg file and click through the prompt accepting the terms. Then drag
pgAdmin's elephant app icon into your Applications folder.
4. Double click the app icon to launch pgAdmin. (May be called pgAdmin4 - the same
thing)
Hint - Upon first opening pgAdmin a dialog might appear saying "pgAdmin.app can;t be opened
because it is from an unidentified developer.". Right click the icon and select Open. The next
dialog should give you the option to open the app. Your Mac will remember you've granted it
permission.
**Linux:**
The best way to install postgresql on linux is to check your distributions documentation on it. So,
I will only be covering the install for Ubuntu.
● Ubuntu


1. By default Ubuntu ships with PostgreSQL in the aptitude package manager.
2. Open up your terminal and run sudo apt-get install postgresql
    postgresql-contrib.
3. Restart your system after the install and the service will be run automatically.
Note - On Ubuntu pgAdmin typically isn't available. If you would like to try use pgAdmin4 Apt
Install

## PART III:

~ Creating the User and Database
**Windows and Mac (and linux if you installed pgAdmin):**

1. Open pgAdmin and if asked put in the postgres user password you created during the
    install.
2. Hit the plus on servers. This will show you the PostgreSQL database currently running.
3. Right click on Login/Group Rules. Then hit create new role the name will be **sqlize**.
4. Go the the privileges tab and click can login, superuser, create database, update catalog,
    and inherit rights from parent roles. Hit save.
5. Now right click the database called PostgreSQL and click create database.
6. A prompt will appear and where it says database write **outfoxdb**.
7. Underneath there will be a dropdown for owner and set the owner to **sqlize**.


**Linux (Only terminal):**

1. Open the terminal and type sudo -i -u postgres. Thiswill switch you over to the
    postgres user which is in charge of **postgreSQL**.
2. Create the **sqlize** role in terminal -> psql -c "CREATE ROLE sqlize WITH CREATEDB
    CREATEROLE LOGIN INHERIT PASSWORD 'yourpasswordhere';"
3. In the terminal type createdb -O sqlize outfoxdb.This will create a database called
    outfox with **sqlize** as the owner.

## PART IV:

~ Allow logging into the database without a password
~ This part is strictly for your local machine. In production this would not be a standard thing.
**Windows:**

1. Go to C:/Program Files/postgresql/13/data and openpg_hba.conf.
2. When opening the pg_hba.conf scroll to the bottom and you should see two lines. One
    will say host all all 127.0.0.1/32 md5 and the otherwill be host all all ::1/
    md5.
3. Where it says md5 you will change them to trust. This allows connections from your
    local machine to your database to not require a password.
**MacOS:**
1. Open the terminal and type ps aux | grep postgres.This only works if a postgreSQL
server is running.
2. The output will look like user 3391 0.0 0.0 2615032 804 ?? S 18Dec15 1:01.
/usr/local/opt/postgresql/bin/postgres -D /usr/local/var/postgres -r
/usr/local/var/postgres/server.log. Most of this doesnot matter, the only
important part is the part after -D so in this case /usr/local/var/postgres.This is
where postgres is install on your mac machine.
3. Navigate to where you Mac has installed postgres using cd[folder name here] and cd
...
4. Once you have reached the postgres folder you should be able to see the pg_hba.conf file.
5. Open it in a text editor and scroll down to the bottom. You will see host all all
127.0.0.1/32 md5 and the other will be host all all ::1/128 md5. Change the md
part to trust. This will allow you to connect your local machine to your local database
with no password


**Linux:**

1. Open the terminal and use postgres user to open up psql by running sudo -u postgres
    psql. This will make you enter the psql shell as postgres.
2. Run SHOW hba_file; in the psql terminal. This willshow you the directory in which
    the pg_hba.conf is installed.
3. Switch to the postgres user by running sudo -i -upostgres and navigate to the
    directory that the pg_hba.conf is located. (In order to get there you need to be the user
    postgres)
4. Open the pg_hba.conf using vim, emacs, or nano(easiest) and scroll down until you
    see host all all 127.0.0.1/32 md5 and the other willbe host all all ::1/
    md5.
5. Switch where it says md5 to trust. This will allow our local machine to connect to the
    local database without a password.

## PART V:

~ Testing the database by running the project
~ This part applies to every operating system (not specific to one OS or another)

1. Pull from master. Master will **always** work. So, inorder to make sure out project works
    we will pull/clone from master.
2. In the outfox directory run npm i.
3. In the outfox/server directory run npm i.
4. In the outfox/client directory run npm i.
5. After all this, in the terminal outfox directory runnpm run devto run outfox in the
    browser

## PART VI:

~ connecting to the remote postreSQL server
**Requirements:** Local install of pgAdmin, internet connection

**Step 1:**
● Check postgres to make sure the general outfox server is up
● Open pgAdmin


**Step 2:**
● Add new server (right click ‘Servers’ > ‘Create' > ‘Server...’

**Step 3:**
● Enter server details as outlined below
**General >** Name: Whatever you’d like, in this case‘Outfox Test’
**Connection >** Host:pg.terramisha.com
**Connection >** Port: 5432
**Connection>** Username:First initial last name (Ex:Kevin Brown would be ‘kbrown’)
**Connection >** Password:Username + 123! (Ex: kbrown123!)




**Step 4:**
● Changing database server in Outfox
● If you wish to use remote dev server with outfox, update databaseConnection.ts with your
correct details.
● You will need to edit the usernames, host, and add a password field.

## PART VII:

~ Get the ai code onto your local machine

1. Clone thisrepository
2. Install Pandas: pip install pandas
3. Install tqdm: pip install tqdm
4. Add a CSV data file to ROOT_DIR/csv/raw_data.csv
5. Build boolean matrix: python ./main.py gbt
6. Build correlational matrix: python ./main.py gcm (Thismay take some time depending
    on matrix size and PC specs)
7. Test recommendation output: python ./main.py rec [tag] [output num]
Example input and output should look like this:
> python ./main.py rec fashion 4
> Recommendations: ['CREATIVE', 'DRAWING', 'AESTHETICS', 'ART']

# API Documentation

Here is the link to the outfox API documentation, this will later be written up in this
documentation:https://documenter.getpostman.com/view/12985314/TVYDeKfh


# Deployment

~ This section will go into the requirements and pre-requirements for deployment
● How to deploy the whole stack on Linux and Windows
Deliverables:All userids, passwords, IP addresses,and any other information required to
completely recreate the environment and install the necessary software will be required.
**Deploying onto Griffin’s Debian Linux server:**
~ In order to test the steps for deployment, we stood up outfox and outfox ai onto Griffin’s
Debian Linux server. We had to ssh into the terminal on a VPN using WireGuard.
Step 1) install the following:
● git → (sudo apt-get install git.)
● npm → commands used in the “installing npm-node-git.txt” file in the shared google
drive folder
● node → commands used in the “installing npm-node-git.txt” file in the shared google
drive folder
Step 2) in ssh terminal cd to: /home/griffin/Desktop
**COMMANDS:**

1. cd ..
2. cd griffin/
3. cd Desktop/
**Note:** the following commands are assuming you havepermissions to clone outfox
Step 3) in ssh terminal, make sure to configure your github information properly
**COMMANDS:**
1. git config --global user.name“user name”
2. git config --global user.email “useremail@email.com”
3. to see your configs, run → git config --list


Step 4) clone outfox from github
**Note:** once you have cloned it, you will be on themaster branch
**COMMAND:**

1. sudo git clonehttp outfox link from github
Step 5) Reference the above documentation for how to install outfox with the npm i commands.
**COMMANDS:**
1. sudo npm install then cd client
2. sudo npm install
3. cd into client → and then sudo npm install
4. cd into server → sudo npm install
→ failed on installing the bcrypt because we are not root user, the fix was to run the following
command which tricks ssh terminal into thinking we were the root user:
Inside of outfox/server run the command: sudo npm install bcrypt --unsafe-perm=true
--allow-root
Step 6) In the main outfox directory run the following:
**COMMANDS:**
1. sudo npm run dev
OR
1. sudo npm run server
2. sudo npm run client
Step 7) In order to test if outfox is properly stood up and connected we curl a specific page
**COMMANDS:**
1. In the server → curl 10.10.9.130:
**Note:** It should return the source code from outfox’sfront page, if so that means it works.


Now we want to standup outfox ai:
Step 1) Quit out with command → exit
Step 2) Go back into the same Desktop
**COMMANDS:**

1. cd ..
2. cd griffin/
3. cd Desktop/
Step 3) clone outfoxai from github
1. sudo git clone the master branch
Step 4) Install python
1. sudo appt install python
2. python app.py
Step 5) Install pip
1. sudo appt install python.pip
Step 6) Install all the packages that griffin used
Step 7) Once you have installed everything, run these commands
**COMMAND:**
1. From inside the outfoxai/api directory run → sudo python3 app.py
**Note:** it should say “running on all addresses”
Step 8) In order to test if outfoxai is properly stood up and connected we curl a specific page
**COMMAND:**
1. curl 10.10.9.130:


**Deploying onto our Windows server in the basement of Hancock:**
~ After we had tested the steps for deployment on Griffin’s Linux server, we stood up outfox and
outfox ai on the Windows server that Andy created in the basement of Hancock on the Marist
wifi.
**Note:** the following commands are assuming you havepermissions to clone outfox
Step 1) clone outfox from github
**Note:** once you have cloned it, you will be on themaster branch
**COMMAND:**

1. git clonehttp outfox link from github
Step 2) Reference the above documentation for how to install outfox with the npm i commands.
**COMMANDS:**
1. npm install in the main outfox directory then cd into client
2. npm install
3. cd into client → and then sudo npm install
4. cd into server → sudo npm install
Step 3) In the main outfox directory run the following:
**COMMANDS:**
1. npm run dev
OR
1. sudo npm run server
2. sudo npm run client


### NOTES:

There were changes made to outfox to get it working correctly, and they were done with the
intention of it being deployed in the way it is deployed currently for the OutfoxAI team
● However, if the Webdev team (or any future team) tries to deploy to a different server,
they will also have to then setup Postgres and OutfoxAI for it to work without changing
anything
Which isn’t exactly an issue, just something future teams should know...
● Future teams would just have to follow the full instructions to deploy outfox including
setting up the db postgres stuff as defined in the wiki, then go clone the outfox-ai
repositiory, then install python 3.
● Then future teams would have to go into outfox-ai-api in the repository, and call
corematrix, and then app.py, stopping to install any packages it yells at you about along
the way using pip
● Then make inbound rules to allow connections to ports 5432, 105, and 3000
● The current IP address as of 12/8/2021 is: 10.10.9.130:


# Project Plan

The Jira Board for the Recommendation AI project:
~ This is interactive on the Atlassian Confluence and Jira page
https://outfoxai.atlassian.net/jira/software/projects/RAI/boards/

The Road Map for the Recommendation AI project:


~ This is interactive on the Atlassian Confluence page
https://outfoxai.atlassian.net/jira/software/projects/RAI/boards/1/roadmap

# Requirements Gathered/Client Interview

# Q&A

Outfox Recommendation AI Questions:

1. The purpose of the recommendation AI is to bring users together who have
    commonalities, what are some specific qualities that you would like to see the AI
    recommending based off of?
       1. As a tool for academic research, bringing relevant info to a person. Can be done
          by keyword, or maybe other contextual stuff. (ex. Sees research from
          neuroscience and finds a connection with an existing user). But mainly as finding
          the most relevant academic research.
             1. What about recommending other people?
                1. That is up to us to decide
2. Will users have a choice in whether the AI uses their personal information for
    recommendations?
       1. Yes, but no: Data can be used to train the algorithm, but can be determined to not
          be accessible. All data can be used for the AI and engine, but there should be a
          flag in place to determine whether or not the info can be displayed in the feed.
3. Would you like new users to be notified about the recommendation AI when they join, so
    as to let them know that their information might be used?
       1. Yes, they should be notified. Maybe a short concise paragraph, but that's it.
4. Would you like there to be a separate page for users to access the recommendation AI,
    and if so do you have a preference for a specific outfox page from which the users should
    get to the recommendation page?
       1. That was the intention for the explore tab. Although, not all of it has to be in one
          place.
5. Would you like the recommendation AI to have a name, such as “CommUnity”, to make
    it seem more “friendly” to users?
       1. sure!
6. Are there any professors that you recommended we speak to, to learn more about
    machine learning and AI?
       1. Dr. Eitel Lauria
7. When the AI makes recommendations to the user, how many results should we show on
    the page so as not to overwhelm the user/flood them with information?
       1. As big as it needs to be. The UI should do a good job of showing the prioritized
          list. Use skeletons to show processing.
8. What type of information should the AI recommend? Such as, other users, papers,
    courses, etc?
       1. Up to us to decide: Users, groups, resources
9. What problems with the current Outfox do you think this recommendation AI would
    solve?
       1. Discoverability. Not needing to know who to share what resource to.


```
10.What if any, are the security risks involved with the recommendation AI that you would
like us to prioritize? (e.g. user’s personal information via the recommendation AI being
hacked)
```
1. Talk to Cassimer. Although, it shouldn’t be an issue as not much PI is captured.
    Not a big concern. Have disclaimer saying that outfox is not a secure encrypted
    place for data
11.Will users have to input information about themselves manually in order for the
recommendation AI to use their information, or will the recommendation AI gather user’s
info in a more automated and “behind the curtains” way?
1. Generally it should be doing it behind the curtains.
12.In the pitch for Outfox, one of the criteria for a “perfect learning platform” is that the
platform “Is social: Opening a safe central hub of learning means collaboration and
sharing of information can be easier than ever.” which seems most applicable to our task.
What does success look like for the recommendation AI in terms of being a place where
users can share knowledge in the easiest way possible?
1. Taking away the need to actively look for research, and having a system that
would do the searching for the user.
13.There are many tools that can be used to create neural networks for ML/AI, are there any
specific tools that you would like us to use for the recommendation AI?
1. No. Maybe Watson, or tensorflow. But, don't be afraid of just building a neural
net. It might actually be the easiest approach. We can also maybe use his
14.Is the explore page of outfox for the recommendation AI, or is it supposed to be used for
another project?
Side notes:
● The goal for every team is to have a working thing running on a server at the end,
available on the Marist network


System Use Case Diagram:● The following diagrams show how the hardware and software is implemented for Outfoxand OutfoxAIArchitecture Diagram

Entity Relationship Diagram:
- can be seen on the Confluence page


Flow Chart :~ illustrates how the recommendationAI will connect to Outfox (created by Sam)

- can be seen on the Confluence page

# UI Diagrams: wireframes and mockups

## User interaction and design

~These are our initial mockups of what the explore page will look like once built out and
connected to the recommendation AI.
Explore Resources:
- can be seen on the Confluence page

Explore Users:
- can be seen on the Confluence page

Explore Groups:
- can be seen on the Confluence page

# Current Page Design:

The explore Users page:
- can be seen on the Confluence page
The pop-up for users:
- can be seen on the Confluence page

The explore Groups page:
- can be seen on the Confluence page
The pop-up for groups:
- can be seen on the Confluence page

The explore Resources page:
- can be seen on the Confluence page
The pop-up for resources:
- can be seen on the Confluence page

The dashboard:
~ which has favorited groups and resources
- can be seen on the Confluence page
The favorite Groups page:
- can be seen on the Confluence page

The favorite Resources page:
- can be seen on the Confluence page

# User Guide

This is the user training manual if required, for users who are new to outfox and are not sure how
to access specific features such as the explore page for recommendations.

## PART I:

~ How to log into outfox
**Step 1)** For new users who have never logged into outfox,the first step is to bring it up in your
browser

**Step 2)** On the main home page there should be thesebutton options:
● sign up
● log in
● get started


The sign up and get started buttons will bring you to the same page:
- can be seen on the Confluence page

The log in button will bring you to this page:
- can be seen on the Confluence page

## PART II:

~ Navigating to the explore page to get recommendations from our AI
**Step 1)** Getting into outfox
● If you have never used outfox before, sign up by creating a free account, and select tags
that you are interested in
● If you have already created an account, sign in with your user credentials
Once you are in, you should see a dashboard page that looks like this:
- can be seen on the Confluence page

**Step 4)** Navigate to the explore page
● If you would like recommendations for users, groups, or resources...
● click on the “explore” button on the left side-bar, it will bring you to a page that looks
like this:
- can be seen on the Confluence page

**Step 5)** How to navigate from the users button to thegroups or resource buttons to get those
recommendations
● The default for recommendations is suggested users, but if you would like to get group or
resource suggestions click on the buttons at the top
● If you click on groups for example, it will send you to a page like this:
- can be seen on the Confluence page

```
● If you click on resources for example, it will send you to a page like this:
- can be seen on the Confluence page
```
### PART III:

~ Viewing more information and adding friends and favorites
● If you would like more information about suggested groups or resources you can click the
“more info” button, which will trigger a pop-up with more information
● You can send a friend request to suggested users on the explore page by clicking the “add
friend” button
● You can also “favorite” suggested groups and resources, which can be viewed from either
the dashboard, or from the respective “favorite groups” or “favorite resources” pages

# IT Documentation

This is the IT Documentation, it contains a visual depiction of OutFox’s Enterprise Architecture.
Also included are the instructions for the physical installation of the server’s router, switch,
cabling, and ports. Included as well are the instructions on how to create the VMware Windows
Server. Further instructions can be found in the Deployment and Installation Guide.

# Enterprise Architecture
- Visual can be seen on the Confluence page
# Physical Install

**Part I:**

1. Physically install your router, switch & server in the rack where assigned.
2. Cable router f0/0 to ecrl-rack2-j48e ports 20-29 (team 1 —> port 21, team 2 —> port 22, team
10 —> port 20)
3. Build your own patch cable(s) as required and instructed by Algozzine.
4. Cable router f0/1 to your capping switch port 48.
5. Cable capping switch port 1 to your server’s Ethernet 1 port
6. Cable server IMM port to ecrl-rack2-j48e ports 0-9 (team 1 —> port 1, team 2 —> port 2,
team 10 —> port 0)
7. Cable server to switch port 2 Configuring Router
**Part II:**
1. Configure f0/0 for assigned IP
2. Create a sub interface for f0/1.(1000+team #) —> (team 1 —> 1001, team 2 —> 1002)
3.enable 802.1q on sub interface
3. Configure ip on the interface for your subnet Configure Switch
**Part III:**


1. Add the vlan
2. Configure port 48 to trunk mode
3. Configure port 1 to access mode Configure Server
4. Configure RAID on your server – setup either RAID5 or RAID6 depending on how many
drives you have.

# Server Configuration

1. Install ESXi on your server to virtualize it
2. Set server name to Windows OutFox Server 10.10.9.
3. Select the Capping Cluster as the “compute resource”.
4. For storage selection, choose “Capping - Current”
5. Set the compatibility to ESXI 6.5 and later
6. Select Windows Server with Windows 10 as the guest OS.
7. For hardware, choose 4 CPU, with 4 cores per socket.
8. Select a hard disk with 50 GB of storage.
9. Set the CD/DVD Drive on the Datastore ISO and select “Connect at Power On”
10. Choose the ISO-Repo store, when prompted and select the Windows folder.
11. Then choose Windows 10.
12. Start up the Web Console of the Server and choose the appropriate disk to launch the boot
when prompted.

# AI Documentation

This is the documentation for OutfoxAI, which details...

```
1. Main Functions
2. Supplemental Functions
3. The Section on How To Do Things
```
~ The AI portion of Outfox is powered by utilizing a correlational matrix. This is a popular method when deploying recommendation engines, and
produces promising results.

Helpful Resources:

```
What is a Correlation Matrix? - Displayr
Collaborative Filtering based Recommendation Systems exemplified.. | by Chhavi Saluja | Towards Data Science
```
## Main Functions

## Corematrix & Recengine:

```
The corematrix python file provides functions that analyze a users tags and generates recommendations. This works by generating a set of
tags based on their favorited groups. The set of tags is then used to generate recommendations for that user. A correlational matrix
containing relations between every tag powers this operation. Though this is the portion that powers the main AI behind outfox, a good
amount of work is being done behind the scenes by other components as well.
```
## Corescraper:

```
The corescraper python file provides functions that scrape incoming resource files to generate a set of tags from a predetermined list. This
works by utilizing NLTK’s natural language processing library to isolate keywords based on frequency and other parameters. These are
then processed using cosine similarity (similar to the correlational matrix) using natural language processing models provided by Gensim to
generate similar keywords already present in our tag bank. This is an important step as it allows new data to be related to existing data
banks even if it is of a new topic.
```
## Supplemental Functions

## Connect:

```
Connect python file provides Postgresql connection functionality and holds all of the SQL used to perform database operations. This holds
many functions crucial to the AI functionality, though most of the functionality speaks for itself.
```
## Outfox-Datadumper:

```
The datadumper program is a handy feature used to inject custom data into the database. For example, as of current it automatically
creates users (with real names and data), creates groups, and auto-uploads resources from a generated bank of resources. This
generated bank of resources is automated using Wikipedia to generate random categories and documents and was quite helpful in
creating mass banks of data to be scanned and processed by the AI code.
```
## The Section on How To Do Things

## Setting Up a Database Connection:

If you see yourself needing to connect to a different database or change credentials, fear not as there is a handy init file that is your one stop
shop for connection needs. db.ini holds information for database host, database, user, and passsword.

For example:
- Visual can be seen on the Confluence page

## Initializing a Correlational Matrix:

If you'd like to generate a new correlational matrix, I would recommend doing a pg dump from an existing database because it will be a lot easier
(and faster). This is something for which documentation can easily be found online (ExampleA, exampleB, exampleC). The reason for this is that
procedural learning is not a fully implemented feature. If however, you still wish to build a new matrix you may follow these steps, though some
bugs or errors may occur.

Step 1: In calc.py modify the generateBoolsI() function to take your current database parameters. You may also take data from a csv as it is
simply a pandas dataframe. This is where you are loading pre-generated groups/sets of tags to initialize the matrix.

Step 2: in corematrix.py, trigger the buildMatrix() function. This will build the boolean matrix and then build the correlational matrix while
committing relations to the ai_correlation database table.





