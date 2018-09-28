'pcap_lookupdev' is deprecated: use 'pcap_findalldevs' and use the first device

    PCAP_API int	pcap_findalldevs(pcap_if_t **, char *);
    PCAP_API void	pcap_freealldevs(pcap_if_t *);

示例代码：//获取网络接口
    
    /* #include <pcap.h> */
    pcap_if_t *a, *p;
    pcap_findalldevs(&a, NULL);
    p = a;
    while (p != NULL) {
        std::cout << p->name << std::endl;
        p = p->next;
    }
    pcap_freealldevs(a);

代码分析
pcap_if_t类型分析： "typedef pcap_if pcap_if_t;"

    /*
     * Item in a list of interfaces.
     */
    struct pcap_if {
        struct pcap_if *next;
        char *name;	/* name to hand to "pcap_open_live()" */
        char *description;	/* textual description of interface, or NULL */
        struct pcap_addr *addresses;
        bpf_u_int32 flags;	/* PCAP_IF_ interface flags */
    };


***

其他常用方法

    /*
     * We return a pointer to the version string, rather than exporting the
     * version string directly.
     *
     * On at least some UNIXes, if you import data from a shared library into
     * an program, the data is bound into the program binary, so if the string
     * in the version of the library with which the program was linked isn't
     * the same as the string in the version of the library with which the
     * program is being run, various undesirable things may happen (warnings,
     * the string being the one from the version of the library with which the
     * program was linked, or even weirder things, such as the string being the
     * one from the library but being truncated).
     *
     * On Windows, the string is constructed at run time.
     */
    PCAP_API const char *pcap_lib_version(void);