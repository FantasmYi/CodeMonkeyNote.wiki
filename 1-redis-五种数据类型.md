# 五大数据类型    
   ## 字符串      
 redis中使用最为广泛的数据类型，是除了set、get等命令的操作对象之外，数据库中所有的键，以及执行命令时提供给redis的参数，都是用这种类型保存的。    
 * 字符串编码：    
   ![](https://github.com/FantasmYi/CodeMonkeyNote/blob/master/StringEncoding.png)    
    由图：字符串类型使用两种编码类型   
          1. REDIS_ENCODING_INT 使用 long 类型来保存 long 类型值    
          2. REDIS_ENCODING_RAW 则使用 sdshdr 结构来保存 sds （也即是 char* )、long long 、double 和 long double 类型值     
    注：新创建的字符串默认使用REDIS_ENCODING_RAW，在将字符串作为键或值保存到数据库是会尝试转换成REDIS_ENCODING_INT编码。   

   ## 哈希表   
   