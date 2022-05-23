h1. Release Notes 31704

h1. Release Notes v3_17_04  -- Diff from v3_17_03;  git log Date: Thu May 12 07:59:49 2022 -0500

h2. Introduction

Check time before count in trace_limit_do_print to avoid spurious RATE LIMIT.
Updated cetmodules version to v3_08_00.
Update CMakeLists.txt (cetmodules environment) to produce better/modern TRACEConfig.cmake file.
Add LICENSE file.

h2. Reference

* Previous version's [[Release Notes 31701|release notes]]
* Downloads: http://scisoft.fnal.gov/scisoft/packages/TRACE/v3_17_04

h2. TRACE version:"v3_17_04" 

h3. New features:

* None.

h3. Bug fixes and Improvements:

* Build environment fix - UPS and spack cmake -- via produced TRACEConfig.cmake file.

h3. Robustness Additions:

* Avoid spurious RATE LIMIT.