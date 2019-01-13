This page will help you setting up a RetroSpy Server.

First, make sure you have produces a working binary. If not sure, see [here](https://github.com/GameProgressive/RetroSpyServer/wiki/Compiling).

Here's what we need to do in order to start a RetroSpy server:
1. Compiling the server
2. Configuring the Database
3. Configuring the XML file
4. Connecting the Game to the Server

## Compiling the Server
The server requires .NET Core SDK 2.0 or any greater version.

**NOTE:** You can also open RetroSpy.sln with Visual Studio 2017 if you're under Windows

Type `dotnet build` to perform a build and `dotnet run --project RetroSpyServer` to run the server.

You can pass any extra argument by using `-- argument`.
Type `dotnet run --project RetroSpyServer -- --help` for the list of arguments.

## Configuring the Database
**NOTE: If you are planning to use SQLite, skip to step 3.**
MySQL or MariaDB database requires an user that is able to access it and a database. 
Sqlite does not require any configuration, the database will be created at startup.

Drop [this](https://github.com/GameProgressive/RetroSpyServer/blob/master/RetroSpy.SQL) SQL file into your database.

## Configuring the Database
When the server is started with no configuration, a default one will be created.

Inside the <Configuration> tag you can find different options.
Some options are not listed in the default XML configuration, you can simply add them.

| Option Name | Description | Excepted values | Default value if nothing is specified |
| ------------ | ---------- | ------------------ | --------------------------------- |
| DefaultIP | The default IP if bind IP is specified for a specified server. | A string containing the IP | localhost |
| LogLevel | Specify the level of logs to be displayed. | Debug, Information, Warning, Error, Fatal | Information |
| DebugSocket | When this option is true and the LogLevel is Debug, it will logs all the data sended and received by the servers. | false |
| DefaultMaxConnections | Sets a default connection limit if no limit is setted for a specific server. | An integer that is greater than 0 | | 100 |

The Database group contains all the configuration regarding the Database connection.

The database type could be "mysql" or "sqlite". The default type when nothing is specified is SQLite.

If the database type is mysql and the "Port" configuration is not specified, the Server will connect to the default MySQL port (3306).

"Host", "Username", "Password" and "Port" wil lbe used only when using a MySQL database type. When the database type is MySQL, the "Name" configuration rapresents the Database name, in SQLite, it rapresents the file name to be saved (which means it needs the extension).

If you specify :memory: as database name in SQLite, a temporany database will be created on the memory, it will be destroyed when the server will shut down.

The Server group contains the configuration for each specified server.
A server configuration could look like this:

`<Server name="GPSP">
<IP>192.xx.xx.xx</IP>
<Port>8574</Port>
<MaxConnections>2000</MaxConnections>
</Server>`

The name attribute contains the name of the Server.
See [Services](https://github.com/GameProgressive/RetroSpyServer/wiki/Services) for more information regarding the supported services and thir XML name.

| Option name | Description | Excepted value |
| ----------- | ------------- | ------------ |
| IP | Sets the IP the server will bind | A string containing the IP. |
| Port | Sets a new port that will be binded by the server. |
| MaxConnections | This node will set a limit to the max connections aviables. |

**NOTE**: The default limit for connections is 100.

**NOTE2**: There is no current way to disable the Max Connections property, setting the property to a value lesser than 1 would make the server inaccessible.

## Connecting the Game to the Server
There are currently 3 methods to connect a game into the Server.

1. [Patching the game](https://github.com/GameProgressive/RetroSpyServer/wiki/Game-Patching)
2. [Patching the hosts file](https://github.com/GameProgressive/RetroSpyServer/wiki/Hosts-Patching)
3. [Using a DNS Server](https://github.com/GameProgressive/RetroSpyServer/wiki/DNS-Server)

Patching the game give the best performance, and it's the onliest method that could use TLS/Secure connections, but systems that can't load the hacked game won't be able to use it.


Hosts file is the easiest to configure, and it's perfect for Development devices (since you will connect to yourself), but requires that all the devices to patch this file, and dosen't work on consoles. 

DNS Server is the best configuration for device that cannot patch the game (like consoles). It needs that all the devices sets the primary DNS server to the server you're creating.

