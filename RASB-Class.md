# RASB (Class)

You can create a new instance of the `RASB` class by using the `new` keyword.
```javascript
new RASB(); // where RASB = require("rasb");
```
When creating a new instance of the `RASB` class, you **must** provide an API key.
You can create it like so:
```javascript
new RASB("my api key"); // where RASB = require("rasb");
```

## RASB.isUserBanned(userId) -> Promise\<boolean>

This function returns a `Promise<boolean>`.

This function takes 1 arguments, a `String`.

The function checks if a user's Discord Id is in the RASB blacklist database.

E.G -> `RASB.isUserBanned("user id")`

Example:
```javascript
const rasb = require("rasb");
const RASB = new rasb("api key");

RASB.isUserBanned("1234").then((isBanned) => {
    if (isBanned) {
        console.log("User is banned");
    } else {
        console.log("User not banned");
    }
}).catch((err) => {
    console.error(err);
});
```

## RASB.getBans() -> Promise\<string[]>

This function returns a `Promise<string[]>`. The `string[]` array contains an array of Discord Ids

This function takes 0 arguments.

The function retrieves all bans from the RASB blacklist database.

Example:
```javascript
const rasb = require("rasb");
const RASB = new rasb("api key");

RASB.getBans().then((bans) => {
    console.log("Found " + bans.length + " bans!");
}).catch((err) => {
    console.error(err);
});
```