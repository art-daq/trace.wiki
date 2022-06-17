# The %install and %files sections of TRACE.spec

\* This is not the complete TRACE.spec used to build the rpm. Only the
commands regarding man pages are here. View full TRACE.spec in
trunk/rpm/TRACE.spec.

    %install
    mkdir -p      $RPM_BUILD_ROOT/%{_mandir}/man1
    mkdir -p      $RPM_BUILD_ROOT/%{_mandir}/man1p

    chmod -R 755  $RPM_BUILD_ROOT/%{_mandir}/man*
    chmod -R 755  ~/rpmbuild/BUILD/%{name}-%{version}/doc/t*

    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tlvls.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tlvls.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tlvlM.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlM.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tlvlMg.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlMg.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tmode.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tmode.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/trace_cntl.1 $RPM_BUILD_ROOT/%{_mandir}/man1/trace_cntl.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tenv.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tenv.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tdelta.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tdelta.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tfreeze.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tfreeze.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tinfo.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tinfo.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/treset.1 $RPM_BUILD_ROOT/%{_mandir}/man1/treset.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tshow.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tshow.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tonM.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tonM.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/toffM.1 $RPM_BUILD_ROOT/%{_mandir}/man1/toffM.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tlvlsSave.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlsSave.1
    cp            ~/rpmbuild/BUILD/%{name}-%{version}/doc/tlvlsRestore.1 $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlsRestore.1

    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tonM.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/toffM.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlsSave.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlsRestore.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tdelta.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tfreeze.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tinfo.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/treset.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tshow.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tenv.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/trace_cntl.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tmode.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlMg.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlM.1
    gzip          $RPM_BUILD_ROOT/%{_mandir}/man1/tlvls.1

    chmod 644     $RPM_BUILD_ROOT/%{_mandir}/man1/t*.1.gz

    ln -s          /usr/share/man/man1/tonM.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tonMg.1.gz
    ln -s          /usr/share/man/man1/tonM.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tonS.1.gz
    ln -s          /usr/share/man/man1/tonM.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tonT.1.gz
    ln -s          /usr/share/man/man1/tonM.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tonSg.1.gz
    ln -s          /usr/share/man/man1/tonM.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tonTg.1.gz
    ln -s          /usr/share/man/man1/tmode.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tmodeM.1.gz
    ln -s          /usr/share/man/man1/tmode.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tmodeS.1.gz
    ln -s          /usr/share/man/man1/trace_cntl.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tcntl.1.gz
    ln -s          /usr/share/man/man1/tlvls.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/ttids.1.gz
    ln -s          /usr/share/man/man1/tlvlM.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlS.1.gz
    ln -s          /usr/share/man/man1/tlvlM.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlT.1.gz
    ln -s          /usr/share/man/man1/tlvlMg.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlSg.1.gz
    ln -s          /usr/share/man/man1/tlvlMg.1.gz $RPM_BUILD_ROOT/%{_mandir}/man1/tlvlTg.1.gz


    %files
    /%{_mandir}/man*/t*.*.gz
