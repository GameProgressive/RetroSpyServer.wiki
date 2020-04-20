This page will help you setting up a RetroSpy Server.

Here's what you need to do in order to start a RetroSpy server:
1. Compiling the server
2. Configuring the database
3. Configuring the XML file


## Compiling the Server
The server requires .NET Core SDK 3.1 .

Type `dotnet build` to perform a build.

You can run any server by typing `dotnet run --project <server name>` to run the server.

## Configuring the Database
**NOTE: MySQL or MariaDB currently are the only supported database versions **
MySQL or MariaDB database requires an user that is able to access it and a database. 
Sqlite does not require any configuration, the database will be created at startup.

Drop [this](https://github.com/GameProgressive/RetroSpyServer/blob/master/CommonFiles/DatabaseCreationScript/RetroSpyMysql.sql) SQL file into your database and configure a new user that the server will use to login.

## Configuring the Database
The servers will ask for a configuration, the example configuration file is provided [here](https://github.com/GameProgressive/RetroSpyServer/blob/master/CommonFiles/ConfigFiles/RetroSpyServer.json)

Inside the <Configuration> tag you can find different options.
Some options are not listed in the default XML configuration, you can simply add them.

| Option Name | Description | Excepted values | Default value if nothing is specified |
| ------------ | ---------- | ------------------ | --------------------------------- |
| DefaultIP | The default IP if bind IP is specified for a specified server. | A string containing the IP | localhost |
| LogLevel | Specify the level of logs to be displayed. | Debug, Information, Warning, Error, Fatal | Information |
| DebugSocket | When this option is true and the LogLevel is Debug, it will logs all the data sent and received by the servers. | false |
| DefaultMaxConnections | Sets a default connection limit if no limit is setted for a specific server. | An integer that is greater than 0 | | 100 |

Each server contains the following properties:

| Option name | Description | Excepted value |
| ----------- | ------------- | ------------ |
| IP | Sets the IP of server | A string containing the IP. |
| Port | Sets a new port that will be binded by the server. (We suggest keeping default one for compatibility) | An integer |
| MaxConnections | Defines the maximum number of players that can be connected at the same time. | An integer |

**NOTE**: The default maximum number of connections is 255.

**NOTE2**: There is no current way to disable the Max Connections property, setting the property to a value lesser than 1 would make the server inaccessible.
