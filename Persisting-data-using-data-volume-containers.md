In a previous page we went through how to persist databases from one container to another using docker named volumes. In this post I want to go through another option, using data volume containers


The first thing to do to get started is to create (not run) a container from an image with a couple of volumes specified.

We don't need SQL running in this container so I'm going to use the ubuntu:18.04 image: -
    docker container create --name datastore \
    --volume /var/opt/sqlserver/data \
    --volume /var/opt/sqlserver/log \
    --volume /var/opt/sqlserver/backups \
    ubuntu:18.04

So here we've created a container with three volumes: -
    /var/opt/sqlserver/data
    /var/opt/sqlserver/log
    /var/opt/sqlserver/backups


Confirm that the container has been created: -
    docker container ls -a

In the background what's happened here is that docker has created us named volumes: -
    docker volume ls



# spin up a sql container with volume mapped from data container
docker container run -d \
--publish 15789:1433 \
--volumes-from datastore \
--env ACCEPT_EULA=Y \
--env SA_PASSWORD=Testing1122 \
--env MSSQL_DATA_DIR=/var/opt/sqlserver/data \
--env MSSQL_LOG_DIR=/var/opt/sqlserver/log \
--env MSSQL_BACKUP_DIR=/var/opt/sqlserver/backup \
--name testcontainer5 \
mcr.microsoft.com/mssql/server:2019-CU5-ubuntu-18.04



# confirm container is running
docker container ls -a --format "table {{.Names }}\t{{ .Image }}\t{{ .Status }}\t{{.Ports}}"



# change the owner of the sqlserver directory
docker exec -u 0 testcontainer5 chown -R mssql /var/opt/sqlserver



# create a database
mssql-cli -S localhost,15789 -U sa -P Testing1122 -Q "CREATE DATABASE [testdatabase3];"



# view the database files
mssql-cli -S localhost,15789 -U sa -P Testing1122 -Q "USE [testdatabase3]; EXEC sp_helpfile;"



# clean up
docker container rm $(docker container ls -aq) -f && docker volume prune -f