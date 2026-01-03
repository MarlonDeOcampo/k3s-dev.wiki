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

```
 sudo apt install -y socat
```

```
psql -h localhost -U postgres -d postgres -c "SELECT 1"
```

```
#!/bin/bash

PGHOST="localhost"
PGPORT="5432"
PGUSER="postgres"
PGDB="postgres"
LAG_THRESHOLD=600  # seconds

result=$(psql -h "$PGHOST" -p "$PGPORT" -U "$PGUSER" -d "$PGDB" -t -A -c "
  SELECT CASE
    WHEN pg_is_in_recovery() IS TRUE
         AND pg_last_xact_replay_timestamp() IS NOT NULL
         AND EXTRACT(EPOCH FROM (now() - pg_last_xact_replay_timestamp())) < $LAG_THRESHOLD
    THEN '200'
    ELSE '503'
  END;
")

if [[ "$result" == "200" ]]; then
  echo -e "HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nOK"
else
  echo -e "HTTP/1.1 503 Service Unavailable\r\nContent-Length: 11\r\n\r\nUnhealthy"
fi
```