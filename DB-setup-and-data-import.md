Do these steps in order:

1. Run script that creates the postgres DB & user.
    
    `> psql  ->  postgres command line`  
    `> \i [path to script directory]/make_db.sql;  -> runs script`

    If it runs correctly, you should see something like this:

    `DROP ROLE`  
    `CREATE ROLE`  
    `ALTER DATABASE`  
    `You are now connected to database "programmerdata" as user “andrew”.`
    
    This script starts by deleting old tables/roles/DBs with these names, so you can use it to recreate the database if necessary.

2. Make sure you have the current files/data from github. The sequelize command that makes the DB depends on configuration info in those files.

    * Reminder: you may need to NPM INSTALL from your project directory

3. Now that the project should be set up, copy the config.json file (not included in this repo) into your project's /config directory.

4. Run migration. 

    `> sequelize db:migrate`

    It should take several seconds. If it runs correctly, you should see something like this in your terminal:

    `Using environment "development".`  
    `== 20160810014610-surveydata_table: migrating =======`

5. Load the data.

    `> psql`  
    `> \c programmerdata;`

    [Load the CSV file](https://github.com/devMattO/New-Coders-Survey-Data-Visualizations/wiki/Data-import-(PostgreSQL)), replacing the dummy path with the path to your CSV file.

    If it runs correctly, you should see the number “15620” - the number of new records added.

    You can test this through a quick SELECT statement:

    `> SELECT COUNT(*) FROM surveydata;`

    you should see:

     `count`  
    `-------`  
     `15620`  
    `(1 row)`
