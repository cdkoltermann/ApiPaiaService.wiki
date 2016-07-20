# Welcome to the ApiPaiaService (fork) wiki!

Working on this fork, cdkoltermann adds favorites list functionality to PaiaService:
* favoring and unfavoring,
* viewing a list of favorites / viewing all lists a patron has generated,
* deleting previously generated lists,
* getting a backup copy of all patrons' lists.

Favorites lists are stored in a [Redis](http://redis.io/) database.
To communicate with the Redis server, we use [Jedis](https://github.com/xetorthio/jedis) as a Redis Java client.

In the database (a kind of key-value store), the values to which the keys (containing patron IDs) are mapped are hashes: the fields are strings (containing the names of the favorites lists) and the values are JSON structures (containing the actual favorites represented by their IDs).

The backup copy is provided as CSV in the body of an http response.