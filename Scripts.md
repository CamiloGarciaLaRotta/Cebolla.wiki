### `directory/deploy_directory.sh`
As the name implies, this script deploys the `directory.py` file to the server specified in [the Dev-Tips wiki page](/CamiloGarciaLaRotta/Cebolla/wiki/Dev-Tips).  The behaviour of this script is specified by its helpstring:
```
deploy_directory.sh usage:

deploy_directory -u <user> -d <dirCebolla> [-b <branch>] -p <port>
 @param  user         the username to be used to login to the remote host
 @param  dirCebolla   the path to the dirCebolla directory
 @option branch       if given, the github branch version to use, else use local version
 @param  port         the port number for the directory node to listen on

What it does:
 1. login to a mcgill machine (specifically cs-1.cs.mcgill.ca)
 2. cd to Cebolla directory
 3. if branchname arg, checkout and pull branch. else, scp local copy
 4. run directory.py to start up the directory node server
```

### `directory/shutdown_directory.sh`

### `onion_router/deploy_onion_routers.sh`

### `onion_router/shutdown_onion_routers.sh`

### `scripts/loopclone.sh`