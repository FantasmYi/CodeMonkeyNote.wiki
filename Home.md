# 1-redis
 ## 内部数据结构
简单动态字符串（sds）
* sds是redis底层所使用的字符串表示，它被用在几乎所有redis模块中，sds可以高效地实现追加和长度计算，且二进制安全  
  在redis中，aof缓存，返回给客户端的回复等内容都是由sds类型保存的  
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
* sds的追加操作  
  首先set命令创建并保存hello world到一个sdshdr中 如下  
   ```C
  struct sdshdr {  
      len = 11;  
      free = 0;  
      buf = "hello world\0";  \\buf的实际长度为len+1 (\0算一个)
   }
  ```
  追加一个字符串 again  
  ```C  
  struct sdshdr {
       len = 18;
       free = 18;
       buf = "hello world again!\0 "; // 空白的地方为预分配空间，共 18 + 18 + 1 个字节
    }
  ``` 
    注：如果新字符串总长度小于1MB，为字符串分配2倍于所需长度的空间，否则分配所需长度+1MB的空间  
    目的是将来再次对同一个sdshdr进行追加操作，只要追加内容的长度不超过free的值，就不需要对buf进行内存重分配。        

双端链表  
  应用场景：  
    1.实现列表类型  
    2.事务模块使用双端链表来按顺序保存输入的命令  
    3.服务器模块使用双端链表来保存多个客户端  
    4.订阅/发送模块使用双端链表来保存订阅模式的多个客户端  
  实现：  
    由listNode（双端链表的节点）和list（双端链表的本身）两个数据结构构成
             
         
              