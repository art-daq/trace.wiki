# Release Notes 31505 — Diff from v3_15_04; git log Date: Fri Nov 15 09:11:51 2019 –0600

## Introduction

This release continues to silence warning produced by newer compilers.  
Additionally, the kernel module was tweaked to work with v5 series of
linux  
kernels.

## Reference

-   Previous version’s [[Release Notes 31504\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/TRACE/v3_15_05

## TRACE version:“v3_15_05”

### New features:

-   trace_delta will work with columns that have extra characters at the
    end. A specific example is “trace-cmd report” output which has
    timestamps  
    that looks like “1573846916.517529:”
-   kernel module builds against latest stable kernel (as mentioned
    above).

### Bug fixes and Improvements:

-   none

### Robustness Additions:

-   none

### Operational changes:

-   none
