# Tweak the tar file

Here’s an example (which assumes your still in the build root):

    tarfile=`/bin/ls TRACE-3.*.tar.bz2`
    mkdir tmp
    cd tmp
    tar xf ../$tarfile

Now do the tweaking. I.e.: vi TRACE/v3\_\*/ups/TRACE.table

    mv ../$tarfile{,.bak}
    tar cjf ../$tarfile TRACE
    cd ..
    rm -fr tmp
