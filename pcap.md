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

# 其他常用方法
## pcap_lib_version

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
     * 在某些UNIXes系统中, 如果从共享库中导入数据到程序中, 数据会被绑定到程序的二进制文件中,
     * 如果程序连接时的字符串和运行时的字符串不一致, 会发生很多无法描述的事情(警告, 该字符串
     * 为程序连接时库的版本, 或者更加其他的事情, 例如该字符串为库中的字符串但被截断) 
     *
     * On Windows, the string is constructed at run time.
     */
    PCAP_API const char *pcap_lib_version(void);

其在MacOS上的运行结果为：

    #> libpcap version 1.9.0-PRE-GIT

# 常用类型
## pcap_t

    /* pcap结构体的定义在pcap-int.h文件中, 有144行 */
    typedef struct pcap pcap_t;