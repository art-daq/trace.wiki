# Release Notes 30901

Changes to allow TRACE to be used in linux glibc code — syscall with
\_\_NR_gettid instead of SYS_gettid and change TID to TrcId.  
tracemf.h - include trace level in TLOGs with levels higher than DEBUG  
trace_delta.pl (tdelta) is no longer output buffered to allow better
operation with tshow -F
