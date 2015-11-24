
=== REDIS BUG REPORT START: Cut & paste starting from here ===
[14164] 24 Nov 14:33:36.677 # Out Of Memory allocating 16 bytes.
[14164] 24 Nov 14:33:36.677 # --- ABORT
[14164] 24 Nov 14:33:36.677 # --- STACK TRACE
redis-server.exe!LogStackTrace(c:\release\redis\src\win32_interop\win32_stacktrace.cpp:95)(0x00000016, 0x00001C18, 0x00000000, 0x00000001)
redis-server.exe!AbortHandler(c:\release\redis\src\win32_interop\win32_stacktrace.cpp:206)(0x00000016, 0x203C61BB, 0x00000000, 0x77AB8FDA)
redis-server.exe!raise(f:\dd\vctools\crt\crtw32\misc\winsig.c:587)(0x00000001, 0x00000000, 0x00000010, 0x00000018)
redis-server.exe!abort(f:\dd\vctools\crt\crtw32\misc\abort.c:82)(0x00000018, 0x40138880, 0x00000010, 0x0000000E)
redis-server.exe!redisOutOfMemoryHandler(c:\release\redis\src\redis.c:3397)(0xFFF9FF80, 0x40136B68, 0x00001C18, 0x0104F8E0)
redis-server.exe!createSharedObjects(c:\release\redis\src\redis.c:1326)(0xFFF66968, 0x00000002, 0x00297600, 0x00000002)
redis-server.exe!initServer(c:\release\redis\src\redis.c:1732)(0xFFF66968, 0x00297600, 0x00000002, 0x00297600)
redis-server.exe!redis_main(c:\release\redis\src\redis.c:3497)(0x00000000, 0x00297600, 0x565404C0, 0x00000002)
redis-server.exe!main(c:\release\redis\src\win32_interop\win32_qfork.cpp:1349)(0x00000019, 0xFFFFFFFF, 0xFFFFFFFF, 0x00000000)
redis-server.exe!ServiceWorkerThread(c:\release\redis\src\win32_interop\win32_service.cpp:485)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
kernel32.dll!BaseThreadInitThunk(c:\release\redis\src\win32_interop\win32_service.cpp:485)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
ntdll.dll!RtlUserThreadStart(c:\release\redis\src\win32_interop\win32_service.cpp:485)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
ntdll.dll!RtlUserThreadStart(c:\release\redis\src\win32_interop\win32_service.cpp:485)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
[14164] 24 Nov 14:33:36.689 # 
=== REDIS BUG REPORT END. Make sure to include from START to END. ===