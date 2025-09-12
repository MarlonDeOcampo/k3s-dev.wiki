sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt update

sudo apt install postgresql-17-partman
sudo apt install postgresql-17-partman-bgw

```
#!/bin/bash
# Inserts 1000 rows into partman_test every 30 seconds, using local time
set -e

for i in $(seq 1 1000); do
    # Payload
    PAYLOAD="row_$i_$(date +%s)"

    # Timestamp: current local time
    TS=$(date +"%Y-%m-%d %H:%M:%S")

    # Insert row
    psql -U postgres -d wager_db -c "INSERT INTO public.partman_test (created_at, payload) VALUES ('$TS', '$PAYLOAD');"

    echo "Inserted $i / 1000: $TS"

    # Sleep 30 seconds
    sleep 30
done
```
