`apt install lsb-release curl gpg`

`curl -fsSL https://packages.redis.io/gpg | gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg`

`echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/redis.list`

`apt-get update && apt-get install redis redis-server redis-tools`

`for i in {1..1000000}; do echo -e "SET Key$i Value$i\nexpire Key$i 600" >> redis.txt; done`
`cat redis.txt | redis-cli --pipe`