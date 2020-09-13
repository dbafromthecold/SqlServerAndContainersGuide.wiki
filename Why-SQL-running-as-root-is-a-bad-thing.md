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

[[/images/6.Non-rootContainers/sql_non_root_container.png]]

[[/images/6.Non-rootContainers/sql_non_root_container.png]]


[[/images/1.QuickStart/2.docker_images.png]]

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

















# try to switch to the root user
sudo -l -U andrew



# check the sudo group
cat /etc/group | grep sudo



# switch to another user
su andrew



# try switching to root
sudo su



# run a container mounting the /etc folder from the host
docker run -d -p 15789:1433 \
--volume /etc:/etc \
--env SA_PASSWORD=Testing1122 \
--env ACCEPT_EULA=Y \
--name testcontainer1 \
dbafromthecold/dockerdeepdive:customsql2019-root



# look at the log
docker logs testcontainer1 | head -3



# check the mssql process on the host
ps aux | grep mssql



# jump into the container
docker exec -it testcontainer1 bash



# add user to sudo group
adduser andrew sudo



# exit container and user
exit



# recheck the sudo group
sudo -l -U andrew



# switch back to the user
su andrew



# now switch to root
sudo su



# remove user from sudo group
sudo deluser andrew sudo



# delete container
docker rm $(docker ps -aq) -f