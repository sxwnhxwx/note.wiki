1. 遍历字符串

   1.

   ```
       var str = "Hello world!"
       for i := 0; i < len(str); i++ {
           fmt.Printf("str[%d]=%c\n", i, str[i])
       }
   ```

   2.

   ```
       var str = "abc北京"
       for i, ch := range str {
           fmt.Printf("str[%d]=%c\n", i, ch)
       }
   ```

   3.

   ```
       var str = "abc北京"
       str2 := []rune(str)
       for i := 0; i < len(str2); i++ {
           fmt.Printf("str[%d]=%c\n", i, str2[i])
       }
   ```

2. 数字翻转

   取模处理

   

