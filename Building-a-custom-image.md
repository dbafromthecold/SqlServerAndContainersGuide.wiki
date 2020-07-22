In the Persisting Data wiki we used docker named volumes to persist databases from one container to another but we had a manual step to perform before we could create a database in a custom location: -

    docker exec -u 0 testcontainer8 bash -c "chown -R mssql /var/opt/sqlserver"

We had to do this as SQL Server 2019 does not run as root in a container, it runs as the user _**mssql**_ and as such does not have access to that custom location.

So let's build a new container image that already has granted the _**mssql**_ user access to _**/var/opt/sqlserver**_. To do this we use a _**dockerfile**_: -


    FROM mcr.microsoft.com/mssql/server:2019-CU5-ubuntu-18.04

    USER root

    RUN mkdir /var/opt/sqlserver

    RUN chown -R mssql /var/opt/sqlserver

    ENV MSSQL_BACKUP_DIR="/var/opt/sqlserver"
    ENV MSSQL_DATA_DIR="/var/opt/sqlserver"
    ENV MSSQL_LOG_DIR="/var/opt/sqlserver"

    USER mssql

    CMD /opt/mssql/bin/sqlservr

Here's what each step in the _**dockerfile**_ does: -

1. We start from the SQL Server 2019 CU5 Ubuntu 18.04 image. So our custom image will be based on this
2. Make sure that we're running the following commands as the root user
3. Create the /var/opt/sqlserver location within the container
4. Change the owner of the /var/opt/sqlserver folder to the mssql user
5. The next three lines use environment variables to set the default data/log/backup locations to the /var/opt/sqlserver folder
6. Switch to the mssql user
7. Start SQL Server

So let's go ahead and build our custom image: -

    docker image build -t sqlimage1 .




# check image
docker image ls




# run container from custom image
docker container run -d `
-p 15555:1433 `
--env MSSQL_SA_PASSWORD=Testing1122 `
--name testcontainer5 `
testimage1




# check container is running
docker container ls -a --format "table {{.Names }}\t{{ .Image }}\t{{ .Status }}\t{{.Ports}}"




# get sql version
mssql-cli -S localhost,15555 -U sa -P Testing1122 -Q "SELECT @@VERSION AS [Version];"
 



# check databases
mssql-cli -S localhost,15555 -U sa -P Testing1122 -Q "SELECT [name] FROM sys.databases;"




# clean up
docker container rm $(docker container ls -aq) -f