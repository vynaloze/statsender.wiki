# System

## cpu 

Collects: 
- average cpu usage (in percent)

Default cron: every 5 minutes

## virtual_memory

Collects: 
- total memory (in bytes)
- available memory (in bytes)

Default cron: every 5 minutes

## swap_memory

Collects: 
- total swap memory (in bytes)
- available swap memory (in bytes)

Default cron: every 5 minutes

## disk

Collects: 
- total disk space (sum of all partitions) (in bytes)
- available disk space (sum of all partitions) (in bytes)
- reads count (sum of all partitions)
- writes count (sum of all partitions)
- bytes read (sum of all partitions)
- bytes written (sum of all partitions)

Default cron: every 5 minutes

## network

Collects: 
- total received bytes (IN)
- total sent bytes (OUT)

Default cron: every 5 minutes

## load

Supported only in linux.

Collects: 
- 1 minute load
- 5 minutes load
- 15 minutes load

Default cron: every 5 minutes