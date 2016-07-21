# 命名
[Snake case](https://en.wikipedia.org/wiki/Snake_case)

[Camel Case](https://en.wikipedia.org/wiki/CamelCase)

[Naming convention (programming)](https://en.wikipedia.org/wiki/Naming_convention_(programming))

### 肉眼看不見的分隔符號

/u0001

\x01

# 設定PATH
`export PATH=/Library/Java/JavaVirtualMachines/jdk1.8.0_05.jdk/Contents/Home/bin:$PATH `
設定PATH，PATH是告訴OS要到哪裡找到java, javac

`export CLASSPATH=.:/Users/karen/Documents/馬丁的全部資料夾/程式教學文件/Java/javaExam/hello:$CLASSPATH `
設定CLASSPATH，CLASSPATH是告訴JVM要到哪裡找到class檔案，我們設定PATH的時候，如果內容有空白，會造成問題，所以要加雙引號

# touch用法
touch檔案後再打開
範例：`touch ~/.bash_profile; open ~/.bash_profile `直接touch檔案之後，再打開，設定完之後如果沒有要重開機直接source ~/.bash_profile