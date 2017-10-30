## Which remote hosts (machines) to deploy to

* We will use the `lab2-NN.cs.mcgill.ca` machines as the nodes in our network, where `NN` takes on any range of values (you choose when you test or run our code) from 1 to 50.
* We will use `cs-1.cs.mcgill.ca` as our directory node and `cs-2.cs.mcgill.ca` as our destination node for testing the network.  We will use `cs-10.cs.mcgill.ca` as the originator.

## What ports to use for listening TCP

We have 7 group members (in alphabetical order by last name):

1. Camilo Garcia La Rotta - CamiloGarciaLaRotta
2. Dennis Liu - dliuproduction
3. Stuart Mashaal - stumash
4. Spiros Mavroidakos - Dakos-Industries
5. Jastaj Virdee - Jastajvirdee
6. Harley Wiltzer - DestructiveReasoning
7. Edward Zhao - edwardtanzho

so port 5551, 5552, 5553, 5554, 5555, 5556, and 5557, respectively.

This will let us all run different code on the same servers at the same time without interference.

## The McGill firewall

It looks like McGill network computers don't receive any traffic from the outside world if it's not on the standard ports (and  maybe some other conditions, dunno).  So, the Client/Originator must be a computer *inside* the McGill network.  We should stick to one remote host in particular, let's say `cs-10.cs.mcgill.ca`.

## Random Possibly Useful Info

* Useful paper on onion routing: https://www.onion-router.net/Publications/IH-1996.pdf