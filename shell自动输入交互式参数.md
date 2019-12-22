### 总的策略
依次考虑以下三种方案：
- 有些命令带有命令行参数，可以去掉这种询问（如 debian 软件包管理命令 aptitude）
- 有些命令是从标准输入读取应答数据的，这可以用管道完成。一个毫无意义的例子：echo y | rm -i file（因为去掉 -i 就不用回答了，所以说它毫无意义）
- 有些命令绕开标准输入，直接从终端读取应答数据，这种情况可以用 expect 来解决（如ftp，scp）

### 从标准输入读取参数
通过echo+管道：http://www.linuxyw.com/linux/Shell/Shell/20130410/24.html
通过**<<EOF和最后以EOF结束的中间那部分代码**：https://www.cnblogs.com/jasondan/p/3492921.html

### 使用expect
解释得比较好：https://blog.csdn.net/iteye_6429/article/details/82174922
例子：https://www.cnblogs.com/pengteng/p/10113402.html
例子：https://www.cnblogs.com/yangxinrui/p/11307720.html