# Demo project for controling network valves with QGIS

1. `git clone` this repository

2. `cd demo_qgis_server`

3. `cp .env.sample .env` and edit its content according to your local environment

4. `cp conf/pg_service.conf.sample conf/pg_service.conf` and edit its content according to your local environment

6. Finally, spin up your containers:

## On Linux

You can use the convenient script `restart.sh`:

7. `chmod +x restart.sh`

8. `./restart.sh` and keep an eye on the server logs during testing...

## On Windows

Simply start the docker containers:

`docker compose up -d`

and keep an eye on the server logs during testing...

`docker compose logs -f`

## Modifying the QGIS server project

1. If you need to modify the QGIS server file `valve_control_server.qgs`, make sure to also create
a PostgreSQL service named `test_db` in the `pg_service.conf`file on your localhost, specifying
the local environment variables appropriate for your environment.    
More specifically, make sure that the value of the `port` parameter in your local `pg_service.conf`
file matches the value you specified for the `PG_HOST_PORT` environment variable in the `.env` file.

2. Once you updated and saved the QGIS server project file, you will certainly need to restart the container:

`docker compose restart`

`docker compose logs -f`
