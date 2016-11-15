Welcome to the Redis wiki!

#Installation

`wget http://download.redis.io/redis-stable.tar.gz`

`tar xvzf redis-stable.tar.gz`

`cd redis-stable`

`make`

Follow the rest here: http://redis.io/topics/quickstart

#How it works
A NoSQL key-value store. Stores some data inside a key. Can retrieved data by knowing the exact key. 

Example:

SET server:name "fido"  : key is server:name and value is 'fido'

GET server:name   :  retrieve data with keyword

Atomic operation: avoid mis-valued data from multiple user access.

Example:

SET connections 10

INCR connections : adds one to INCR

DEL connections  : delete a given key and associated value, SET-if-not-exists (called SETNX on Redis) 


#Run server

`redis-server`

#Connect

`telnet localhost 6379`