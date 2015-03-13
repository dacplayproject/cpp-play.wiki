1. Reading the guide of writing a new game rule script, and then writing a new script like
http://www.dacsunlimited.com/games/dice_rule.js

And get the url value of this rule: "http://www.dacsunlimited.com/games/dice_rule.js"

2. Generate the SHA1 hash of the script:
* On Ubuntu: 
`sha1sum dice_rule.js`, e.g. the hash value is "998af74b20ac1cdaa09feaf88dc2f501004e6491"
* On OSX:
`/usr/bin/openssl sha1 dice_rule.js`

3. Create a new rule on the blockchain, using the wallet_create_rule command to generate transaction and broadcast it.

4. When others scan the create new rule operation, they will download the script from url automatically and verify the hash.

5. Using the rule name or rule id to create the game.

6. Waiting for delegate to vote for the script hash.