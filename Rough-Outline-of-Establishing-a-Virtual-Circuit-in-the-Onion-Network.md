## UPDATE
this page is out of date.  the originator does not send his own public key to anyone.  this article will be fixed.


***** Please note that all json formats are merely rough sketches and are not intended to be exact protocol definitions *****

Before being able to establish a virtual circuit through the Onion Network, the originator must retrieve a *path* from the directory node.  A path is an ordered list of (domain-name, public-key) tuples, where each tuple corresponds to a node in the path.

## Retrieving a Path from the Directory Node
To get a path from the directory node, the originator sends the directory node a message along the lines of:
```json
{
  "type": "path_request",
  "pubkey" : "<originator pubkey>"
}
```
The directory node then constructs a path.  It already has a complete list of the (domain-name, public-key) tuples of all the nodes on the network, so it merely has to choose *k* of them without replacement (where k is the path length).  After constructing the path, it encodes the path as a list in json and responds to the originator with a message along the lines of:
```json
{
  "type": "path_response",
  "pubkey_encrypted_path": "<path encrypted with originator pubkey>"
}
```
After decryption by the originator, the path should be some json similar to the following (for easy parsing into a python list):
```json
[
  {
    "domain_name": "<the domain name>",
    "pubkey": "<the pubkey>"
  },
  ...
]
```

Now that the originator has a path through the onion network, it must establish the virtual circuit along that path.

## Establishing a Virtual Circuit Along a Given Path
'Establishing a virtual circuit along a path' is really just securely doing the following:

1. Make TCP connections between all adjacent nodes in the path
2. All nodes in the path share symmetric keys with originator

Here's how it's done.  First, the originator sends its public key to the first node in the path (node1) so that node1 can respond with a symmetric key.  However, the originator can't send its bare public key, because maybe some nodes would start making associations between public keys and originators.  So, the originator encrypts its own public key with node1's public key, and then sends *that* to node1.  The message will be something like:
```json
{
  "type": "symmetric_key_request",
  "encrypted_public_key": "<originator pubkey encrypted with node1 pubkey>"
}
```
Now, node1 decrypts to get the originator's public key.  Then it generates a symmetric key and encrypts with the originator's public key and sends to the originator.  Something like:
```json
{
  "type": "symmetric_key_response",
  "encrypted_symmetric_key": "<node1 symmetric key encrypted with originator pubkey>"
}
```
Now, the originator has established a tcp connection, with an associated symmetric key, with node1.  The next step is to establish a similar connection with node2, but **through** the node1 connection.

It does this with an onion data structure. Fuckin right.

First, the originator creates a symmetric key request for node2, exactly like it did for node1.  But, instead of sending it directly to node2, it creates a single-layer onion for node1 to forward to node2 on its behalf.  It sends to node1 something like:
```json
{
  "type": "onion",
  "data": "<the message for node2, symmetric-key-encrypted>"
}
```
Node1 decrypts, and sees something like:
```json
{
  "sendto": "node2 domain name"
  "data": {
    "type": "symmetric_key_request",
    "encrypted_public_key": "<originator pubkey encrypted with node2 pubkey>"
  }
```
Node1 sends the `data` to node2. Node2 responds to node1 with a `symmetric_key_response`.  Node1 symkey-encrypts and sends to the originator.  The originator peels off node1's symkey encryption, then node2's pubkey-encryption to reveal its new shared symkey with node2.

Then, this process repeats with one more layer for node3, at which point the virtual circuit is established.