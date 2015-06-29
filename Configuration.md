Drata runs on your network. That means, you don't have to login to any external application to access it. Drata runs on node. So you may install it on windows as well as linux based servers.
Installing and configuring Drata is a piece of cake.

#####ubuntu
###### 1.Update the package manager
    $sudo apt-get update
###### 2.Install node distro-stable version
    $sudo apt-get install nodejs
###### 3.Install node package manager
    $sudo apt-get install npm
###### 4.Install [MongoDB](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/)
###### 5.Install Git
    $sudo apt-get install git

#####Mac
###### 1.Install node 
You may install node directly from http://nodejs.org/download/. 

This should install npm as well (node package manager)
###### 2.Install [MongoDB](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/)


I suggest you install MongoDb using [homebrew](http://brew.sh/). It is mentioned on mongo website. Trust me, it will save you some extra work.
###### 3.Install Git 

You may install both Git and a client using https://mac.github.com/


or you may install it from http://git-scm.com/download/mac

##### Windows
###### 1.Install [Node](http://nodejs.org/download/)

This should install npm as well (node package manager)
###### 2.Install [MongoDB](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/)
###### 3.Install Git

You may install both Git and a client using https://windows.github.com/

or you may install it directly from http://git-scm.com/download/win

##### Now it's time to setup your Instance of Drata.

First, clone the Master branch, since it is the stable version.


If you want to take a peek at ongoing development, and some untested features, go ahead and clone the dev branch.

then, install all the project dependancies for Drata


    $sudo npm install

Now, configure the database server information in /routes/config.json.

    

	{
		"demo" : true,
		"dataSources" : [{
			"alias" : "alias_name_for_server",
			"serverName": "actual_server_name",
			"port" : PORT_NUMBER,
			"type": "mongodb"
		},{
			"alias" : "alias_name_sql_server",
			"serverName": "actual_server_name",
			"type": "sqlserver",
			"username": "username",
			"password": "pwd"
		}],
		"drataInternal" : {
			"serverName": "localhost",
			"port" : 27017,
			"databaseName": "drataStore"
		}
	}


"dataSources" is an array, so you may configure as many database servers as you want. 

"drataInternal" is the database that Drata uses internally to store your local instance information. So it is seperated out from other data sources.

"type" is the enum that identifies whether the database server is MongoDB or MS Sql Server. Currently Drata supports only those 2 types of database servers.

#######‘Alias’ property should be unique to properly identify the datasource. 