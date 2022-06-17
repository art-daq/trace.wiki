# Example product deps block

    #
    product          version        optional
    otsdaq           v1_00_01       
    TRACE            v3_09_01
    cetbuildtools    v4_18_02        -       only_for_build
    end_product_list

    # e6  - with gcc 4.9.1 and -std=c++1y
    # s6  - with art v1_12_05
    # s7  - with art v1_13_01
    # -nq- here means there is no qualifier
    # a "-" here means the dependent product is not required by the parent and will not be setup
    qualifier        otsdaq         TRACE    notes
    e7:s15:prof      e7:s15:prof    e7:prof  -std=c++1y
    e7:s15:debug     e7:s15:debug   e7:debug -std=c++1y
    end_qualifier_list
