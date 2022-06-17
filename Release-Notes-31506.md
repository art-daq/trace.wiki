# Release Notes 31506 — Diff from v3_15_05; git log Date: Tue Feb 25 21:01:59 2020 –0600

## Introduction

This release primarily addresses the issue where a TLOG which ends up
doing  
a recursive TLOG would cause a program crash.

## Reference

-   Previous version’s [[Release Notes 31505\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/TRACE/v3_15_06

## TRACE version:“v3_15_06”

### New features:

-   TRACE_NAMLVLSET can now contain just the slow path mask (per name).
    Additionally, it will not  
    be overridden by TRACE_LVLS.

### Bug fixes and Improvements:

-   fix the make srpm target (version issue)

### Robustness Additions:

-   none

### Operational changes:

-   none
