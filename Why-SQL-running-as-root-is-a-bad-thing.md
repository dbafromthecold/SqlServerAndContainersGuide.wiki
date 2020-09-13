_N.B. - This article is for containers running on a linux host._

Let's spin up a SQL 2019 container: -

    docker run -d -p 15789:1433 \
    --volume /etc:/etc \
    --env SA_PASSWORD=Testing1122 \
    --env ACCEPT_EULA=Y \
    --name testcontainer1 \
    mcr.microsoft.com/mssql/server:2019-CU5-ubuntu-18.04

and have a look at the top three lines of the log: -

   docker logs testcontainer1 | head -3

[[/images/6.NonrootContainers/1.sql_nonroot_container.png]]

SQL in 2019 containers no longer runs as the root user. This is a good thing! 

Looking at the mssql processes on the host itself: -

    ps aux | grep mssql

We can see that SQL is running as the user in the container (mssql user id is 10001).

Docker container don't utilise the user namespace in Linux (it breaks things) so users in a container are mapped to users on the host.

That mean that processes running as root in a container will _**run as root on the host**_

Let's see in an example why this isn't great.

First thing, let's create an image with SQL running as root. Create the following dockerfile: -

    FROM mcr.microsoft.com/mssql/server:2019-CU5-ubuntu-18.04

    USER root

    CMD /opt/mssql/bin/sqlservr

Build that image: -

    docker build -t sqlasroot .

Check that the image has been created: -

    docker image ls

Ok. On the linux box there is a user called andrew who can't run sudo commands: -

    sudo -l -U andrew

This is because he is not in the sudo group: -

    cat /etc/group | grep sudo

However, he can run docker commands to spin up containers! So let's switch to that user: -

    su andrew

And run a container from the image just created mounting the /etc folder from the host: -
    
    docker run -d -p 15799:1433 \
    --volume /etc:/etc \
    --env SA_PASSWORD=Testing1122 \
    --env ACCEPT_EULA=Y \
    --name testcontainer2 \
    sqlasroot


Looking at the mssql processes on the host: -
    
    ps aux | grep mssql

We can see that the new container is running as root! So jump into the new container: -
    
    docker exec -it testcontainer1 bash

And now add the user to the sudo group: -

    adduser andrew sudo

OK, as the container processes were running as root on the host we've not only added the user to the sudo group in the container but as we mounted the /etc/folder from the host, that user is now in the sudo group on the host as well!

Let's check that by exiting the container: -

    exit

And exit the user as well: -

    exit

Now recheck the sudo group: -

    cat /etc/group | grep sudo

The user is there! Because SQL was running as root, we were able to mount the /etc folder into the container and update the sudo group from there, even though we didn't have access on the host itself!

That's one example of why processes running as root in a docker container is a bad thing and so we should be glad that Microsoft switched the mssql containers to run as a custom user.