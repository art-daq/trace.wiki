# Release Notes v3_11_00

-   Slow path has limiting — each TRACE/TLOG has 3 TLS variables for:
    state, period start, and count.  
    This also with global count, enabled/on span(ms), disabled/off
    span(ms).
-   Add sub-field info in **tinfo** output. (With bug. See below)

Bugs:  
tinfo incorrect disbles Slow mode labled as Mem mode.
