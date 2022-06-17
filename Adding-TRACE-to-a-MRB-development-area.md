# Adding TRACE to a MRB development area

TRACE v3_06_00+ is compatible with MRB, however there is a bug in MRB
that makes this a bit more intensive than a normal MRB checkout:

    cd $MRB_SOURCE
    mrb svnCheckout svn+ssh://p-trace@cdcvs.fnal.gov/cvs/projects/trace-svn/trunk
    mv trunk TRACE
    sed -i 's/trunk/TRACE/g' CMakeLists.txt 
