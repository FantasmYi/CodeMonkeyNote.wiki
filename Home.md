# 1-redis
 ## 内部数据结构
简单动态字符串（sds）
* sds是redis底层所使用的字符串表示，它被用在几乎所有redis模块中，sds可以高效地实现追加和长度计算，且二进制安全
 * 作用：  
             1.实现字符串对象   
             2.在redis程序内部用作char* 的替代品
*  sds实现：
      ```C
        typedef char *sds;                                                                                 
        struct sdshdr {                                                                                   
        int len;     // buf 已占用长度 
        int free;    // buf 剩余可用长度
        char buf[];  // 实际保存字符串数据的地方
       }; 
      ```

             
              


             
         
              