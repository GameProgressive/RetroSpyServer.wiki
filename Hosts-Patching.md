The host file allows to redirect a domain to a IP.

This is often used on development machines or by people who don't want an entire DNS server that look up all the domains they open.

By using this method, you will require to patch all subdomains, which could be boring if you're running more than one game.

Also, the hosts file is not available for all systems (e.g. in Android you need root privileges).

Open the hosts file located in %SYSTEMROOT%\System32\drivers\etc\hosts on Windows and usually under /etc/hosts on Unix-based systems.

**NOTE:** You must have elevated permissions to edit the file.

Add the following content inside:

`
gpcm.gamespy.com <Your IP>
`
`
gpsp.gamespy.com <Your IP>
`
`
...
`

**NOTE:** The page is updating.