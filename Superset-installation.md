Superset is used to display aggregate data in dashboards in a more meaningful way with filters. We use our materialized view to populate the data, which is refreshed daily.

Superset official doc: https://superset.incubator.apache.org/index.html

# Installation on Servers
1. Create a virtual env (superset-venv) with python 3.6.6
(Install python3.6.6 with `./configure --enable-loadable-sqlite-extensions && make && sudo make install`)

2. Install superset 
`pip install superset`

3. Create an admin user (you will be prompted to set a username, first and last name before setting a password)
`fabmanager create-admin --app superset`

4. Initialize the database `superset db upgrade`

5. Create default roles and permissions `superset init`

6. Run `python import_supersetdata.py hostname db_name user "password" 2` 
(This script should be run as a cron job to update our materialized view data)

7. Run `superset import_datasources -p superset_2.yaml` to restore the db, table, table_columns and table metrices to superset.
So once we make the dashboard, we export it to save the datasources and its structure, this saved datasource can be used to load into other servers to replicate.
(More on Exporting and importing datasources: https://superset.incubator.apache.org/import_export_datasources.html#importing-and-exporting-datasources)

7. To start a development web server on port 8088, use -p to bind to another port, `superset runserver -d`

8. Open localhost:8088 or superset.[dev|staging].ilp.org.in

9. Login to Superset UI -> Click Sources -> Edit "ILP" Database -> In `SQLAlchemy URI` give `postgresql://username:XXXXXXXXXX@host/dbname`.
(This is because when you load the superset_2.yaml, it may be backed-up from staging or dev, so .yaml file will have its configuration which won't work with your current instance)

10. Login to Superset UI -> Manage -> Import Dashboards -> Choose the three dashboards for the repo.

11. Now you'll be able to see the data in the `Dashboards`.


## How the Superset UI changes deployed.
1. Make the necessary changes in the dashboard on any server.
2. Export the dashboard and rename/save the file in repo.(Step 7)
3. Import it on different servers from the UI
