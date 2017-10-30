*NOTE: all these scripts fail silently because I have designed them to be quiet and non-interactive for ease of use and speed of use.  You should make sure they work for you the first time you use them, i.e. by using a small argument for `maxNodes` and manually logging into those servers to make sure it all worked*

*NOTE: you must run `loopclone.sh` once before you can start using the `deploy` scripts*

*NOTE: you must run the relevant `shutdown` script before you can rerun the desired `deploy` script*

## `directory/deploy_directory.sh`
As the name implies, this script deploys the `directory.py` file to the server specified [in the Dev-Tips wiki page](/CamiloGarciaLaRotta/Cebolla/wiki/Dev-Tips#which-remote-hosts-machines-to-deploy-to) to listen on the port specified by the `port` argument and runs it.  Please use port numbers as described [in the Dev-Tips wiki page](/CamiloGarciaLaRotta/Cebolla/wiki/Dev-Tips#what-ports-to-use-for-listening-tcp).  The behaviour of this script is specified by its helpstring (which you will see if you fail to pass it args correctly):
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
 4. run directory.py on the specified port to start up the directory node server
```

## `directory/shutdown_directory.sh`
As the name implies, this script will kill the `directory.py` process running on the server specified [in the Dev-Tips wiki page](/CamiloGarciaLaRotta/Cebolla/wiki/Dev-Tips#which-remote-hosts-machines-to-deploy-to) and listening on the port specified by the `port` argument.  Its behaviour is specified by its helpstring (which you will see if you fail to pass it args correctly):

```
shutdown_directory.sh usage:

shutdown_directory.sh -u <user> -p <port>
 @param  user         the username to be used to login to the remote host
 @param  port         the port on which the running directory node is listening

What it does:
login to cs-1.cs.mcgill.ca and kill the directory.py running on the port specified
```
## `onion_router/deploy_onion_routers.sh`
As the name implies, this script deploys the `onion_router.py` file to the servers specified [in the Dev-Tips wiki page](/CamiloGarciaLaRotta/Cebolla/wiki/Dev-Tips#which-remote-hosts-machines-to-deploy-to) and the `maxNodes` argument and runs it on each of those servers to listen on the port specified by the `port` argument.  Please use port numbers as described [in the Dev-Tips wiki page](/CamiloGarciaLaRotta/Cebolla/wiki/Dev-Tips#what-ports-to-use-for-listening-tcp).  The behaviour of this script is specified by its helpstring (which you will see if you fail to pass it args correctly):
```
deploy_onion_routers.sh usage:

deploy_onion_routers.sh -u <user> -d <dirCebolla> [-b <branch>] -p <port>
 @param  user         the username to be used to login to the remote host
 @param  maxNodes     the number of onion router nodes to set up. 1 <= maxNodes <= 50
 @param  dirCebolla   the path to the dirCebolla directory
 @option branch       if given, the github branch version to use, else use local version
 @param  port         the port number for the onion router node to listen on. 5551 <= port <= 5557

What it does:
for i in [1 ... maxNodes]
 1. login to a mcgill machine (specifically lab2-i.cs.mcgill.ca)
 2. cd to Cebolla directory
 3. if branchname arg, checkout and pull branch. else, scp local copy
 4. run onion_router.py on the specified port to start up the onion_router node server
endfor

*note that ^C will go to the next iteration of the loop
```

## `onion_router/shutdown_onion_routers.sh`
As the name implies, this script will kill the `onion_router.py` process running on the servers specified [in the Dev-Tips wiki page](/CamiloGarciaLaRotta/Cebolla/wiki/Dev-Tips#which-remote-hosts-machines-to-deploy-to) and the `maxNodes` argument on the port specified by the `port` argument.  Please use port numbers as described [in the Dev-Tips wiki page](/CamiloGarciaLaRotta/Cebolla/wiki/Dev-Tips#what-ports-to-use-for-listening-tcp).  The behaviour of this script is specified by its helpstring (which you will see if you fail to pass it args correctly):

```
shutdown_onion_routers.sh usage:

shutdown_onion_routers.sh -u <user> -d <dirCebolla> [-b <branch>] -p <port>
 @param  user         the username to be used to login to the remote host
 @param  maxNodes     the number of onion router nodes to set up. 1 <= maxNodes <= 50
 @param  port         the port number for the onion router node to listen on

What it does:
for i in [1 ... maxNodes]
 1. login to a mcgill machine (specifically lab2-i.cs.mcgill.ca)
 2. find and kill the running onion_router.py on the specified port
endfor

*note that ^C will go to the next iteration of the loop
```

## `scripts/loopclone.sh`
This script will login to all the onion router servers as specified by the [Dev-Tips wiki page](/CamiloGarciaLaRotta/Cebolla/wiki/Dev-Tips#which-remote-hosts-machines-to-deploy-to) and the `maxNodes` argument and will clone the Cebolla repo to the directory specified by the `dirCebolla` argument.  The behaviour of this script is specified by its helpstring (which you will see if you fail to pass it args correctly):

```
loopclone.sh usage:

loopclone.sh -u <user> -m <maxNodes> -d <dirCebolla>
 @param user         the username to be used to login to the remote host
 @param maxNodes     the number of onion routing nodes in the network
 @param dirCebolla   the path to the dirCebolla directory

What it does:
for i in [1 ... maxNodes]
 1. login to a mcgill machine (specifically lab2-i.cs.mcgill.ca)
 2. git clone Cebolla to dirCebolla
endfor

Inside the loop, the SIGINT signal (^C) goes to next iteration of loop
```