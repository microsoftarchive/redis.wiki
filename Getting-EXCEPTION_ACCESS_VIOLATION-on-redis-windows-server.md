
=== REDIS BUG REPORT START: Cut & paste starting from here ===
Redis version: 4.0.2.3
[2312] 04 Sep 00:06:43.773 # --- EXCEPTION_ACCESS_VIOLATION
[2312] 04 Sep 00:06:43.774 # --- STACK TRACE
redis-server.exe!UnhandledExceptiontHandler(d:\dev\github\redis\src\win32_interop\win32_stacktrace.cpp:185)(0x14002C5C0, 0x14002C5C0, 0x00EEE820, 0x300000044)
KERNELBASE.dll!UnhandledExceptionFilter(d:\dev\github\redis\src\win32_interop\win32_stacktrace.cpp:185)(0x00EEEE40, 0x7FFAD7E833C4, 0x00000000, 0x00000000)
ntdll.dll!memset(d:\dev\github\redis\src\win32_interop\win32_stacktrace.cpp:185)(0x00EEF4B0, 0x00EEEFC0, 0x00EEF4B0, 0x00EEEDE8)
ntdll.dll!_C_specific_handler(d:\dev\github\redis\src\win32_interop\win32_stacktrace.cpp:185)(0x00000000, 0x00EEEDD0, 0x00000000, 0x140000000)
ntdll.dll!_chkstk(d:\dev\github\redis\src\win32_interop\win32_stacktrace.cpp:185)(0x00EEEDD0, 0x00000000, 0x7FFAD7CCBC3C, 0x7FFAD7C20000)
ntdll.dll!RtlWalkFrameChain(d:\dev\github\redis\src\win32_interop\win32_stacktrace.cpp:185)(0x00000000, 0x7FFAD46A7EC6, 0x7FEC3E819133, 0x00000000)
ntdll.dll!KiUserExceptionDispatcher(d:\dev\github\redis\src\win32_interop\win32_stacktrace.cpp:185)(0x0000000F, 0x1400F6970, 0x026BD1D0, 0x004BF680)
redis-server.exe!dictFind(d:\dev\github\redis\src\dict.c:498)(0x7FEC3E819133, 0x00000000, 0x7FEC3EBFB000, 0x1400FEC03)
redis-server.exe!moduleCommand(d:\dev\github\redis\src\module.c:3792)(0x1D5628688B28B10, 0x0000000F, 0x0000000F, 0x1400F6970)
redis-server.exe!call(d:\dev\github\redis\src\server.c:2293)(0x7FEC3EBFB000, 0x00000000, 0x7FEC3EBFB000, 0x1400BC5F0)
redis-server.exe!processCommand(d:\dev\github\redis\src\server.c:2576)(0x00000003, 0x00000000, 0x00000000, 0x00000000)
redis-server.exe!processInputBuffer(d:\dev\github\redis\src\networking.c:1443)(0x00000028, 0x00000000, 0x00000000, 0x00000000)
redis-server.exe!readQueryFromClient(d:\dev\github\redis\src\networking.c:1537)(0x7FEC3E86F1E0, 0x00000001, 0x00000000, 0x7FEC3E80C100)
redis-server.exe!aeMain(d:\dev\github\redis\src\ae.c:499)(0x1D5623074F56024, 0x591A1C32751BE, 0x1401A8D78, 0x7FEC3E8F8000)
redis-server.exe!redis_main(d:\dev\github\redis\src\server.c:4027)(0x005590D0, 0x00000000, 0x00000000, 0x00000002)
redis-server.exe!main(d:\dev\github\redis\src\win32_interop\win32_qfork.cpp:1285)(0x01D6E210, 0x01D6E210, 0x00000002, 0x005590D0)
redis-server.exe!ServiceWorkerThread(d:\dev\github\redis\src\win32_interop\win32_service.cpp:484)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
KERNEL32.DLL!BaseThreadInitThunk(d:\dev\github\redis\src\win32_interop\win32_service.cpp:484)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
ntdll.dll!RtlUserThreadStart(d:\dev\github\redis\src\win32_interop\win32_service.cpp:484)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
ntdll.dll!RtlUserThreadStart(d:\dev\github\redis\src\win32_interop\win32_service.cpp:484)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
[2312] 04 Sep 00:06:44.444 # --- INFO OUTPUT
# Server
redis_version:4.0.2.3
redis_git_sha1:f46d3133
redis_git_dirty:0
redis_build_id:1c447179aa2f56e9
redis_mode:standalone
os:Windows  
arch_bits:64
multiplexing_api:WinSock_IOCP
atomicvar_api:pthread-mutex
process_id:2312
run_id:ee54b9e78ad9dde39c2bd118d24f137a86ca0a39
tcp_port:6379
uptime_in_seconds:36970
uptime_in_days:0
hz:10
lru_clock:7254715
executable:C:\Redis\"c:\redis\redis-server.exe"
config_file:C:\Redis\redis.windows-service.conf

# Clients
connected_clients:7
client_longest_output_list:0
client_biggest_input_buf:0
blocked_clients:0

# Memory
used_memory:818400
used_memory_human:799.22K
used_memory_rss:780408
used_memory_rss_human:762.12K
used_memory_peak:19611568
used_memory_peak_human:18.70M
used_memory_peak_perc:4.17%
used_memory_overhead:786418
used_memory_startup:633848
used_memory_dataset:31982
used_memory_dataset_perc:17.33%
total_system_memory:0
total_system_memory_human:0B
used_memory_lua:37888
used_memory_lua_human:37.00K
maxmemory:0
maxmemory_human:0B
maxmemory_policy:noeviction
mem_fragmentation_ratio:0.95
mem_allocator:jemalloc-3.6.0
active_defrag_running:0
lazyfree_pending_objects:0

# Persistence
loading:0
rdb_changes_since_last_save:0
rdb_bgsave_in_progress:0
rdb_last_save_time:1567522894
rdb_last_bgsave_status:ok
rdb_last_bgsave_time_sec:0
rdb_current_bgsave_time_sec:-1
rdb_last_cow_size:0
aof_enabled:0
aof_rewrite_in_progress:0
aof_rewrite_scheduled:0
aof_last_rewrite_time_sec:-1
aof_current_rewrite_time_sec:-1
aof_last_bgrewrite_status:ok
aof_last_write_status:ok
aof_last_cow_size:0

# Stats
total_connections_received:43
total_commands_processed:147233
instantaneous_ops_per_sec:3
total_net_input_bytes:111164889
total_net_output_bytes:4853667262
instantaneous_input_kbps:0.30
instantaneous_output_kbps:0.14
rejected_connections:0
sync_full:0
sync_partial_ok:0
sync_partial_err:0
expired_keys:0
evicted_keys:0
keyspace_hits:128935
keyspace_misses:4516
pubsub_channels:1
pubsub_patterns:0
latest_fork_usec:18863
migrate_cached_sockets:0
slave_expires_tracked_keys:0
active_defrag_hits:0
active_defrag_misses:0
active_defrag_key_hits:0
active_defrag_key_misses:0

# Replication
role:master
connected_slaves:0
master_replid:ac96040a2c399808b7f1fc990164a35578eb1464
master_replid2:b63266c3a4f9d7396f2d66d4772590fd9db43b93
master_repl_offset:0
second_repl_offset:1
repl_backlog_active:0
repl_backlog_size:1048576
repl_backlog_first_byte_offset:0
repl_backlog_histlen:0

# CPU
used_cpu_sys:109.59
used_cpu_user:104.42
used_cpu_sys_children:0.00
used_cpu_user_children:0.00

# Commandstats
cmdstat_del:calls=315,usec=31180,usec_per_call=98.98
cmdstat_cluster:calls=19,usec=31,usec_per_call=1.63
cmdstat_echo:calls=37,usec=33,usec_per_call=0.89
cmdstat_get:calls=133451,usec=2374611,usec_per_call=17.79
cmdstat_module:calls=1,usec=2022,usec_per_call=2022.00
cmdstat_auth:calls=37,usec=49,usec_per_call=1.32
cmdstat_client:calls=37,usec=51,usec_per_call=1.38
cmdstat_select:calls=224,usec=627,usec_per_call=2.80
cmdstat_info:calls=1960,usec=62274,usec_per_call=31.77
cmdstat_slaveof:calls=4,usec=7424,usec_per_call=1856.00
cmdstat_ping:calls=6639,usec=8241,usec_per_call=1.24
cmdstat_config:calls=44,usec=185073,usec_per_call=4206.20
cmdstat_subscribe:calls=18,usec=83,usec_per_call=4.61
cmdstat_scan:calls=224,usec=56932,usec_per_call=254.16
cmdstat_set:calls=344,usec=9985,usec_per_call=29.03
cmdstat_unsubscribe:calls=3879,usec=18984,usec_per_call=4.89

# Cluster
cluster_enabled:0

# Keyspace
[2312] 04 Sep 00:06:44.445 # 
=== REDIS BUG REPORT END. Make sure to include from START to END. ===
