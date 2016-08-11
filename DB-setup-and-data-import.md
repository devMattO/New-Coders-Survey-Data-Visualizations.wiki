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