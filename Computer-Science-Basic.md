# 命名
[Snake case](https://en.wikipedia.org/wiki/Snake_case)

[Camel Case](https://en.wikipedia.org/wiki/CamelCase)

[Naming convention (programming)](https://en.wikipedia.org/wiki/Naming_convention_(programming))

## 處理資料

### MetaData

[MetaData](https://zh.wikipedia.org/wiki/元数据)

1.描述資料的資料（data about data），主要是描述資料屬性（property）的資訊，用來支持如指示儲存位置、歷史資料、資源尋找、文件記錄等功能。

2.Log是其中一種MetaData

[MySQL 欄位格式 CHAR 與 VARCHAR 的差異](https://blog.longwin.com.tw/2011/12/mysql-char-varchar-diff-2011/)

### Digital Computer Programming
[ digital computer programming](https://en.wikipedia.org/wiki/Bitwise_operation)

### 肉眼看不見的分隔符號

/u0001

\x01

處理資料時會用到肉眼看不見系列分格符號，例如使用Hive處理資料時，雖然看不見，但是可以利用這些符號去切欄位。

寫程式宣告-*- coding: utf-8 -*-會無法使用/u0001(要處理中文字所以要用utf-8)，可以改用\x01

# 設定PATH
`export PATH=/Library/Java/JavaVirtualMachines/jdk1.8.0_05.jdk/Contents/Home/bin:$PATH `
設定PATH，PATH是告訴OS要到哪裡找到java, javac

`export CLASSPATH=.:/Users/karen/Documents/馬丁的全部資料夾/程式教學文件/Java/javaExam/hello:$CLASSPATH `
設定CLASSPATH，CLASSPATH是告訴JVM要到哪裡找到class檔案，我們設定PATH的時候，如果內容有空白，會造成問題，所以要加雙引號

# touch用法
touch檔案後再打開
範例：`touch ~/.bash_profile; open ~/.bash_profile `直接touch檔案之後，再打開，設定完之後如果沒有要重開機直接source ~/.bash_profile

# edsa什麼鬼的用法
ssh root@ip位置
無法進入的話，vim /user/aaa/bbb/ccc錯誤位置
vim開啟後gg指令表示移到最上層，/ip，找到ip位置，dd刪除整個ip位置資料