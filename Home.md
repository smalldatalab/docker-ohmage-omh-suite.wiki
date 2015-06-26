# Ohmage OMH Suite

This wiki provides documenation for installing and deploying the Ohmage OMH suite of servers and tools.  For more information about Ohmage OMH, view the [main website here](http://ohmage-omh.smalldata.io/)

To run your own instance of the Ohmage suite on a physical or virtual machine, we provide a simplified deployment configuration that uses [Docker containers](https://www.docker.com/whatisdocker) and an [nginx server](http://nginx.org/en/).  We chose Docker because the Ohmage suite includes several interdependent servers, and Docker provides an easy way to deploy and interface those components without requiring knowledge of the underlying technologies used to build them.

Below is a list of all the components that you can install in the suite, along with links to the source code, if applicable.

- MongoDB
- PostgreSQL
- Ohmage Authorization Server 
- Ohmage Resource Server
- Ohmage Shim Server
- Ohmage Admin Dashboard
- Ohmage Data Processing Server

At a high level, the setup process will be:

1. Setup the machine.
1. Install Docker
1. Pull all the Docker images for the server components from the Docker Hub onto the machine.
1. Start and configure the databases.
1. Create a "Client ID" on a Google Developer Project (only if using Google Signin)
1. Configure and start each of the individual server components.
1. Configure and start nginx.


## Setup the machine

Our testing was done on an AWS instance, with their Ubuntu 14.04.2 distro. However, the suite should run fine on any OS that is supported by Docker and nginx.


## Install Docker

Once your machine is setup, you can find instructions to install Docker for your OS [here](https://docs.docker.com/installation/).

If you are using Ubuntu, the instructions are [here](https://docs.docker.com/installation/ubuntulinux/).

## Pull all the Docker images

All the images you will need are hosted on the Docker Hub.  To pull those images to your local machine, run each of the following:

```
sudo docker pull mongo:latest
sudo docker pull postgres:latest
sudo docker pull smalldatalab/ohmage-auth-server:latest
sudo docker pull smalldatalab/ohmage-resource-server:latest
sudo docker pull smalldatalab/ohmage-shim-server:latest
sudo docker pull smalldatalab/ohmage-dpu-server:latest
sudo docker pull smalldatalab/ohmage-admin-server:latest
```

## Start and configure the databases

To start both databases, run the following:

```
sudo docker run --name ohmage-mongo -d mongo:latest
sudo docker run --name ohmage-postgres -d postgres:latest
```

The Mongo database is ready to go, but the Postgres database needs to be initialized by adding a few tables.  To add those tables, complete the following steps:

1. Run `docker exec -it ohmage-postgres bash` to start a shell on the `ohmage-postgres` container
1. Run `psql -U postgres` in the resulting shell to start `psql`
1. Copy and paste the contents of the [setup script](initialize-auth.sql) to create the schema.
1. `\q` to exit `psql`
1. `exit` to exit the shell


## Create Google Client ID

If you wish to allow users to login using a Google account, you will need to have a project on the Google APIs Console (you can create a new one or add to an existing one).  You can find more information about that [here](https://developers.google.com/console/help/)  Within the project, you must add credentials for an OAuth client, and get a "Client ID" and "Client Secret".

To add a Client ID, navigate to the project console, and on the left-hand menu select APIs & auth > Credentials.  Select "Create a new Client ID".  Enter the information and create the ID.  NOTE: You must have a domain name for your server, because Google APIs does not accept raw IP addresses as redirects.   


## Configure and start other server components

The next sections will give you commands to start each of the Docker containers.  When starting the containers you will pass in configuration variables used by the server as a `-e` parameter.  Some variables will be specific to your environment, and in those cases we will denote places where you should fill in variable values with `{}`.  For example, we'll reference your domain name as "{BASE URL}".

Start the authorization server with:

```
sudo docker run --name ohmage-auth --link ohmage-postgres:omh-postgres --link ohmage-mongo:omh-mongo -d -p 8082:8082 -e application.url={BASE URL}/dsu/ -e google.clientId={GOOGLE CLIENT ID} -e google.clientSecret={GOOGLE CLIENT SECRET} 'smalldatalab/ohmage-auth-server:latest'
```

Start the resource server with:

```
sudo docker run --name ohmage-resource --link ohmage-postgres:omh-postgres --link ohmage-mongo:omh-mongo -d -p 8083:8083 -e server.port=8083 -e spring.dataSource.username=postgres -e spring.dataSource.password=postgres 'smalldatalab/ohmage-resource-server:latest'
```

Start the shim server with:

```
sudo docker run --name ohmage-shim --link ohmage-mongo:mongo -d -p 8084:8084 -e openmhealth.shim.server.callbackUrlBase={BASE URL}/shims -e server.port=8084  'openmhealth/ohmage-shim-server:latest'
```

Start the DPU server with:

```
~TODO~
```

Start the Admin server with:

```
~TODO~
```


## Configure and start nginx server

If it isn't already, install nginx.  On Ubuntu you can do this with:

```
sudo apt-get install nginx
```

~TODO~ Sample config file and instructions to copy to server. 

