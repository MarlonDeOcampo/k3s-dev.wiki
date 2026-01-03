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
-- Single-column index for date-only queries
CREATE INDEX partman_test_create_at
ON public.partman_test (created_at);

-- Single-column index for payload-only queries
CREATE INDEX partman_test_payload
ON public.partman_test (payload);
```
