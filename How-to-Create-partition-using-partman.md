## Create Table

```
CREATE TABLE public.partman_test (
    id serial NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now(),
    payload text,
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);
```

## Create Partition

```
SELECT partman.create_parent(
    p_parent_table => 'public.partman_test',
    p_control      => 'created_at',
    p_interval     => '300 seconds',
    p_premake      => 2
);
```

## Enable infinite_time_partitions for time based partition

```
UPDATE partman.part_config
SET infinite_time_partitions = true
WHERE parent_table = 'public.partman_test';
```

## How to create index

Check config first and copy the template_table value

```
SELECT * FROM partman.part_config;
```

Execute to create index. 'partman.template_public_partman_test' is the value under the template_table
This will add index only on the future partitions not on the existing ones
```
CREATE INDEX ON partman.template_public_partman_test (created_at);
```

or

```
CREATE INDEX partman_test_created_payload_idx
ON partman.template_public_partman_test (created_at, payload);
```

Add index to all existing or previous partitions

```
SELECT inhrelid::regclass AS child
FROM pg_inherits
WHERE inhparent = 'public.partman_test'::regclass;
```

then do 

```
DO $$
DECLARE
    r record;
BEGIN
    FOR r IN
        SELECT inhrelid::regclass AS child
        FROM pg_inherits
        WHERE inhparent = 'public.partman_test'::regclass
    LOOP
        EXECUTE format('CREATE INDEX ON %s (created_at);', r.child);
    END LOOP;
END$$;
```