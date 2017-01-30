# Welcome to the ApiPaiaService (fork) wiki!

Working on this fork, cdkoltermann adds favorites list functionality to PaiaService.

Favorites lists are stored in a [Redis](http://redis.io/) database.
To communicate with the Redis server, we use [Jedis](https://github.com/xetorthio/jedis) as a Redis Java client.