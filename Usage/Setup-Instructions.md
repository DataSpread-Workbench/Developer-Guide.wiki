

This setup instruction is intended to:
1. Deploy DataSpread-Workbench using docker to begin experiencing its features immediately.
2. Assist developers in deploying front-end and back-end development environments.
3. Locally deploy DataSpread-Workbench using the terminal to begin experiencing its features.


Please note that the operating system used in this guide is **Ubuntu 20.04 LTS**.
   
# Docker
### Install git and Docker

To install git and docker, follow the instructions on the following website:

[Install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

[Install Docker Engine](https://docs.docker.com/engine/install/ubuntu/)

And you still need to install docker-compose by
```bash
sudo apt install docker-compose  # version 1.25.0-1
``` 
You can check if docker-compose is installed successfully by 
```bash
docker-compose --version   
# print: docker-compose version 1.25.0, build unknown
```
### Clone the DataSpread-WorkBench Repository
```bash
git clone https://github.com/DataSpread-Workbench/Deployment.git
```
### Docker Login

First, you have to create a new personal access token on GitHub. 

When selecting scope, make sure you check the box for **read:packages**

![](creatingToken.png)

[Creating Personal Access Token](https://docs.github.com/en/enterprise-server@3.1/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token)

Make sure the personal access token you just created has been copied and saved somewhere locally.

Then go back to Ubuntu and continue by

```bash
cd Deployment/
export CR_PAT=YOUR_TOKEN
echo $CR_PAT | sudo docker login ghcr.io -u GITHUB_USERNAME --password-stdin
# enter your password if needed
# or use 
echo $CR_PAT | sudo docker login ghcr.io -u GITHUB_USERNAME --password CREATED_TOKEN
# to do the docker login if the --password-stdin one is not working
# if "Login Succeeded", then done
```
See [Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) for more information.

Now enter the following command
```bash
sudo docker-compose up
```
If there are no errors, you are ready to experiment with the features.

### Get ready for a try

Within the virtual machine, open a browser and navigate to **localhost:3000**. 

If everything goes according to plan, you will notice that DataSpread has been deployed.

# Deploying Developer Environment

### install nginx web server

Run the commands below to install nginx
```bash
$ sudo apt update
$ sudo apt install nginx
```
and then type Y when prompted to do so

Run the command below to make sure nginx was installed correctly `$ sudo ufw app list` one should see the output

```bash
Available applications:
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
```

Run the command below to allow necessary traffic

```bash
$ sudo ufw allow 'Nginx Full'
$ sudo ufw allow ssh
$ sudo ufw allow 8081/tcp
$ sudo ufw enable
$ sudo apt install fail2ban
$ sudo systemctl start fail2ban
$ sudo systemctl enable fail2ban
```

Run the commands below to finish setting up nginx
```bash
$ sudo systemctl start nginx
$ sudo systemctl enable nginx
```
and then check that nginx is started and running by running the command `$ sudo systemctl status nginx`. If everything goes well then move on to the next step!

If nginx.service is failed to start due to the error `(98: Address already in use)`. Use command `sudo netstat -tulpn | grep LISTEN` to determine whether the corresponding port is occupied, and stop the service that is occupying the port if necessary.

### Setup Dataspread-workbench frontend and backend sources

Clone the frontend and backend repositories. One can clone them anywhere but we will choose `/opt` for this instruction

```bash
cd /opt
$ sudo git clone https://github.com/DataSpread-Workbench/DataspreadFrontend.git
$ sudo git clone https://github.com/DataSpread-Workbench/DataspreadBackend.git
```

Change the permissions. Make sure to change the folder permissions so that it can be accessed. Find your username by running `$ whoami`. 

```bash
$ sudo chown -R <username>:<username> ./DataspreadFrontend
$ sudo chown -R <username>:<username> ./DataspreadBackend
```

### Setup frontend build tools
```bash
$ sudo apt install nodejs
$ sudo apt install npm
```
Setup the npm libraries navigate to the frontend folder and install the required packages by running
```bash
$ cd DataspreadFrontend
$ npm install
```

### Setup backend build tools and build
```bash
$ sudo apt install make
$ sudo apt install cmake
$ sudo apt install golang-go
$ sudo apt-get install mysql-client
$ sudo apt-get install libmysqlclient-dev
$ sudo apt-get install libpq5
$ sudo apt-get install libpq-dev
$ sudo apt install sqlite3
$ sudo apt-get install libsqlite3-dev
$ sudo apt-get install swig
```

Navigate to the backend folder and run the `build.sh`
```bash
$ cd DataspreadBackend
$ ./init.sh
$ ./build.sh
```
If all goes well, you should see `Run with LD_LIBRARY_PATH=cpp/cmake-build-debug/lib ./dataspreadbackend`

Navigate to `cpp/cmake-build-debug/lib` and enter `pwd` to get the absolute address of libraries. Set the environment variable `SOCI_BACKENDS_PATH` and `LD_LIBRARY_PATH` with this address.

```bash
$ export SOCI_BACKENDS_PATH=<path_to_lib>
$ export LD_LIBRARY_PATH=<path_to_lib>
```
To start the backend server, run `./dataspreadbackend` inside the DataspreadBackend directory. It listens on port 8081. Stop it with Ctrl-C.

### Setup databases
```bash
$ sudo apt-get install mysql-server
```

According to the user information given by the Marco defined in `DataspreadBackend\cpp\tests\data_manager\sheet_test.cpp` (See `DATASPREAD_CONNNECTION_STR` in the file):
```
username: dataspread-user-1
password: dataspread-pass-1
database: dataspread_local
```

To create a new account using the provided username and password, run
```bash
$ sudo mysql -u root -p # if it request a password, just enter an \n
```
then in the interactive mysql interface:
```mysql
mysql> use mysql;
mysql> create database dataspread_local character set utf8;
mysql> create user 'dataspread-user-1'@'%' identified with mysql_native_password by 'dataspread-pass-1';
mysql> GRANT ALL ON dataspread_local.* TO 'dataspread-user-1'@'%';
mysql> alter user 'dataspread-user-1'@'%' password expire never;
mysql> flush privileges;
mysql> quit
```

Then type this command to restart the mysql service `sudo service mysql restart`.

Next, run the following commands to install postgresql

```bash
$ sudo apt-get install postgresql postgresql-client
```

After installation, run the following commands to change the password for postgres
```bash
$ sudo vim /etc/postgresql/12/main/pg_hba.conf
```
and modify these three lines by the following
```
local   all             all                                     peer
host    all             all             127.0.0.1/32            md5 
host    all             all             ::1/128                 md5
```
After changing:
```
local   all             all                                     md5
host    all             all             127.0.0.1/32            trust 
host    all             all             ::1/128                 trust
```
Restart the PostgreSQL service by run
```bash
$ sudo service postgresql restart
```
Then log in to PostgreSQL, with no password needed
```bash
psql -U postgres
```
and change the password by running
```postgres
postgres=# \password postgres  
```
Enter the new password if applicable, and dont forget to change two "trust" back to "md5" in `pg_hba.conf` as well as restart the PostgreSQL service again.

After having your own password for postgres, run the following commands to create an new account by using provided information.

According to the user information given by the Marco defined in `DataspreadBackend\cpp\tests\data_manager\sheet_test.cpp` (See `DATASPREAD_CONNNECTION_STR` in the file):

```
username: dataspread-user-1
password: dataspread-pass-1
database: dataspread_local
```

To create an account using the provided information, run 
```bash
sudo psql -U postgres -h 127.0.0.1 # enter postgres' password if needed
```
then in the interactive postgres interface:
```postgres
postgres=# create user "dataspread-user-1" with password 'dataspread-pass-1' nocreatedb;
postgres=# create database "dataspread_local" with owner = "dataspread-user-1";
postgres=# \q
```

### Run Tests
Before running the tests, we still need to prepare two databases for sheet_test and dataspread_test.

``` bash
$ cd cpp/cmake-build-debug
$ sqlite3 data.db < ../../user_data_db.sql
$ echo 'CREATE TABLE "fromname" ("tablename" INT, x STRING);' | sqlite3 test.db
```

Now it is ready to run the tests
```bash
$ make tests
$ cd ../..
$ ./cpp/cmake-build-debug/tests/tests
```

# Locally deploying 

Open two terminal windows, navigate to DataSpreadBackend and DataSpreadFrontend, and run the following commands.
```bash
# backend
$ cd DataSpreadBackend
$ ./init.sh # if you did not run this command previously
$ ./build.sh # if you did not run this command previously
$ ./dataspreadbackend
```
```bash
# frontend 
$ cd DataSpreadFrontend
$ npm install
$ npm start
```
A web page with access to localhost:3000 will open shortly, allowing you to experience the functionally of DataSpread-Workbench.


