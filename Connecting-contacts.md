# Dictionary

* party - application
* user of party - the person that is using the application
* contact request = authentication token + contact's ID-code
* authentication token = signed ip-address of the party sending the token, encrypted with the public key of the other party

# Establishing a new contact

1. Fist party's user enters ID-code of second party
1. Fist party generates a contact request and sends it to the network
1. Second party receives request
1. Second party's user has to manually accept the request
1. A secure connection will be established as described in the next section starting from step 3.

# Creating a secure connection between contacts

1. If a secure connection has not yet been established by the parties then first party sends a contact request for the second party to the network
1. Second party receives the contact request
1. Second party establishes a TCP connection with the first party
1. Second party confirms its identity by sending a authentication token
1. First party confirms its identity by replying with a authentication token
1. Second party generates a symmetric key, encrypts it with the first party's public key sends it to the first party
1. A secure connection is established.
