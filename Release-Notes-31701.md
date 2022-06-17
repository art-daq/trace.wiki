# Release Notes v3_17_01 — Diff from v3_17_00; git log Date: Fri Jan 29 23:27:01 2021 –0600

## Introduction

Fix TRACE_LVLM bug in multi-threaded application.  
Adjust \_\_GLIB_PREREQ preprocessor processing and add runtime
trace_no_pid_check variable to  
help assure no getpid() calls for memory traces.  
Add “bool fmt” variants to 3 param TLOG\*(…) macros to allow lvl and fmt
in any order

## Reference

-   Previous version’s [[Release Notes 31700\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/TRACE/v3_17_01

## TRACE version:“v3_17_01”

### New features:

-   Allow lvl and fmt in any order.

### Bug fixes and Improvements:

-   TRACE_LVLM bug in multi-threaded application.

### Robustness Additions:

-   none
