To get a container up and running quickly, you can run

    docker run -d -p 1433:1433 `
    --env ACCEPT_EULA=Y `
    --env MSSQL_SA_PASSWORD=Testing1122 `
    --name sqlcontainer1 `
    mcr.microsoft.com/mssql/server:2019-latest

![Docker Run](/images/1.QuickStart/1.docker_container_run.png)

Execute that, the image will be pulled down for you. You can check this by running: -

    docker image ls

And you can then confirm that your container is running: -

    docker container ls -a

If your container is up and running you will be able to connect to it in SSMS or ADS via _**localhost**_