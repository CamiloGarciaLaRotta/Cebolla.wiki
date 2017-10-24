News
=====
The forward onion protocol was simulated today, and it looks like it works! You can try it by pulling the `crypto` branch and running `$ python stealth/test.py`. You will see the initial onion packet and the how its layers are peeled off until the final plaintext message is obtained. This simulation does not include any networking however, it is merely a proof of concept to demonstrate that the encryption-layering in the forward onion is working properly.

---

Dependencies
============
Some systems may not have some python modules that are being used to implement cryptography installed (thankfully it looks like the Trottier machines do). Here's a list of dependencies:
* [PyCrypto](https://pypi.python.org/pypi/pycrypto)
    - Used to implement AES and to generate random numbers
    - Install by `# pip install pycrypto`
    - Alternatively, some linux distros have packages for it:
        - Gentoo: `# emerge dev-python/pycrypto`
        - Debian-based: `# apt-get install python-crypto`
        - Arch Linux: `# pacman -S python-crypto` or with [this PKGBUILD](https://aur-dev.archlinux.org/packages/python-pycrypto/) from the AUR

---

The rest of this wiki section will outline how the encryption functions work. It will be organized in a top-down manner, where the sections closer to the top of the page describe more abstract implements.

Onioning
========
The implementation of the onion creation and management routines may be found in `stealth/onion.py`.

Originator
----------
The `Originator` class has one member variable, `path`, which is retrieved from communication with the directory node. It is an array of address-symmetric key 2-tuples. 
Currently, its interface looks like:

### create_onion(self, msg, dst)
* `msg`: The plaintext message that the originator wants to send
* `dst`: The address of the intended receiver of the message
* returns a `JSONMessage` object destined for the first node in the path with the encryption-layered message.  

The `create_onion()` function applies layered encryption with the symmetric keys of the nodes in the message's path. 

OnionNode
---------
The `OnionNode` will be used for each circuit that a particular onion node is involved in, to peel off layers of encryption. Its only member value is a `key` string, representing the `OnionNode`'s corresponding symmetric key. Its interface is shown below:

### set_key(self, key)
* `key`: A symmetric key string

This function sets the symmetric key of an `OnionNode`.

### peel_layer(self, cipher)
* `cipher`: Ciphertext string that is sent to an onion node
* returns a dictionary representing the decrypted data. This data was a previously-encrypted `JSONMessage`, so it has the address of the next node in the path and the encrypted data to send to it.

The `peel_layer()` function removes a layer of encryption and provides the `OnionNode` with enough information to send the message over to the next `OnionNode` in the path.

Encrypting
==========
The implementation of encryption abstractions, specifically for automating AES encryption, may be found in `stealth/stealth.py`. Its interface is shown below.

### get_random_key(nbytes)
* `nbytes`: An integer containing the length of the key to be returned
* returns a random symmetric key of length `nbytes`

AESProdigy
-----------
The `AESProdigy` class is used to abstract the process of AES encryption. It has one member variable, `key`, that associates a symmetric key to the encryption and decryption processes. Its interface is shown below.

### __init__(self, key)
* `key`: The symmetric key to be used for encryption and/or decryption

### encrypt(self, message)
* `message`: Plaintext string to be encrypted
* returns a base64-encoded ciphertext of `message`, encrypted with `self.key`

### decrypt(self, cipher)
* `cipher`: Ciphertext string to be decrypted
* returns the decrypted ciphertext, which was decrypted with `self.key`