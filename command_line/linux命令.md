
# 参考资料  
鸟哥的Linux私房菜 基础学习篇(第四版) -- 基础  
linux程序设计(第4版),Neil Matthew,陈建, 第2章shell程序设计  
linux常用命令手册(曹江华,王涛(2015))  -- 查询，手册  
Linux命令应用大词典,於岳,2015    -- 查询，手册  
Linux命令行大全(第2版(2020))(美)William E. Shotts)(Z-Library).pdf  
https://wangchujiang.com/linux-command/  
http://www.51gjie.com/linux  
linux命令/windows命令对比  



| windows | linux/macos | 说明 |  
| --- | --- | --- |  
| cd | cd | 切换目录 |  
| cd | pwd | 获取当前所在位置 |  
| dir | ls | 列出当前文件列表 |  
| md / mkdir | mkdir | 创建新的目录 |  
| - | touch | 创建文件 |  
| copy | cp | 复制文件 |  
| move | mv | 移动文件 |  
| del | rm | 删除文件 |  
| cls | clear | 清楚画面上的内容 |  



# 常用命令  

find -name "\*.d" -prune -o -type f -print0 | xargs -0 git add -f  

# Linux命令(常用)  

## 1.命令格式  

### 格式  

**\$ command [-options] parameter1 parameter2 ...**  

**命令      选项     参数1     参数2**  

例：  

\# ls -l test/test1  

total 1  

-rwxrwxrwx 1 root root 6 Jul  4 00:30 file1  

-rwxrwxrwx 1 root root 7 Jul  4 01:58 file2  

解释：  

1.**选项**前会带-号，例如-h；有时候会使用选项的完整全名，则选项前带有--符号，如--help；  

2.parameter1 parameter2..为依附在**选项后面的参数**，或者是**命令的参数**；//分别简称为:**选项参数，命令参数**。  

3.命令,选项,参数等中间以空格分开，不论几个空格shell都视为一个。  

4.按下[Enter]按键后，该指令就立即执行。[Enter]按键代表着一行指令的开始启动。  

5.指令太长的时候，可以使用反斜杠(\)来跳脱[Enter]符号，使指令连续到下一行。注意：反斜杠后就立刻接  

特殊字符，才能跳脱(转义)。  

6.在Linux系统中，英文大小写字母是不一样的，如cd与CD并不同。  

**区分：选项和参数，命令参数和选项参数**  

\$&nbsp;find&nbsp;./test&nbsp;-path&nbsp;"./test/test3"&nbsp;-prune&nbsp;-o&nbsp;-print  

其中，./test是**命令参数**；-path "./test/test3"是选项，"./test/test3"是选项-path的参数:**选项参数**。  

### 选项和参数  

每条命令大体上遵循“&lt;命令名称&gt; &lt;选项&gt; &lt;选项值&gt; &lt;参数&gt;”的形式，命令名称(command)、选项(option)、选项值(value)、参数(argument)之间用空格隔开。除了命令名称，其他部分都不是必需的，比如“ls /”，其中ls是命令名称，/是参数。  

命令名称描述要做什么(Do What)，这个好理解，参数描述的是作用对象(to Whom)，也比较好理解，而选项和选项值则具体描述怎么做(How to Do)，这就比较复杂了。事实上，各个命令描述最多的地方就是选项和选项值。  

选项有单个连字符(-)与字母组成的短选项风格(UNIX风格)和两个连字符(--)与单词组成的长选项风格(GNU风格)，很多命令两者都支持，而且部分短选项和长选项等效，还有少数命令支持“+”与字母组成的选项，甚至与这些风格都不符的选项。  

大部分命令都有“-v”和“-h”这两个选项，或等价的“--version”和“--help”，用于显示版本信息和帮助信息。熟悉应用程序，最主要地就是熟悉不同选项和不同参数配合作用，并加以掌握。对某个程序命令完全不了解或者是忘记了，都可以尝试“-h”、“--help”、“-v”、“--version”选项去了解。  

## 1.总结  

### 1.输入、输出  

**输入、处理、输出，** 每一个命令都有这样一个过程。  

不仅仅是linux命令，**所有计算机程序都是这样，程序的根本目的就是为了处理数据。数据有来源--输入，程序取得数据后做相应的处理，处理完后给出相应结果--输出。**  

**shell默认打开标准输入、标准输出、标准错误输出。对应文件描述符：标准输入stdin:0，标准输出stdout:1，标准错误输出stderr:2。** DK20180711  

扩展：每个进程都会默认打开3个文件描述符，即0、1、2。  

注意，0、1、2这三个文件描述符对应的分别是标准输入、标准输出和标准错误输出，而不是键盘设备文件和显示器设备文件。只是**默认**标准输入流对应着键盘设备文件，标准输出和错误对应着显示器设备文件。--命令从标准输入读取数据作为自己的输入、默认从键盘读取，将命令执行结果发给标准输出、默认就是显示器。  

而一些C库提供的标准IO函数，这些函数操作的是文件描述符，是标准输入流、输出流或者错误流，而不是键盘的设备文件和显示器的设备文件。如果改变了标准输出流和显示器设备文件之间的对应关系，那么可能结果就不会在显示器上。这种情况出现在命令行中使用重定向符号的时候，标准输入、标准输出和标准错误对应的就不是键盘设备文件和显示器设备文件，而是指定的某个普通的文件。  

1.默认输入输出  

\$&nbsp;echo "haha"  //echo命令的输入是"haha"，输出默认是显示器。输入有命令的参数、或者选项参数指定。  

\$&nbsp;cat file.txt  //cat命令的输入是file.txt，输出默认是显示器。输入有命令的参数、或者选项参数指定。  

\$&nbsp;ls  //ls命令的输入默认是当前目录(**.**)，输出默认是显示器。  

\$&nbsp;ls /mnt/test  //参数指定ls命令的输入为/mnt/test目录，输出默认是显示器。  

\$&nbsp;grep string file.txt  //grep的输入是file.txt，输出默认是显示器。  

2.重定向输入输出  

重定向符：&gt;输出重定向，&lt;输入重定向，|管道重定向，tee多路输出重定向。  

\$&nbsp;ls &gt; list.txt //重定向输出, \$&nbsp;ls 2&gt;&amp;1 &gt; list.txt  

\$&nbsp;cat &lt; list.txt //重定向输入,cat list.txt, 参考:《Linux程序设计(第4版)Neil Matthew,陈健译》-- 11.3.3 输入和输出重定向  

\$&nbsp;cat file.txt | grep string  //管道重定向输入输出。grep命令的输入是被重定向的cat命令的输出。  

\$&nbsp;ls | tee &gt; list.txt  //多路重定向输出  

管道重定向，将前一个命令的输出、重定向到后一个命令的输入，将前一个命令的输出当做后一个命令的输入。  

tee,多路重定向输出，向标准输出设备输出结果，同时将此结果重定向输出到其他文件。  

### 1.重定向  

见：  

基础：重定向,shell.doc  

基础：重定向,cmd.doc  

##### 使用tee重定向编译log  

重定向编译log，方便查找编译错误。  

\$ **make 2&gt;&amp;1 | tee make.log**  

注意：写成make | tee make.log 2&gt;&amp;1是错误的，这么写只会将正常输出重定向到make.log文件，并不会将错误重定向到make.log，2&gt;&amp;1应该写在管道**|** 的前面，写在tee的后面是没有意义的。  

但是，如果不使用tee，直接重定向输出到文件，应该将2&gt;&amp;1写到重定向文件的后面，也就是make &gt;make.log 2&gt;&amp;1，原因见后面分析。  

阿里通义AI解释：  

问题：编译代码，想要将编译log重定向输出到文件，使用make 2&gt;&amp;1 | tee make.log，还是make | tee make.log 2&gt;&amp;1？哪个是正确的？请分析原因  

回答：  

你提出的两个命令：  

make 2&gt;&amp;1 | tee make.log  

make | tee make.log 2&gt;&amp;1  

**正确答案是第1种：** make **2**&gt;**&amp;1** | tee make.log  

**原因分析**(关键在&nbsp;重定向顺序和作用域)  

我们需要理解：  

1. stdout(标准输出，文件描述符 1)  

1. stderr(标准错误，文件描述符 2)  

1. 管道&nbsp;|&nbsp;默认只传递&nbsp;**stdout**  

1. tee&nbsp;只能接收&nbsp;**stdin(即管道传来的 stdout)**  

**详细解析**  

**命令 1：make 2&gt;&amp;1 | tee make.log**  

执行顺序(从左到右，但重定向先于管道绑定)：  

1. 2&gt;&amp;1：将&nbsp;make&nbsp;的&nbsp;**stderr 重定向到 stdout**  

1. 此时&nbsp;make&nbsp;的&nbsp;**所有输出(stdout + stderr)都合并到 stdout**  
2. | tee make.log：将合并后的 stdout 通过管道传给&nbsp;tee  
3. tee&nbsp;将内容&nbsp;**同时输出到终端和写入&nbsp;make.log**  

**结果：日志文件包含完整编译输出(包括警告、错误)**  

**命令 2：make | tee make.log 2&gt;&amp;1**  

这个命令的解析顺序是：  

2. make | tee make.log：  
3. make&nbsp;的&nbsp;**stdout**&nbsp;传给&nbsp;tee  
4. make&nbsp;的&nbsp;**stderr 仍然直接输出到终端(未被捕获)**  
5. 2&gt;&amp;1：作用在&nbsp;**整个管道命令的 stderr 上**，即&nbsp;tee&nbsp;自身的 stderr(几乎不会有内容)  

所以：  

6. make&nbsp;的&nbsp;**错误信息(stderr)不会进入&nbsp;tee**  

4. 错误仍直接打印到终端  
5. make.log&nbsp;**只包含 stdout(通常是干净的编译过程)，缺少关键错误/警告**  

举个例子：如果 make 报错 “undefined reference”，这个错误来自 gcc 的 stderr，用命令 2 会**丢失在日志中**！  

**实验验证**  

创建一个测试 Makefile：  

test:  

@echo "This is stdout"  

@echo "This is stderr" &gt;&amp;2  

运行两个命令：  

*# 命令1*  

make test **2**&gt;**&amp;1** | tee log1.txt  

*# 命令2*  

make test | tee log2.txt **2**&gt;**&amp;1**  

结果：  

1. log1.txt&nbsp;包含两行(stdout + stderr)  
2. log2.txt&nbsp;只包含一行(只有 stdout)，stderr 直接显示在终端  

最佳实践建议  

1.基本用法(推荐)  

make 2&gt;&amp;1 | tee make.log  

2.如果你不需要终端实时查看，只想保存日志：  

make &gt; make.log 2&gt;&amp;1  

3.如果你使用 Bash 4.0+，还可以用更简洁的语法(但可移植性差)：  

make |&amp; tee make.log    *# |&amp; 是 2&gt;&amp;1 | 的简写*  

注意：|&amp; 在 sh 或旧 shell 中不支持，脚本中建议用 2&gt;&amp;1 |  

**总结**  



| 命令 | 是否捕获 stderr | 日志是否完整 | 推荐 |  
| --- | --- | --- | --- |  
| make 2&gt;&amp;1 \| tee make.log | 是 | 完整 | 强烈推荐 |  
| make \| tee make.log 2&gt;&amp;1 | 否 | 缺失错误 | 不要使用 |  



**记住口诀：想抓stderr，必须将2&gt;&amp;1放在管道前。**  

这样你就能确保编译日志完整记录所有输出，便于后续排查问题。  

3.特殊形式指定输入输出  

\$&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-exec&nbsp;ls&nbsp;-l&nbsp;{}&nbsp;\;  

注：{}花括号代表前面find查找出来的文件名。-- ls的输入由{}指定。  

\$&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-print&nbsp;|&nbsp;xargs&nbsp;ls -l  

通常情况下，**xargs从管道或者stdin中读取数据**，但是它也能够从文件的输出中读取数据。  

--xargs从管道中读取数据，并传递给ls命令作为输入。  

命令的find&nbsp;-mtime 4 | xargs echo "haha"执行结果？  

\$&nbsp;find&nbsp;-mtime 4  

./gzip\_man  

./tar\_man  

\$&nbsp;find&nbsp;-mtime 4 | xargs echo "haha"  

haha ./gzip\_man ./tar\_man        // 为什么会是这样的？  

xargs从管道中读取数据，并传递给echo命令作为输入，同时"haha"也是其输入，并且次序上更早。  

xargs后也可以使用{}，？  

\$ find webui\_jsp/ -name \*post\*.jar -exec cp {} /tmp/ \;  

\# ls \*.jpg | xargs -n 1 -i cp {} /external-hard-drive/directory  

cp 源 目,上述cp后{}相当于cp的第一个参数？？  

##### 直接重定向编译log  

\$ **make &gt;make.log 2&gt;&amp;1**  

如下写法是错误的，为什么？  

\$ make 2&gt;&amp;1 &gt;make.log  

阿里通义AI解释：  

这是一个非常经典且容易混淆的 Linux 重定向问题。**两种写法语法上都“合法”，但语义完全不同，只有第一种是正确的（通常你想要的效果）**。  

**正确写法（推荐）：**  

make &gt;make.log **2**&gt;**&amp;1**  

**执行顺序与效果：**  

1. &gt;make.log：先将&nbsp;**标准输出（stdout, fd=1）**&nbsp;重定向到文件&nbsp;make.log。  

1. 2&gt;&amp;1：再将&nbsp;**标准错误（stderr, fd=2）**&nbsp;重定向到&nbsp;**当前 stdout 的目标**（即&nbsp;make.log）。  

**结果：stdout 和 stderr 都写入 make.log。**  

**错误写法（常见陷阱）：**  

make **2**&gt;**&amp;1** &gt;make.log  

**执行顺序与效果（从左到右）：**  

2. 2&gt;&amp;1：先将&nbsp;**stderr (fd=2)**&nbsp;重定向到&nbsp;**当前 stdout 的目标**（此时 stdout 还是指向终端！）。  

- 所以 stderr 仍然输出到**屏幕**。  

2. &gt;make.log：再将&nbsp;**stdout (fd=1)**&nbsp;重定向到&nbsp;make.log。  

- 此时 stderr 已经被“固定”到终端，不会再跟着 stdout 变。  

**结果：**  

3. stdout →&nbsp;make.log  

3. stderr →&nbsp;**仍然显示在终端上（未写入日志）**  

**关键原理**  

Shell 重定向是从**左到右**解析的，而且 &gt;&amp; 是“复制文件描述符”的操作，**不是动态绑定**。  

4. 2&gt;&amp;1&nbsp;的意思是：“把 fd=2 指向 fd=1&nbsp;**当前指向的地方**”。  

4. 如果&nbsp;&gt;make.log&nbsp;在它**之后**执行，fd=1 的目标已经变了，但 fd=2 不会自动更新。  

**如何验证？**  

你可以用一个简单命令测试：  

bash  

编辑  

*# 正确写法：both.log 包含 "out" 和 "err"*  

echo "out"; echo "err" &gt;**&amp;2** &gt;both.log **2**&gt;**&amp;1**  

*# 错误写法：only-out.log 只有 "out"，"err" 会打印到屏幕*  

echo "out"; echo "err" &gt;**&amp;2 2**&gt;**&amp;1** &gt;only-out.log  

**更现代的写法（Bash/Zsh 特有）**  

如果你使用的是 Bash 或 Zsh，可以直接用：  

make &amp;&gt; make.log  

*# 或*  

make &gt;&amp; make.log  

这等价于 &gt;make.log 2&gt;&amp;1，更简洁且不易出错。  

**总结**  



| 写法 | 是否正确 | stdout | stderr |  
| --- | --- | --- | --- |  
| make &gt;make.log 2&gt;&amp;1 | 正确 | → make.log | → make.log |  
| make 2&gt;&amp;1 &gt;make.log | 错误 | → make.log | → 终端（未记录） |  



**记住口诀：先重定向 stdout，再重定向 stderr 到 stdout。**  
即：&gt;file 2&gt;&amp;1  

##### 问题：使用tee、不使用tee，重定向书写方式不一样？  

问题“记住口诀：先重定向 stdout，再重定向 stderr 到 stdout，也就是说make &gt;make.log 2&gt;&amp;1是正确的，make 2&gt;&amp;1 &gt;make.log是错误的。但是，如果使用tee，为什么不“先重定向 stdout，再重定向 stderr 到 stdout”，为什么make 2&gt;&amp;1 | tee make.log是 正确的，make | tee make.log 2&gt;&amp;1是错误的？”  

阿里通义AI解释：  

这是一个**极其精彩且深刻的问题**！你敏锐地注意到了重定向顺序在「文件输出」和「管道 + tee」场景下的“表面矛盾”。其实，**底层原理完全一致**，只是因为 **|(管道)改变了 stdout 的默认目标**，导致了行为差异。  

我们来彻底拆解这个“看似矛盾”的现象。  

**核心原则(永远不变)**  

<strong>重定向从左到右解析；2&gt;&amp;1 的意思是 “把 stderr 指向 stdout</strong> <em><strong>当前</strong></em><strong>指向的目标”。</strong>  

关键在于：**在 | 出现时，stdout 的“当前目标”是什么？**  

**场景一：直接写入文件(你的第一个例子)**  

*#正确：make &gt;make.log 2&gt;&amp;1*  

1. **步骤1**:&nbsp;&gt;make.log&nbsp;→ stdout (fd=1) 指向文件&nbsp;make.log。  
2. **步骤2**:&nbsp;2&gt;&amp;1&nbsp;→ stderr (fd=2) 指向 stdout&nbsp;**当前的目标**(即&nbsp;make.log)。  
3. 结果：两者都进文件。  

*# 错误：make 2&gt;&amp;1 &gt;make.log*  

4. **步骤1**:&nbsp;2&gt;&amp;1&nbsp;→ stderr 指向 stdout&nbsp;**当前的目标**(此时还是**终端**！)。  
5. **步骤2**:&nbsp;&gt;make.log&nbsp;→ stdout 改为指向&nbsp;make.log，但 stderr 已被“固定”到终端。  
6. 结果：stdout 进文件，stderr 留在终端。  

**场景二：使用&nbsp;tee(你的第二个例子)**  

这里的关键是：**| 会先创建一个管道，并将左边命令的 stdout 重定向到管道的写端！**  

**先看正确的写法：**  

*# 正确：make 2&gt;&amp;1 | tee make.log*  

**Shell 如何解析？**  

7. 遇到&nbsp;|，Shell&nbsp;**首先**为&nbsp;make&nbsp;设置 stdout：→&nbsp;**stdout (fd=1)被重定向到管道(pipe)的输入端**。(这是&nbsp;|&nbsp;的隐式操作！)  
8. 然后从左到右处理&nbsp;make&nbsp;的重定向：2&gt;&amp;1 → stderr (fd=2) 指向 stdout&nbsp;**当前的目标**(即**管道**！)。  
9. 所以&nbsp;make&nbsp;的&nbsp;**stdout 和 stderr 都进入管道**。  
10. 管道右边的&nbsp;tee make.log&nbsp;从管道读取所有内容，并同时输出到**屏幕和文件**。  

**结果：stdout + stderr 都被 tee 捕获，写入 make.log 并显示在屏幕。**  

**再看错误的写法：**  

*# 错误：make | tee make.log 2&gt;&amp;1*  

**Shell 如何解析？**  

11. 遇到&nbsp;|，Shell 为&nbsp;make&nbsp;设置 stdout →&nbsp;**指向管道**。  
12. make&nbsp;**没有自己的重定向**，所以它的 stdout 进管道，stderr&nbsp;**仍指向终端**。  
13. 重定向&nbsp;2&gt;&amp;1&nbsp;是作用在**整个管道命令**上的！→ 它的意思是：“把&nbsp;**tee&nbsp;的 stderr**&nbsp;重定向到&nbsp;tee&nbsp;的 stdout”。  
14. 所以：  

- make&nbsp;的 stdout → 管道 →&nbsp;tee&nbsp;→ 屏幕 + 文件 ✅  
- make&nbsp;的 stderr →&nbsp;**直接到终端**&nbsp;❌(根本没进管道！)  
- tee&nbsp;自己的错误(如果有)才会被重定向(但通常没有)。  

**结果：只有 stdout 被记录，stderr 依然漏到终端！**  

**对比总结表**  



| 命令 | stdout 去向 | stderr 去向 | 是否捕获全部？ |  
| --- | --- | --- | --- |  
| make &gt;log 2&gt;&amp;1 | 文件 log | 文件 log | ✅ |  
| make 2&gt;&amp;1 &gt;log | 文件 log | 终端 | ❌ |  
| make 2&gt;&amp;1 \| tee log | 管道 → tee → 屏幕+文件 | 管道 → tee → 屏幕+文件 | ✅ |  
| make \| tee log 2&gt;&amp;1 | 管道 → tee → 屏幕+文件 | 终端 | ❌ |  



**终极口诀(统一理解)**  

**你想让 stderr 去哪，就让它在 stdout 指向那个地方之后，再执行 2&gt;&amp;1。**  

15. **写文件时**：先&nbsp;&gt;file(让 stdout 指向文件)，再&nbsp;2&gt;&amp;1。  
16. **用管道时**：|&nbsp;已经让 stdout 指向管道，所以紧接着&nbsp;2&gt;&amp;1&nbsp;就能让 stderr 也进管道。  

**推荐写法(清晰无歧义)**  

*# 方法1：显式合并后进 tee*  

make **2**&gt;**&amp;1** | tee make.log  

*# 方法2：Bash 特有(更简洁)*  

make |&amp; tee make.log   *# |&amp; 是 2&gt;&amp;1 | 的简写*  

切记：make | tee log 2&gt;&amp;1 中的 2&gt;&amp;1 只影响 tee，不影响 make！  

现在你应该明白，**规则从未改变，只是上下文(是否有管道)改变了 stdout 的初始目标**。  

### 1.管道  

管道是由控制字符 | 或 |&amp; 分隔开的一系列简单命令。  
管道的格式为：cmd1 | cmd2 | cmd3  

**管道里面每个命令的输出都经由管道与下一个命令的输入相连接,也就是说，每个命令都去读取上一个命令的输出**。这种连接早在命令中指定的任何重定向之前就已经进行了。  
如果使用了 |&amp;，则命令一的标准错误输出将会和命令二的标准输出相连，这是 2&gt;&amp;1 | 的简写形式。这种对标准错误输出的隐含重定向是在命令中指定的任何重定向之后进行的。  

--《BASH中文文档.pdf》  

### 转义  

\$ cd指针\(指针与数组、函数指针\)  //特殊字符(、)要用\进行转义  

\$&nbsp;find&nbsp;test&nbsp;\(&nbsp;-path&nbsp;test/test4&nbsp;-o&nbsp;-path&nbsp;test/test3&nbsp;\)&nbsp;-prune&nbsp;-o&nbsp;-print  

圆括号表示表达式的组合。**\表示引用，即指示&nbsp;shell&nbsp;不对后面的字符作特殊解释，而留给&nbsp;find&nbsp;命令去解释其意义**。  

\$&nbsp;find&nbsp;.&nbsp;-name&nbsp;\*&nbsp;-type&nbsp;f&nbsp;-print&nbsp;|&nbsp;xargs&nbsp;grep&nbsp;"hostnames"  //在当前目录下的所有普通文件中搜索hostnames这个词  

注意，在上面的例子中，&nbsp;\用来取消find命令中的\*在shell中的特殊含义。  

\$&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-exec&nbsp;ls&nbsp;-l&nbsp;{}&nbsp;\;  

**-exec command {} \**; -- 对find结果对应的文件执行该参数所给出的shell命令。注意{}和\;之间有空格。  

command命令以;为结束标志，所以这句命令后面的分号是不可缺少的，考虑到各个系统中分号会有不同的意义，所以前面加反斜杠。  

参考find命令。  

## 技巧  

### 连续执行两条命令  

#cd .. &amp;&amp; ls 或者  

\# cd .. ; ls  

### 命令替换  

命令替换与重定向有些类似,不同的是,命令替换**将一个命令的输出作为另一个命令的参数**,常用命令格式为:  

\$ cmd1 \`cmd2\`  

其中cmd12的输出作为cmd1的参数,注意这里的符号是**反引号,被它括起来的内容将作为命令执行,执行的结果作为cmd1的参数**。例：  

\$ grep test vi\*  

\$ grep test \`ls vi\*\`  

### 往文件中写内容  

方法1：vi/gedit/nano等编译器  

\$ vi /tmp/testfile.txt  

方法2：输入重定向  

\$ echo test &gt; /tmp/testfile.txt  

\$ echo test &gt;&gt; /tmp/testfile.txt  

方法3：输入重定向的另一种方式，可一次性输入多行  

\$ cat&gt;/tmp/testfile.txt&lt;<eof \$="" cat="">&gt;/tmp/testfile.txt&lt;<eof 执行上述命令后有="">提示符，在提示符里可以输入想写到/tmp/testfile.txt中的内容，按回车换行，直到键盘输入字符EOF时停止输入，退出&gt;提示符。注意是输入大写的EOF字符的时候停止输入。EOF也可以换成其他想要结束输入的字符，例cat&gt;/tmp/testfile.txt&lt;<hallo，键盘输入hallo时停止输入。 ###="" 多条命令连续执行="" linux多条命令连续执行：cmd1 && cmd2 && cmd3="" 、cmd1; cmd2; cmd3="" 这两种方式有什么区别？="" --阿里千问="" 这两种方式的核心区别在于命令之间是否存在**依赖关系**，即前一个命令的成功与否是否会影响后续命令的执行="" **逻辑与="" (&&)：有条件的链式执行**="" cmd1="" &&="" cmd2="" cmd3 这种方式建立了一个“成功链”="" -="" 执行逻辑：命令会从左到右依次执行。只有当前面的命令成功执行(返回状态码为="" 0)时，才会继续执行下一个命令="" 特点：一旦链中的任何一个命令执行失败(返回非="" 0="" 状态码)，整个链条就会中断，后面的所有命令都不会再执行="" 典型场景：适用于一系列有依赖关系的操作。例如，只有成功进入某个目录后，才执行下载文件的操作；只有下载成功，才进行解压。="" **示例：**="" mkdir="" new\_folder="" cd="" touch="" file.txt="" 这条命令会先创建 new\_folder 目录，如果创建成功，就进入该目录，进入成功后，再创建一个名为 file.txt 的文件。如果 mkdir 失败(例如目录已存在且无权限)，那么 cd 和 touch 命令就不会执行。="" **顺序执行="" (;)：无条件的依次执行**="" cmd1;="" cmd2;="" cmd3 这种方式只是简单地将多个命令按顺序排列="" 执行逻辑：命令会从左到右依次执行，完全不管前一个命令是否成功="" 特点：无论 cmd1 是成功还是失败，cmd2 都会被执行；同样，无论 cmd2 结果如何，cmd3 也都会被执行="" 典型场景：适用于一系列相互独立的操作，你希望它们都被执行，而不关心它们之间的依赖关系="" nonexistent\_dir;="" pwd;="" ls="" 这条命令会尝试进入一个不存在的目录 ="" nonexistent\_dir(此命令会失败)，但即便如此，pwd 和 ls 命令仍然会继续执行。="" **总结对比**="" <table=""><p>特性</p><p>cmd1 &amp;&amp; cmd2</p><p>cmd1; cmd2</p><p>核心区别</p><p>依赖前一个命令的成功</p><p>不依赖前一个命令的结果</p><p>执行条件</p><p>前一个命令成功才执行</p><p>无条件执行</p><p>失败影响</p><p>中断后续所有命令</p><p>不影响后续命令执行</p><p>适用场景</p><p>有依赖关系的任务链</p><p>相互独立的任务列表</p>  

简单来说，&amp;&amp;&nbsp;就像说“**如果**成功了，**就**做下一件事”，而&nbsp;;&nbsp;则是“做完这件事，**不管结果如何**，都做下一件事”。  

## 获取命令帮助、手册  

查询命令的使用细节、原理，使用帮助功能：help、--help/-h、man、info。  

内建命令可以用help命令来获取帮助，外部命令用man或者info来获取帮助。可以使用type命令查看命令类型。  

建议使用bing搜索查找英文原文，如man find / man grep。  

bing.com  

### help、--help/-h、man、info  

有的命令有help属性，有的命令有--help/-h属性，有的命令有man属性，有的命令info属性，有的命令同时有几种属性。  

#help cd//列出**内建**命令简要的用法，Displays brief summaries of builtin commands.  

#grep --help //列出命令用法.  

#grep -h  //-h和--help是不同的：-h是--help的缩写，显示简略的使用信息，--help则显示详细的使用信息。  

#man grep //列出命令的详细的使用手册, man - an interface to the on-line reference manuals  

#man -t find | ps2pdf - &gt; find\_manual.pdf  //将find命令的man帮助文档中的内容生成到pdf文档中。  

#info cd  

#### help  

help命令显示shell**内部命令**帮助信息。而对于外部命令的帮助信息只能使用man命令或者info命令查看。  

内部命令在目录列表时是看不见的，它们由shell本身提供。常用的内部命令有：cd, pwd, echo, eval, exec, export, readonly, read, shift, wait和点(.)。  

用法：help [-dms] [模式...]  

选项：  

-d      输出每个主题的简短描述  

-m     以仿man手册的格式显示使用方法  

-s      为每一个匹配的PATTERN模式的主题仅显示一个用法的简介  

参数：  

PATTERN    pattern模式指定一个帮助主题(命令)  

如果指定了PATTERN模式，给出所有匹配的PATTERN的命令的详细帮助，否则打印一个帮助的主题列表。  

\# type cd #只有内建命令才可以使用help来查看  

cd is a shell builtin  

\# help -s cd  

cd: cd [-L|-P] [dir]  

\# type man #man不是内建命令  

\# man --help #但是可以使用--help调用自己的参数  

#### --help、-h  

“--help”是一个工具选项，大部分的GNU工具都具备这个选项，用来显示一些工具的信息，如\$grep --help  

“-h”和“--help”是不同的：“-h”是“--help”的缩写，显示简略的使用信息，“--help”则显示详细的使用信息。  

例\$ grep -h  

Usage: grep [options]... PATTERN [FILE]...  

Try 'grep --help' for more information.  

区分：cmd --help 中help是cmd命令的选项参数，是cmd自带的；help是bash的内部命令。  

#### man  

man工具可以显示系统手册页中的内容，这些内容大多数都是对命令的解释信息。通过查看系统文档中的man页可以得到程序的更多相关主题信息和Linux的更多特性。  

按下space键可以显示下一屏的文本信息；按下q键则会退出man并返回到shell的提示符下。也可以利用pageup和pagedown来进行滚动浏览。  

man命令  

1，鸟哥说有问题就找“男人(man)”先来man一下自己。  

\# man man  

man(1)                                                                 man(1)  

NAME  

man - format and display the on-line manual pages  

可以看到man是以分页来显示的。man对文档管理分为以下几个章节：  

1、Standard commands (标准命令)  

2、System calls (系统调用)  

3、Library functions (库函数)  

4、Special devices (设备说明)  

5、File formats (文件格式)  

6、Games and toys (游戏和娱乐)  

7、Miscellaneous (杂项)  

8、AdministrativeCommands (管理员命令)  

9 其他(Linux特定的)， 用来存放内核例行程序的文档。  

man虽然有很多参数，但一般用得比较少主要用关于man的几个按键意义：  

q #表示退出man查看；  

b #表示查看上一屏；  

n # next表示查看下一屏；  

Space #空格键查看下一屏；  

J #表示查看下一行；  

K #表示查看上一行；  

Eneter #Enter键表示查看下一行；  

u # up表示查看上半屏；  

d #down表示向后查看半屏；  

系统安装的软件包手册页通常在/usr/share/man/目录之下，按照章节分门别类地放在man1\~man8子目录中。  

#### info  

1.info页面是将它们的内容组织成多个区段(称为节点)，每个区段也可能包含子区段(称为子节点)。  

2.info常用快捷键。基本上与man相同，不同的是info以节点为单位。  

?键：它就会显示info的常用快捷键。  

N键：显示(相对于本节点的)下一节点的文档内容。  

P键：显示(相对于本节点的)前一节点的文档内容。  

U键：进入当前命令所在的主题。  

M键：敲M键后输入命令的名称就可以查看该命令的帮助文档了。  

G键：敲G键后输入主题名称，进入该主题。  

L键：回到上一个访问的页面。  

SPACE键：向前滚动一页。  

BACKUP或DEL键：向后滚动一页。  

Q：退出info。  

info手册页一般存放在/usr/share/info目录下。  

#### 区别help、--help、-h、man、info  

“--help”选项并不是一个“独立”的工具。作为一种命令的选项，它可以用来修改工具或者命令的工作方式。命令的选项通常由一个或两个连字符后跟一个或多个字母来指定。选项出现在所调用的工具名后，用空格隔开。工具的其它参数都跟在选项后，也用空格隔开。“--help”选项就像分页程序“| less”一样，它所提供的是一种快捷、高效的帮助。  

man和info就像两个集合，它们有一个交集部分，但与man相比，info工具可显示更完整的最新的GNU工具信息。若man页包含的某个工具的概要信息在info中也有介绍，那么man页中会有“请参考info页更详细内容”的字样。通常情况下，man工具显示的非GNU工具的信息是唯一的，而info工具显示的非GNU工具的信息是man页内容的副本补充。  

help命令用于显示shell内部的帮助信息。help命令只能显示shell内部的命令帮助信息。而对于外部命令的帮助信息只能使用man或者info命令查看。  

man命令，通过man指令可以查看Linux中的指令帮助、配置文件帮助和编程帮助等信息。man是在程序安装的时候安装的帮助文档，可以在系统的目录下找到，如果软件有配套的页面，就可以使用man来查找。比如通过指令：ls /user/share/man我们可以看到很多man帮助文档的存储，我们从中看到有很多歌man#文件，linux的一些man指令文档就存在于这些文件内。  

一个程序的man帮助文档可能存在多个man中，比如我们用指令：whatis man，查看到man的多个信息。而wahtis ifconfig说明ifconfig指令的帮助文档存在于man8中。  

我们用man ifconfig查看ifconfig的帮助文档，我们看到ifconfig左上角在man8中找到的相应帮助信息。而指令man man发现man在man1中就找到了，说明man手册是按顺序查找的。  

info指令是man 指令的详细内容。但man 使用起来要方便的多。一个man 只有一页，而info总是将它们的内容组织成多个区段(节点)，每个区段也可能包含子区段(子节点)。info工具可显示更完整的最新的GNU工具信息。通常man中若包含的信息概要在info中也有时，会有提示：“请参考info页更详细内容”。  

### ps2pdf,将帮助文档生成为pdf  

#man -t man | ps2pdf - &gt; man\_manual.pdf //生成一个PDF格式的帮助文件  

#man -t find | ps2pdf - &gt; find\_manual.pdf//生成find 命令的PDF格式的帮助文件  

## 命令源码  

### 如何查看Linux命令工具的源码  

https://zhuanlan.zhihu.com/p/479747363  

首先，我们需要了解Linux下的命令分为大致分为两类：内置命令与非内置命令。  

#### 查看内置命令源码   

内置命令是Shell自带的， shell自己进行管理。内部命令由shell程序识别并在shell程序内部完成运行。比如cd命令就是一个内置命令。我们可以通过help命令（help也是内置命令）来查看内置命令有哪些：  

![](images/87fc55d238d3b0ea7c0bbd3fcc2bcdd3ed1f6b7ca1d24d8a0e54920e2ab628b3.jpg)  

查看系统当前使用的shell：  

![](images/4ca4e35406735dd97844b3b3b839e9ec760c96d89617bc58cb4bc02788cccefa.jpg)  

#### 查看非内置命令源码   

非内置命令，也即外部命令。外部命令是Linux系统中的实用程序部分， 因为实用程序的功能通常都比较强大，所以其包含的程序量也会很大，在系统加载时并不随系统一起被加载到内存中，而是在需要时才将其调用内存。  

ls命令、tee命令等都是一个外部命令。这些外部命令都被加入到环境变量PATH的路径中，然后我们全局使用，全局使用就是我们在任何路径下都可以使用。我们看一下PATH中有哪些路径：  

![](images/d91548c6c84ccc90fea45b92a8943bfa98c8342469a7c6f1ac09f8fe2e526139.jpg)  

其中，ls可执行程序就在/bin路径下：  

![](images/3ef2eb1d3b1ecf0bdf038e147d671dc5ad851572a73948d09d402090aaa2726c.jpg)  

怎么查看外部命令的源码呢？方法如下：  

1、查看命令工具所在绝对路径。  
2、搜索工具所属包。  
3、下载工具源码包。  

下面以tee工具为例：  

1、查看tee工具绝对路径，输入如下命令：  

whereis tee  

![](images/63ebec6977cd643e1479503554e56ec1269bd26069cba8b23746b24a273fe40a.png)  

tee工具绝对路径：/usr/bin/tee。  

2、搜索tee工具所属包，输入命令：dpkg -S /usr/bin/tee  

![](images/d9a9841bda4add24026c0d5063da43ae0034fa6b5b2503b91bc68d4abd95be79.jpg)  

tee工具所属源码包：coreutils。  

3、下载coreutils源码包，输入如下命令：  

**方法一：**  

sudo apt-get source coreutils  

可能会遇到如下问题：  

![](images/5529889e85c8bbefbab0308d6b1606039cda6e9b667dda75750016f50a5fd366.jpg)  

原因：没有指定源代码URI。  

输入如下命令：  

sudo sed -i -- 's/#deb-src/deb-src/g' /etc/apt/sources.list &amp;&amp; sudo sed -i -- 's/# deb-src/deb-src/g' /etc/apt/sources.list  

sudo apt-get update  

![](images/02b1c5dd55f15aff6bbde9127f0d5a246091f1406776ea353185465b4e570e0c.jpg)  

然后即可下载源码包到当前目录下。  

**方法二：**  

如果是GUN的软件包可以直接到GUN官网查找相关软件包：  

找到需要的软件包，点进去即可找到源码下载命令：  

![](images/b87c24e6d9cca03462c3807e5db732b6b96f7e516f40fcd86f7e1fcfb1d91125.jpg)  

下载完就可以看到源码了：  

![](images/aa5b70e82ec69a58b4ba8fc5cc9f36d7d7c152b29d5f18acab38e2fe80e85dfa.jpg)  

coreutils软件包包含有很多常用的工具，比如：ls、mv、cat等工具源码都在里面。其它工具的源码查找方式如上。不一定都在coreutils软件包中:  

![](images/ca3d41ce357cc73d7f9594c2acc63920452661169e3e112c4fcc0651525c8c49.jpg)  

可能一些系统没有带有一些工具，就需要我们自己编译安装。  

发布于 2022-03-12 11:51  

### 源码分析  

#### todo   

## 一、文件和目录操作  

### 目录  

用户目录位于:/home/user/用户目录名:之中  

•/:根目录;  

•/bin:可执行二进制文件;  

•/etc:系统配置文件的的根目录;  

•/home:普通用户的根目录,咱们登上去的目录就是这个目录;  

### ls, 列出文件与目录, list  

#### ① [ls -l详解](http://www.cnblogs.com/cabin/archive/2010/08/30/1812973.html)  

<u>http://www.51gjie.com/linux/1015.html</u><a href="http://www.cnblogs.com/cabin/archive/2010/08/30/1812973.html">http://www.cnblogs.com/cabin/archive/2010/08/30/1812973.html</a>  

![](images/29e543282cdee3abd56928d78d4dd4c6f81012492bd8075c9a776fa575d2321c.png)  

![](images/1085e9fbddc4de195b72bde3b44616e1c2264ddecaa818cf94bd8569b8fe5bb6.png)  

参考chmod、chown  

上图用ls -l命令查看某一个目录会得到一个**7个字段**的列表  

1. 文件类型  

“-”表示普通文件；  

“d”表示目录；  

“l”表示链接文件；  

“p”表示管理文件；  

“b”表示块设备文件；  

“c”表示字符设备文件；  

“s”表示套接字文件；  

2. 文件权限  

r(Read，读取权限)：对文件而言，具有读取文件内容的权限；对目录来说，具有浏览目录的权限。  

w(Write，写入权限)：对文件而言，具有新增、修改文件内容的权限；对目录来说，具有删除、移动目录内文件的权限。  

x(eXecute，执行权限)：对文件而言，具有执行文件的权限；对目录来说，该用户具有进入目录的权限。  

第一段表示文件创建者/所有者对该文件所具有的权限，第二段表示创建者/所有者所在的组的其他用户所具有的权限，第三段表示其他组的其他用户所具有的权限。  

-rw-r--r-- 1 root root 762 07-29 18:19 exit     //表示文件的拥有者root对文件有读写权限，其他人(同组用户和其他用户只有读的权限)  

3. 目录/链接个数  

该字段表示此文件是属于哪个用户。linux类系统都是多用户系统，每个文件都有它的拥有者。只有文件的拥有者才具有改动文件属性的权利。当然， root用户具有改动任何文件属性的权利。对于一个目录来说，只有拥有该目录的用户，或者具有写权限的用户才有在目录下创建文件的权利。  

对于目录文件，表示它的第一级子目录的个数。注意此处看到的值要减2才等于该目录下的子目录的实际个数。  

4. 所有者及组  

该文件的所有者/创建者(owner)及其所在的组(group)。一个用户可以加入很多个组，但是其中有一个是主组,就是显示在第4字段的名称。  

5. 文件大小  

如果是文件，则表示该文件的大小，单位为字节。  

如果是目录，则表示该目录符所占的大小，并不表示该目录下所有文件的大小。请注意是文件夹本身的大小，而不是文件夹以及它下面的文件的总大小。  

6. 修改日期  

文件最后修改的日期时间  

7. 文件名称，字体颜色  

如果是一个符号链接，那么会有一个 “-&gt;" 箭头符号，后面根一个它指向的文件名;  

灰白色表示普通文件；  

亮绿色表示可执行文件；  

亮红色表示压缩文件；  

灰蓝色表示目录；  

亮蓝色表示链接文件；  

亮黄色表示设备文件；  

\# ls -l  // ls -lh，-h:以大小单位显示信息,但是必须和-l一块使用。  

总计 152  

-rw-r--r-- 1 root root 2915 08-03 06:16 a  

-rw------- 1 root root 1086 07-29 18:35 anaconda-ks.cfg  

…………………………………………  

**第1行:总计(total)**  

Total后面的数字是指当前目录下所有文件所占用的空间总和。使用ls -lh可查看，也可使用ls -alh查看  

**第1字段: 文件属性字段**  

**-** rw-r--r-- 1 root root 762 07-29 18:19 exit  

文件属性字段总共有10个字母组成；第一个字符表示**文件类型**。  

**-**:表示该文件是一个普通文件  

**d**:表示该文件是一个目录，字母"d"，是dirtectory(目录)的缩写  

**注意：** 目录或者是特殊文件，这个特殊文件存放其他文件或目录的相关信息  

**l**:表示该文件是一个链接文件。字母"l"是link(链接)的缩写，类似于windows下的快捷方式  

**b**:的表示块设备文件(block)，一般置于/dev目录下，设备文件是普通文件和程序访问硬件设备的入口，是很特殊的文件。没有文件大小，只有一个主设备号和一个辅设备号。一次传输数据为一整块的被称为块设备，如硬盘、光盘等。最小数据传输单位为一个数据块(通常一个数据块的大小为512字节)  

**c**:表示该文件是一个字符设备文件(character)，一般置于/dev目录下，一次传输一个字节的设备被称为字符设备，如键盘、字符终端等，传输数据的最小单位为一个字节  

**p**:表示该文件为命令管道文件。与shell编程有关的文件  

**s**:表示该文件为sock文件。与shell编程有关的文件  

**链接文件**分为硬链接或符号链接两种。  

硬链接：多个指向同一文件。硬链接文件大小完全相同，如有多个硬链接，所链接的文件只是一个文件大小。  

同一个文件所有的文件链接都是等价的，操作系统不区分链接创建的先后顺序，若一个文件存在两个链接，那么除去一个文件还可以通过另外一个文件来访问该文件，也可以除去创建链接时用到的文件，但只要还有一个链接存在，就可通过该连接访问文件。  

**符号链接(软链接)**：建立一个独立的文件，这个文件会让数据的读取指向它链接的文件内容。类似windows快捷方式。  

**第1字段**后9个字母表示该文件或目录的权限位。  

r表是读 (Read) 、w表示写 (Write) 、x表示执行 (eXecute)  

前三个表示文件拥有者的权限，中间三个表示文件所属组拥有的权限，最后三个表示其他用户拥有的权限。  

SUID和GUID解析：  

s:4；g:2；o:1  

4777即rwsrwxrwx，6777即rwsrwsrwx。？  

**第2字段：文件硬链接数**  

-rw-r--r-- **1** root root 762 07-29 18:19 exit  

如果一个文件不是目录，此时这一字段表示这个文件所具有的硬链接数。  

第2字段的值为1，说明文件exit只有exit这一个文件名。即只有一个指向该链接的硬链接。  

如果使用ln，做一个指向该文件的硬链接再查看该文件，该文件的第2字段就会变成2  

\# ln exit aexit  

\# ls -l  

总计 160  

-rw-r--r-- **2** root root 762 07-29 18:19 aexit  

-rw-r--r-- **2** root root 762 07-29 18:19 exit  

此时exit 和aexit称为互为硬链接。同指向一个文件，无论是修改哪一个文件，另一个里也做相应的变化，即同一文件的不同文件名。  

互为硬链接的文件具有相同的文件节点。  

\# ls -i aexit exit  

162302 aexit 162302 exit  

**软链接**设置格式：ln -s 源文件 目标链接文件  

\# ln -s exit bexit  

\# ls -l  

lrwxrwxrwx 1 root root 4 08-03 08:27 bexit -&gt; exit  

-rw-r--r-- 1 root root 762 07-29 18:19 exit  

注意：软链接时文件节点号不一样；  

\# ls -i bexit exit  

161765 bexit 162302 exit  

如果知道一个文件有多个文件名(链接文件)如何查找他的其他文件名的路径?  

使用ls -i 获得其节点号，find查找。  

\# ls -i /etc/sysconfig/network-scripts/ifcfg-eth0  

452946 /etc/sysconfig/network-scripts/ifcfg-eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; #节点号为 452946  

\# find /etc -inum 452946  

/etc/sysconfig/network-scripts/ifcfg-eth0  

**第2字段： 链接占用的节点**  

lrwxrwxrwx **1** root root 4 08-03 08:27 bexit -&gt; exit  

该字段文件占用一个节点，属于软链接(符号链接)  

如果是目录，则第2字段表示该目录所含子目录的个数  

新建空目录，此目录的第二字段就是2，表示该目录下有两个子目录。  

因为每一个目录都有一个指向它本身的子目录"." 和指向它上级目录的子目录".."，此默认子目录是隐藏的。  

每次在目录下新建一个子目录，该目录第2字段的值就增1，但是新建一个普通文件该字段值不增加。  

**第3字段：文件(目录)拥有者**  

lrwxrwxrwx 1 **root** root 4 08-03 08:27 bexit -&gt; exit  

该字段表示该文件拥有者是谁。只有文件的拥有者才具有改动文件属性的权利。root具有改动任何文件属性的权利。对于目录，只有拥有该目录的用户，或者具有写权限的用户才有在目录下创建文件的权利。  

如果某一用户被删除，而该用户家目录还存在，ls -l 查看该文件将显示一个代表用户存在前ID号的数字。  

创建用户test，将其加入wang用户组，su切换：  

\# useradd test  

\# usermod -g wang test #创建用户test，并将其加入到用户组wang中  

\# su test  

[test@localhost root]\$ cd /home/test  

[test@localhost \~]\$ touch testing  

[test@localhost \~]\$ ls -l testing  

-rw-r--r-- 1 test wang 0 08-03 18:02 testing #最后用ls -l 看到第三字段的文件拥有者为test  

[test@localhost \~]\$ su root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; #删除用户test  

\# userdel test  

\# cd /home/test #进入test的家目录，查看刚刚创建的文件testing。  

\# ls -l  

总计 4  

-rw-r--r-- 1 504 wang 0 08-03 18:02 testing  

第三字段变成数字，此数字是**原用户test的ID号**。因为文件系统对每个文件记录文件所有者的ID，而非用户名。  

**第4字段：文件(目录)拥有者所在的组**  

lrwxrwxrwx 1 root **root** 4 08-03 08:27 bexit -&gt; exit  

一个用户可以加入很多个组，但是其中有一个是主组，就是显示在第4字段的名称。  

useradd -g指定该用户所在的主组，-G指定其他组  

useradd -g 组名 用户名  

**第5字段: 文件所占用的空间(以字节为单位，byte)**  

lrwxrwxrwx 1 root root **4** 08-03 08:27 bexit -&gt; exit //**大小为4个字节，4byte。**  

第5字段表示文件大小，如果是目录，表示该目录大小。**注意**是目录本身大小，而非目录及其下面的文件的总大小。  

**第6字段：文件(目录)最近访问(修改)时间**  

lrwxrwxrwx 1 root root 4 **08-03 08:27** bexit -&gt; exit  

可通过touch修改创建时间 # touch exit  

把exit创建时间修改当前时间，文件还有最后访问时间，最后修改时间等属性。  

可以用ls其它参数显示出来。  

**第7字段：文件名**  

lrwxrwxrwx 1 root root 4 08-03 08:27 **bexit -&gt; exit**  

如果是符号链接，会有"-&gt;"符号，跟着它指向的文件名  

#### 常用功能  

\# ls  

\# ls -a  

\# ls -l  

\# ls -h  

\# ls -F //把文件按照类型归类，目录文件在末尾加上/、可执行文件在末尾加上\*、链接文件在末尾加上@  

\# ls [-aAdfFhilnrRSt] 文件名或目录名称..  

\# ls  

\# ls -l | grep ^d  //只列子目录  

\# ls -F | grep /\$  //只列子目录  
# ls -l | grep ^-   //只普通文件  

\# ls -l | grep ^l   //只连接文件  

#ls -l | wc -l //统计当前目录下的文件数  

\# ls -l | grep ^d | wc -l //统计目录个数  

#find -name Android.mk | wc -l //查找当前目录下Android.mk文件的个数  

dir/\*表示dir的子目录，但不包括本层的dir目录，如下：  

\# ls test1  

file1  file2  

\# ls test1/\*  

test1/file1  test1/file2  

**常用范例：**  

**例一：列出/home/peidachang文件夹下的所有文件和目录的详细资料**  

**命令**：ls&nbsp;-l&nbsp;-R&nbsp;/home/peidachang  

**命令**：ls&nbsp;-lR&nbsp;/home/peidachang  

两种形式执行的结果是完全一样的。另外，如果命令的操作对象位于当前目录中，可以直接对操作对象进行操作;如果不在当前目录则需要给出操作对象的完整路径、或者相对路径，例如上面的例子中，我的当前文件夹是peidachang文件夹，我想对home文件夹下的peidachang文件进行操作，我可以直接输入&nbsp;ls&nbsp;-lR&nbsp;peidachang，也可以用&nbsp;ls&nbsp;-lR&nbsp;/home/peidachang。  

**例二：列出当前目录中所有以“t”开头的目录的详细内容，可以使用如下命令：**  

**命令**：ls&nbsp;-l&nbsp;t\*  

可以查看当前目录下文件名以“t”开头的所有文件的信息。其实，在命令格式中，方括号内的内容都是可以省略的，对于命令ls而言，如果省略命令参数和操作对象，直接输入“&nbsp;ls&nbsp;”，则将会列出当前工作目录的内容清单。  

**例三：只列出文件下的子目录**  

[root@localhost&nbsp;opt]#&nbsp;ls&nbsp;-F&nbsp;/opt/soft&nbsp;|grep&nbsp;/\$  

jdk1.6.0\_16/  

subversion-1.6.1/  

tomcat6.0.32/  

列出&nbsp;/opt/soft&nbsp;文件下面的子目录详细情况  

[root@localhost&nbsp;opt]#&nbsp;&nbsp;ls&nbsp;-l&nbsp;/opt/soft&nbsp;|&nbsp;grep&nbsp;"^d"  

drwxr-xr-x&nbsp;10&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;09-17&nbsp;18:17&nbsp;jdk1.6.0\_16  

drwxr-xr-x&nbsp;16&nbsp;1016&nbsp;1016&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;10-11&nbsp;03:25&nbsp;subversion-1.6.1  

drwxr-xr-x&nbsp;&nbsp;9&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;2011-11-01&nbsp;tomcat6.0.32  

**例四**：列出目前工作目录下所有名称是s&nbsp;开头的文件，愈新的排愈后面，可以使用如下命令：  

[root@localhost&nbsp;opt]#&nbsp;ls&nbsp;-ltr&nbsp;s\*  

src:  

总计&nbsp;0  

script:  

总计&nbsp;0  

soft:  

总计&nbsp;350644  

drwxr-xr-x&nbsp;&nbsp;9&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;2011-11-01&nbsp;tomcat6.0.32  

-rwxr-xr-x&nbsp;&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;81871260&nbsp;09-17&nbsp;18:15&nbsp;jdk-6u16-linux-x64.bin  

drwxr-xr-x&nbsp;10&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;09-17&nbsp;18:17&nbsp;jdk1.6.0\_16  

-rw-r--r--&nbsp;&nbsp;1&nbsp;root&nbsp;root&nbsp;205831281&nbsp;09-17&nbsp;18:33&nbsp;apache-tomcat-6.0.32.tar.gz  

-rw-r--r--&nbsp;&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;5457684&nbsp;09-21&nbsp;00:23&nbsp;tomcat6.0.32.tar.gz  

-rw-r--r--&nbsp;&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4726179&nbsp;10-10&nbsp;11:08&nbsp;subversion-deps-1.6.1.tar.gz  

-rw-r--r--&nbsp;&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;7501026&nbsp;10-10&nbsp;11:08&nbsp;subversion-1.6.1.tar.gz  

drwxr-xr-x&nbsp;16&nbsp;1016&nbsp;1016&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;10-11&nbsp;03:25&nbsp;subversion-1.6.1  

**例五：列出目前工作目录下所有文件及目录;目录于名称后加"/",&nbsp;可执行档于名称后加"\*"**  

[root@localhost&nbsp;opt]#&nbsp;ls&nbsp;-AF  

log/&nbsp;&nbsp;script/&nbsp;&nbsp;soft/&nbsp;&nbsp;src/&nbsp;&nbsp;svndata/&nbsp;&nbsp;web/  

**例六：计算当前目录下的文件数和目录数**  

**命令：**  

ls&nbsp;-l&nbsp;\*&nbsp;|grep&nbsp;"^-"|wc&nbsp;-l&nbsp;---文件个数  

ls&nbsp;-l&nbsp;\*&nbsp;|grep&nbsp;"^d"|wc&nbsp;-l&nbsp;&nbsp;&nbsp;&nbsp;---目录个数  

**例七:&nbsp;在ls中列出文件的绝对路径**  

[root@localhost&nbsp;opt]#&nbsp;ls&nbsp;|&nbsp;sed&nbsp;"s:^:\`pwd\`/:"  

/opt/log  

/opt/script  

/opt/soft  

/opt/src  

/opt/svndata  

/opt/web  

**例九：列出当前目录下的所有文件(包括隐藏文件)的绝对路径，&nbsp;对目录不做递归**  

[root@localhost&nbsp;opt]#&nbsp;find&nbsp;\$PWD&nbsp;-maxdepth&nbsp;1&nbsp;|&nbsp;xargs&nbsp;ls&nbsp;-ld  

drwxr-xr-x&nbsp;8&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-11&nbsp;03:43&nbsp;/opt  

drwxr-xr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;2012-03-08&nbsp;/opt/log  

drwxr-xr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;2012-03-08&nbsp;/opt/script  

drwxr-xr-x&nbsp;5&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-11&nbsp;03:21&nbsp;/opt/soft  

drwxr-xr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;2012-03-08&nbsp;/opt/src  

drwxr-xr-x&nbsp;4&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-11&nbsp;05:22&nbsp;/opt/svndata  

drwxr-xr-x&nbsp;4&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-09&nbsp;00:45&nbsp;/opt/web  

**例十：递归列出当前目录下的所有文件(包括隐藏文件)的绝对路径**  

**命令**：&nbsp;find&nbsp;\$PWD&nbsp;|&nbsp;xargs&nbsp;ls&nbsp;-ld  

**例十一：指定文件时间输出格式**  

[root@localhost&nbsp;soft]#&nbsp;ls&nbsp;-tl&nbsp;--time-style=full-iso  

总计&nbsp;350644  

drwxr-xr-x&nbsp;16&nbsp;1016&nbsp;1016&nbsp;4096&nbsp;2012-10-11&nbsp;03:25:58.000000000&nbsp;+0800&nbsp;subversion-1.6.1  

[root@localhost&nbsp;soft]#&nbsp;ls&nbsp;-ctl&nbsp;--time-style=long-iso  

总计&nbsp;350644  

drwxr-xr-x&nbsp;16&nbsp;1016&nbsp;1016&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;2012-10-11&nbsp;03:25&nbsp;subversion-1.6.1  

**扩展：**  

**1.&nbsp;显示彩色目录列表**  

打开/etc/bashrc,&nbsp;加入如下一行:  

alias&nbsp;ls="ls&nbsp;--color"  

下次启动bash时就可以像在Slackware里那样显示彩色的目录列表了,&nbsp;其中颜色的含义如下:  

1.&nbsp;蓝色--&gt;目录  

2.&nbsp;绿色--&gt;可执行文件  

3.&nbsp;红色--&gt;压缩文件  

4.&nbsp;浅蓝色--&gt;链接文件  

5.&nbsp;灰色--&gt;其他文件  

### 1.Linux中shell输入ls命令后会系统会发生什么  

https://www.toutiao.com/i6778324105339863563/  

大家都用过Shell执行一些Linux命令  

在命令的背后，到底发生了什么呢，让我们来一起探索  

Shell执行主流程  

1.Printthe info of reminding 打印提示信息  

2.Waiting user for input(wait) 等待用户输入  

3.Acceptthe command 接受命令  

4.Interpret the command 解释命令  

5.Find it,execute it, if have the parameter, the command interprete it 找到该命令，执行命令，如果命令含有参数，输入的命令解释它  

6.Execute finished, back to the first step 执行完成，返回第一步  

![](images/c968e2f3d967c7ca676140e6c25c4fe2c68013f792aa3781048f4a83abd12ce6.jpg)  

shell的执行具体过程  

我们把情况分为四类  

**非内置命令和内置命令**  

内置命令会改变shell的参数，比如cd, echo，exit等。**内置命令实际上shell程序的一部分**，其中包含的是一些比较简单的linux系统命令，这些命令**由shell程序识别并在shell程序内部完成运行**。**通常在linux系统加载运行时shell就被加载并驻留在系统内存中**。**内置命令是写在bash源码里面的，其执行速度比外部命令快，因为内部命令shell不需要创建子进程**。  

非内置命令他不会改变shell的参数，比如ls。**非内置命令是linux系统中的实用程序部分**，因为实用程序的功能通常都比较强大，所以包含的程序量很大，**在系统加载时并不随系统一起被加载到内存中，而是在需要的时候才将其调入内存**。通常非内置命令的实体并不包含在shell中，但是其命令执行过程是由shell控制的。**shell程序管理非内置命令执行的路径查找、加载存放、控制命令的执行**。**非内置命令是在bash之外安装的，通常放在/bin、/usr/bin，/sbin、/usr/bin等下面**。  

**一般而言，which命令能够查到的命令都是非内置命令。还有type也可以判别内置和非内置命令。**  

**对于非内置命令，比如ls，它的执行过程如图：**  

![](images/285018ef78e288e4f7002b6cd3bfddddbe03f84ca5b3c280767381ca6e9a81e1.jpg)  

**对于非内置命令,父shell先exec一个子shell，然后子进程去执行bash的代码，从文本中一行一行的读取命令，然后再fork一个孙子进程去执行这些命令。**  

**source和”.”命令**  

先来看一个例子：  

![](images/006b1127464ea7f4c11ed7afd5679d3538163aaa9a4b442dcb2540da4b863bbd.jpg)  

会发生这样的现象是**因为”./test.sh”它是被fork出来的子shell执行的，所以不会影响到父shell**。**而”source”和”.”命令都是shell的内置命令，他会在当前shell下执行**。**source还有一个功能就是使得配置文件立即生效，不用重启直接source运行一下就生效**。  

**{}和()命令**  

{}和()都是成组命令，里面可以运行多条命令，但是他们的区别又是什么呢？  

可以看到**{}会让当前交互式shell去执行命令，而()会让子shell去执行命令**。  

解析  

bash的入口函数main()位于文件shell.c中  

intmain (argc, argv, env)  

int argc;     char \*\*argv, \*\*env;{    ....  

shell\_initialize ();    ....  

run\_startup\_files ();    ....    shell\_initialized = 1;  

/\* Read commands until exit condition. \*/  

reader\_loop ();  

exit\_shell (last\_command\_exit\_value);  

}  

main函数前部分主要做初始化工作，初始化完成之后，进入eval.c中的交互循环函数reader\_loop()(shell.c中799行)。该函数不断读取和执行命令，直到遇到EOF。  
此时函数调用关系为：main()–&gt;reader\_loop()。  

/\* Read and execute commands until EOF is reached.  This assumes that   the input source has already been initialized. \*/intreader\_loop (){    ....    if (read\_command () == 0)    {      ....    }    else if (current\_command = global\_command)    {      ....      execute\_command (current\_command);    }    ....    return (last\_command\_exit\_value);}  

reader\_loop()函数中调用read\_command()取得命令结构体global\_command，然后赋值给current\_command并交给execute\_command ()去执行。  

read\_command ()调用parse\_command ()，此时函数调用关系为：main()–&gt;reader\_loop()–&gt;read\_command()–&gt;parse\_command()  

/\* Read and parse a command, returning the status of the parse.  The command  is left in the globval variable GLOBAL\_COMMAND for use by reader\_loop.  This is where the shell timeout code is executed. \*/intread\_command (){    ....    result = parse\_command ();    ....    return (result);}..../\* Call the YACC-generated parser and return the status of the parse.  Input is read from the current input stream (bash\_input).  yyparse  leaves the parsed command in the global variable GLOBAL\_COMMAND.  This is where PROMPT\_COMMAND is executed. \*/intparse\_command (){    ....    r = yyparse ();    if (need\_here\_doc)      gather\_here\_documents ();    return (r);}  

parse\_command()调用y.tab.c中的yyparse ()函数，并使用函数gather\_here\_documents ()处理here document类型的输入重定向。  

yyparse ()由YACC通过parse.y生成，函数内使用大量的goto语句，可读性较差：  

intyyparse (){    ....    yychar = YYLEX;    ....    yytoken = YYTRANSLATE (yychar);    ....    yyn += yytoken;    ....    switch (yyn)    {      case 2:        {        global\_command = (yyvsp[(1) - (2)].command);        ....        }        break;      case 3:        {        global\_command = (COMMAND \*)NULL;        ....        }        break;      ....      case 6:        { (yyval.word\_list) = make\_word\_list ((yyvsp[(1) - (1)].word), (WORD\_LIST \*)NULL); }        break;      ....      default: break;    }    ....    return YYID (yyresult);}  

函数内调用yylex()(宏定义：#define YYLEX yylex ())来获得并计算出整型变量yyn的值，然后根据不同的yyn值获取具体的命令结构体。  

在函数yylex()内部，调用read\_token()获得各种类型的token并进一步调用read\_token\_word()获取具体的不同类型的单词结构WORD\_DESC。  

之后在yyparse()中，调用文件make\_cmd.c中各种函数，根据yylex()获得的各种token和word组装成具体command。  

此时的函数调用关系为：  

main()–&gt;reader\_loop()–&gt;read\_command()–&gt;parse\_command()–&gt;yyparse()–&gt;yylex()–&gt;read\_token()——&gt;read\_token\_word()————&gt;global\_command  

### file,识别文件类型、辨别文件的编码格式  

#### file命令用法  

\# file help.txt  

help.txt: UTF-8 Unicode text  

\# file test.c  

test.c: C source, ASCII text, with CRLF line terminators  

file命令可以获取多种文件类型，包括文本文件、脚本文件、源码文件、多媒体文件(音频视频)等。  

1)file是**通过读取文件头部内容，来获取文件类型**，比如BASH脚本文件以#!/bin/bash或Python脚本以#!/bin/python等，file读取其头部信息判断类型。？应该不是通过#!/bin/bash来判断的吧？  

2)file可以辨识的文件类型很多，文本文件、脚本文件、数据文件、多媒体文件等。  

3)在Window中，Windows系统对文件系统文件的标识是通过其扩展名来确定文件类型的。但是Windows上的程序自己也可以通过文件内容来判断文件内容类型。  

file命令判定文件类型的顺序:  

查询Device, Directory, Symbolic等特殊文件  

查询压缩文件  

查询tar文件  

基于Magic数据库文件的查询  

查询ASCII,UNICODE等类型的文本文件  

如果以上都不符合，则文件为二进制文件  

原理: file命令通过读取保存着各种文件特性的数据库信息和被判定文件进行匹配，数据库文件保存在/etc/magic、/usr/share/misc/file/magic或其他位置。  

file命令用来识别文件类型，也可用来辨别文件的编码格式。它是通过查看文件的头部信息来获取文件类型，而不是像Windows通过扩展名来确定文件类型的。  

格式：file [ -bchikLnNprsvz ] [ -f namefile ] [ -F separator ] [ -m magicfiles ] file ...  

常用选项：  



| 选项 | 描述 |  
| --- | --- |  
| -b | 列出文件辨识结果时，不显示文件名称。 |  
| -c | 详细显示指令执行过程，便于排错或分析程序执行的情形 |  
| -f | 列出文件中文件名的文件类型 |  
| -F | 使用指定分隔符号替换输出文件名后的默认的“：”分隔符。 |  
| -i | 输出mime类型的字符串 |  
| -L | 查看对应软链接对应文件的文件类型 |  
| -z | 尝试去解读压缩文件的内容 |  
| --help | 显示命令在线帮助 |  
| --version | 显示命令版本信息 |  



**1：查看file命令的帮助信息**  

[root@DB-Server \~]# file --help  

Usage: file [OPTION]... [FILE]...  

Determine file type of FILEs.  

-m, --magic-file LIST      use LIST as a colon-separated list of magic number files  

-z, --uncompress           try to look inside compressed files  

-b, --brief                do not prepend filenames to output lines  

-c, --checking-printout    print the parsed form of the magic file, use in conjunction with -m to debug a new magic file  

before installing it  

-f, --files-from FILE      read the filenames to be examined from FILE  

-F, --separator string     use string as separator instead of \`:'  

-i, --mime              output mime type strings  

-k, --keep-going           don't stop at the first match  

-L, --dereference          causes symlinks to be followed  

-n, --no-buffer            do not buffer output  

-N, --no-pad               do not pad output  

-p, --preserve-date        preserve access times on files  

-r, --raw                  don't translate unprintable chars to \ooo  

-s, --special-files        treat special (block/char devices) files as ordinary ones  

--help                 display this help and exit  

--version              output version information and exit  

当然你也可以使用 man file 获取更加详细的帮助文档信息。  

**2：查看文件类型**  

例如，如下所示，Temp.txt 文件类型为text，编码为UTF-8 Unicode  

[root@DB-Server \~]# file Temp.txt  

Temp.txt: UTF-8 Unicode text, with very long lines, with CRLF line terminators  

**3：不输出文件名称，只显示文件格式以及编码**  

通过下面两个命令对时，就可以清晰的了解参数-b的作用。  

[root@DB-Server \~]# file Temp.txt  

Temp.txt: UTF-8 Unicode text, with very long lines, with CRLF line terminators  

[root@DB-Server \~]# file -b Temp.txt  

UTF-8 Unicode text, with very long lines, with CRLF line terminators  

**4: 输出mime类型的字符串**  

[root@DB-Server \~]# file -i Temp.txt  

Temp.txt: text/plain; charset=utf-8  

**5: 查看文件中的文件名的文件类型**  

这个参数非常适合shell脚本去查找、判别某种文件类型的数据。  

[root@DB-Server \~]# cat &gt;test  

/root/install.log  

it is only one test file  

[2]+  Stopped   cat &gt; test  

[root@DB-Server \~]# file -f  test  

/root/install.log:  ASCII text  

it is only one test file: ERROR: cannot open \`it is only one test file' (No such file or directory)  

**5: 使用指定分隔符号替换输出文件名后的默认的“：”分隔符。**  

感觉这个参数很鸡肋！我搞明白这个参数的作用时，很是纳闷。  

[rootDB-Server\~]# file Temp. txt  
&nbsp;Temp.&nbsp;txt:&nbsp;UTF-8&nbsp;Unicode&nbsp;text,&nbsp;with&nbsp;very&nbsp;long&nbsp;lines,&nbsp;with&nbsp;CRLF&nbsp;line&nbsp;terminators  

[root@DB- Server \~]# file -F "-----" Temp. txt   
&nbsp;lemp.&nbsp;txt-----&nbsp;UTF-8&nbsp;Unicode&nbsp;text,&nbsp;with&nbsp;very&nbsp;long&nbsp;lines,&nbsp;with&nbsp;CRLF&nbsp;line&nbsp;terminators  

**6：尝试去解读压缩文件的内容**  

[root@DB-Server \~]# file -z Temp.txt.gz  

Temp.txt.gz: UTF-8 Unicode text, with very long lines, with CRLF line terminators (gzip compressed data, was "Temp.txt", from Unix, last modified: Tue Jun 24 00:34:15 2014)  

**7： 查看软链接对应文件的文件类型**  

如下所示，创建一个软链接sfile，然后分别用file 和带参数的file -L查看  

[root@DB-Server \~]# ln -s Temp.txt.gz sfile  

[root@DB-Server \~]# file sfile  

sfile: symbolic link to \`Temp.txt.gz'  

[root@DB-Server \~]# file -L sfile  

sfile: gzip compressed data, was "Temp.txt", from Unix, last modified: Tue Jun 24 00:34:15 2014  

显示文件类型：  

[root@localhost \~]# file install.log  

install.log: UTF-8 Unicode text  

[root@localhost \~]# file -b install.log      &lt;== 不显示文件名称  

UTF-8 Unicode text  

[root@localhost \~]# file -i install.log      &lt;== 显示MIME类别。  

install.log: text/plain; charset=utf-8  

[root@localhost \~]# file -b -i install.log  

text/plain; charset=utf-8  

显示符号链接的文件类型  

[root@localhost \~]# ls -l /var/mail  

lrwxrwxrwx 1 root root 10 08-13 00:11 /var/mail -&gt; spool/mail  

[root@localhost \~]# file /var/mail  

/var/mail: symbolic link to \`spool/mail'  

[root@localhost \~]# file -L /var/mail  

/var/mail: directory  

[root@localhost \~]# file /var/spool/mail  

/var/spool/mail: directory  

[root@localhost \~]# file -L /var/spool/mail  

/var/spool/mail: directory  

#### file命令在代码编译中的使用  

\$ file dhtest.c  

../crypto/dh/dhtest.c: C source, ASCII text  

\$ file dhtest.o //cygwin编译  

dhtest.o: Intel amd64 COFF object file, no line number info, not stripped, 15 sections, symbol offset=0x1fc6, 98 symbols  

\$ file dhtest.exe //cygwin编译  

dhtest.exe: PE32+ executable (console) x86-64, for MS Windows  

\$ file test.o //gcc编译  

test.o: ELF 64-bit LSB relocatable, x86-64, version 1 (SYSV), not stripped  

### [tree](http://www.cnblogs.com/peida/archive/2012/11/07/2758084.html),以树状图逐级列出目录的内容  

**\$ tree -d -L 2**  

**\$ tree -A -d -L 2**  //如果显示乱码，则加-A参数  

![](images/ee8c543fd9bd74fa85f479c74ce60ab2a96669795b93110f41bb099e3a8d7c83.jpg)  

tree|grep -v str过滤不想显示的内容：  

![](images/fa5becc7b0792533fac69732d31dcb74faa9e7880672d6c0294f84a4d88a6dd9.jpg)  

**tree--以树状图逐级列出目录的内容**  

1)tree -a 显示所有文件和目录(不加-a,则隐藏目录不显示)  

(2)tree -d 显示目录名称而非内容  

(3)tree -f 在每个文件或目录之前，显示完整的相对路径名称  

(4)tree -F 区分不同文件类型，在可执行文件/目录/Socket/符号连接/管道名称名称的后面加上"\*","/","=","@","|"号。  

(5)tree -r 以相反次序排列  

(6)tree -t 用文件和目录的更改时间排序  

(7)tree -L n 只显示 n 层目录 (n 为数字)  

(8)tree -dirsfirst 目录显示在前,文件显示在后  

(9)可以加的参数  

-A 使用ASNI绘图字符显示树状图而非以ASCII字符组合。  

-C 在文件和目录清单加上色彩，便于区分各种类型。  

-D 列出文件或目录的更改时间。  

-g 列出文件或目录的所属群组名称，没有对应的名称时，则显示群组识别码。  

-i 不以阶梯状列出文件或目录名称。  

-I 不显示符合范本样式的文件或目录名称。  

-l 如遇到性质为符号连接的目录，直接列出该连接所指向的原始目录。  

-n 不在文件和目录清单加上色彩。  

-N 直接列出文件和目录名称，包括控制字符。  

-p 列出权限标示。  

-P 只显示符合范本样式的文件或目录名称。  

-q 用"?"号取代控制字符，列出文件和目录名称。  

-s 列出文件或目录大小。  

usage: tree [-adfghilnpqrstuvxACDFNS] [-H baseHREF] [-T title ] [-L level [-R]]  

[-P pattern] [-I pattern] [-o filename] [--version] [--help] [--inodes]  

[--device] [--noreport] [--nolinks] [--dirsfirst] [--charset charset]  

[--filelimit #] [<directory list="">]  

-a            All files are listed.  

-d            List directories only.  

-l            Follow symbolic links like directories.  

-f            Print the full path prefix for each file.  

-i            Don't print indentation lines.  

-q            Print non-printable characters as '?'.  

-N            Print non-printable characters as is.  

-p            Print the protections for each file.  

-u            Displays file owner or UID number.  

-g            Displays file group owner or GID number.  

-s            Print the size in bytes of each file.  

-h            Print the size in a more human readable way.  

-D            Print the date of last modification.  

-F            Appends '/', '=', '\*', or '|' as per ls -F.  

-v            Sort files alphanumerically by version.  

-r            Sort files in reverse alphanumeric order.  

-t            Sort files by last modification time.  

-x            Stay on current filesystem only.  

-L level      Descend only level directories deep.  

-A            Print ANSI lines graphic indentation lines.  

-S            Print with ASCII graphics indentation lines.  

-n            Turn colorization off always (-C overrides).  

-C            Turn colorization on always.  

-P pattern    List only those files that match the pattern given.  

-I pattern    Do not list files that match the given pattern.  

-H baseHREF   Prints out HTML format with baseHREF as top directory.  

-T string     Replace the default HTML title and H1 header with string.  

-R            Rerun tree when max dir level reached.  

-o file       Output to file instead of stdout.  

--inodes      Print inode number of each file.  

--device      Print device ID number to which each file belongs.  

--noreport    Turn off file/directory count at end of tree listing.  

--nolinks     Turn off hyperlinks in HTML output.  

--dirsfirst   List directories before files.  

--charset X   Use charset X for HTML and indentation line output.  

--filelimit # Do not descend dirs with more than # files in them.  

有些工作在linux下完成就是比在windows下完成高效！  

windows和linux都有tree命令，主要功能是创建文件列表，将所有文件以树的形式列出来  

windows下的tree比较垃圾，只有两个参数，/F 是递归显示每个文件夹的名称；/A 是使用ASCII字符而不是扩展字符，感觉还不如不加/A 参数好。  

linux下的tree就比较强大了，但一般系统并不自带这个命令，需要手动下载安装：sudo apt-get install tree 。文件很小，只有31K，但功能可强大了！  

### [cd](http://www.cnblogs.com/peida/archive/2012/10/24/2736501.html),目录切换  

cd /usr/bin ,跳到/usr/bin/  

cd \~ ,跳到自己的home directory  

cd ,也是跳到当前用户的home directory  

cd ../.. ,跳到当前目录的上两层  

cd后不写目录名,那么作用就相当于cd \~  

. 代表当前目录  

.. 代表上一层目录  

\- 代表前一个工作目录。ubuntu下cd --(两横)和cd \~结果一样进入到用户home目录。  

\~ 代表"目前用户身份"所在的家目录  

\~account 代表 account 这个用户的家目录(account 是个账号名称)  

表示路径的系统环境变量  

[root@oldbody oldboy]# pwd     pwd命令从PWD这个变量中获取的  

/oldboy  

[root@oldbody oldboy]# cd /tmp/  

[root@oldbody tmp]# cd -       cd将从环境变量OLDPWD对应值获取路径名  

/oldboy  

[root@oldbody oldboy]# env | grep -i oldpwd  

OLDPWD=/tmp  

OLDPWD=/tmp  

[root@oldbody oldboy]#  

[root@oldbody oldboy]# cd -  

/tmp  

[root@oldbody tmp]# env | grep -i oldpwd   因为你在tmp目录下 所以你的环境变量OLDPWD=/oldboy 其中-i就是不区分大小写的  

OLDPWD=/oldboy  

[root@oldbody tmp]#  

[root@key \~]# cd /etc/sysconfig/  

[root@key sysconfig]# cd     不加任何参数 从环境变量HOME获取路径  

[root@key \~]# cd /etc/sysconfig/  

[root@key sysconfig]# cd \~    从环境变量HOME获取路径  

**例四：返回进入此目录之前所在的目录**  

[root@localhost&nbsp;soft]#&nbsp;pwd  
/opt/soft  
[root@localhost&nbsp;soft]#&nbsp;cd&nbsp;-  
/root  
#&nbsp;pwd  
/root  
#&nbsp;cd&nbsp;-  
/opt/soft  
[root@localhost&nbsp;soft]#  

**例五：把上个命令的参数作为cd参数使用：cd !\$。**  

[root@localhost&nbsp;soft]#&nbsp;cd&nbsp;!\$  
cd&nbsp;-  
/root  
#&nbsp;cd&nbsp;!\$  
cd&nbsp;-  
/opt/soft  
[root@localhost&nbsp;soft]#  

### [pwd](http://www.cnblogs.com/peida/archive/2012/10/24/2737730.html),查看当前工作目录  

用&nbsp;pwd&nbsp;命令查看默认工作目录的完整路径  

#&nbsp;pwd  

/root  

实例2：目录连接链接时，pwd&nbsp;-P&nbsp;显示出实际路径，而非使用连接(link)路径；  

选项：  

-L 目录连接链接时，输出连接路径  

-P 输出物理路径  

[root@localhost&nbsp;init.d]#&nbsp;pwd  

/etc/rc.d/init.d  

[root@localhost&nbsp;init.d]#&nbsp;/bin/pwd&nbsp;-P  

/etc/rc.d/init.d  

[root@localhost&nbsp;init.d]#&nbsp;/bin/pwd&nbsp;-L  

/etc/init.d  

实例3：当前目录被删除了，而pwd命令仍然显示那个目录  

[root@localhost&nbsp;init.d]#&nbsp;cd&nbsp;/opt/soft  

[root@localhost&nbsp;soft]#&nbsp;mkdir&nbsp;removed  

[root@localhost&nbsp;soft]#&nbsp;cd&nbsp;removed/  

[root@localhost&nbsp;removed]#&nbsp;pwd  

/opt/soft/removed  

[root@localhost&nbsp;removed]#&nbsp;rm&nbsp;../removed&nbsp;-rf  

[root@localhost&nbsp;removed]#&nbsp;pwd  

/opt/soft/removed  

[root@localhost&nbsp;removed]#&nbsp;pwd  

pwd:&nbsp;couldn't&nbsp;find&nbsp;directory&nbsp;entry&nbsp;in&nbsp;“..”&nbsp;with&nbsp;matching&nbsp;i-node  

[root@localhost&nbsp;removed]#&nbsp;cd  

#&nbsp;pwd  

/root  

### [mkdir,创建目录](http://www.cnblogs.com/peida/archive/2012/10/25/2738271.html)  

**mkdir [-p] dirName**   
linux中mkdir命令可以实现在指定位置创建文件夹或目录。要创建文件夹或目录的用户必须对所创建的文件夹的父文件夹具有写权限。并且，所创建的文件夹(目录)不能与其父目录(即父文件夹)中的文件名重名，即同一个目录下不能有同名的(区分大小写)。  

**mkdir [选项] [文件名] [-m, -p, -v, --help, --version]**  

-m 在创建文件夹的时候 设定文件夹的权限, 设定权限的方式类似 chmod 命令  

-p 如果文件存在,不报错 如果文件不存在,创建文件 补充[可以递归创建文件夹 例如 test/test]  

-v 为每个创建的目录打印一条消息 例如 mkdir -v test 则会显示 已创建目录’test’  

-z 设置每个创建目录的SELinux安全上下文 CTX [目前也不懂]  

--version 显示版本信息并退出  

实例  

mkdir testjava        //在当前目录下创建testjava文件夹  

mkdir dir1 dir2 dir3             //在当前文件夹下一次创建 dir1 dir2 dir3 文件夹  

mkdir -p test/test               //在当前目录下创建 test 文件夹 并在 新创建的test文件夹下再创建一个test文件夹  

mkdir -m 777 test                //在当前文件夹下创建test文件夹,并设置文件夹的权限为 777  

mkdir -v test                    //在当前的文件夹下创建test文件夹,系统会回复 “已创建目录’test’”  

mkdir /home/pi/test/mkdir\_test/javalinux           以绝对路径的方式创建javalinux文件夹  

mkdir -pv dir1/{dir2,dir3/{dir4,dir5}}      //简单创建项目的目录结构  

mkdir: 已创建目录 ‘dir1’  

mkdir: 已创建目录 ‘dir1/dir2’  

mkdir: 已创建目录 ‘dir1/dir3’  

mkdir: 已创建目录 ‘dir1/dir3/dir4’  

mkdir: 已创建目录 ‘dir1/dir3/dir5’  

mkdir -vp scf/{lib/,bin/,doc/{info,product},logs/{info,product},service/deploy/{info,product}}    //创建项目的目录结构  

mkdir: 已创建目录 “scf”  

mkdir: 已创建目录 “scf/lib”  

mkdir: 已创建目录 “scf/bin”  

mkdir: 已创建目录 “scf/doc”  

mkdir: 已创建目录 “scf/doc/info”  

mkdir: 已创建目录 “scf/doc/product”  

mkdir: 已创建目录 “scf/logs”  

mkdir: 已创建目录 “scf/logs/info”  

mkdir: 已创建目录 “scf/logs/product”  

mkdir: 已创建目录 “scf/service”  

mkdir: 已创建目录 “scf/service/deploy”  

mkdir: 已创建目录 “scf/service/deploy/info”  

mkdir: 已创建目录 “scf/service/deploy/product”  

**linux mkdir创建多个目录，多级目录**  

1. linux中创建多个目录  

mkdir java1 java2 java3    //在当前文件夹下一次创建 java1 java2 java3 文件夹  

2. linux中创建多级目录  

mkdir -p 一次性创建层级目录， 如果目录存在,则不做覆盖创建。  

mkdir -p aaa/bbb/ccc    //建立aaa/bbb/ccc这样的层级目录  

mkdir -p src/{a,b,c,d}/img        //建立目录src，其中含有4个文件夹a, b, c, d，且这4个文件都含有一个img文件夹  

mkdir -vp scf/{lib/,bin/,doc/{info,product},logs/{info,product},service/deploy/{info,product}} //创建项目的目录结构  

“scf”  

“scf/lib”  

“scf/bin”  

“scf/doc”  

“scf/doc/info”  

“scf/doc/product”  

“scf/logs”  

“scf/logs/info”  

“scf/logs/product”  

“scf/service”  

“scf/service/deploy”  

“scf/service/deploy/info”  

“scf/service/deploy/product”  

### [rm](http://www.cnblogs.com/peida/archive/2012/10/26/2740521.html),删除文件/目录  

\$ rm test.c  

\$ rm -i \*.c, 删除所有C文件；删除前逐一询问确认  

\$ rm -r Finished, 将Finished 子目录及子目录中所有文件删除  

**\$ rm -rfv Finished**  

只删除一个文件夹下面的子目录，(只删目录不删文件)  

find ./ -type d -exec rm -rf {} \  

怎么删除某个目录下所有文件？(包括目录和文件)  

如： aaa 目录下存放日志。我这样删除总是提示出错,rm /aaa/\*  

rm -rfv aaa  

这样是删除了aaa这个目录，我只想删除aaa目录下的所有文件  

cd aaa  

rm -rf \*  

OK，哈哈  

linux中**删除文件和目录**的命令：&nbsp;rm命令。该命令的功能为删除一个目录中的一个或多个文件或目录，它也可以将某个目录及其下的所有文件及子目录均删除。对于链接文件，只是删除了链接，原有文件均保持不变。  

rm是一个危险的命令，使用的时候要特别当心，尤其对于新手，否则整个系统就会毁在这个命令(比如在/(根目录)下执行rm&nbsp;\*&nbsp;-rf)。所以，我们在执行rm之前最好先确认一下在哪个目录，到底要删除什么东西，操作时保持高度清醒的头脑。  

**1．命令格式：**  

rm&nbsp;[选项]&nbsp;文件…  

**2．命令功能：**  

删除一个目录中的一个或多个文件或目录，如果没有使用-&nbsp;r选项，则rm不会删除目录。**如果使用&nbsp;rm&nbsp;来删除文件，通常仍可以将该文件恢复原状**。  

**3．命令参数：**  

-i,&nbsp;--interactive&nbsp;进行交互式删除，删除前逐一询问确认。  

-f,&nbsp;--force&nbsp;&nbsp;&nbsp;&nbsp;强制删除。即使原文件属性设为只读,亦直接删除,无需逐一确认。忽略不存在的文件，不给出提示。  

-r,&nbsp;-R,&nbsp;--recursive&nbsp;&nbsp;&nbsp;指示rm将参数中列出的全部目录和子目录均递归地删除。  

-v,&nbsp;--verbose&nbsp;&nbsp;&nbsp;&nbsp;显示执行过程(与cp命令一样)。  

--help&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;显示此帮助信息并退出  

--version&nbsp;&nbsp;输出版本信息并退出  

**4．命令实例：**  

**实例一：** 删除文件file，系统会先询问是否删除。  

root@localhost&nbsp;test1]#&nbsp;rm&nbsp;log.log  

rm：是否删除&nbsp;一般文件&nbsp;“log.log”?&nbsp;y  

**说明：** 输入rm&nbsp;log.log命令后，系统会询问是否删除，输入y后就会删除文件，不想删除则数据n。  

**实例二：** 强行删除file，系统不再提示。  

[root@localhost&nbsp;test1]#&nbsp;rm&nbsp;-f&nbsp;log1.log  

**实例三：** 删除任何.log文件；删除前逐一询问确认  

[root@localhost&nbsp;test1]#&nbsp;rm&nbsp;-i&nbsp;\*.log  

rm：是否删除&nbsp;一般文件&nbsp;“log1.log”?&nbsp;y  

rm：是否删除&nbsp;一般文件&nbsp;“log2.log”?&nbsp;y  

**实例四：** 将&nbsp;test1子目录及子目录中所有文件删除  

#&nbsp;rm&nbsp;-r&nbsp;test1  

rm：是否进入目录&nbsp;“test1”?&nbsp;y  

rm：是否删除&nbsp;一般文件&nbsp;“test1/log3.log”?&nbsp;y  

rm：是否删除&nbsp;目录&nbsp;“test1”?&nbsp;y  

**实例五：** rm&nbsp;-rf&nbsp;test2命令会将&nbsp;test2&nbsp;子目录及子目录中所有文件删除,并且不用一一确认  

#&nbsp;rm&nbsp;-rf&nbsp;test2  

**实例六：** 删除以&nbsp;-f&nbsp;开头的文件  

#&nbsp;rm&nbsp;--&nbsp;-f  

rm：是否删除&nbsp;一般空文件&nbsp;“-f”?&nbsp;y  

也可以使用下面的操作步骤:  

#&nbsp;rm&nbsp;./-f  

rm：是否删除&nbsp;一般空文件&nbsp;“./-f”?&nbsp;y  

**实例七：** 自定义回收站功能  

#&nbsp;myrm(){D=/tmp/\$(date&nbsp;+%Y%m%d%H%M%S);&nbsp;mkdir&nbsp;-p&nbsp;\$D;&nbsp;mv&nbsp;"\$@"&nbsp;\$D&nbsp;&amp;&amp;&nbsp;echo&nbsp;"moved&nbsp;to&nbsp;\$D&nbsp;ok";&nbsp;}  

#&nbsp;alias&nbsp;rm='myrm'  

#&nbsp;touch&nbsp;1.log&nbsp;2.log&nbsp;3.log  

#&nbsp;ll  

总计&nbsp;16  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-26&nbsp;15:08&nbsp;1.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-26&nbsp;15:08&nbsp;2.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-26&nbsp;15:08&nbsp;3.log  

drwxr-xr-x&nbsp;7&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-25&nbsp;18:07&nbsp;scf  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-25&nbsp;17:46&nbsp;test3  

drwxr-xr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-25&nbsp;17:56&nbsp;test4  

drwxr-xr-x&nbsp;3&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-25&nbsp;17:56&nbsp;test5  

#&nbsp;rm&nbsp;[123].log  

moved&nbsp;to&nbsp;/tmp/20121026150901&nbsp;ok  

#&nbsp;ll  

总计&nbsp;16drwxr-xr-x&nbsp;7&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-25&nbsp;18:07&nbsp;scf  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-25&nbsp;17:46&nbsp;test3  

drwxr-xr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-25&nbsp;17:56&nbsp;test4  

drwxr-xr-x&nbsp;3&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-25&nbsp;17:56&nbsp;test5  

#&nbsp;ls&nbsp;/tmp/20121026150901/  

1.log&nbsp;&nbsp;2.log&nbsp;&nbsp;3.log  

#  

**说明**：上面的操作过程模拟了回收站的效果，即删除文件的时候只是把文件放到一个临时目录中，这样在需要的时候还可以恢复过来。 参考资料：[http://codingstandards.iteye.com/blog/983531](http://codingstandards.iteye.com/blog/983531)  

### [rmdir,删除空的目录](http://www.cnblogs.com/peida/archive/2012/10/27/2742076.html)  

使用方式： rmdir [-p] dirName  

说明： 删除**空的**目录。如果被删目录下还有文件或文件夹，是不能删除的。  

参数： -p,递归删除目录，当子目录删除后其父目录为空时，也一同被删除。如果整个路径被删除或者由于某种原因保留部分路径，则系统在标准输出上显示相应的信息。  

-v,&nbsp;--verbose&nbsp;&nbsp;显示指令执行过程  

rmdir AAA, 将工作目录下名为AAA 的子目录删除。  

rmdir -p BBB/Test, 在工作目录下的BBB 目录中,删除名为Test 的子目录。若Test 删除后,BBB 目录成为空目录,则BBB 亦予删除。  

注意，rm - r dir命令可代替rmdir，但是有很大危险性。删除某目录时也必须具有对父目录的写权限。  

使用rmdir删除空目录  

[root@master dir]# rmdir dir  

删除subdir的时候，如果上层目录dir也是空的话，则也一并将其删除  

1: [root@master dir]# mkdir -p dir/subdir  

2: [root@master dir]# rmdir -p dir/subdir  

特殊说明  

1)rmdir**只能删除空目录**，如果要删除的目录里有任何东西，比如文件目录等，都会报错“非空目录“  

如下，我们要删除dir时候，因为dir下有subdir，所以报”Directory not empty“的Error  

1: [root@master dir]# mkdir dir  

2: [root@master dir]# mkdir dir/subdir  

3: [root@master dir]# rmdir dir  

4: rmdir: dir: Directory not empty  

2)使用rm –r 删除非空目录  

1: [root@master dir]# mkdir dir  

2: [root@master dir]# cp 1 dir  

3: [root@master dir]# rm -fr dir  

3)在实际的应用环境中，因为rmdir的非空目录的限制，几乎不会用到rmdir。需要特别强调的是rm\* 操作会删除文件，删除有风险，操作需谨慎。  

### rm删除文件如何恢复  

Linux系统没有回收站，rm删除就永远找不到了，特别是不要用 rm -rf 这个指令，删除的时候，最好用绝对路径，同时带-i的参数进行提醒，比较保险。那么如果真的删除了，可以用下面的步骤去尝试恢复文件。  

1. 使用lsof命令查看当前是否有进程打开删除的文件  

lsof | grep /root/selenium/Spider/MySql.Data.dll       //查看进程中调用删除的dll文件  

lsof | grep diamon      //查看进程中调用删除的diamon文件  

sh  8455   root  255r   REG  253,0  173  764298 /tmp/diamon.sh (deleted)  

//从上面的输出可以看到，进程8455正在以只读的方式打开这个文件，打开的文件描述符为255，同时文件diamon.sh被标记删除,然后查看文件" /proc/8455/fd/255"  

2. 查看是否存在恢复数据  

cat /proc/13067/fd/86       // 13067 打开MySql.Data.dll进程ID，86文件描述符  

cat /proc/8455/fd/255         //查看只读的diamon数据  

3. 使用I/O重定向恢复文件  

cat /proc/23778/fd/86 &gt; /root/selenium/Spider/MySql.Data.dll         //恢复删除的MySql.Data.dll  

cat /proc/8455/fd/255 &gt; /tmp/diamon.sh       //恢复删除的diamon.sh  

在Linux系统中，每个运行中的程序都有一个宿主进程彼此隔离，以/proc/进程号来体现(Linux本质上就是一个文件系统)，比如：ls -l /proc/13067 查看进程PID为13067的进程信息；当程序运行时，操作系统会专门开辟一块内存区域，提供给当前进程使用，对于依赖的文件，操作系统会发放一个文件描述符，以便读写文件，当我们执行 rm -f 删除文件时，其实只是删除了文件的目录索引节点，对于文件系统不可见，但是对于打开它的进程依然可见，即仍然可以使用先前发放的文件描述符读写文件，正是利用这样的原理，所以我们可以使用I/O重定向的方式来恢复文件。  

### [cp](http://www.cnblogs.com/peida/archive/2012/10/29/2744185.html),复制文件/目录  

#### 基础  

**格式：cp source destination**  

cp /shiyan/file1 /chengxu/  

cp /shiyan/file1 /chengxu/file2 //如果不想改名，可以把file2省略cp /shiyan/file1 /chengxu/或cp /shiyan/file1 /chengxu/**.**  

cp \*.c test //将所有的c文件复制到test目录中。  

#### 1.目录的复制--注意：容易犯错  

**复制整个目录**  

#&nbsp;mkdir test1 test2  

#&nbsp;echo hallo &gt; test1/file1  

#&nbsp;echo hallo2 &gt; test1/file2  

\# ls -Al | grep ^d  

drwxrwxrwx 1 root root     0 Jul  4 00:30 test1  

drwxrwxrwx 1 root root     0 Jul  4 00:33 test2  

**目标目录不存在时**  

#&nbsp;cp&nbsp;-a&nbsp;test1&nbsp;test3 //创建了一个新的目录test3  

\# ls test3  

file1  file2  

**目标目录存在时**  

\# ls test2  

\# cp -a test1 test2  

\# ls test2  

test1            // --在test2目录下创建了一个新目录test1  

\# ls test2/test1/  

file1  file2  

**目标目录存在和不存在，复制的结果是不一样的**。**如果目标目录不存在，会新建一个与源目录同名的目录，然后将源目录下的内容复制到新建目录下**；**如果目标目录存在，会在目标目录下新建一个与源目录同名的目录，然后将源目录下的内容复制到新建子目录下**。--**结论:复制目录时，不管目标目录是否存在，都会新建一个目录用来存放源目录下的文件**。  

**如果不希望在复制时新建目录**，**那么应该使用cp -r test1/\* test2或cp -r test1/. test2**。  

\# cp -r test1/\* test2  

\# ls test2  

file1  file2              // --并没有新建目录，只是将源目录下内容复制到目的目录  

**常犯的错误**  

**将\~/dev/test/目录下的文件复制到\~/work/test/目录**  

有两个目录，\~/work/test/、\~/dev/test/，两个目录下的文件是一样的，  

\# cd \~/work/test/  

\# ls -l  

-rwxrwx---+ 1 dukang None 6 7月  10 23:46 file1  

-rwxrwx---+ 1 dukang None 6 7月  10 23:46 file2  

\# cd \~/dev/test/  

\# ls -l  

-rwxrwx---+ 1 dukang None 6 10月 22 21:36 file1  

-rwxrwx---+ 1 dukang None 6 10月 22 21:36 file2  

\~/dev/test/目录下的文件做了修改，想拷贝到\~/work/test/目录。使用了如下命令，  

\# cp -arf \~/dev/test/ \~/work/test/  

\# cd \~/work/test/  

\# ls -l  

-rwxrwx---+ 1 dukang None 6 7月  10 23:46 file1  

-rwxrwx---+ 1 dukang None 6 7月  10 23:46 file2  

drwxrwx---+ 1 dukang None 0 10月 22 21:40 test  

**结果并没有将文件从\~/dev/test/目录复制到\~/work/test/目录**，\~/work/test/file1、file2的时间戳并没有变化。  

**而是\~/work/test/目录下多了一个test的目录**，这个目录下的内容正是\~/dev/test/目录下的内容。  

\# ls -l \~/work/test/test  

-rwxrwx---+ 1 dukang None 6 10月 22 21:36 file1  

-rwxrwx---+ 1 dukang None 6 10月 22 21:36 file2  

**正确的做法是：**  

\# cp -arf \~/dev/test/\* \~/work/test/ 或 # cp -arf \~/dev/test/**.** \~/work/test/  

\# ls -l \~/work/test/  

-rwxrwx---+ 1 dukang None 6 10月 22 21:36 file1  

-rwxrwx---+ 1 dukang None 6 10月 22 21:36 file2  

#### 1.复制目录和复制目录下的文件，是不一样的  

**复制目录和复制目录下的文件，是不一样的：**  

**复制目录一定会在目标路径新建一个与源目录同名的目录，然后将源目录下的文件复制到这个新建目录下；**  

**而复制目录下的文件，并不会在目标路径新建目录，只会将源目录下的文件复制到目标目录。如果目标目录已有同名文件则覆盖。**  

**cp -arf \~/dev/test/\* \~/work/test/是复制目录，**  

**cp -arf \~/dev/test/\* \~/work/test/或cp -arf \~/dev/test/. \~/work/test/是复制目录下的文件。**  

一个问题：已有两个目录，/test/dir/subdir和/test/newdir/subdir，cp -arf /test/newdir /test/dir是否会覆盖/test/dir/subdir目录下存在、而/test/newdir/subdir目录下不存在的文件吗？  

答案：不会。复制目录，一定会在目标路径新建一个同名目录，用来保存源目录下的文件。cp -arf /test/newdir /test/dir会在/test/dir/subdir目录下新建了一个subdir目录、并将源目录下的内容复制过来，整个目录结构是/test/dir/subdir/subdir。  

#### 1.拷贝整个目录下所有文件  

如何在Linux下拷贝一个目录呢？这好像是再简单不过的问题了。  

\$ cp -r /home/usera/\* /mnt/temp  

但是这样有一个问题，/home/usera下的**隐藏文件都不会被拷贝**，子目录下的隐藏文件倒是会的。  

那如何才是正确的方法呢？有人说用-a选项，有人说用find加管道。其实没这么复杂，只需要**用“.”当前目录代替“\*”** 就可以了：\$ cp -r /home/usera/**.** /mnt/temp。  

其他选项：  

\$ cp -arf /home/usera/. /mnt/temp  

\$ cp -arfv /home/usera/. /mnt/temp  

/home/usera/目录下所有文件(包括隐藏文件、子目录)全部复制到当前目录的/mnt/temp目录下。  

\$ cp -aruv /home/usera/. /mnt/temp  

\$ cp -aruvf /home/usera/. /mnt/temp  

#### cp命令详解  

#&nbsp;cp&nbsp;[-adfilprsu]&nbsp;来源档(source)&nbsp;目的档(destination)  
#&nbsp;cp&nbsp;[options]&nbsp;source1&nbsp;source2&nbsp;source3&nbsp;....&nbsp;directory  

功能: 复制文件或目录。将一个文件拷贝至另一文件,或将数个文件拷贝至另一目录。  

-a 或 --archive   尽可能将文件状态、权限等资料都照原状予以复制。效果和同时指定"**-dpR**"参数相同。  

-b 或 --backup   删除、覆盖目的文件先备份，备份的文件或目录亦建立为符号链接，并指向源文件或目录  

链接的源文件或目录。假如没有加上这个参数，在复制过程中若遇到符号链接，则会直接复制源文件或目录。  

--copy-contents   在递归处理是复制特殊文件内容  

-d&nbsp;&nbsp;   若来源文件为连结文件的属性(link&nbsp;file)，则复制连结文件属性而非文件本身,等于--no-dereference --preserve=links  

-i 或 --interactive 覆盖文件之前先询问用户。  

-f 或 --force    强行复制文件或目录，不论目的文件或目录是否已经存在，不会询问用户。若目的地已经有  

相同档名的文件存在,则**在复制前先予以删除再行复制**。  

-l 或 --link     对源文件建立硬链接&nbsp;(hard&nbsp;link)，而非复制文件本身。  

-n, --no-clobber   不要覆盖已存在的文件(使前面的 -i 选项失效)  

-p 或 --preserve 保留源文件或目录的属性，包括所有者、所属组、权限与时间。  

-P 或 --parents  保留源文件或目录的路径，此路径可以是绝对路径或相对路径，且目的目录必须已经存在。  

-r    **递归**持续复制，用于目录的复制行为。将指定目录下的文件与子目录一并处理。若源文件为目录的形态，  

不属于目录或符号链接，则一律**视为普通文件处理**。  

-R或--recursive   **递归**处理，将指定目录下的文件及子目录一并处理。  

-s或--symbolic-link  对源文件建立符号链接&nbsp;(symbolic&nbsp;link，亦即『快捷方式』文件)，而非复制文件。  

-S &lt;备份字尾字符串&gt;或--suffix=&lt;备份字尾字符串&gt; 用"-b"参数备份目的文件后，备份文件的字尾会被加上一  

个备份字符串。默认的备份字尾符串是符号"\~"。  

-u或--update  只在源文件的修改时间(modification time)较目的文件更新时，或是名称相互对应的目的文件  

并不存在，才复制文件。  

-v或--verbose  显示执行过程。(打印出执行过程中复制的每一个文件名)  

-V &lt;备份方式&gt;或--version-control=&lt;备份方式&gt;  指定当备份文件时，备份文件名的命名方式，有以下3种:  

1.numbered或t, 将使用备份编号，会在字尾加上\~1\~字符串，其数字编号依次递增  

2.simple或never 将使用简单备份，默认的备份字尾字符串是\~, 也可通过-S来指定  

3.existing或nil将使用当前方式，程序会先检查是否存在着备份编号，若有则采用备份编号，若无则采用简单备份。  

-x或--one-file-system  复制的文件或目录存放的文件系统，必须与cp指令执行时所处的文件系统相同，否则不复制，亦不处理位于其他分区的文件。  

--help  显示在线帮助。  

--sparse=&lt;使用时机&gt; 设置保存希疏文件的时机。  

--version  显示版本。  

最后需要注意的，如果来源档有**两个**以上，则最后一个目的文件一定要是『目录』才行！  

cp指令用于复制文件或目录，如同时指定两个以上的文件或目录，且最后的目的地是一个已经存在的目录，则它会把前面指定的所有文件或目录复制到此目录中。若同时指定多个文件或目录，而最后的目的地并非一个已存在的目录，则会出现错误信息。  

**示例**  

cp -uv file1 file2 //只有源文件较目的文件的修改时间新时，才复制文件(这个不错)  

cp file1 file2 //将文件file1复制成文件file2   
cp -i file1 file2 //采用交互方式将文件file1复制成文件file2  

cp -f file1 file2 //将文件file1复制成file2，如果目的文件已经存在，那么强制复制  

cp -R file1 file2 //将目录dir1复制成目录dir2  

cp -R file1 file2 file3 dir1 dir2 //同时将文件file1、file2、file3与目录dir1复制到dir2  

cp -p a.txt tmp/ //复制时保留文件属性  

cp -P&nbsp; /var/tmp/a.txt&nbsp; ./temp/ //复制时保留文件的目录结构  

cp -b a.txt tmp/ //复制时产生备份文件  

cp -b -V t&nbsp;&nbsp; a.txt /tmp&nbsp;&nbsp;//复制时产生备份文件，尾标 \~1\~格式  

cp -b -S \_bak a.txt /tmp //指定备份文件尾标  

范例一：将家目录下的 .bashrc 复制到 /tmp 下，并更名为 bashrc  

#&nbsp;cd&nbsp;/tmp  
[root@linux&nbsp;tmp]#&nbsp;cp&nbsp;\~/.bashrc&nbsp;bashrc  
[root@linux&nbsp;tmp]#&nbsp;cp&nbsp;-i&nbsp;\~/.bashrc&nbsp;bashrc  

cp: overwrite \`basrhc'? n  
重复作两次动作，由于 /tmp 底下已经存在 bashrc 了，加上 -i 参数，  
则在覆盖前会询问使用者是否确定！可以按下 n 或者 y 呢！  
但是，反过来说，如果不想要询问时，则加上-f这个参数来强制直接覆盖！  

范例二：将/var/log/wtmp 复制到 /tmp 底下  

[root@linux&nbsp;tmp]#&nbsp;cp&nbsp;/var/log/wtmp&nbsp;.&nbsp;&lt;==想要复制到当前的目录，最后的&nbsp;.&nbsp;不要忘  

注意到了吗？**在不加任何参数的情况下，文件的所属者会改变，连权限也跟着改变了**～  
这是个很重要的特性！要注意喔！还有，连文件建立的时间也不一样了！  
**如果您想要将文件的所有特性都一起复制过来，可以加上-a。**  

 在没有带-a参数时，两个文件的时间是不一样的。在带了-a参数时，两个文件的时间是一致的。  

范例三：复制/etc/目录下的所有内容到 /tmp底下  

[root@linux&nbsp;tmp]#&nbsp;cp&nbsp;/etc/&nbsp;/tmp  
cp:&nbsp;omitting&nbsp;directory&nbsp;\`/etc'&nbsp;&nbsp;&nbsp;&nbsp;&lt;==&nbsp;如果是目录，不能直接复制，要加上&nbsp;**-r**&nbsp;的参数  
[root@linux&nbsp;tmp]#&nbsp;cp&nbsp;-r&nbsp;/etc/&nbsp;/tmp  

还是要再次的强调喔！ -r是可以复制目录，但是，文件与目录的**权限会被改变**～  
所以，也可以利用 cp -a /etc /tmp 来下达指令喔！  

范例四：将范例一复制的 bashrc 建立一个连结档 (symbolic link)  

[root@linux&nbsp;tmp]#&nbsp;cp&nbsp;-s&nbsp;bashrc&nbsp;bashrc\_slink  
[root@linux&nbsp;tmp]#&nbsp;cp&nbsp;-l&nbsp;bashrc&nbsp;bashrc\_hlink  

那个 bashrc\_slink 是由 -s 的参数造成的，建立的是一个『快捷方式』，  
所以您会看到在文件的最右边，会显示这个文件是『连结』到哪里去的！  
至于那个bashrc\_hlink有趣了！建立了这个文件之后，bashrc与bashrc\_hlink   
所有的参数都一样，只是，第二栏的 link 数改变成为 2 了～而不是原本的 1 喔！  
这两种连结的方式的异同，我们会在下一章里面进行介绍的！  

范例五：若 \~/.bashrc 比 /tmp/bashrc 新才复制过来  

[root@linux&nbsp;tmp]#&nbsp;cp&nbsp;-u&nbsp;\~/.bashrc&nbsp;/tmp/bashrc  

这个 -u 的特性，是在目标文件与来源文件有差异时，才会复制的。  
所以，比较常被用于『备份』的工作当中喔！ ^\_^  

范例六：将家目录的 .bashrc 及 .bash\_history 复制到 /tmp 底下  

[root@linux&nbsp;tmp]#&nbsp;cp&nbsp;\~/.bashrc&nbsp;\~/.bash\_history&nbsp;/tmp  

可以将多个数据一次复制到同一个目录去！  

范例七：将范例四造成的 bashrc\_slink 复制成为 bashrc\_slink\_2  
[root@linux tmp]# cp bashrc\_slink bashrc\_slink\_2  
[root@linux tmp]# ls -l bashrc\_slink\*  
lrwxrwxrwx&nbsp;&nbsp; 1 root root&nbsp;&nbsp;&nbsp; 6 Jul 18 22:31 bashrc\_slink -&gt; bashrc  
-rw-r--r--&nbsp;&nbsp; 1 root root 395 Jul 18 22:48 bashrc\_slink\_2  
这个例子也是很有趣喔！原本复制的是连结档，但是却将连结档的实际文件复制过来了  
也就是说，**如果没有加上任何参数时，复制的是源文件，而非连结文件的属性**！  
若要复制连结文件的属性，就得要使用 -d 或者 -a 的参数了！  

**注意：**  

当复制的对象是“目录(即文件夹)”时，一定记得加参数-r。  

这个 cp 的功能很多，而由于我们常常在进行一些数据的复制，所以也会常常用到这个指令的。一般来说，我们如果去复制别人的数据(当然，该文件您必须要有 read 的权限才行啊！^\_^) 时， 总是希望复制到的数据最后是我们自己的，所以，在预设的条件中， **cp的来源档与目的档的权限是不同的，目的档的拥有者通常会是指令操作者本身。** 举例来说， 上面的范例二中，由于我是 root 的身份，因此复制过来的文件拥有者与群组就改变成为 root 所有了！ 这样说，可以明白吗？！ ^\_^  

由于具有这个特性，因此，当我们在进行备份的时候，某些需要特别注意的特殊权限文件，例如密码文件 (/etc/shadow) 以及一些设定档，就不能直接以 cp 来复制，而必须要加上-a或者是-p等等可以完整复制文件权限的参数才行！另外，如果您想要复制文件给其它的使用者，也必须要注意到文件的权限(包含读、写、执行以及文件拥有者等等)， 否则，其它人还是无法针对您给予的文件进行修订的动作喔！注意注意！  

至于上面的范例当中，第四个范例是最有趣的，使用 -l 及 -s 都会建立所谓的连结档 (link file)， 但是这两种连结档确有不一样的展现情况。这是怎么一回事啊？ 那个 -l 就是所谓的 hard link ，至于 -s 则是 symbolic link ，鸟哥这里先不介绍， 因为这个涉及 i-node 的相关知识，我们还没有介绍到，下一章再来讨论这个 link 的问题喔！ 总之，由于 cp 有种种的文件属性与权限的特性，所以，在复制时，您必须要清楚的了解到：&nbsp;  
• 是否需要完整的保留来源文件的信息？&nbsp;  
• 来源文件是否为连结档 (symbolic link file)？&nbsp;  
• 来源档是否为特殊的文件，例如 FIFO, socket 等？&nbsp;  
• 来源文件是否为目录？  

**实例四：复制的&nbsp;log.log&nbsp;建立一个连结档&nbsp;log\_link.log**  

&nbsp;cp&nbsp;-s&nbsp;log.log&nbsp;log\_link.log  

&nbsp;ll  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;10-28&nbsp;15:18&nbsp;log\_link.log&nbsp;-&gt;&nbsp;log.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-28&nbsp;14:48&nbsp;log.log  

**说明：** 那个&nbsp;log\_link.log&nbsp;是由&nbsp;-s&nbsp;的参数造成的，建立的是一个『快捷方式』，所以您会看到在文件的最右边，会显示这个文件是『连结』到哪里去的！  

#### cp -r和-R的区别  

**推荐使用-R。-a等效于"-dpR"推荐使用。**  

-a或--archive，尽可能将文件状态、权限等资料都照原状予以复制。效果和同时指定"**-dpR**"参数相同。  

-r Copies file hierarchies under the file or directory specified by the SourceFile or SourceDirectory parameter (recursive copy). The -r flag processes special files in the same manner as regular files.  

-R Copies file hierarchies under the regular files and directories from the directory specified by the SourceFile or SourceDirectory parameter to the directory specified by the TargetDirectory parameter. Special file types, such as first-in, first-out (FIFO) files and block and character device files, are re-created instead of copied.Symbolic links are followed unless the -h flag is specified. (The -R flag is preferred to the -r flag.)  

cp -r 会把所有source当作普通文件(regular文件)；  

cp -R 对特殊文件(管道文件，块设备文件，字符设备文件)会进行创建操作，而不是拷贝。  

APPLICATION USAGE   [https://pubs.opengroup.org/onlinepubs/009695399/utilities/cp.html](https://pubs.opengroup.org/onlinepubs/009695399/utilities/cp.html)  

The difference between&nbsp;<strong>-R</strong>&nbsp;and&nbsp;<strong>-r</strong>&nbsp;is in the treatment by&nbsp;<em>cp</em>&nbsp;of file types other than regular and directory. The original&nbsp;<strong>-r</strong>&nbsp;flag, for historic reasons, does not handle special files any differently from regular files, but always reads the file and copies its contents. This has obvious problems in the presence of special file types; for example, character devices, FIFOs, and sockets. The&nbsp;<strong>-R</strong>&nbsp;option is intended to <strong>recreate</strong> the file hierarchy and the&nbsp;<strong>-r</strong>&nbsp;option supports historical practice. It was anticipated that a future version of this volume of IEEE&nbsp;Std&nbsp;1003.1-2001 would <strong>deprecate</strong> the&nbsp;<strong>-r</strong>&nbsp;option, and for that reason, there has been no attempt to fix its behavior with respect to FIFOs or other file types where copying the file is clearly wrong. However, some implementations support&nbsp;<strong>-r</strong>&nbsp;with the same abilities as the&nbsp;<strong>-R</strong>&nbsp;defined in this volume of IEEE&nbsp;Std&nbsp;1003.1-2001. To accommodate them as well as systems that do not, the differences between&nbsp;<strong>-r</strong>&nbsp;and&nbsp;<strong>-R</strong>&nbsp;are implementation-defined. Implementations may make them identical. The&nbsp;<strong>-r</strong>&nbsp;option is marked <strong>obsolescent</strong>.  

The set-user-ID and set-group-ID bits are explicitly cleared when files are created. This is to prevent users from creating programs that are set-user-ID or set-group-ID to them when copying files or to make set-user-ID or set-group-ID files accessible to new groups of users. For example, if a file is set-user-ID and the copy has a different group ID than the source, a new group of users has execute permission to a set-user-ID program than did previously. In particular, this is a problem for superusers copying users' trees.  

FUTURE DIRECTIONS  

The&nbsp;**-r**&nbsp;option may be removed; use&nbsp;**-R**&nbsp;instead.  

-r -R的在有的系统上意义不同，在有的系统上是一样的、没有区别。在Ubuntu18上-r -R是一样的，如下cp help。  

#### cp help  

\# cp --help  

Usage: cp [OPTION]... [-T] SOURCE DEST  

or:  cp [OPTION]... SOURCE... DIRECTORY  

or:  cp [OPTION]... -t DIRECTORY SOURCE...  

Copy SOURCE to DEST, or multiple SOURCE(s) to DIRECTORY.  

Mandatory arguments to long options are mandatory for short options too.  

-a, --archive                same as -dR --preserve=all  

--attributes-only        don't copy the file data, just the attributes  

--backup[=CONTROL]       make a backup of each existing destination file  

-b                           like --backup but does not accept an argument  

--copy-contents          copy contents of special files when recursive  

-d                           same as --no-dereference --preserve=links  

-f, --force                  if an existing destination file cannot be  

opened, remove it and try again (this option  

is ignored when the -n option is also used)  

-i, --interactive            prompt before overwrite (overrides a previous -n  

option)  

-H                           follow command-line symbolic links in SOURCE  

-l, --link                   hard link files instead of copying  

-L, --dereference            always follow symbolic links in SOURCE  

-n, --no-clobber             do not overwrite an existing file (overrides  

a previous -i option)  

-P, --no-dereference         never follow symbolic links in SOURCE  

-p                           same as --preserve=mode,ownership,timestamps  

--preserve[=ATTR\_LIST]   preserve the specified attributes (default:  

mode,ownership,timestamps), if possible  

additional attributes: context, links, xattr,  

all  

--no-preserve=ATTR\_LIST  don't preserve the specified attributes  

--parents                use full source file name under DIRECTORY  

-R, -r, --recursive          copy directories recursively  

--reflink[=WHEN]         control clone/CoW copies. See below  

--remove-destination     remove each existing destination file before  

attempting to open it (contrast with --force)  

--sparse=WHEN            control creation of sparse files. See below  

--strip-trailing-slashes  remove any trailing slashes from each SOURCE  

argument  

-s, --symbolic-link          make symbolic links instead of copying  

-S, --suffix=SUFFIX          override the usual backup suffix  

-t, --target-directory=DIRECTORY  copy all SOURCE arguments into DIRECTORY  

-T, --no-target-directory    treat DEST as a normal file  

-u, --update                 copy only when the SOURCE file is newer  

than the destination file or when the  

destination file is missing  

-v, --verbose                explain what is being done  

-x, --one-file-system        stay on this file system  

-Z                           set SELinux security context of destination  

file to default type  

--context[=CTX]          like -Z, or if CTX is specified then set the  

SELinux or SMACK security context to CTX  

--help     display this help and exit  

--version  output version information and exit  

By default, sparse SOURCE files are detected by a crude heuristic and the  

corresponding DEST file is made sparse as well.  That is the behavior  

selected by --sparse=auto.  Specify --sparse=always to create a sparse DEST  

file whenever the SOURCE file contains a long enough sequence of zero bytes.  

Use --sparse=never to inhibit creation of sparse files.  

When --reflink[=always] is specified, perform a lightweight copy, where the  

data blocks are copied only when modified.  If this is not possible the copy  

fails, or if --reflink=auto is specified, fall back to a standard copy.  

The backup suffix is '\~', unless set with --suffix or SIMPLE\_BACKUP\_SUFFIX.  

The version control method may be selected via the --backup option or through  

the VERSION\_CONTROL environment variable.  Here are the values:  

none, off       never make backups (even if --backup is given)  

numbered, t     make numbered backups  

existing, nil   numbered if numbered backups exist, simple otherwise  

simple, never   always make simple backups  

As a special case, cp makes a backup of SOURCE when the force and backup  

options are given and SOURCE and DEST are the same name for an existing,  

regular file.  

GNU coreutils online help: <http: www.gnu.org="" software="" coreutils="">  

Full documentation at: <http: www.gnu.org="" software="" coreutils="" cp="">  

or available locally via: info '(coreutils) cp invocation'  

### [mv命令](http://www.cnblogs.com/peida/archive/2012/10/27/2743022.html)  

\$ mv aaa bbb  //将文件aaa 更名为bbb  

mv命令是move的缩写，可以用来移动文件或者将文件改名(move&nbsp;(rename)&nbsp;files)，是Linux系统下常用的命令，经常用来备份文件或者目录。  

**mv [-fiu] source destination**  

**mv [options] source1 source2 source3 .... directory**  

mv命令可用移动文件或目录,也可以用来重命名文件。  

视mv命令中第二个参数类型的不同(是目标文件还是目标目录)，mv命令将文件重命名或将其移至一个新的目录中。当第二个参数类型是文件时，mv命令完成文件重命名，此时，源文件只能有一个(也可以是源目录名)，它将所给的源文件或目录重命名为给定的目标文件名。当第二个参数是已存在的目录名称时，源文件或目录参数可以有多个，mv命令将各参数指定的源文件均移至目标目录中。在跨文件系统移动文件时，mv先拷贝，再将原有文件删除，而链至该文件的链接也将丢失。  

选项：  

-b&nbsp;：若需覆盖文件，则覆盖前先行备份。  

-f&nbsp;：force&nbsp;强制的意思，如果目标文件已经存在，不会询问而直接覆盖；  

-i&nbsp;：若目标文件已经存在，询问是否覆盖。  

-u&nbsp;：若目标文件已经存在，且源文件比较新，才会更新。如果目的文件和源文件同名,则会比较两文件的最后修改日期,如果目的文件比源文件新,则不覆盖,否则覆盖。  

-t &nbsp;：&nbsp;--target-directory=DIRECTORY move all SOURCE arguments into DIRECTORY，即指定mv的目标目录，该选项适用于移动多个源文件到一个目录的情况，此时目标目录在前，源文件在后。  

命令实例：  

**实例一：文件改名**  

#&nbsp;mv&nbsp;test.log&nbsp;test1.txt  

**说明：** 将文件test.log重命名为test1.txt  

**实例二：移动文件，** 将test1.txt文件移到目录test3中  

#&nbsp;mv&nbsp;test1.txt&nbsp;test3  

#&nbsp;cd&nbsp;test3  

[root@localhost&nbsp;test3]#&nbsp;ll  

总计&nbsp;4  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;29&nbsp;10-28&nbsp;06:05&nbsp;test1.txt  

[root@localhost&nbsp;test3]#  

**实例三：** 将文件log1.txt,log2.txt,log3.txt移动到目录test3中。  

#&nbsp;mv&nbsp;log1.txt&nbsp;log2.txt&nbsp;log3.txt&nbsp;test3  

#&nbsp;cd&nbsp;test3/  

[root@localhost&nbsp;test3]#&nbsp;ll  

总计&nbsp;16  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;8&nbsp;10-28&nbsp;06:15&nbsp;log1.txt  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;12&nbsp;10-28&nbsp;06:15&nbsp;log2.txt  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;13&nbsp;10-28&nbsp;06:16&nbsp;log3.txt  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;29&nbsp;10-28&nbsp;06:05&nbsp;test1.txt  

[root@localhost&nbsp;test3]#&nbsp;mv&nbsp;-t&nbsp;/opt/soft/test/test4/&nbsp;log1.txt&nbsp;log2.txt&nbsp;log3.txt  

[root@localhost&nbsp;test3]#&nbsp;cd&nbsp;..  

#&nbsp;cd&nbsp;test4/  

[root@localhost&nbsp;test4]#&nbsp;ll  

总计&nbsp;12  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;8&nbsp;10-28&nbsp;06:15&nbsp;log1.txt  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;12&nbsp;10-28&nbsp;06:15&nbsp;log2.txt  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;13&nbsp;10-28&nbsp;06:16&nbsp;log3.txt  

[root@localhost&nbsp;test4]#  

**说明：** mv&nbsp;log1.txt&nbsp;log2.txt&nbsp;log3.txt&nbsp;test3&nbsp;命令将log1.txt&nbsp;，log2.txt，&nbsp;log3.txt&nbsp;三个文件移到&nbsp;test3目录中去，mv&nbsp;-t&nbsp;/opt/soft/test/test4/&nbsp;log1.txt&nbsp;log2.txt&nbsp;log3.txt&nbsp;命令又将三个文件移动到test4目录中去  

**实例四：将文件file1改名为file2，如果file2已经存在，则询问是否覆盖**  

[root@localhost&nbsp;test4]#&nbsp;mv&nbsp;-i&nbsp;log1.txt&nbsp;log2.txt  

mv：是否覆盖“log2.txt”?&nbsp;y  

**实例五：将文件file1改名为file2，即使file2存在，也是直接覆盖掉。**  

[root@localhost&nbsp;test4]#&nbsp;mv&nbsp;-f&nbsp;log3.txt&nbsp;log2.txt  

**说明**：log3.txt的内容直接覆盖了log2.txt内容，-f&nbsp;这是个危险的选项，使用的时候一定要保持头脑清晰，一般情况下最好不用加上它。  

**实例六：目录的移动**  

#&nbsp;mv&nbsp;test4&nbsp;test3  

**说明：** 如果目录test3不存在，将目录test4改名为test3；否则，将test4移动到test3中。  

**实例7：移动当前文件夹下的所有文件到上一级目录**  

[root@localhost&nbsp;test4]#&nbsp;mv&nbsp;\*&nbsp;../  

**实例八：把当前目录的一个子目录里的文件移动到另一个子目录里**  

#&nbsp;mv&nbsp;test3/\*.txt&nbsp;test5  

**实例九：文件被覆盖前做简单备份，前面加参数-b**  

[root@localhost&nbsp;test5]#&nbsp;mv&nbsp;log1.txt&nbsp;-b&nbsp;log2.txt  

mv：是否覆盖“log2.txt”?&nbsp;y  

**说明：**  

-b&nbsp;不接受参数，mv会去读取环境变量VERSION\_CONTROL来作为备份策略。  

--backup该选项指定如果目标文件存在时的动作，共有四种备份策略：  

1.CONTROL=none或off&nbsp;:&nbsp;不备份。  

2.CONTROL=numbered或t：数字编号的备份  

3.CONTROL=existing或nil：如果存在以数字编号的备份，则继续编号备份m+1...n：  

执行mv操作前已存在以数字编号的文件log2.txt.\~1\~，那么再次执行将产生log2.txt\~2\~，以次类推。如果之前没有以数字编号的文件，则使用下面讲到的简单备份。  

4.CONTROL=simple或never：使用简单备份：在被覆盖前进行了简单备份，简单备份只能有一份，再次被覆盖时，简单备份也会被覆盖。  

### [ln,链接文件](http://www.cnblogs.com/peida/archive/2012/12/11/2812294.html)  

\$ ln -s yy zz //将文件yy 产生一个软链接zz  

\$ ln yy xx //将文件yy 产生一个硬链接zz  

**记：ln source destination**、**cp source destination**，两者形式上一样。  

在任意目录执行程序的方法，ln、alias、修改PATH、复制可执行文件。ln最好，首选，其次考虑alias别名、修改环境变量，最后才是将可执行文件复制到PATH中的目录中。ln的好处是不受环境变量影响，alias的好处是可以设定默认参数。  

**ln [options] source destination** //**产生一个链接destination，链接到source**  

option格式为: [-bdfinsvF] [-S backup-suffix] [-V {numbered,existing,simple}] [--help] [--version] [--]  

-f:链结时先将与dest同档名的文件删除  

-d:允许系统管理者硬链结自己的目录  

-i:在删除与dest同档名的文件时先进行询问  

-n:在进行软连结时,将dest视为一般的文件  

-s:进行软链结(symbolic link)  

-v:在连结之前显示其档名  

-b:将在链结时会被覆写或删除的文件进行备份  

-S SUFFIX:将备份的文件都加上SUFFIX 的字尾  

-V METHOD:指定备份的方式  

--help:显示辅助说明  

--version:显示版本  

Linux/Unix文件系统中,有所谓的连结(link),我们可以将其视为文件的别名。连结分为两种:硬连结(hard link)与软连结(symbolic link),硬连结的意思是一个文件可以有多个名称,而软连结的方式则是产生一个特殊的文件,该文件的内容是指向另一个文件的位置。硬连结是存在同一个文件系统中,而软连结却可以跨越不同的文件系统。  

不论是硬连结或软链结都不会将原本的文件复制一份,只会占用非常少量的磁碟空间。  

**软链接：**  

1.软链接，以路径的形式存在。类似于Windows操作系统中的快捷方式  

2.软链接可以&nbsp;跨文件系统&nbsp;，硬链接不可以  

3.软链接可以对一个不存在的文件名进行链接  

4.软链接可以对目录进行链接  

**硬链接:**  

1.硬链接，以文件副本的形式存在。但不占用实际空间。  

2.不允许给目录创建硬链接  

3.硬链接只有在同一个文件系统中才能创建  

**这里有两点要注意：**  

第一，ln命令会保持每一处链接文件的同步性，也就是说，不论你改动了哪一处，其它的文件都会发生相同的变化；  

第二，ln的链接又分软链接和硬链接两种，软链接就是ln&nbsp;-s&nbsp;src dest，它只会在你选定的位置上生成一个文件的镜像，不会占用磁盘空间，硬链接ln&nbsp;src dest，没有参数-s，&nbsp;它会在你选定的位置上生成一个和源文件大小相同的文件，无论是软链接还是硬链接，文件都保持同步变化。  

ln指令用在链接文件或目录，如同时指定两个以上的文件或目录，且最后的目的地是一个已经存在的目录，则会把前面指定的所有文件或目录复制到该目录中。若同时指定多个文件或目录，且最后的目的地并非是一个已存在的目录，则会出现错误信息。  

**实例1：给文件创建软链接**  

#&nbsp;ln&nbsp;-s&nbsp;log2013.log&nbsp;link2013  

**说明：** 为log2013.log文件创建软链接link2013，如果log2013.log丢失，link2013将失效  

**实例2：给文件创建硬链接**  

#&nbsp;ln&nbsp;log2013.log&nbsp;ln2013  

**说明：** 为log2013.log创建硬链接ln2013，log2013.log与ln2013的各项属性相同  

**实例3：接上面两实例，链接完毕后，删除和重建链接原文件**  

#&nbsp;ll  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11&nbsp;12-07&nbsp;16:01&nbsp;link2013&nbsp;-&gt;&nbsp;log2013.log  

-rw-r--r--&nbsp;2&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;ln2013  

-rw-r--r--&nbsp;2&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;log2013.log  

#&nbsp;rm&nbsp;-rf&nbsp;log2013.log  

#&nbsp;ll  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11&nbsp;12-07&nbsp;16:01&nbsp;link2013&nbsp;-&gt;&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;ln2013  

#&nbsp;touch&nbsp;log2013.log  

#&nbsp;ll  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11&nbsp;12-07&nbsp;16:01&nbsp;link2013&nbsp;-&gt;&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;ln2013  

---xrw-r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;302108&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;12-07&nbsp;16:19&nbsp;log2013.log  

#&nbsp;vi&nbsp;log2013.log  

2013-01  

2013-02  

2013-03  

2013-04  

2013-05  

2013-06  

2013-07  

2013-08  

2013-09  

2013-10  

2013-11  

2013-12#&nbsp;ll  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11&nbsp;12-07&nbsp;16:01&nbsp;link2013&nbsp;-&gt;&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;ln2013  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;96&nbsp;12-07&nbsp;16:21&nbsp;log2013.log  

#&nbsp;cat&nbsp;link2013  

2013-01  

2013-02  

2013-03  

2013-04  

2013-05  

2013-06  

2013-07  

2013-08  

2013-09  

2013-10  

2013-11  

2013-12  

#&nbsp;cat&nbsp;ln2013  

hostnamebaidu=baidu.com  

hostnamesina=sina.com  

hostnames=true  

**说明：**  

1.源文件被删除后，并没有影响硬链接文件；软链接文件在centos系统下不断的闪烁，提示源文件已经不存在  

2.重建源文件后，软链接不在闪烁提示，说明已经链接成功，找到了链接文件系统；重建后，硬链接文件并没有受到源文件影响，硬链接文件的内容还是保留了删除前源文件的内容，说明硬链接已经失效  

**实例4：将文件链接为另一个目录中的相同名字**  

#&nbsp;ln&nbsp;log2013.log&nbsp;test3  

#&nbsp;ll  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11&nbsp;12-07&nbsp;16:01&nbsp;link2013&nbsp;-&gt;&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;ln2013  

-rw-r--r--&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;96&nbsp;12-07&nbsp;16:21&nbsp;log2013.log  

#&nbsp;cd&nbsp;test3  

[root@localhost&nbsp;test3]#&nbsp;ll  

-rw-r--r--&nbsp;2&nbsp;root&nbsp;root&nbsp;96&nbsp;12-07&nbsp;16:21&nbsp;log2013.log  

[root@localhost&nbsp;test3]#&nbsp;vi&nbsp;log2013.log  

2013-01  

2013-02  

2013-03  

2013-04  

2013-05  

2013-06  

2013-07  

2013-08  

2013-09  

2013-10[root@localhost&nbsp;test3]#&nbsp;ll  

-rw-r--r--&nbsp;2&nbsp;root&nbsp;root&nbsp;80&nbsp;12-07&nbsp;16:36&nbsp;log2013.log  

[root@localhost&nbsp;test3]#&nbsp;cd&nbsp;..  

#&nbsp;ll  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11&nbsp;12-07&nbsp;16:01&nbsp;link2013&nbsp;-&gt;&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;ln2013  

-rw-r--r--&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;80&nbsp;12-07&nbsp;16:36&nbsp;log2013.log  

#  

**说明：** 在test3目录中创建了log2013.log的硬链接，修改test3目录中的log2013.log文件，同时也会同步到源文件  

**实例5：给目录创建软链接**  

#&nbsp;ll  

drwxr-xr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;12-07&nbsp;16:36&nbsp;test3  

drwxr-xr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;12-07&nbsp;16:57&nbsp;test5  

#&nbsp;cd&nbsp;test5  

[root@localhost&nbsp;test5]#&nbsp;ll  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;5&nbsp;12-07&nbsp;16:57&nbsp;test3&nbsp;-&gt;&nbsp;test3  

[root@localhost&nbsp;test5]#&nbsp;cd&nbsp;test3  

-bash:&nbsp;cd:&nbsp;test3:&nbsp;符号连接的层数过多  

[root@localhost&nbsp;test5]#  

[root@localhost&nbsp;test5]#  

[root@localhost&nbsp;test5]#&nbsp;ll  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;5&nbsp;12-07&nbsp;16:57&nbsp;test3&nbsp;-&gt;&nbsp;test3  

[root@localhost&nbsp;test5]#&nbsp;rm&nbsp;-rf&nbsp;test3  

[root@localhost&nbsp;test5]#&nbsp;ll  

[root@localhost&nbsp;test5]#&nbsp;ln&nbsp;-sv&nbsp;/opt/soft/test/test3&nbsp;/opt/soft/test/test5  

创建指向“/opt/soft/test/test3”的符号链接“/opt/soft/test/test5/test3”  

[root@localhost&nbsp;test5]#&nbsp;ll  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;20&nbsp;12-07&nbsp;16:59&nbsp;test3&nbsp;-&gt;&nbsp;/opt/soft/test/test3  

[root@localhost&nbsp;test5]#  

[root@localhost&nbsp;test5]#&nbsp;cd&nbsp;test3  

[root@localhost&nbsp;test3]#&nbsp;ll  

总计&nbsp;4  

-rw-r--r--&nbsp;2&nbsp;root&nbsp;root&nbsp;80&nbsp;12-07&nbsp;16:36&nbsp;log2013.log  

[root@localhost&nbsp;test3]#&nbsp;touch&nbsp;log2014.log  

[root@localhost&nbsp;test3]#&nbsp;ll  

总计&nbsp;4  

-rw-r--r--&nbsp;2&nbsp;root&nbsp;root&nbsp;80&nbsp;12-07&nbsp;16:36&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;0&nbsp;12-07&nbsp;17:05&nbsp;log2014.log  

[root@localhost&nbsp;test3]#&nbsp;cd&nbsp;..  

[root@localhost&nbsp;test5]#&nbsp;cd&nbsp;..  

**说明：**  

1.目录只能创建软链接  

2.目录创建链接必须用绝对路径，相对路径创建会不成功，会提示：符号连接的层数过多&nbsp;这样的错误  

3.在链接目标目录中修改文件都会在源文件目录中同步变化  

#### 软链接、硬链接  

linux ln命令软链接与硬链接有什么不同？  

--腾讯元宝AI  

首先，硬链接和软链接都是链接，但机制不同。根据搜索结果，硬链接是多个文件名指向同一个inode，而软链接则是独立的文件，存储目标路径。比如，搜索结果中的[1]提到硬链接共享inode，删除源文件不影响其他硬链接，而软链接会失效。这点很重要，应该放在前面。  

然后，跨文件系统的问题。硬链接不能跨文件系统，软链接可以。比如[2]和[4]都提到这一点，需要强调。还有，硬链接不能链接目录，而软链接可以，这在[1]、[3]、[7]里都有说明。  

接下来是删除源文件后的表现。硬链接依然有效，因为inode还存在，而软链接变成断开的链接。这个在多个搜索结果里都有例子，比如[6]中的演示，删除原文件后软链接报错，硬链接还能访问。  

创建命令方面，硬链接用ln，软链接用ln -s。这点用户可能已经知道，但需要明确说明，如[1]、[2]中的示例。  

权限方面，硬链接的权限和原文件一致，而软链接的权限是777，但实际受目标文件限制。这在[2]和[6]里提到过，可能需要解释一下。  

还有，软链接可以有相对路径和绝对路径，而硬链接只能同一文件系统内的绝对路径或相对路径。这点在[1]的高级用法里有提到，比如使用相对路径创建链接便于移动。  

应用场景方面，硬链接适合同一文件系统的备份，软链接适合跨系统或目录链接。比如[1]中的版本管理和配置文件管理例子，可以引用。  

可能还需要提到inode的结构，比如硬链接共享inode，软链接有自己的inode，这在[4]、[6]中有详细说明。另外，性能方面，硬链接访问更快，软链接有解析路径的开销，这点在[1]的性能考量部分提到。  

最后，注意事项比如避免链接循环，软链接的路径问题，备份策略等，可以简要总结，如[1]中的注意事项部分。  

Linux中的ln命令创建的软链接（符号链接）与硬链接在实现机制、使用场景和行为特性上有显著差异，以下是核心区别的总结：  

**1. 底层机制**  

- **硬链接**​  

多个文件名指向**同一inode**（文件系统索引节点），本质是同一文件的多个别名。删除源文件后，只要存在至少一个硬链接，文件内容仍可访问。  

**示例**：  

ln file.txt hard\_link.txt  # 创建硬链接  

ls -li file.txt hard\_link.txt  # 显示相同inode号  

- **软链接**​  

是独立文件，存储目标路径的文本信息（类似Windows快捷方式），有自己的inode。删除源文件后，软链接会失效（显示为broken link）。  

**示例**：  

ln -s /path/to/file soft\_link.txt  # 创建软链接  

ls -l soft\_link.txt  # 显示指向路径  

**2. 核心区别**  



| 特性​ | 硬链接​ | 软链接​ |  
| --- | --- | --- |  
| inode共享​ | 共享相同inode，内容完全一致 | 独立inode，仅存储路径 |  
| 跨文件系统​ | 不支持 | 支持 |  
| 链接目录​ | 不支持 | 支持（需权限） |  
| 删除源文件​ | 仍可访问 | 失效（断开链接） |  
| 创建命令​ | ln 源文件 目标文件 | ln -s 源文件 目标文件 |  



**3. 实际行为**  

- **修改内容**​  

两者均同步更新（修改任一链接会影响所有指向同一inode的硬链接或软链接的目标内容）。  

- **路径解析**​  

- 硬链接直接访问数据块，无路径解析开销。  
- 软链接需解析路径，可能因路径变动失效（如移动源文件）。  

**4. 使用场景**  

- **硬链接**​  

- 同一文件系统内共享文件（如备份、避免误删）。  
- 需要高效访问且不跨系统的场景。  

- **软链接**​  

- 跨文件系统或目录链接（如链接/usr/lib到/opt）。  
- 版本管理（如ln -sf app-v2 app-current切换版本）。  

**5. 注意事项**  

- **硬链接限制**：无法链接目录，且只能在同一文件系统内使用。  
- **软链接风险**：路径变动可能导致失效，建议使用绝对路径创建。  
- **权限问题**：软链接权限固定为777，但实际访问受目标文件权限控制。  

**总结**  

- **选择硬链接**：需同一文件系统内高效共享文件，避免冗余存储。  
- **选择软链接**：需跨系统、链接目录或动态路径管理。  

通过ls -l可查看链接类型（l表示软链接，无l为硬链接）。  

#### \*实例：软链接、硬链接使用上的区别  

\$ ln -s /home/dukang/software/tomcat/apache-tomcat-10.1.50/bin/startup.sh start\_tomcat  

\$ ls -l start\_tomcat  

lrwxrwxrwx 1 dukang dukang 65 Dec 20 22:27 start\_tomcat -&gt; /home/dukang/software/tomcat/apache-tomcat-10.1.50/bin/startup.sh  

这样在任意目录执行\~/bin/start\_tomcat就可以启动tomcat。  

\$ \~/bin/start\_tomcat  

但是，如果改成硬链接，  

\$ ln /home/dukang/software/tomcat/apache-tomcat-10.1.50/bin/startup.sh start\_tomcat  

\$ ls -l start\_tomcat  

-rwxr-x--- 2 dukang dukang 1904 Dec  3 06:57 start\_tomcat  

执行报错，  

\$ \~/bin/start\_tomcat  

Cannot find /home/dukang/bin/catalina.sh  

The file is absent or does not have execute permission  

This file is needed to run this program  

查看startup.sh有如下内容：  

\$ vim /home/dukang/software/tomcat/apache-tomcat-10.1.50/bin/startup.sh  

EXECUTABLE=catalina.sh  

exec "\$PRGDIR"/"\$EXECUTABLE" start "\$@"  

通过错误信息推测，shell认为硬链接文件start\_tomcat是/home/dukang/bin目录下的文件，但是/home/dukang/bin目录下没有cataline.sh文件，因此报错找不到/home/dukang/bin/catalina.sh，可知是在/home/dukang/bin目录下执行的。但是如果start\_tomcat是软连接文件，会到实际目录/home/dukang/software/tomcat/apache-tomcat-10.1.50/bin去执行吗？  

vim /home/dukang/software/tomcat/apache-tomcat-10.1.50/bin/startup.sh和vim \~/bin/start\_tomcat一样，是同一个文件的内容。不管是软连接还是硬链接，都可以通过vim链接文件查看文件内容。  

--通义千问AI回答如下：  

这是一个非常经典且有趣的 Linux 脚本执行问题。  

简单来说，**硬链接报错的原因在于&nbsp;startup.sh&nbsp;脚本内部使用了“相对路径”来寻找&nbsp;catalina.sh，而硬链接改变了脚本的执行上下文（即&nbsp;\$0&nbsp;的值），导致脚本在错误的目录下寻找依赖文件。**  

下面我为你详细拆解其中的原理：  

**1. 核心原因分析**  

**脚本内部的逻辑**  

Tomcat 的&nbsp;startup.sh&nbsp;脚本通常包含类似以下的逻辑（简化版）：  

*# 获取当前脚本所在的目录*  

PRGDIR=\$(dirname "\$0")  

*# 拼接 catalina.sh 的路径*  

EXECUTABLE=catalina.sh  

*# 尝试执行*  

if [ -r "\$PRGDIR"/"\$EXECUTABLE" ]; then  

exec "\$PRGDIR"/"\$EXECUTABLE" start "\$@"  

else  

echo "Cannot find \$PRGDIR/\$EXECUTABLE"  

fi  

这里的关键在于&nbsp;**\$0**&nbsp;变量。\$0&nbsp;代表脚本被调用时的名称或路径。脚本通过&nbsp;dirname "\$0"&nbsp;来计算&nbsp;PRGDIR（程序目录），并假设&nbsp;catalina.sh&nbsp;就在这个目录下。  

**软链接 vs. 硬链接 的行为差异**  

- 软链接（Symlink）的情况：  
当你执行&nbsp;\~/bin/start\_tomcat（软链接）时，Shell 会顺着链接找到原始文件&nbsp;/home/.../bin/startup.sh。在脚本内部，\$0&nbsp;通常会被解析为原始文件的路径（或者脚本内部有机制解析真实路径），因此&nbsp;PRGDIR&nbsp;被正确计算为&nbsp;/home/.../bin/，脚本能顺利找到同目录下的&nbsp;catalina.sh。  
- 硬链接（Hard Link）的情况：  
硬链接不仅仅是“指向”原文件，它在文件系统层面是原文件的一个别名，拥有独立的目录入口。  

1. 你在&nbsp;\~/bin/&nbsp;下创建了硬链接&nbsp;start\_tomcat。  
2. 当你执行&nbsp;\~/bin/start\_tomcat&nbsp;时，Shell 认为正在执行的文件就是&nbsp;\~/bin/start\_tomcat。  
3. 脚本内部读取&nbsp;\$0，得到的值是&nbsp;\~/bin/start\_tomcat（或者&nbsp;./start\_tomcat）。  
4. 脚本计算&nbsp;PRGDIR=\$(dirname "\$0")，结果变成了&nbsp;\~/bin（即&nbsp;/home/dukang/bin）。  
5. 脚本试图在&nbsp;\~/bin&nbsp;目录下寻找&nbsp;catalina.sh。  
6. 结果：&nbsp;找不到文件，报错&nbsp;Cannot find /home/dukang/bin/catalina.sh。  

**2. 为什么软链接可以？**  

软链接本质上是一个特殊的文件，它存储的是目标文件的路径。当你运行软链接时，系统会“穿透”它去执行目标文件。虽然&nbsp;\$0&nbsp;有时也会显示软链接的名字，但很多脚本（包括 Tomcat 的启动脚本）具备解析软链接真实路径的能力（通过&nbsp;readlink&nbsp;等命令），从而定位到真实的 Tomcat 安装目录。  

而硬链接完全切断了与原目录结构的逻辑联系，对于脚本来说，它就是一个存在于&nbsp;\~/bin&nbsp;目录下的普通文件，脚本无法“穿越”回它真正的兄弟文件（catalina.sh）所在的目录。  

**3. 解决方案**  

如果你希望通过硬链接或者任意路径启动 Tomcat，你需要修改调用方式，或者使用专门的环境变量。  

**方法一：使用 CATALINA\_HOME（推荐）**  

Tomcat 的设计初衷是通过环境变量定位安装目录，而不是依赖脚本的相对位置。  
你可以直接调用&nbsp;catalina.sh&nbsp;并指定环境变量：  

*# 在 .bashrc 或 .profile 中设置*  

export CATALINA\_HOME=/home/dukang/software/tomcat/apache-tomcat-10.1.50  

export PATH=\$PATH:\$CATALINA\_HOME/bin  

设置生效后，你在任意目录直接输入&nbsp;catalina.sh start&nbsp;或&nbsp;startup.sh&nbsp;都可以正常工作，因为脚本会优先读取&nbsp;CATALINA\_HOME&nbsp;环境变量。  

**方法二：继续使用软链接**  

正如你之前的测试，软链接是解决此类“路径依赖”脚本的最简单方法，保持现状即可。  

**方法三：修改硬链接脚本（不推荐）**  

如果你坚持要用那个硬链接文件，你必须修改&nbsp;\~/bin/start\_tomcat（也就是修改了原文件，因为它们是同一个 inode），将路径写死为绝对路径。但这会破坏 Tomcat 的原始文件结构，不建议这样做。  

**总结**  

硬链接报错是因为脚本通过&nbsp;\$0&nbsp;判断自己所在的目录，而硬链接让脚本误以为自己位于&nbsp;\~/bin&nbsp;目录下，从而去该目录寻找&nbsp;catalina.sh，最终导致失败。  

--备注：同一个问题，阿里通义千问AI回答**逻辑清晰、重点突出**，腾讯元宝AI答出了问题点但逻辑性差，和deepseek回答完全没有逻辑只是简单给出结论，看来还得用阿里通义千问。20260326  

### readlink  

readlink是 Linux 系统中用于解析符号链接（软链接）的命令，能够显示符号链接指向的实际路径或规范化文件路径。以下是其核心功能与用法解析：  

**一、基本语法**  

readlink [选项] 文件路径  

**功能**：返回符号链接指向的目标路径，支持递归解析多级符号链接。  

**二、常用选项**  



| 选项 | 说明 | 示例场景 |  
| --- | --- | --- |  
| -f/ --canonicalize | 递归解析所有符号链接，返回绝对路径（除最后一个组件外，其他必须存在） | readlink -f ./link_to_dir |  
| -e/ --canonicalize-existing | 类似 -f，但要求路径中所有组件必须存在，否则报错 | readlink -e /nonexistent/path |  
| -m/ --canonicalize-missing | 解析符号链接并返回绝对路径，允许路径部分缺失 | readlink -m /a/../b/c |  
| -n/ --no-newline | 输出结果不带换行符，适用于脚本拼接 | readlink -n link.txt |  
| -q/ --quiet | 静默模式，抑制错误信息输出 | readlink -q missing_link |  



**三、使用场景**  

1. **解析符号链接目标**​  

\$ readlink /usr/bin/python  

/usr/bin/python3.8  # 显示实际指向的可执行文件  

2. **获取规范化绝对路径**​  

\$ readlink -f ../../etc/passwd  

/etc/passwd  # 将相对路径转换为绝对路径  

3. **脚本中处理路径**​  

target=\$(readlink -f "\$input")  # 确保脚本使用绝对路径  

4. **检查路径是否存在**​  

if readlink -e /path/to/file; then  

echo "路径有效"  

fi  

**四、注意事项**  

1. **权限要求**：需对路径的父目录有执行权限（x），否则无法解析。  
2. **循环链接**：若符号链接形成循环（如 a -&gt; b且 b -&gt; a），readlink会报错并返回状态码 1。  
3. **非符号链接处理**：若文件不是符号链接，默认不输出内容（除非使用 -f等参数）。  
4. **退出状态码**：  

- 0：成功解析至少一个路径。  
- 1：所有路径解析失败（如权限问题、路径不存在）。  

**五、示例演示**  

\# 查看符号链接目标  

\$ readlink /usr/bin/verdaccio  

../lib/node\_modules/verdaccio/bin/verdaccio  

\# 解析多级符号链接为绝对路径  

\$ readlink -f /usr/bin/verdaccio  

/usr/lib/node\_modules/verdaccio/bin/verdaccio  

\# 处理缺失路径（仍返回绝对路径）  

\$ readlink -m /a/../b/c/./d  

/b/c/d  

### [touch,修改文件日期](http://www.cnblogs.com/peida/archive/2012/10/30/2745714.html)  

\$ touch file  

touch命令参数可更改文档或目录的日期时间，包括存取时间和更改时间。修改文件时间戳，不对文件的内容做改动，若文件不存在则建立新文件。  

touch [-acfm]  

[-r reference-file] [--file=reference-file]  

[-t MMDDhhmm[[CC]YY][.ss]]  

[-d time] [--date=time] [--time={atime,access,use,mtime,modify}]  

[--no-create] [--help] [--version]  

file1 [file2 ...]  

选项说明：  

-a&nbsp;&nbsp;&nbsp;或--time=atime或--time=**access**或--time=use，只更改读取时间记录。  

-c&nbsp;&nbsp;&nbsp;或--no-create&nbsp;　假如目的文件不存在,不会建立新的文件。。  

-d&nbsp;　使用指定的日期时间，而非现在的时间。  

-f&nbsp;　不使用,此参数将忽略不予处理，是为了与BSD版本unix 系统的相容性而保留。  

-m&nbsp;&nbsp;&nbsp;或--time=mtime或--time=**modify**，修改时间记录。  

-r&nbsp;　把指定文档或目录的日期时间，设成和参考文档或目录的日期时间相同。与--file 的效果一样。  

-t&nbsp;　使用指定的日期时间，而非现在的时间。格式与date 指令相同。  

最简单的使用方式,将文件的时候记录改为现在的时间。若文件不存在,系统会建立一个新的文件。  

touch file  

touch file1 file2  

touch -c -t 05061803 file  

touch -c -t 050618032000 file，将file 的时间记录改为5 月6 日18 点3 分,公元两千年。时间的格式可以参考date 指令,至少需输入MMDDHHmm ,就是月日时与分。  

touch -d "6:03pm" file  

touch -d "05/06/2000" file  

touch -d "6:03pm 05/06/2000" file  

将file 的时间记录改成5 月6 日18 点3 分,公元两千年。时间可以使用am, pm 或是24 小时的格式,日期可以使用其他格式如6 May 2000 。  

**实例一：创建不存在的文件**  

#&nbsp;touch&nbsp;log2012.log&nbsp;log2013.log  

#&nbsp;ll  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-28&nbsp;16:01&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-28&nbsp;16:01&nbsp;log2013.log  

**如果log2014.log不存在，则不创建文件**  

#&nbsp;touch&nbsp;-c&nbsp;log2014.log  

#&nbsp;ll  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-28&nbsp;16:01&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-28&nbsp;16:01&nbsp;log2013.log  

**实例二：更新log.log的时间和log2012.log时间戳相同**  

#&nbsp;touch&nbsp;-r&nbsp;log.log&nbsp;log2012.log  

#&nbsp;ll  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-28&nbsp;14:48&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-28&nbsp;14:48&nbsp;log.log  

**实例三：设定文件的时间戳**  

#&nbsp;touch&nbsp;-t&nbsp;201211142234.50&nbsp;log.log  

#&nbsp;ll  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-28&nbsp;14:48&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;10-28&nbsp;16:01&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;2012-11-14&nbsp;log.log  

**说明：**-t&nbsp;&nbsp;time&nbsp;使用指定的时间值&nbsp;time&nbsp;作为指定文件相应时间戳记的新值．此处的&nbsp;time规定为如下形式的十进制数:  

[[CC]YY]MMDDhhmm[.SS]  

这里，CC为年数中的前两位，即”世纪数”；YY为年数的后两位，即某世纪中的年数．如果不给出CC的值，则touch&nbsp;&nbsp;&nbsp;将把年数CCYY限定在1969--2068之内．MM为月数，DD为天将把年数CCYY限定在1969--2068之内．MM为月数，DD为天数，hh&nbsp;为小时数(几点)，mm为分钟数，SS为秒数．此处秒的设定范围是0--61，这样可以处理闰秒．这些数字组成的时间是环境变量TZ指定的时区中的一个时&nbsp;间．由于系统的限制，早于1970年1月1日的时间是错误的。  

### [cat](http://www.cnblogs.com/peida/archive/2012/10/30/2746968.html),串连接  

cat textfile1 //显示文件textfile1的内容  

cat textfile1 &gt; textfile2 //将文件textfile1内容输入到文件textfile2  

cat textfile1 textfile2 &gt; textfile3 //将textfile1 和textfile2的内容输入到文件textfile3，**合并**textfile1和textfile2的内容  

cat -b textfile1 textfile2 &gt;&gt; textfile3 //将textfile1 和textfile2的内容输入、**追加**到文件textfile3原有内容的后面  

cat -n textfile1 &gt; textfile2 把textfile1 的文件内容加上行号后输入textfile2 这个文件里  

cat -b textfile1 textfile2 &gt;&gt; textfile3 把textfile1 和textfile2 的文件内容加上行号(空白行不加)之后将内容附加到textfile3  

格式：**cat [-AbeEnstTuv] [--help] [--version] fileName**  

说明：cat命令的用途是**连接**文件或标准输入并打印。这个命令常用来显示文件内容，或者将几个文件连接起来显示，或者从标准输入读取内容并显示，它常与重定向符号配合使用。  

参数：  

-A,&nbsp;--show-all&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;显示特殊字符，换行符、制表符等。等价于&nbsp;-vET  

-b,&nbsp;--number-nonblank&nbsp;&nbsp;&nbsp;&nbsp;对每行进行编号，不包括空行。  

-e&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;等价于&nbsp;-vE  

-E,&nbsp;--show-ends&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;在每行结束处显示&nbsp;\$  

-n,&nbsp;--number&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;对输出的所有行编号,包括空行,由1开始对所有输出的行数编号  

-s,&nbsp;--squeeze-blank&nbsp;&nbsp;压缩连续的空行。有连续两行以上的空白行，就代换为一行的空白行  

-t&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;与&nbsp;-vT&nbsp;等价  

-T,&nbsp;--show-tabs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;将跳格字符显示为&nbsp;^I  

-u&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(被忽略)  

-v,&nbsp;--show-nonprinting&nbsp;&nbsp;&nbsp;使用&nbsp;^&nbsp;和&nbsp;M-&nbsp;引用，除了&nbsp;LFD&nbsp;和&nbsp;TAB&nbsp;之外。(常用,显示特殊字符)  

**cat 读取文本文件**  

1: [root@master lianxi]# cat f  

2: # Generated automatically from man.conf.in by the  

3: # configure script.  

**cat 从标准输入读取**  

通过管道读取其命令的输出，cmd | cat -  

1: [root@master lianxi]# echo "hello world" | cat  

2: hello world  

3: [root@master lianxi]# echo "hello world" | cat -  

4: hello world  

**-A 显示特殊字符，换行符\$、制表符^I**  

1: [root@master lianxi]# cat f  

2: # Generated automatically from man.conf.in by the  

3: # configure script.     config  

4: [root@master lianxi]# cat -A f  

5: # Generated automatically from man.conf.in by the\$  

6: # configure script.^Iconfig\$  

**-n 每行都添加行号**，**包括空行**  

1: [root@master lianxi]# cat -n f  

2:      1  # Generated automatically from man.conf.in by the  

3:      2  

4:      3  # configure script.     config  

**-b 除了空行，其他每行都加上行号**  

1: [root@master lianxi]# cat -b f  

2:      1  # Generated automatically from man.conf.in by the  

3:  

4:      2  # configure script.     config  

**-s 压缩连续空行**。如下，该文件有3个连续的空行，被压缩成了一个  

1: [root@master lianxi]# cat -n f  

2:      1  # Generated automatically from man.conf.in by the  

5:      4  

6:      5  # configure script.     config  

7: [root@master lianxi]# cat -s -n f  

8:      1  # Generated automatically from man.conf.in by the  

9:      2  

10:      3  # configure script.     config  

**合并文件**  

1: [root@master lianxi]# cat f  

2: # Generated automatically from man.conf.in by the  

3:  

4:  

5:  

6: # configure script.     config  

7: [root@master lianxi]# cat f1  

8: # Generated automatically from man.conf.in by the  

9: # configure script.     config  

10: [root@master lianxi]# cat f f1  

11: # Generated automatically from man.conf.in by the  

14:  

15: # configure script.     config  

16: # Generated automatically from man.conf.in by the  

17: # configure script.     config  

**cat f1 - f2**，-表示从标准输入读取。cat 是一次读取多个文件，先读取f1,再从 - (标准输入读取)，再读取f2。  

1: [root@master lianxi]# cat f  

2: lwg  

3: [root@master lianxi]# cat f1  

4: yangzhen  

5: [root@master lianxi]# echo "love" | cat f - f1  

6: lwg  

7: love  

8: yangzhen  

特殊说明  

1)cat读取的是文本文件，读取文件文件肯定会因为无法“正确”解码而出现乱码  

2)cat 读取文本文件的时候，是按照系统默认的编码方式来进行解码的。如果文本文件本身编码和默认编码不一致，可能也会出现乱码。可以先通过iconv命令来进行转码  

3)cat命令读取多个是顺序依次读取的  

总结  

用cat命令来读取文本文件，也是linux中最常用的命令之一。  

**把&nbsp;log2012.log&nbsp;的文件内容加上行号后输入&nbsp;log.log&nbsp;这个文件里**  

#&nbsp;cat&nbsp;-n&nbsp;log2012.log&nbsp;&gt;&nbsp;log.log  

**使用here&nbsp;doc来生成文件**  

#&nbsp;cat&nbsp;&gt;log.txt&nbsp;&lt;<eof>&nbsp;Hello  

&gt;&nbsp;World  

&gt;&nbsp;Linux  

&gt;&nbsp;PWD=\$(pwd)  

&gt;&nbsp;EOF  

#&nbsp;ls&nbsp;-l&nbsp;log.txt  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;37&nbsp;10-28&nbsp;17:07&nbsp;log.txt  

#&nbsp;cat&nbsp;log.txt  

Hello  

World  

Linux  

PWD=/opt/soft/test  

**说明：** 注意粗体部分，here&nbsp;doc可以进行字符串替换。  

不一定是要EOF作为结束输入符号，也可以使用其他自定义的字符作为结束符号，如下：  

root@ubuntu:/mnt/hgfs/test# cat &gt; log.txt &lt;&lt; haha  

&gt; where  

&gt; are  

&gt; you  

&gt; hh  

&gt; haha  

root@ubuntu:/mnt/hgfs/test# cat log.txt  

where  

are  

you  

hh  

### tac,与cat相反的顺序输出  

#&nbsp;tac&nbsp;log.txt  

PWD=/opt/soft/test  

Linux  

World  

Hello  

**说明：** tac&nbsp;是将&nbsp;cat&nbsp;反写过来，所以他的功能就跟&nbsp;cat&nbsp;相反，&nbsp;cat&nbsp;是由第一行到最后一行连续显示在萤幕上，而&nbsp;tac&nbsp;则是由最后一行到第一行反向在萤幕上显示出来！  

### [more,浏览文字文件的内容](http://www.cnblogs.com/peida/archive/2012/11/02/2750588.html)  

\$ more testfile  //逐页显示testfile内容  

\$ more +20 testfile  //从第20 行开始显示testfile内容。  

\$ man grep | more  //用在管道命令之后  

**more [-dlfpcsu] [-n] [+/pattern] [+n] fileNames..**  

说明：按页来查看文件的内容，还支持直接跳转行等功能。类似cat ,不过会**一页一页地显示**方便使用者逐页阅读,而最基本的指令就是**按空格键(space)** 往下一页显示, **按Enter键**往下一行显示,按b键就会往回(back)一页显示,而且还有搜寻字串的功能(与vi相似),使用中的说明文件,请按h。more命令从前向后读取文件，因此**在启动时就加载整个文件**。  

参数：  

-n       定义屏幕大小为n行，一次显示的行数  

+n      从笫n行开始显示  

-d 提示使用者,在画面下方显示[Press space to continue, q to quit.] ,如果使用者按错键,则会显示[Press h for instructions.] 而不是哔声  

-l 取消遇见特殊字元^l(送纸字元，ctrl+l(换页))时会暂停的功能  

-f 计算行数时,以实际上的行数,而非自动换行过后的行数(有些单行字数太长的会被扩展为两行或两行以上)  

-p 不以卷动的方式显示每一页,而是先清除萤幕后再显示内容  

-c 跟-p 相似,不同的是先显示内容再清除其他旧资料  

-s 当遇到有连续两行以上的空白行,就代换为一行的空白行  

-u 不显示下引号(根据环境变数TERM 指定的terminal 而有所不同)，把文件内容中的下画线去掉  

+/ 在每个文件显示前搜寻该字串(pattern),然后从该字串之后开始显示  

fileNames 欲显示内容的文件,可是多个  

+/pattern 在每个文件显示前搜寻该字串(pattern)，然后从该字串前两行之后开始显示  

**常用操作命令：**  

enter    默认向下滚动1行。可以重新定义为向下滚动n行。  

ctrl+F   向下滚动一屏  

空格键  向下滚动一屏  

ctrl+b  返回上一屏  

=       输出当前行的行号  

:f     输出文件名和当前行的行号  

V      调用vi编辑器  

!命令   调用shell，并执行命令  

q       退出more  

**实例1：显示文件中从第3行起的内容**  

#&nbsp;cat&nbsp;log2012.log  

2012-01  

2012-02  

2012-03  

2012-04-day1  

2012-04-day2  

2012-04-day3  

#&nbsp;more&nbsp;+3&nbsp;log2012.log  

2012-03  

2012-04-day1  

2012-04-day2  

2012-04-day3  

**实例2：从文件中查找第一个出现"day3"字符串的行，并从该处前两行开始显示输出**  

#&nbsp;more&nbsp;+/day3&nbsp;log2012.log  

...skipping  

2012-04-day1  

2012-04-day2  

2012-04-day3  

2012-05  

2012-05-day1  

**实例3：设定每屏显示行数**  

#&nbsp;more&nbsp;-5&nbsp;log2012.log  

2012-01  

2012-02  

2012-03  

2012-04-day1  

2012-04-day2  

**说明：** 如下图所示，最下面显示了该屏展示的内容占文件总行数的比例，按&nbsp;Ctrl+F&nbsp;或者&nbsp;空格键&nbsp;将会显示下一屏5条内容，百分比也会跟着变化。  

**实例4：列一个目录下的文件，由于内容太多，我们应该学会用more来分页显示。这得和管道&nbsp;|&nbsp;结合起来**  

#&nbsp;&nbsp;ls&nbsp;-l&nbsp;&nbsp;|&nbsp;more&nbsp;-5  

总计&nbsp;36  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;308&nbsp;11-01&nbsp;16:49&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;33&nbsp;10-28&nbsp;16:54&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;127&nbsp;10-28&nbsp;16:51&nbsp;log2014.log  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;10-28&nbsp;15:18&nbsp;log\_link.log&nbsp;-&gt;&nbsp;log.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;25&nbsp;10-28&nbsp;17:02&nbsp;log.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;37&nbsp;10-28&nbsp;17:07&nbsp;log.txt  

drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-27&nbsp;01:58&nbsp;scf  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-28&nbsp;14:47&nbsp;test3  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-28&nbsp;14:47&nbsp;test4  

**说明：** 每页显示5个文件信息，按&nbsp;Ctrl+F&nbsp;或者&nbsp;空格键&nbsp;将会显示下5条文件信息。  

### [less,浏览文字文件的内容](http://www.cnblogs.com/peida/archive/2012/11/05/2754477.html)  

\$ less&nbsp;test.txt  

\$ less&nbsp;test1.txt&nbsp;test2.txt //浏览多个文件。输入&nbsp;：n后，切换到&nbsp;test2.log，输入&nbsp;：p&nbsp;后，切换到test1.log。  

\$ ps -ef | less  

Linux中的less命令主要用来浏览文件内容，与more命令的用法相似，不同于more命令的是，less命令可以**往回卷动浏览以看过的部分**。less的用法比起more更加的有弹性。在more的时候,我们并没有办法向前面翻,只能往后面看，但若使用了less时，就可以使用pageup、pagedown等按键的功能来往前往后翻看文件，更容易用来查看一个文件的内容。除此之外，在less里头可以拥有更多的**搜索**功能，不止可以向下搜，也可以向上搜（搜索方法和vi一样，输/，再输搜索字符串，回车）。  

**less&nbsp;的用法比&nbsp;more&nbsp;更多、更有弹性**。  

命令格式：**less [-cfiImMN] [-p pattern] [-s] [-Q] fileNames..**  

**选项：**  

-b&nbsp;&lt;缓冲区大小&gt;&nbsp;设置缓冲区的大小  

-e&nbsp;&nbsp;当文件显示结束后，自动离开  

-f&nbsp;&nbsp;强迫打开特殊文件，例如外围设备代号、目录和二进制文件  

-g&nbsp;&nbsp;只标志最后搜索的关键词  

-i&nbsp;&nbsp;忽略搜索时的大小写  

-m&nbsp;&nbsp;显示类似more命令的百分比  

-N&nbsp;&nbsp;显示每行的行号  

-o&nbsp;&lt;文件名&gt;&nbsp;将less&nbsp;输出的内容在指定文件中保存起来  

-Q&nbsp;&nbsp;不使用警告音  

-s&nbsp;&nbsp;显示连续空行为一行  

-S&nbsp;&nbsp;行过长时间将超出部分舍弃  

-x&nbsp;&lt;数字&gt;&nbsp;将“tab”键显示为规定的数字空格  

**按键：**  

/字符串：向下搜索“字符串”的功能  

?字符串：向上搜索“字符串”的功能  

n：重复前一个搜索(与&nbsp;/&nbsp;或&nbsp;?&nbsp;有关)  

N：反向重复前一个搜索(与&nbsp;/&nbsp;或&nbsp;?&nbsp;有关)  

b&nbsp;&nbsp;向后翻一页  

d&nbsp;&nbsp;向后翻半页  

h&nbsp;&nbsp;显示帮助界面  

Q&nbsp;&nbsp;退出less&nbsp;命令  

u&nbsp;&nbsp;向前滚动半页  

y&nbsp;&nbsp;向前滚动一行  

空格键&nbsp;滚动一页  

回车键&nbsp;滚动一行  

箭头上/下向前向后滚动一行  

[pagedown]：&nbsp;向下翻动一页  

[pageup]：&nbsp;&nbsp;&nbsp;向上翻动一页  

**详细选项**：  

-?, --help  

显示帮助信息，等于交互式命令 h  

-a, --search-skip-screen  

向前搜索默认从当前屏幕的首行开始，向后搜索默认从当前屏幕的末行开始。该选项使得向前搜索从屏幕末行的下一行开始，向后搜索从当前屏幕首行的前一行开始，即跳过屏幕内容。重复搜索命令 n 或 N 不受该选项影响  

-A, --SEARCH-SKIP-SCREEN  

向前搜索跳过屏幕首行到目标行，向后搜索跳过屏幕末行到目标行。重复搜索命令 n 或 N 受该选项影响  

-bN, --buffers=N  

设置缓冲区的大小为 N，单位 KB。如果 N 为 -1，表示缓冲区大小没有限制  

-B, --auto-buffers  

默认情况下，如果数据是从管道读取，缓存大小按照所需数据大小自动分配，如果管道数据较大，会导致大量内存被占用。-B 选项将关闭缓存的自动分配，采用 64K 或者 -b 选项指定的大小。警告：使用 -B 可能会导致错误的显示，因为只有最近查看的管道数据部分保留在内存中；任何以前的数据都会丢失  

-d, --dumb  

如果终端是哑终端（dumb terminal），则抑制错误消息的正常显示  

-e, --quit-at-eof  

当 less 第二次到达文件末尾时，自动退出。默认情况需要 q 命令  

-E, --QUIT-AT-EOF  

当 less 第已次到达文件末尾时，自动退出。默认情况需要 q 命令  

-f, --force  

强迫打开特殊文件，例如外围设备代号、目录和二进制文件  

-F, --quit-if-one-screen  

如果文件全部内容可以在一个屏幕内显示，less 自动退出  

-g, --hilite-search  

不加亮显示搜索到的所有关键词，仅显示当前显示的关键字，以提高显示速度  

-G, --HILITE-SEARCH  

不加亮显示搜索到的关键词，当前显示的关键字也不加亮  

--old-bot  

恢复到旧的屏幕底部。如果长行在到达终端边界时没有正确换行时可能需要该选项  

-hN, --max-back-scroll=N  

指定向后滚动的行数为 N  

-i, --ignore-case  

搜索时忽略大小写。如果正则表达式中包含大写字母则不忽略  

-I, --IGNORE-CASE  

搜索时忽略大小写。如果正则表达式中包含大写字母也忽略  

-jN, --jump-target=n  

指定屏幕中搜索的开始行。N 可以是正数（1 屏幕的第一行，2 屏幕的第二行），也可以是负数（-1 屏幕的倒数第一行，-2 屏幕的倒数第二行），还可以是分数（.5 屏幕的中间行，.3 屏幕的十分之三行）  

-kFILE or --lesskey-file=FILE  

将指定的文件作为 lesskey 文件。-k 选项可以出现多次  

-K, --quit-on-intr  

使 less 遇到 SIGINT 信号（Ctrl + C）时以状态码 2 立即退出  

-L, --no-lessopen  

忽略环境变量 LESSOPEN  

-m, --long-prompt  

显示类似 more 命令的百分比  

-M, --LONG-PROMPT  

显示类似 more 命令的百分比，此外还显示屏幕内容的行范围  

-n, --line-numbers  

不使用行号，以提高效率（缺省行为）。  

-N, --LINE-NUMBERS  

显示行号  

-oFILE, --log-file=FILE  

将输入的数据拷贝至指定的文件。一般输入的文件是个管道时使用该选项。如果指定的文件已经存在，则覆盖写入前请求二次确认  

-OFILE, --LOG-FILE=FILE  

类似于 -o 选项，不同的是覆盖写入已经存在的文件前不请求二次确认  

-pPATTERN or --pattern=PATTERN  

搜索符合指定模式的内容，等同于选项 +/PATTERN  

-PPROMPT, --prompt=PROMPT  

更改提示的内容为指定的内容。这个选项通常放在 LESS 环境变量中，而不是出现在命令行选项。该选项必须是 LESS 变量的最后一个选项，或者以美元符号终止。比如 -Ps 后面跟一个字符串会将默认（简短）提示符更改为该字符串。-Pm 改变选项 -m 的提示。-PM 更改 -M 的提示。-Ph 改变帮助内容的提示。-P= 更改由 = 命令打印的消息。-Pw 更改在等待数据时打印的消息（在 F 命令中）  

-q, --quiet, --silent  

导致适度的“静音”操作。比如如果试图滚动到文件末尾之后或文件开头之前，则不响终端铃  

-Q, --QUIET, --SILENT  

完全静音，终端铃永远不会响  

-r, --raw-control-chars  

显示原始的控制字符。比如 ^@ 表示空字符，^A 表示字符SOH（start of headline）。警告：使用该选项后不能保证终端能够正常的显示文件内容，因为终端依赖控制字符来格式化文件内容  

-R, --RAW-CONTROL-CHARS  

与 -r 类似，但只有 ANSI颜色转义序列以原始形式输出。与 -r 不同的是，屏幕外观在大多数情况下都得到了正确的维护  

-s, --squeeze-blank-lines  

显示连续空行为一行  

-S, --chop-long-lines  

显示长行时进行截断（chop）而不是换行（wrap）  

-tTAG, --tag=TAG  

指明标签  

-TTAGSFILE or --tag-file=TAGSFILE  

指明标签文件  

-u, --underline-special  

退格与回车作为可打印字符对待  

-U, --UNDERLINE-SPECIAL  

退格与回车作为控制字符对待  

-V, --version  

显示版本信息并退出  

-w, --hilite-unread  

临时高亮显示下一页的第一个新行  

-W, --HILITE-UNREAD  

类似于 -w，但在任何大于一行的向前移动命令之后，临时高亮显示第一个新行  

-xN,... or --tabs=N,...  

设置 tab 的位置  

-X, --no-init  

禁止向终端发送 termcap 初始化和去初始化字符串。如果删除初始化字符串做了一些不必要的事情，比如清除屏幕，这有时是可取的  

-yN, --max-forw-scroll=N  

指定向前滚动的最大行数  

-[z]N, --window=N  

指定滚动一屏所能的滚动的行数。如果 N 是负数，表示全屏能够显示的行数减去 N  

-"CC, --quotes=CC  

更改文件名引用字符。如果您试图命名一个包含空格和引号字符的文件，这可能是必要的  

-\~, --tilde  

文件结束后的行通常显示为单个波浪线(\~)。此选项使文件结束后的行显示为空行  

-#, --shift  

指定要在 RIGHTARROW 和 LEFTARROW 命令中水平滚动的默认位置数。如果指定的数字为零，则将默认位置数设置为屏幕宽度的一半。或者，可以将数字指定为屏幕宽度的分数，以小数点开始:.5是屏幕宽度的一半，.3是屏幕宽度的三分之三，以此类推。如果将数字指定为分数，则在调整终端窗口的大小时将重新计算滚动条位置的实际数量，从而使实际滚动条保持在屏幕宽度的指定分数  

--follow-name  

通常，如果在执行 F 命令时重命名输入文件，less 将继续显示原始文件的内容，尽管它的名称发生了更改。如果指定了——following -name，那么在F命令期间less将定期尝试按名称重新打开文件。如果重新打开成功，并且文件与原始文件不同(这意味着创建的新文件与原始文件(现在重命名)同名)，less将显示新文件的内容  

--no-keypad  

禁止向终端发送键盘初始化和反初始化字符串。如果小键盘字符串使数字小键盘的行为不受欢迎，这有时是有用的  

--use-backslash  

这个选项改变了后面选项的解释。在 --use-backslash 选项之后，删除选项字符串中的任何反斜杠，并按字面意思处理后面的字符。这允许在选项字符串中包含美元符号  

\--  

该选项标识命令行选项的结束，之后的参数被解释为文件名，当在文件名的首字符是 - 或这 + 时需要使用该选项  

+  

如果命令行选项以 + 开头，则将该选项的其余部分视为初始命令。比如 +G 表示跳转至文件末尾，+/XYZ 表示跳转至匹配 XYZ 的第一行，+NUM 表示从文件第 NUM 行开始显示；如果选项以 ++ 开头，则初始命令将应用于所查看的每个文件，而不仅仅是第一个文件  

### less / more 快捷键  

enter，向下滚动一行  

空格，向下滚动一页，前进  

b，向上滚动一页，后退  

pagedown，向下滚动一页，前进，less不支持  

pageup，向上滚动一页，后退，less不支持  

箭头上下，向上向下滚动一行，more不支持  

f或ctrl+f，向下滚动一页，前进。forward  

b或ctrl+b，向上滚动一页，后退。backward  

### head,显示文件头部  

**# head [-n number] file**  //-n后面接数字，代表显示几行的意思  

\# head test.txt  //默认显示前面10行  

\# head -n 20 test.txt  //显示前20行  

\# head -20 test.txt  // 和head -n 20 test.txt的作用是一样的  

**head命令用来查看文件内容的前多少行或多少字节的内容**。还可以通过awk、sed等命令来获取前多少行，但是相比之下head更擅长轻量，并且比其他都快。  

选项参数：  

-c 用来获取前多少字节的内容。还可加上单位1(byte) 、1k(1KB)、1m(1MB)，默认是字节。  

-n用于获取前多上行  

-q 获取多个文件的时候不显示文件头部  

-v 获取多个文件的内容是显示头部，也是默认选项  

**例子：**  

获取前面10 byte的内容  

1: [root@master lianxi]# head -c 10 test  

2: lwgarmstro[root@master lianxi]# –  

-c 1k 获取前1KB大小的内容，-c 1m 就是获取前1MB字节大小的内容  

1: [root@master lianxi]# head -c 1k /etc/passwd  

2: root:x:0:0:root:/root:/bin/bash  

3: bin:x:1:1:bin:/bin:/sbin/nologin  

4: daemon:x:2:2:daemon:/sbin:/sbin/nologin  

5: adm:x:3:4:adm:/var/adm:/sbin/nologin  

6: lp:x:4:7:lp:/var/spool/lpd:/sbin/nologin  

7: sync:x:5:0:sync:/sbin:/bin/sync  

8:        ......后面省略  

-n number，比如 –n 3就是获取前3行内容  

1: [root@master lianxi]# cat -n /etc/passwd | head -n 3  

2:      1  root:x:0:0:root:/root:/bin/bash  

3:      2  bin:x:1:1:bin:/bin:/sbin/nologin  

4:      3  daemon:x:2:2:daemon:/sbin:/sbin/nologin  

同时获取多个文件的前多上行或字节的内容  

获取多个文件的前多少行或字节 的内容时候，默认会显示头部信息。  

-v 显示头部信息(默认)，-q 不显示头部信息  

1: [root@master lianxi]# head -v -n 1 1.lua  2.lua  

2: ==&gt; 1.lua &lt;==  

3: arr = {23,21,89,289,34,23,1,32,434,21,1}  

4:  

5: ==&gt; 2.lua &lt;==  

6: print("hello world")  

1: [root@master lianxi]# head -q -n 1 1.lua  2.lua  

2: arr = {23,21,89,289,34,23,1,32,434,21,1}  

3: print("hello world")  

特殊用法  

1)有这样的需求，有时会把文件的一些信息写在文件的前多少个字节，比如一些标志信息，写在文件头部，我们可以通过head -c 来获取前多少个字节的头部信息  

1: [root@master lianxi]# head -c 10 data  

2: [datafile][root@master lianxi]#  

2)-n number，可以简写成 -number ，比如获取前5行，可以 –n 5 ，也可以 –5  

1: [datafile][root@master lianxi]# head -5 /etc/passwd  

2: root:x:0:0:root:/root:/bin/bash  

3: bin:x:1:1:bin:/bin:/sbin/nologin  

4: daemon:x:2:2:daemon:/sbin:/sbin/nologin  

5: adm:x:3:4:adm:/var/adm:/sbin/nologin  

6: lp:x:4:7:lp:/var/spool/lpd:/sbin/nologin  

3)行号可以是负数，则表示从第一行开始到倒数第n –1 行，比如 –n –2 则表示从第一行到倒数第3行  

1: [root@master lianxi]# wc -l 1.lua  

2: 7 1.lua  

3: [root@master lianxi]# cat -n 1.lua  | head -n -5  

4:      1  arr = {23,21,89,289,34,23,1,32,434,21,1}  

5:      2  

6: [root@master lianxi]#  

### [tail,显示文件尾部](http://www.cnblogs.com/peida/archive/2012/11/07/2758084.html)  

tail -n number file //从尾部读取number行。和more一样。  

\# tail test.txt  

\# tail -n 2 test.txt  

\# tail -2 test.txt  

tail命令从尾部倒数读取文本文件的内容，还可动态读取文件的新增内容。  

**选项参数:**  

-f 循环读取。动态读取文件尾部新增内容。  

-c&lt;数目&gt; 显示的字节数。从尾部读取多少个字节的信息，默认单位为字节B，还有KB，MB。  

-n&lt;行数&gt; 显示行数。从尾部读取几行，默认是后10行。  

--pid=PID 与-f合用,表示在进程ID,PID死掉之后结束.  

-q, --quiet, --silent 不显示处理信息，不输出给出文件名的首部  

-s, --sleep-interval=S 与-f合用,表示在每次反复的间隔休眠S秒  

-q 读取文件时候，不显示文件头部信息，单个文件默认不显示，多个文件默认显示  

-v 显示详细的处理信息。读取文件时候，显示文件信息。  

[root@master lianxi]# cat -n p|tail -n 2  

51  lwg:x:501:501::/home/lwg:/bin/bash  

52  test:x:502:502::/home/test:/bin/bash  

tail 默认读取尾部十行  

1: [root@master lianxi]#  cat -n p | tail  

2:     43  xfs:x:43:43:X Font Server:/etc/X11/fs:/sbin/nologin  

3:     44  gdm:x:42:42::/var/gdm:/sbin/nologin  

4:     45  sabayon:x:86:86:Sabayon user:/home/sabayon:/sbin/nologin  

5:     46  centos1:x:500:500:centos1:/home/centos1:/bin/bash  

6:     47  mysql:x:27:27:MySQL Server:/var/lib/mysql:/bin/bash  

7:     48  memcached:x:103:105:Memcached daemon:/var/run/memcached:/sbin/nologin  

8:     49  nginx:x:104:106:Nginx user:/var/lib/nginx:/bin/false  

9:     50  postfix:x:89:89::/var/spool/postfix:/sbin/nologin  

10:     51  lwg:x:501:501::/home/lwg:/bin/bash  

11:     52  test:x:502:502::/home/test:/bin/bash  

-v 显示文件头部，读取单个文件，默认是不显示的，读取多个文件，默认是显示的  

1: [root@master lianxi]# tail -n 2 -v p  

2: ==&gt; p &lt;==  

3: lwg:x:501:501::/home/lwg:/bin/bash  

4: test:x:502:502::/home/test:/bin/bash  

-q 不显示头部信息，读取单个文件，默认是不显示的，读取多个文件，默认是显示的  

1: [root@master lianxi]# tail -n 2 p p1  

2: ==&gt; p &lt;==  

3: lwg:x:501:501::/home/lwg:/bin/bash  

4: test:x:502:502::/home/test:/bin/bash  

5:  

6: ==&gt; p1 &lt;==  

7: lwg:x:501:501::/home/lwg:/bin/bash  

8: test:x:502:502::/home/test:/bin/bash  

9: [root@master lianxi]# tail -q -n 2 p p1  

10: lwg:x:501:501::/home/lwg:/bin/bash  

11: test:x:502:502::/home/test:/bin/bash  

12: lwg:x:501:501::/home/lwg:/bin/bash  

13: test:x:502:502::/home/test:/bin/bash  

-c 读取末尾指定字节的内容  

默认是以字节为单位，还可以指定k(KB)、m(MB)等单位  

1: [root@master lianxi]# tail -c 10 p  

2: /bin/bash  

-f 动态读取文件尾部新增的内容，通过CTRL + C来结束  

通常还和grep连用，过滤出动态新增的指定内容  

特殊说明  

1)tail –f 动态读取文件内容，内部while循环，每隔很短时间，从上次读的结束为止开始，读取文件新增内容。  

总结  

tail命令从尾部倒数读取文本文件的内容，还可动态读取文件的新增内容。  

**实例：循环查看文件内容**  

#&nbsp;ping&nbsp;192.168.120.204&nbsp;&gt;&nbsp;test.log&nbsp;&amp;  

[1]&nbsp;11891#&nbsp;tail&nbsp;-f&nbsp;test.log  

PING&nbsp;192.168.120.204&nbsp;(192.168.120.204)&nbsp;56(84)&nbsp;bytes&nbsp;of&nbsp;data.  

64&nbsp;bytes&nbsp;from&nbsp;192.168.120.204:&nbsp;icmp\_seq=1&nbsp;ttl=64&nbsp;time=0.038&nbsp;ms  

64&nbsp;bytes&nbsp;from&nbsp;192.168.120.204:&nbsp;icmp\_seq=2&nbsp;ttl=64&nbsp;time=0.036&nbsp;ms  

64&nbsp;bytes&nbsp;from&nbsp;192.168.120.204:&nbsp;icmp\_seq=3&nbsp;ttl=64&nbsp;time=0.033&nbsp;ms  

64&nbsp;bytes&nbsp;from&nbsp;192.168.120.204:&nbsp;icmp\_seq=4&nbsp;ttl=64&nbsp;time=0.027&nbsp;ms  

64&nbsp;bytes&nbsp;from&nbsp;192.168.120.204:&nbsp;icmp\_seq=5&nbsp;ttl=64&nbsp;time=0.032&nbsp;ms  

ping&nbsp;192.168.120.204&nbsp;&gt;&nbsp;test.log&nbsp;&amp;&nbsp;//在后台ping远程主机。并输出文件到test.log；这种做法也使用于一个以上的文件监视。用ctrl+c来终止。  

### [nl,浏览文字文件的内容](http://www.cnblogs.com/peida/archive/2012/11/01/2749048.html),并加上行号  

**nl&nbsp;[选项]...&nbsp;[文件]...** //计算文件中行号  

**选项：**  

-b&nbsp;&nbsp;：指定行号指定的方式，主要有两种：  

-b&nbsp;a&nbsp;：表示不论是否为空行，也同样列出行号(类似&nbsp;cat&nbsp;-n)；  

-b&nbsp;t&nbsp;：如果有空行，空的那一行不要列出行号(默认值)；  

-n&nbsp;&nbsp;：列出行号表示的方法，主要有三种：  

-n&nbsp;ln&nbsp;：行号在萤幕的最左方显示；  

-n&nbsp;rn&nbsp;：行号在自己栏位的最右方显示，且不加&nbsp;0&nbsp;；  

-n&nbsp;rz&nbsp;：行号在自己栏位的最右方显示，且加&nbsp;0&nbsp;；  

-w&nbsp;&nbsp;：行号栏位的占用的位数。  

-p&nbsp;在逻辑定界符处不重新开始计算。  

nl&nbsp;可以将输出的文件内容自动的加上行号。其默认的结果与&nbsp;cat&nbsp;-n&nbsp;有点不太一样，&nbsp;nl&nbsp;可以将行号做比较多的显示设计，包括位数与是否自动补齐&nbsp;0&nbsp;等等的功能。  

nl&nbsp;命令读取&nbsp;File&nbsp;参数(缺省情况下标准输入)，计算输入中的行号，将计算过的行号写入标准输出。&nbsp;在输出中，nl&nbsp;命令根据您在命令行中指定的标志来计算左边的行。&nbsp;输入文本必须写在逻辑页中。每个逻辑页有头、主体和页脚节(可以有空节)。&nbsp;除非使用&nbsp;-p&nbsp;标志，nl&nbsp;命令在每个逻辑页开始的地方重新设置行号。&nbsp;可以单独为头、主体和页脚节设置行计算标志(例如，头和页脚行可以被计算然而文本行不能)。  

**实例一：用&nbsp;nl&nbsp;列出&nbsp;log2012.log&nbsp;的内容**  

#&nbsp;nl&nbsp;log2012.log  

1&nbsp;&nbsp;2012-01  

2&nbsp;&nbsp;2012-02  

**说明：** 文件中的空白行，nl&nbsp;不会加上行号  

**实例二：用&nbsp;nl&nbsp;列出&nbsp;log2012.log&nbsp;的内容，空白行也加上行号**  

#&nbsp;nl&nbsp;-b&nbsp;a&nbsp;log2012.log  

1&nbsp;&nbsp;2012-01  

2&nbsp;&nbsp;2012-02  

3  

4  

**实例3：让行号前面自动补上0,统一输出格式**  

#&nbsp;nl&nbsp;-b&nbsp;a&nbsp;-n&nbsp;rz&nbsp;log2014.log  

000001&nbsp;&nbsp;2014-01  

000002&nbsp;&nbsp;2014-02  

000003&nbsp;&nbsp;2014-03  

000004&nbsp;&nbsp;2014-04  

000005&nbsp;&nbsp;2014-05  

000006&nbsp;&nbsp;2014-06  

000007&nbsp;&nbsp;2014-07  

000008&nbsp;&nbsp;2014-08  

000009&nbsp;&nbsp;2014-09  

000010&nbsp;&nbsp;2014-10  

000011&nbsp;&nbsp;2014-11  

000012&nbsp;&nbsp;2014-12  

000013&nbsp;&nbsp;=======  

#&nbsp;nl&nbsp;-b&nbsp;a&nbsp;-n&nbsp;rz&nbsp;-w&nbsp;3&nbsp;log2014.log  

001&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-01  

002&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-02  

003&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-03  

004&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-04  

005&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-05  

006&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-06  

007&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-07  

008&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-08  

009&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-09  

010&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-10  

011&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-11  

012&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2014-12  

013&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=======  

**说明：** nl&nbsp;-b&nbsp;a&nbsp;-n&nbsp;rz&nbsp;命令行号默认为六位，要调整位数可以加上参数&nbsp;-w&nbsp;3&nbsp;调整为3位。  

### wc,文件内容统计  

\$ wc -c test.txt  

\$ cat test.txt | wc -c  

\$ ls -l | wc -l  //统计文件数  

**wc [-lcmwL] file**  

-l 统计行数  

-L 统计最长行的长度  

-c 统计字节数  

-m统计字符数  

-w 统计单词数。是以空白空格、制表符、换行符等作为单词分隔符，来统计分隔符的。注意此处和中文逻辑不同。  

\$ cat /etc/man\_db.conf | wc  

131 723 5171  //三个数字分别代表：行、字数、字符数  

例：我知道使用 last 可以输出登入者，但是 last 最后两行并非账号内容，那么请问，我该如何以一行指令串取得登入系统的总人次？  

\$ last | grep [a-zA-Z] | grep -v 'wtmp' | grep -v 'reboot' | &gt; grep -v 'unknown' |wc -l  

由于 last 会输出空白行, wtmp, unknown, reboot 等无关账号登入的信息，因此，我利用grep 取出非空白行，以及去除上述关键词那几行，再计算行数，就能够了解。  

## 二、文件和目录操作2  

### tee,重定向输出到多个文件。  

**\$ ls | tee ls.txt**  

tee [-ai][--help][--version][file...]  

-a或--append 　追加到既有文件的后面，而非覆盖它．  

-i-i或--ignore-interrupts 　忽略中断信号。  

--help 　在线帮助。  

--version 　显示版本信息。  

tee重定向输出到多个文件。以标准输入作为输入，标准输出和文件作为输出。  

tee指令会从标准输入设备读取数据，将其内容输出到标准输出设备，同时保存成文件。可以用于既想看到标准输出，又想将标准输出保存到文件中的情况。  

要注意的是：在使用管道线时，前一个命令的标准错误输出不会被tee读取。  

tee -&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//输出到标准输出两次  

tee - -&nbsp; &nbsp; //输出到标准输出三次  

tee file1 file2 -&nbsp; &nbsp; //输出到标准输出两次,并写到那两个文件中  

ls | tee file  

ls "\*"&nbsp;2&gt;&amp;1&nbsp;| tee ls.txt&nbsp;//把标准错误也被tee读取  

【举例】  

\*用tee生成一个文件，包含你敲入的内容：  

\$tee testfile  

这样，会提示要你用标准输入输入内容，然后敲回车会将你输入的内容写入testfile和输出到标准输出，如果用[Ctrl]d结束输入([Ctrl]c也行)。如果原来testfile有内容，将会覆盖。  

\*把内容追加到文件的末尾行：  

\$tee -a testfile  

结果类似上，不过如果原来testfile有内容则不会覆盖而是追加。  

\*生成一个文件，敲入的时候，不接受中断信号：  

\$tee -i testfile  

结果同testfile，不过不会接收中断信号，只能用[Ctrl]d结束，而不能用[Ctrl]c了。  

\*执行ls列出目录文件同时将输出保存到文件test中：  

\$ls | tee test  

这样，会像平时一样执行ls命令并将当前目录的文件名输出到标准输出。另外由于进行了tee命令，所以会生成一个test文件，这个test文件的内容和标准输出的内容一样。  

### [diff,差异比较](http://www.cnblogs.com/peida/archive/2012/12/12/2814048.html)  

**实例1：比较两个文件**  

**#&nbsp;diff&nbsp;log2014.log&nbsp;log2013.log**  

3c3  

&lt;&nbsp;2014-03       //&lt;表示左边的文件diff&nbsp;log2014.log  

---             //中间用---隔开  

&gt;&nbsp;2013-03       //&gt;表示右边的文件log2013.log  

8c8  

&lt;&nbsp;2013-07  

\---  

&gt;&nbsp;2013-08  

11,12d10  

&lt;&nbsp;2013-11  

&lt;&nbsp;2013-12  

**说明：** 上面的“3c3”和“8c8”表示log2013log文件相比log2014.log在3行和第8行内容有所改变；"11,12d10"表示第二个文件比第一个文件删除了第11和12行。  

**diff&nbsp;的normal&nbsp;显示格式有三种提示: a&nbsp;-&nbsp;add、c&nbsp;-&nbsp;change、d&nbsp;-&nbsp;delete。**  

注释：**diff file1 file2**，**以file1为基础**，**在file1的基础上file2相对于file1的差异、file2比file1增加\*\*\*、修改\*\*\*、删除\*\*\***。  

\$ diff wifi.md wifi2.md  

![](images/a20d535b08539a81efa5a809e4aea26cab82abd297c60e540a607ea5b9a1eb53.jpg)  

\$ diff wifi.md wifi2.md -U0 //和git diff显示方式一样，-U0表示不显示相邻行  

![](images/a5fb3383d8fe7ae3bb95550e25e2ce53242411b9a9b7be539b8fb8ee506adf19.jpg)  

\$ diff wifi.md wifi2.md -U1 //和git diff显示方式一样，-U1表示显示相邻1行  

![](images/112e80c002ce251b1371ca0711a78011dd50d5cf6d11eb71ac308e4e31f1b88d.jpg)  

diff&nbsp;命令是&nbsp;linux上非常重要的工具，用于比较文件的内容，特别是比较两个版本不同的文件以找到改动的地方。diff在命令行中打印每一个行的改动。最新版本的diff还支持二进制文件。diff程序的输出被称为补丁&nbsp;(patch)，因为Linux系统中还有一个patch程序，可以根据diff的输出将a.c的文件内容更新为b.c。diff是svn、cvs、git等版本控制工具不可或缺的一部分。  

**diff[参数][文件1或目录1][文件2或目录2]**  

diff命令能比较单个文件或者目录内容。如果指定比较的是文件，则只有当输入为文本文件时才有效。以逐行的方式，比较文本文件的异同处。如果指定比较的是目录的的时候，diff&nbsp;命令会比较两个目录下名字相同的文本文件。列出不同的二进制文件、公共子目录和只在一个目录出现的文件。  

选项参数：  

-&nbsp;　指定要显示多少行的文本。此参数必须与-c或-u参数一并使用。  

-a或--text&nbsp;　diff预设只会逐行比较文本文件。  

-b或--ignore-space-change&nbsp;　不检查空格字符的不同。  

-B或--ignore-blank-lines&nbsp;　不检查空白行。  

-c&nbsp;　显示全部内文，并标出不同之处。  

-C或--context&nbsp;　与执行"-c-"指令相同。  

-d或--minimal&nbsp;　使用不同的演算法，以较小的单位来做比较。  

-D或ifdef&nbsp;　此参数的输出格式可用于前置处理器巨集。  

-e或--ed&nbsp;　此参数的输出格式可用于ed的script文件。  

-f或-forward-ed&nbsp;　输出的格式类似ed的script文件，但按照原来文件的顺序来显示不同处。  

-H或--speed-large-files&nbsp;　比较大文件时，可加快速度。  

-l或--ignore-matching-lines&nbsp;　若两个文件在某几行有所不同，而这几行同时都包含了选项中指定的字符或字符串，则不显示这两个文件的差异。  

-i或--ignore-case&nbsp;　不检查大小写的不同。  

-l或--paginate&nbsp;　将结果交由pr程序来分页。  

-n或--rcs&nbsp;　将比较结果以RCS的格式来显示。  

-N或--new-file&nbsp;　在比较目录时，若文件A仅出现在某个目录中，预设会显示：Only&nbsp;in目录：文件A若使用-N参数，则diff会将文件A与一个空白的文件比较。  

-p&nbsp;　若比较的文件为C语言的程序码文件时，显示差异所在的函数名称。  

-P或--unidirectional-new-file&nbsp;　与-N类似，但只有当第二个目录包含了一个第一个目录所没有的文件时，才会将这个文件与空白的文件做比较。  

-q或--brief&nbsp;　仅显示有无差异，不显示详细的信息。  

-r或--recursive&nbsp;　比较子目录中的文件。  

-s或--report-identical-files&nbsp;　若没有发现任何差异，仍然显示信息。  

-S或--starting-file&nbsp;　在比较目录时，从指定的文件开始比较。  

-t或--expand-tabs&nbsp;　在输出时，将tab字符展开。  

-T或--initial-tab&nbsp;　在每行前面加上tab字符以便对齐。  

-u,-U或--unified=&nbsp;　以合并的方式来显示文件内容的不同。  

-v或--version&nbsp;　显示版本信息。  

-w或--ignore-all-space&nbsp;　忽略全部的空格字符。  

-W或--width&nbsp;　在使用-y参数时，指定栏宽。  

-x或--exclude&nbsp;　不比较选项中所指定的文件或目录。  

-X或--exclude-from&nbsp;　您可以将文件或目录类型存成文本文件，然后在=中指定此文本文件。  

-y或--side-by-side&nbsp;　以并列的方式显示文件的异同之处。  

--help&nbsp;　显示帮助。  

--left-column&nbsp;　在使用-y参数时，若两个文件某一行内容相同，则仅在左侧的栏位显示该行内容。  

--suppress-common-lines&nbsp;　在使用-y参数时，仅显示不同之处。  

**实例2：并排格式输出**  

[root@localhost&nbsp;test3]#&nbsp;diff&nbsp;log2014.log&nbsp;log2013.log&nbsp;&nbsp;-y&nbsp;-W&nbsp;50  

2013-01&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-01  

2013-02&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-02  

2014-03&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;2013-03  

2013-04&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-04  

2013-05&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-05  

2013-06&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-06  

2013-07&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-07  

2013-07&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;2013-08  

2013-09&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-09  

2013-10&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-10  

2013-11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;  

2013-12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;  

[root@localhost&nbsp;test3]#&nbsp;diff&nbsp;log2013.log&nbsp;log2014.log&nbsp;&nbsp;-y&nbsp;-W&nbsp;50  

2013-01&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-01  

2013-02&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-02  

2013-03&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;2014-03  

2013-04&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-04  

2013-05&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-05  

2013-06&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-06  

2013-07&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-07  

2013-08&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;2013-07  

2013-09&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-09  

2013-10&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-10  

&gt;&nbsp;2013-11  

&gt;&nbsp;2013-12  

**说明：**  

“|”表示前后2个文件内容有不同  

“&lt;”表示后面文件比前面文件少了1行内容  

“&gt;”表示后面文件比前面文件多了1行内容  

**实例3：上下文输出格式**  

[root@localhost&nbsp;test3]#&nbsp;diff&nbsp;log2013.log&nbsp;log2014.log&nbsp;&nbsp;-c  

\*\*\*&nbsp;log2013.log&nbsp;2012-12-07&nbsp;16:36:26.000000000&nbsp;+0800  

---&nbsp;log2014.log&nbsp;2012-12-07&nbsp;18:01:54.000000000&nbsp;+0800  

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  

\*\*\*&nbsp;1,10&nbsp;\*\*\*\*  

2013-01  

2013-02  

!&nbsp;2013-03  

2013-04  

2013-05  

2013-06  

2013-07  

!&nbsp;2013-08  

2013-09  

2013-10  

---&nbsp;1,12&nbsp;----  

2013-01  

2013-02  

!&nbsp;2014-03  

2013-04  

2013-05  

2013-06  

2013-07  

!&nbsp;2013-07  

2013-09  

2013-10  

+&nbsp;2013-11  

+&nbsp;2013-12[root@localhost&nbsp;test3]#&nbsp;diff&nbsp;log2014.log&nbsp;log2013.log&nbsp;&nbsp;-c  

\*\*\*&nbsp;log2014.log&nbsp;2012-12-07&nbsp;18:01:54.000000000&nbsp;+0800  

---&nbsp;log2013.log&nbsp;2012-12-07&nbsp;16:36:26.000000000&nbsp;+0800  

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  

\*\*\*&nbsp;1,12&nbsp;\*\*\*\*  

2013-01  

2013-02  

!&nbsp;2014-03  

2013-04  

2013-05  

2013-06  

2013-07  

!&nbsp;2013-07  

2013-09  

2013-10  

-&nbsp;2013-11  

-&nbsp;2013-12  

---&nbsp;1,10&nbsp;----  

2013-01  

2013-02  

!&nbsp;2013-03  

2013-04  

2013-05  

2013-06  

2013-07  

!&nbsp;2013-08  

2013-09  

2013-10[root@localhost&nbsp;test3]#  

**说明：**  

这种方式在开头两行作了比较文件的说明，这里有三中特殊字符：  

“＋”&nbsp;比较的文件的后者比前着多一行  

“－”&nbsp;比较的文件的后者比前着少一行  

“！”&nbsp;比较的文件两者有差别的行  

**实例4：统一格式输出**  

[root@localhost&nbsp;test3]#&nbsp;diff&nbsp;log2014.log&nbsp;log2013.log&nbsp;&nbsp;-u  

---&nbsp;log2014.log&nbsp;2012-12-07&nbsp;18:01:54.000000000&nbsp;+0800  

+++&nbsp;log2013.log&nbsp;2012-12-07&nbsp;16:36:26.000000000&nbsp;+0800  

@@&nbsp;-1,12&nbsp;+1,10&nbsp;@@  

2013-01  

2013-02  

-2014-03  

+2013-03  

2013-04  

2013-05  

2013-06  

2013-07  

-2013-07  

+2013-08  

2013-09  

2013-10  

-2013-11  

-2013-12  

**说明：**  

它的第一部分，也是文件的基本信息：  

---&nbsp;log2014.log&nbsp;2012-12-07&nbsp;18:01:54.000000000&nbsp;+0800  

+++&nbsp;log2013.log&nbsp;2012-12-07&nbsp;16:36:26.000000000&nbsp;+0800  

"---"表示变动前的文件，"+++"表示变动后的文件。  

第二部分，变动的位置用两个@作为起首和结束。  

@@&nbsp;-1,12&nbsp;+1,10&nbsp;@@  

前面的"-1,12"分成三个部分：减号表示第一个文件(即log2014.log)，"1"表示第1行，"12"表示连续12行。合在一起，就表示下面是第一个文件从第1行开始的连续12行。同样的，"+1,10"表示变动后，成为第二个文件从第1行开始的连续10行。  

**实例5：比较文件夹不同**  

**命令：**  

diff&nbsp;&nbsp;test3&nbsp;test6  

**输出：**  

#&nbsp;diff&nbsp;test3&nbsp;test6  

Only&nbsp;in&nbsp;test6:&nbsp;linklog.log  

Only&nbsp;in&nbsp;test6:&nbsp;log2012.log  

diff&nbsp;test3/log2013.log&nbsp;test6/log2013.log  

1,10c1,3  

&lt;&nbsp;2013-01  

&lt;&nbsp;2013-02  

&lt;&nbsp;2013-03  

&lt;&nbsp;2013-04  

&lt;&nbsp;2013-05  

&lt;&nbsp;2013-06  

&lt;&nbsp;2013-07  

&lt;&nbsp;2013-08  

&lt;&nbsp;2013-09  

&lt;&nbsp;2013-10  

\---  

&gt;&nbsp;hostnamebaidu=baidu.com  

&gt;&nbsp;hostnamesina=sina.com  

&gt;&nbsp;hostnames=true  

diff&nbsp;test3/log2014.log&nbsp;test6/log2014.log  

1,12d0  

&lt;&nbsp;2013-01  

&lt;&nbsp;2013-02  

&lt;&nbsp;2014-03  

&lt;&nbsp;2013-04  

&lt;&nbsp;2013-05  

&lt;&nbsp;2013-06  

&lt;&nbsp;2013-07  

&lt;&nbsp;2013-07  

&lt;&nbsp;2013-09  

&lt;&nbsp;2013-10  

&lt;&nbsp;2013-11  

&lt;&nbsp;2013-12  

Only&nbsp;in&nbsp;test6:&nbsp;log2015.log  

Only&nbsp;in&nbsp;test6:&nbsp;log2016.log  

Only&nbsp;in&nbsp;test6:&nbsp;log2017.log  

**说明：**  

**实例6：比较两个文件不同，并生产补丁**  

[root@localhost&nbsp;test3]#&nbsp;diff&nbsp;-ruN&nbsp;log2013.log&nbsp;log2014.log&nbsp;&gt;patch.log  

[root@localhost&nbsp;test3]#&nbsp;ll  

总计&nbsp;12  

-rw-r--r--&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;80&nbsp;12-07&nbsp;16:36&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;96&nbsp;12-07&nbsp;18:01&nbsp;log2014.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;248&nbsp;12-07&nbsp;21:33&nbsp;patch.log  

[root@localhost&nbsp;test3]#&nbsp;cat&nbsp;patc.log  

cat:&nbsp;patc.log:&nbsp;没有那个文件或目录  

[root@localhost&nbsp;test3]#&nbsp;cat&nbsp;patch.log  

---&nbsp;log2013.log&nbsp;2012-12-07&nbsp;16:36:26.000000000&nbsp;+0800  

+++&nbsp;log2014.log&nbsp;2012-12-07&nbsp;18:01:54.000000000&nbsp;+0800  

@@&nbsp;-1,10&nbsp;+1,12&nbsp;@@  

2013-01  

2013-02  

-2013-03  

+2014-03  

2013-04  

2013-05  

2013-06  

2013-07  

-2013-08  

+2013-07  

2013-09  

2013-10  

+2013-11  

**说明：**  

**实例7：打补丁**  

[root@localhost&nbsp;test3]#&nbsp;cat&nbsp;log2013.log  

2013-01  

2013-02  

2013-03  

2013-04  

2013-05  

2013-06  

2013-07  

2013-08  

2013-09  

2013-10  

[root@localhost&nbsp;test3]#&nbsp;patch&nbsp;log2013.log&nbsp;patch.log  

patching&nbsp;file&nbsp;log2013.log  

[root@localhost&nbsp;test3]#  

[root@localhost&nbsp;test3]#&nbsp;cat&nbsp;log2013.log  

2013-01  

2013-02  

2014-03  

2013-04  

2013-05  

2013-06  

2013-07  

2013-07  

2013-09  

2013-10  

2013-11  

### icdiff,增强比较工具  

\$ **icdiff wifi.md wifi2.md -HN -U 2**  

**icdiff : improved colored diff**, **side-by-side highlighted command line diffs.** 以类似beyondcompare的方式显示差异，彩色、分两排显示差异。  

icdiff是用python写的一个脚本。icdiff可以用作git/svn的比较工具，参考git/svn文档。  

从[https://github.com/jeffkaufman/icdiff](https://github.com/jeffkaufman/icdiff)下载，将icdiff放到\~/bin目录，就可以直接使用了。在git中使用icdiff，还需要将git-icdiff拷贝到\~/bin目录。  

Cygwin放到cygwin64\usr\local\bin目录，或PATH中的目录。  

icdiff和diff显示结果对比：  

\$ icdiff wifi.md wifi2.md -HN -U 1  

![](images/aeea4d3e2d471def4c25a9c6be3878ee24c62ddf7ac6fe2518bdb081cafd0d0d.jpg)  

对比diff的显示  

![](images/a20d535b08539a81efa5a809e4aea26cab82abd297c60e540a607ea5b9a1eb53.jpg)  

icdiff官网：https://www.jefftk.com/icdiff、https://github.com/jeffkaufman/icdiff  

\$ **icdiff**  

Usage: icdiff [options] left\_file right\_file  

Show differences between files in a two column view.  

This is especially helpful for identifying and understanding small changes within existing lines.  

Options:  

--version             show program's version number and exit  

-h, --help            show this help message and exit  

--cols=COLS         specify the width of the screen. Autodetection is Unix only  

--encoding=ENCODING   specify the file encoding; defaults to utf8  

-E MATCHER, --exclude-lines=MATCHER  

Do not diff lines that match this regex. Not  

compatible with the 'line-numbers' option  

--head=HEAD       consider only the first N lines of each file  

-H, --highlight       color by changing the background color instead of the  

foreground color.  Very fast, ugly, displays all changes  

-L LABELS, --label=LABELS  

override file labels with arbitrary tags. Use twice,  

one for each file. You may include the formatting  

strings '{path}' and '{basename}'  

-N, --line-numbers    generate output with line numbers. Not compatible with the 'exclude-lines' option.  

--no-bold             use non-bold colors; recommended for solarized  

--no-headers          don't label the left and right sides with their file names  

--output-encoding=OUTPUT\_ENCODING  

specify the output encoding; defaults to utf8  

-r, --recursive       recursively compare subdirectories  

-s, --report-identical-files   report when two files are the same  

--show-all-spaces     color all non-matching whitespace including that which  

is not needed for drawing the eye to changes. Slow,  

ugly, displays all changes  

--tabsize=TABSIZE     tab stop spacing  

-t, --truncate        truncate long lines instead of wrapping them  

-u, --patch           generate patch. This is always true, and only exists for compatibility  

-U NUM, --unified=NUM, --numlines=NUM  

how many lines of context to print; can't be combined with --whole-file  

-W, --whole-file      show the whole file instead of just changed lines and context  

--strip-trailing-cr   strip any trailing carriage return at the end of an input line  

--color-map=COLOR\_MAP  

choose which colors are used for which items. Default  

is --color-map='add:green\_bold,change:yellow\_bold,desc  

ription:blue,line-numbers:white,meta:magenta,separator  

:blue,subtract:red\_bold'.  You don't have to override  

all of them: '--color-map=separator:white,description:cyan  

--is-git-diff         Show the real file name when displaying git-diff result  

### difft,增强比较工具  

snap install difftastic  

snap help refresh  

difftastic --help  

alias difft=dfftastic  

### sort,文件排序  

功能说明：将文本文件内容加以排序,sort可针对文本文件的内容，以行为单位来排序。  

参　　数：  

-b   忽略每行前面开始出的空格字符。  

-c   检查文件是否已经按照顺序排序。  

-d   排序时，处理英文字母、数字及空格字符外，忽略其他的字符。  

-f   排序时，将小写字母视为大写字母。  

-i   排序时，除了040至176之间的ASCII字符外，忽略其他的字符。  

-m   将几个排序好的文件进行合并。  

-M   将前面3个字母依照月份的缩写进行排序。  

-n   依照数值的大小排序。  

-o&lt;输出文件&gt;   将排序后的结果存入指定的文件。  

-r   以相反的顺序来排序。  

-t&lt;分隔字符&gt;   指定排序时所用的栏位分隔字符。  

+&lt;起始栏位&gt;-&lt;结束栏位&gt;   以指定的栏位来排序，范围由起始栏位到结束栏位的前一栏位。  

--help   显示帮助。  

--version   显示版本信息  

1、sort将文件的每一行作为一个单位，相互比较，比较原则是从首字符向后，依次按ASCII码值进行比较，最后将他们按升序输出。  

[root@zhoucentos log]# cat seq  

banana  

apple  

pear  

orange  

[root@zhoucentos log]# sort seq  

apple  

banana  

orange  

pear  

2、sort的-u 选项它的作用很简单，就是在输出行中去除重复行。  

[root@zhoucentos log]# cat seq  

banana  

apple  

pear  

orange  

apple  

pear  

[root@zhoucentos log]# sort -u seq  

apple  

banana  

orange  

pear  

3、&nbsp;sort的-n选项，你有没有遇到过10比2小的情况。我反正遇到过。出现这种情况是由于排序程序将这些数字按字符来排序了，排序程序会先比较1和2，显然1小，所以就将10放在2前面喽。这也是sort的一贯作风。  

[root@zhoucentos log]# cat number  

1  

3  

2  

5  

78  

11  

4  

[root@zhoucentos log]# sort number  

1  

11  

2  

3  

4  

5  

78  

[root@zhoucentos log]# sort -n number  

1  

2  

3  

4  

5  

11  

78  

4、sort的-o选项，想把排序结果输出到原文件中，用重定向可就不行了。  

[root@zhoucentos log]# cat number  

78  

5  

4  

3  

2  

11  

1  

[root@zhoucentos log]# sort -nr number -o number  

[root@zhoucentos log]# cat number  

78  

11  

5  

4  

3  

2  

1  

5、sort的-t选项和-k选项  

[root@zhoucentos log]# cat date&nbsp;  
2017-12-02  
2017-01-09  
2017-10-23  
2017-04-24  

这个文件有三列，列与列之间用“-”隔开了，第一列表示年，第二列表示月，第三列表示日。那么我想以月来排序，也就是以第二列来排序，如何利用sort实现？幸好，sort提供了-t选项，后面可以设定间隔符。指定了间隔符之后，就可以用-k来指定列数了。  

[root@zhoucentos log]# sort -n -k 2 -t'-' date      // -t&lt;分隔字符&gt;&nbsp;&nbsp;&nbsp;指定排序时所用的栏位分隔字符。&nbsp; -k&nbsp;&nbsp;选择以哪个区间进行排序  

2017-01-09  

2017-04-24  

2017-10-23  

2017-12-02  

### uniq,去除文本文件中的重复行  

\$ sort -u file 或cat file | sort -u ，即可实现去重输出。  

一，uniq干什么用的  

**文本中的重复行，如果不是需要的，那就要去除掉**。linux下有其他命令可以去除重复行，但是我觉得uniq还是比较方便的一个。使用uniq的时候要注意以下二点  

1.对文本操作时，它一般会和sort命令进行组合使用，因为uniq 不会检查重复的行，除非它们是相邻的行。如果您想先对输入排序，使用sort -u。  

2.对文本操作时，若域中为先空字符(通常包括空格以及制表符)，然后非空字符，域中字符前的空字符将被跳过  

二，uniq参数说明  

[zhangy@BlackGhost&nbsp;\~]\$&nbsp;uniq&nbsp;--help  

用法：uniq&nbsp;[选项]...&nbsp;[文件]  

从输入文件或者标准输入中筛选相邻的匹配行并写入到输出文件或标准输出。  

不附加任何选项时匹配行将在首次出现处被合并。  

长选项必须使用的参数对于短选项时也是必需使用的。  

-c,&nbsp;--count&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//在每行前加上表示相应行目出现次数的前缀编号  

-d,&nbsp;--repeated&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//只输出重复的行  

-D,&nbsp;--all-repeated&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//只输出重复的行，不过有几行输出几行  

-f,&nbsp;--skip-fields=N&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//-f&nbsp;忽略的段数，-f&nbsp;1&nbsp;忽略第一段  

-i,&nbsp;--ignore-**case**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//不区分大小写  

-s,&nbsp;--skip-chars=N&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//根-f有点像，不过-s是忽略，后面多少个字符&nbsp;-s&nbsp;5就忽略后面5个字符  

-u,&nbsp;--unique&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//去除重复的后，全部显示出来，根mysql的distinct功能上有点像  

-z,&nbsp;--zero-terminated&nbsp;&nbsp;&nbsp;end&nbsp;lines&nbsp;with&nbsp;0&nbsp;byte,&nbsp;not&nbsp;newline  

-w,&nbsp;--check-chars=N&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//对每行第N&nbsp;个字符以后的内容不作对照  

--help&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//显示此帮助信息并退出  

--version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//显示版本信息并退出  

其中-z不知道有什么用  

三，测试文本文件uniqtest  

this&nbsp;is&nbsp;a&nbsp;test  

this&nbsp;is&nbsp;a&nbsp;test  

this&nbsp;is&nbsp;a&nbsp;test  

i&nbsp;am&nbsp;tank  

i&nbsp;love&nbsp;tank  

i&nbsp;love&nbsp;tank  

this&nbsp;is&nbsp;a&nbsp;test  

whom&nbsp;have&nbsp;a&nbsp;try  

WhoM&nbsp;have&nbsp;a&nbsp;try  

you&nbsp;&nbsp;have&nbsp;a&nbsp;try  

i&nbsp;want&nbsp;to&nbsp;abroad  

those&nbsp;are&nbsp;good&nbsp;men  

we&nbsp;are&nbsp;good&nbsp;men  

四，实例详解  

[zhangy@BlackGhost&nbsp;mytest]\$&nbsp;uniq&nbsp;-c&nbsp;uniqtest  

3&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

1&nbsp;i&nbsp;am&nbsp;tank  

2&nbsp;i&nbsp;love&nbsp;tank  

1&nbsp;this&nbsp;is&nbsp;a&nbsp;test&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//和第一行是重复的  

1&nbsp;whom&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;WhoM&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;you&nbsp;&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;i&nbsp;want&nbsp;to&nbsp;abroad  

1&nbsp;those&nbsp;are&nbsp;good&nbsp;men  

1&nbsp;we&nbsp;are&nbsp;good&nbsp;men  

从上例子中我们可以看出，uniq的一个特性，检查重复行的时候，只会检查相邻的行。重复数据，肯定有很多不是相邻在一起的。  

[zhangy@BlackGhost&nbsp;mytest]\$&nbsp;sort&nbsp;uniqtest&nbsp;|uniq&nbsp;-c  

1&nbsp;WhoM&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;i&nbsp;am&nbsp;tank  

2&nbsp;i&nbsp;love&nbsp;tank  

1&nbsp;i&nbsp;want&nbsp;to&nbsp;abroad  

4&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

1&nbsp;those&nbsp;are&nbsp;good&nbsp;men  

1&nbsp;we&nbsp;are&nbsp;good&nbsp;men  

1&nbsp;whom&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;you&nbsp;&nbsp;have&nbsp;a&nbsp;try  

这样就可以解决上个例子中提到的问题  

[zhangy@BlackGhost&nbsp;mytest]\$&nbsp;uniq&nbsp;-d&nbsp;-c&nbsp;uniqtest  

3&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

2&nbsp;i&nbsp;love&nbsp;tank  

uniq -d 只显示重复的行  

[zhangy@BlackGhost&nbsp;mytest]\$&nbsp;uniq&nbsp;-D&nbsp;uniqtest  

this&nbsp;is&nbsp;a&nbsp;test  

this&nbsp;is&nbsp;a&nbsp;test  

this&nbsp;is&nbsp;a&nbsp;test  

i&nbsp;love&nbsp;tank  

i&nbsp;love&nbsp;tank  

uniq -D 只显示重复的行，并且把重复几行都显示出来。他不能和-c一起使用  

[zhangy@BlackGhost&nbsp;mytest]\$&nbsp;uniq&nbsp;-f&nbsp;1&nbsp;-c&nbsp;uniqtest  

3&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

1&nbsp;i&nbsp;am&nbsp;tank  

2&nbsp;i&nbsp;love&nbsp;tank  

1&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

2&nbsp;whom&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;you&nbsp;&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;i&nbsp;want&nbsp;to&nbsp;abroad  

2&nbsp;those&nbsp;are&nbsp;good&nbsp;men&nbsp;&nbsp;&nbsp;//只有一行，显示二行  

在这里those只有一行，显示的却是重复了，这是因为，-f 1 忽略了第一列，检查重复从第二字段开始的。  

[zhangy@BlackGhost&nbsp;mytest]\$&nbsp;uniq&nbsp;-i&nbsp;-c&nbsp;uniqtest  

3&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

1&nbsp;i&nbsp;am&nbsp;tank  

2&nbsp;i&nbsp;love&nbsp;tank  

1&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

2&nbsp;whom&nbsp;have&nbsp;a&nbsp;try&nbsp;&nbsp;//一个大写，一个小写  

1&nbsp;you&nbsp;&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;i&nbsp;want&nbsp;to&nbsp;abroad  

1&nbsp;those&nbsp;are&nbsp;good&nbsp;men  

1&nbsp;we&nbsp;are&nbsp;good&nbsp;men  

检查的时候，不区分大小写  

[zhangy@BlackGhost&nbsp;mytest]\$&nbsp;uniq&nbsp;-s&nbsp;4&nbsp;-c&nbsp;uniqtest  

3&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

1&nbsp;i&nbsp;am&nbsp;tank  

2&nbsp;i&nbsp;love&nbsp;tank  

1&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

3&nbsp;whom&nbsp;have&nbsp;a&nbsp;try&nbsp;&nbsp;&nbsp;//根上一个例子有什么不同  

1&nbsp;i&nbsp;want&nbsp;to&nbsp;abroad  

1&nbsp;those&nbsp;are&nbsp;good&nbsp;men  

1&nbsp;we&nbsp;are&nbsp;good&nbsp;men  

检查的时候，不考虑前4个字符，这样whom have a try 就和 you have a try 就一样了。  

[zhangy@BlackGhost&nbsp;mytest]\$&nbsp;uniq&nbsp;-u&nbsp;uniqtest  

i&nbsp;am&nbsp;tank  

this&nbsp;is&nbsp;a&nbsp;test  

whom&nbsp;have&nbsp;a&nbsp;try  

WhoM&nbsp;have&nbsp;a&nbsp;try  

you&nbsp;&nbsp;have&nbsp;a&nbsp;try  

i&nbsp;want&nbsp;to&nbsp;abroad  

those&nbsp;are&nbsp;good&nbsp;men  

we&nbsp;are&nbsp;good&nbsp;men  

去重复的项，然后全部显示出来  

[zhangy@BlackGhost&nbsp;mytest]\$&nbsp;uniq&nbsp;-w&nbsp;2&nbsp;-c&nbsp;uniqtest  

3&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

3&nbsp;i&nbsp;am&nbsp;tank  

1&nbsp;this&nbsp;is&nbsp;a&nbsp;test  

1&nbsp;whom&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;WhoM&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;you&nbsp;&nbsp;have&nbsp;a&nbsp;try  

1&nbsp;i&nbsp;want&nbsp;to&nbsp;abroad  

1&nbsp;those&nbsp;are&nbsp;good&nbsp;men  

1&nbsp;we&nbsp;are&nbsp;good&nbsp;men  

对每行第2个字符以后的内容不作检查，所以i am tank 根 i love tank就一样了。  

### join,连接两个文件  

**join [选项] 文件1 文件2**  

实现两个文件中记录的连接操作，连接操作将两个文件中具有**相同域的记录**选择出来，再将这些记录所有的域放到一行(包含来自两个文件的所有域)。  

功能说明：将两个文件中，指定栏位内容相同的行连接起来。  

语法：join [-i][-a&lt;1或2&gt;][-e&lt;字符串&gt;][-o&lt;格式&gt;] [-t&lt;字符&gt;][-v&lt;1或2&gt;][-1&lt;栏位&gt;][-2&lt;栏位&gt;][--help] [--version][文件1][文件2]  

补充说明：找出两个文件中，指定栏位内容相同的行，并加以合并，再输出到标准输出设备。  

参数：  

-a&lt;1或2&gt;   除了显示原来的输出内容之外，还显示指令文件中没有相同栏位的行。  

-a1或-a2除了显示以共同域进行连接的结果外，-a1表示还显示第1个文件中没有共同域的记录，-a2则表示显示第2个文件中没有共同域的记录。  

-e&lt;字符串&gt;   若[文件1]与[文件2]中找不到指定的栏位，则在输出中填入选项中的字符串。  

-i或--igore-case   比较栏位内容时，忽略大小写的差异。  

-o&lt;格式&gt;   按照指定的格式来显示结果。  

-t&lt;字符&gt;   使用栏位的分隔字符。  

-v&lt;1或2&gt;   跟-a相同，但是只显示文件中没有相同栏位的行。  

-1&lt;栏位&gt;   连接[文件1]指定的栏位。  

-2&lt;栏位&gt;   连接[文件2]指定的栏位。  

-1和-2 -1用于设置文件1用于连接的域，-2用于设置文件2用于连接的域。当两个文件进行连接时，文件1中的记录可能在文件2中找不到共同域，反过来，文件2中也可能存这在样的记录，join命令的结果默认是不显示这些未进行连接的记录的。  

-a和-v选项就是用于显示这些未进行连接的记录，-a1和-v1指显示文件1中的未连接记录，而-a2和-v2指显示文件2中的未连接记录。  

-a和-v选项的区别在于：-a选项显示以共同域进行连接的结果，而-v选项则不显示这些记录。  

当两个文件进行连接时，文件1中的记录可能在文件2中找不到共同域，反过来，文件2中也可能存在这样的记录，join命令的结果默认是不显示这些未进行连接的记录的。  

join命令默认显示连接记录在两个文件中的所有域，而且是按顺序来显示的。  

join命令默认比较文件1和文件2的第1域，如果我们需要通过其他域进行连接，就需要使用-1和-2选项，-1用于设置文件1用于连接的域，-2用于设置文件2用于连接的域。  

--help   显示帮助。  

--version   显示版本信息。  

指定输出字段：  

-o <fileno.fieldno> ...  

-o选项用于改变结果显示的格式。其中FILENO=1表示第一个文件，FILENO=2表示第二个文件，FIELDNO表示字段序号，从1开始编号。默认会全部输出，但关键字列只输出一次。比如：-o 1.1 1.2 2.2 表示输出第一个文件的第一个字段、第二个字段，第二个文件的第二个字段。  

使用示例  

示例一 内连接(忽略不匹配的行)  

不指定任何参数的情况下使用join命令，就相当于数据库中的内连接，关键字不匹配的行不会输出。  

[root@rhel55 linux]# cat month\_cn.txt  

1       一月  

2       二月  

3       三月  

4       四月  

5       五月  

6       六月  

7       七月  

8       八月  

9       九月  

10      十月  

11      十一月  

12      十二月  

13      十三月，故意的  

[root@rhel55 linux]# cat month\_en.txt  

1       January  

2       February  

3       March  

4       April  

5       May  

6       June  

7       July  

8       August  

9       September  

10      October  

11              November  

12      December  

14      MonthUnknown  

注：注意两个文件的内容，中文版的多了十三月，英文版的多了14月，这纯粹是为了方便演示。  

[root@rhel55 linux]# join month\_cn.txt month\_en.txt  

1 一月 January  

2 二月 February  

3 三月 March  

4 四月 April  

5 五月 May  

6 六月 June  

7 七月 July  

8 八月 August  

9 九月 September  

10 十月 October  

11 十一月 November  

12 十二月 December  

[root@rhel55 linux]#  

示例二 左连接(又称左外连接，显示左边所有记录)  

显示左边文件中的所有记录，右边文件中没有匹配的显示空白。  

[root@rhel55 linux]# join -a1 month\_cn.txt month\_en.txt  

1 一月 January  

2 二月 February  

3 三月 March  

4 四月 April  

5 五月 May  

6 六月 June  

7 七月 July  

8 八月 August  

9 九月 September  

10 十月 October  

11 十一月 November  

12 十二月 December  

13 十三月，故意的  

示例三 右连接(又称右外连接，显示右边所有记录)  

显示右边文件中的所有记录，左边文件中没有匹配的显示空白。  

[root@rhel55 linux]# join -a2 month\_cn.txt month\_en.txt  

1 一月 January  

2 二月 February  

3 三月 March  

4 四月 April  

5 五月 May  

6 六月 June  

7 七月 July  

8 八月 August  

9 九月 September  

10 十月 October  

11 十一月 November  

12 十二月 December  

14 MonthUnknown  

示例四 全连接(又称全外连接，显示左边和右边所有记录)  

[root@rhel55 linux]# join -a1 -a2 month\_cn.txt month\_en.txt  

1 一月 January  

2 二月 February  

3 三月 March  

4 四月 April  

5 五月 May  

6 六月 June  

7 七月 July  

8 八月 August  

9 九月 September  

10 十月 October  

11 十一月 November  

12 十二月 December  

13 十三月，故意的  

14 MonthUnknown  

示例五 指定输出字段  

比如参数 -o 1.1 表示只输出第一个文件的第一个字段。  

[root@rhel55 linux]# join -o 1.1 month\_cn.txt month\_en.txt  

1  

2  

3  

4  

5  

6  

7  

8  

9  

10  

11  

12  

[root@rhel55 linux]# join -o 1.1 2.2 month\_cn.txt month\_en.txt  

1 January  

2 February  

3 March  

4 April  

5 May  

6 June  

7 July  

8 August  

9 September  

10 October  

11 November  

12 December  

[root@rhel55 linux]# join -o 1.1 2.2 1.2 month\_cn.txt month\_en.txt  

1 January 一月  

2 February 二月  

3 March 三月  

4 April 四月  

5 May 五月  

6 June 六月  

7 July 七月  

8 August 八月  

9 September 九月  

10 October 十月  

11 November 十一月  

12 December 十二月  

[root@rhel55 linux]# join -o 1.1 2.2 1.2 1.3 month\_cn.txt month\_en.txt   &lt;== 字段1.3并不存在  

1 January 一月  

2 February 二月  

3 March 三月  

4 April 四月  

5 May 五月  

6 June 六月  

7 July 七月  

8 August 八月  

9 September 九月  

10 October 十月  

11 November 十一月  

12 December 十二月  

[root@rhel55 linux]#  

示例六 指定分隔符  

[root@rhel55 linux]# join -t ':' /etc/passwd /etc/shadow  

root:x:0:0:root:/root:/bin/bash:\$1\$K8WSIAfQ\$9i1h6a4V1XeIn0lv.CT53/:14833:0:99999:7:::  

bin:x:1:1:bin:/bin:/sbin/nologin:\*:14833:0:99999:7:::  

daemon:x:2:2:daemon:/sbin:/sbin/nologin:\*:14833:0:99999:7:::  

adm:x:3:4:adm:/var/adm:/sbin/nologin:\*:14833:0:99999:7:::  

lp:x:4:7:lp:/var/spool/lpd:/sbin/nologin:\*:14833:0:99999:7:::  

sync:x:5:0:sync:/sbin:/bin/sync:\*:14833:0:99999:7:::  

shutdown:x:6:0:shutdown:/sbin:/sbin/shutdown:\*:14833:0:99999:7:::  

halt:x:7:0:halt:/sbin:/sbin/halt:\*:14833:0:99999:7:::  

mail:x:8:12:mail:/var/spool/mail:/sbin/nologin:\*:14833:0:99999:7:::  

news:x:9:13:news:/etc/news::\*:14833:0:99999:7:::  

uucp:x:10:14:uucp:/var/spool/uucp:/sbin/nologin:\*:14833:0:99999:7:::  

operator:x:11:0:operator:/root:/sbin/nologin:\*:14833:0:99999:7:::  

games:x:12:100:games:/usr/games:/sbin/nologin:\*:14833:0:99999:7:::  

gopher:x:13:30:gopher:/var/gopher:/sbin/nologin:\*:14833:0:99999:7:::  

ftp:x:14:50:FTP User:/var/ftp:/sbin/nologin:\*:14833:0:99999:7:::  

nobody:x:99:99:Nobody:/:/sbin/nologin:\*:14833:0:99999:7:::  

nscd:x:28:28:NSCD Daemon:/:/sbin/nologin:!!:14833:0:99999:7:::  

vcsa:x:69:69:virtual console memory owner:/dev:/sbin/nologin:!!:14833:0:99999:7:::  

rpc:x:32:32:Portmapper RPC user:/:/sbin/nologin:!!:14833:0:99999:7:::  

mailnull:x:47:47::/var/spool/mqueue:/sbin/nologin:!!:14833:0:99999:7:::  

smmsp:x:51:51::/var/spool/mqueue:/sbin/nologin:!!:14833:0:99999:7:::  

pcap:x:77:77::/var/arpwatch:/sbin/nologin:!!:14833:0:99999:7:::  

ntp:x:38:38::/etc/ntp:/sbin/nologin:!!:14833:0:99999:7:::  

dbus:x:81:81:System message bus:/:/sbin/nologin:!!:14833:0:99999:7:::  

avahi:x:70:70:Avahi daemon:/:/sbin/nologin:!!:14833:0:99999:7:::  

sshd:x:74:74:Privilege-separated SSH:/var/empty/sshd:/sbin/nologin:!!:14833:0:99999:7:::  

rpcuser:x:29:29:RPC Service User:/var/lib/nfs:/sbin/nologin:!!:14833:0:99999:7:::  

nfsnobody:x:65534:65534:Anonymous NFS User:/var/lib/nfs:/sbin/nologin:!!:14833:0:99999:7:::  

haldaemon:x:68:68:HAL daemon:/:/sbin/nologin:!!:14833:0:99999:7:::  

avahi-autoipd:x:100:101:avahi-autoipd:/var/lib/avahi-autoipd:/sbin/nologin:!!:14833:0:99999:7:::  

oprofile:x:16:16:Special user account to be used by OProfile:/home/oprofile:/sbin/nologin:!!:14833:0:99999:7:::  

xfs:x:43:43:X Font Server:/etc/X11/fs:/sbin/nologin:!!:14833:0:99999:7:::  

gdm:x:42:42::/var/gdm:/sbin/nologin:!!:14833:0:99999:7:::  

sabayon:x:86:86:Sabayon user:/home/sabayon:/sbin/nologin:!!:14833:0:99999:7:::  

oracle:x:500:500::/opt/oracle:/bin/bash:\$1\$v64Pa.m.\$GZMrQiOWCdQPF8XKtWju30:14833:0:99999:7:::  

mysql:x:101:104:MySQL server:/var/lib/mysql:/bin/bash:!!:14866::::::  

### cut,按域或行提取文本  

文件内容查看。  

cut是一个选取命令，以行为单位，用指定分隔符将行切分为若干字段，选取所需要的字段。  

**cut [options] file**  

-b：仅显示行中指定直接范围的内容；  

-c：仅显示行中指定范围的字符；  

-d：指定字段的分隔符，默认的字段分隔符为“TAB”；  

-f：显示指定字段的内容；  

-n：与“-b”选项连用，不分割多字节字符；  

--complement：补足被选择的字节、字符或字段；  

--out-delimiter=&lt;字段分隔符&gt;：指定输出内容是的字段分割符；  

--help：显示指令的帮助信息；  

--version：显示指令的版本信息。  

**说明**  

•该命令有两项功能，其一是用来显示文件的内容，它依次读取由参数file所指明的文件，将它们的内容输出到标准输出上；其二是连接两个或多个文件，如cut fl f2 &gt; f3将把文件fl和几的内容合并起来，然后通过输出重定向符“&gt;”的作用，将它们放入文件f3中。  

•当文件较大时，文本在屏幕上迅速闪过(滚屏)，用户往往看不清所显示的内容。因此，一般用more等命令分屏显示。  

为了控制滚屏，可以按Ctrl+S键，停止滚屏；按Ctrl+Q键可以恢复滚屏。  

按Ctrl+C(中断键可以终止该命令的执行，并且返回shell提示符状态。  

1.例如有一个学生报表信息，包含No、Name、Mark、Percent：  

cat test.txt  

No Name Mark Percent  

01 tom 69 91  

02 jack 71 87  

03 alex 68 98  

使用 -f 选项提取指定字段：  

cut -f 1 test.txt  

结果：  

No  

01  

02  

03  

cut -f2,3 test.txt  

结果：  

Name Mark  

tom 69  

jack 71  

alex 68  

--complement 选项提取指定字段之外的列(打印除了第二列之外的列)：  

cut -f2 --complement test.txt  

结果：  

No Mark Percent  

01 69 91  

02 71 87  

03 68 98  

2.使用 -d 选项指定字段分隔符：  

cat test2.txt  

No;Name;Mark;Percent  

01;tom;69;91  

02;jack;71;87  

03;alex;68;98  

cut -f2 -d";" test2.txt  

结果：  

Name  

tom  

jack  

alex  

3.指定字段的字符或者字节范围  

cut命令可以将一串字符作为列来显示，字符字段的记法：  

N-：从第N个字节、字符、字段到结尾；  

N-M：从第N个字节、字符、字段到第M个(包括M在内)字节、字符、字段；  

-M：从第1个字节、字符、字段到第M个(包括M在内)字节、字符、字段。  

上面是记法，结合下面选项将摸个范围的字节、字符指定为字段：  

-b 表示字节；  

-c 表示字符；  

-f 表示定义字段。  

cat test.txt  

abcdefghijklmnopqrstuvwxyz  

abcdefghijklmnopqrstuvwxyz  

abcdefghijklmnopqrstuvwxyz  

abcdefghijklmnopqrstuvwxyz  

abcdefghijklmnopqrstuvwxyz  

打印第1个到第3个字符：  

cut -c1-3 test.txt  

结果：  

abc  

abc  

abc  

abc  

abc  

打印前2个字符：cut -c-2 test.txt  

结果：  

ab  

ab  

ab  

ab  

ab  

打印从第5个字符开始到结尾：  

cut -c5- test.txt  

结果：  

efghijklmnopqrstuvwxyz  

efghijklmnopqrstuvwxyz  

efghijklmnopqrstuvwxyz  

efghijklmnopqrstuvwxyz  

efghijklmnopqrstuvwxyz  

### paste,粘贴  

**paste [-s][-d &lt;间隔字符&gt;][--help][--version][文件...]**  

-d&lt;间隔字符&gt;或--delimiters=&lt;间隔字符&gt; 　用指定的间隔字符取代跳格字符。&nbsp;  
　-s或--serial 　串列进行而非平行处理。&nbsp;将每个文件粘贴成一行  

\- 从标准输入中读取数据  

按列合并文件。  
把每个文件以列对列的方式，一列列地加以合并。cut用来从文本文件或标准输出中抽取数据列或者域，然后再用paste可以将这些数据粘贴起来形成相关文件。&nbsp;  
粘贴两个不同来源的数据时，首先需将其分类，并确保两个文件行数相同。paste将按行将不同文件行信息放在一行。缺省情况下，paste连接时，用空格或tab键分隔新行中不同文本，除非指定-d选项，它将成为域分隔符。  

&gt; cat &nbsp;　a.txt  

ID897  

ID666  

ID982  

&gt; cat &nbsp;　b.txt  

P.Jones  

S.Round  

L.Clip  

#合并俩个文件，显示顺序按照文件名先后顺分  

基本paste命令将pas1和pas2两文件粘贴成两列：  

&gt; paste 　a.txt　&nbsp;&nbsp;b.txt  

ID897 P.Jones  

ID666 S.Round  

ID982 L.Clip  

通过交换文件名即可指定哪一列先粘：  

&gt; paste&nbsp;&nbsp; b.txt　a.txt  

P.Jones ID897  

S.Round ID666  

L.Clip ID982  

要创建不同于空格或tab键的域分隔符，使用-d选项。下面的例子用冒号做域分隔符。  

&gt; paste -d:&nbsp;&nbsp; b.txt　a.txt  

P.Jones:ID897  

S.Round:ID666  

L.Clip:ID982  

#合并好的文件存到c.xls中，存储格式如图  

&gt; paste -d:&nbsp;&nbsp; b.txt　a.txt　&gt; c.xls  

P.Jones:ID897  

S.Round:ID666  

L.Clip:ID982  

![](images/4d086109eb329dd05ce98e92a15e272dcb718f7751112a033b28d686687f0da8.jpg)  

#　-s参数是按列的顺序合并两个文件，按行显示  

要合并两行，而不是按行粘贴，可以使用-s选项。下面的例子中，第一行粘贴为ID号，第二行是名字。  

&gt; paste -s  a.txt　&nbsp;&nbsp;b.txt  

ID897 ID666 ID982  

P.Jones S.Round L.Clip  

以上是基本的，再难的也没用过，仅供参考。  

paste命令还有一个很有用的选项-。意即对每一个-，从标准输入中读一次数据。使用空格作域分隔符，以一个6列格式显示目录列表。方法如下：&nbsp;  
# ls /etc | paste -d" " - - - - - -&nbsp;  
MANPATH PATH SHLIB\_PATH SnmpAgent.d/ TIMEZONE X11/&nbsp;  
acct/ aliases@ arp@ audeventstab audomon@ auto\_master&nbsp;  
auto\_parms.log auto\_parms.log.old backup@ backup.cfg bcheckrc@ bootpd@&nbsp;  
bootpquery@ bootptab btmp@ catman@ checklist@ chroot@&nbsp;  
clri@ cmcluster/ cmcluster.conf cmom.conf conf@ convertfs@&nbsp;  
copyright cron@ csh.login d.cshrc@ d.exrc@ d.login@&nbsp;  
也可以以一列格式显示输出：&nbsp;  
# ls /etc | paste -d"" -&nbsp;  
MANPATH&nbsp;  
PATH&nbsp;  
SHLIB\_PATH&nbsp;  
SnmpAgent.d/&nbsp;  
TIMEZONE&nbsp;  
X11/&nbsp;  
acct/&nbsp;  
aliases@&nbsp;  
arp@&nbsp;  
audeventstab&nbsp;  
audomon@&nbsp;  
auto\_master&nbsp;  
auto\_parms.log&nbsp;  
auto\_parms.log.old&nbsp;  
backup@&nbsp;  
backup.cfg  

### split,文件分割  

**# split -C 2048 test.txt  split\_**  

\# ls -Al  

total 16  

-rwxrwxrwx 1 root root 7769 Jul  5 00:16 test.txt  

-rwxrwxrwx 1 root root 2021 Jul  5 00:19 split\_aa  

-rwxrwxrwx 1 root root 2031 Jul  5 00:19 split\_ab  

-rwxrwxrwx 1 root root 2035 Jul  5 00:19 split\_ac  

-rwxrwxrwx 1 root root 1682 Jul  5 00:19 split\_ad  

1.split命令用于将大文件切割成小文件，split命令可以按照文件的行数、字节数切割文件，并能在输出的多个小文件中自动加上编号。  

2.指定输出文件名为split\_aa, split\_ab,…，如果不指定输出名字，那么输出文件名将会是xaa,xab,…的形式。  

**split [options] [file [prefix]]**  

将一个文件分割成数个,而从input分割输出成固定大小的文件,其档名依序为prefixaa, prefixab...。默认输出1000行，默认prefix为'x'。若没有input文件、或者input为\`-，则从标准输入读取。  

选项:  

-b, --bytes=SIZE，SIZE 值为每一输出文件的大小,单位为byte。SIZE可加入单位: b代表512, k代表1K, m代表1Meg。  

-C, --line-bytes=SIZE，每一输出档中,单行的最大byte 数。-C 与-b选项类似，但是，切割时尽量维持每行的完整性。  

-l, --lines=NUMBER，NUMBER 值为每一输出档的列数大小。  

-NUMBER，与-l NUMBER 相同。  

--verbose，于每个输出档被开启前,列印出侦错资讯到标准错误输出。  

**详细使用，参考文档:实用-文件切割&amp;合并.doc**  

### dd,复制、转化、磁盘读写速度监测  

**\$ dd if=/dev/hdb of=/dev/hdd**  

使用dd命令可以转化和复制文件，依照操作数转化并格式化。由于dd命令执行完毕之后，会显示dd过程中数据复制的速度，因此可以使用dd命令来对磁盘的I/O进行测试，希望以其结果作为参考数据，对比不同服务商或不同硬件配置下，磁盘的读写能力。尽管在命令执行完毕之后，会显示一个平均速度，但在执行过程中，是不显示任何信息的，这就导致在复制大文件的时候，等待时间比较长。  

一、dd命令的解释  

dd：用指定大小的块拷贝一个文件，并在拷贝的同时进行指定的转换。  

注意：指定数字的地方若以下列字符结尾，则乘以相应的数字：b=512；c=1；k=1024；w=2  

**参数注释：**  

1. if=文件名：输入文件名，缺省为标准输入。即指定源文件。&lt; if=input file &gt;  

2. of=文件名：输出文件名，缺省为标准输出。即指定目的文件。&lt; of=output file &gt;  

3. ibs=bytes：一次读入bytes个字节，即指定一个块大小为bytes个字节。  

obs=bytes：一次输出bytes个字节，即指定一个块大小为bytes个字节。  

bs=bytes：同时设置读入/输出的块大小为bytes个字节。  

4. cbs=bytes：一次转换bytes个字节，即指定转换缓冲区大小。  

5. skip=blocks：从输入文件开头跳过blocks个块后再开始复制。  

6. seek=blocks：从输出文件开头跳过blocks个块后再开始复制。  

注意：通常只用当输出文件是磁盘或磁带时才有效，即备份到磁盘或磁带时才有效。  

7. count=blocks：仅拷贝blocks个块，块大小等于ibs指定的字节数。  

8. conv=conversion：用指定的参数转换文件。  

ascii：转换ebcdic为ascii  

ebcdic：转换ascii为ebcdic  

ibm：转换ascii为alternate ebcdic  

block：把每一行转换为长度为cbs，不足部分用空格填充  

unblock：使每一行的长度都为cbs，不足部分用空格填充  

lcase：把大写字符转换为小写字符  

ucase：把小写字符转换为大写字符  

swab：交换输入的每对字节  

noerror：出错时不停止  

notrunc：不截短输出文件  

sync：将每个输入块填充到ibs个字节，不足部分用空(NUL)字符补齐。  

**使用例子，参考文档:实用-文件切割&amp;合并.doc**  

二、dd应用实例  

1.将本地的/dev/hdb整盘备份到/dev/hdd  

#dd if=/dev/hdb of=/dev/hdd  

2.将/dev/hdb全盘数据备份到指定路径的image文件  

#dd if=/dev/hdb of=/root/image  

3.将备份文件恢复到指定盘  

#dd if=/root/image of=/dev/hdb  

4.备份/dev/hdb全盘数据，并利用gzip工具进行压缩，保存到指定路径  

#dd if=/dev/hdb | gzip &gt; /root/image.gz  

5.将压缩的备份文件恢复到指定盘  

#gzip -dc /root/image.gz | dd of=/dev/hdb  

6.备份与恢复MBR  

备份磁盘开始的512个字节大小的MBR信息到指定文件：  

#dd if=/dev/hda of=/root/image count=1 bs=512  

count=1指仅拷贝一个块；bs=512指块大小为512个字节。  

恢复：  

#dd if=/root/image of=/dev/had  

将备份的MBR信息写到磁盘开始部分  

7.备份软盘  

#dd if=/dev/fd0 of=disk.img count=1 bs=1440k (即块大小为1.44M)  

8.拷贝内存内容到硬盘  

#dd if=/dev/mem of=/root/mem.bin bs=1024 (指定块大小为1k)  

9.拷贝光盘内容到指定文件夹，并保存为cd.iso文件  

#dd if=/dev/cdrom(hdc) of=/root/cd.iso  

10.增加swap分区文件大小  

第一步：创建一个大小为256M的文件：  

#dd if=/dev/zero of=/swapfile bs=1024 count=262144  

第二步：把这个文件变成swap文件：  

#mkswap /swapfile  

第三步：启用这个swap文件：  

#swapon /swapfile  

第四步：编辑/etc/fstab文件，使在每次开机时自动加载swap文件：  

/swapfile&nbsp;&nbsp;&nbsp; swap&nbsp;&nbsp;&nbsp; swap&nbsp;&nbsp;&nbsp; default&nbsp;&nbsp; 0 0  

11.销毁磁盘数据  

#dd if=/dev/urandom of=/dev/hda1  

注意：利用随机的数据填充硬盘，在某些必要的场合可以用来销毁数据。  

12.测试硬盘的读写速度  

#dd if=/dev/zero bs=1024 count=1000000 of=/root/1Gb.file  

#dd if=/root/1Gb.file bs=64k | dd of=/dev/null  

通过以上两个命令输出的命令执行时间，可以计算出硬盘的读、写速度。  

13.确定硬盘的最佳块大小：  

#dd if=/dev/zero bs=1024 count=1000000 of=/root/1Gb.file  

#dd if=/dev/zero bs=2048 count=500000 of=/root/1Gb.file  

#dd if=/dev/zero bs=4096 count=250000 of=/root/1Gb.file  

#dd if=/dev/zero bs=8192 count=125000 of=/root/1Gb.file  

通过比较以上命令输出中所显示的命令执行时间，即可确定系统最佳的块大小。  

14.修复硬盘：  

#dd if=/dev/sda of=/dev/sda 或dd if=/dev/hda of=/dev/hda  

当硬盘较长时间(一年以上)放置不使用后，磁盘上会产生magnetic flux point，当磁头读到这些区域时会遇到困难，并可能导致I/O错误。当这种情况影响到硬盘的第一个扇区时，可能导致硬盘报废。上边的命令有可能使这些数 据起死回生。并且这个过程是安全、高效的。  

15.利用netcat远程备份  

#dd if=/dev/hda bs=16065b | netcat &lt; targethost-IP &gt; 1234  

在源主机上执行此命令备份/dev/hda  

#netcat -l -p 1234 | dd of=/dev/hdc bs=16065b  

在目的主机上执行此命令来接收数据并写入/dev/hdc  

#netcat -l -p 1234 | bzip2 &gt; partition.img  

#netcat -l -p 1234 | gzip &gt; partition.img  

以上两条指令是目的主机指令的变化分别采用bzip2、gzip对数据进行压缩，并将备份文件保存在当前目录。  

16.将一个大视频文件的第i个字节的值改成0x41(大写字母A的ASCII值)  

#echo A | dd of=bigfile seek=\$i bs=1 count=1 conv=notrunc  

17.建立linux虚拟盘，用文件模拟磁盘  

在进行linux的实验中，如果没有多余的硬盘来做测试。则可以在linux下使用文件来模拟磁盘，以供测试目的。  

其模拟过程如下所示，摘录自《Oracle数据库核心技术与实务详解－教你如何成为Oracle 10g OCP》一书。  

1)以root用户创建一个ASM磁盘所在的目录。  

\# mkdir –p /u01/asmdisks  

2)通过dd命令创建6个400M大小的文件，每个文件代表一块磁盘。  

[root@book u01]# cd asmdisks  

[root@book asmdisks]# dd if=/dev/zero of=asm\_disk1 bs=1024k count=400  

[root@book asmdisks]# dd if=/dev/zero of=asm\_disk2 bs=1024k count=400  

[root@book asmdisks]# dd if=/dev/zero of=asm\_disk3 bs=1024k count=400  

[root@book asmdisks]# dd if=/dev/zero of=asm\_disk4 bs=1024k count=400  

[root@book asmdisks]# dd if=/dev/zero of=asm\_disk5 bs=1024k count=400  

[root@book asmdisks]# dd if=/dev/zero of=asm\_disk6 bs=1024k count=400  

3)将这些文件与裸设备关联。  

[root@book asmdisks]# chmod 777 asm\_disk\*  

[root@book asmdisks]# losetup /dev/loop1 asm\_disk1  

[root@book asmdisks]# losetup /dev/loop2 asm\_disk2  

[root@book asmdisks]# losetup /dev/loop3 asm\_disk3  

[root@book asmdisks]# losetup /dev/loop4 asm\_disk4  

[root@book asmdisks]# losetup /dev/loop5 asm\_disk5  

[root@book asmdisks]# losetup /dev/loop6 asm\_disk6  

注意：如果要删除通过dd模拟出的虚拟磁盘文件的话，直接删除模拟出的磁盘文件  

(也就是asm\_disk1、asm\_disk2…asm\_disk6)还不够，还必须执行losetup -d /dev/loopN，在这里N从1到6。否则，磁盘文件所占用的磁盘空间不能释放  

三、/dev/null和/dev/zero的区别  

/dev/null，外号叫无底洞，你可以向它输出任何数据，它通吃，并且不会撑着！  

/dev/zero，是一个输入设备，你可你用它来初始化文件。该设备无穷尽地提供0，可以使用任何你需要的数目——设备提供的要多的多。他可以用于向设备或文件写入字符串0。  

/dev/null------它是空设备，也称为位桶(bit bucket)。任何写入它的输出都会被抛弃。如果不想让消息以标准输出显示或写入文件，那么可以将消息重定向到位桶。  

#if=/dev/zero of=./test.txt bs=1k count=1  
#ls –l  

total 4  
-rw-r--r--&nbsp; &nbsp; 1 oracle&nbsp; &nbsp;dba&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; 1024 Jul 15 16:56 test.txt  

#find / -name access\_log&nbsp;&nbsp;2&gt;/dev/null  

3.1使用/dev/null  

把/dev/null看作"黑洞"， 它等价于一个只写文件，所有写入它的内容都会永远丢失.，而尝试从它那儿读取内容则什么也读不到。然而， /dev/null对命令行和脚本都非常的有用  

**禁止标准输出**  

#cat \$filename &gt;/dev/null  

文件内容丢失，而不会输出到标准输出.  

**禁止标准错误**  

#rm \$badname 2&gt;/dev/null  

这样错误信息[标准错误]就被丢到太平洋去了  

**禁止标准输出和标准错误的输出**  

#cat \$filename 2&gt;/dev/null &gt;/dev/null  

如果"filename"不存在，将不会有任何错误信息提示；如果"filename"不存在，将不会有任何错误信息提示；如果"filename"存在， 文件的内容不会打印到标准输出。  

因此，上面的代码根本不会输出任何信息。当只想测试命令的退出码而不想有任何输出时非常有用。  

#cat \$filename &amp;&gt;/dev/null  

这样其实也可以， 由 Baris Cicek 指出  

**自动清空日志文件的内容**  

Deleting contents of a file, but preserving the file itself, with all attendant permissions (from Example 2-1 and Example 2-3):  

#cat /dev/null &gt; /var/log/messages  
#&nbsp; : &gt; /var/log/messages&nbsp;&nbsp; 有同样的效果， 但不会产生新的进程.(因为:是内建的)  
#cat /dev/null &gt; /var/log/wtmp  

特别适合处理这些由商业Web站点发送的讨厌的"cookies"  

**隐藏cookie而不再使用**  

#if [ -f \~/.netscape/cookies ]&nbsp; # 如果存在则删除.  
#then  
#rm -f \~/.netscape/cookies  
#fi  
#ln -s /dev/null \~/.netscape/cookies  

现在所有的cookies都会丢入黑洞而不会保存在磁盘上了.  

3.2使用/dev/zero  

像/dev/null一样， /dev/zero也是一个伪文件， 但它实际上产生连续不断的null的流(二进制的零流，而不是ASCII型的)。 写入它的输出会丢失不见， 而从/dev/zero读出一连串的null也比较困难， 虽然这也能通过od或一个十六进制编辑器来做到。 /dev/zero主要的用处是用来创建一个指定长度用于初始化的空文件，就像临时交换文件  

**用/dev/zero创建一个交换临时文件**  

#!/bin/bash  

\# 创建一个交换文件.  

ROOT\_UID=0 # Root 用户的 \$UID 是 0.  

E\_WRONG\_USER=65 # 不是 root?  

FILE=/swap  

BLOCKSIZE=1024  

MINBLOCKS=40  

SUCCESS=0  

\# 这个脚本必须用root来运行.  

if [ "UID"−ne"UID"−ne"ROOT\_UID" ]  

then  

echo; echo "You must be root to run this script."; echo  

exit \$E\_WRONG\_USER  

fi  

blocks={1:-{1:-MINBLOCKS} # 如果命令行没有指定，  

#+ 则设置为默认的40块.  

\# 上面这句等同如：  

\# --------------------------------------------------  

\# if [ -n "\$1" ]  

\# then  

\# blocks=\$1  

\# else  

\# blocks=\$MINBLOCKS  

\# fi  

\# --------------------------------------------------  

if [ "blocks"−ltblocks"−ltMINBLOCKS ]  

then  

blocks=\$MINBLOCKS # 最少要有 40 个块长.  

fi  

echo "Creating swap file of size \$blocks blocks (KB)."  

dd if=/dev/zero of=FILEbs=FILEbs=BLOCKSIZE count=\$blocks # 把零写入文件.  

mkswap&nbsp;FILEFILEblocks # 将此文件建为交换文件(或称交换分区).  

swapon \$FILE # 激活交换文件.  

echo "Swap file created and activated."  

exit \$SUCCESS  

关于 /dev/zero 的另一个应用是为特定的目的而用零去填充一个指定大小的文件， 如挂载一个文件系统到环回设备 (loopback device)或"安全地" 删除一个文件  

**例子创建ramdisk**  

#!/bin/bash  

\# ramdisk.sh  

\# "ramdisk"是系统RAM内存的一段，  

#+ 它可以被当成是一个文件系统来操作.  

\# 它的优点是存取速度非常快 (包括读和写).  

\# 缺点: 易失性, 当计算机重启或关机时会丢失数据.  

#+ 会减少系统可用的RAM.  

\# 10 # 那么ramdisk有什么作用呢?  

\# 保存一个较大的数据集在ramdisk, 比如一张表或字典,  

#+ 这样可以加速数据查询, 因为在内存里查找比在磁盘里查找快得多.  

E\_NON\_ROOT\_USER=70 # 必须用root来运行.  

ROOTUSER\_NAME=root  

MOUNTPT=/mnt/ramdisk  

SIZE=2000 # 2K 个块 (可以合适的做修改)  

BLOCKSIZE=1024 # 每块有1K (1024 byte) 的大小  

DEVICE=/dev/ram0 # 第一个 ram 设备  

username=\`id -nu\`  

if [ "username"!="username"!="ROOTUSER\_NAME" ]  

then  

echo "Must be root to run \"\`basename \$0\`\"."  

exit \$E\_NON\_ROOT\_USER  

fi  

if [ ! -d "\$MOUNTPT" ] # 测试挂载点是否已经存在了,  

then #+ 如果这个脚本已经运行了好几次了就不会再建这个目录了  

mkdir \$MOUNTPT #+ 因为前面已经建立了.  

fi  

dd if=/dev/zero of=DEVICEcount=DEVICEcount=SIZE bs=\$BLOCKSIZE  

\# 把RAM设备的内容用零填充.  

\# 为何需要这么做?  

mke2fs \$DEVICE # 在RAM设备上创建一个ext2文件系统.  

mount&nbsp;DEVICEDEVICEMOUNTPT # 挂载设备.  

chmod 777 \$MOUNTPT # 使普通用户也可以存取这个ramdisk.  

\# 但是, 只能由root来缷载它.  

echo "\"\$MOUNTPT\" now available for use."  

\# 现在 ramdisk 即使普通用户也可以用来存取文件了.  

\# 注意, ramdisk是易失的, 所以当计算机系统重启或关机时ramdisk里的内容会消失.  

\# 拷贝所有你想保存文件到一个常规的磁盘目录下.  

\# 重启之后, 运行这个脚本再次建立起一个 ramdisk.  

\# 仅重新加载 /mnt/ramdisk 而没有其他的步骤将不会正确工作.  

\# 如果加以改进, 这个脚本可以放在 /etc/rc.d/rc.local,  

#+ 以使系统启动时能自动设立一个ramdisk.  

\# 这样很合适速度要求高的数据库服务器.  

exit 0  

[https://www.cnblogs.com/jikexianfeng/p/6103500.html](https://www.cnblogs.com/jikexianfeng/p/6103500.html)  

### tr,字符转换  

**tr [options]... SET1 [SET2]**  //注意：SET2是可选项  

对来自标准输入的字符进行替换、压缩和删除，它可以将一组字符变成另一组字符，经常用来编写优美的单行命令，作用很强大。tr只能接收来自标准的输入流，不能接收参数。  

OPTION：  

不带参数：将SET2中的每个字符替换SET1中的每个字符，字符是顺序替换，如果SET1的字符长度大于SET2，那么将SET1中多出来的字符用SET2中的最后一个字符替换。  

-t:将SET2中的每个字符替换SET1中的每个字符，字符字符顺序1对1替换，无论SET1还是SET2哪个长，只替换对应的字符，多出的不替换。  

-c或--complement:取反操作，取代所有不属于SET1字符集的字符。  

-d或--delete:删除SET1中指定的字符，这里没有SET2  

-s或--squeeze-repeats:将SET1中指定的连续的连续重复的字符用单个字符替代，可以使用-s '\n'删除空行。  

**字符集代码:**  

[:alnum:]：字母和数字,可以用来替代'a-zA-Z0-9'  

[:alpha:]：字母，可以用来替代'a-zA-Z'  

[:cntrl:]：控制(非打印)字符  

[:digit:]：数字,可以用来替代'0-9'  

[:graph:]：图形字符  

[:lower:]：小写字母,可以用来替代'a-z'  

[:print:]：可打印字符  

[:punct:]：标点符号  

[:space:]：空白字符  

[:upper:]：大写字母,可以用来替代'A-Z'  

[:xdigit:]：十六进制字符  

\\        反斜杠  

\a        终端鸣响  

\b        退格  

\f        换页  

\n        换行  

\r        回车  

\t        水平制表符  

\v        垂直制表符  
  \0        null字符  

**示例：**  

将输入字符由大写转换为小写：  

echo "HELLO WORLD" | tr 'A-Z' 'a-z'  

hello world  

'A-Z' 和 'a-z'都是集合，集合是可以自己制定的，例如：'ABD-}'、'bB.,'、'a-de-h'、'a-c0-9'都属于集合，集合里可以使用'\n'、'\t'，可以可以使用其他ASCII字符。  

删除字符：  

echo "hello 123 world 456" | tr -d '0-9'  

hello  world  

将制表符转换为空格：  

cat text | tr '\t' ' '  

字符集补集，从输入文本中将不在补集中的所有字符删除：  

echo aa.,a 1 b#\$bb 2 c\*/cc 3 ddd 4 | tr -d -c '0-9 \n'  

1  2  3  4  

此例中，补集中包含了数字0\~9、空格和换行符\n，所以没有被删除，其他字符全部被删除了。  

用tr压缩字符，可以压缩输入中重复的字符：  

echo "thissss is      a text linnnnnnne." | tr -s ' sn'  

this is a text line.  

巧妙使用tr做数字相加操作：  

echo 1 2 3 4 5 6 7 8 9 | xargs -n1 | echo \$[ \$(tr '\n' '+') 0 ]  

删除Windows文件“造成”的'^M'字符：  

cat file | tr -s "\r" "\n" &gt; new\_file  

或  

cat file | tr -d "\r" &gt; new\_file  

1.不带参数将SET2替换SET1替换，且SET1长度大于SET2  

\# echo "aaAA1bbBB2ccCC3" | tr 'abc' '12'  

11AA122BB222CC3                         // a被替换成1，b被替换成2，c被替换成2  

2.不带参数将SET2替换SET1替换，且SET1长度小于SET2  

\# echo "aaAA1bbBB2ccCC3" | tr 'ab' '123'  

11AA122BB2ccCC3                         // a被替换成1，b被替换成2  

3.-t参数  

\# echo "aaAA1bbBB2ccCC3" | tr -t 'abc' '12'  

11AA122BB2ccCC3  

\# echo "aaAA1bbBB2ccCC3" | tr -t 'ab' '123'  

11AA122BB2ccCC3                         //都是a被替换成1，b被替换成2  

4.删除指定字符,-d  

\# echo "aaAA1bbBB2ccCC3" | tr -d 'a-z'  

AA1BB2CC3  

\# echo "aaAA1bbBB2ccCC3" | tr -d -c 'a-z\n'  

aabbcc  

第一个是删除小写字符，第二个是删除小写字符之外的其它字符，&nbsp;下面这种使用字符集的效果是一样的。  

\# echo "aaAA1bbBB2ccCC3" | tr -d '[:lower:]'  

AA1BB2CC3  

\# echo "aaAA1bbBB2ccCC3" | tr -d -c '[:lower:]\n'  

aabbcc  

5.替换连续字符，-s  

\# echo "aaAA1bbBB2ccCC3" | tr -s 'a-zA-Z'  

aA1bB2cC3  

\# echo "aaAA1bbBB2ccCC3" | tr -s '[:alnum:]\n'  

aA1bB2cC3  

上面两种方法都是将重复的多个字符替换成单个字符  

6.-c操作  

\# echo "name" |tr -d -c 'a \n'  

a  

上述操作是删除标准输入中除“a”，空格 "\n"之外的字符  

其它用法：将null字符用换行符替代  

\# cat /proc/4518/environ \n  

TERM=xtermPATH=/sbin:/usr/sbin:/bin:/usr/bin:/usr/local/mysql/binPWD=/usr/local/mysqlSHLVL=2OLDPWD=/\_=/usr/local/mysql/bin/mysqld\_safecat: n: No such file or directory  

\# cat /proc/4518/environ |tr  '\0' '\n'  

TERM=xterm  

PATH=/sbin:/usr/sbin:/bin:/usr/bin:/usr/local/mysql/bin  

PWD=/usr/local/mysql  

SHLVL=2  

OLDPWD=/  

\_=/usr/local/mysql/bin/mysqld\_safe  

#  

将一句话拆成多行。  

**其它的巧妙用法：**  

1.文本内容相加  

\# cat test  

0 1 2 3 4  

5 6 7 8 9  

test文件是由两行空格的数字组成，接下来需要将里面的数字想加  

\# cat test|tr ' ' '\n'|echo \$[ \$( tr '\n' '+' ) 0 ]  

45  

2.加密  

\# echo "name" |tr 'name' 'xcbe'  

xcbe  

总结  

有一个误区很容易被误理解成SET1，SET2是一个字符组合，其实不是这样的；SET1和SET2里面都是值的单个字符之间的替换，比如'ab'不要把ab理解成一个组合，tr还有很多的巧妙的用法这需要多去实践。  

## 二、补充：文件和目录属性  

### [Linux目录结构](http://www.cnblogs.com/peida/archive/2012/11/21/2780075.html)  

对于每一个Linux学习者来说，了解Linux文件系统的目录结构，是学好Linux的至关重要的一步.，深入了解linux文件目录结构的标准和每个目录的详细功能，对于我们用好linux系统只管重要，下面我们就开始了解一下linux目录结构的相关知识。  

当在使用Linux的时候，如果您通过ls&nbsp;–l&nbsp;/&nbsp;就会发现，在/下包涵很多的目录，比如etc、usr、var、bin&nbsp;...&nbsp;...&nbsp;等目录，而在这些目录中，我们进去看看，发现也有很多的目录或文件。文件系统在Linux下看上去就象树形结构，所以我们可以把文件系统的结构形象的称为&nbsp;树形结构。  

文件系统的是用来组织和排列文件存取的，所以她是可见的，在Linux中，我们可以通过ls等工具来查看其结构，在Linux系统中，我们见到的都是树形结构；比如操作系统安装在一个文件系统中，他表现为由/&nbsp;起始的树形结构。linux文件系统的最顶端是/，我们称/为Linux的root，也就是&nbsp;Linux操作系统的文件系统。Linux的文件系统的入口就是/，所有的目录、文件、设备都在/之下，/就是Linux文件系统的组织者，也是最上级的领导者。  

由于linux是开放源代码，各大公司和团体根据linux的核心代码做各自的操作，编程。这样就造成在根下的目录的不同。这样就造成个人不能使用他人的linux系统的PC。因为你根本不知道一些基本的配置，文件在哪里。。。这就造成了混乱。这就是FHS(Filesystem&nbsp;Hierarchy&nbsp;Standard&nbsp;)机构诞生的原因。该机构是linux爱好者自发的组成的一个团体，主要是是对linux做一些基本的要求，不至于是操作者换一台主机就成了linux的‘文盲’。  

根据FHS(http://www.pathname.com/fhs/)的官方文件指出，&nbsp;他们的主要目的是希望让使用者可以了解到已安装软件通常放置于那个目录下，&nbsp;所以他们希望独立的软件开发商、操作系统制作者、以及想要维护系统的用户，都能够遵循FHS的标准。&nbsp;也就是说，FHS的重点在于规范每个特定的目录下应该要放置什么样子的数据而已。&nbsp;这样做好处非常多，因为Linux操作系统就能够在既有的面貌下(目录架构不变)发展出开发者想要的独特风格。  

事实上，FHS是根据过去的经验一直再持续的改版的，FHS依据文件系统使用的频繁与否与是否允许使用者随意更动，&nbsp;而将目录定义成为四种交互作用的形态，用表格来说有点像底下这样：  



|  | 可分享的(shareable) | 不可分享的(unshareable) |  
| --- | --- | --- |  
| 不变的(static) | /usr (软件放置处) | /etc (配置文件) |  
| /opt (第三方协力软件) | /boot (开机与核心档) |  |  
| 可变动的(variable) | /var/mail (使用者邮件信箱) | /var/run (程序相关) |  
| /var/spool/news (新闻组) | /var/lock (程序相关) |  |  



**四中类型:**  

**1.&nbsp;可分享的：**  

可以分享给其他系统挂载使用的目录，所以包括执行文件与用户的邮件等数据，&nbsp;是能够分享给网络上其他主机挂载用的目录；  

**2.&nbsp;不可分享的：**  

自己机器上面运作的装置文件或者是与程序有关的socket文件等，&nbsp;由于仅与自身机器有关，所以当然就不适合分享给其他主机了。  

**3.&nbsp;不变的：**  

有些数据是不会经常变动的，跟随着destribution而不变动。&nbsp;例如函式库、文件说明文件、系统管理员所管理的主机服务配置文件等等；  

**4.&nbsp;可变动的：**  

经常改变的数据，例如登录文件、一般用户可自行收受的新闻组等。  

事实上，FHS针对目录树架构仅定义出三层目录底下应该放置什么数据而已，分别是底下这三个目录的定义：  

**/&nbsp;(root,&nbsp;根目录)：与开机系统有关；**  

**/usr&nbsp;(unix&nbsp;software&nbsp;resource)：与软件安装/执行有关；**  

**/var&nbsp;(variable)：与系统运作过程有关。**  

**一.&nbsp;根目录&nbsp;(/)&nbsp;的意义与内容：**  

根目录是整个系统最重要的一个目录，因为不但所有的目录都是由根目录衍生出来的，&nbsp;同时根目录也与开机/还原/系统修复等动作有关。&nbsp;由于系统开机时需要特定的开机软件、核心文件、开机所需程序、&nbsp;函式库等等文件数据，若系统出现错误时，根目录也必须要包含有能够修复文件系统的程序才行。&nbsp;因为根目录是这么的重要，所以在FHS的要求方面，他希望根目录不要放在非常大的分区，&nbsp;因为越大的分区内你会放入越多的数据，如此一来根目录所在分区就可能会有较多发生错误的机会。  

因此FHS标准建议：根目录(/)所在分区应该越小越好，&nbsp;且应用程序所安装的软件最好不要与根目录放在同一个分区内，保持根目录越小越好。&nbsp;如此不但效能较佳，根目录所在的文件系统也较不容易发生问题。**说白了，就是根目录和Windows的C盘一个样。**  

根据以上原因，FHS认为根目录(/)下应该包含如下子目录：  



| 目录 | 应放置文件内容 |  
| --- | --- |  
| /bin | 系统有很多放置执行档的目录，但/bin比较特殊。因为/bin放置的是在单人维护模式下还能够被操作的指令。在/bin底下的指令可以被root与一般帐号所使用，主要有：cat,chmod(修改权限), chown, date, mv, mkdir, cp, bash等等常用的指令。 |  
| /boot | 主要放置开机会使用到的文件，包括Linux核心文件以及开机选单与开机所需设定档等等。Linux kernel常用的档名为：vmlinuz ，如果使用的是grub这个开机管理程序，则还会存在/boot/grub/这个目录。 |  
| /dev | 在Linux系统上，任何装置与周边设备都是以文件的型态存在于这个目录当中。 只要通过存取这个目录下的某个文件，就等于存取某个装置。比要重要的文件有/dev/null, /dev/zero, /dev/tty , /dev/lp*, / dev/hd*, /dev/sd*等等 |  
| /etc | 系统主要的设定档几乎都放置在这个目录内，例如人员的帐号密码档、各种服务的启始档等等。 一般来说，这个目录下的各文件属性是可以让一般使用者查阅的，但是只有root有权力修改。 FHS建议不要放置可执行档(binary)在这个目录中。 比较重要的文件有：/etc/inittab, /etc/init.d/, /etc/modprobe.conf, /etc/X11/, /etc/fstab, /etc/sysconfig/等等。 另外，其下重要的目录有：/etc/init.d/ ：所有服务的预设启动script都是放在这里的，例如要启动或者关闭iptables的话： /etc/init.d/iptables start、/etc/init.d/ iptables stop/etc/xinetd.d/ ：这就是所谓的super daemon管理的各项服务的设定档目录。/etc/X11/ ：与X Window有关的各种设定档都在这里，尤其是xorg.conf或XF86Config这两个X Server的设定档。 |  
| /home | 这是系统预设的使用者家目录(home directory)。 在你新增一个一般使用者帐号时，预设的使用者家目录都会规范到这里来。比较重要的是，家目录有两种代号： ~ ：代表当前使用者的家目录，而 ~guest：则代表用户名为guest的家目录。 |  
| /lib | 系统的函式库非常的多，而/lib放置的则是在开机时会用到的函式库，以及在/bin或/sbin底下的指令会呼叫的函式库而已 。 什么是函式库呢？妳可以将他想成是外挂，某些指令必须要有这些外挂才能够顺利完成程序的执行之意。 尤其重要的是/lib/modules/这个目录，因为该目录会放置核心相关的模组(驱动程序)。 |  
| /media | media是媒体的英文，顾名思义，这个/media底下放置的就是可移除的装置。 包括软碟、光碟、DVD等等装置都暂时挂载于此。 常见的档名有：/media/floppy, /media/cdrom等等。 |  
| /mnt | 如果妳想要暂时挂载某些额外的装置，一般建议妳可以放置到这个目录中。在古早时候，这个目录的用途与/media相同啦。 只是有了/media之后，这个目录就用来暂时挂载用了。 |  
| /opt | 这个是给第三方协力软体放置的目录 。 什么是第三方协力软体啊？举例来说，KDE这个桌面管理系统是一个独立的计画，不过他可以安装到Linux系统中，因此KDE的软体就建议放置到此目录下了。 另外，如果妳想要自行安装额外的软体(非原本的destribution提供的)，那么也能够将你的软体安装到这里来。 不过，以前的Linux系统中，我们还是习惯放置在/usr/local目录下。 |  
| /root | 系统管理员(root)的家目录。 之所以放在这里，是因为如果进入单人维护模式而仅挂载根目录时，该目录就能够拥有root的家目录，所以我们会希望root的家目录与根目录放置在同一个分区中。 |  
| /sbin | Linux有非常多指令是用来设定系统环境的，这些指令只有root才能够利用来设定系统，其他使用者最多只能用来查询而已。放在/sbin底下的为开机过程中所需要的，里面包括了开机、修复、还原系统所需要的指令。至于某些伺服器软体程序，一般则放置到/usr/sbin/当中。至于本机自行安装的软体所产生的系统执行档(system binary)，则放置到/usr/local/sbin/当中了。常见的指令包括：fdisk, fsck, ifconfig, init, mkfs等等。 |  
| /srv | srv可以视为service的缩写，是一些网路服务启动之后，这些服务所需要取用的资料目录。 常见的服务例如WWW, FTP等等。 举例来说，WWW伺服器需要的网页资料就可以放置在/srv/www/里面。呵呵，看来平时我们编写的代码应该放到这里了。 |  
| /tmp | 这是让一般使用者或者是正在执行的程序暂时放置文件的地方。这个目录是任何人都能够存取的，所以你需要定期的清理一下。当然，重要资料不可放置在此目录啊。 因为FHS甚至建议在开机时，应该要将/tmp下的资料都删除。 |  



事实上FHS针对根目录所定义的标准就仅限于上表，不过仍旧有些目录也需要我们了解一下，具体如下：  



| 目录 | 应放置文件内容 |  
| --- | --- |  
| /lost+found | 这个目录是使用标准的ext2/ext3文件系统格式才会产生的一个目录，目的在于当文件系统发生错误时，将一些遗失的片段放置到这个目录下。 这个目录通常会在分割槽的最顶层存在，例如你加装一个硬盘于/disk中，那在这个系统下就会自动产生一个这样的目录/disk/lost+found |  
| /proc | 这个目录本身是一个虚拟文件系统(virtual filesystem)喔。 他放置的资料都是在内存当中，例如系统核心、行程资讯(process)(是进程吗?)、周边装置的状态及网络状态等等。因为这个目录下的资料都是在记忆体(内存)当中，所以本身不占任何硬盘空间。比较重要的文件(目录)例如： /proc/cpuinfo, /proc/dma, /proc/interrupts, /proc/ioports, /proc/net/*等等。呵呵，是虚拟内存吗[guest]？ |  
| /sys | 这个目录其实跟/proc非常类似，也是一个虚拟的文件系统，主要也是记录与核心相关的资讯。 包括目前已载入的核心模组与核心侦测到的硬体装置资讯等等。 这个目录同样不占硬盘容量。 |  



除了这些目录的内容之外，另外要注意的是，因为根目录与开机有关，开机过程中仅有根目录会被挂载，&nbsp;其他分区则是在开机完成之后才会持续的进行挂载的行为。就是因为如此，因此根目录下与开机过程有关的目录，&nbsp;就不能够与根目录放到不同的分区去。那哪些目录不可与根目录分开呢？有底下这些：  

/etc：配置文件  

/bin：重要执行档  

/dev：所需要的装置文件  

/lib：执行档所需的函式库与核心所需的模块  

/sbin：重要的系统执行文件  

这五个目录千万不可与根目录分开在不同的分区。请背下来啊。  

**二.&nbsp;/usr&nbsp;的意义与内容：**  

依据FHS的基本定义，/usr里面放置的数据属于可分享的与不可变动的(shareable,&nbsp;static)，&nbsp;如果你知道如何透过网络进行分区的挂载(例如在服务器篇会谈到的NFS服务器)，那么/usr确实可以分享给局域网络内的其他主机来使用喔。  

/usr不是user的缩写，其实usr是Unix&nbsp;Software&nbsp;Resource的缩写，&nbsp;也就是Unix操作系统软件资源所放置的目录，而不是用户的数据啦。这点要注意。&nbsp;FHS建议所有软件开发者，应该将他们的数据合理的分别放置到这个目录下的次目录，而不要自行建立该软件自己独立的目录。  

因为是所有系统默认的软件(destribution发布者提供的软件)都会放置到/usr底下，因此这个目录有点类似Windows&nbsp;系统的C:\Windows\&nbsp;+&nbsp;C:\Program&nbsp;files\这两个目录的综合体，系统刚安装完毕时，这个目录会占用最多的硬盘容量。&nbsp;一般来说，/usr的次目录建议有底下这些：  



| 目录 | 应放置文件内容 |  
| --- | --- |  
| /usr/X11R6/ | 为X Window System重要数据所放置的目录，之所以取名为X11R6是因为最后的X版本为第11版，且该版的第6次释出之意。 |  
| /usr/bin/ | 绝大部分的用户可使用指令都放在这里。请注意到他与/bin的不同之处。(是否与开机过程有关) |  
| /usr/include/ | c/c++等程序语言的档头(header)与包含档(include)放置处，当我们以tarball方式 (*.tar.gz 的方式安装软件)安装某些数据时，会使用到里头的许多包含档。 |  
| /usr/lib/ | 包含各应用软件的函式库、目标文件(object file)，以及不被一般使用者惯用的执行档或脚本(script)。 某些软件会提供一些特殊的指令来进行服务器的设定，这些指令也不会经常被系统管理员操作， 那就会被摆放到这个目录下啦。要注意的是，如果你使用的是X86_64的Linux系统， 那可能会有/usr/lib64/目录产生 |  
| /usr/local/ | 统管理员在本机自行安装自己下载的软件(非destribution默认提供者)，建议安装到此目录， 这样会比较便于管理。举例来说，你的destribution提供的软件较旧，你想安装较新的软件但又不想移除旧版， 此时你可以将新版软件安装于/usr/local/目录下，可与原先的旧版软件有分别啦。 你可以自行到/usr/local去看看，该目录下也是具有bin, etc, include, lib...的次目录 |  
| /usr/sbin/ | 非系统正常运作所需要的系统指令。最常见的就是某些网络服务器软件的服务指令(daemon) |  
| /usr/share/ | 放置共享文件的地方，在这个目录下放置的数据几乎是不分硬件架构均可读取的数据， 因为几乎都是文本文件嘛。在此目录下常见的还有这些次目录：/usr/share/man：联机帮助文件/usr/share/doc：软件杂项的文件说明/usr/share/zoneinfo：与时区有关的时区文件 |  
| /usr/src/ | 一般原始码建议放置到这里，src有source的意思。至于核心原始码则建议放置到/usr/src/linux/目录下。 |  



**三.&nbsp;&nbsp;/var&nbsp;的意义与内容：**  

如果/usr是安装时会占用较大硬盘容量的目录，那么/var就是在系统运作后才会渐渐占用硬盘容量的目录。&nbsp;因为/var目录主要针对常态性变动的文件，包括缓存(cache)、登录档(log&nbsp;file)以及某些软件运作所产生的文件，&nbsp;包括程序文件(lock&nbsp;file,&nbsp;run&nbsp;file)，或者例如MySQL数据库的文件等等。常见的次目录有：  



| 目录 | 应放置文件内容 |  
| --- | --- |  
| /var/cache/ | 应用程序本身运作过程中会产生的一些暂存档 |  
| /var/lib/ | 程序本身执行的过程中，需要使用到的数据文件放置的目录。在此目录下各自的软件应该要有各自的目录。 举例来说，MySQL的数据库放置到/var/lib/mysql/而rpm的数据库则放到/var/lib/rpm去 |  
| /var/lock/ | 某些装置或者是文件资源一次只能被一个应用程序所使用，如果同时有两个程序使用该装置时， 就可能产生一些错误的状况，因此就得要将该装置上锁(lock)，以确保该装置只会给单一软件所使用。 举例来说，刻录机正在刻录一块光盘，你想一下，会不会有两个人同时在使用一个刻录机烧片？ 如果两个人同时刻录，那片子写入的是谁的数据？所以当第一个人在刻录时该刻录机就会被上锁， 第二个人就得要该装置被解除锁定(就是前一个人用完了)才能够继续使用 |  
| /var/log/ | 非常重要。这是登录文件放置的目录。里面比较重要的文件如/var/log/messages, /var/log/wtmp(记录登入者的信息)等。 |  
| /var/mail/ | 放置个人电子邮件信箱的目录，不过这个目录也被放置到/var/spool/mail/目录中，通常这两个目录是互为链接文件。 |  
| /var/run/ | 某些程序或者是服务启动后，会将他们的PID放置在这个目录下 |  
| /var/spool/ | 这个目录通常放置一些队列数据，所谓的“队列”就是排队等待其他程序使用的数据。 这些数据被使用后通常都会被删除。举例来说，系统收到新信会放置到/var/spool/mail/中， 但使用者收下该信件后该封信原则上就会被删除。信件如果暂时寄不出去会被放到/var/spool/mqueue/中， 等到被送出后就被删除。如果是工作排程数据(crontab)，就会被放置到/var/spool/cron/目录中。 |  



由于FHS仅是定义出最上层(/)及次层(/usr,&nbsp;/var)的目录内容应该要放置的文件或目录数据，&nbsp;因此，在其他次目录层级内，就可以随开发者自行来配置了。  

**四.&nbsp;目录树(directory&nbsp;tree)&nbsp;:**  

在Linux底下，所有的文件与目录都是由根目录开始的。那是所有目录与文件的源头,&nbsp;然后再一个一个的分支下来，因此，我们也称这种目录配置方式为：目录树(directory&nbsp;tree),&nbsp;这个目录树的主要特性有：  

目录树的启始点为根目录&nbsp;(/,&nbsp;root)；  

每一个目录不止能使用本地端的&nbsp;partition&nbsp;的文件系统，也可以使用网络上的&nbsp;filesystem&nbsp;。举例来说，&nbsp;可以利用&nbsp;Network&nbsp;File&nbsp;System&nbsp;(NFS)&nbsp;服务器挂载某特定目录等。  

每一个文件在此目录树中的文件名(包含完整路径)都是独一无二的。  

如果我们将整个目录树以图的方法来显示，并且将较为重要的文件数据列出来的话，那么目录树架构就如下图所示：  

![](images/f65e7e1280d61f5344794f5f2433f01c5d836e2ad7de12a773bb2982120b65ed.png)  

**五.&nbsp;绝对路径与相对路径**  

除了需要特别注意的FHS目录配置外，在文件名部分我们也要特别注意。因为根据档名写法的不同，也可将所谓的路径(path)定义为绝对路径(absolute)与相对路径(relative)。&nbsp;这两种文件名/路径的写法依据是这样的：  

**绝对路径：** 由根目录(/)开始写起的文件名或目录名称，&nbsp;例如&nbsp;/home/dmtsai/.bashrc；  

**相对路径：** 相对于目前路径的文件名写法。&nbsp;例如&nbsp;./home/dmtsai&nbsp;或&nbsp;http://www.cnblogs.com/home/dmtsai/&nbsp;等等。反正开头不是&nbsp;/&nbsp;就属于相对路径的写法  

而你必须要了解，相对路径是以你当前所在路径的相对位置来表示的。举例来说，你目前在&nbsp;/home&nbsp;这个目录下，&nbsp;如果想要进入&nbsp;/var/log&nbsp;这个目录时，可以怎么写呢？  

cd&nbsp;/var/log&nbsp;&nbsp;&nbsp;(absolute)  

cd&nbsp;../var/log&nbsp;(relative)  

因为你在&nbsp;/home&nbsp;底下，所以要回到上一层&nbsp;(../)&nbsp;之后，才能继续往&nbsp;/var&nbsp;来移动的，特别注意这两个特殊的目录：  

.&nbsp;&nbsp;：代表当前的目录，也可以使用&nbsp;./&nbsp;来表示；  

..&nbsp;：代表上一层目录，也可以&nbsp;../&nbsp;来代表。  

这个&nbsp;.&nbsp;与&nbsp;..&nbsp;目录概念是很重要的，你常常会看到&nbsp;cd&nbsp;..&nbsp;或&nbsp;./command&nbsp;之类的指令下达方式，&nbsp;就是代表上一层与目前所在目录的工作状态。  

**实例1：如何先进入/var/spool/mail/目录，再进入到/var/spool/cron/目录内？**  

**命令**：  

cd&nbsp;/var/spool/mail  

cd&nbsp;../cron  

**说明：** 由于/var/spool/mail与/var/spool/cron是同样在/var/spool/目录中。如此就不需要在由根目录开始写起了。这个相对路径是非常有帮助的，尤其对于某些软件开发商来说。&nbsp;一般来说，软件开发商会将数据放置到/usr/local/里面的各相对目录。&nbsp;但如果用户想要安装到不同目录呢？就得要使用相对路径。  

**实例2：网络文件常常提到类似./run.sh之类的数据，这个指令的意义为何？**  

**说明：** 由于指令的执行需要变量的支持，若你的执行文件放置在本目录，并且本目录并非正规的执行文件目录(/bin,&nbsp;/usr/bin等为正规)，此时要执行指令就得要严格指定该执行档。./代表本目录的意思，所以./run.sh代表执行本目录下，&nbsp;名为run.sh的文件。  

参考资料：《鸟哥的linux私房菜》  

### [Linux文件类型与扩展名](http://www.cnblogs.com/peida/archive/2012/11/22/2781912.html)  

Linux文件类型和Linux文件的文件名所代表的意义是两个不同的概念。我们通过一般应用程序而创建的比如file.txt、file.tar.gz&nbsp;，这些文件虽然要用不同的程序来打开，但放在Linux文件类型中衡量的话，大多是常规文件(也被称为普通文件)。  

**一.&nbsp;文件类型**  

Linux文件类型常见的有：普通文件、目录文件、字符设备文件和块设备文件、符号链接文件等，现在我们进行一个简要的说明。  

**1.&nbsp;普通文件**  

我们用&nbsp;ls&nbsp;-lh&nbsp;来查看某个文件的属性，可以看到有类似-rwxrwxrwx，值得注意的是第一个符号是&nbsp;-&nbsp;，这样的文件在Linux中就是普通文件。这些文件一般是用一些相关的应用程序创建，比如图像工具、文档工具、归档工具...&nbsp;....&nbsp;或&nbsp;cp工具等。这类文件的删除方式是用rm&nbsp;命令。&nbsp;另外，依照文件的内容，又大略可以分为：  

**1&gt;.&nbsp;纯文本档(ASCII)：**  

这是Linux系统中最多的一种文件类型，称为纯文本档是因为内容为我们人类可以直接读到的数据，例如数字、字母等等。&nbsp;几乎只要我们可以用来做为设定的文件都属于这一种文件类型。&nbsp;举例来说，你可以用命令：&nbsp;cat&nbsp;\~/.bashrc&nbsp;来看到该文件的内容。&nbsp;(cat&nbsp;是将一个文件内容读出来的指令).  

**2&gt;.&nbsp;二进制文件(binary)：**  

Linux系统其实仅认识且可以执行二进制文件(binary&nbsp;file)。Linux当中的可执行文件(scripts,&nbsp;文字型批处理文件不算)就是这种格式的文件。&nbsp;刚刚使用的命令cat就是一个binary&nbsp;file。  

**3&gt;.&nbsp;数据格式文件(data)：**  

有些程序在运作的过程当中会读取某些特定格式的文件，那些特定格式的文件可以被称为数据文件&nbsp;(data&nbsp;file)。举例来说，我们的Linux在使用者登录时，都会将登录的数据记录在&nbsp;/var/log/wtmp那个文件内，该文件是一个data&nbsp;file，他能够透过last这个指令读出来！&nbsp;但是使用cat时，会读出乱码～因为他是属于一种特殊格式的文件？  

**2.&nbsp;目录文件**  

当我们在某个目录下执行，看到有类似&nbsp;drwxr-xr-x&nbsp;，这样的文件就是目录，目录在Linux是一个比较特殊的文件。注意它的第一个字符是d。创建目录的命令可以用&nbsp;mkdir&nbsp;命令，或cp命令，cp可以把一个目录复制为另一个目录。删除用rm&nbsp;或rmdir命令。  

**3.&nbsp;字符设备或块设备文件**  

如时您进入/dev目录，列一下文件，会看到类似如下的:  

#&nbsp;ls&nbsp;-al&nbsp;/dev/tty  

crw-rw-rw-&nbsp;1&nbsp;root&nbsp;tty&nbsp;5,&nbsp;0&nbsp;11-03&nbsp;15:11&nbsp;/dev/tty  

#&nbsp;ls&nbsp;-la&nbsp;/dev/sda1  

brw-r-----&nbsp;1&nbsp;root&nbsp;disk&nbsp;8,&nbsp;1&nbsp;11-03&nbsp;07:11&nbsp;/dev/sda1  

我们看到/dev/tty的属性是&nbsp;crw-rw-rw-&nbsp;，注意前面第一个字符是&nbsp;c&nbsp;，这表示字符设备文件。比如猫等串口设备。我们看到&nbsp;/dev/sda1&nbsp;的属性是&nbsp;brw-r-----&nbsp;，注意前面的第一个字符是b，这表示块设备，比如硬盘，光驱等设备。  

这个种类的文件，是用mknode来创建，用rm来删除。目前在最新的Linux发行版本中，我们一般不用自己来创建设备文件。因为这些文件是和内核相关联的。  

与系统周边及储存等相关的一些文件，&nbsp;通常都集中在/dev这个目录之下！通常又分为两种：  

**区块(block)设备档&nbsp;：**  

就是一些储存数据，&nbsp;以提供系统随机存取的接口设备，举例来说，硬盘与软盘等就是啦！&nbsp;你可以随机的在硬盘的不同区块读写，这种装置就是成组设备！你可以自行查一下/dev/sda看看，&nbsp;会发现第一个属性为[&nbsp;b&nbsp;]！  

**字符(character)设备文件：**  

亦即是一些串行端口的接口设备，&nbsp;例如键盘、鼠标等等！这些设备的特色就是一次性读取的，不能够截断输出。&nbsp;举例来说，你不可能让鼠标跳到另一个画面，而是滑动到另一个地方！第一个属性为&nbsp;[&nbsp;c&nbsp;]。  

**4.&nbsp;数据接口文件(sockets)：**  

数据接口文件(或者：套接口文件)，这种类型的文件通常被用在网络上的数据承接了。我们可以启动一个程序来监听客户端的要求，&nbsp;而客户端就可以透过这个socket来进行数据的沟通了。第一个属性为&nbsp;[&nbsp;s&nbsp;]，&nbsp;最常在/var/run这个目录中看到这种文件类型了。  

例如：当我们启动MySQL服务器时，会产生一个mysql.sock的文件。  

#&nbsp;ls&nbsp;-lh&nbsp;/var/lib/mysql/mysql.sock  

srwxrwxrwx&nbsp;1&nbsp;mysql&nbsp;mysql&nbsp;0&nbsp;04-19&nbsp;11:12&nbsp;/var/lib/mysql/mysql.sock  

注意这个文件的属性的第一个字符是&nbsp;s。  

**5.&nbsp;符号链接文件：**  

当我们查看文件属性时，会看到有类似&nbsp;lrwxrwxrwx,注意第一个字符是l，这类文件是链接文件。是通过ln&nbsp;-s&nbsp;源文件名&nbsp;新文件名&nbsp;。上面是一个例子，表示setup.log是install.log的软链接文件。怎么理解呢？这和Windows操作系统中的快捷方式有点相似。  

符号链接文件的创建方法举例:  

#&nbsp;ls&nbsp;-lh&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;296K&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

#&nbsp;ln&nbsp;-s&nbsp;log2012.log&nbsp;&nbsp;linklog.log  

#&nbsp;ls&nbsp;-lh&nbsp;\*.log  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;11&nbsp;11-22&nbsp;06:58&nbsp;linklog.log&nbsp;-&gt;&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;296K&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

**6.&nbsp;数据输送文件(FIFO,pipe):**  

FIFO也是一种特殊的文件类型，他主要的目的在解决多个程序同时存取一个文件所造成的错误问题。&nbsp;FIFO是first-in-first-out的缩写。第一个属性为[p]&nbsp;。  

**二.&nbsp;Linux文件扩展名**  

**1.&nbsp;扩展名类型**  

基本上，Linux的文件是没有所谓的扩展名的，一个Linux文件能不能被执行，与他的第一栏的十个属性有关，&nbsp;与档名根本一点关系也没有。这个观念跟Windows的情况不相同喔！在Windows底下，&nbsp;能被执行的文件扩展名通常是&nbsp;.com&nbsp;.exe&nbsp;.bat等等，而在Linux底下，只要你的权限当中具有x的话，例如[&nbsp;-rwx-r-xr-x&nbsp;]&nbsp;即代表这个文件可以被执行。  

不过，可以被执行跟可以执行成功是不一样的～举例来说，在root家目录下的install.log&nbsp;是一个纯文本档，如果经由修改权限成为&nbsp;-rwxrwxrwx&nbsp;后，这个文件能够真的执行成功吗？&nbsp;当然不行～因为他的内容根本就没有可以执行的数据。所以说，这个x代表这个文件具有可执行的能力，&nbsp;但是能不能执行成功，当然就得要看该文件的内容.  

虽然如此，不过我们仍然希望可以藉由扩展名来了解该文件是什么东西，所以，通常我们还是会以适当的扩展名来表示该文件是什么种类的。底下有数种常用的扩展名：  

\*.sh&nbsp;：&nbsp;脚本或批处理文件&nbsp;(scripts)，因为批处理文件为使用shell写成的，所以扩展名就编成&nbsp;.sh  

\*Z,&nbsp;\*.tar,&nbsp;\*.tar.gz,&nbsp;\*.zip,&nbsp;\*.tgz：&nbsp;经过打包的压缩文件。这是因为压缩软件分别为&nbsp;gunzip,&nbsp;tar&nbsp;等等的，由于不同的压缩软件，而取其相关的扩展名！  

\*.html,&nbsp;\*.php：网页相关文件，分别代表&nbsp;HTML&nbsp;语法与&nbsp;PHP&nbsp;语法的网页文件。&nbsp;.html&nbsp;的文件可使用网页浏览器来直接开启，至于&nbsp;.php&nbsp;的文件，&nbsp;则可以透过&nbsp;client&nbsp;端的浏览器来&nbsp;server&nbsp;端浏览，以得到运算后的网页结果。  

基本上，Linux系统上的文件名真的只是让你了解该文件可能的用途而已，真正的执行与否仍然需要权限的规范才行。例如虽然有一个文件为可执行文件，如常见的/bin/ls这个显示文件属性的指令，不过，如果这个文件的权限被修改成无法执行时，那么ls就变成不能执行。  

上述的这种问题最常发生在文件传送的过程中。例如你在网络上下载一个可执行文件，但是偏偏在你的&nbsp;Linux系统中就是无法执行！呵呵！那么就是可能文件的属性被改变了。不要怀疑，从网络上传送到你的&nbsp;Linux系统中，文件的属性与权限确实是会被改变的。  

**2.&nbsp;Linux文件名长度限制：**  

在Linux底下，使用预设的Ext2/Ext3文件系统时，针对文件名长度限制为：  

单一文件或目录的最大容许文件名为&nbsp;255&nbsp;个字符  

包含完整路径名称及目录&nbsp;(/)&nbsp;之完整档名为&nbsp;4096&nbsp;个字符  

是相当长的档名！我们希望Linux的文件名可以一看就知道该文件在干嘛的，&nbsp;所以档名通常是很长很长。  

**3.&nbsp;Linux文件名的字符的限制：**  

由于Linux在文字接口下的一些指令操作关系，一般来说，你在设定Linux底下的文件名时，&nbsp;最好可以避免一些特殊字符比较好！例如底下这些：  

\*&nbsp;?&nbsp;&gt;&nbsp;&lt;&nbsp;;&nbsp;&amp;&nbsp;!&nbsp;[&nbsp;]&nbsp;|&nbsp;\&nbsp;'&nbsp;"&nbsp;\`&nbsp;(&nbsp;)&nbsp;{&nbsp;}  

因为这些符号在文字接口下，是有特殊意义的。另外，文件名的开头为小数点“.”时，&nbsp;代表这个文件为隐藏文件！同时，由于指令下达当中，常常会使用到&nbsp;-option&nbsp;之类的选项，&nbsp;所以你最好也避免将文件档名的开头以&nbsp;-&nbsp;或&nbsp;+&nbsp;来命名。  

### [linux文件属性详解](http://www.cnblogs.com/peida/archive/2012/11/23/2783762.html)  

Linux&nbsp;文件或目录的属性主要包括：文件或目录的节点、种类、权限模式、链接数量、所归属的用户和用户组、最近访问或修改的时间等内容。**文件属性通过ls -l命令查看**。  

#&nbsp;**ls&nbsp;-lih**  

总计&nbsp;316K  

2095120&nbsp;lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;11&nbsp;11-22&nbsp;06:58&nbsp;linklog.log&nbsp;-&gt;&nbsp;log2012.log  

2095112&nbsp;-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;296K&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

2095110&nbsp;-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;log2013.log  

2095107&nbsp;-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-13&nbsp;06:03&nbsp;log2014.log  

2095117&nbsp;-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-13&nbsp;06:06&nbsp;log2015.log  

2095118&nbsp;-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-16&nbsp;14:41&nbsp;log2016.log  

2095119&nbsp;-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-16&nbsp;14:43&nbsp;log2017.log  

2095113&nbsp;drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;4.0K&nbsp;10-27&nbsp;01:58&nbsp;scf  

2095109&nbsp;drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;4.0K&nbsp;11-13&nbsp;06:08&nbsp;test3  

2095131&nbsp;drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;4.0K&nbsp;11-13&nbsp;05:50&nbsp;test4  

**说明：**  

第一列：inode  

第二列：文件类型和权限；  

第三列：&nbsp;硬链接个数；  

第四列：&nbsp;属主；  

第五列：所归属的组；  

第六列：文件或目录的大小；  

第七列和第八列：最后访问或修改时间；  

第九列：文件名或目录名  

我们以log2012.log为例：  

2095112&nbsp;-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;296K&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

inode&nbsp;的值是：2095112  

文件类型：文件类型是-，表示这是一个普通文件；  

文件权限：文件权限是rw-r--r--&nbsp;，表示文件属主可读、可写、不可执行，文件所归属的用户组不可写，可读，不可执行，其它用户不可写，可读，不可执行；  

硬链接个数：&nbsp;log2012.log这个文件没有硬链接；因为数值是1，就是他本身；  

文件属主：也就是这个文件归哪于哪个用户&nbsp;，它归于root，也就是第一个root；  

文件属组：也就是说，对于这个文件，它归属于哪个用户组，在这里是root用户组；  

文件大小：文件大小是296k个字节；  

访问可修改时间&nbsp;：这里的时间是最后访问的时间，最后访问和文件被修改或创建的时间，有时并不是一致的；  

当然文档的属性不仅仅包括这些，这些是我们最常用的一些属性。  

**关于inode：**  

inode&nbsp;译成中文就是索引节点。每个存储设备或存储设备的分区(存储设备是硬盘、软盘、U盘等等)被格式化为文件系统后，应该有两部份，一部份是inode，另一部份是Block，Block是用来存储数据用的。而inode呢，就是用来存储这些数&nbsp;据的信息，这些信息包括文件大小、属主、归属的用户组、读写权限等。inode为每个文件进行信息索引，所以就有了inode的数值。操作系统根据指令，&nbsp;能通过inode值最快的找到相对应的文件。  

做个比喻，比如一本书，存储设备或分区就相当于这本书，Block相当于书中的每一页，inode&nbsp;就相当于这本书前面的目录，一本书有很多的内容，如果想查找某部份的内容，我们可以先查目录，通过目录能最快的找到我们想要看的内容。虽然不太恰当，但还是比较形象。  

当我们用ls&nbsp;查看某个目录或文件时，如果加上-i&nbsp;参数，就可以看到inode节点了；比如我们前面所说的例子：  

#&nbsp;&nbsp;ls&nbsp;-li&nbsp;log2012.log  

2095112&nbsp;-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

log2012.log&nbsp;的inode值是&nbsp;2095112&nbsp;；&nbsp;查看一个文件或目录的inode，要通过ls&nbsp;命令的的&nbsp;-i参数。  

## 三、常用：clear, history  

### clear, 清楚屏幕  

### history,查询命令执行历史记录  

history 3 //查看最近3次历史记录  

\$ history -c // -c表示 clear，只要一执行，那么我们的历史命令列表瞬间就变得一干二净了，曾经的历史命令统统不见了，这样我们就再也不用担心信息泄露了。  

其实，你想删除历史记录可没那么容易，上面的方法其实只是个障眼法，它只是让系统暂时不显示历史命令。当你再次重新登录系统后，以前的历史就又会重新出现。  

我们试了一下，确实是这样子的，这到底是怎么一回事呢？  

事情的真相是这样的：history-c 命令删除的只是 Linux 系统内存中的历史命令，当 Shell 退出时，就不会有历史命令追加到文件 .bash\_history 中。但当重新登录到 Shell 时，Shell 便会加载文件 .bash\_history，该文件中存储着曾经输入的历史命令，因此，系统的历史命令就又出现了。  

那么如何真正彻彻底底地删除所有的历史命令呢？我们可以采用以下方法。  

[roc@roclinux \~]\$ history -c  

[roc@roclinux \~]\$ history -w  

history-w 的作用就是用内存中的历史命令覆盖.bash\_histroy 文件的内容，这样，即使 Shell 重新加载也加载不到任何命令了，因为此时 .bash\_history 文件中已经空空如也了。  

history: usage: history [-c] [-d offset] [n] or history -anrw [filename] or history -ps arg [arg...]  

**history命令：** 用于显示历史记录和执行过的指令命令。**history命令**读取历史命令文件中的目录到历史命令缓冲区和将历史命令缓冲区中的目录写入命令文件。该命令单独使用时，仅显示历史命令，在命令行中，可以使用符号**!执行指定序号的历史命令**。**例如**，要执行第2个历史命令，则输入**!2**。  

**history命令：** 是被保存在内存中的，当退出或者登录shell时，会自动保存或读取。在内存中，历史命令仅能够存储1000条历史命令，该数量是由环境变量&nbsp;**HISTSIZE**进行控制。**默认是不显示命令的执行时间**，命令的执行时间，history 已经记录，只是没有显示。  

**注：** 如想查询某个用户在系统上执行了什么命令，可以使用**root**用户身份登录系统，检查**Home**目录下的**用户主目录**下的“**.bash\_history”** 文件，该文件记录了用户所使用的命令和历史信息。  

**语法:**  

**history(选项)(参数)**  

**选项:**  

**-c：** 清空当前历史命令；  

**-a：** 将历史命令缓冲区中命令写入历史命令文件中；  

**-r：** 将历史命令文件中的命令读入当前历史命令缓冲区；  

**-w：** 将当前历史命令缓冲区命令写入历史命令文件中;  

**-d<offset>：** 删除历史记录中第offset个命令  

**-n<filename>：** 读取指定文件  

### alias,为命令设置别名   

**alias [-p][命令别名]=[原命令名称]**  

-p 显示已经存在的命令别名  

为原命令定义新的别名，可以将一些较长的命令进行简化，以便书写或者记忆。  

定义命令别名，即使用“别名”代替“原命令名称”，但最终实际使用到的命令仍然是原命令。  

使用该指令时，用户必须使用单引号' '将原来的命令引起来，防止特殊字符导致错误。  

\$&nbsp;alias  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#显示目前系统下所有已经存在的命令别名  

\$&nbsp;alias&nbsp;-p&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#显示目前系统下所有已经存在的命令别名  

例如，可以使用该指令对命令"ls -l"进行别名设置，以实现新指令的功能与其相同，则输入下面的命令：  

\$ alias cc='ls -l'    #设置别名  

注意：设置命令别名的时候，一定要使用单引号将原始命令引起来。  

以上命令所表达的意思是使用新指令"cc"作为原始指令"ls -l"的别名。接下来，用户就可以直接使用指令"cc"实现与原始指令"ls -l"相同的功能。  

使用新定义的别名"cc"显示当前目录下的文件列表，输入如下命令：  

\$ cc      #相当于ls -l  

执行上面的命令后，其功能与原始指令相同。  

那么，要获得命令别名的原始命令，则可以通过指令"type"实现，输入如下命令：  

\$ type cc  #显示命令别名的原始命令  

cc is aliased to \`ls -l'  #显示结果  

该指令的作用只局限于该次登入的操作。若要每次登入都能够使用这些命令别名，则可将相应的alias命令存放到bash的初始化文件"/etc/bashrc"中。  

实用：对于经常使用到的别名、函数，如果不能修改用户目录下的.bashrc/.profile文件，可以将其放置在一个sh脚本中，每次打开新的命令行窗口的时候执行一次这个脚本，这个脚本中的别名、函数就可以使用了。  

## 四、文件查找  

### type,查找指定命令的类型  

\$ type&nbsp;-a&nbsp;cd  

cd is a shell builtin  // cd是shell的内建命令(build-in)  

\$ type&nbsp;-a ls  

ls is aliased to \`ls --color=auto'  // ls是一个外部命令，并显示该命令的路径  

ls is /bin/ls  

\$ type -p ls //加上-p参数后，就相当于which命令。  

type命令其实不能算查找命令，它是用来区分某个命令到底是由shell内建的，还是由shell外部的独立二进制文件提供的。如果一个命令是外部命令，那么使用-p参数，会显示该命令的路径，相当于which命令。  

type命令用来显示指定命令的类型。一个命令的类型可以是如下之一，  

•alias 别名  

•keyword 关键字，shell保留字  

•function 函数，shell函数  

•builtin 内建命令，shell内建命令  

•file 文件，磁盘文件，外部命令  

•unfound 没有找到  

type命令是Linux系统的一种机制，知道了是那种类型，我们就可以针对性的获取帮助。比如内建命令可以用help命令来获取帮助，外部命令用man或者info来获取帮助。  

选项参数：  

-a可以显示所有可能的类型，比如有些命令如pwd是shell内建命令，也可以是外部命令。  

-p只返回外部命令的信息，相当于which命令。  

-f只返回shell函数的信息。  

-t 只返回指定类型的信息。  

type命令也可以用来查看当前shell中的名字是否定义,如查看函数或变量是否定义。  

例如，在执行Android源码目录下build/envsetup.sh脚本之前，查找cgrep的结果是找不到，在执行脚本之后，会显示cgrep是一个函数。  

\$ type cgrep  

bash: type: cgrep :not found //没找到,未定义,说明不是命令、函数、变量。  

\$ . build/envsetup.sh  

\$ type cgrep  

cgrep is a function //执行完envsetup.sh后,cgrep变成了已定义,cgrep是一个函数。下面是其定义的内容。  

cgrep() {  

find . -name .repo -prune -o -name .git -prune -o -type f \( -name ‘\*.c’ -o -name ‘\*.cc’ -o -name ‘\*.cpp’ -o -name ‘\*.h’ \) -print0 | xargs -0 grep --color -n “\$@”  

}  

### [which](http://www.cnblogs.com/peida/archive/2012/11/08/2759805.html),可执行文件查找  

**\$ which grep**  

which命令的作用是，在PATH变量指定的路径中，搜索某个系统命令的位置，并且返回第一个搜索结果。可以使用which命令查看某个系统命令是否存在，以及执行的是哪一个位置的命令。不同的 PATH 配置所找到的命令会不一样。  

**which [-a] command**  //-a,将所有由PATH目录中可以找到的指令均列出，而不止第一个被找到的指令名称。  

**实例：查找文件、显示命令路径**  

#&nbsp;which&nbsp;pwd  

/bin/pwd  

#&nbsp;&nbsp;which&nbsp;adduser  

/usr/sbin/adduser  

#&nbsp;which&nbsp;which  

alias&nbsp;which='alias&nbsp;|&nbsp;/usr/bin/which&nbsp;--tty-only&nbsp;--read-alias&nbsp;--show-dot&nbsp; --show-tilde'  

/usr/bin/which  

**说明：** 竟然会有两个&nbsp;which&nbsp;，其中一个是&nbsp;alias&nbsp;这就是所谓的“命令别名”，意思是输入&nbsp;which&nbsp;会等於后面接的那串命令。  

#&nbsp;which&nbsp;cd  

**说明：** cd&nbsp;这个常用的命令竟然找不到啊。为什么呢？这是因为&nbsp;cd&nbsp;是bash&nbsp;内建的命令，但是&nbsp;which&nbsp;默认是找&nbsp;PATH&nbsp;内的目录，所以找不到。  

### [whereis](http://www.cnblogs.com/peida/archive/2012/11/09/2761928.html),可执行文件查找, man page查找  

\$ **whereis ifconfig**  

ifconfig: /sbin/ifconfig /usr/share/man/man8/ifconfig.8.gz  

**\$ whereis [-bmsu] 文件或目录名**  

选项与参数：  

-l :可以列出whereis 会去查询的几个主要目录  

-b :只找 binary格式的文件  

-m :只找在说明文件manual路径下的文件  

-s :只找source来源文件  

-u :搜寻不在上述三个项目当中的其他特殊文件  

例子：  

将和一个文件相关的文件都查找出来  

#&nbsp;whereis&nbsp;tomcat  

tomcat:  

#&nbsp;whereis&nbsp;svn  

svn:&nbsp;/usr/bin/svn&nbsp;/usr/local/svn&nbsp;/usr/share/man/man1/svn.1.gz  

说明：tomcat没安装，找不出来，svn安装找出了很多相关文件  

[root@study \~]# whereis passwd  #全部的文件通通列出来  

passwd: /usr/bin/passwd /etc/passwd /usr/share/man/man1/passwd.1.gz  

/usr/share/man/man5/passwd.5.gz  

[root@study \~]# whereis -m passwd  #只有在man里面的文件才抓出来  

passwd: /usr/share/man/man1/passwd.1.gz /usr/share/man/man5/passwd.5.gz  

### locate,数据库查找  

**查找和pwd相关的所有文件**  

peida-VirtualBox&nbsp;\~&nbsp;#&nbsp;locate&nbsp;pwd  

/bin/pwd  

/etc/.pwd.lock  

/sbin/unix\_chkpwd  

/usr/bin/pwdx  

/usr/include/pwd.h  

/usr/lib/python2.7/dest-packages/twisted/python/fakepwd.py  

/usr/lib/python2.7/dest-packages/twisted/python/fakepwd.pyc  

/usr/lib/python2.7/dest-packages/twisted/python/test/test\_fakepwd.py  

/usr/lib/python2.7/dest-packages/twisted/python/test/test\_fakepwd.pyc  

/usr/lib/syslinux/pwd.c32  

/usr/share/help/C/empathy/irc-join-pwd.page  

/usr/share/help/ca/empathy/irc-join-pwd.page  

/usr/share/help/cs/empathy/irc-join-pwd.page  

/usr/share/help/de/empathy/irc-join-pwd.page  

/usr/share/help/el/empathy/irc-join-pwd.page  

**搜索etc目录下所有以sh开头的文件**  

peida-VirtualBox&nbsp;\~&nbsp;#&nbsp;locate&nbsp;/etc/sh  

/etc/shadow  

/etc/shadow-  

/etc/shells  

**搜索etc目录下，所有以m开头的文件**  

peida-VirtualBox&nbsp;\~&nbsp;#&nbsp;locate&nbsp;/etc/m  

/etc/magic  

/etc/magic.mime  

/etc/mailcap  

/etc/mailcap.order  

/etc/manpath.config  

/etc/mate-settings-daemon  

**\$ locate [-iclSr] keyword**  

-i ：忽略大小写的差异；  

-c ：不输出档名，仅计算找到的文件数量  

-l ：仅输出几行的意思，例如输出五行则是 -l 5  

-S ：输出locate所使用的数据库文件的相关信息，包括该数据库纪录的文件/目录数量等  

-r 使用正规运算式做寻找的条件(**在AS4下选项要这样：--r** )。  

-u /-U 建立数据库，-u 会由根目录开始，-U 则可以指定开始的位置。  

-e 将排除在寻找的范围之外。  

-l 如果是1则启动安全模式。在安全模式下，使用者不会看到权限无法看到的档案。这会始速度减  

慢，因为 locate 必须至实际的档案系统中取得档案的权限资料。  

-f 将特定的档案系统排除在外，例如我们没有道理要把 proc 档案系统中的档案放在数据库中。  

-q 安静模式，不会显示任何错误讯息。  

-n 至多显示个输出。  

-o 指定数据库存的名称。  

-d 指定数据库的路径  

-h 显示辅助讯息  

-v 显示更多的讯息  

-V 显示程序的版本讯息  

使用 locate 来寻找数据的时候特别的快， 这是因为locate寻找的数据是由“已建立的数据库/var/lib/mlocate/”里面的数据所搜寻到的，所以不用直接在去硬盘当中存取数据，因此很快。  

那么有什么限制呢？就是因为他是经由数据库来搜寻的，而数据库的建立默认是在每天执行一次(每个distribution都不同，CentOS 7.x 是每天更新数据库一次)，所以当你新建立起来的文件， 却还在数据库更新之前搜寻该文件，那么 locate 会告诉你“找不到”，因为必须要更新数据库，那能否手动更新数据库？当然可以，更新 locate 数据库的方法非常简单，直接输入“updatedb”就可以了。updatedb 指令会去读取 /etc/updatedb.conf 这个配置文件的设定，然后再去硬盘里面进行搜寻文件名的动作，最后更新整个数据库文件。因为updatedb会去搜寻硬盘，所以当你执行updatedb时，可能会等待数分钟的时间。  

 updatedb：根据 /etc/updatedb.conf 的设定去搜寻系统硬盘内的文件名，并更新 /var/lib/mlocate 内的数据库文件；  

 locate：依据 /var/lib/mlocate 内的数据库记载，找出用户输入的关键词文件名。  

locate命令比find**快**得多，**原因在于它不搜索具体目录，而是搜索一个数据库(/var/lib/locatedb)**，这个数据库中含有本地所有文件信息。Linux系统自动创建这个数据库，并且每天自动更新一次，所以使用locate命令查不到最新变动过的文件。为了避免这种情况，可以在使用locate之前，**先使用updatedb命令，手动更新数据库**。(当前目录下有一个文件，而使用这个命令时却查找不到这个文件，就是因为数据库没有同步更新。)  

locate命令的使用实例：  

\$ locate /etc/sh #搜索etc目录下所有以sh开头的文件。  

\$ locate \~/m #搜索用户主目录下，所有以m开头的文件。  

\$ locate -i \~/m #搜索用户主目录下，所有以m开头的文件，并且忽略大小写。  

**范例：**  

1) locate chdrv : 寻找所有叫 chdrv 的档案  

2) locate -n 100 a.out : 寻找所有叫 a.out 的档案，但最多只显示 100 个  

3) locate -u : 建立数据库  

4) locate命令可以在搜寻数据库时快速找到档案，数据库由updatedb程序来更新，updatedb是由cron daemon周期性建立的，locate命令在搜寻数据库时比由整个由硬盘资料来搜寻资料来得快，但较差劲的是locate所找到的档案若是最近才建立或刚更名的，可能会找不到，在内定值中，updatedb每天会跑一次，可以由修改crontab来更新设定值。(etc/crontab)  

5) locate指定用在搜寻符合条件的档案，它会去储存档案与目录名称的数据库内，寻找合乎范本样式条件的档案或目录，可以使用特殊字元(如”\*”或”?”等)来指定范本样式，**如指定范本为kcpa\*ner, locate会找出所有起始字串为kcpa且结尾为ner的档案或目录，** 如名称为kcpartner若目录录名称为kcpa\_ner则会列出该目录下包括子目录在内的所有档案。  

6) locate指令和find找寻档案的功能类似，但locate是透过update程序将硬盘中的所有档案和目录资料先建立一个索引数据库，在执行loacte时直接找该索引，查询速度会较快，索引数据库一般是由操作系统管理，但也可以直接下达update强迫系统立即修改索引数据库。  

不过第一次在执行update後再使用locate寻找档案常会失败，此时就要执行slocate -u该命令(也可执行updatedb指令，其效果相同)来更新slocate数据库，该命令会在/usr/sbin下产生slocate执行档，再由locate到此数据库寻找所要找的资料。  

### find,查找文件  

#### find基础  

find /path/to/search -name filename //在指定的路径&nbsp;/path/to/search&nbsp;中查找名为&nbsp;filename&nbsp;的文件或目录。  

find /path/to/search -not -path /exclude/directory //排除指定的目录&nbsp;/exclude/directory  

find /path/to/search -not -path /exclude/directory -name "\*.txt" //-not -path&nbsp;放在其他搜索条件之前，以确保正确排除指定路径  

find /path/to/search -name "\*.txt" -prune -o -name "\*.cpp" -print //注意有-prune选项时必须加-print才能显示正确的结果  

\$ find -name connection.c //在当前目录下查找名为connection.c的文件。省略路径默认表示当前所在路径。  

\$ find -iname conNecTIon.c //忽略大小写  

\$ find /mnt/hgfs -name connection.c //指定查找的目录  

\$ find . -name "\*config\*"  //使用通配符，必须在搜索字符串外加双引号  

\$ find . -name ".config"    //使用通配符，必须在搜索字符串外加双引号  

\$ find /mnt/hgfs -name connection.c -exec ls -l {} +  

\$ find /mnt/hgfs -name connection.c -exec ls -l {} \;  

\$ find /mnt/hgfs -name connection.c | xargs ls -l  

\$ find . -name "\*.conf" -ls  //类似 ls -l 显示详细信息  

\$ find . -name "\*.tmp" -delete  //直接删除找到的文件  

\$ find . -name "\*.log" -exec rm {} \;  //对结果执行Shell命令，{}代表找到的文件名，\;代表命令结束  

**\$ find [path] [options] [tests] [actions]**  

参考：linux程序设计(第4版),Neil Matthew,陈建, 第2章shell程序设计--2.6.5 命令--17 find、grep  

![](images/681d82be0c6892aec1d5c7ec77e7e07deabd78e578fb956e4295991dde807f90.jpg)  

![](images/8ce64ecb9b13c5cd96f10bcea4c31325e4d5fd0dec30831c0858f89afd69c179.jpg)  

![](images/2e0225aebf17a5e7f3773ecab3f4613231ccef25a77b6b90a06611444f2d7874.jpg)  

![](images/d92e49c963536f29459ff700a22bb60007c2e96f266b5ecbf444a27e81d67ddf.jpg)  

-maxdepth选项允许指定find命令搜索的最大目录深度。只查找当前目录而不查找子目录，可以这样做：  

\$ find . -maxdepth 1  

-maxdepth 1：指定最大搜索深度为1，即只查找当前目录。  

**\$ find [path] [options] expression**  //也有资料表示成这种形式  

path：所要搜索的目录及其所有子目录。省略的时候默认为当前目录。  

options：所要搜索的文件的特征。  

expression：对搜索结果进行特定的处理。  

**options**：  

-name  按照文件名查找文件  

-user   按照文件属主来查找文件。  

-size     按大小查找，以block为单位，一个block是512B  

-mtime -n +n  按照文件的更改时间来查找文件，-n表示文件更改时间距现在n天以内，+n表示文件更改时间距现在n天以前。find命令还有-atime和-ctime选项。  

-perm     按文件权限查找  

-mount, -xdev:只检查和指定目录在同一个文件系统下的文件,避免列出其它文件系统中的文件  

-amin n:在过去n 分钟内被读取过  

-anewer file:比文件file 更晚被读取过的文件  

-atime n:在过去n 天过读取过的文件  

-cmin n:在过去n 分钟内被修改过  

-cnewer file :比文件file 更新的文件  

-ctime n:在过去n 天过修改过的文件  

-empty:空的文件-gid n or -group name:gid 是n 或是group 名称是name  

-size n:文件大小是n 单位,b 代表512 位元组的区块,c 表示字元数,k 表示kilo bytes,w 是二个位元组。  

-type c:按文件类型查找，文件类型如下，  

d: 目录，c: 字型装置文件，b: 区块装置文件，p: 具名贮列，f: 一般文件，l: 符号连结，s: socket  

-path p:按照路径名查找文件,**路径名称符合p的文件**, -ipath p会忽略大小写  

-name name:按照文件名查找文件,**文件名称符合name 的文件**。-iname name会忽略大小写  

**注意**：-path和-name一样，都是**按照名字查找**，只不过一个代表目录名字，一个代表文件名字：普通文件。  

**注意**：目录也是文件：目录文件。  

因此，find -path /path1/path2/dir应该等效于find -type d -name dir。 参考：find,grep详解.doc -&gt; 例子和解释  

-pid n:process id 是n 的文件  

-atime    按最后一次访问时间查找  

-prune  使用这一选项可以使find命令不在当前指定的目录中查找，如果同时使用-depth选项，那么-prune将被find 命令忽略。//不仅仅是目录，可以忽略某个目录、或者文件。  

-group  按照文件所属的组来查找文件。  

-nogroup  查找无有效所属组的文件，即该文件所属的组在/etc/groups中不存在。  

-nouser   查找无有效属主的文件，即该文件的属主在/etc/passwd中不存在。  

-newer file1 ! file2  查找更改时间比文件file1新但比文件file2旧的文件。  

-size n：[c] 查找文件长度为n块的文件，带有c时表示文件长度以字节计。-depth：在查找文件时，首先查找当前 目录中的文件，然后再在其子目录中查找。  

-fstype：查找位于某一类型文件系统中的文件，这些文件系统类型通常可以在配置文件/etc/fstab中找到，该配置文 件中包含了本系统中有关文件系统的信息。  

-mount：在查找文件时不跨越文件系统mount点。  

-follow：如果find命令遇到符号链接文件，就跟踪至链接所指向的文件。  

-cpio：对匹配的文件使用cpio命令，将这些文件备份到磁带设备中。  

另外,下面三个的区别:  

-amin n   查找系统中最后N分钟访问的文件               -access  

-atime n  查找系统中最后n\*24小时访问的文件  

-cmin n   查找系统中最后N分钟被改变文件状态的文件     -chmod?  

-ctime n  查找系统中最后n\*24小时被改变文件状态的文件  

-mmin n   查找系统中最后N分钟被改变文件数据的文件    -modify  

-mtime n  查找系统中最后n\*24小时被改变文件数据的文件  

如果什么参数也不加，find默认搜索当前目录及其子目录，并且不过滤任何结果(也就是返回所有文件)，将它们全都显示在屏幕上。  

//上述-path和下述path参数有什么区别？ 参考：find,grep详解.doc -&gt; 例子和解释  

**find根据下列规则判断path和expression：在命令列上第一个-之前的部份为path,之后的是expression**。**如果path是空则使用当前路径,如果expression是空则使用-print为预设expression。**  

**expression**: 可使用的选项有二三十个之多,在此只介绍最常用的部份。  

-print:将匹配的文件输出到标准输出。  

-exec:对匹配的文件执行该参数所给出的shell命令。相应命令的形式为'command' {} \;，注意{}和\;之间有空格,{}内部没有空格。  

-ok:和-exec的作用相同，只不过以一种更为安全的模式来执行该参数所给出的shell命令，在执行每一个命令之前，都会给出提示，让用户来确定是否执行。  

例子：  

\# find . -name "\*.c",将目前目录及其子目录下所有延伸档名是c 的文件列出来  

\# find . -type f, 将目前目录其其下子目录中所有一般文件列出  

\# find . -ctime -20, 将目前目录及其子目录下所有最近20 分钟内更新过的文件列出  

**查找文件和目录**：find path -name 'key\_word'  

**查找文件**：find path -name 'key\_word' -type f  

**查找目录**：find path -name 'key\_word' -type d  

#-print 将查找到的文件输出到标准输出(**默认就有该选项**，不需要写)  

#-exec command {} \;&nbsp; 将查到的文件执行command操作,注意{}和\;之间有空格,{}内部没有空格。  

#-ok 和-exec相同，只不过在操作前要询用户  

格式中的**[expression]** 是一个表达式。最基本的表达式分为三类：设置项(option)、测试项(test)、动作项(action)，这三类又可以通过逻辑运算符(operator)组合在一起形成更大更复杂的表达式。设置项(如-depth,-maxdepth等)针对这次查找任务，而不是仅仅针对某一个文件，设置项总是返回true；测试项(test)则不同，它针对具体的一个文件进行匹配测试，如-name,-num,-user等，返回true或者false；动作项(action)则是对某一个文件进行某种动作(最常见的如-print)，返回true或者false。正是**[expression]** 部分的丰富，才使得find如此强大。此部分较复杂，后面慢慢说明。  

例如：  

find /packages/apps -name 'contacts' -type d//查找**目录**(名)  

find -name 'contacts' -type d //默认当前目录下查找，可省略路径名  

find **.** -name 1.txt //在当前目录及其子目录下查找**文件**“1.txt”；(**.** 表示当前目录,可以省略不写，如：find -name 1.txt。)  

find /tmp -name 1.txt //在“/tmp”目录及其子目录下查找文件“1.txt”。  

\$find .&nbsp;-name CallLog.java -print  #默认就有.和-print,不需要写，直接写成\$find -name CallLog.java就可以。  

#默认就是在当前目录、默认打印到标准输出。SGK  

[http://www.net527.cn/a/caozuoxitong/Linux/75.html](http://www.net527.cn/a/caozuoxitong/Linux/75.html), [http://blog.csdn.net/jakee304/article/details/1792830](http://blog.csdn.net/jakee304/article/details/1792830) ,  

**实例1：查找指定时间内访问过的文件**  

[root@peidachang&nbsp;\~]#&nbsp;find&nbsp;-atime&nbsp;-2  

.  

./logs/monitor  

./.bashrc  

./.bash\_profile  

./.bash\_history  

**说明：** 超找48小时内访问过的文件  

**实例2：根据关键字查找**  

#&nbsp;find&nbsp;.&nbsp;-name&nbsp;"\*.log"  

./log\_link.log  

./log2014.log  

./test4/log3-2.log  

./test4/log3-3.log  

./test4/log3-1.log  

./log2013.log  

./log2012.log  

./log.log  

./test5/log5-2.log  

./test5/log5-3.log  

./test5/log.log  

./test5/log5-1.log  

./test5/test3/log3-2.log  

./test5/test3/log3-3.log  

./test5/test3/log3-1.log  

./test3/log3-2.log  

./test3/log3-3.log  

./test3/log3-1.log  

**说明：** 在当前目录查找&nbsp;以.log结尾的文件。&nbsp;"**.**&nbsp;"代表当前目录  

**实例3：按照文件的权限来查找文件**  

#&nbsp;find&nbsp;/opt/soft/test/&nbsp;-perm&nbsp;777  

/opt/soft/test/log\_link.log  

/opt/soft/test/test4  

/opt/soft/test/test5/test3  

/opt/soft/test/test3  

**说明：** 查找/opt/soft/test/目录下&nbsp;权限为&nbsp;777的文件  

按照文件权限模式用-perm选项,按文件权限模式来查找文件的话。最好使用八进制的权限表示法。  

如在当前目录下查找文件权限位为755的文件，即文件属主可以读、写、执行，其他用户可以读、执行的文件，可以用：  

#&nbsp;find&nbsp;.&nbsp;-perm&nbsp;755&nbsp;-print  

还有一种表达方法：在八进制数字前面要加一个横杠-，表示都匹配，如-007就相当于777，-005相当于555,  

#&nbsp;find&nbsp;.&nbsp;-perm&nbsp;-005  

-perm mode:文件许可正好符合mode  

-perm +mode:文件许可部分符合mode  

-perm -mode: 文件许可完全符合mode  

**实例4：按类型查找**  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-name&nbsp;"\*.log"  

./log2014.log  

./test4/log3-2.log  

./test4/log3-3.log  

./test4/log3-1.log  

./log2013.log  

./log2012.log  

./log.log  

./test5/log5-2.log  

./test5/log5-3.log  

./test5/log.log  

./test5/log5-1.log  

./test5/test3/log3-2.log  

./test5/test3/log3-3.log  

./test5/test3/log3-1.log  

./test3/log3-2.log  

./test3/log3-3.log  

./test3/log3-1.log  

**说明：** 查找当目录，以.log结尾的普通文件  

**实例5：查找当前所有目录并排序**  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;d&nbsp;|&nbsp;sort  

.  

./scf  

./scf/bin  

./scf/doc  

./scf/lib  

./scf/service  

./scf/service/deploy  

./scf/service/deploy/info  

./scf/service/deploy/product  

./test3  

./test4  

./test5  

./test5/test3  

**实例6：按大小查找文件**  

#&nbsp;&nbsp;find&nbsp;.&nbsp;-size&nbsp;+1000c&nbsp;-print  

.  

./test4  

./scf  

./scf/lib  

./scf/service  

./scf/service/deploy  

./scf/service/deploy/product  

./scf/service/deploy/info  

./scf/doc  

./scf/bin  

./log2012.log  

./test5  

./test5/test3  

./test3  

**说明：** 查找当前目录大于1K的文件  

**5.使用user和nouser选项：**  

按文件属主查找文件：  

**实例1：在\$HOME目录中查找文件属主为peida的文件**  

**命令：** find&nbsp;\~&nbsp;-user&nbsp;peida&nbsp;-print  

**实例2：在/etc目录下查找文件属主为peida的文件:**  

命令：find&nbsp;/etc&nbsp;-user&nbsp;peida&nbsp;-print  

**实例3：为了查找属主帐户已经被删除的文件，可以使用-nouser选项。在/home目录下查找所有的这类文件**  

命令：find&nbsp;/home&nbsp;-nouser&nbsp;-print  

**说明：** 这样就能够找到那些属主在/etc/passwd文件中没有有效帐户的文件。在使用-nouser选项时，不必给出用户名；&nbsp;find命令能够为你完成相应的工作。  

**6．使用group和nogroup选项：**  

就像user和nouser选项一样，针对文件所属于的用户组，&nbsp;find命令也具有同样的选项，为了在/apps目录下查找属于gem用户组的文件，可以用：  

find&nbsp;/apps&nbsp;-group&nbsp;gem&nbsp;-print  

要查找没有有效所属用户组的所有文件，可以使用nogroup选项。下面的find命令从文件系统的根目录处查找这样的文件:  

find&nbsp;/&nbsp;-nogroup-print  

**7．按照更改时间或访问时间等查找文件：**  

如果希望按照更改时间来查找文件，可以使用mtime,atime或ctime选项。如果系统突然没有可用空间了，很有可能某一个文件的长度在此期间增长迅速，这时就可以用mtime选项来查找这样的文件。  

用减号-来限定更改时间在距今n日以内的文件，而用加号+来限定更改时间在距今n日以前的文件。  

希望在系统根目录下查找更改时间在5日以内的文件，可以用：  

find&nbsp;/&nbsp;-mtime&nbsp;-5&nbsp;-print  

为了在/var/adm目录下查找更改时间在3日以前的文件，可以用:  

find&nbsp;/var/adm&nbsp;-mtime&nbsp;+3&nbsp;-print  

**8．查找比某个文件新或旧的文件：**  

如果希望查找更改时间比某个文件新但比另一个文件旧的所有文件，可以使用-newer选项。  

它的一般形式为：newest\_file\_name&nbsp;!&nbsp;oldest\_file\_name，其中!是逻辑非符号。  

**实例1：查找更改时间在比log2012.log文件新的文件**  

#&nbsp;find&nbsp;-newer&nbsp;log2012.log  

.  

./log2015.log  

./log2017.log  

./log2016.log  

./test3  

**实例2：查找更改时间比文件log2012.log新但比文件log2017.log旧的文件**  

#&nbsp;find&nbsp;-newer&nbsp;log2012.log&nbsp;!&nbsp;-newer&nbsp;log2017.log  

.  

./log2015.log  

./log2017.log  

./log2016.log  

./test3  

**9、使用type选项**  

在/etc目录下查找所有的目录，可以用：  

\$ find /etc -type d -print  

在当前目录下查找除目录以外的所有类型的文件，可以用：  

\$ find . ! -type d -print  

在/etc目录下查找所有的符号链接文件，可以用  

\$ find /etc -type l -print  

**10．使用size选项：**  

可以按照文件长度来查找文件，这里所指的文件长度既可以用块(block)来计量，也可以用字节来计量。以字节计量文件长度的表达形式为N&nbsp;c；以块计量文件长度只用数字表示即可。  

在按照文件长度查找文件时，一般使用这种以字节表示的文件长度，在查看文件系统的大小，因为这时使用块来计量更容易转换。  

**实例1：在当前目录下查找文件长度大于1&nbsp;M字节的文件**  

**命令：** find&nbsp;.&nbsp;-size&nbsp;+1000000c&nbsp;-print  

**实例2：在/home/apache目录下查找文件长度恰好为100字节的文件:**  

**命令：** find&nbsp;/home/apache&nbsp;-size&nbsp;100c&nbsp;-print  

**实例3：在当前目录下查找长度超过10块的文件(一块等于512字节)**  

**命令：** find&nbsp;.&nbsp;-size&nbsp;+10&nbsp;-print  

**11．使用depth选项：**  

在使用find命令时，可能希望先匹配所有的文件，再在子目录中查找。使用depth选项就可以使find命令这样做。这样做的一个原因就是，当在使用find命令向磁带上备份文件系统时，希望首先备份所有的文件，其次再备份子目录中的文件。  

**实例1：find命令从文件系统的根目录开始，查找一个名为CON.FILE的文件。**  

**命令：** find&nbsp;/&nbsp;-name&nbsp;"CON.FILE"&nbsp;-depth&nbsp;-print  

说明：它将首先匹配所有的文件然后再进入子目录中查找  

**12．使用mount选项：**  

在当前的文件系统中查找文件(不进入其他文件系统)，可以使用find命令的mount选项。  

**实例1：从当前目录开始查找位于本文件系统中文件名以XC结尾的文件**  

**命令：** find&nbsp;.&nbsp;-name&nbsp;"\*.XC"&nbsp;-mount&nbsp;-print  

#### 一个问题  

文件明明存在，但是find找不到，为什么？  

dukang@ubuntu:\~/work/Product\$ find -name PHY\_REG\_PG\_8197Gmp\_Type5.txt  

./platform/rtl8197gh\_8812f\_ext\_release\_backup/kpatch/wireless/rtl8192cd\_v3.4.13/WlanHAL/Data/8197G/PHY\_REG\_PG\_8197Gmp\_Type5.txt  

./platform/rtl8197gh\_8812f\_ext\_release/kpatch/wireless/rtl8192cd\_v3.4.13/WlanHAL/Data/8197G/PHY\_REG\_PG\_8197Gmp\_Type5.txt  

./bsp/kernel/kpatch/wireless/rtl8192cd\_v3.4.13/WlanHAL/Data/8197G/PHY\_REG\_PG\_8197Gmp\_Type5.txt  

./bsp/kernel/rtl8197gh\_v3.4.13\_3.10/drivers/net/wireless/rtl8192cd\_sc/WlanHAL/Data/8197G/PHY\_REG\_PG\_8197Gmp\_Type5.txt  

dukang@ubuntu:\~/work/Product\$ ll /home/dukang/work/Product/bsp/kernel/rtl8197gh\_v3.4.13\_3.10/drivers/net/wireless/rtl8192cd/WlanHAL/Data/8197G/PHY\_REG\_PG\_8197Gmp\_Type5.txt //这个文件确实存在，为什么find找不到？  

-rwxrwxr-x 1 tenda tenda 2225 Dec  9 20:39 /home/dukang/work/Product/bsp/kernel/rtl8197gh\_v3.4.13\_3.10/drivers/net/wireless/rtl8192cd/WlanHAL/Data/8197G/PHY\_REG\_PG\_8197Gmp\_Type5.txt\*  

指定find目录才能找到  

dukang@ubuntu:\~/work/Product\$ find bsp/kernel/rtl8197gh\_v3.4.13\_3.10/drivers/net/wireless/rtl8192cd/WlanHAL/Data/8197G -name PHY\_REG\_PG\_8197Gmp\_Type5.txt  

bsp/kernel/rtl8197gh\_v3.4.13\_3.10/drivers/net/wireless/rtl8192cd/WlanHAL/Data/8197G/PHY\_REG\_PG\_8197Gmp\_Type5.txt  

原因找到了，因为这个目录是个软链接，  

dukang@ubuntu:\~/work/Product\$ ls bsp/kernel/rtl8197gh\_v3.4.13\_3.10/drivers/net/wireless/rtl8192cd -l  

lrwxrwxrwx 1 tenda tenda 104 Dec  8 17:14 bsp/kernel/rtl8197gh\_v3.4.13\_3.10/drivers/net/wireless/rtl8192cd -&gt; /home/dukang/work/Product/platform/rtl8197gh\_8812f\_ext\_release/kpatch/wireless/rtl8192cd\_v3.4.13  

find语法  

find [-H | -L | -P] [-EXdsx] [-f path] path ... [expression]  

find [-H | -L | -P] [-EXdsx] -f path [path ...] [expression]  

[-H | -L | -P] [-EXdsx] 这些就是 find 的可选选项。  

选项说明  

-P：不跟踪连接，默认选项  

-L：跟踪连接  

-H：不跟踪连接，除非链接是作为参数的  

-E：将 -regex 解释为扩展正则表达式，而不是基本正则表达式  

-X：允许 find 安全地配合使用 xargs，跳过名字里有界定符的文件  

-d：先列出目录内文件再列出目录本身。find 默认先列出目录本身  

-s：按照字典顺序列出文件  

问题  

今天发现一个问题： \$user是软连接文件夹  

fileList=\`find \$dataDir/\$user -name "\*.sql"\`  

之前一直没问题，今天有人反映文件不对。  

查找后发现之前\$user都是文件夹，昨天为了方便加了一个软链接进来，结果软链接内的文件查找不到  

解决方法1：  

fileList=\`find \$dataDir/\$user/ -name "\*.sql"\`  

\$user后面加个/就好了。  

解决方法2： -L查询软连接  

fileList=\`find -L \$dataDir/\$user -name "\*.sql"\`  

\$user后面加个/就好了。  

#### find详解  

find更多内容，参考：总结,查找(文件查找l文件内容查找)\find,grep详解.doc  

#### find的结果  

\$ find [path] [options] [tests] [actions]  

\$ find [path] [options] expression  //也有资料表示成这种形式  

如果path是绝对路径，那么find的结果也是绝对路径，如果path是相对路径，那么find的结果也是相对路径。  

sgk@ubuntu:/mnt/hgfs/github/daily\_use\$ find . -name \*.md //结果是相对路径  

./article/我生命中的三个故事.乔布斯.md  

./CC++/ASCII码表.md  

./CC++/C语言数据类型&amp;类型转换.md  

./CC++/C语言运算符优先级.md  

sgk@ubuntu:/mnt/hgfs/github/daily\_use\$ find -name \*.md //省略path，表示从当前目录开始查找，也是相对路径  

./article/我生命中的三个故事.乔布斯.md  

./CC++/ASCII码表.md  

./CC++/C语言数据类型&amp;类型转换.md  

./CC++/C语言运算符优先级.md  

sgk@ubuntu:/mnt/hgfs/github/daily\_use\$ find /mnt/hgfs/github/daily\_use -name \*.md //结果是绝对路径  

/mnt/hgfs/github/daily\_use/article/我生命中的三个故事.乔布斯.md  

/mnt/hgfs/github/daily\_use/CC++/ASCII码表.md  

/mnt/hgfs/github/daily\_use/CC++/C语言数据类型&amp;类型转换.md  

/mnt/hgfs/github/daily\_use/CC++/C语言运算符优先级.md  

因此，在使用-path选项时要注意，如果**path参数**是相对路径，那么**-path选项的参数**也要使用相对路径，如果path参数是绝对路径，那么-path选项的参数也要使用绝对路径。否则不起作用。  

sgk@ubuntu:/mnt/hgfs/github/daily\_use\$ find . -path ./.git -prune -o -path ./article -prune -o -name \*.md -print  

./CC++/ASCII码表.md  

./CC++/C语言数据类型&amp;类型转换.md  

./CC++/C语言运算符优先级.md  

sgk@ubuntu:/mnt/hgfs/github/daily\_use\$ find -path ./.git -prune -o -path ./article -prune -o -name \*.md -print  

./CC++/ASCII码表.md  

./CC++/C语言数据类型&amp;类型转换.md  

./CC++/C语言运算符优先级.md  

/mnt/hgfs/github/daily\_use\$ find /mnt/hgfs/github/daily\_use -path /mnt/hgfs/github/daily\_use/.git -prune -o -path /mnt/hgfs/github/daily\_use/article -prune -o -name \*.md -print  

/mnt/hgfs/github/daily\_use/CC++/ASCII码表.md  

/mnt/hgfs/github/daily\_use/CC++/C语言数据类型&amp;类型转换.md  

/mnt/hgfs/github/daily\_use/CC++/C语言运算符优先级.md  

写成\$ find /mnt/hgfs/github/daily\_use/article -path ./.git -prune -o -path ./article -prune -o -name \*.md -print、或\$ find /mnt/hgfs/github/daily\_use -path ./.git -prune -o -path ./article -prune -o -name \*.md -print是错误的。  

#### 快捷操作  

find -name file.c -exec vim {} +  

#### find之-name、-path、-prune  

**-path pattern**  

File name matches shell pattern pattern.  The metacharacters do not treat \`/' or \`.' specially; so, for example,  

find . -path "./sr\*sc"  

will print an entry for a directory called \`./src/misc' (if one exists).  To ignore a whole directory tree, use -prune rather than  

checking  every file in the tree.  For example, to skip the directory \`src/emacs' and all files and directories under it, and print  

the names of the other files found, do something like this:  

find . -path ./src/emacs -prune -o -print  

**-name pattern**  

Base  of  file name (the path with the leading directories removed) matches shell pattern pattern.  Because the leading directories are removed, the file names considered for a match with -name will never include a slash, so \`-name a/b' will never match  anything (you  probably need to use -path instead).  

**-prune** True; **if the file is a directory, do not descend into it. -prune用于忽略某个目录，不能用于忽略某个文件。**  

**因此，find -path pattern -prune -o -print起作用，但是find -name pattern -prune -o -print只在pattern表示目录名时起作用。**  

#### find之-prune  

-prune，忽略某个目录。详见：find,grep,xargs详解.docx  

find -path ./vendor -prune -o -name \*.o -type f -print -exec rm {} +  

**1.忽略某个目录，**  

如果在查找文件时希望忽略某个目录，因为你知道那个目录中没有你所要查找的文件，那么可以使用-prune选项来指出需要忽略的目录。在使用-prune选项时要当心，因为如果你同时使用了-depth选项，那么-prune选项就会被find命令忽略。如果希望在test目录下查找文件，但不希望在test/test3目录下查找，可以用：  

[root@localhost&nbsp;soft]#&nbsp;find&nbsp;test&nbsp;-path&nbsp;"test/test3"&nbsp;-prune&nbsp;-o&nbsp;-print  

**2.使用find查找文件的时候怎么避开某个文件目录：**  

**实例1：** 在test&nbsp;目录下查找不在test4子目录之内的所有文件  

[root@localhost&nbsp;soft]#&nbsp;find&nbsp;test&nbsp;-path&nbsp;"test/test4"&nbsp;-prune&nbsp;-o&nbsp;-print  

**说明：**-path&nbsp;"test"&nbsp;-prune&nbsp;-o&nbsp;-print&nbsp;是&nbsp;-path&nbsp;"test"&nbsp;-a&nbsp;-prune&nbsp;-o&nbsp;-print&nbsp;的简写表达式按顺序求值,&nbsp;-a&nbsp;和&nbsp;-o&nbsp;都是**短路求值**，与&nbsp;shell&nbsp;的&nbsp;&amp;&amp;&nbsp;和&nbsp;||&nbsp;类似如果。  

-path&nbsp;"test"&nbsp;为真，则求值&nbsp;-prune&nbsp;,&nbsp;-prune&nbsp;返回真，与逻辑表达式为真；否则不求值&nbsp;-prune，与逻辑表达式为假。如果&nbsp;-path&nbsp;"test"&nbsp;-a&nbsp;-prune&nbsp;为假，则求值&nbsp;-print&nbsp;，-print返回真，或逻辑表达式为真；否则不求值&nbsp;-print，或逻辑表达式为真。  

这个表达式组合特例可以用伪码写为:  

if&nbsp;-path&nbsp;"test"&nbsp;then  

-prune  

else  

-print  

**实例2：避开多个文件夹:**  

[root@localhost&nbsp;soft]#&nbsp;find&nbsp;test&nbsp;\(&nbsp;-path&nbsp;test/test4&nbsp;-o&nbsp;-path&nbsp;test/test3&nbsp;\)&nbsp;-prune&nbsp;-o&nbsp;-print  

**说明：** 圆括号表示表达式的组合。**\表示引用，即指示&nbsp;shell&nbsp;不对后面的字符作特殊解释，而留给&nbsp;find&nbsp;命令去解释其意义**。  

**实例3：查找某一确定文件，-name等选项加在-o&nbsp;之后**  

[root@localhost&nbsp;soft]#&nbsp;find&nbsp;test&nbsp;\(&nbsp;-path&nbsp;test/test4&nbsp;-o&nbsp;-path&nbsp;test/test3&nbsp;\)&nbsp;-prune&nbsp;-o&nbsp;-name&nbsp;"\*.log"&nbsp;-print  

加-prune导致find显示结果不正确，见：find,grep,xargs详解.docx -&gt; -print/-print0/-0  

#### find命令之-exec / -ok  

实例1：ls&nbsp;-l命令放在find命令的-exec选项中  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-exec&nbsp;ls&nbsp;-l&nbsp;{}&nbsp;+  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-exec&nbsp;ls&nbsp;-l&nbsp;{}&nbsp;\;  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;127&nbsp;10-28&nbsp;16:51&nbsp;./log2014.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;0&nbsp;10-28&nbsp;14:47&nbsp;./test4/log3-2.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;0&nbsp;10-28&nbsp;14:47&nbsp;./test4/log3-3.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;0&nbsp;10-28&nbsp;14:47&nbsp;./test4/log3-1.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;33&nbsp;10-28&nbsp;16:54&nbsp;./log2013.log  

上面的例子中，find命令匹配到了当前目录下的所有普通文件，并在-exec选项中使用ls&nbsp;-l命令将它们列出。  

帮助文档：  

-exec command ;  

Execute command; true if 0 status is returned. All following arguments to find are taken to be arguments to the command until an argument consisting of ';' is encountered. The string '{}' is replaced by the current file name being processed everywhere it occurs in the arguments to the command, not just in arguments where it is alone, as in some versions of find.  

-exec command {} +  

This variant of the -exec action runs the specified command on the selected files, but the command line is built by appending each selected file name at the end; the total number of invocations of the command will be much less than the number of matched files. The command line is built in much the same way that xargs builds its command lines. Only one instance of '{}' is allowed within the command. The command is executed in the starting directory.  

**格式：-exec command {} \**; 或者 **-exec command {} +** //参考Android11源码envsetup.sh。经测试，速度上-exec command {} +最快，-print|xargs command次之，-exec command {} \;最慢。20210822  

**对find结果对应的文件执行该参数所给出的shell命令**。**注意{}和\;之间有空格,{}内部没有空格，command命令以;为结束标志**，所以这句命令后面的分号是不可缺少的，考虑到各个系统中分号会有不同的意义，所以前面加反斜杠。**{}花括号代表前面find查找出来的文件名**。  

**-ok**：**和-exec的作用相同**，只不过**以一种更为安全的模式来执行**该参数所给出的shell命令，**在执行每一个命令之前，都会给出提示，让用户来确定是否执行**。  

**-ok和-exec用法一样。-ok是交互式，-exec是非交互式，ok执行前会先询问用户，如果用户同意，才执行命令**。  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-exec&nbsp;ls&nbsp;-l&nbsp;{}&nbsp;\;  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-ok&nbsp;ls&nbsp;-l&nbsp;{}&nbsp;\;  

#&nbsp;find&nbsp;.&nbsp;-name test.txt -exec&nbsp;rm {}&nbsp;\;  

#&nbsp;find&nbsp;.&nbsp;-name test.txt&nbsp;-ok&nbsp;rm&nbsp;{}&nbsp;\;  

需要删除文件等的时候使用ok来确认每一次操作，否则没必要使用-ok，用-exec就可以了。  

使用find时，只要把想要的操作写在一个文件里，就可以用exec来配合find查找，很方便的。在有些操作系统中只允许-exec选项执行诸如ls或ls&nbsp;-l这样的命令。大多数用户使用这一选项是为了查找旧文件并删除它们。建议在真正执行rm命令删除文件之前，最好先用ls命令看一下，确认它们是所要删除的文件。&nbsp;exec选项后面跟随着所要执行的命令或脚本，然后是一对儿{}，一个空格和一个\，最后是一个分号。为了使用exec选项，必须要同时使用print选项。如果验证一下find命令，会发现该命令只输出从当前路径起的相对路径及文件名。  

**实例2：在目录中查找更改时间在n日以前的文件并删除它们**  

**命令：** find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-mtime&nbsp;+14&nbsp;-exec&nbsp;rm&nbsp;{}&nbsp;\;  

#&nbsp;ll  

总计&nbsp;328  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-03&nbsp;06:19&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;33&nbsp;10-28&nbsp;16:54&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;127&nbsp;10-28&nbsp;16:51&nbsp;log2014.log  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;10-28&nbsp;15:18&nbsp;log\_link.log&nbsp;-&gt;&nbsp;log.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;25&nbsp;10-28&nbsp;17:02&nbsp;log.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;37&nbsp;10-28&nbsp;17:07&nbsp;log.txt  

drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;10-27&nbsp;01:58&nbsp;scf  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;10-28&nbsp;14:47&nbsp;test3  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;10-28&nbsp;14:47&nbsp;test4  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-mtime&nbsp;+14&nbsp;-exec&nbsp;rm&nbsp;{}&nbsp;\;  

#&nbsp;ll  

总计&nbsp;312  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-03&nbsp;06:19&nbsp;log2012.log  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;10-28&nbsp;15:18&nbsp;log\_link.log&nbsp;-&gt;&nbsp;log.log  

drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;10-27&nbsp;01:58&nbsp;scf  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-12&nbsp;19:32&nbsp;test3  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-12&nbsp;19:32&nbsp;test4  

**说明：** 在shell中用任何方式删除文件之前，应当先查看相应的文件，一定要小心。当使用诸如mv或rm命令时，可以使用-exec选项的安全模式。它将在对每个匹配到的文件进行操作之前提示你。  

-ok:和-exec的作用相同，只不过以一种更为安全的模式来执行该参数所给出的shell命令，在执行每一个命令之前，都会给出提示，让用户来确定是否执行。  

**实例3：在目录中查找更改时间在n日以前的文件并删除它们，在删除之前先给出提示**  

**命令：** find&nbsp;.&nbsp;-name&nbsp;"\*.log"&nbsp;-mtime&nbsp;+5&nbsp;-ok&nbsp;rm&nbsp;{}&nbsp;\;  

#&nbsp;ll  

总计&nbsp;312  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-03&nbsp;06:19&nbsp;log2012.log  

lrwxrwxrwx&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;10-28&nbsp;15:18&nbsp;log\_link.log&nbsp;-&gt;&nbsp;log.log  

drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;10-27&nbsp;01:58&nbsp;scf  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-12&nbsp;19:32&nbsp;test3  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-12&nbsp;19:32&nbsp;test4  

#&nbsp;find&nbsp;.&nbsp;-name&nbsp;"\*.log"&nbsp;-mtime&nbsp;+5&nbsp;-ok&nbsp;rm&nbsp;{}&nbsp;\;  

&lt;&nbsp;rm&nbsp;...&nbsp;./log\_link.log&nbsp;&gt;&nbsp;?&nbsp;y  

&lt;&nbsp;rm&nbsp;...&nbsp;./log2012.log&nbsp;&gt;&nbsp;?&nbsp;n  

#&nbsp;ll  

总计&nbsp;312  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-03&nbsp;06:19&nbsp;log2012.log  

drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;10-27&nbsp;01:58&nbsp;scf  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-12&nbsp;19:32&nbsp;test3  

drwxrwxrwx&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-12&nbsp;19:32&nbsp;test4  

**说明**：在上面的例子中，&nbsp;find命令在当前目录中查找所有文件名以.log结尾、更改时间在5日以上的文件，并删除它们，只不过在删除之前先给出提示。&nbsp;按y键删除文件，按n键不删除。  

**实例4：-exec中使用grep命令**  

#&nbsp;find&nbsp;/etc&nbsp;-name&nbsp;"passwd\*"&nbsp;-exec&nbsp;grep&nbsp;"root"&nbsp;{}&nbsp;\;  

root:x:0:0:root:/root:/bin/bash  

root:x:0:0:root:/root:/bin/bash  

**说明：** 任何形式的命令都可以在-exec选项中使用。&nbsp;&nbsp;在上面的例子中我们使用grep命令。find命令首先匹配所有文件名为“&nbsp;passwd\*”的文件，例如passwd、passwd.old、passwd.bak，然后执行grep命令看看在这些文件中是否存在一个root用户。  

**实例5：查找文件移动到指定目录**  

[root@localhost&nbsp;test3]#&nbsp;find&nbsp;.&nbsp;-name&nbsp;"\*.log"&nbsp;-exec&nbsp;mv&nbsp;{}&nbsp;..&nbsp;\;  

[root@localhost&nbsp;test3]#&nbsp;ll  

总计&nbsp;0[root@localhost&nbsp;test3]#&nbsp;cd&nbsp;..  

#&nbsp;ll  

总计&nbsp;316  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-03&nbsp;06:19&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-12&nbsp;22:44&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-12&nbsp;22:25&nbsp;log2014.log  

drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;10-27&nbsp;01:58&nbsp;scf  

drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-12&nbsp;22:50&nbsp;test3  

drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-12&nbsp;19:32&nbsp;test4  

**实例6：用exec选项执行cp命令**  

#&nbsp;find&nbsp;.&nbsp;-name&nbsp;"\*.log"&nbsp;-exec&nbsp;cp&nbsp;{}&nbsp;test3&nbsp;\;  

cp:&nbsp;“./test3/log2014.log”&nbsp;及&nbsp;“test3/log2014.log”&nbsp;为同一文件  

cp:&nbsp;“./test3/log2013.log”&nbsp;及&nbsp;“test3/log2013.log”&nbsp;为同一文件  

cp:&nbsp;“./test3/log2012.log”&nbsp;及&nbsp;“test3/log2012.log”&nbsp;为同一文件  

#&nbsp;cd&nbsp;test3  

[root@localhost&nbsp;test3]#&nbsp;ll  

总计&nbsp;304  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-12&nbsp;22:54&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-12&nbsp;22:54&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-12&nbsp;22:54&nbsp;log2014.log  

\$find ./.thumbnails/\* -type f -atime +7 -exec rm {} \; //用户家目录下的.thumnails目录下是一些缓存信息，删除7天以上的缓存  

##### -exec的两种写法  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-exec&nbsp;ls&nbsp;-l&nbsp;{}&nbsp;+  //Android envsetup.sh写法，推荐  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-exec&nbsp;ls&nbsp;-l&nbsp;{}&nbsp;\;  //不推荐  

#### find命令之xargs  

**xargs - build and execute command lines from standard input.**  

在使用&nbsp;find命令的-exec选项处理匹配到的文件时，&nbsp;**find命令将所有匹配到的文件一起传递给exec执行**。但有些系统对**能够传递给exec的命令长度有限制**，这样在find命令运行几分钟之后，就会出现溢出错误。错误信息通常是“参数列太长”或“参数列溢出”。这就是xargs命令的用处所在，特别是与find命令一起使用。  

**find命令把匹配到的文件传递给xargs命令，而xargs命令每次只获取一部分文件而不是全部**，不像-exec选项那样。这样它可以先处理最先获取的一部分文件，然后是下一批，并如此继续下去。  

在有些系统中，使用-exec选项会为处理每一个匹配到的文件而发起一个相应的进程，并非将匹配到的文件全部作为参数一次执行；这样在有些情况下就会出现进程过多，系统性能下降的问题，因而效率不高；&nbsp;而使用xargs命令则只有一个进程。另外，在使用xargs命令时，究竟是一次获取所有的参数，还是分批取得参数，以及每一次获取参数的数目都会根据该命令的选项及系统内核中相应的可调参数来确定。  

**实例1：&nbsp;查找系统中的每一个普通文件，然后使用xargs命令来测试它们分别属于哪类文件**  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-print&nbsp;|&nbsp;xargs&nbsp;file  

./log2014.log:&nbsp;empty  

./log2013.log:&nbsp;empty  

./log2012.log:&nbsp;ASCII&nbsp;text  

**实例2：在整个系统中查找内存信息转储文件(core&nbsp;dump)&nbsp;，然后把结果保存到/tmp/core.log&nbsp;文件中**  

#&nbsp;find&nbsp;/&nbsp;-name&nbsp;"core"&nbsp;-print&nbsp;|&nbsp;xargs&nbsp;echo&nbsp;""&nbsp;&gt;/tmp/core.log  

#&nbsp;cd&nbsp;/tmp  

[root@localhost&nbsp;tmp]#&nbsp;ll  

总计&nbsp;16  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1524&nbsp;11-12&nbsp;22:29&nbsp;core.log  

drwx------&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;11-12&nbsp;22:24&nbsp;ssh-TzcZDx1766  

drwx------&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;11-12&nbsp;22:28&nbsp;ssh-ykiRPk1815  

drwx------&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;11-03&nbsp;07:11&nbsp;vmware-root  

**实例3:在当前目录下查找所有用户具有读、写和执行权限的文件，并收回相应的写权限**  

#&nbsp;find&nbsp;.&nbsp;-perm&nbsp;-7&nbsp;-print&nbsp;|&nbsp;xargs&nbsp;chmod&nbsp;o-w  

#&nbsp;ll  

总计&nbsp;312  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-03&nbsp;06:19&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-12&nbsp;22:25&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-12&nbsp;22:25&nbsp;log2014.log  

drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;10-27&nbsp;01:58&nbsp;scf  

drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-12&nbsp;19:32&nbsp;test3  

drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-12&nbsp;19:32&nbsp;test4  

**说明：** 执行命令后，文件夹scf、test3和test4的权限都发生改变  

**实例4：用grep命令在所有的普通文件中搜索hostname这个词**  

#&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-print&nbsp;|&nbsp;xargs&nbsp;grep&nbsp;"hostname"  

./log2013.log:hostnamebaidu=baidu.com  

./log2013.log:hostnamesina=sina.com  

./log2013.log:hostnames=true  

**实例5：用grep命令在当前目录下的所有普通文件中搜索hostnames这个词**  

[root@peida&nbsp;test]#&nbsp;find&nbsp;.&nbsp;-name&nbsp;\*&nbsp;-type&nbsp;f&nbsp;-print&nbsp;|&nbsp;xargs&nbsp;grep&nbsp;"hostnames"  

./log2013.log:hostnamesina=sina.com  

./log2013.log:hostnames=true  

**说明：** 注意，在上面的例子中，&nbsp;\用来取消find命令中的\*在shell中的特殊含义。  

**实例6：使用xargs执行mv**  

**命令：** find&nbsp;.&nbsp;-name&nbsp;"\*.log"&nbsp;|&nbsp;xargs&nbsp;-i&nbsp;mv&nbsp;{}&nbsp;test4  

#&nbsp;find&nbsp;.&nbsp;-name&nbsp;"\*.log"&nbsp;|&nbsp;xargs&nbsp;-i&nbsp;mv&nbsp;{}&nbsp;test4  

#&nbsp;ll  

总计&nbsp;12drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;4096&nbsp;10-27&nbsp;01:58&nbsp;scf  

drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;11-13&nbsp;05:50&nbsp;test3  

drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;4096&nbsp;11-13&nbsp;05:50&nbsp;test4  

#&nbsp;cd&nbsp;test4/  

[root@localhost&nbsp;test4]#&nbsp;ll  

总计&nbsp;304  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-12&nbsp;22:54&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-12&nbsp;22:54&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-12&nbsp;22:54&nbsp;log2014.log  

**实例7：find后执行xargs提示xargs:&nbsp;argument&nbsp;line&nbsp;too&nbsp;long解决方法：**  

[root@pd&nbsp;test4]#&nbsp;&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-atime&nbsp;+0&nbsp;-print0&nbsp;|&nbsp;xargs&nbsp;-0&nbsp;-l1&nbsp;-t&nbsp;rm&nbsp;-f  

**说明：**-l1是一次处理一个；-t是处理之前打印出命令  

**实例8：使用-i参数默认的前面输出用{}代替，-i参数可以指定其他代替字符，如例子中的[]**  

[root@localhost&nbsp;test4]#&nbsp;find&nbsp;.&nbsp;-name&nbsp;"file"&nbsp;|&nbsp;xargs&nbsp;-I&nbsp;[]&nbsp;cp&nbsp;[]&nbsp;..  

[root@localhost&nbsp;test4]#&nbsp;ll  

总计&nbsp;304  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-12&nbsp;22:54&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-12&nbsp;22:54&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-12&nbsp;22:54&nbsp;log2014.log  

[root@localhost&nbsp;test4]#&nbsp;cd&nbsp;..  

#&nbsp;ll  

总计&nbsp;316  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-13&nbsp;06:03&nbsp;log2014.log  

drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;10-27&nbsp;01:58&nbsp;scf  

drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-13&nbsp;05:50&nbsp;test3  

drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-13&nbsp;05:50&nbsp;test4  

**说明：** 使用-i参数默认的前面输出用{}代替，-I参数可以指定其他代替字符，如例子中的[]  

**实例9：xargs的-p参数的使用**  

[root@localhost&nbsp;test3]#&nbsp;&nbsp;find&nbsp;.&nbsp;-name&nbsp;"\*.log"&nbsp;|&nbsp;xargs&nbsp;-p&nbsp;-i&nbsp;mv&nbsp;{}&nbsp;..  

mv&nbsp;./log2015.log&nbsp;..&nbsp;?...y  

[root@localhost&nbsp;test3]#&nbsp;ll  

总计&nbsp;0[root@localhost&nbsp;test3]#&nbsp;cd&nbsp;..  

#&nbsp;ll  

总计&nbsp;316  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-13&nbsp;06:03&nbsp;log2014.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-13&nbsp;06:06&nbsp;log2015.log  

drwxr-xr-x&nbsp;6&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;10-27&nbsp;01:58&nbsp;scf  

drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-13&nbsp;06:08&nbsp;test3  

drwxrwxr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-13&nbsp;05:50&nbsp;test4  

**说明：**-p参数会提示让你确认是否执行后面的命令,y执行，n不执行。  

xargs是**给命令传递参数的一个过滤器**，也是**组合多个命令**的一个工具。它把一个数据流分割为一些足够小的块，以方便过滤器和命令进行处理。通常情况下，**xargs从管道或者stdin中读取数据**，但是它**也能够从文件的输出中读取数据**。xargs的默认命令是echo，这意味着通过管道传递给xargs的输入将会包含换行和空白，不过**通过xargs的处理，换行和空白将被空格取代**。  

**xargs**&nbsp;是一个强有力的命令，它**能够捕获一个命令的输出，然后传递给另外一个命令，** 下面是一些如何有效使用xargs&nbsp;的实用例子。  

**参考xargs命令。**  

\$ find /etc -name "\*" | xargs grep "hello abcserver"  

\$ find . -path './kernel' -prune -o -name '.git' -type d | xargs rm –rfv  

\$ find . -path './kernel' -prune -o -name '.gitignore' -type f | xargs rm -rfv  

**xargs**  

[http://zh.wikipedia.org/wiki/Xargs](http://zh.wikipedia.org/wiki/Xargs)  

**xargs**是一条[Unix](http://zh.wikipedia.org/wiki/Unix)和[类Unix](http://zh.wikipedia.org/wiki/%E7%B1%BBUnix)[操作系统](http://zh.wikipedia.org/wiki/%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F)的常用命令。它的作用是将参数列表转换成小块分段传递给其他命令，以避免参数列表过长的问题。  

例如，下面的命令：  

**rm \`find /** path -type f**\`**  

如果path目录下文件过多就会因为“参数列表过长”而报错无法执行。但改用xargs以后，问题即获解决。  

**find /** path -type f -print0 **| xargs** -0 **rm**  

本例中xargs将[find](http://zh.wikipedia.org/w/index.php?title=Find&amp;action=edit&amp;redlink=1)产生的长串文件列表拆散成多个子串，然后对每个子串调用[rm](http://zh.wikipedia.org/w/index.php?title=Rm&amp;action=edit&amp;redlink=1)。-**print0表示输出以null分隔(-print使用换行)；-0表示输入以null分隔。这样要比如下使用find命令效率高的多**。  

**find /** path -type f -exec **rm** '{}' \;  

上面这条命令会对每个文件调用"rm"命令。当然使用新版的"find"也可以得到和"xargs"命令同样的效果：  

**find /** path -type f -exec **rm** '{}' +  

xargs的作用一般等同于大多数[Unix shell](http://zh.wikipedia.org/wiki/Unix_shell)中的[反引号](http://zh.wikipedia.org/wiki/%E5%8F%8D%E5%BC%95%E5%8F%B7)，但更加灵活易用，并可以正确处理输入中有空格等特殊字符的情况。对于经常产生大量输出的命令如[find](http://zh.wikipedia.org/w/index.php?title=Find&amp;action=edit&amp;redlink=1)、[locate](http://zh.wikipedia.org/w/index.php?title=Locate&amp;action=edit&amp;redlink=1)和[grep](http://zh.wikipedia.org/wiki/Grep)来说非常有用。  

**示例**  

**find** . -name "\*.foo" **| xargs grep** bar  

该命令大体等价于  

**grep** bar **\`find** . -name "\*.foo"**\`**  

**find** . -name "\*.foo" -print0 **| xargs** -0 **grep** bar  

使用了GNU特殊规定的空字符。  

**find** . -name "\*.foo" -print0 **| xargs** -0 -t -r **vi**  

与上面的基本相同但启动[vi](http://zh.wikipedia.org/wiki/Vi)进行编辑。-t参数会提前打印错误信息。-r参数是一个GNU扩展，表明在无输入情况下则不构造命令执行。  

**find** . -name "\*.foo" -print0 **| xargs** -0 -i **mv {} /** tmp**/** trash  

使用-i参数将{}中内容替换为列表中的内容。  

#### 比较xargs、-exec / -ok  

\$&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-exec&nbsp;ls&nbsp;-l&nbsp;{}&nbsp;+  

\$&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;-exec&nbsp;ls&nbsp;-l&nbsp;{}&nbsp;\;  

\$&nbsp;find&nbsp;.&nbsp;-type&nbsp;f&nbsp;| xargs&nbsp;ls&nbsp;-l  

结论：-exec / -ok是比xargs更现代的写法，是find的选项。  

\$ ls visio使用.md | xargs cat  

\$ ls visio使用.md -exec cat  //报错ls: unknown option -- e  

结论：-exec / -ok只能用在find后面，xargs可以用在任何命令的后面。  

**\$ find /storage/sdcard/ -name cable.jpg -exec cp {} /tmp/cable2.jpg \;**  

这条命令能用xargs替代吗？  

答：**cmd src dest这种需要写两个参数的命令，不能用xargs替代。**  

#### 逻辑运算符:-a/-o/-not  

-a：and逻辑与  

-o：or逻辑或  

-not：not逻辑非  

1) -a:and逻辑与  

-a逻辑与运算，也就是-a的两个条件都成立，find搜索的结果才成立。  

[root@localhost \~]# find.-size +2k -a -type f   //在当前目录下搜索大于2KB，并且文件类型是普通文件的文件  

[root@localhost \~]# find.-mtime -3 -a -perm 644 //在当前目录下搜索3天以内修改过，并且权限是644的文件  

2) -o:or逻辑或  

-o逻辑或运算，也就是-o的两个条件只要其中一个成立，find命令就可以找到结果。  

[root@localhost \~]#find.-name cangls -o -name bols //在当前目录下搜索文件名要么是cangls的文件，要么是bols的文件  

./cangls  

./bols  

3) -not:not逻辑非  

-not逻辑非，也就是取反的意思。  

[root@localhost \~]# find.-not -name cangls //在当前目录下搜索文件名不是cangls的文件  

#### find -ls  

\$ find -name \*.xml -ls  

3659174697780230  8 -rwx------  1 dukang  Unknown+Group  6887 9月 5 2014  ./shell\_from\_android.xml  

#### 基于时间查找:mtime/mmin/ctime/cmin/atime/amin  

\$ find -type f mmin -5，查找最近5分钟内修改的文件  

解释：  

- -mtime [+-]N: 按照文件内容修改时间搜索(modify time)，修改动作可以使echo重定向、vi等等。  
- -ctime [+-]N: 按照文件状态修改时间搜索(change time，如权限、所有者修改)。当文件元数据发生改变时，ctime会被更新。变更动作可以使chmod、chgrp、mv等等。  
- -atime [+-]N: 按照文件访问时间搜索(access time)。当文件被读取时，atime会被更新。或使用**touch**更改为当前时间。  

atime、ctime、mtime以天为单位，amin、cmin、mmin以分钟为单位。  

说法1：  

-mtime n：Files data was last modified n\*24 hours ago. 字面上的理解是最后一次修改发生在n个24小时以前的文件，但实际上，  

find ./ -mtime 0：返回最近24小时内修改过的文件。  

find ./ -mtime 1：返回的是前48\~24小时修改过的文件。而不是48小时以内修改过的文件。  

那怎么返回10天内修改过的文件？find支持表达式关系运算，可以把最近几天的数据一天天的加起来：  

find ./ -mtime 0 -o -mtime 1 -o -mtime 2 ……虽然比较土，但也算是个方法了。  

There are also several tests that can&nbsp;**match files using time comparisons**:  

- *-amin*,&nbsp;*-anewer*,&nbsp;*-atime*: tests the last access time of the file against a relative time or another file  
- *-cmin*,&nbsp;*-cnewer*,&nbsp;*-ctime*: tests the created time of the file against a relative time or another file --create?change?  
- *-mmin*,&nbsp;*-mnewer*,&nbsp;*-mtime*: tests the modified time of the file against a relative time or another file  
- *-newer*: tests if the file is newer than another file  

Here’s an example&nbsp;*find*&nbsp;command that uses –*ctime*&nbsp;to find all JAR files created in the past year in a directory named&nbsp;*lib*:  

find lib -name "\*.jar" -ctime -365Copy  

Or we can find all files in the current directory that are newer than a file named&nbsp;*testfile*:  

find . -newer testfile  

理解：-mtime 0，比第0天更新的，也就是比今天更新的，从数字的角度来说就是当前时间点往前24小时之内算今天，因此-mtime 0表示当天=当前时间之前的0-24小时内修改的文件，同理-mtime -1指一天以前=当前时间的24小时以前到当前时间的48小时之间修改的文件。  

说法2：https://c.biancheng.net/view/779.html  

-atime [+-] / -ctime [+-] / -mtime [+-]，这三个时间的区别我们在stat命令中已经解释过了，这里用mtime数据修改时间来举例，重点说说"[+-]"时间的含义。  

- -5：代表@内修改的文件。  
- 5：代表前5\~6天那一天修改的文件。  
- +5：代表6天前修改的文件。  

![](images/e047c4017dca676e52e9d60484486f6e38d8bda5e15771ed5a1f80204b0df70c.jpg)  

我们画一个时间轴，来解释一下，如图 1 所示。  

                   图 find时间轴  
每次笔者讲到这里，"-5"代表 5 天内修改的文件，而"+5"总有人说代表 5 天修改的文件。要是笔者能知道 5 天系统中能建立什么文件，早就去买彩票了，那是未卜先知啊！所以"-5"指的是 5 天内修改的文件，"5"指的是前 5\~6 天那一天修改的文件，"+5"指的是 6 天前修改的文件。我们来试试：  

[root@localhost \~]#find.-mtime -5  

#查找5天内修改的文件  

说法1、说法2是一致的，从不同角度描述。  

#### find显示绝对路径  

find命令的结果默认显示文件的相对路径，如何显示为绝对路径？  

如果要将find到的文件复制到另外一个目录，使用绝对路径就很有用。  

当使用find命令时，如果给定的路径是相对路径（比如当前目录的点号），那么find会显示相对路径；如果是绝对路径，就会显示绝对路径。例如，用户使用find \$(pwd) -name filename，这样就能得到绝对路径，因为pwd返回的是当前目录的绝对路径。所以，关键点在于给find命令传递绝对路径作为起始目录。  

方法一，让find从绝对路径开始搜索，这样输出的结果自然就是绝对路径，  

find \$(pwd) -name filename  

方法二，结合其他命令如realpath或readlink来转换相对路径为绝对路径，使用find . -name，然后通过realpath或readlink -f来转换每个结果，  

find . -name filename -exec realpath {} +  

find . -name filename -exec readlink -f {} +  

#### find与rsync结合  

\$ find -type f mmin -2  

见：ssh教程(包括scp,rsync,sftp).docx  

### grep,搜索文件中匹配符  

#### grep用法基础  

#&nbsp;grep&nbsp;'linux'&nbsp;test.txt     /  grep&nbsp;-n&nbsp;'linux'&nbsp;test.txt //显示对应的行号  

#&nbsp;cat test.txt | grep 'linux'  /  cat test.txt | grep -n 'linux'  

#&nbsp;grep cams test.txt 在test.txt文件中查找cams字符串  

#&nbsp;grep cams /root/cams  //报错，搜索目录需要加上-r/-R选项  

grep: /root/cams: Is a directory  

#&nbsp;grep -r cams /root/cams 在/root/cams目录及其子目录下的所有文件中，查找cams字符串  

\$ grep  visio visio使用.md vi使用.md  

grep pattern filenames，filenames表示可以是多个文件。这也是使用-r搜索目录下多个文件能正常工作的原因。  

使用正则表达式  

ls|grep -E "mos|mqtt"  

grep '\&lt;[0-9][0-9][0-9]\&gt;' a.txt  //写的这么麻烦，不如用-P  

grep -E '\&lt;[0-9]+\&gt;' a.txt，-E选项才能支持+元字符  

ls|grep -P "mos.+\d"  //perl正则表达式，**推荐**  

**grep: General Regular Expression Parser** -- 由名字可知,**grep后面的参数是当做正则表达式来处理的,例 ls -l | grep ^d**。  

也有说法是globally search a regular expression and print  

**查找以.o结尾的文件，正确的写法是grep "\.o\&gt;"或grep "\.o\$"，** grep "\.o"也是错误的，其结果是只要名字中有字母.o就可以，不一定.o是出现在文件名末尾作为后缀。--那么.o和o没有区别了？  

\$ grep "被查找的字符串" 文件名，从文件内容查找**匹配**指定字符串的行  

\$ grep -e “正则表达式” 文件名，从文件内容查找与**正则表达式**匹配的行  

\$ grep -E，支持扩展正则  

\$ grep -P，支持perl正则。Perl正则更加强大和灵活。  

\$ grep -i "被查找的字符串" 文件名，查找时不区分大小写  

\$ grep -v "被查找的字符串" 文件名，从文件内容查找**不匹配**指定字符串的行  

\$ grep -w pattern files ：只匹配**整个单词**，而不是字符串的一**部分**(如匹配’magic’，而不是’magical’)  

\$ grep -o pattern files ：只显示匹配的文字  

\$ grep -r cams /root/cams 在“/root/cams”目录及其子目录下的所有文件中，查找cams字符串；  

\$ grep -c "被查找的字符串" 文件名，查找匹配的行数  

\$ cat radio.20141016.111853.log | **grep -v '^\$'** &gt; radio.new.log //-v选项的应用。删除文件中的空行。  
\$ find . -type f -name "\*.txt" | xargs grep "phpzixue.cn" //从当前目录开始查找所有扩展名为.txt的文本文件，并找出包含"phpzixue.cn"的行  

\$ find -name "httpd.conf"-ls //系统查找到httpd.conf文件后即时在屏幕上显示httpd.conf文件信息  

\$ grep "thermcontact" \*/\*.in //在当前目录里的第一级文件夹中寻找包含指定字符串的.in文件  

grep -r -w ‘mDensity =’ . //在当前目录下，查找内容中包含mDensity =并且只匹配mDensity =的文件，例如kmDensity =、aaamDensity =就不满足，而如果不加w选项，那么这两个是满足条件的。  

grep -rw ‘mDensity =’ . //可以把两个参数写在一起，例如:”ls -a -l” = “ls -al”。  

至于‘mDensity =’的外面是否需要加单引号，一般，如果字符串不包含空格，可以不要单引号，如果有空格，那就必须要  

单引号。  

**-e和-E的区别**  

\$ echo "hello" | grep -o -e 'h'  

h  

\$ echo "hello" | grep -o -e 'l'  

l  

l  

\$ echo "hello" | grep -o -e 'h' -e 'l'  

h  

l  

l  

\$ echo "hello" | grep -o -e 'h|l'     //没有输出  

\$ echo "hello" | grep -o -E 'h|l'  

h  

l  

l  

小结：  

1.grep -e只能传递一个检索内容，grep -e pattern1 -e pattern2  

2.grep -E可以传递多个内容，grep -E 'pattern1|pattern2'，使用 | 来分割多个pattern，以此实现OR操作  

3.-e严格来说是用于指示您要匹配的模式的标志，-E控制是否需要转义某些特殊字符。  

Basic vs Extended Regular Expressions  

In basic regular expressions the meta-characters ?, +, {, |, (, and ) lose their special meaning; instead use the backslashed versions \?, \+, \{, \|, \(, and \).  

grep理解正则表达式语法的三种不同版本：“基本”，“扩展”和“perl”。在GNU grep中，基本语法和扩展语法之间的可用功能没有区别。在其他实现中，基本正则表达式的功能较弱。  

**-o，只显示匹配的文字**  

\$ ls | grep android              //①  

*android2.3.6\_r1\_google\_donnot\_repo*  

*android2.3\_marvell\_reserved*  

*android4.4.3.2.1\_norepo*  

*android-6.0.1\_r72*  

*marvell-android-4.4-pxa1908-dev*  

\$ ls | grep -o android            //②  

*android*  

*android*  

*android*  

*android*  

*android*  

如果一行很长，只对匹配的文字感兴趣，和-P一起使用很方便，例  

\$ ls | grep -o -P "android-\*\d.\*?\d" //③只对android版本号感兴趣--①显示内容太多，②显示内容太少，③才是正好需要的  

*android2.3*  

*android2.3*  

*android4.4*  

*android-6.0*  

*android-4.4*  

#### grep语法  

**格式：grep [options] pattern filenames** // grep命令用于查找指定的**模式匹配**  

Search for PATTERN **in each FILE** or standard input. PATTERN is, by default, **a basic regular expression (BRE)**.  

grep这个应用程序最早由肯·汤普逊写成。grep原先是ed下的一个应用程序，名称来自于g/re/p(globally search a regular expression and print，以正则表达式进行全局查找以及打印)。在ed下，输入g/re/p这个命令后，会将所有符合先定义样式的字符串，以行为单位打印出来。  

Grep, which stands for "global regular expression print," is a powerful tool for **matching a regular expression** against text in a file, multiple files, or a stream of input. It **searches for the PATTERN of text that you specify on the command line**, and outputs the results for you.  

常用选项：  

-c 输出匹配行的数目，而不是输出匹配的行  

-d&lt;进行动作&gt; 当指定要查找的是目录而非文件时，必须使用这项参数，否则grep命令将回报信息并停止动作。参考-R/-r。  

-e&lt;范本样式&gt; 指定字符串作为查找文件内容的范本样式  

-E使用扩展正则表达式  

-i 忽略字符大小写的差别。  

-n 在显示符合范本样式的那一列之前，标示出该列的编号。  

-q 不显示任何信息。  

-R/-r 此参数的效果和指定“-d recurse”参数相同。  

-s 不显示错误信息。  

-v 对匹配模式取反，即搜索不匹配的行，而不是匹配的行。过滤掉  

-w 只显示全字符合的列。  

-x 只显示全列符合的列。  

-y 此参数效果跟“-i”相同。  

-o 只输出文件中匹配到的部分。  

-l 只列出包含匹配行的文件名，而不输出真正的匹配行  

-L 列出文件内容不符合指定的范本样式的文件名称。  

-H, --with-filename       输出的同时打印文件名  

-h, --no-filename         输出时不显示文件名前缀  

-a, --text                等价于 --binary-files=text  

文件控制：  

-B, --before-context=数值  打印前面 &lt;数值&gt; 行上下文  

-A, --after-context=数值  打印后面 &lt;数值&gt; 行上下文  

-C, --context=数值        打印前后 &lt;数值&gt; 行上下文  

-数值                     等价于 --context=数值  

--group-separator=分隔符  在带有上下文的匹配块之间打印 &lt;分隔符&gt;  

--no-group-separator  不要在带有上下文的匹配块之间打印分隔符  

--color[=何时],  

--colour[=何时]       使用标记高亮匹配的字符串；&lt;何时&gt; 可以是 "always"、"never" 或 "auto"  

grep可单独使用，也可以配合其他命令、与管道符’|’一起使用，**过滤**。  

例如：\$ ls | grep ‘Android’ //过滤，只显示包含Android字符的结果，单引号也可以不要，\$ ls | grep Android，\$ ls | grep ‘Android’都可以，但是，如果要过滤的**字符串包含空格，那么必须用单引号括起来，** 例：\$ ls | grep ‘du kang’  

grep的工作方式是这样的，它在一个或多个文件中搜索字符串模板。如果模板**包括空格，则必须被引用**。**模板(pattern)后的所有字符串被看作文件名**。搜索的结果被送到标准输出，不影响原文件内容。  

grep可用于shell脚本，因为grep通过返回一个状态值来说明搜索的状态，如果模板搜索成功，则返回0，如果搜索不成功，则返回1，如果搜索的文件不存在，则返回2。我们利用这些返回值就可进行一些自动化的文本处理工作。  

Unix的grep家族包括grep、egrep和fgrep。egrep和fgrep的命令只跟grep有很小不同。egrep是grep的扩展，支持更多的**正则表达式元字符**， fgrep就是fixed grep或fast grep，它们把所有的字母都看作单词，也就是说，正则表达式中的元字符表示回其自身的字面意义，不再特殊。Linux使用GNU版本的grep。它功能更强，可以通过-G、-E、-F命令行选项来使用egrep和fgrep的功能。  

grep可用于shell脚本，因为grep通过返回一个状态值来说明搜索的状态，如果模板搜索成功，则返回0，如果搜索不成功，则返回1，如果搜索的文件不存在，则返回2。我们利用这些返回值就可进行一些自动化的文本处理工作。  

#### grep正则  

(1)ls -l | grep '^a'  //通过管道过滤ls -l输出的内容，只显示以a开头的行。  

(2)grep 'test' d\*   //显示所有以d开头的文件中包含test的行。  

(3)grep 'test' aa bb cc  //显示在aa，bb，cc文件中匹配test的行。  

(4)grep magic /usr/src　　#显示/usr/src目录下的**文件(不含子目录)** 包含magic的行  

(5)grep -r magic /usr/src　　#显示/usr/src目录下的**文件(包含子目录)** 包含magic  

(6)grep -w pattern files ：只匹配**整个单词**，而不是字符串的一**部分**(如匹配’magic’，而不是’magical’)，  

(7)grep '[a-z]\{5\}' aa  //显示所有包含每个字符串至少有5个连续小写字符的字符串的行。  

(8)grep 'w\(es\)t.\*\1' aa  //如果west被匹配，则es就被存储到内存中，并标记为1，然后搜索任意个字符(.\*)，这些字符后面紧跟着另外一个es(\1)，找到就显示该行。如果用egrep或grep -E，就不用"\"号进行转义，直接写成'w(es)t.\*\1'就可以了。  

#### \*grep、grep -G、grep -E、grep -P、grep -F  

grep 有多种正则表达式模式，主要通过 -G、-E、-P 切换。它们的核心区别在于 **支持的正则语法不同**。  

**1.&nbsp;grep(默认) =&nbsp;grep -G**  

模式：**基本正则表达式(BRE, Basic Regular Expressions)**  

特点：  

- 元字符如&nbsp;( ) { } + ? |&nbsp;需要加反斜杠&nbsp;\&nbsp;才有特殊含义  

- 默认行为，最兼容 POSIX  

示例：  

*1# 匹配 "col" 或 "cool"*  

*2*grep 'coo\{0,1\}l' file        *# \{0,1\} 表示 0 或 1 次*  

*3*grep 'col\|cool' file          *# \| 表示“或”*  

不能直接写 +、?、| 等(会被当作普通字符)  

**2.&nbsp;grep -G(显式指定默认模式)**  

等同于&nbsp;grep，只是显式声明使用 BRE。  

一般不需要写，除非为了代码清晰。  

**3.&nbsp;grep -E(推荐常用)**  

模式：**扩展正则表达式(ERE, Extended Regular Expressions)**  

特点：  

- ( ) { } + ? |&nbsp;**无需转义**，直接具有特殊含义  

- 功能比 BRE 强，且被广泛支持(POSIX 标准)  

示例：  

*# 匹配 "col" 或 "cool"*  

grep -E 'coo?l' file           *# ? 表示 0 或 1 次*  

grep - E 'col|cool' file         *# | 表示“或”*  

grep -E 'a{2,}' file           *# {2,} 表示至少 2 次*  

日常推荐用 grep -E(或别名 egrep)  

**4.&nbsp;grep -P(功能最强，但非 POSIX)**  

模式：**Perl 兼容正则表达式(PCRE, Perl Compatible Regular Expressions)**  

特点：  

- 支持&nbsp;\d、\w、\s、零宽断言、非贪婪匹配等高级特性  

- 仅GNU grep支持(Linux 可用，macOS 默认不支持)  

示例：  

grep -P '\d+' file             *# 匹配数字(等价 [0-9]+)*  

grep -P 'foo(?=bar)' file      *# 匹配后面是 "bar" 的 "foo"(零宽先行断言)*  

grep -P 'a.\*?b' file           *# 非贪婪匹配(最短匹配 a...b)*  

跨平台脚本慎用 -P  

**对比总结表**  



| 选项 | 正则类型 | 元字符是否需转义 | 高级特性 | 可移植性 |  
| --- | --- | --- | --- | --- |  
| grep | BRE | 需要(如 \+, \|) |  | 最好 |  
| grep -G | BRE | 同上 |  |  |  
| grep -E | ERE | 不需要，直接用 |  | 基础扩展 |  
| grep -P | PCRE | 不需要 | 强大(\d, 断言等) | Linux专属 |  



**实用建议**  

- 日常使用&nbsp;→ 优先用&nbsp;grep -E(简洁强大)  
- 写可移植脚本&nbsp;→ 避免&nbsp;-P，用&nbsp;-E&nbsp;或标准&nbsp;grep  
- 需要&nbsp;\d&nbsp;或断言&nbsp;→ 用&nbsp;grep -P(确认环境支持)  

例子速查：  

*# 匹配 IP 地址片段*  

grep -E '[0-9]{1,3}\.[0-9]{1,3}' file    *# -E 写法*  

grep -P '\d{1,3}\.\d{1,3}' file         *# -P 写法(更简洁)*  

**5.&nbsp;grep -F**  
作用：**将模式视为纯文本(字面量)**，不解析任何正则表达式，速度更快。  

示例：  

fgrep 'a+b\*c?' file             *# 查找字面字符串 "a+b\*c?"，不是正则！*  

fgrep -f patterns.txt data.txt     *# 从文件读取多个固定字符串匹配*  

适用场景：搜索含特殊字符(如 \$, ., \*, ?)的字符串，避免转义。  

##### \*总结  

grep、grep -E 和 grep -P 分别基于 **BRE(基本正则)**、**ERE(扩展正则)** 和 **PCRE(Perl 兼容正则)**，它们支持的**元字符(metacharacters)及其是否需要转义**有显著区别。以下是清晰对比：  

**一、grep** (默认 = BRE：Basic Regular Expressions)  

在 BRE 中，**只有以下字符是元字符**，其余如 + ? | ( ) { } 被视为普通字符，**若要启用其特殊含义，必须加反斜杠 \ 转义**。  



| 元字符 | 含义 | 示例 |  
| --- | --- | --- |  
| . | 任意单个字符 | a.c → 匹配 "abc", "a2c" |  
| * | 前一项重复0次或多次 | ab*c → 匹配 "ac", "abc", "abbc" |  
| ^ | 行首 | ^start |  
| $ | 行尾 | end$ |  
| [ ] | 字符集合 | [0-9], [aeiou] |  
| \{n,m\} | 重复次数(需转义) | a\{2,4\} → "aa", "aaa", "aaaa" |  
| \{n\} | 精确重复 n 次 | go\{2\}d → "good" |  
| \| | 或(需转义) | cat\\|dog |  
| () | 分组(需转义) | \(ab\) |  



在 BRE 中：  

- + ? | ( ) { }&nbsp;**不是元字符**，除非写成&nbsp;\+ \? \| \$ \$ \{ \}。  

问题：在linux命令中?\*是通配符(由shell解释、不由命令解释)，不是正则表达式元字符，在grep命令中?\*算元字符、由grep命令解释？  

**二、grep -E** (ERE：Extended Regular Expressions)  

在 ERE 中，**更多字符默认就是元字符，无需转义**。若要匹配字面意义，反而要转义。  



| 元字符 | 含义 | 示例 |  
| --- | --- | --- |  
| . * ^ $ [ ] | 同 BRE | a.c, ^hello |  
| + | 前一项1次或多次 | ab+c → "abc", "abbc"(不匹配 "ac") |  
| ? | 前一项0或1次 | colou?r → "color", "colour" |  
| \| | 或 | 'col\|cool' → "col", "cool" |  
| ( ) | 分组 | (abc)+ → "abc", "abcabc" |  
| {n,m} | 重复次数 | a{2,4} → "aa", "aaa", "aaaa" |  



在 ERE 中：  

- + ? | ( ) { }&nbsp;**默认是元字符**  
- 若想匹配字面&nbsp;+，需写&nbsp;\+  

**三、grep -P** (PCRE：Perl Compatible Regular Expressions)  

PCRE 功能最强大，支持 BRE/ERE 所有特性 + **高级语法**。  

**支持所有 ERE 元字符(无需转义)：**  

- . \* ^ \$ [ ] + ? | ( ) { }  

**额外支持的元字符 / 转义序列：**  



| 元字符 | 含义 | 示例 |  
| --- | --- | --- |  
| \d | 数字 [0-9] | \d{3} → 三位数 |  
| \D | 非数字 | \D+ |  
| \w | 单词字符 [a-zA-Z0-9_] | \w+ |  
| \W | 非单词字符 |  |  
| \s | 空白字符(空格、制表符等) | \s+ |  
| \S | 非空白字符 |  |  
| \b | 单词边界 | \broot\b |  
| \B | 非单词边界 |  |  
| (?=...) | 零宽正向先行断言 | foo(?=bar) → 匹配后跟 "bar" 的 "foo" |  
| (?&lt;=...) | 零宽正向后发断言 | (?&lt;=foo)bar → 匹配前有 "foo" 的 "bar" |  
| .*? | 非贪婪匹配 | a.*?b → 最短匹配 a...b |  



注意：  

- -P&nbsp;**仅 GNU grep 支持**(Linux 默认可用，macOS/BSD 不支持)  
- PCRE 中&nbsp;\&nbsp;有更多特殊含义(如&nbsp;\d)，而字面反斜杠需写&nbsp;\\  

**快速对比表**  



| 特性 / 元字符 | grep (BRE) | grep -E (ERE) | grep -P (PCRE) |  
| --- | --- | --- | --- |  
| + | 普通字符 | 元字符 | 元字符 |  
| ? | 普通字符 | 元字符 | 元字符 |  
| \| | 普通字符 | 普通字符 | 元字符 |  
| ( ) | 普通字符 | 元字符 | 元字符 |  
| { } | 普通字符 | 元字符 | 元字符 |  
| \d, \w, \s | ❌ 不支持 | ❌ 不支持 | ✅ 支持 |  
| 零宽断言 | ❌ | ❌ | ✅ |  
| 非贪婪匹配 (.*?) | ❌ | ❌ | ✅ |  
| 可移植性 | ✅ 最好 | ✅ 好(POSIX) | ❌ Linux 专属 |  



**使用建议**  

- **日常使用**&nbsp;→&nbsp;grep -E(简洁、标准、功能足够)  
- **搜索固定字符串**&nbsp;→&nbsp;grep -F  
- **需要&nbsp;\d&nbsp;或断言**&nbsp;→&nbsp;grep -P(确认环境支持)  
- **写可移植脚本**&nbsp;→ 避免&nbsp;-P，优先用&nbsp;-E  

例子：  

*# 匹配手机号(简化)*  

grep -P '1\d{10}' file        *# -P 写法*  

grep -E '1[0-9]{10}' file     *# -E 写法(更兼容)*  

--阿里通义千问AI  

#### grep选项  

**grep --help**  
用法: **grep [option]... pattern [file]...**  
在每个 file 或是标准输入中查找 pattern。  
默认的 pattern 是一个基本正则表达式(缩写为 bre)。  
例如: grep -i 'hello world' menu.h main.c  

常用选项：  

正则表达式选择与解释:  
-E, --extended-regexp PATTERN&nbsp;是一个可扩展的正则表达式(缩写为 ERE)  
-F, --fixed-strings PATTERN&nbsp;是一组由断行符分隔的定长字符串。  
-G, --basic-regexp PATTERN&nbsp;是一个基本正则表达式(缩写为 BRE)  
-P, --perl-regexp PATTERN&nbsp;是一个 Perl 正则表达式  
-e, --regexp=PATTERN&nbsp;用 PATTERN 来进行匹配操作  
-f, --file=FILE&nbsp;从 FILE 中取得 PATTERN  
-i, --ignore-case 忽略大小写  
-w, --word-regexp 强制 PATTERN 仅完全匹配字词（匹配一行中的某个完整单词）同'\bword\b'  
-x, --line-regexp 强制 PATTERN 仅完全匹配一行(与一整行完全匹配)  
-z, --null-data 一个 0 字节的数据行，但不是空行  

Miscellaneous:（多种运用）  
-s, --no-messages suppress error messages &nbsp;不显示错误信息  
-v, --invert-match select non-matching lines &nbsp;打印不匹配的行  
-V, --version print version information and exit 打印grep版本并退出  
--help display this help and exit &nbsp; &nbsp;显示grep帮助并退出  
--mmap ignored for backwards compatibility &nbsp;忽视向以前版本兼容  

Output control: （输出控制）  
-m, --max-count=NUM stop after NUM matches &nbsp;当匹配次数到达NUM后不再匹配  
-b, --byte-offset print the byte offset with output lines &nbsp;打印匹配行的字节偏移量和匹配行  
-n, --line-number print line number with output lines &nbsp; &nbsp;打印匹配行和行号&nbsp;  
--line-buffered flush output on every line &nbsp; &nbsp; 平滑的打印出每一行(利用缓冲区进行输出，可能导致性能下将)  
-H, --with-filename print the filename for each match 打印出每一个匹配行的文件名和匹配行  
-h, --no-filename suppress the prefixing filename on output 不打印匹配行的文件名  
--label=LABEL print LABEL as filename for standard input &nbsp; 打印标签作为文件名的标准输入(主要用于管道处理)  
例如：cat test |grep --label=test -H&nbsp; 123  

-o, --only-matching show only the part of a line matching PATTERN&nbsp;仅输出匹配行的匹配部分  
-q, --quiet, --silent suppress all normal output &nbsp;抑制所有正常输出  
--binary-files=TYPE assume that binary files are TYPE &nbsp;TYPE is \`binary', \`text', or \`without-match'&nbsp;; 假定二进制文件为TYPE类型文件TYPE可以为binary、text或without-match  
-a, --text，不忽略二进制数据Process a binary file as if it were text; this is equivalent to the --binary-files=text option.  

-I equivalent to --binary-files=without-match 等价于--binary-files=without-match  
-d, --directories=ACTION how to handle directories &nbsp;ACTION is \`read', \`recurse', or \`skip'; &nbsp;当grep的对象为目录时用，处理目录可以读取、递归或跳过  

-D, --devices=ACTION how to handle devices, FIFOs and sockets &nbsp;ACTION is \`read' or \`skip'&nbsp;; 当grep的对象为处理设备、栈或套接字时必须用，处理对象可以读取或跳过  

-R, -r, --recursive equivalent to --directories=recurse 相当于--directories=recurse 遍历目录  
--include=FILE\_PATTERN search only files that match FILE\_PATTERN 仅grep匹配的文件模式的文件  
--exclude=FILE\_PATTERN skip files and directories matching FILE\_PATTERN 跳过匹配的文件模式的文件和目录进行grep匹配  
--exclude-from=FILE skip files matching any file pattern from FILE &nbsp;跳过任一匹配文件模式的文件  
--exclude-dir=PATTERN directories that match PATTERN will be skipped. 跳过匹配的目录文件目录  
-L, --files-without-match print only names of FILEs containing no match 仅仅打印未匹配的文件的文件名  
-l, --files-with-matches print only names of FILEs containing matches &nbsp;仅仅打印匹配的文件的文件名  
-c, --count print only a count of matching lines per FILE 仅仅打印每个文件的匹配次数  
-T, --initial-tab make tabs line up (if needed) 将标签排队（标签即文件名）  
-Z, --null print 0 byte after FILE name &nbsp; &nbsp; 打印文件名，文件名与匹配行中间没有空字节  

-z与-Z的区别之一：当一个文件有多个匹配行时-z只打印一次文件名，而-Z每匹配一次打印一次文件名  

Context control:上下文控制  
-B, --before-context=NUM print NUM lines of leading context 打印匹配行的前面的NUM行和匹配行  
-A, --after-context=NUM print NUM lines of trailing context&nbsp;打印匹配行的后面的NUM行和匹配行  
-C, --context=NUM print NUM lines of output context &nbsp; &nbsp;&nbsp;&nbsp;打印匹配行的前面和后面的NUM行和匹配行  
-NUM same as --context=NUM &nbsp; 相当于--context=NUM  
--color[=WHEN],--colour[=WHEN] use markers to highlight the matching strings;WHEN is \`always', \`never', or \`auto' 高亮显示匹配的字符串，WHEN的值可设为always、never或auto  
-U, --binary do not strip CR characters at EOL (MSDOS) 不剥离回车字符在文件结束符  
-u, --unix-byte-offsets report offsets as if CRs were not there (MSDOS) &nbsp; 报告回车符不在的坐标（主要在DOS中）  

‘egrep’即‘grep -E’。‘fgrep’即‘grep -F’。  
直接使用‘egrep’或是‘fgrep’均已不可行了。  
不带 FILE 参数，或是 FILE 为 -，将读取标准输入。如果少于两个 FILE 参数  
就要默认使用 -h 参数。如果选中任意一行，那退出状态为 0，否则为 1；  
如果有错误产生，且未指定 -q 参数，那退出状态为 2。  

#### grep例子1  

**①.grep两种用法，1.过滤，2.查找。**  

**1.过滤**  

\$ cat AndroidManifest.xml | grep ComposeMessageActivity -n --color//**过滤**,输出包含ComposeMessageActivity字符串的行  

\$ cat AndroidManifest.xml | egrep "Compose|Android" -n --color //正则表达式元字符"|"必须使用egrep/grep -E。  

**2.查找**  

\$ grep ComposeMessageActivity AndroidManifest.xml -n --color//**查找包含**ComposeMessageActivity字符串的行  

\$ grep **-v** ComposeMessageActivity AndroidManifest.xml -n --color//查找**不包含**ComposeMessageActivity字符串的行  

\$ grep -r ‘zh\_CN’ **.**  //在当前目录下，查找内容包含zh\_CN字符串的文件(grep -r "zh\_CN" **./** )  

\$ find -type f | grep adb -n --color //grep**过滤**find的结果，过滤的是**文件名**  

\$ find -type f | xargs grep adb -n --color //加xargs参数，grep**过滤**的是**find的结果所表示的文件中的内容**，过滤的是**文件的内容**  

过滤可以理解为**查找**。  

**查找可以理解为过滤，过滤可以理解为查找，查找、过滤本质上是一个东西，只是从不同的角度去理解而已。**  

**②.find grep结合**  

**find用于文件查找，grep用于文件内容查找，find、grep结合，可实现对指定文件的内容的查找。**  

\$ find -type f |  grep adb -n --color //**grep过滤的是find的结果**，过滤的是**文件名**  

1:./adblog-for-cygwin.sh  

2:./adblog.sh  

\$ find -type f|xargs grep adblogmain -n --color//加xargs参数,grep过滤的是**find的结果所表示的文件中的内容,** 过滤的是**文件的内容**  

./adblog-for-cygwin.sh:4:#2.▒▒▒▒log▒▒▒▒▒▒▒▒▒▒▒▒▒▒adblog main▒▒adblog radio▒▒adblog events▒▒▒▒adblogmain▒▒adblogradio▒▒adblogevents▒▒  

./adblog-for-cygwin.sh:20:function adblogmain(){  

./adblog-for-cygwin.sh:54:  adblogmain &amp;  

./adblog.sh:4:#2.▒▒▒▒log▒▒▒▒▒▒▒▒▒▒▒▒▒▒adblog main▒▒adblog radio▒▒adblog events▒▒▒▒adblogmain▒▒adblogradio▒▒adblogevents▒▒  

./adblog.sh:20:function adblogmain(){  

./adblog.sh:54:  adblogmain &amp;  

\$ find -type f | xargs grep LauncherApplication -n --color  | tee ../useful/LauncherApplication.txt  

**③.grep中使用正则表达式**  

\$ find -name ConnectivityService.java -type f -print | xargs grep "startTime" -n --color  

1262:        long startTime = 0;  

1264:            startTime = SystemClock.elapsedRealtime();  

1397:                final long execTime = SystemClock.elapsedRealtime() - startTime;  

\$ find -name ConnectivityService.java -type f -print | xargs grep "**\bstartTime\b.\*\bSystemClock\b**" -n --color  

1264:            startTime = SystemClock.elapsedRealtime();  

\$ find -name .repo -prune -o -name .git -prune -o -name \*.java -type f -print | xargs grep "\bstartTime\b.\*\bSystemClock\b" -n --color  

./java/com/android/server/am/ActivityStack.java:1372:                next.startTime = SystemClock.uptimeMillis();  

./java/com/android/server/connectivity/Vpn.java:387:            config.startTime = SystemClock.elapsedRealtime();  

./java/com/android/server/pm/PackageManagerService.java:1156:            long startTime = SystemClock.uptimeMillis();  

**查找一个java类，这个类实现了bNetworkStateTracker接口，非常有用。(sourceinsight不支持带空格字符串搜索)**  

\$ find -name .repo -prune -o -name .git -prune -o -name \*.java -type f -print | xargs grep "\bimplements\b.\*\bNetworkStateTracker\b" -n --color  

./frameworks/base/core/java/android/net/BaseNetworkStateTracker.java:35:public abstract class BaseNetworkStateTracker implements NetworkStateTracker {  

**grep中可以直接使用正则表达式，而find必须使用-regex选项才能使用正则表达式**  

-regex同样属于测试项。**使用-regex时有一点要注意：-regex不是匹配文件名，而是匹配完整的文件名(包括路径)**。  

\$&nbsp;find&nbsp;.&nbsp;-regex&nbsp;**".\*[0-9]\*\.c"**&nbsp;–print  

-regex,使用正则表达式，-iregex,不区分大小写。  

\$ ls | grep "fo|bin"                \\元字符|不起作用  

\$ ls | grep -E "fo|bin"  

\_viminfo  

bin  

\$ ls | egrep "fo|bin"  

\_viminfo  

bin  

**小结**  

1.grep支持\b.\*等元字符，但是不支持|元字符。**如果要使用|元字符，则必须使用grep -E或者egrep。**  

2. grep -E相当于egrep，grep -F相当于fgrep。  

#### grep例子2  

**实例1：查找指定进程**  

#&nbsp;ps&nbsp;-ef | grep&nbsp;svn  

root&nbsp;4943&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;Dec05&nbsp;?&nbsp;&nbsp;&nbsp;00:00:00&nbsp;svnserve&nbsp;-d&nbsp;-r&nbsp;/opt/svndata/grape/  

root&nbsp;16867&nbsp;16838&nbsp;&nbsp;0&nbsp;19:53&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;svn  

**说明：** 第一条记录是查找出的进程；第二条结果是grep进程本身，并非真正要找的进程。  

**实例2：查找指定进程个数**  

#&nbsp;ps&nbsp;-ef|grep&nbsp;svn&nbsp;-c  

2  

#&nbsp;ps&nbsp;-ef|grep&nbsp;-c&nbsp;svn  

2  

**实例3：从文件中读取关键词进行搜索**  

#&nbsp;cat&nbsp;test.txt  

hnlinux  

peida.cnblogs.com  

ubuntu  

ubuntu&nbsp;linux  

redhat  

Redhat  

linuxmint  

#&nbsp;cat&nbsp;test2.txt  

linux  

Redhat  

#&nbsp;cat&nbsp;test.txt&nbsp;|&nbsp;grep&nbsp;-f&nbsp;test2.txt  

hnlinux  

ubuntu&nbsp;linux  

Redhat  

linuxmint  

**说明：** 输出test.txt文件中含有从test2.txt文件中读取出的关键词的内容行  

**实例3：从文件中读取关键词进行搜索&nbsp;且显示行号**  

#&nbsp;cat&nbsp;test.txt&nbsp;|&nbsp;grep&nbsp;-nf&nbsp;test2.txt  

1:hnlinux  

4:ubuntu&nbsp;linux  

6:Redhat  

7:linuxmint  

**说明：** 输出test.txt文件中含有从test2.txt文件中读取出的关键词的内容行，并显示每一行的行号  

**实例5：从文件中查找关键词**  

#&nbsp;grep&nbsp;'linux'&nbsp;test.txt  

hnlinux  

ubuntu&nbsp;linux  

linuxmint  

#&nbsp;grep&nbsp;-n&nbsp;'linux'&nbsp;test.txt  

1:hnlinux  

4:ubuntu&nbsp;linux  

7:linuxmint  

**实例6：从多个文件中查找关键词**  

#&nbsp;grep&nbsp;-n&nbsp;'linux'&nbsp;test.txt&nbsp;test2.txt  

test.txt:1:hnlinux  

test.txt:4:ubuntu&nbsp;linux  

test.txt:7:linuxmint  

test2.txt:1:linux  

**说明：** 多文件时，输出查询到的信息内容行时，会把文件的命名在行最前面输出并且加上":"作为标示符  

**实例7：grep不显示本身进程**  

#&nbsp;ps&nbsp;aux|grep&nbsp;ssh  

root&nbsp;&nbsp;&nbsp;2720&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;62656&nbsp;&nbsp;1212&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ss&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;/usr/sbin/sshd  

root&nbsp;&nbsp;16834&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;88088&nbsp;&nbsp;3288&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ss&nbsp;&nbsp;&nbsp;19:53&nbsp;&nbsp;&nbsp;0:00&nbsp;sshd:&nbsp;root@pts/0  

root&nbsp;&nbsp;16901&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;61180&nbsp;&nbsp;&nbsp;764&nbsp;pts/0&nbsp;&nbsp;S+&nbsp;&nbsp;&nbsp;20:31&nbsp;&nbsp;&nbsp;0:00&nbsp;grep&nbsp;ssh  

#&nbsp;ps&nbsp;aux|grep&nbsp;\[s]sh]  

#&nbsp;ps&nbsp;aux|grep&nbsp;\[s]sh  

root&nbsp;&nbsp;&nbsp;2720&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;62656&nbsp;&nbsp;1212&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ss&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;/usr/sbin/sshd  

root&nbsp;&nbsp;16834&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;88088&nbsp;&nbsp;3288&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ss&nbsp;&nbsp;&nbsp;19:53&nbsp;&nbsp;&nbsp;0:00&nbsp;sshd:&nbsp;root@pts/0  

#&nbsp;ps&nbsp;aux&nbsp;|&nbsp;grep&nbsp;ssh&nbsp;|&nbsp;grep&nbsp;-v&nbsp;"grep"  

root&nbsp;&nbsp;&nbsp;2720&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;62656&nbsp;&nbsp;1212&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ss&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;/usr/sbin/sshd  

root&nbsp;&nbsp;16834&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;88088&nbsp;&nbsp;3288&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ss&nbsp;&nbsp;&nbsp;19:53&nbsp;&nbsp;&nbsp;0:00&nbsp;sshd:&nbsp;root@pts/0  

**实例8：找出已u开头的行内容**  

#&nbsp;cat&nbsp;test.txt&nbsp;|grep&nbsp;^u  

ubuntu  

ubuntu&nbsp;linux  

**实例9：输出非u开头的行内容**  

#&nbsp;cat&nbsp;test.txt&nbsp;|grep&nbsp;^[^u]  

hnlinux  

peida.cnblogs.com  

redhat  

Redhat  

linuxmint  

**实例10：输出以hat结尾的行内容**  

#&nbsp;cat&nbsp;test.txt&nbsp;|grep&nbsp;hat\$  

redhat  

Redhat  

**实例11：**  

#&nbsp;ifconfig&nbsp;eth0|grep&nbsp;"[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}"  

inet&nbsp;addr:192.168.120.204&nbsp;&nbsp;Bcast:192.168.120.255&nbsp;&nbsp;Mask:255.255.255.0  

#&nbsp;ifconfig&nbsp;eth0|grep&nbsp;-E&nbsp;"([0-9]{1,3}\.){3}[0-9]"  

inet&nbsp;addr:192.168.120.204&nbsp;&nbsp;Bcast:192.168.120.255&nbsp;&nbsp;Mask:255.255.255.0  

**实例12：显示包含ed或者at字符的内容行**  

#&nbsp;cat&nbsp;test.txt&nbsp;|grep&nbsp;-E&nbsp;"peida|com"  

peida.cnblogs.com  

#&nbsp;cat&nbsp;test.txt&nbsp;|grep&nbsp;-E&nbsp;"ed|at"  

redhat  

Redhat  

**实例13：显示当前目录下面以.txt&nbsp;结尾的文件中的所有包含每个字符串至少有7个连续小写字符的字符串的行**  

#&nbsp;grep&nbsp;'[a-z]\{7\}'&nbsp;\*.txt  

test.txt:hnlinux  

test.txt:peida.cnblogs.com  

test.txt:linuxmint  

#### grep报错  

grep查找文件报错：binary file xxx matches  

选项-a不要忽略二进制数据。  

#### grep sed  

[http://www.cnblogs.com/end/archive/2012/06/04/2534772.html](http://www.cnblogs.com/end/archive/2012/06/04/2534772.html)  

find XX -mtime +7 -exec rm {} \; #清理XX目录下的文件，只保留最近一周的。  

sed -i "s/home/\$HOME/g" \`grep home -rl /data/home/intern/zhangying/script\`  

grep home -rl /data/home/intern/zhangying/script  

sed -i "s/\/\$HOME\/intern/\$HOME/g" \`grep \\/\\\$HOME\\/intern -rl /data/home/intern/zhangying/script\`  

#### grep --help  

\$ grep --help  

用法: grep [选项]... PATTERN [FILE]...  

在每个 FILE 或是标准输入中查找 PATTERN。  

默认的 PATTERN 是一个基本正则表达式(缩写为 BRE)。  

例如: grep -i 'hello world' menu.h main.c  

正则表达式选择与解释:  

-E, --extended-regexp     PATTERN 是一个可扩展的正则表达式(缩写为 ERE)  

-F, --fixed-strings       PATTERN 是一组由断行符分隔的字符串。  

-G, --basic-regexp        PATTERN 是一个基本正则表达式(缩写为 BRE)  

-P, --perl-regexp         PATTERN 是一个 Perl 正则表达式  

-e, --regexp=PATTERN      用 PATTERN 来进行匹配操作  

-f, --file=FILE           从 FILE 中取得 PATTERN  

-i, --ignore-case         忽略大小写  

-w, --word-regexp         强制 PATTERN 仅完全匹配字词  

-x, --line-regexp         强制 PATTERN 仅完全匹配一行  

-z, --null-data           一个 0 字节的数据行，但不是空行  

杂项:  

-s, --no-messages         不显示错误信息  

-v, --invert-match        选中不匹配的行  

-V, --version             显示版本信息并退出  

--help                显示此帮助并退出  

输出控制:  

-m, --max-count=NUM       NUM 次匹配后停止  

-b, --byte-offset         输出的同时打印字节偏移  

-n, --line-number         输出的同时打印行号  

--line-buffered       每行输出清空  

-H, --with-filename       为每一匹配项打印文件名  

-h, --no-filename         输出时不显示文件名前缀  

--label=LABEL         将LABEL 作为标准输入文件名前缀  

-o, --only-matching       只显示匹配PATTERN 部分的行  

-q, --quiet, --silent     不显示所有常规输出  

--binary-files=TYPE   设定二进制文件的TYPE 类型；  

TYPE 可以是\`binary', \`text', 或\`without-match'  

-a, --text                等同于 --binary-files=text  

-I                      等同于 --binary-files=without-match  

-d, --directories=ACTION  读取目录的方式；  

ACTION 可以是\`read', \`recurse',或\`skip'  

-D, --devices=ACTION      读取设备、先入先出队列、套接字的方式；  

ACTION 可以是\`read'或\`skip'  

-r, --recursive           等同于--directories=recurse  

-R, --dereference-recursive       同上，但遍历所有符号链接  

--include=FILE\_PATTERN  只查找匹配FILE\_PATTERN 的文件  

--exclude=FILE\_PATTERN  跳过匹配FILE\_PATTERN 的文件和目录  

--exclude-from=FILE   跳过所有除FILE 以外的文件  

--exclude-dir=PATTERN  跳过所有匹配PATTERN 的目录。  

-L, --files-without-match  只打印不匹配FILEs 的文件名  

-l, --files-with-matches  只打印匹配FILES 的文件名  

-c, --count               只打印每个FILE 中的匹配行数目  

-T, --initial-tab         行首tabs 分隔(如有必要)  

-Z, --null                在FILE 文件最后打印空字符  

文件控制:  

-B, --before-context=NUM  打印文本及其前面NUM 行  

-A, --after-context=NUM   打印文本及其后面NUM 行  

-C, --context=NUM         打印NUM 行输出文本  

-NUM                    等同于 --context=NUM  

--color[=WHEN],  

--colour[=WHEN]       使用标记高亮匹配字串；  

WHEN 可以是\`always', \`never'或\`auto'  

-U, --binary              不要清除行尾的CR 字符(MSDOS/Windows)  

-u, --unix-byte-offsets   忽略CR 字符，报告字节偏移  

(MSDOS/Windows)  

'egrep' 即'grep -E'。'fgrep' 即'grep -F'。直接调用'egrep' 或是'fgrep' 均已被废弃。  

若FILE 为 -，将读取标准输入。不带FILE，读取当前目录，除非命令行中指定了-r 选项。  

如果少于两个FILE 参数，就要默认使用-h 参数。  

如果有任意行被匹配，那退出状态为 0，否则为 1；  

如果有错误产生，且未指定 -q 参数，那退出状态为 2。  

请将错误报告给: bug-grep@gnu.org。翻译问题请报告至:Chinese (simplified) <i18n-zh@googlegroups.com>。  

请将 Cygwin 错误报告给: cygwin@cygwin.com  

GNU grep 主页: <http: www.gnu.org="" software="" grep="">  

GNU 软件的通用帮助: <http: www.gnu.org="" gethelp="">  

### 小结  

which      看可执行文件和别名的位置  

whereis    查看可执行文件的位置  

locate      配合数据库查看文件位置  

find       实际搜寻硬盘查询文件名称  

type       显示指定命令的类型  

查询系统档案时，通常不大用find的，因为速度慢之外，也很操硬盘。但不可否认，find的功能很强大。通常我们都是先使用whereis 或者是locate来检查，如果真的找不到了，才以 find 来搜寻。为什么呢？因为whereis与locate是利用数据库来搜寻数据，所以相当的快速，而且并没有实际的搜寻硬盘，比较省时间。  

查找其他档案时，我们可以用locate和find来查询。一般先用locate查询，如果查询不到，可以先更新数据库,使用命令updatedb，也可以用find命令来查找。不过我通常用find查找，因为更新数据库太慢了。  

和find相比，whereis查找的速度非常快，这是**因为linux系统会将系统内的所有文件都记录在一个数据库文件中，当使用whereis和locate时，会从数据库中查找数据，而不是像find命令那样，通过遍历硬盘来查找，效率自然会很高。**  

但是该数据库文件并不是实时更新，默认情况下时一星期更新一次，因此，我们在用whereis和locate查找文件时，有时会找到已经被删除的数据，或者刚刚建立文件，却无法查找到，原因就是因为数据库文件没有被更新。  

当我们用whereis和locate无法查找到我们需要的文件时，可以使用find，但是find是在硬盘上遍历查找，因此非常消耗硬盘的资源，而且效率也非常低，因此建议大家优先使用whereis和locate。  

### find + grep  

参考：find,grep,xargs详解.docx  

### find + xargs + grep  

参考：find,grep,xargs详解.docx  

--建议使用更现代的方法：find -exec  

find . -name "\*.txt" -exec grep -n --color "searchstring" {} +  

### xargs  

xargs  

Divert standard input to Argument of the following Command //divert [daɪˈvɜrt] v.(使)转移；使转向；改变(资金材料等)的用途  

Usually used after pipeline when the following command is non-filter  

Only filter is able to get data from STDIN  

xargs:Cross Arguments  

![](images/401da0c098288ae1ec2d4747a2433dead0ed7f6e06975191b97d53bffb925f85.jpg)  

xargs -- x args，x:cross,转移的意思，x args就是转移标准输出作为command的参数的意思吧。  

-d指定分隔符，默认使用空格分割  

\# 空格作为分隔符  

\$ echo "one two three" | xargs mkdir  

\# 指定制表符\t作为分隔符  

\$ echo -e "a\tb\tc" | xargs -d "\t" echo  

a b c  

-p 打印出要执行的命令并询问用户是否要执行  

\$ echo 'one two three' | xargs -p touch  

touch one tow three ?...y  

-0 表示用 null 当作分隔符  

find命令有一个特别的参数-print0,用来指定输出的文件列表以null作为分隔符  

\$ find /path -type f -print0 | xargs -0 rm  

指定多少行作为一个命令行参数  

\$ xargs -L 1 find -name  

"\*.txt"  

./1.txt  

./rumenz.txt  

./2.txt  

./3.txt  

-n指定每次将多少项作为命令行参数  

\$ echo {0..9} | xargs -n 2  echo  

指定每一项命令行参数的替代字符串  

\# 将命令行参数传给多个命令  

\$ cat foo.txt  

one  

two  

three  

\$ cat foo.txt | xargs -I {} sh -c 'echo {}; mkdir {}'  

one  

two  

three  

\$ ls  

one two three  

将多行输入转换成单行输入  

\$ cat rumenz.txt  

1 2 3 4  

5 6  

7 8 9  

\$ cat rumenz.txt | xargs  

1 2 3 4 5 6 7 8 9  

将单行文本转换成多行  

\$ cat rumenz.txt  

1 2 3 4 5 6 7 8 9  

\$ cat rumenz.txt | xargs -n 3  

1 2 3  

4 5 6  

7 8 9  

指定分隔符进行行转换  

\$ echo "rumenz:123:rumenz:456:rumenz:789" | xargs -d : -n 2  

rumenz 123  

rumenz 456  

rumenz 789  

xargs和find结合  

\$ find . -type f -name "\*.txt" -print | xargs rm -f  

批量下载文件  

\$ cat rumenz.txt | xargs wget -c  

### exec  

\$ find -name \*.md -exec grep visio {} +  

-exec比xargs更好用，速度更快，推荐。  

参考Android代码envsetup.sh文件cgrep等函数定义。  

## 五、linux文件权限设置  

### [chmod命令](http://www.cnblogs.com/peida/archive/2012/11/29/2794010.html)  

#### ①文件权限  

https://www.runoob.com/linux/linux-comm-chmod.html  

Linux chmod(英文全拼：change mode)命令是控制用户对文件的权限的命令  

Linux/Unix 的文件调用权限分为三级 : 文件所有者(Owner)、用户组(Group)、其它用户(Other Users)。  

![](images/cbd236510357e1e2727eae408efd39415f1bfbfa5dcf5ecc2055ec98df8641f9.jpg)  

只有文件所有者和超级用户可以修改文件或目录的权限。可以使用绝对模式(八进制数字模式)，符号模式指定文件的权限。  

![](images/1085e9fbddc4de195b72bde3b44616e1c2264ddecaa818cf94bd8569b8fe5bb6.png)  

读写执行权限对于文件与目录可执行命令的区别  

![](images/b2bcc4094b80055597f7a8750c8256c64026952ba7a443c5c99e34439c8f35e5.png)  

文件的读、写、执行权限英文全称分别是read、write、execute，可以简写为r、w、x，亦可分别用数字4、2、1来表示，文件所有者、所属组及其他用户权限之间无关联，如下表所示。  

文件权限的字符与数字表示  

![](images/edb79b45a62f61e41e2e885e9e446a280998108d33cd0f51e21bf13ef022f14e.png)  

参考：1.用户身份与文件权限  

#### chmod使用方法  

\$ chmod a+rx filename  

\$ chmod 741 filename  

**参考ls -l** 。  

**chmod [-cfvR] [--help] [--version] mode file...** //改变文件的读写和执行权限。文件权限查看使用ls -l。  

-c:若该文件权限确实已经更改,才显示其更改动作  

-f:若该文件权限无法被更改也不要显示错误讯息  

-v:显示权限变更的详细资料  

-R:对目前目录下的所有文件与子目录进行相同的权限变更(即以递回的方式逐个变更)  

--help:显示辅助说明  

--version:显示版本  

**mode:权限设定字串，有符号法和八进制数字法。**  

**(1)符号法，格式：chmod {u|g|o|a}{+|-|=}{r|w|x} filename**  

文件存取权限分为三级:文件拥有者,群组,其他。  

u (user)   表示用户本人。  

g (group)  表示同组用户。  

o (oher)   表示其他用户。  

a (all)    表示所有用户，ugo三者都是。  

\+   增加权限。  

\-   取消权限。  

=   设定权限。  

r (read)   读许可，表示可以拷贝该文件或目录的内容。  

w (write)  写许可，表示可以修改该文件或目录的内容。  

x (execute) 执行许可，表示可以执行该文件或进入目录。  

另：X表示只有目标文件对某些用户是可执行的，该目标文件是目录时才追加X属性。  

**(2)八进制数字法，格式：chmod abc file**  

其中a,b,c各为一个八进制数字，分别表示User、Group、Other的权限。  

4 (100)    表示可读。  

2 (010)    表示可写。  

1 (001)    表示可执行。  

若要rwx属性则4+2+1=7；  

若要rw-属性则4+2=6；  

若要r-x属性则4+1=5。  

例子：  

\# chmod a+rx filename //让所有用户可以读和执行文件  

\# chmod go-rx filename //取消同组和其他用户的读和执行文件的权限。  

\# chmod 741 filename //让本人可读写执行、同组用户可读、其他用户可执行文件  

\# chmod -R 755 /home/oracle //递归更改目录权限，本人可读写执行、同组用户可读可执行、其他用户可读可执行  

\$ chmod ugo+r file1.txt, 将文件file1.txt 设为所有人皆可读取  

\$ chmod a+r file1.txt, 将文件file1.txt 设为所有人皆可读取。与上一句等效。  

\$ chmod ug+w,o-w file1.txt file2.txt, 将文件file1.txt 与file2.txt 设为该文件拥有者,与其所属同一个群体者可写入,但其他以外的人则不可写入  

\$ chmod u+x ex1.py, 将ex1.py 设定为只有该文件拥有者可以执行  

\$ chmod -R a+r \*,将目前目录下的所有文件与子目录皆设为任何人可读取  

**使用权限**&nbsp;: 所有使用者  

语法  

chmod [-cfvR] [--help] [--version] mode file...  

参数说明  

mode : 权限设定字串，格式如下 :  

[ugoa...][[+-=][rwxX]...][,...]  

其中：  

- u 表示该文件的拥有者，g 表示与该文件的拥有者属于同一个群体(group)者，o 表示其他以外的人，a 表示这三者皆是。  
- + 表示增加权限、- 表示取消权限、= 表示唯一设定权限。  
- r 表示可读取，w 表示可写入，x 表示可执行，X 表示只有当该文件是个子目录或者该文件已经被设定过为可执行。  

其他参数说明：  

- -c : 若该文件权限确实已经更改，才显示其更改动作  
- -f : 若该文件权限无法被更改也不要显示错误讯息  
- -v : 显示权限变更的详细资料  
- -R : 对目前目录下的所有文件与子目录进行相同的权限变更(即以递归的方式逐个变更)  
- --help : 显示辅助说明  
- --version : 显示版本  

符号模式  

使用符号模式可以设置多个项目：who(用户类型)，operator(操作符)和 permission(权限)，每个项目的设置可以用逗号隔开。 命令 chmod 将修改 who 指定的用户类型对文件的访问权限，用户类型由一个或者多个字母在 who 的位置来说明，如 who 的符号模式表所示:  



| who | 用户类型 | 说明 |  
| --- | --- | --- |  
| u | user | 文件所有者 |  
| g | group | 文件所有者所在组 |  
| o | others | 所有其他用户 |  
| a | all | 所用用户, 相当于 ugo |  



operator 的符号模式表:  



| Operator | 说明 |  
| --- | --- |  
| + | 为指定的用户类型增加权限 |  
| - | 去除指定用户类型的权限 |  
| = | 设置指定用户权限的设置，即将用户类型的所有权限重新设置 |  



permission 的符号模式表:  



| 模式 | 名字 | 说明 |  
| --- | --- | --- |  
| r | 读 | 设置为可读权限 |  
| w | 写 | 设置为可写权限 |  
| x | 执行权限 | 设置为可执行权限 |  
| X | 特殊执行权限 | 只有当文件为目录文件，或者其他类型的用户有可执行权限时，才将文件权限设置可执行 |  
| s | setuid/gid | 当文件被执行时，根据who参数指定的用户类型设置文件的setuid或者setgid权限 |  
| t | 粘贴位 | 设置粘贴位，只有超级用户可以设置该位，只有文件所有者u可以使用该位 |  



### [chown命令](http://www.cnblogs.com/peida/archive/2012/12/04/2800684.html)  

S chown jessie:users file1.txt,将文件file1.txt 的拥有者设为users 群体的使用者jessie  

\$ chmod -R lamport:users \*,将目前目录下的所有文件与子目录的拥有者皆设为users 群体的使用者lamport  

\$ chown -R oracle:oinstall /oracle/u01/app/oracle ，更改目录拥有者为oracle  

**chown [-cfhvR] user[:group] file... //** 更改文件或者文件夹的拥有者，使用权限:root。  

chown [-R] [用户名称] [文件或目录]  

chown [-R] [用户名称:组名称] [文件或目录]  

chown将指定文件的拥有者改为指定的用户或组，用户可以是用户名或者用户ID；组可以是组名或者组ID；文件是以空格分开的要改变权限的文件列表，支持通配符。系统管理员经常使用chown命令，在将文件拷贝到另一个用户的名录下之后，让用户拥有使用该文件的权限。  

普通用户不能将自己的文件改变成其他的拥有者，其操作权限一般为管理员、超级用户root。  

https://www.cnblogs.com/tan-y-q/p/10920967.html  

指令名称 : chown 使用权限 : root(一般来说，这个指令只有是由系统管理者(root)所使用，一般使用者没有权限可以改变别人的文件拥有者，也没有权限可以自己的文件拥有者改设为别人。只有系统管理者(root)才有这样的权限。)  

使用方式 : chown [-cfhvR] [--help] [--version] user[:group] file…  

利用 chown 可以将档案的拥有者加以改变。这个指令只有是由系统管理者(root)所使用，一般使用者没有权限可以改变别人的档案拥有者，也没有权限可以自己的档案拥有者改设为别人。只有系统管理者(root)才有这样的权限。  

参数：  

-c或-change：作用与-v相似，但只传回修改的部分  

-f或–quiet或–silent：不显示错误信息  

-h或–no-dereference：只对符号链接的文件做修改，而不更改其他任何相关文件  

-R或-recursive：递归处理，将指定目录下的所有文件及子目录一并处理  

-v或–verbose：显示指令执行过程  

-dereference：作用和-h刚好相反  

-help：显示在线说明  

-reference=&lt;参考文件或目录&gt;：把指定文件或目录的所有者与所属组，统统设置成和参考文件或目录的所有者与所属组相同  

-version：显示版本信息  

chown命令使用举例：  

范例1：将test3.txt文件的属主改为test用户。  

\# ls -l test3.txt  

-rw-r–r– 1 test test 0 2009-10-23 9:59 test3.txt  

\# chown test:root test3.txt  

\# ls -l test3.txt  

-rw-r–r– 1 test root 0 2009-10-23 9:59 test3.txt  

范例2：chown所接的新的属主和新的属组之间可以使用:连接，属主和属组之一可以为空。如果属主为空，应该是“:属组”；如果属组为空，“:”可以不用带上。  

\# ls -l test3.txt  

-rw-r–r– 1 test root 0 2009-10-23 9:59 test3.txt  

\# chown :test test3.txt &lt;==把文件test3.txt的属组改为test  

\# ls -l test3.txt  

-rw-r–r– 1 test test 0 2009-10-23 9:59 test3.txt  

范例3：chown也提供了-R参数，这个参数对目录改变属主和属组极为有用，可以通过加 -R参数来改变某个目录下的所有文件到新的属主或属组。  

\# ls -l testdir &lt;== 查看testdir目录属性  

drwxr-xr-x 2 usr root 0 2009-10-56 10:38 testdir/ &lt;==文件属主是usr用户，属组是 root用户  

\# ls -lr testdir &lt;==查看testdir目录下所有文件及其属性  

total 0  

-rw-r–r– 1 usr root 0 2009-10-23 10:38 test1.txt  

-rw-r–r– 1 usr root 0 2009-10-23 10:38 test2.txt  

-rw-r–r– 1 usr root 0 2009-10-23 10:38 test3.txt  

\# chown -R test:test testdir/ &lt;==修改testdir及它的下级目录和所有文件到新的用户和用户组  

\# ls -l testdir  

drwxr-xr-x 2 test test 0 2009-10-23 10:38 testdir/  

\# ls -lr testdir  

total 0  

-rw-r–r– 1 test test 0 2009-10-23 10:38 test1.txt  

-rw-r–r– 1 test test 0 2009-10-23 10:38 test2.txt  

-rw-r–r– 1 test test 0 2009-10-23 10:38 test3.txt  

### [chgrp命令](http://www.cnblogs.com/peida/archive/2012/12/03/2799003.html)  

**chgrp&nbsp;[选项]&nbsp;[组]&nbsp;[文件]** //通过群组名或群组识别码的方式改变文件或目录的所属群组。使用权限是**超级用户root**。  

选项：  

-c或--changes：当发生改变时输出调试信息。类似-v参数，但仅显示更改的部分。  

-f或--quiet或--silent：不显示错误信息；  

-h或--no-dereference：只对符号连接的文件作修改，而不是该其他任何相关文件；  

-R或--recursive：递归处理，将指令目录下的所有文件及子目录一并处理；  

-v或--verbose：显示指令执行过程；  

--reference=&lt;参考文件或目录&gt;：把指定文件或目录的所属群组全部设成和参考文件或目录的所属群组相同；  

--dereference&nbsp;作用于符号链接的指向，而不是符号链接本身  

--no-dereference&nbsp;作用于符号链接本身  

在lunix系统里，文件或目录的权限的掌控以拥有者及所诉群组来管理。可以使用chgrp指令取变更文件与目录所属群组，这种方式采用群组名称或群组ID都可以。chgrp命令就是change&nbsp;group的缩写。要被改变的组名必须要在/etc/group文件内存在才行。  

**实例1：改变文件的群组属性**  

#&nbsp;ll  

---xrw-r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

#&nbsp;chgrp&nbsp;-v&nbsp;bin&nbsp;log2012.log  //“log2012.log”&nbsp;的所属组已更改为&nbsp;bin  

#&nbsp;ll  

---xrw-r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;302108&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

**实例2：根据指定文件改变文件的群组属性**  

#&nbsp;ll  

---xrw-r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;302108&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;log2013.log  

#&nbsp;&nbsp;chgrp&nbsp;--reference=log2012.log&nbsp;log2013.log  

#&nbsp;ll  

---xrw-r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;302108&nbsp;11-13&nbsp;06:03&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-13&nbsp;06:03&nbsp;log2013.log  

**实例3：改变指定目录以及其子目录下的所有文件的群组属性**  

#&nbsp;ll  

drwxr-xr-x&nbsp;2&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;4096&nbsp;11-30&nbsp;08:39&nbsp;test6  

#&nbsp;cd&nbsp;test6  

[root@localhost&nbsp;test6]#&nbsp;ll  

---xr--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;linklog.log  

---xr--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-30&nbsp;08:39&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2014.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2015.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2016.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2017.log  

[root@localhost&nbsp;test6]#&nbsp;cd&nbsp;..  

#&nbsp;chgrp&nbsp;-R&nbsp;bin&nbsp;test6  

#&nbsp;cd&nbsp;test6  

[root@localhost&nbsp;test6]#&nbsp;ll  

---xr--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;linklog.log  

---xr--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-30&nbsp;08:39&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2014.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2015.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2016.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2017.log  

[root@localhost&nbsp;test6]#&nbsp;cd&nbsp;..  

#&nbsp;ll  

drwxr-xr-x&nbsp;2&nbsp;root&nbsp;bin&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;11-30&nbsp;08:39&nbsp;test6  

#  

**实例4：通过群组识别码改变文件群组属性**  

#&nbsp;chgrp&nbsp;-R&nbsp;100&nbsp;test6  

#&nbsp;ll  

drwxr-xr-x&nbsp;2&nbsp;root&nbsp;users&nbsp;&nbsp;&nbsp;4096&nbsp;11-30&nbsp;08:39&nbsp;test6  

#&nbsp;cd&nbsp;test6  

[root@localhost&nbsp;test6]#&nbsp;ll  

---xr--r--&nbsp;1&nbsp;root&nbsp;users&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;linklog.log  

---xr--r--&nbsp;1&nbsp;root&nbsp;users&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;users&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-30&nbsp;08:39&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;users&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2014.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;users&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2015.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;users&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2016.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;users&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2017.log  

[root@localhost&nbsp;test6]#  

说明：通过群组识别码改变文件群组属性，100为users群组ID，具体群组和群组ID可以去/etc/group文件中查看。  

### [/etc/group文件详解](http://www.cnblogs.com/peida/archive/2012/12/05/2802419.html)  

Linux&nbsp;/etc/group文件与/etc/passwd和/etc/shadow文件都是有关于系统管理员对用户和用户组管理时相关的文件。linux&nbsp;/etc/group文件是有关于系统管理员对用户和用户组管理的文件,linux用户组的所有信息都存放在/etc/group文件中。具有某种共同特征的用户集合起来就是用户组(Group)。用户组(Group)配置文件主要有&nbsp;/etc/group和/etc/gshadow，其中/etc/gshadow是/etc/group的加密信息文件。  

将用户分组是Linux系统中对用户进行管理及控制访问权限的一种手段。每个用户都属于某个用户组；一个组中可以有多个用户，一个用户也可以属于不&nbsp;同的组。当一个用户同时是多个组中的成员时，在/etc/passwd文件中记录的是用户所属的主组，也就是登录时所属的默认组，而其他组称为附加组。  

用户组的所有信息都存放在/etc/group文件中。此文件的格式是由冒号(:)隔开若干个字段，这些字段具体如下：  

**组名:口令:组标识号:组内用户列表**。  

**组名：** 组名是用户组的名称，由字母或数字构成。与/etc/passwd中的登录名一样，组名不应重复。  

**口令：** 口令字段存放的是用户组加密后的口令字。一般Linux系统的用户组都没有口令，即这个字段一般为空，或者是\*。  

**组标识号/组ID：** 组标识号与用户标识号类似，也是一个整数，被系统内部用来标识组。别称GID.  

**组内用户列表：** 是属于这个组的所有用户的列表，不同用户之间用逗号(,)分隔。这个用户组可能是用户的主组，也可能是附加组。  

实例：  

[root@localhost test6]# cat /etc/group  

root:x:0:root,linuxsir  

bin:x:1:root,bin,daemon  

daemon:x:2:root,bin,daemon  

sys:x:3:root,bin  

**说明：** 我们以root:x:0:root,linuxsir&nbsp;为例：&nbsp;用户组root，x是密码段，表示没有设置密码，GID是0,root用户组下包括root、linuxsir以及GID为0的其它用户。  

### 1.[用户身份与文件](http://www.cnblogs.com/peida/archive/2012/12/05/2802419.html)权限  

https://www.linuxprobe.com/basic-learning-05.html  

[Linux](https://www.linuxprobe.com/)是一个多用户、多任务的操作系统，具有很好的稳定性与安全性，在幕后保障[Linux系统](https://www.linuxprobe.com/)安全的则是一系列复杂的配置工作。本章将详细讲解文件的所有者、所属组以及其他人可对文件进行的读(r)、写(w)、执行(x)等操作，以及如何在Linux系统中添加、删除、修改用户账户信息。  

我们还可以使用SUID、SGID与SBIT特殊权限更加灵活地设置系统权限，来弥补对文件设置一般操作权限时所带来的不足。隐藏权限能够给系统增加一层隐形的防护层，让黑客最多只能查看关键日志信息，而不能篡改或删除。而文件访问控制列表(Access Control List，ACL)可以进一步让单一用户、用户组对单一文件或目录进行特殊的权限设置，让文件具有能满足工作需求的最小权限。  

最后还会讲解如何使用su[命令](https://www.linuxcool.com/)与sudo服务让普通用户具备管理员的权限，不仅能够满足日常工作需求，还可以确保系统的安全性。  

##### 5.1 用户身份与能力  

受到上世纪70年代计算机发展的影响，Linux系统的设计初衷之一就是为了满足多个用户同时工作的需求，因此必须具备很好的安全性，尤其是不能因为一两个服务出错而影响到整台服务器。在第一章学习安装Linux操作系统时，特别要求设置root管理员的密码，这个root管理员就是存在于所有类UNIX系统中的超级用户。它拥有最高的系统所有权，能够管理系统的各项功能，如添加/删除用户、启动/关闭服务进程、开启/禁用硬件设备等。虽然以root管理员的身份工作时不会受到系统的限制，但俗语讲“能力越大，责任就越大”，因此一旦使用这个高能的root管理员权限执行了错误的[命令](https://www.linuxcool.com/)可能会直接毁掉整个系统。使用与否，确实需要好好权衡一下。  

在学习时是否要使用root管理员权限来控制整个系统呢？面对这个问题，网络上有很多文章建议以普通用户的身份来操作—这是一个更安全也更“无责任”的回答。今天，就要冒天下之大不韪给出自己的心得—强烈推荐大家在学习时使用root管理员权限！  

这种为root管理员正名的决绝态度在网络中应该还是很少见的，我之所以力荐root管理员权限，原因很简单。因为在Linux的学习过程中如果使用普通用户身份进行操作，则在配置服务之后出现错误时很难判断是系统自身的问题还是因为权限不足而导致的；这无疑会给大家的学习过程徒增坎坷。更何况我们的实验环境是使用VMware虚拟机软件搭建的，能够将安装好的系统设置为一次快照，这即便系统彻底崩溃了，您也可以在5秒钟的时间内快速还原出一台全新的系统，而不用担心数据丢失。  

总之，[刘遄](https://www.linuxprobe.com/)老师在培训时都推荐每位学生使用root管理员权限来学习Linux系统，等到工作时再根据生产环境决定使用哪个用户权限；这些仅与选择相关，而非技术性问题。  

另外，很多图书或培训机构的老师会讲到，Linux系统中的管理员就是root。这其实是错误的，Linux系统的管理员之所以是root，并不是因为它的名字叫root，而是因为该用户的身份号码即UID(User IDentification)的数值为0。在Linux系统中，UID就相当于身份证号码一样具有唯一性，因此可通过用户的UID值来判断用户身份。在RHEL 8系统中，用户身份有下面这些。  

**管理员UID为0**：系统的管理员用户。  

**系统用户UID为1～999**： Linux系统为了避免因某个服务程序出现漏洞而被黑客提权至整台服务器，默认服务程序会有独立的系统用户负责运行，进而有效控制被破坏范围。  

**普通用户UID从1000开始**：是由管理员创建的用于日常工作的用户。  

需要注意的是，UID是不能冲突的，而且管理员创建的普通用户的UID默认是从1000开始的(即使前面有闲置的号码)。  

为了方便管理属于同一组的用户，Linux系统中还引入了用户组的概念。通过使用用户组号码(GID，Group IDentification)，可以把多个用户加入到同一个组中，从而方便为组中的用户统一规划权限或指定任务。假设有一个公司中有多个部门，每个部门中又有很多员工，如果只想让员工访问本部门内的资源，则可以针对部门而非具体的员工来设置权限。例如，通过对技术部门设置权限，使得只有技术部门的员工可以访问公司的数据库信息等。  

另外，在Linux系统中创建每个用户时，将自动创建一个与其同名的基本用户组，而且这个基本用户组只有该用户一个人。如果该用户以后被归纳入其他用户组，则这个其他用户组称之为扩展用户组。一个用户只有一个基本用户组，但是可以有多个扩展用户组，从而满足日常的工作需要。  

**Tips**  

基本组就像是原生家庭，这是随创建账号(出生)就自动完成的；而扩展组则像工作单位，为了完成工作，就要加入到各个不同的群体中，这是需要手动添加的。  

**1. &nbsp;id命令**  

id命令用于显示用户详细信息，语法格式为：“id 用户名”。  

这是一个要在创建用户前仔细学习的命令，它能够简单轻便的查看到用户的基本信息，例如用户ID、基本组与扩展组GID，便于我们判别某个用户是否已经存在，以及查看到相关信息。  

查看一个名称为linuxprobe的用户信息：  

[root@linuxprobe \~]# id linuxprobe  

uid=1000(linuxprobe) gid=1000(linuxprobe) groups=1000(linuxprobe)  

**2. &nbsp;useradd命令**  

useradd命令用于创建新的用户账户，语法格式为：“useradd [参数] 用户名”。  

可以使用useradd命令创建用户账户。使用该命令创建用户账户时，默认的用户家目录会被存放在/home目录中，默认的[Shell](https://www.linuxcool.com/)解释器为/bin/bash，而且默认会创建一个与该用户同名的基本用户组。这些默认设置可以根据表5-1中的useradd命令参数自行修改。  

表5-1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; useradd命令中的参数以及作用  



| 参数 | 作用 |  
| --- | --- |  
| -d | 指定用户的家目录(默认为/home/username) |  
| -e | 账户的到期时间，格式为YYYY-MM-DD. |  
| -u | 指定该用户的默认UID |  
| -g | 指定一个初始的用户基本组(必须已存在) |  
| -G | 指定一个或多个扩展用户组 |  
| -N | 不创建与用户同名的基本用户组 |  
| -s | 指定该用户的默认Shell解释器 |  



创建一个名称为linuxcool的用户，并使用id命令确认信息：  

[root@linuxprobe \~]# useradd linuxcool  

[root@linuxprobe \~]# id linuxcool  

uid=1001(linuxcool) gid=1001(linuxcool) groups=1001(linuxcool)  

下面我们提高难度再创建一个普通用户并指定家目录的路径、用户的UID以及Shell解释器。在下面的命令中，请注意/sbin/nologin，它是终端解释器中的一员，与Bash解释器有着天壤之别。一旦用户的解释器被设置为nologin，则代表该用户不能登录到系统中：  

[root@linuxprobe \~]# useradd -d /home/linux -u 8888 -s /sbin/nologin linuxdown  

[root@linuxprobe \~]# id linuxdown  

uid=8888(linuxdown) gid=8888(linuxdown) groups=8888(linuxdown)  

**3. &nbsp;groupadd命令**  

groupadd命令用于创建新的用户组，语法格式为：“groupadd [参数] 群组名”。  

为了能够更加高效地指派系统中各个用户的权限，在工作中常常会把几个用户加入到同一个组里面，这样便可以针对一类用户统一安排权限。例如工作中成立一个部门组，有新的同事加入时就把他的账号添加到部门组中，权限自动就跟其他人一模一样了，省去了一系列繁琐的操作。  

创建用户组的步骤非常简单，例如使用如下命令创建一个用户组ronny：  

[root@linuxprobe \~]# groupadd ronny  

**4. &nbsp;usermod命令**  

usermod命令用于修改用户的属性，英文全称为：“user modify”，语法格式为：“ usermod [参数] 用户名”。  

前文曾反复强调，Linux系统中的一切都是文件，因此在系统中创建用户也就是修改配置文件的过程。用户的信息保存在/etc/passwd文件中，可以直接用文本编辑器来修改其中的用户参数项目，也可以用usermod命令修改已经创建的用户信息，诸如用户的UID、基本/扩展用户组、默认终端等。usermod命令的参数以及作用如表5-2所示。  

表5-2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; usermod命令中的参数以及作用  



| 参数 | 作用 |  
| --- | --- |  
| -c | 填写用户账户的备注信息 |  
| -d -m | 参数-m与参数-d连用，可重新指定用户的家目录并自动把旧的数据转移过去 |  
| -e | 账户的到期时间，格式为YYYY-MM-DD |  
| -g | 变更所属用户组 |  
| -G | 变更扩展用户组 |  
| -L | 锁定用户禁止其登录系统 |  
| -U | 解锁用户，允许其登录系统 |  
| -s | 变更默认终端 |  
| -u | 修改用户的UID |  



大家不要被这么多参数吓坏了，再来看一下账户linuxprobe的默认信息：  

[root@linuxprobe \~]# id linuxprobe  

uid=1000(linuxprobe) gid=1000(linuxprobe) groups=1000(linuxprobe)  

然后将用户linuxprobe加入到root用户组中，这样扩展组列表中则会出现root用户组的字样，而基本组不会受到影响：  

[root@linuxprobe&nbsp;\~]# usermod -G root linuxprobe  

[root@linuxprobe&nbsp;\~]# id linuxprobe  

uid=1000(linuxprobe) gid=1000(linuxprobe) groups=1000(linuxprobe),**0(root)**  

再来试试用-u参数修改linuxprobe用户的UID号码值：  

[root@linuxprobe&nbsp;\~]# usermod -u 8888 linuxprobe  

[root@linuxprobe&nbsp;\~]# id linuxprobe  

uid=**8888**(linuxprobe) gid=1000(linuxprobe) groups=1000(linuxprobe),0(root)  

除此之外，同学们最关心的肯定是如果把用户的解释器终端由默认的/bin/bash修改为/sbin/nologin后会有什么样的效果呢？那来试试吧：  

[root@linuxprobe \~]# usermod -s /sbin/nologin linuxprobe  

[root@linuxprobe \~]# su - linuxprobe  

This account is currently not available.  

效果很直观吧，将用户的终端设置成/sbin/nologin后马上就不能被登录了(切换身份也不行)，但这个用户依然可以被某个服务所调用，管理某个具体的服务。这样的好处是当骇客通过这个服务入侵成功，破坏的范围也仅仅局限于这个特定的服务，不能使用这个用户身份登录到整台服务器上，尽可能的把损失最小化。  

**5. &nbsp;passwd命令**  

passwd命令用于修改用户的密码、过期时间等信息，英文全称为：“password”，语法格式为：“ passwd [参数] 用户名”。  

普通用户只能使用passwd命令修改自己的系统密码，而root管理员则有权限修改其他所有人的密码。更酷的是，root管理员在Linux系统中修改自己或他人的密码时不需要验证旧密码，这一点特别方便。既然root管理员能够修改其他用户的密码，就表示完全拥有该用户的管理权限。passwd命令中可用的参数以及作用如表5-3所示。  

表5-3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; passwd命令中的参数以及作用  



| 参数 | 作用 |  
| --- | --- |  
| -l | 锁定用户，禁止其登录 |  
| -u | 解除锁定，允许用户登录 |  
| --stdin | 允许通过标准输入修改用户密码，如echo "NewPassWord" \| passwd --stdin Username |  
| -d | 使该用户可用空密码登录系统 |  
| -e | 强制用户在下次登录时修改密码 |  
| -S | 显示用户的密码是否被锁定，以及密码所采用的加密算法名称 |  



修改自己的密码只需要输入命令后敲击回车即可：  

[root@linuxprobe \~]# passwd  

Changing password for user root.  

New password: **此处输入密码值**  

Retype new password: **再次输入进行确认**  

passwd: all authentication tokens updated successfully.  

而修改其他人的密码，首先需要检查当前是否为root管理员权限，然后命令后指定要修改那位用户的名称：  

[root@linuxprobe \~]# passwd linuxprobe  

Changing password for user linuxprobe.  

New password:**此处输入密码值**  

Retype new password: **再次输入进行确认**  

passwd: all authentication tokens updated successfully.  

假设您有位同事正在度假，而且假期很长，那么可以使用passwd命令禁止该用户登录系统，等假期结束回归工作岗位时，再使用该命令允许用户登录系统，而不是将其删除。这样既保证了这段时间内系统的安全，也避免了频繁添加、删除用户带来的麻烦：  

[root@linuxprobe \~]# passwd -l linuxprobe  

Locking password for user linuxprobe.  

passwd: Success  

[root@linuxprobe \~]# passwd -S linuxprobe  

linuxprobe LK 1969-12-31 0 99999 7 -1 (**Password locked.**)  

需要解锁时记得也要用管理员的身份，否则普通用户如果有锁定权限的话，系统肯定会乱成一锅粥：  

[root@linuxprobe \~]# passwd -u linuxprobe  

Unlocking password for user linuxprobe.  

passwd: Success  

[root@linuxprobe \~]# passwd -S linuxprobe  

linuxprobe PS 1969-12-31 0 99999 7 -1 (**Password set, SHA512 crypt.**)  

**6. &nbsp;userdel命令**  

userdel命令用于删除已有的用户账户，英文全称为：“user delete”，语法格式为：“ userdel [参数] 用户名”。  

如果确认某位用户后续不再会登录到系统中，则可以通过userdel命令删除该用户的所有信息。在执行删除操作时，该用户的家目录默认会保留下来，此时可以使用-r参数将其删除。userdel命令的参数以及作用如表5-4所示。  

表5-4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; userdel命令中的参数以及作用  



| 参数 | 作用 |  
| --- | --- |  
| -f | 强制删除用户 |  
| -r | 同时删除用户及用户家目录 |  



正常情况下删除一个用户时会建议保留他的家目录数据，避免有什么重要的数据被误删除，所以不用加参数，写清要删除的用户名称就行：  

[root@linuxprobe \~]# userdel linuxprobe  

[root@linuxprobe \~]# id linuxprobe  

id: linuxprobe: no such user  

此时该用户虽然被删除，但家目录数据会继续被存放在/home目录中，确认未来无需使用时再手动删除掉它：  

[root@linuxprobe \~]# cd /home  

[root@linuxprobe home]# ls  

linuxprobe linuxcool linuxdown  

[root@linuxprobe home]# rm -rf linuxprobe  

[root@linuxprobe home]# ls  

linuxcool linuxdown  

##### 5.2 文件权限与归属  

在Linux系统中，每个文件都有归属的所有者和所有组，并且规定了文件的所有者、所有组以及其他人对文件所拥有的读(r)、写(w)、执行(x)等权限。对于一般文件来说，权限比较容易理解：“可读”表示能够读取文件的实际内容；“可写”表示能够编辑、新增、修改、删除文件的实际内容；“可执行”则表示能够运行一个[脚本](https://www.linuxcool.com/)程序。但是，对于目录文件来说，理解其权限设置来就不那么容易了。很多资深Linux用户其实也没有真正搞明白。对目录文件来说，“可读”表示能够读取目录内的文件列表；“可写”表示能够在目录内新增、删除、重命名文件；而“可执行”则表示能够进入该目录。可以参考表格5-5，帮助同学们理解当文件和目录被设置rwx权限后，能够被执行的命令的区别：  

表5-5&nbsp; 读写执行权限对于文件与目录可执行命令的区别  

![](images/b2bcc4094b80055597f7a8750c8256c64026952ba7a443c5c99e34439c8f35e5.png)  

文件的读、写、执行权限英文全称分别是read、write、execute，可以简写为r、w、x，亦可分别用数字4、2、1来表示，文件所有者，所属组及其他用户权限之间无关联，如表5-6所示。  

表5-6&nbsp; &nbsp;文件权限的字符与数字表示  

![](images/edb79b45a62f61e41e2e885e9e446a280998108d33cd0f51e21bf13ef022f14e.png)  

文件权限的数字法表示基于字符(rwx)的权限计算而来，其目的是简化权限的表示方式。例如，若某个文件的权限为**7**则代表可读、可写、可执行(4+2+1)；若权限为6则代表可读、可写(4+2)。我们来看这样一个例子。现在有这样一个文件，其所有者拥有可读、可写、可执行的权限，其文件所属组拥有可读、可写的权限；而且其他人只有可读的权限。那么，这个文件的权限就是rwxrw-r--，数字法表示即为764。不过大家千万别再将这三个数字相加，计算出7+6+4=17的结果，这是小学的数学加减法，不是Linux系统的权限数字表示法，三者之间没有互通关系。  

以rw-r-x-w-权限为例进行讲解，要想转换成数字法，首先要进行各个位之上的数字替代，如图5-1所示。  

![](images/85711a115ca792f808457a1a6cbeb6fe3250e6042e37d50cefd95965431e6b6b.jpg)    
图5-1 字符与数字权限转换示意图  

减号是占位符，代表这里没有权限，数字法用0表示，也就是说rw-转换后是420，r-x转换后是401，-w-转换后是020，三组数字之间每组数字进行相加后得出652便是转换后的数字法权限。  

而数字法转回到字符权限相比来说就有些难度了，以652权限为例进行讲解。首先数字6是由4+2得到的，不可能是4+1+1，因为每个权限只能占一位，所以数字5则是4+1得到的，2便是本身，没有权限即是空值0，可以按照表5-6所示的格式填写进去后得到420401020这样一串数字。有了这些信息就好办了，如图5-2所示，把他们都转换回来。  

![](images/9992a58810f305b474004a11e9f032ed841620e7ce8c74a892d8197fb7b1ba61.jpg)    
图5-2 数字与字符权限转换示意图  

心中牢记——文件的所有者、所有组和其他人权限之间无关联，不要写成rrwwx----的样子，一定要把rwx权限位对应到正确的位置，写成rw-r-x-w-。  

Linux系统的文件权限相当复杂，但是用途很广泛，建议大家把它彻底搞清楚之后再学习下一节的内容。现在来练习一下。请各位读者分别计算数字表示法764、652、153、731所对应的字符表示法，然后再把rwxrw-r--、rw--w--wx、rw-r--r--转换成数字表示法。  

下面我们利用上文讲解的知识，一起分析图5-3中所示的文件信息。  

![](images/c37a593c119623c3f90bfc9b52985ba03c289373742bddfe05a4401302beaf66.jpg)    
图5-3 通过ls命令查看到的文件属性信息  

在图5-3中，包含了文件的类型、访问权限、所有者(属主)、所属组(属组)、占用的磁盘大小、最后修改时间和文件名称等信息。通过分析可知，该文件的类型为普通文件，所有者权限为可读、可写(rw-)，所属组权限为可读(r--)，除此以外的其他人也只有可读权限(r--)，文件的磁盘占用大小是34298字节，最近一次的修改时间为4月2日的凌晨23分，文件的名称为install.log。  

其中排在权限前面的减号(-)是文件类型，新手经常会把它跟无权限混淆。尽管在Linux系统中一切都是文件，但是不同的文件由于作用不同，因此类型也不尽相同，有一点点像Windows系统的后缀名。常见的文件类型包括有：普通文件(-)、目录文件(d)、链接文件(l)、管道文件(p)、块设备文件(b)以及字符设备文件(c)。  

普通文件的范围特别广泛，比如纯文本信息、服务配置信息、日志信息以及Shell[脚本](https://www.linuxcool.com/)等等都包含在内，所以几乎在每个目录下都能看到普通文件(-)和目录文件(d)的身影。块设备文件(b)和字符设备文件(c)一般是指硬件设备，比如鼠标、键盘、光驱、硬盘等等都是设备文件，主要集中在/dev/目录中最为常见，不过其实很少会对鼠标键盘进行硬件级别的管理吧\~  

##### 5.3 文件的特殊权限  

在复杂多变的生产环境中，单纯设置文件的rwx权限无法满足我们对安全和灵活性的需求，因此便有了SUID、SGID与SBIT的特殊权限位。这是一种对文件权限进行设置的特殊功能，可以与一般权限同时使用，以弥补一般权限不能实现的功能。  

下面具体解释这3个特殊权限位的功能以及用法。  

**1. &nbsp;SUID**  

SUID是一种对二进制程序进行设置的特殊权限，能够让二进制程序的执行者临时拥有属主的权限(仅对拥有执行权限的二进制程序有效)。例如，所有用户都可以执行passwd命令来修改自己的用户密码，而用户密码保存在/etc/shadow文件中。仔细查看这个文件就会发现它的默认权限是000，也就是说除了root管理员以外，所有用户都没有查看或编辑该文件的权限。但是，在使用passwd命令时如果加上SUID特殊权限位，就可让普通用户临时获得程序所有者的身份，把变更的密码信息写入到shadow文件中。这很像在古装剧中见到的手持尚方宝剑的钦差大臣，他手持的尚方宝剑代表的是皇上的权威，因此可以惩戒贪官，但这并不意味着他永久成为了皇上。因此这只是一种有条件的、临时的特殊权限授权方法。  

查看passwd命令属性时发现所有者的权限由rwx变成了rws，其中x改变成s就意味着该文件被赋予了SUID权限。另外有读者会好奇，那么如果原本的权限是rw-呢？如果原先权限位上没有x执行权限，那么被赋予特殊权限后将变成大写的S。  

[root@linuxprobe \~]# ls -l /etc/shadow  

**----------**. 1 root root 1312 Jul 21 05:08 /etc/shadow  

[root@linuxprobe \~]# ls -l /bin/passwd  

-rw**s**r-xr-x. 1 root root 34512 Aug 13 2018 /bin/passwd  

Tips  

醒目的红色提醒告诫着用户一定要小心这个权限，因为一旦某个命令文件被设置上了**SUID权**限，那么就意味着凡是执行的人都可以临时获取到更高的权限，千万不要设置到vim、cat、rm等命令上面。  

**2. &nbsp;SGID**  

**SGID特殊权限有两种应用场景，当对二进制程序进行设置时，能够让执行者临时获取到文件所有组的权限；而对目录进行设置时，则是让目录内新创建的文件自动继承该目录原有用户组的名称。**  

第一种功能是参考SUID而设计的，不同点在于执行程序的用户获取的不再是文件所有者的临时权限，而是获取到文件所属组的权限。举例来说，在早期的Linux系统中，/dev/kmem是一个字符设备文件，用于存储内核程序要访问的数据，权限为：  

**cr--r-----**&nbsp;&nbsp; 1 root system 2,&nbsp; 1 Feb 11 2017 &nbsp;kmem  

大家看出问题了吗？除了root管理员或属于system组成员外，所有用户都没有读取该文件的权限。由于在平时我们需要查看系统的进程状态，为了能够获取到进程的状态信息，可在用于查看系统进程状态的ps命令文件上增加SGID特殊权限位。查看ps命令文件的属性信息：  

-r-xr-**s**r-x&nbsp;&nbsp; 1 bin system 59346 Feb 11&nbsp;2017 &nbsp;ps  

这样一来，由于ps命令被增加了SGID特殊权限位，所以当用户执行该命令时，也就临时获取到了system用户组的权限，从而顺利地读取到了设备文件。  

前文提到，每个文件都有其归属的所有者和所属组，当创建或传送一个文件后，这个文件就会自动归属于执行这个操作的用户(即该用户是文件的所有者)。如果现在需要在一个部门内设置共享目录，让部门内的所有人员都能够读取目录中的内容，那么就可以创建部门共享目录后，在该目录上设置SGID特殊权限位。这样，部门内的任何人员在里面创建的任何文件都会归属于该目录的所属组，而不再是自己的基本用户组。此时，用到的就是SGID的第二个功能，即在某个目录中创建的文件自动继承该目录的用户组(只可以对目录进行设置)。  

[root@linuxprobe \~]# cd /tmp  

[root@linuxprobe tmp]# mkdir testdir  

[root@linuxprobe tmp]# ls -ald testdir  

drwxr-xr-x. 2 root root 6 Oct 27 23:44 testdir  

[root@linuxprobe tmp]# chmod -R 777 testdir  

[root@linuxprobe tmp]# chmod -R g+s testdir  

[root@linuxprobe tmp]# ls -ald testdir  

**drwxrwsrwx**. 2 root root 6 Oct 27 23:44 testdir  

在使用上述命令设置好目录的777权限(确保普通用户可以向其中写入文件)，并为该目录设置了SGID特殊权限位后，就可以切换至一个普通用户，然后尝试在该目录中创建文件，并查看新创建的文件是否会继承新创建的文件所在的目录的所属组名称：  

[root@linuxprobe tmp]# su - linuxprobe  

[linuxprobe@linuxprobe \~]\$ cd /tmp/testdir  

[linuxprobe@linuxprobe testdir]\$ echo "linuxprobe.com" &gt; test  

[linuxprobe@linuxprobe testdir]\$ ls -al test  

-rw-rw-r--. 1 linuxprobe **root** 15 Oct 27 23:47 test  

除了上面提到的SGID的这两个功能，再介绍两个与本小节内容相关的命令：chmod和chown。  

chmod命令用于设置文件的一般权限及特殊权限，英文全称为：“change mode”，语法格式为：“chmod [参数] 文件名”。  

这是一个与日常设置文件权限强相关的命令，例如要把一个文件的权限设置成其所有者可读可写可执行、所属组可读可写、其他人没有任何权限，则相应的字符法表示为rwxrw----，其对应的数字法表示为760。  

[root@linuxprobe \~]# ls -l anaconda-ks.cfg  

-rw-------. 1 root root 1407 Jul 21 05:09 anaconda-ks.cfg  

[root@linuxprobe \~]# chmod 760 anaconda-ks.cfg  

[root@linuxprobe \~]# ls -l anaconda-ks.cfg  

-rwxrw----. 1 root root 1407 Jul 21 05:09 anaconda-ks.cfg  

chown命令用于设置文件的所有者和所有组，英文全称为：“change own”，语法格式为：“chown 所有者:所有组 文件名”。  

chmod和chown命令是用于修改文件属性和权限的最常用命令，它们还有一个特别的共性，就是针对目录进行操作时需要加上大写参数-R来表示递归操作，即对目录内所有的文件进行整体操作。  

使用“所有者:所有组”的格式轻松把刚刚那个文件的所属信息修改一下，变更后的效果如下：  

[root@linuxprobe \~]# chown linuxprobe:linuxprobe anaconda-ks.cfg  

[root@linuxprobe \~]# ls -l anaconda-ks.cfg  

-rwxrw----. 1 **linuxprobe linuxprobe** 1407 Jul 21 05:09 anaconda-ks.cfg  

**3. &nbsp;SBIT**  

现在，大学里的很多老师都要求学生将作业上传到服务器的特定共享目录中，但总是有几个“破坏分子”喜欢删除其他同学的作业，这时就要设置SBIT(Sticky Bit)特殊权限位了(也可以称之为特殊权限位之粘滞位)。SBIT特殊权限位可确保用户只能删除自己的文件，而不能删除其他用户的文件。换句话说，当对某个目录设置了SBIT粘滞位权限后，那么该目录中的文件就只能被其所有者执行删除操作了。  

最初不知道是哪位非资深技术人员将Sticky Bit直译成了“粘滞位”，刘遄老师建议将其称为“保护位”，这既好记，又能立刻让人了解它的作用。RHEL 8系统中的/tmp作为一个共享文件的目录，默认已经设置了SBIT特殊权限位，因此除非是该目录的所有者，否则无法删除这里面的文件。  

与前面所讲的SUID和SGID权限显示方法不同，当目录被设置SBIT特殊权限位后，文件的其他人权限部分的x执行权限就会被替换成t或者T，原本有x执行权限则会写成t，原本没有x执行权限则会被写成T。  

/tmp目录上的SBIT权限默认已经存在，体现为“其他用户”权限字段的权限变为rwt：  

[root@linuxprobe \~]# ls -ald /tmp  

drwxrwx**rwt**. 17 root root 4096 Oct 28 00:29 /tmp  

其实，文件能否被删除并不取决于自身的权限，而是看其所在目录是否有写入权限(其原理会在下个章节讲到)。为了避免现在很多读者不放心，所以下面的命令还是赋予了这个test文件最大的777权限(rwxrwxrwx)：  

[root@linuxprobe \~]# cd /tmp  

[root@linuxprobe tmp]# echo "Welcome to linuxprobe.com" &gt; test  

[root@linuxprobe tmp]# chmod 777 test  

[root@linuxprobe tmp]# ls -al test  

-rwxrwxrwx. 1 root root 26 Oct 29 14:29 test  

随后，切换到一个普通用户身份下，尝试删除这个其他人创建的文件就会发现，即便读、写、执行权限全开，但是由于SBIT特殊权限位的缘故，依然无法删除该文件：  

[root@linuxprobe tmp]# su - linuxprobe  

[linuxprobe@linuxprobe \~]\$ cd /tmp  

[linuxprobe@linuxprobe tmp]\$ rm -f test  

rm: cannot remove 'test': Operation not permitted  

工作中对特殊权限善加使用，能够实现很多巧妙的功能，chmod命令设置特殊权限时的参数如表5-7所示。  

表5-7&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; SUID、SGID、SBIT特殊权限的设置参数  



| 参数 | 作用 |  
| --- | --- |  
| u+s | 设置SUID权限 |  
| u-s | 取消SUID权限 |  
| g+s | 设置SGID权限 |  
| g-s | 取消SGID权限 |  
| o+t | 设置SBIT权限 |  
| o-t | 取消SBIT权限 |  



切换回root管理员的身份下，在家目录中创建一个名为linux的新目录，随后设置上SBIT权限吧：  

[linuxprobe@linuxprobe tmp]\$ exit  

Logout  

[root@linuxprobe tmp]# cd \~  

[root@linuxprobe \~]# mkdir linux  

[root@linuxprobe \~]# chmod -R o+t linux/  

[root@linuxprobe \~]# ls -ld linux/  

drwxr-xr-t. 2 root root 6 Feb 11 19:34 linux/  

上面的o+t参数是在一般权限已经设置完毕的前提下，又新增了一项特殊权限，那如果我们想一般权限和特殊权限一起设置，有什么高效率的方法呢？  

其实SUID、SGID与SBIT也有对应的数字法表示，分别即是4、2、1。也就是说777还不是最大权限，满权限应该是7777，第一个数字代表的是特殊权限位。既然知道了数字表示法是由“特殊权限+一般权限”构成的，那就以上面linux目录的权限为例为同学们梳理下计算方法吧。  

在“rwxr-xr-t”权限中，最后一位是t，代表该文件的一般权限为“rwxr-xr-x”，并带有SBIT特殊权限。对于读(r)、写(w)、执行(x)权限的数字计算方法大家应该很熟悉了——即755，而SBIT特殊权限位是1，合并后结果为1755。  

再增加点难度，如果权限是“rwsrwSr--”呢？首先不要慌，看到大写S代表原先没有执行权限，因此一般权限为“rwxrw-r--”，数字法计算后结果是764。带有的SUID和SGID特殊权限数字法表示是4和2，心算得出结果是6，合并后结果为6764。这个示例确实难度高一些，读者们可以参考学习图5-4的计算过程，搞明白了再往下看。  

![](images/57d4cd80a966b12f975839fbb34d911e3b6c4f88da6cd822deae50388490a5ba.jpg)    
图5-4 权限的字符表示法转数字表示法  

将数字法转换成回字符法难度略微高一些，以5537为例为大家讲解。首先特殊权限的5是由4+1组成的，意味着是有SUID和SBIT。SUID和SGID的写法是原先有执行权限则是小写s，如果没有执行权限则是大写S，而SBIT的写法则是原先有执行权限是小写t，没有执行权限是大写T。一般权限的537进行字符转换后应为“r-x-wxrwx”，然后在此基础上增加SUID和SGID特殊权限，合并后结果是“r-s-wxrwt”。可以参考图5-5所示的计算过程来学习理解。  

![](images/565f81f7a9d280a6d57af922b01ba9704f2f2fe1839994157705208f8a8ba493.jpg)    
图5-5 权限的数字表示法转字符标识法  

Tips  

Linux系统中文件的权限位真像北京的房价，寸土寸金，一个占位竟能有这么多含义，工作中一定要小心谨慎。  

**出现问题?大胆提问!**  

因读者们硬件不同或操作错误都可能导致实验配置出错，请耐心再仔细看看操作步骤吧，不要气馁\~  

Linux技术交流学习请加读者群(**推荐**)：[https://www.linuxprobe.com/club](https://www.linuxprobe.com/club)  

\*本群特色：确保每一位群友都是《Linux就该这么学》的读者，答疑更有针对性，不定期领取定制礼品。  

##### 5.4 文件的隐藏属性  

Linux系统中的文件除了具备一般权限和特殊权限之外，还有一种隐藏权限，即被隐藏起来的权限，默认情况下不能直接被用户发觉。有用户曾经在生产环境和RHCE考试题目中碰到过明明权限充足但却无法删除某个文件的情况，或者仅能在日志文件中追加内容而不能修改或删除内容，这在一定程度上阻止了黑客篡改系统日志的图谋，因此这种“奇怪”的文件也保障了Linux系统的安全性。  

既然叫隐藏权限了，那肯定不能用常规的ls命令就让我们看到它的真面目，专用的设置命令是chattr，专用的查看命令是lsattr。  

**1. &nbsp;chattr命令**  

**chattr命令用于设置文件的隐藏权限，英文全称为：“change attributes”，语法格式为：“chattr [参数] 文件名称”。**  

如果想要把某个隐藏功能添加到文件上，则需要在命令后面追加“+参数”，如果想要把某个隐藏功能移出文件，则需要追加“-参数”。chattr命令中可供选择的隐藏权限参数非常丰富，具体如表5-8所示。  

表5-8&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; chattr命令中的参数及其作用  



| 参数 | 作用 |  
| --- | --- |  
| i | 无法对文件进行修改；若对目录设置了该参数，则仅能修改其中的子文件内容而不能新建或删除文件 |  
| a | 仅允许补充(追加)内容，无法覆盖/删除内容(Append Only) |  
| S | 文件内容在变更后立即同步到硬盘(sync) |  
| s | 彻底从硬盘中删除，不可恢复(用0填充原文件所在硬盘区域) |  
| A | 不再修改这个文件或目录的最后访问时间(atime) |  
| b | 不再修改文件或目录的存取时间 |  
| D | 检查压缩文件中的错误 |  
| d | 使用dump命令备份时忽略本文件/目录 |  
| c | 默认将文件或目录进行压缩 |  
| u | 当删除该文件后依然保留其在硬盘中的数据，方便日后恢复 |  
| t | 让文件系统支持尾部合并(tail-merging) |  
| x | 可以直接访问压缩文件中的内容 |  



为了让读者能够更好地见识隐藏权限的效果，我们先来创建一个普通文件，然后立即尝试删除(这个操作肯定会成功)：  

[root@linuxprobe \~]# echo "for Test" &gt; linuxprobe  

[root@linuxprobe \~]# rm linuxprobe  

rm: remove regular file ‘linuxprobe’? y  

实践是检验真理的唯一标准。如果您没有亲眼见证过隐藏权限强大功能的美妙，就一定不会相信原来Linux系统会如此安全。接下来再次新建一个普通文件，并为其设置不允许删除与覆盖(+a参数)权限，然后再尝试将这个文件删除：  

[root@linuxprobe \~]# echo "for Test" &gt; linuxprobe  

[root@linuxprobe \~]# chattr +a linuxprobe  

[root@linuxprobe \~]# rm linuxprobe  

rm: remove regular file ‘linuxprobe’? y  

rm: cannot remove ‘linuxprobe’: Operation not permitted  

可见，上述操作失败了。  

**2. &nbsp;lsattr命令**  

lsattr命令用于查看文件的隐藏权限，英文全称为：“list attributes”，语法格式为：“lsattr [参数] 文件名称”。  

在Linux系统中，文件的隐藏权限必须使用lsattr命令来查看，平时使用的ls之类的命令则看不出端倪：  

[root@linuxprobe \~]# ls -al linuxprobe  

-rw-r--r--. 1 root root 9 Feb 12 11:42 linuxprobe  

一旦使用lsattr命令后，文件上被赋予的隐藏权限马上就会原形毕露：  

[root@linuxprobe \~]# lsattr linuxprobe  

-----**a**---------- linuxprobe  

此时按照显示的隐藏权限的类型(字母)，使用chattr命令将其去掉：  

[root@linuxprobe \~]# chattr -a linuxprobe  

[root@linuxprobe \~]# lsattr linuxprobe  

---------------- linuxprobe  

[root@linuxprobe \~]# rm linuxprobe  

rm: remove regular file ‘linuxprobe’? y  

一般我们会将-a参数设置到日志文件(/var/log/messages)上面，这样在不影响系统正常写入日志的前提下，还可以防止骇客清理自己的作案证据。如果希望彻底的保护起某个文件，不允许任何人修改和删除它的话，不妨加上-i参数试试，效果特别好。  

在热映美剧《越狱》的第一季中，主人公迈克尔·斯科菲尔德(Scofield)把装有越狱计划的硬盘开窗扔进了湖中，结果在第二季被警探打捞出来恢复了数据，又有了第二、第三、第四、第五季……他和哥哥的逃亡故事。所以想彻底删除某个文件时，可以使用-s参数来保证其被删除后不可恢复，文件的硬盘数据会被用零块重新填充，那就更保险了。  

##### 5.5&nbsp;文件访问控制列表  

不知道大家是否发现，前文讲解的一般权限、特殊权限、隐藏权限其实有一个共性--**权限是针对某一类用户设置的**，能够对很多人同时生效。如果希望对某个指定的用户进行单独的权限控制，就需要用到文件的访问控制列表(FACL，File Access Control Lists)了。通俗来讲，基于普通文件或目录设置ACL访问控制其实就是针对指定的用户或用户组设置文件或目录的操作权限，更加精准的派发权限。另外，如果针对某个目录设置了ACL，则目录中的文件会继承其权限；若针对文件设置了ACL，则文件不再继承其所在目录的权限。  

为了更直观地看到ACL对文件权限控制的强大效果，我们先切换到普通用户，然后尝试进入root管理员的家目录中。在没有针对普通用户对root管理员的家目录设置ACL之前，其执行结果如下所示：  

[root@linuxprobe \~]# su - linuxprobe  

[linuxprobe@linuxprobe \~]\$ cd /root  

-bash: cd: /root: **Permission denied**  

[linuxprobe@linuxprobe root]\$ exit  

**1. &nbsp;setfacl命令**  

setfacl命令用于管理文件的ACL权限规则，英文全称为：“set files ACL”，语法格式为：“ setfacl [参数] 文件名称”。  

ACL权限提供的是在所有者、所属组、其他人的读/写/执行权限之外的特殊权限控制，使用setfacl命令可以针对单一用户或用户组、单一文件或目录来进行读/写/执行权限的控制。其中，针对目录文件需要使用-R递归参数；针对普通文件则使用-m参数；如果想要删除某个文件的ACL，则可以使用-b参数。setfacl命令的常用参数如表5-9所示：  

表5-9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; setfacl命令中的参数以及作用  



| 参数 | 作用 |  
| --- | --- |  
| -m | 修改权限 |  
| -M | 从文件中读取权限 |  
| -x | 删除某个权限 |  
| -b | 删除全部权限 |  
| -R | 递归子目录 |  



例如我们原本是无法进入到/root目录中的，现在给这位普通用户单独设置下权限吧：  

[root@linuxprobe \~]# setfacl -Rm u:linuxprobe:rwx /root  

随后再切换到这位普通用户的身份下，就能正常进入了呢：  

[root@linuxprobe \~]# su - linuxprobe  

[linuxprobe@linuxprobe \~]\$ cd /root  

[linuxprobe@linuxprobe root]\$ ls  

anaconda-ks.cfg  Documents  initial-setup-ks.cfg  Pictures  Templates  

Desktop          Downloads  Music                 Public    Videos  

[linuxprobe@linuxprobe root]\$ exit  

是不是觉得效果很酷呢？但是现在有这样一个小问题—怎么去查看文件上有那些ACL呢？常用的ls命令是看不到ACL表信息的，但是却可以看到文件的权限最后一个点(**.**)变成了加号(**+**),这就意味着该文件已经设置了ACL了。现在大家是不是感觉学得越多，越不敢说自己精通Linux系统了吧？就这么一个不起眼的点(.)，竟然还表示这么一种重要的权限。  

[root@linuxprobe \~]# ls -ld /root  

dr-xrwx---**+** 14 root root 4096 May 4 2020 /root  

**2. &nbsp;getfacl命令**  

getfacl命令用于查看文件的ACL权限规则，英文全称为：“get files ACL”，语法格式为：“ getfacl [参数] 文件名称”。  

getfacl命令用于显示文件上设置的ACL信息，格式为“getfacl 文件名称”。Linux系统中的命令就是这么又可爱又好记。想要设置ACL，用的是setfacl命令；要想查看ACL，则用的是getfacl命令。下面使用getfacl命令显示在root管理员家目录上设置的所有ACL信息。  

[root@linuxprobe \~]# getfacl /root  

ggetfacl: Removing leading '/' from absolute path names  

\# file: root  

\# owner: root  

\# group: root  

user::r-x  

**user:linuxprobe:rwx**  

group::r-x  

mask::rwx  

other::---  

ACL权限还可以针对某个用户组来设置，例如允许某个组的用户都可以读写/etc/fstab个文件：  

[root@linuxprobe \~]# setfacl -m g:linuxprobe:rw /etc/fstab  

[root@linuxprobe \~]# getfacl /etc/fstab  

getfacl: Removing leading '/' from absolute path names  

\# file: etc/fstab  

\# owner: root  

\# group: root  

user::rw-  

group::r--  

**group:linuxprobe:rw-**  

mask::rw-  

other::r--  

设置错了想删除？没问题！清空所有ACL权限用-b参数，指定删除某一条权限就用-x参数：  

[root@linuxprobe \~]# setfacl -x g:linuxprobe /etc/fstab  

[root@linuxprobe \~]# getfacl /etc/fstab  

getfacl: Removing leading '/' from absolute path names  

\# file: etc/fstab  

\# owner: root  

\# group: root  

user::rw-  

group::r--  

mask::r--  

other::r--  

对于ACL权限的设置都是立即且永久生效的，不需要再编辑什么配置文件，这点特别方便\~但是也有个安全隐患，如果我们不小心设置错了权限怎么办？就会覆盖掉文件原始的权限信息，并且永远都找不回来了。  

**操作前备份一下，总是好的习惯。**  

例如将/home目录上的ACL权限备份一份，要用-R递归参数，这样不仅能够把目录本身的权限备份了，里面的文件权限也都能自动备份，另再外加上第3章节学习过的输出重定向操作就可以实现：  

[root@linuxprobe \~]# getfacl -R /home &gt; backup.acl  

getfacl: Removing leading '/' from absolute path names  

[root@linuxprobe \~]# ls  

anaconda-ks.cfg  Desktop    Downloads             Music     Public     Videos  

**backup.acl**       Documents  initial-setup-ks.cfg  Pictures  Templates  

ACL权限的恢复也很简单，使用的是“--restore”参数，由于备份时已经指定了是对/home目录进行的操作，所以不需要写对应的目录名称，它能够自动找到要恢复的对象：  

[root@linuxprobe /]# setfacl --restore backup.acl  

##### 5.6 su命令与sudo服务  

各位读者在实验环境中很少遇到安全问题，并且为了避免因权限因素导致配置服务失败，从而建议使用root管理员来学习本书，但是在生产环境中还是要对安全多一份敬畏之心，不要用root管理员去做所有事情。因为一旦执行了错误的命令，可能会直接导致系统崩溃，这样一来，不但客户指责、领导批评，没准奖金也会鸡飞蛋打。但转头一想，尽管Linux系统为了安全性考虑，使得许多系统命令和服务只能被root管理员来使用，但是这也让普通用户受到了更多的权限束缚，从而导致无法顺利完成特定的工作任务。  

su命令可以解决切换用户身份的需求，使得当前用户在不退出登录的情况下，顺畅地切换到其他用户，比如从root管理员切换至普通用户：  

[root@linuxprobe \~]# su - linuxprobe  

[linuxprobe@linuxprobe \~]\$ id  

uid=1000(linuxprobe) gid=1000(linuxprobe) groups=1000(linuxprobe) context=unconfined\_u:unconfined\_r:unconfined\_t:s0-s0:c0.c1023  

细心的读者一定会发现，上面的su命令与用户名之间有一个减号(-)，这意味着完全切换到新的用户，即把环境变量信息也变更为新用户的相应信息，而不是保留原始的信息。强烈建议在切换用户身份时添加这个减号(-)。  

另外，当从root管理员切换到普通用户时是不需要密码验证的，而从普通用户切换成root管理员就需要进行密码验证了；这也是一个必要的安全检查：  

[linuxprobe@linuxprobe \~]\$ su - root  

Password: **此处输入管理员密码**  

尽管像上面这样使用su命令后，普通用户可以完全切换到root管理员身份来完成相应工作，但这将暴露root管理员的密码，从而增大了系统密码被黑客获取的几率；这并不是最安全的方案。  

刘遄老师接下来将介绍如何使用sudo命令把特定命令的执行权限赋予给指定用户，这样既可保证普通用户能够完成特定的工作，也可以避免泄露root管理员密码。我们要做的就是合理配置sudo服务，以便兼顾系统的安全性和用户的便捷性。  

Tips  

**授权原则：** 在保证普通用户完成相应工作的前提下，尽可能少地赋予额外的权限。  

sudo命令用于给普通用户提供额外的权限，语法格式为：“ sudo [参数] 用户名”。  

使用sudo命令可以给普通用户提供额外的权限来完成原本只有root管理员才能完成的任务。可以限制用户执行指定的命令、记录用户执行过的每一条命令、集中的管理用户与权限(/etc/sudoers)以及验证密码后一段时间内免验证的方便措施。常见的sudo命令可用参数如表5-10所示：  

表5-10&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sudo命令中的可用参数以及作用  



| 参数 | 作用 |  
| --- | --- |  
| -h | 列出帮助信息 |  
| -l | 列出当前用户可执行的命令 |  
| -u 用户名或UID值 | 以指定的用户身份执行命令 |  
| -k | 清空密码的有效时间，下次执行sudo时需要再次进行密码验证 |  
| -b | 在后台执行指定的命令 |  
| -p | 更改询问密码的提示语 |  



当然，如果担心直接修改配置文件会出现问题，则可以使用sudo命令提供的visudo命令来配置用户权限。  

visudo命令用于编辑配置用户sudo权限文件，语法格式为：“ visudo [参数]”。  

这是一条会自动调用vi编辑器来配置/etc/sudoers权限文件的命令，能够解决多个用户同时修改权限而导致的冲突问题，不仅如此，visudo命令还可以对配置文件内的参数进行语法检查，在发现参数错误时进行报错提醒，比用户直接修改文件更友好、安全、方便。  

**&gt;&gt;&gt; /etc/sudoers: syntax error near line 1 &lt;&lt;&lt;**  

What now?  

Options are:  

(e)dit sudoers file again  

e(x)it without saving changes to sudoers file  

(Q)uit and save changes to sudoers file (DANGER!)  

使用visudo命令配置权限文件时，其操作方法与Vim编辑器中用到的方法完全一致，因此在编写完成后记得在末行模式下保存并退出。配置权限文件时，按照下面的格式将第101行(大约)填写上指定的信息：  

<strong><u>谁可以使用&nbsp; 允许使用的主机=(以谁的身份)&nbsp; 可执行命令的列表</u></strong>  

**谁可以使用：** 稍后要为那位用户进行命令授权。  

**允许使用的主机：** 可以填写ALL代表不限制来源主机，亦可填写如192.168.10.0/24的网段限制来源地址，只有从允许网段登录时才能使用sudo命令。  

**以谁的身份：** 可以填写ALL代表系统最高权限，也可以是另外一位用户的名字。  

**可执行命令的列表：** 可以填写ALL代表不限制命令的列表，亦可填写如/usr/bin/cat的文件名称来限制命令列表，多个命令文件之间用逗号(,)间隔。  

在Linux系统中配置服务文件时，虽然没有硬性规定，但从经验来讲新增的参数位置不建议太靠上，避免服务一些必要的功能没加载完成时，我们填写的新参数不被执行成功。一般会在配置文件中找一下相似的参数，然后在相邻位置进行新的修改，或者选择文件的中下部位置。  

[root@linuxprobe \~]# visudo  

99 ## Allow root to run any commands anywhere  

100 root ALL=(ALL) ALL  

**101 linuxprobe ALL=(ALL) ALL**  

在填写完毕后记得要先保存再退出，然后切换至指定的普通用户身份，此时就可以用sudo -l命令查看到所有可执行的命令了(下面的命令中，验证的是该普通用户的密码，而不是root管理员的密码，请读者不要搞混了)：  

[root@linuxprobe \~]# su - linuxprobe  

[linuxprobe@linuxprobe \~]\$ sudo -l  

We trust you have received the usual lecture from the local System  

Administrator. It usually boils down to these three things:  

#1) Respect the privacy of others.  

#2) Think before you type.  

#3) With great power comes great responsibility.  

[sudo] password for linuxprobe: **此处输入linuxprobe用户的密码**  

Matching Defaults entries for linuxprobe on localhost:  

!visiblepw, always\_set\_home, match\_group\_by\_gid, always\_query\_group\_plugin,  

env\_reset, env\_keep="COLORS DISPLAY HOSTNAME HISTSIZE KDEDIR LS\_COLORS",  

env\_keep+="MAIL PS1 PS2 QTDIR USERNAME LANG LC\_ADDRESS LC\_CTYPE",  

env\_keep+="LC\_COLLATE LC\_IDENTIFICATION LC\_MEASUREMENT LC\_MESSAGES",  

env\_keep+="LC\_MONETARY LC\_NAME LC\_NUMERIC LC\_PAPER LC\_TELEPHONE",  

env\_keep+="LC\_TIME LC\_ALL LANGUAGE LINGUAS \_XKB\_CHARSET XAUTHORITY",  

secure\_path=/sbin\:/bin\:/usr/sbin\:/usr/bin  

User linuxprobe may run the following commands on localhost:  

**(ALL) ALL**  

接下来是见证奇迹的时刻！作为一名普通用户，是肯定不能看到root管理员的家目录(/root)中的文件信息的，但是，只需要在想执行的命令前面加上sudo命令就行了：  

[linuxprobe@linuxprobe \~]\$ ls /root  

ls: cannot open directory '/root': Permission denied  

[linuxprobe@linuxprobe \~]\$ sudo ls /root  

anaconda-ks.cfg  Documents  initial-setup-ks.cfg  Pictures  Templates  

Desktop		 Downloads  Music		  Public    Videos  

效果立竿见影！但是考虑到生产环境中不允许某个普通用户拥有整个系统中所有命令的最高执行权(这也不符合前文提到的权限赋予原则，即尽可能少地赋予权限)，因此ALL参数就有些不合适了。因此只能赋予普通用户具体的命令以满足工作需求，这也受到了必要的权限约束。如果需要让某个用户只能使用root管理员的身份执行指定的命令，切记一定要给出该命令的绝对路径，否则系统会识别不出来，这时可以先使用whereis命令找出命令所对应的保存路径：  

[linuxprobe@linuxprobe \~]\$ exit  

logout  

[root@linuxprobe \~]# whereis cat  

cat: **/usr/bin/cat** /usr/share/man/man1/cat.1.gz /usr/share/man/man1p/cat.1p.gz  

[root@linuxprobe \~]# whereis reboot  

reboot: **/usr/sbin/reboot** /usr/share/man/man2/reboot.2.gz /usr/share/man/man8/reboot.8.gz  

然后使用visudo命令继续编辑权限文件，将原先101行所新增的参数作如下修改，多个命令之间用逗号(,)间隔。  

[root@linuxprobe \~]# visudo  

99 ## Allow root to run any commands anywhere  

100 root ALL=(ALL) ALL  

101 linuxprobe ALL=(ALL) **/usr/bin/cat,/usr/sbin/reboot**  

在编辑好后依然是先保存再退出。再次切换到指定的普通用户，然后尝试正常查看某个系统文件的内容，此时系统提示没有权限(Permission denied)。再使用sudo命令就能顺利地查看文件内容了：  

[root@linuxprobe \~]# su - linuxprobe  

[linuxprobe@linuxprobe \~]\$ cat /etc/shadow  

cat: /etc/shadow: Permission denied  

[linuxprobe@linuxprobe \~]\$ sudo cat /etc/shadow  

[sudo] password for linuxprobe: **此处输入linuxprobe用户的密码**  

root:\$6\$tTbuw5DkOPYqq.vI\$RMk9FCGHoJOq2qAPRURTQm.Qok2nN3yFn/i4f/falVGgGND9XoiYFbrxDn16WWiziaSJ0/cR06U66ipEoGLPJ.::0:99999:7:::  

bin:\*:17784:0:99999:7:::  

daemon:\*:17784:0:99999:7:::  

adm:\*:17784:0:99999:7:::  

lp:\*:17784:0:99999:7:::  

sync:\*:17784:0:99999:7:::  

shutdown:\*:17784:0:99999:7:::  

halt:\*:17784:0:99999:7:::  

………………省略部分输出信息………………  

[linuxprobe@linuxprobe \~]\$ exit  

logout  

大家千万不要以为到这里就结束了，刘遄老师还有更压箱底的宝贝。不知大家是否发觉在每次执行sudo命令后都会要求验证一下密码。虽然这个密码就是当前登录用户的密码，但是每次执行sudo命令都要输入一次密码其实也挺麻烦的，这时可以添加NOPASSWD参数，使得用户下次再执行sudo命令时就不用密码验证啦\~  

[root@linuxprobe \~]# visudo  

99 ## Allow root to run any commands anywhere  

100 root ALL=(ALL) ALL  

101 linuxprobe ALL=(ALL) **NOPASSWD:**/usr/bin/cat,/usr/sbin/reboot  

这样，当切换到普通用户后再执行命令时，就不用再频繁地验证密码了，我们在日常工作中也就痛快至极了。  

[root@linuxprobe \~]# su - linuxprobe  

[linuxprobe@linuxprobe \~]\$ reboot  

User root is logged in on tty2.  

Please retry operation after closing inhibitors and logging out other users.  

Alternatively, ignore inhibitors and users with 'systemctl reboot -i'.  

[linuxprobe@linuxprobe \~]\$ sudo reboot  

同学们请细心留意上面的用户身份变换，visudo命令只有root管理员才可以执行，普通用户使用会提示权限不足。  

## 六、用户与群组,切换用户,登录  

### su切换用户  

**su [options] [LOGIN]**  

options:  

-c&lt;指令&gt;或--command=&lt;指令&gt;：执行完指定的指令后，即恢复原来的身份；  

-f或--fast：适用于csh与tsch，使shell不用去读取启动文件；  

-l或--login：改变身份时，也同时变更工作目录，以及HOME,SHELL,USER,logname。此外，也会变更PATH变量；  

-m,-p或--preserve-environment：变更身份时，不要变更环境变量；  

-s<shell>或--shell=<shell>：指定要执行的shell；  

--help：显示帮助；  

--version；显示版本信息。  

LOGIN: 要切换身份的目标用户名。  

su全称是switch user，意思就是切换用户的功能。  

su命令用于切换当前用户身份到其他用户身份，变更时须输入所要变更的用户帐号与密码。  

\$ su -c ls root  //变更帐号为root并在执行ls指令后退出变回原使用者  

\$ su root -f  //变更帐号为root并传入-f选项给新执行的shell  

\$ su -test  //变更帐号为test并改变工作目录至test的家目录  

\$ su username //切换为username用户  

在普通用户下,输入su [用户名],提示password: 输入用户的PASSWORD, 则切换至该用户。  

在root用户下,输入su [普通用户],则切换至普通用户。从root切换到变通用户不需要密码。  

#### 超级用户和普通用户切换  

切换用户的命令su username。  

从普通用户切换到超级用户，还可以使用命令sudo su，然后输入密码。  

在终端输入exit或logout或使用快捷方式ctrl+d，可以退回到原来用户。其实ctrl+d也是执行的exit命令。  

在切换用户时，如果想在切换用户之后使用新用户的工作环境，可以在su和username之间加-，如su - root。  

普通用户命令行提示符为\$，超级用户命令行提示符为#。  

当我们需要使用更高的权限去执行命令时，则需要先获取root权限。因此su 、su - 这样的命令也就诞生了。  

默认情况下su与su -都是切换成root用户。不同点的是，su切换用户却不切换工作环境，su -切换用户、并且切换工作环境。  

su的缺点造就了sudo的诞生  

由于用户通过 su root 命令直接获取root权限，从而造成用户的权限太大，也就可能给系统造成危险。  

为了既保证系统的安全又可以执行相应命令，sudo 也就以此诞生。  

sudo通过配置文件/etc/sudoers来限制用户的权限。怎么配置？参考sudo命令。  

### 1. sudo su与 sudo su -  

sudo su 切换root身份，**不携带**当前用户环境变量。  

sudo su - 切换root身份，**携带**当前用户环境变量。  

测试  

当前用户PATH环境变量  

![](images/09e1931986639e10ca544068af0671f3b6a8bf627a7b4d66198c0d5ddd80e3b8.png)  

使用 sudo su 切换root身份。没有携带当前用户的环境变量。  

![](images/4aa4d3f50b440bffb00f41ab360212cb1ee18f0bcf36e642775afdf5048837e6.png)  

使用 sudo su - 切换root身份。并携带当前用户的环境变量。  

![](images/3dc692db6e4fe6edc9438c216be69a58ff4246c7400a1cd341b1208b56a55dc9.png)  

### sudo,以其他身份来执行命令  

\$ **sudo ls /root**  

PassWord:  

Desktop  

install.log  

install.log.syslog  

…  

**sudo命令**用来以其他身份来执行命令，预设的身份为root。  

在/etc/sudoers中设置了可执行sudo指令的用户。若其未经授权的用户企图使用sudo，则会发出警告的邮件给管理员。用户使用sudo时，必须先输入密码，之后有5分钟的有效期限，超过期限则必须重新输入密码。  

**sudo (选项) (参数)**  

**选项**  

-b：在后台执行指令；  

-h：显示帮助；  

-H：将HOME环境变量设为新身份的HOME环境变量；  

-k：结束密码的有效期限，也就是下次再执行sudo时便需要输入密码；。  

-l：列出目前用户可执行与无法执行的指令；  

-p：改变询问密码的提示符号；  

-s<shell>：执行指定的shell；  

-u&lt;用户&gt;：以指定的用户作为新的身份。若不加上此参数，则预设以root作为新的身份；  

-v：延长密码有效期限5分钟；  

-V ：显示版本信息。  

**参数**  

参数为需要运行的指令和对应的参数。  

例子  

\$ sudo find . ! -name '\*.avi' -exec rm -f \\{\\} \\;  

\$ sudo head -5 /etc/shadow  

要想以非root用户身份来运行命令，必须使用-u选项来指定想要作为的用户；否则的话，sudo会默认为root用户，比如要想以fred身份来执行ls命令，就应该这样：  

\$ sudo -u fred ls /home/fred  

su：super-user，切换用户。  

sudo：super-user do，su+do。临时切换用户，然后再do。让当前用户暂时以其他用户的身份执行命令。  

sudo 执行命令的流程是当前用户切换到root(或其它指定切换到的用户)，然后以root(或其它指定的切换到的用户)身份执行命令，执行完成后，直接退回到当前用户。  

sudo ：暂时切换到超级用户模式以执行超级用户权限，提示输入密码时该密码为当前用户的密码，而不是超级账户的密码。不过有时间限制，Ubuntu默认为一次时长15分钟。  

su ：切换到某某用户模式，提示输入密码时该密码为切换后账户的密码，用法为“su 账户名称”。如果后面不加账户时系统默认为root账户，密码也为超级账户的密码。没有时间限制。  

sudo -i ：为了频繁的执行某些只有超级用户才能执行的权限，而不用每次输入密码，可以使用该命令。提示输入密码时该密码为当前账户的密码。没有时间限制。执行该命令后提示符变为“#”而不是“\$”。想退回普通账户时可以执行“exit”或“logout” 。  

sudo是linux下常用的允许普通用户使用超级用户权限的工具，允许系统管理员让普通用户执行一些或者全部的root命令，如halt，reboot，su等等。这样不仅减少了root用户的登陆和管理时间，同样也提高了安全性。sudo不是对shell的一个代替，它是面向每个命令的。  

它的特性主要有这样几点：  

1、sudo能够限制用户只在某台主机上运行某些命令。  

2、sudo提供了丰富的日志，详细地记录了每个用户干了什么。它能够将日志传到中心主机或者日志服务器。  

3、sudo使用时间戳文件--日志 来执行类似的“检票”系统。当用户调用sudo并且输入它的密码时，用户获得了一张存活期为5分钟的票(这个值可以在编译的时候改变)。  

4、sudo的配置文件是/etc/sudoers，属性必须为0440，它允许系统管理员集中的管理用户的使用权限和使用的主机。  

**配置sudo**  

配置sudo必须通过编辑/etc/sudoers文件，而且只有超级用户才可以修改它，还必须使用visudo编辑。之所以使用visudo有两个原因，一是它能够防止两个用户同时修改它；二是它也能进行有限的语法检查。所以，即使只有你一个超级用户，你也最好用visudo来检查一下语法。  

visudo默认的是在[vi](http://man.linuxde.net/vi)里打开配置文件，用vi来修改文件。我们可以在编译时修改这个默认项。visudo不会擅自保存带有语法错误的配置文件，它会提示你出现的问题，并询问该如何处理，就像：  

&gt;&gt;&gt; sudoers file: syntax error, line 22 &lt;&lt;  

此时我们有三种选择：键入“e”是重新编辑，键入“x”是不保存退出，键入“Q”是退出并保存。如果真选择Q，那么sudo将不会再运行，直到错误被纠正。  

现在，我们一起来看一下神秘的配置文件，学一下如何编写它。让我们从一个简单的例子开始：让用户Foobar可以通过sudo执行所有root可执行的命令。以root身份用visudo打开配置文件，可以看到类似下面几行：  

\# Runas alias specification  

\# User privilege specificationroot    ALL=(ALL)ALL  

我们一看就明白个差不多了，root有所有权限，只要仿照现有root的例子就行，我们在下面加一行(最好用tab作为空白)：  

foobar ALL=(ALL)    ALL  

保存退出后，切换到foobar用户，我们用它的身份执行命令：  

[foobar@localhost \~]\$ ls /root  

ls: /root: 权限不够  

[foobar@localhost \~]\$ sudo ls /root  

PassWord:  

Desktop  

install.log  

install.log.syslog  

…  

好了，我们限制一下foobar的权利，不让他为所欲为。比如我们只想让他像root那样使用ls和[ifconfig](http://man.linuxde.net/ifconfig)，把那一行改为：  

foobar localhost=    /sbin/ifconfig,   /bin/ls  

再来执行命令：  

[foobar@localhost \~]\$ sudo head -5 /etc/shadow  

Password:  

Sorry, user foobar is not allowed to execute '/usr/bin/head -5 /etc/shadow' as root on localhost.localdomain.  

[foobar@localhost \~]\$ sudo /sbin/ifconfigeth0      Linkencap:Ethernet HWaddr 00:14:85:EC:E9:9B...  

现在让我们来看一下那三个ALL到底是什么意思。第一个ALL是指网络中的主机，我们后面把它改成了主机名，它指明foobar可以在此主机上执行后面的命令。第二个括号里的ALL是指目标用户，也就是以谁的身份去执行命令。最后一个ALL当然就是指命令名了。例如，我们想让foobar用户在linux主机上以jimmy或rene的身份执行[kill](http://man.linuxde.net/kill)命令，这样编写配置文件：  

foobar    linux=(jimmy,rene)    /bin/kill  

但这还有个问题，foobar到底以jimmy还是rene的身份执行？这时我们应该想到了sudo -u了，它正是用在这种时候。 foobar可以使用sudo -u jimmy kill PID或者sudo -u rene kill PID，但这样挺麻烦，其实我们可以不必每次加-u，把rene或jimmy设为默认的目标用户即可。再在上面加一行：  

Defaults:foobar    runas\_default=rene  

Defaults后面如果有冒号，是对后面用户的默认，如果没有，则是对所有用户的默认。就像配置文件中自带的一行：  

Defaults    env\_reset  

另一个问题是，很多时候，我们本来就登录了，每次使用sudo还要输入密码就显得烦琐了。我们可不可以不再输入密码呢？当然可以，我们这样修改配置文件：  

foobar localhost=NOPASSWD:     /bin/cat, /bin/ls  

再来sudo一下：  

[foobar@localhost \~]\$ sudo ls /rootanaconda-ks.cfg Desktop install.log  

install.log.syslog  

当然，你也可以说“某些命令用户foobar不可以运行”，通过使用!操作符，但这不是一个好主意。因为，用!操作符来从ALL中“剔出”一些命令一般是没什么效果的，一个用户完全可以把那个命令拷贝到别的地方，换一个名字后再来运行。  

**日志与安全**  

sudo为安全考虑得很周到，不仅可以记录日志，还能在有必要时向系统管理员报告。但是，sudo的日志功能不是自动的，必须由管理员开启。这样来做：  

touch /var/log/sudo  

vi /etc/syslog.conf  

在syslog.conf最后面加一行(必须用tab分割开)并保存：  

local2.debug                    /var/log/sudo  

重启日志守候进程，  

ps aux grep syslogd  

把得到的syslogd进程的PID(输出的第二列是PID)填入下面：  

kill –HUP PID  

这样，sudo就可以写日志了：  

[foobar@localhost \~]\$ sudo ls /rootanaconda-ks.cfg  

Desktop install.log  

install.log.syslog  

\$cat /var/log/sudoJul 28 22:52:54 localhost sudo:   foobar :  

TTY=pts/1 ; pwd=/home/foobar ; USER=root ; command=/bin/ls /root  

不过，有一个小小的“缺陷”，sudo记录日志并不是很忠实：  

[foobar@localhost \~]\$ sudo cat /etc/shadow &gt; /dev/null  

cat /var/log/sudo...Jul 28 23:10:24 localhost sudo:   foobar : TTY=pts/1 ;  

PWD=/home/foobar ; USER=root ; COMMAND=/bin/cat /etc/shadow  

重定向没有被记录在案！为什么？因为在命令运行之前，shell把重定向的工作做完了，sudo根本就没看到重定向。这也有个好处，下面的手段不会得逞：  

[foobar@localhost \~]\$ sudo ls /root &gt; /etc/shadowbash: /etc/shadow: 权限不够  

sudo 有自己的方式来保护安全。以root的身份执行sudo-V，查看一下sudo的设置。因为考虑到安全问题，一部分环境变量并没有传递给sudo后面的命令，或者被检查后再传递的，比如：PATH，HOME，SHELL等。当然，你也可以通过sudoers来配置这些环境变量。  

### su、sudo、sudo su、sudo -i使用和区别  

**sudo 与 su 两个命令的最大区别是：** sudo 命令需要输入当前用户的密码，su 命令需要输入 root 用户的密码。另外一个区别是其默认行为。sudo 命令只允许使用提升的权限运行单个命令，而 su 命令会启动一个新的 shell，同时允许使用 root 权限运行尽可能多的命令，直到明确退出登录。  

su 用以切换成不同的用户的身份  

默认只是切换身份，并没有切换环境变量，环境变量依然是普通用户的。切换用户身份时，用户的环境变量也切换成新用户的环境变量,所以"-"不能省略,不然有些操作无法执行。su root 输入root密码后切换之root用户但是pwd目录不变  

su - root 输入root密码后切换root用户但是pwd目录/root  

sudo 一般加的是命令sudo -i root与sudo - root、sudo -i ,sudo - ，sudo root效果相同 提示输入密码时该密码为当前账户的密码 要求执行该命令的用户必须在sudoers中才可以 su需要的是切换后账户的密 用法为“su 账户名称”sudo : 暂时切换到超级用户模式以执行超级用户权限，一般指的是root用户，提示输入密码时该密码为当前用户的密码，而不是超级账户的密码。不过有时间限制，Ubuntu默认为一次时长15分钟。su ：切换到某某用户模式，提示输入密码时该密码为切换后账户的密码，用法为“su 账户名称”。如果后面不加账户时系统默认为root账户，密码也为超级账户的密码。没有时间限制。sudo -i: 为了频繁的执行某些只有超级用户才能执行的权限，而不用每次输入密码，可以使用该命令。提示输入密码时该密码为当前账户的密码。没有时间限制。执行该命令后提示符变为“#”而不是“\$”。想退回普通账户时可以执行“exit”或“logout” 。要求执行该命令的用户必须在sudoers中才可以  

sudo -i 直接运行sudo命令加-i参数 要求执行该命令的用户必须在sudoers中才可以  

sudo su 运行sudo命令给su命令提权，运行su命令。要求执行该命令的用户必须在sudoers中才可以。  

### id:显示用户标识  

id命令可以显示真实有效的用户ID(UID)和组ID(GID)。UID是对一个用户的单一身份标识。组ID(GID)则对应多个UID。不带选项输入id显示当前用户。  

一些程序可能需要UID/GID来运行。id使我们更加容易地找出用户的UID以GID而不必在/etc/group文件中搜寻。  

id和users命令都可以查看当前登录用户，id显示更详细，id可以查看指定用户信息。  

\$ id  

uid=1000(dukang) gid=1000(dukang) //显示当前登录用户信息groups=1000(dukang),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),120(lpadmin),131(lxd),132(sambashare)  

\$ id git  

uid=1001(git) gid=1001(git) groups=1001(git)  

\$ id root  

uid=0(root) gid=0(root) groups=0(root)  

**语法：id [-gGnru][--help][--version][用户名称]**  

-g或--group 　 显示用户所属群组的ID。  

-G或--groups   显示用户所属附加群组的ID。  

-n或--name 　  显示用户，所属群组或附加群组的名称。  

-r或--real 　   显示实际ID。  

-u或--user 　  显示用户ID。  

-help 　       显示帮助。  

-version 　    显示版本信息。  

实例  

\# id  

uid=0(root) gid=0(root) groups=0(root),1(bin),2(daemon),3(sys),4(adm),6(disk),10(wheel)  

解释：root用户的UID=0，GID=0。用户root是下面组的成员：  

root组GID号是：0  

bin组GID号是：1  

daemon组GID号是：2  

sys组GID号是：3  

adm组GID号是：4  

disk组GID号是：6  

wheel组GID号是：10  

打印用户名、UID 和该用户所属的所有组，要这么做，我们可以使用-a选项：  

\# id -a  

uid=0(root) gid=0(root) groups=0(root),1(bin),2(daemon),3(sys),4(adm),6(disk),10(wheel)  

输出所有不同的组ID ，有效的，真实的和补充的，我们可以使用 -G 选项来实现：  

\# id -G  

0 1 2 3 4 6 10  

结果只会显示GID号。你可以和/etc/group文件比较。下面是/etc/group文件的示例内容。  

只输出有效的组ID，通过使用 -g 选项来只输出有效组ID：  

\# id -g  

0  

输出特定用户信息，我们可以输出特定的用户信息相关的UID和GID。只需要在id命令后跟上用户名：  

\# id dukang  

uid=500(dukang) gid=500(dukang) groups=500(dukang)  

### users:查看当前登录的用户  

### who:显示都谁登录到机器上  

### whoami:显示当前终端上的用户名  

### finger  

\$ **finger root  //** 查询本机管理员的资料  

Login: root Name: root  

Directory: /root shell: /bin/bash  

Never logged in.  

No mail.  

No Plan.  

finger可以让使用者查询一些其他使用者的资料。  

**finger [options] user[@address]**  

options:  

-l多行显示  

-s单行显示.这个选项只显示登入名称，真实姓名，终端机名称，闲置时间，登入时间，办公室号码及电话号码。如果所查询的使用者是远端伺服器的使用者，这个选项无效。  

会列出来的资料有：  

Login Name  

User Name  

Home directory  

shell  

Login status  

mail status  

.plan  

.project  

.forward  

其中.plan，.project 和.forward 就是使用者在他的Home Directory里的.plan，.project 和.forward 等文件里  

的资料.如果没有就没有.finger 指令并不限定于在同一伺服器上查询，也可以寻找某一个远端伺服器上的使用者。  

只要给一个像是E-mail address 一般的地址即可。  

### login  

**login [name][-p ][-h 主机名称]**  

login的作用是登录系统，它的使用权限是所有用户。  

选项：  

-p:通知login保持现在的环境参数。  

-h:用来向远程登录的之间传输用户名。  

如果选择用命令行模式登录Linux的话，那么看到的第一个Linux命令就是login。  

一般界面是这样的：  

Manddrake Linux release 9.1(Bamboo) for i586  
kenrel 2.4.21－0.13mdk on i686 / tty1  
localhost login:root  
password:  

第一行是Linux发行版本号，第二行是内核版本号和登录的虚拟控制台，我们在第三行输入登录名，按“Enter”键在password后输入账户密码，即可登录系统.出于安全考虑，输入账户密码时字符不会在屏幕上回显，光标也不移动.  

登录后会看到下面这个界面(以超级用户为例)：  

[root@localhost root]#  
last login:Tue ，Nov 18 10:00:55 on vc/1  

上面显示的是登录星期、月、日、时间和使用的虚拟控制台。  

应用技巧  

Linux是一个真正的多用户操作系统，可以同时接受多个用户登录，还允许一个用户进行多次登录。这是因为Linux和许多版本的Unix一样，提供了虚拟控制台的访问方式，允许用户在同一时间从控制台(系统的控制台是与系统直接相连的监视器和键盘)进行多次登录。每个虚拟控制台可以看作是一个独立的工作站，工作台之间可以切换。虚拟控制台的切换可以通过按下Alt键和一个功能键来实现，通常使用F1-F6。  

例如，用户登录后，按一下“Alt+F2”键，用户就可以看到上面出现的“login:”提示符，说明用户看到了第二个虚拟控制台。然后只需按“Alt+ F1”键，就可以回到第一个虚拟控制台。一个新安装的Linux系统允许用户使用“Alt+F1”到“Alt+F6”键来访问前六个虚拟控制台。虚拟控制台最有用的是，当一个程序出错造成系统死锁时，可以切换到其它虚拟控制台工作，关闭这个程序。  

### 用户和群组的创建、修改、删除  

### adduser  

1.在root权限下，useradd只是创建了一个用户名，如(useradd username)，它并没有在/home目录下创建同名文件夹，也没有创建密码，因此利用这个用户登录系统，是登录不了的，为了避免这样的情况出现，可以用(useradd -m username)的方式创建，它会在/home目录下创建同名文件夹，然后利用( passwd username)为指定的用户名设置密码。  

2.可以直接利用adduser创建新用户(adduser username)这样在/home目录下会自动创建同名文件夹。  

3.删除用户，只需使用一个简单的命令userdel username即可。不过最好将它留在系统上的文件也删除掉，你可以使用userdel -r username来实现这一目的。  

Linux系统如何添加用户这个问题到网上问一下或者搜一下，很多人可能会说useradd，实际这是不对的。useradd只会添加一个用户，没有创建它的主目录，除了添加一个新用户之外什么都没有。这个用户甚至不能登录，因为没有密码。正确的做法是man page里说的，adduser，这个命令实际是一个perl脚本，是useradd等类似底层命令的更友好的封装，它会用交互性的方式建立新用户，使用它可以指定新用户的家目录，登录密码，是否加密主目录等等，它会：  

1.建立一个新目录作为家目录  

2.建立同名新组  

3.把用户的主要组设为该组(除非命令选项覆盖以上默认动作，比如-disall-homdirecry之类)  

4.从/etc/SKEL目录下拷贝文件到家目录，完成初始化  

5.建立新用户的密码  

6.如果其存在的话，还会执行一个脚本。  

### useradd  

这些命令，参考：《Linux命令应用大词典,於岳,2015.pdf》--第13章 用户和组群管理，以及《linux常用命令手册.pdf》。  

linux useradd命令添加用户  

linux中useradd命令用来建立用户帐号和创建用户的起始目录，使用权限是超级用户。   如果我们只是创建用户，则可以不使用任何选项，系统会按照默认值帮我们指定这些选项，只需要最简单的命令就可以了。  

参数  

useradd [-c comment] [-d home\_dir]  

[-e expire\_date] [-f inactive\_time]  

[-g initial\_group] [-G group[,...]]  

[-m [-k skeleton\_dir] | -M] [-s shell]  

[-u uid [ -o]] [-n] [-r] name  

-u UID: 手工指定用户的 UID，注意手工添加的用户的 UID 不要小于 500；  

-d 家目录：手工指定用户的家目录。家目录必须写绝对路径，而且如果需要手工指定家目录，则一定要注意权限；  

-c 用户说明：手工指定用户说明。还记得 /etc/passwd 文件的第五个字段吗？这里就是指定该字段内容的；  

-g 组名：手工指定用户的初始组。一般以和用户名相同的组作为用户的初始组，在创建用户时会默认建立初始组。如果不想使用默认初始组，则可以用 -g 手工指定。不建议手工修改；  

-G 组名：指定用户的附加组。我们把用户加入其他组，一般都使用附加组；  

-s shell：手工指定用户的登录 Shell。默认是 /bin/bash；  

-e 曰期：指定用户的失效曰期，格式为"YYYY-MM-DD"。也就是/etc/shadow文件的第八个字段；  

-o 允许创建的用户的 UID 相同。例如，执行"useradd -u 0 -o usertest"命令建立用户 usertest，它的 UID 和 root 用户的 UID 相同，都是 0；  

-m 建立用户时强制建立用户的家目录。在建立系统用户时，该选项是默认的；  

-f 指定在密码过期后多少天即关闭该账号。  

-M 不要自动建立用户的登入目录。  

-n 取消建立以用户名称为名的群组。  

-r 建立系统账号。  

useradd账号建好之后，再用passwd设定账号的密码。使用useradd命令所建立的账号，实际上是保存在/etc/passwd文本文件中。  

实例  

useradd -s mytest   //新建系统用户mytest  

useradd mytest -u 566  //设定ID值时尽量要大于500，以免冲突;一般0到499之间的值留给bin、mail这样的系统账号  

useradd -m -d /home/mytest mytest   //指定创建用户家目录的路径，/home/mytest目录会被创建  

useradd -s /sbin/nologin mytest     //创建一个没有家目录且不能登录的用户  

useradd -m -G test,sudo mytest      //创建时把用户加入不同的用户组test,sudo  

useradd -u 2015 -m -g web mytest       //添加用户mytest其id为2015，并且将其添加到组群web中  

### userdel  

linux userdel命令删除用户  

Linux中userdel用于系统内部删除用户。由于userdel会修改系统账户文件，那么我们需要root特权来运行它。  

**userdel [-r][用户帐号]**  

-r：在删除用户的同时删除用户的家目录；  

-f： 选项来强制删除用户,即使用户已经登陆了也会被删除  

实例  

userdel testuser    //删除testuser用户，但是不删除目录  

userdel -r testuser   //删除testuser用户，同时删除其目录  

userdel需要root的权限，如果非root用户，没有权限，需要前面加sudo，比如：sudo userdel testuser  

userdel -f webuser   //强制删除webuser用户  

强制删除用户，不会断开SSH连接，但是当用户登出后不可再登录，因为用户已经被删除。  

### usermod  

### groupadd  

linux中groupadd命令用于创建一个新的工作组，新工作组的信息将被添加到系统中，类似于window操作系统中的群组。  

**groupadd [-g gid [-o]] [-r] [-f] groupname**  

-g：指定新建工作组的id；除非使用-o参数不然该值必须是唯一，不可相同。数值不可为负。预设为最小不得小于500而逐次增加。0\~999传统上是保留给系统帐号使用。  

-r：创建系统工作组，系统工作组的组ID小于500。此参数是用来建立系统帐号。UID会比定义在系统档上/etc/login.defs.的UID\_MIN来的小。注意useradd此用法所建立的帐号不会建立使用者目录，也不会在乎纪录在/etc/login.defs.的定义值。如果你想要有使用者目录须额外指定-m参数来建立系统帐号。  

-K：覆盖配置文件“/ect/login.defs”；  

-o：允许添加组ID号不唯一的工作组。  

-f： 新增一个已经存在的群组帐号，系统会出现错误讯息然后结束groupadd。如果是这样的情况，不会新增这个群组(如果是这个情况下，系统不会再新增一次)，也可同时加上-g选项当你加上一个gid，此时gid就不用是唯一值，可不加-o参数，建好群组后会显结果。  

实例  

groupadd -g 300 test2     //建立一个新组(此时在/etc/group文件中产生一个组ID(GID)300)，并设置组ID加入系统,同时会在/etc/passwd文件中显示  

groupmod -n www web //将web组名修改为www组  

### groupdel  

**groupdel {GROUP}** //groupdel命令删除指定工作组  

groupdel命令用来删除群组，会把/etc/group和/etc/gshadow中相关的数据删除，若该群组中仍包括某些用户，则必须先删除这些用户后，方能删除群组。如果有任何一个群组的使用者在线上的话就不能移除该群组。最好先移除使用者后再移除群组。  

例  

groupdel mytest        //直接删除mytest  

groupdel：不能删除用户的主组，因为里面有test用户  

userdel test           //删除test用户  

groupdel mytest        //mytest删除成功  

### groupmod  

### passwd  

linux passwd命令设置修改用户密码  

linux中passwd用于改变系统用户的密码。如果非root用户执行，那么它会询问当前用户的密码，然后设置调用该命令的用户的新密码。系统用户的密码以加密的形式保存在 /etc/shadow 文件中。  

**passwd [选项] 用户名**  

-S：査询用户密码的状态，也就是 /etc/shadow 文件中的内容。仅 root 用户可用；  

-l：暂时锁定用户。仅 root 用户可用；  

-u：解锁用户。仅 root 用户可用；  

-stdin：可以将通过管道符输出的数据作为用户的密码。主要在批量添加用户时使用；  

实例  

1.修改密码  

passwd        //修改当前用户的密码  

passwd javauser       //修改javauser用户的密码  

2.查看密码状态  

passwd -S javauser  

javauser PS 2018-09-20 0 99999 7 -1 (Password set, SHA512 crypt.)  

passwd -Sa            //显示所有用户密码的状态信息  

第一个字段显示的用户名，第二个字段显示密码状态(PS = 密码设置，LK = 密码锁定，NP = 无密码)，第三个字段显示了上次修改密码的时间，后面四个字段分别显示了密码能更改的最小期限和最大期限，警告期限和没有使用该口令的时长。  

3.设置密码过期,锁定，解锁  

passwd -e javauser      //立即使用户的密码过期，这将强制用户在下次登录时更改密码。  

passwd -l javauser      //锁定javauser密码，密码被锁定时，用户将不能更改它的密码。  

passwd -u javauser      //解锁javauser密码  

### last  

### chsh  

### chfn  

## 七、磁盘存储、文件系统  

### [du,](http://www.cnblogs.com/peida/archive/2012/12/10/2810755.html)查看文件或目录的磁盘使用空间  

\$&nbsp;du -h -d 1  

\$&nbsp;du -hd1  

\$&nbsp;du -hd0  

**du&nbsp;[options][file]** //查看文件和目录的磁盘使用空间。  

-a或-all&nbsp;&nbsp;显示目录中个别文件的大小。  

-b或-bytes&nbsp;&nbsp;显示目录或文件大小时，以byte为单位。  

-c或--total&nbsp;&nbsp;除了显示个别目录或文件的大小外，同时也显示所有目录或文件的总和。  

**-d, --max-depth=N 打印的目录层次，--max-depth=0仅显示当前目录,相当于-s，**  

**--max-depth=1显示当前目录及第一级子目录**  

-k或--kilobytes&nbsp;&nbsp;以KB(1024bytes)为单位输出。  

-m或--megabytes&nbsp;&nbsp;以MB为单位输出。  

-s或--summarize&nbsp;&nbsp;仅显示总计，只列出最后加总的值。  

**-h或--human-readable&nbsp;&nbsp;以K，M，G为单位，提高信息的可读性。**  

-x或--one-file-xystem&nbsp;&nbsp;以一开始处理时的文件系统为准，若遇上其它不同的文件系统目录则略过。  

-L&lt;符号链接&gt;或--dereference&lt;符号链接&gt;&nbsp;显示选项中所指定符号链接的源文件大小。  

-S或--separate-dirs&nbsp;&nbsp;&nbsp;显示个别目录的大小时，并不含其子目录的大小。  

-X&lt;文件&gt;或--exclude-from=&lt;文件&gt;&nbsp;&nbsp;在&lt;文件&gt;指定目录或文件。  

--exclude=&lt;目录或文件&gt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;略过指定的目录或文件。  

-D或--dereference-args&nbsp;&nbsp;&nbsp;显示指定符号链接的源文件大小。  

-H或--si&nbsp;&nbsp;与-h参数相同，但是K，M，G是以1000为换算单位。  

-l或--count-links&nbsp;&nbsp;&nbsp;重复计算硬件链接的文件。  

file 可以是文件或目录。如果不指定file，则显示当前目录所占空间大小；如果指定file，则显示指定file的大小。  

**实例1：显示目录或者文件所占空间**  

#&nbsp;du  

608&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./test6  

308&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./test4  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/lib  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/service/deploy/product  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/service/deploy/info  

12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/service/deploy  

16&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/service  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/doc  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/bin  

32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf  

8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./test3  

1288&nbsp;&nbsp;&nbsp;&nbsp;.  

**说明：** 只显示当前目录下面的子目录的目录大小和当前目录的总的大小，最下面的1288为当前目录的总大小  

**实例2：显示指定文件所占空间**  

#&nbsp;du&nbsp;log2012.log  

300&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;log2012.log  

**实例3：查看指定目录的所占空间**  

#&nbsp;du&nbsp;scf  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scf/lib  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scf/service/deploy/product  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scf/service/deploy/info  

12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scf/service/deploy  

16&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scf/service  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scf/doc  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scf/bin  

32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scf  

**实例4：显示多个文件所占空间**  

#&nbsp;du&nbsp;log30.tar.gz&nbsp;log31.tar.gz  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;log30.tar.gz  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;log31.tar.gz  

#  

**实例5：只显示总和的大小**  

#&nbsp;du&nbsp;-s  

1288&nbsp;&nbsp;&nbsp;&nbsp;.  

#&nbsp;du&nbsp;-s&nbsp;scf  

32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scf  

#&nbsp;cd&nbsp;..  

[root@localhost&nbsp;soft]#&nbsp;du&nbsp;-s&nbsp;test  

1288&nbsp;&nbsp;&nbsp;&nbsp;test  

**实例6：方便阅读的格式显示**  

[root@localhost&nbsp;soft]#&nbsp;du&nbsp;-h&nbsp;test  

608K&nbsp;&nbsp;&nbsp;&nbsp;test/test6  

308K&nbsp;&nbsp;&nbsp;&nbsp;test/test4  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf/lib  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf/service/deploy/product  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf/service/deploy/info  

12K&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/scf/service/deploy  

16K&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/scf/service  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf/doc  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf/bin  

32K&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/scf  

8.0K&nbsp;&nbsp;&nbsp;&nbsp;test/test3  

1.3M&nbsp;&nbsp;&nbsp;&nbsp;test  

**实例7：文件和目录都显示**  

[root@localhost&nbsp;soft]#&nbsp;du&nbsp;-ah&nbsp;test  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/log31.tar.gz  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/test13.tar.gz  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/linklog.log  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/test6/log2014.log  

300K&nbsp;&nbsp;&nbsp;&nbsp;test/test6/linklog.log  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/test6/log2015.log  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/test6/log2013.log  

300K&nbsp;&nbsp;&nbsp;&nbsp;test/test6/log2012.log  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/test6/log2017.log  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/test6/log2016.log  

608K&nbsp;&nbsp;&nbsp;&nbsp;test/test6  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/log2015.log  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/test4/log2014.log  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/test4/log2013.log  

300K&nbsp;&nbsp;&nbsp;&nbsp;test/test4/log2012.log  

308K&nbsp;&nbsp;&nbsp;&nbsp;test/test4  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf/lib  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf/service/deploy/product  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf/service/deploy/info  

12K&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/scf/service/deploy  

16K&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/scf/service  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf/doc  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf/bin  

32K&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/scf  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/log2013.log  

300K&nbsp;&nbsp;&nbsp;&nbsp;test/log2012.log  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/log2017.log  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/log2016.log  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/log30.tar.gz  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/log.tar.bz2  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/log.tar.gz  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;test/test3/log2014.log  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/test3/log2013.log  

8.0K&nbsp;&nbsp;&nbsp;&nbsp;test/test3  

4.0K&nbsp;&nbsp;&nbsp;&nbsp;test/scf.tar.gz  

1.3M&nbsp;&nbsp;&nbsp;&nbsp;test  

**实例8：** 显示几个文件或目录各自占用磁盘空间的大小，还统计它们的总和  

#&nbsp;du&nbsp;-c&nbsp;log30.tar.gz&nbsp;log31.tar.gz  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;log30.tar.gz  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;log31.tar.gz  

8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;总计  

加上-c选项后，du不仅显示两个目录各自占用磁盘空间的大小，还在最后一行统计它们的总和。  

**实例9：按照空间大小排序**  

#&nbsp;du|sort&nbsp;-nr|more  

1288&nbsp;&nbsp;&nbsp;&nbsp;.  

608&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./test6  

308&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./test4  

32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf  

16&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/service  

12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/service/deploy  

8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./test3  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/service/deploy/product  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/service/deploy/info  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/lib  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/doc  

4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf/bin  

**实例10：输出当前目录下各个子目录所使用的空间**  

#&nbsp;du&nbsp;-h&nbsp;&nbsp;--max-depth=1  

608K&nbsp;&nbsp;&nbsp;&nbsp;./test6  

308K&nbsp;&nbsp;&nbsp;&nbsp;./test4  

32K&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;./scf  

8.0K&nbsp;&nbsp;&nbsp;&nbsp;./test3  

1.3M&nbsp;&nbsp;&nbsp;&nbsp;.  

### [df,](http://www.cnblogs.com/peida/archive/2012/12/07/2806483.html)查看磁盘空间  

**\$ df -h**  

Filesystem      Size  Used Avail Use% Mounted on  

udev            483M     0  483M   0% /dev  

tmpfs           100M   12M   89M  12% /run  

/dev/sda1        19G  4.6G   14G  27% /  

tmpfs           500M  132K  500M   1% /dev/shm  

tmpfs           5.0M  4.0K  5.0M   1% /run/lock  

tmpfs           500M     0  500M   0% /sys/fs/cgroup  

vmhgfs-fuse     186G  121G   66G  65% /mnt/hgfs  

tmpfs           100M   60K  100M   1% /run/user/1000  

**df [options] [file]** // disk free,  

显示磁盘空间的使用情况，包括文件系统安装的目录名、块设备名、总字节数、已用字节数、剩余字节数占用百分比。可以利用该命令来获取硬盘被占用了多少空间，目前还剩下多少空间等信息。默认情况下，磁盘空间将以 1KB 为单位进行显示，除非环境变量 POSIXLY\_CORRECT 被指定，那样将以512字节为单位进行显示  

**选项：**  

-a：显示全部的文件系统和各分割区的磁盘使用情形  

-i：显示i -nodes的使用量  

-k：大小用1024字节来表示 (默认值)  

-x：显示不是某一个文件系统的所有分割区磁盘使用量  

-T：显示每个分割区所属的文件系统名称  

-h: 表示使用「Human-readable」的输出，也就是在文件系统大小使用 GB、MB 等易读的格式。  

-H&nbsp;等于“-h”，但是计算式，1K=1000，而不是1K=1024  

-i&nbsp;显示inode信息  

-l&nbsp;只显示本地文件系统  

-m&nbsp;区块为1048576字节  

--no-sync&nbsp;忽略&nbsp;sync&nbsp;命令  

-P&nbsp;输出格式为POSIX  

--sync&nbsp;在取得磁盘信息前，先执行sync命令  

--block-size=&lt;区块大小&gt;&nbsp;指定区块大小  

-t&lt;文件系统类型&gt;&nbsp;只显示选定文件系统的磁盘信息  

-x&lt;文件系统类型&gt;&nbsp;不显示选定文件系统的磁盘信息  

-T&nbsp;文件系统类型  

**参数：**  

file：查看文件所在分区的磁盘使用情况。如果没有文件被指定，则显示所有当前被挂载的文件系统。  

**实例1：显示磁盘使用情况**  

#&nbsp;df  

文件系统&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1K-块&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;已用&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;可用&nbsp;已用%&nbsp;挂载点  

/dev/sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19840892&nbsp;&nbsp;&nbsp;&nbsp;890896&nbsp;&nbsp;17925856&nbsp;&nbsp;&nbsp;5%&nbsp;/  

/dev/sda9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;203727156&nbsp;112797500&nbsp;&nbsp;80413912&nbsp;&nbsp;59%&nbsp;/opt  

/dev/sda8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4956284&nbsp;&nbsp;&nbsp;&nbsp;570080&nbsp;&nbsp;&nbsp;4130372&nbsp;&nbsp;13%&nbsp;/var  

/dev/sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19840892&nbsp;&nbsp;&nbsp;1977568&nbsp;&nbsp;16839184&nbsp;&nbsp;11%&nbsp;/usr  

/dev/sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;988116&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;23880&nbsp;&nbsp;&nbsp;&nbsp;913232&nbsp;&nbsp;&nbsp;3%&nbsp;/boot  

tmpfs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;16473212&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;16473212&nbsp;&nbsp;&nbsp;0%&nbsp;/dev/shm  

**说明：** linux中df命令的输出清单的第1列是代表文件系统对应的设备文件的路径名(一般是硬盘上的分区)；第2列给出分区包含的数据块(1024字节)的数目；第3，4列分别表示已用的和可用的数据块数目。用户也许会感到奇怪的是，第3，4列块数之和不等于第2列中的块数。这是因为缺省的每个分区都留了少量空间供系统管理员使用。即使遇到普通用户空间已满的情况，管理员仍能登录和留有解决问题所需的工作空间。清单中Use%&nbsp;列表示普通用户空间使用的百分比，即使这一数字达到100％，分区仍然留有系统管理员使用的空间。最后，Mounted&nbsp;on列表示文件系统的挂载点。  

**实例2：以inode模式来显示磁盘使用情况**  

[root@CT1190&nbsp;log]#&nbsp;df&nbsp;-i  

文件系统&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Inode&nbsp;(I)已用&nbsp;(I)可用&nbsp;(I)已用%&nbsp;挂载点  

/dev/sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5124480&nbsp;&nbsp;&nbsp;&nbsp;5560&nbsp;5118920&nbsp;&nbsp;&nbsp;&nbsp;1%&nbsp;/  

/dev/sda9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;52592640&nbsp;&nbsp;&nbsp;50519&nbsp;52542121&nbsp;&nbsp;&nbsp;&nbsp;1%&nbsp;/opt  

/dev/sda8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1280000&nbsp;&nbsp;&nbsp;&nbsp;8799&nbsp;1271201&nbsp;&nbsp;&nbsp;&nbsp;1%&nbsp;/var  

/dev/sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5124480&nbsp;&nbsp;&nbsp;80163&nbsp;5044317&nbsp;&nbsp;&nbsp;&nbsp;2%&nbsp;/usr  

/dev/sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255232&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34&nbsp;&nbsp;255198&nbsp;&nbsp;&nbsp;&nbsp;1%&nbsp;/boot  

tmpfs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4118303&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;4118302&nbsp;&nbsp;&nbsp;&nbsp;1%&nbsp;/dev/shm  

**实例3：显示指定类型磁盘**  

[root@CT1190&nbsp;log]#&nbsp;df&nbsp;-t&nbsp;ext3  

文件系统&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1K-块&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;已用&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;可用&nbsp;已用%&nbsp;挂载点  

/dev/sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19840892&nbsp;&nbsp;&nbsp;&nbsp;890896&nbsp;&nbsp;17925856&nbsp;&nbsp;&nbsp;5%&nbsp;/  

/dev/sda9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;203727156&nbsp;&nbsp;93089700&nbsp;100121712&nbsp;&nbsp;49%&nbsp;/opt  

/dev/sda8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4956284&nbsp;&nbsp;&nbsp;&nbsp;570104&nbsp;&nbsp;&nbsp;4130348&nbsp;&nbsp;13%&nbsp;/var  

/dev/sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19840892&nbsp;&nbsp;&nbsp;1977568&nbsp;&nbsp;16839184&nbsp;&nbsp;11%&nbsp;/usr  

/dev/sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;988116&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;23880&nbsp;&nbsp;&nbsp;&nbsp;913232&nbsp;&nbsp;&nbsp;3%&nbsp;/boot  

**实例4：列出各文件系统的i节点使用情况**  

[root@CT1190&nbsp;log]#&nbsp;df&nbsp;-ia  

文件系统&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Inode&nbsp;(I)已用&nbsp;(I)可用&nbsp;(I)已用%&nbsp;挂载点  

/dev/sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5124480&nbsp;&nbsp;&nbsp;&nbsp;5560&nbsp;5118920&nbsp;&nbsp;&nbsp;&nbsp;1%  

/proc&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;/proc  

sysfs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;/sys  

devpts&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;/dev/pts  

/dev/sda9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;52592640&nbsp;&nbsp;&nbsp;50519&nbsp;52542121&nbsp;&nbsp;&nbsp;&nbsp;1%&nbsp;/opt  

/dev/sda8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1280000&nbsp;&nbsp;&nbsp;&nbsp;8799&nbsp;1271201&nbsp;&nbsp;&nbsp;&nbsp;1%&nbsp;/var  

/dev/sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5124480&nbsp;&nbsp;&nbsp;80163&nbsp;5044317&nbsp;&nbsp;&nbsp;&nbsp;2%&nbsp;/usr  

/dev/sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255232&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34&nbsp;&nbsp;255198&nbsp;&nbsp;&nbsp;&nbsp;1%&nbsp;/boot  

tmpfs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4118303&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;4118302&nbsp;&nbsp;&nbsp;&nbsp;1%&nbsp;/dev/shm  

none&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;/proc/sys/fs/binfmt\_misc  

**实例5：列出文件系统的类型**  

[root@CT1190&nbsp;log]#&nbsp;df&nbsp;-T  

文件系统&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;类型&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1K-块&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;已用&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;可用&nbsp;已用%&nbsp;挂载点  

/dev/sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ext3&nbsp;&nbsp;&nbsp;&nbsp;19840892&nbsp;&nbsp;&nbsp;&nbsp;890896&nbsp;&nbsp;17925856&nbsp;&nbsp;&nbsp;5%&nbsp;/  

/dev/sda9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ext3&nbsp;&nbsp;&nbsp;203727156&nbsp;&nbsp;93175692&nbsp;100035720&nbsp;&nbsp;49%&nbsp;/opt  

/dev/sda8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ext3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4956284&nbsp;&nbsp;&nbsp;&nbsp;570104&nbsp;&nbsp;&nbsp;4130348&nbsp;&nbsp;13%&nbsp;/var  

/dev/sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ext3&nbsp;&nbsp;&nbsp;&nbsp;19840892&nbsp;&nbsp;&nbsp;1977568&nbsp;&nbsp;16839184&nbsp;&nbsp;11%&nbsp;/usr  

/dev/sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ext3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;988116&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;23880&nbsp;&nbsp;&nbsp;&nbsp;913232&nbsp;&nbsp;&nbsp;3%&nbsp;/boot  

tmpfs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tmpfs&nbsp;&nbsp;&nbsp;&nbsp;16473212&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;16473212&nbsp;&nbsp;&nbsp;0%&nbsp;/dev/shm  

**实例6：** 以更易读的方式显示目前磁盘空间和使用情况  

[root@CT1190&nbsp;log]#&nbsp;df&nbsp;-h  

文件系统&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;容量&nbsp;&nbsp;已用&nbsp;可用&nbsp;已用%&nbsp;挂载点  

/dev/sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19G&nbsp;&nbsp;871M&nbsp;&nbsp;&nbsp;18G&nbsp;&nbsp;&nbsp;5%&nbsp;/  

/dev/sda9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;195G&nbsp;&nbsp;&nbsp;89G&nbsp;&nbsp;&nbsp;96G&nbsp;&nbsp;49%&nbsp;/opt  

/dev/sda8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.8G&nbsp;&nbsp;557M&nbsp;&nbsp;4.0G&nbsp;&nbsp;13%&nbsp;/var  

/dev/sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19G&nbsp;&nbsp;1.9G&nbsp;&nbsp;&nbsp;17G&nbsp;&nbsp;11%&nbsp;/usr  

/dev/sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;965M&nbsp;&nbsp;&nbsp;24M&nbsp;&nbsp;892M&nbsp;&nbsp;&nbsp;3%&nbsp;/boot  

tmpfs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;16G&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;16G&nbsp;&nbsp;&nbsp;0%&nbsp;/dev/shm  

[root@CT1190&nbsp;log]#&nbsp;df&nbsp;-H  

文件系统&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;容量&nbsp;&nbsp;&nbsp;已用&nbsp;&nbsp;可用&nbsp;已用%&nbsp;挂载点  

/dev/sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21G&nbsp;&nbsp;&nbsp;913M&nbsp;&nbsp;&nbsp;&nbsp;19G&nbsp;&nbsp;&nbsp;5%&nbsp;/  

/dev/sda9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;209G&nbsp;&nbsp;&nbsp;&nbsp;96G&nbsp;&nbsp;&nbsp;103G&nbsp;&nbsp;49%&nbsp;/opt  

/dev/sda8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.1G&nbsp;&nbsp;&nbsp;584M&nbsp;&nbsp;&nbsp;4.3G&nbsp;&nbsp;13%&nbsp;/var  

/dev/sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21G&nbsp;&nbsp;&nbsp;2.1G&nbsp;&nbsp;&nbsp;&nbsp;18G&nbsp;&nbsp;11%&nbsp;/usr  

/dev/sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1G&nbsp;&nbsp;&nbsp;&nbsp;25M&nbsp;&nbsp;&nbsp;936M&nbsp;&nbsp;&nbsp;3%&nbsp;/boot  

tmpfs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17G&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;17G&nbsp;&nbsp;&nbsp;0%&nbsp;/dev/shm  

[root@CT1190&nbsp;log]#&nbsp;df&nbsp;-lh  

文件系统&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;容量&nbsp;&nbsp;已用&nbsp;可用&nbsp;已用%&nbsp;挂载点  

/dev/sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19G&nbsp;&nbsp;871M&nbsp;&nbsp;&nbsp;18G&nbsp;&nbsp;&nbsp;5%&nbsp;/  

/dev/sda9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;195G&nbsp;&nbsp;&nbsp;89G&nbsp;&nbsp;&nbsp;96G&nbsp;&nbsp;49%&nbsp;/opt  

/dev/sda8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.8G&nbsp;&nbsp;557M&nbsp;&nbsp;4.0G&nbsp;&nbsp;13%&nbsp;/var  

/dev/sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19G&nbsp;&nbsp;1.9G&nbsp;&nbsp;&nbsp;17G&nbsp;&nbsp;11%&nbsp;/usr  

/dev/sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;965M&nbsp;&nbsp;&nbsp;24M&nbsp;&nbsp;892M&nbsp;&nbsp;&nbsp;3%&nbsp;/boot  

tmpfs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;16G&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;16G&nbsp;&nbsp;&nbsp;0%&nbsp;/dev/shm  

[root@CT1190&nbsp;log]#&nbsp;df&nbsp;-k  

文件系统&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1K-块&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;已用&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;可用&nbsp;已用%&nbsp;挂载点  

/dev/sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19840892&nbsp;&nbsp;&nbsp;&nbsp;890896&nbsp;&nbsp;17925856&nbsp;&nbsp;&nbsp;5%&nbsp;/  

/dev/sda9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;203727156&nbsp;&nbsp;93292572&nbsp;&nbsp;99918840&nbsp;&nbsp;49%&nbsp;/opt  

/dev/sda8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4956284&nbsp;&nbsp;&nbsp;&nbsp;570188&nbsp;&nbsp;&nbsp;4130264&nbsp;&nbsp;13%&nbsp;/var  

/dev/sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19840892&nbsp;&nbsp;&nbsp;1977568&nbsp;&nbsp;16839184&nbsp;&nbsp;11%&nbsp;/usr  

/dev/sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;988116&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;23880&nbsp;&nbsp;&nbsp;&nbsp;913232&nbsp;&nbsp;&nbsp;3%&nbsp;/boot  

tmpfs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;16473212&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;16473212&nbsp;&nbsp;&nbsp;0%&nbsp;/dev/shm  

**说明：**  

-h更具目前磁盘空间和使用情况&nbsp;以更易读的方式显示  

-H根上面的-h参数相同,不过在根式化的时候,采用1000而不是1024进行容量转换  

-k以单位显示磁盘的使用情况  

-l显示本地的分区的磁盘空间使用率,如果服务器nfs了远程服务器的磁盘,那么在df上加上-l后系统显示的是过滤nsf驱动器后的结果  

-i显示inode的使用情况。linux采用了类似指针的方式管理磁盘空间影射.这也是一个比较关键应用  

### lsblk -f  

### fdisk -l  

### parted -l  

## 八、进程控制,内存查看   

### [ps,查看进程](http://www.cnblogs.com/peida/archive/2012/12/19/2824418.html)  

linux中ps一般后面加上-ef来显示详细的进程信息。  

ps -e       //显示所有程序  

ps -f       //显示UID,PPIP,C与STIME栏位  

ps -ef      //是用标准的格式显示  

显示UID PID PPID C STIME TTY TIME CMD这几个选项  

UID：用户ID  

PID：进程ID  

PPID：父进程ID  

C：CPU用于计算执行优先级的因子。数值越大，表明进程是CPU密集型运算，执行优先级会降低；数值越小，表明进程是I/O密集型运算，执行优先级会提高  

STIME：进程启动的时间(进程启动时date命令看到的时间值)  

TTY：完整的终端名称  

TIME：CPU时间  

CMD：完整的启动进程所用的命令和参数  

\$ **ps**  

PID TTY          TIME CMD  

2261 pts/1    00:00:00 bash  

9425 pts/1    00:00:00 bash  

9459 pts/1    00:00:00 ps  

\$ **ps -ef**  

UID         PID    PPID  C STIME TTY          TIME CMD  

dukang      1799    1479  0 05:54 ?        00:00:00 /usr/libexec/gsd-housekeeping  

dukang      2337    2288  0 06:02 pts/2    00:00:00 ping baidu.com  

dukang      2341    2205  0 06:03 pts/1    00:00:00 grep --color=auto -E UID|ping  

**ps [options]** //显示系统中进程的信息。包括进程ID、控制进程终端、执行时间和命令。options如下：  

**-a** 显示**同一终端下**的所有进程信息  

**-A** 显示所有进程  

-U uidlist 列出这个用户的所有进程  

**-e** 等于"-A "，显示当前运行的每一个进程信息  

-f 显示程序间的关系，显示一个完整的列表  

**-x** 显示包括没有终端控制的进程状况  

-H 显示树状结构  

-r  显示当前终端的进程  

-T  显示当前终端的所有程序  

**-u**  指定用户的所有进程  

-au 显示较详细的资讯  

**-aux** 显示所有包含其他使用者的行程  

-C&lt;命令&gt; 列出指定命令的状况  

--lines&lt;行数&gt; 每页显示的行数  

--width&lt;字符数&gt; 每页显示的字符数  

--help 显示帮助信息  

--version 显示版本显示  

输出格式：  

-l ：较长、较详细的将该 PID 的的信息列出；  

-j ：工作的格式 (jobs format)  

-f ：做一个更为完整的输出。  

ps命令是Process&nbsp;Status的缩写。ps命令用来列出系统中**当前**运行的那些进程。ps命令列出的是当前那些进程的快照，就是执行ps命令的那个时刻的那些进程，如果想要**动态**的显示进程信息，就可以使用top命令。  

要对进程进行监测和控制，首先必须要了解当前进程的情况，也就是需要查看当前进程，而&nbsp;ps&nbsp;命令就是最基本同时也是非常强大的进程查看命令。使用该命令可以确定有哪些进程正在运行和运行的状态、进程是否结束、进程有没有僵死、哪些进程占用了过多的资源等等。总之大部分信息都是可以通过执行该命令得到的。  

ps&nbsp;为我们提供了进程的**一次性**的查看，它所提供的查看结果并不动态连续的；如果想对进程**实时**监控，应该用&nbsp;top&nbsp;工具。  

**linux上进程有5种状态:**  

1.&nbsp;运行(正在运行或在运行队列中等待)  

2.&nbsp;中断(休眠中,&nbsp;受阻,&nbsp;在等待某个条件的形成或接受到信号)  

3.&nbsp;不可中断(收到信号不唤醒和不可运行,&nbsp;进程必须等待直到有中断发生)  

4.&nbsp;僵死(进程已终止,&nbsp;但进程描述符存在,&nbsp;直到父进程调用wait4()系统调用后释放)  

5.&nbsp;停止(进程收到SIGSTOP,&nbsp;SIGSTP,&nbsp;SIGTIN,&nbsp;SIGTOU信号后停止运行运行)  

**ps工具标识进程的5种状态码:**  

D&nbsp;不可中断&nbsp;uninterruptible&nbsp;sleep&nbsp;(usually&nbsp;IO)  

R&nbsp;运行&nbsp;runnable&nbsp;(on&nbsp;run&nbsp;queue)  

S&nbsp;中断&nbsp;sleeping  

T&nbsp;停止&nbsp;traced&nbsp;or&nbsp;stopped  

Z&nbsp;僵死&nbsp;a&nbsp;defunct&nbsp;(”zombie”)&nbsp;process  

**实例1：显示所有进程信息**  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;-A  

PID&nbsp;TTY&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TIME&nbsp;CMD  

1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;init  

2&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:01&nbsp;migration/0  

3&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;ksoftirqd/0  

4&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:01&nbsp;migration/1  

5&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;ksoftirqd/1  

6&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:29:57&nbsp;events/0  

7&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;events/1  

8&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;khelper  

49&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;kthread  

54&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;kblockd/0  

55&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;kblockd/1  

56&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;kacpid  

217&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;cqueue/0  

……省略部分结果  

**实例2：显示指定用户信息**  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;-u&nbsp;root  

PID&nbsp;TTY&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TIME&nbsp;CMD  

1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;init  

2&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:01&nbsp;migration/0  

3&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;ksoftirqd/0  

4&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:01&nbsp;migration/1  

5&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;ksoftirqd/1  

6&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:29:57&nbsp;events/0  

7&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;events/1  

8&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;khelper  

49&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;kthread  

54&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;kblockd/0  

55&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;kblockd/1  

56&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;kacpid  

……省略部分结果  

**实例3：显示所有进程信息，连同命令行**  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;-ef  

UID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PID&nbsp;&nbsp;PPID&nbsp;&nbsp;C&nbsp;STIME&nbsp;TTY&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TIME&nbsp;CMD  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;init&nbsp;[3]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:01&nbsp;[migration/0]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;[ksoftirqd/0]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:01&nbsp;[migration/1]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;[ksoftirqd/1]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:29:57&nbsp;[events/0]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;[events/1]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;[khelper]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;49&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;[kthread]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;54&nbsp;&nbsp;&nbsp;&nbsp;49&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;[kblockd/0]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;55&nbsp;&nbsp;&nbsp;&nbsp;49&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;[kblockd/1]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;56&nbsp;&nbsp;&nbsp;&nbsp;49&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;[kacpid]  

……省略部分结果  

**实例4：&nbsp;ps&nbsp;与grep&nbsp;常用组合用法，查找特定进程**  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;-ef|grep&nbsp;ssh  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2720&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;/usr/sbin/sshd  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17394&nbsp;&nbsp;2720&nbsp;&nbsp;0&nbsp;14:58&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;sshd:&nbsp;root@pts/0  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17465&nbsp;17398&nbsp;&nbsp;0&nbsp;15:57&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;ssh  

**实例5：将目前属于您自己这次登入的&nbsp;PID&nbsp;与相关信息列示出来**  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;-l  

F&nbsp;S&nbsp;&nbsp;&nbsp;UID&nbsp;&nbsp;&nbsp;PID&nbsp;&nbsp;PPID&nbsp;&nbsp;C&nbsp;PRI&nbsp;&nbsp;NI&nbsp;ADDR&nbsp;SZ&nbsp;WCHAN&nbsp;&nbsp;TTY&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TIME&nbsp;CMD  

4&nbsp;S&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;17398&nbsp;17394&nbsp;&nbsp;0&nbsp;&nbsp;75&nbsp;&nbsp;&nbsp;0&nbsp;-&nbsp;16543&nbsp;wait&nbsp;&nbsp;&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;bash  

4&nbsp;R&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;17469&nbsp;17398&nbsp;&nbsp;0&nbsp;&nbsp;77&nbsp;&nbsp;&nbsp;0&nbsp;-&nbsp;15877&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;ps  

**说明：**  

各相关信息的意义：  

F&nbsp;代表这个程序的旗标&nbsp;(flag)，&nbsp;4&nbsp;代表使用者为&nbsp;super&nbsp;user  

S&nbsp;代表这个程序的状态&nbsp;(STAT)，关于各&nbsp;STAT&nbsp;的意义将在内文介绍  

UID&nbsp;程序被该&nbsp;UID&nbsp;所拥有  

PID&nbsp;就是这个程序的&nbsp;进程ID  

PPID&nbsp;则是其上级父程序的进程ID  

C&nbsp;CPU&nbsp;使用的资源百分比  

PRI&nbsp;这个是&nbsp;Priority&nbsp;(优先执行序)&nbsp;的缩写，详细后面介绍  

NI&nbsp;这个是&nbsp;Nice&nbsp;值，在下一小节我们会持续介绍  

ADDR&nbsp;这个是&nbsp;kernel&nbsp;function，指出该程序在内存的那个部分。如果是个&nbsp;running的程序，一般就是&nbsp;"-"  

SZ&nbsp;使用掉的内存大小  

WCHAN&nbsp;目前这个程序是否正在运作当中，若为&nbsp;-&nbsp;表示正在运作  

TTY&nbsp;登入者的终端机位置  

TIME&nbsp;使用掉的&nbsp;CPU&nbsp;时间。  

CMD&nbsp;所下达的指令为何在预设的情况下，&nbsp;ps&nbsp;仅会列出与目前所在的&nbsp;bash&nbsp;shell&nbsp;有关的&nbsp;PID&nbsp;而已，所以，&nbsp;当我使用&nbsp;ps&nbsp;-l&nbsp;的时候，只有三个&nbsp;PID。  

**实例6：列出目前所有的正在内存当中的程序**  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;aux  

USER&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PID&nbsp;%CPU&nbsp;%MEM&nbsp;&nbsp;&nbsp;&nbsp;VSZ&nbsp;&nbsp;&nbsp;RSS&nbsp;TTY&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STAT&nbsp;START&nbsp;&nbsp;&nbsp;TIME&nbsp;COMMAND  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;10368&nbsp;&nbsp;&nbsp;676&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ss&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;init&nbsp;[3]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&lt;&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:01&nbsp;[migration/0]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SN&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;[ksoftirqd/0]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&lt;&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:01&nbsp;[migration/1]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SN&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;[ksoftirqd/1]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&lt;&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;29:57&nbsp;[events/0]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&lt;&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;[events/1]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&lt;&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;[khelper]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;49&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&lt;&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;[kthread]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;54&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&lt;&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;[kblockd/0]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;55&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&lt;&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;[kblockd/1]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;56&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;S&lt;&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;[kacpid]  

……省略部分结果  

**说明：**  

USER：该&nbsp;process&nbsp;属于那个使用者账号的  

PID&nbsp;：该&nbsp;process&nbsp;的号码  

%CPU：该&nbsp;process&nbsp;使用掉的&nbsp;CPU&nbsp;资源百分比  

%MEM：该&nbsp;process&nbsp;所占用的物理内存百分比  

VSZ&nbsp;：该&nbsp;process&nbsp;使用掉的虚拟内存量&nbsp;(Kbytes)  

RSS&nbsp;：该&nbsp;process&nbsp;占用的固定的内存量&nbsp;(Kbytes)  

TTY&nbsp;：该&nbsp;process&nbsp;是在那个终端机上面运作，若与终端机无关，则显示&nbsp;?，另外，&nbsp;tty1-tty6&nbsp;是本机上面的登入者程序，若为&nbsp;pts/0&nbsp;等等的，则表示为由网络连接进主机的程序。  

STAT：该程序目前的状态，主要的状态有  

R&nbsp;：该程序目前正在运作，或者是可被运作  

S&nbsp;：该程序目前正在睡眠当中&nbsp;(可说是&nbsp;idle&nbsp;状态)，但可被某些讯号&nbsp;(signal)&nbsp;唤醒。  

T&nbsp;：该程序目前正在终止或者是停止了  

Z&nbsp;：该程序应该已经终止，但是其父程序却无法正常的终止他，造成&nbsp;zombie&nbsp;(疆尸)&nbsp;程序的状态  

START：该&nbsp;process&nbsp;被触发启动的时间  

TIME&nbsp;：该&nbsp;process&nbsp;实际使用&nbsp;CPU&nbsp;运作的时间  

COMMAND：该程序的实际指令  

**实例7：列出类似程序树的程序显示**  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;-axjf  

Warning:&nbsp;bad&nbsp;syntax,&nbsp;perhaps&nbsp;a&nbsp;bogus&nbsp;'-'?&nbsp;See&nbsp;/usr/share/doc/procps-3.2.7/FAQ  

PPID&nbsp;&nbsp;&nbsp;PID&nbsp;&nbsp;PGID&nbsp;&nbsp;&nbsp;SID&nbsp;TTY&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TPGID&nbsp;STAT&nbsp;&nbsp;&nbsp;UID&nbsp;&nbsp;&nbsp;TIME&nbsp;COMMAND  

0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;Ss&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:00&nbsp;init&nbsp;[3]  

1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;S&lt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:01&nbsp;[migration/0]  

1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;SN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:00&nbsp;[ksoftirqd/0]  

1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;S&lt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:01&nbsp;[migration/1]  

1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;SN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:00&nbsp;[ksoftirqd/1]  

1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;S&lt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;29:58&nbsp;[events/0]  

1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;S&lt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:00&nbsp;[events/1]  

1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;S&lt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:00&nbsp;[khelper]  

1&nbsp;&nbsp;&nbsp;&nbsp;49&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;S&lt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:00&nbsp;[kthread]  

49&nbsp;&nbsp;&nbsp;&nbsp;54&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;S&lt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:00&nbsp;&nbsp;\_&nbsp;[kblockd/0]  

49&nbsp;&nbsp;&nbsp;&nbsp;55&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;S&lt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:00&nbsp;&nbsp;\_&nbsp;[kblockd/1]  

49&nbsp;&nbsp;&nbsp;&nbsp;56&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-1&nbsp;S&lt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0:00&nbsp;&nbsp;\_&nbsp;[kacpid]  

**实例8：找出与&nbsp;cron&nbsp;与&nbsp;syslog&nbsp;这两个服务有关的&nbsp;PID&nbsp;号码**  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;aux&nbsp;|&nbsp;egrep&nbsp;'(cron|syslog)'  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2682&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;83384&nbsp;&nbsp;2000&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sl&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;/sbin/rsyslogd&nbsp;-i&nbsp;/var/run/syslogd.pid&nbsp;-c&nbsp;5  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2735&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;74812&nbsp;&nbsp;1140&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ss&nbsp;&nbsp;&nbsp;Nov02&nbsp;&nbsp;&nbsp;0:00&nbsp;crond  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17475&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;61180&nbsp;&nbsp;&nbsp;832&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;S+&nbsp;&nbsp;&nbsp;16:27&nbsp;&nbsp;&nbsp;0:00&nbsp;egrep&nbsp;(cron|syslog)  

**其他实例：**  

1.&nbsp;可以用&nbsp;|&nbsp;管道和&nbsp;more&nbsp;连接起来分页查看  

ps&nbsp;-aux&nbsp;|more  

2.&nbsp;把所有进程显示出来，并输出到ps001.txt文件  

ps&nbsp;-aux&nbsp;&gt;&nbsp;ps001.txt  

3.&nbsp;输出指定的字段  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;-o&nbsp;pid,ppid,pgrp,session,tpgid,comm  

PID&nbsp;&nbsp;PPID&nbsp;&nbsp;PGRP&nbsp;&nbsp;SESS&nbsp;TPGID&nbsp;COMMAND  

17398&nbsp;17394&nbsp;17398&nbsp;17398&nbsp;17478&nbsp;bash  

17478&nbsp;17398&nbsp;17478&nbsp;17398&nbsp;17478&nbsp;ps  

### pstree,树状显示进程  

**pstree [-a] [-c] [-h|-Hpid] [-l] [-n] [-p] [-u] [-G|-U] [pid|user]**  

以树状图显示进程，只显示进程的名字，且相同进程合并显示。  

选项和参数：  

-a 相同名称的进程不合并显示，并且会显示命令行参数，如果是被记忆体置换出去的行程则会加上括号  

-c 如果有重覆的行程名, 则分开列出，预设值是会在前面加上\*  

-p 显示进程PID  

pid 显示进程PID为pid的进程以及子孙进程  

将所有行程以树状图显示, 树状图将会以pid (如果有指定) 或是以init 这个基本行程为根(root) ,如果有指定使用者id, 则树状图会只显示该使用者所拥有的行程。  

在Linux系统中，系统调用fork 可以创建子进程，通过子shell也可以创建子进程，Linux系统中进程之间的关系天生就是一棵树，树的根就是进程PID为1的init进程。  

范例：  

**\$ pstree**  

init-+-amd  

|-apmd  

|-atd  

|-httpd---10\*[httpd]  

\$ **pstree -p**  

init(1)-+-amd(447)  

|-apmd(105)  

|-atd(339)  

\$ **pstree -c**  

init-+-amd  

|-apmd  

|-atd  

|-httpd-+-httpd  

|-httpd  

|-httpd  

|-httpd  

\# **pstree 2701**  

sshd-+-sshd---bash---update\_and\_rest---cvs  

|-sshd---bash---pstree  

\`-sshd---bash  

\# **pstree -p 2701**  

sshd(2701)-+-sshd(6745)---bash(6749)---update\_and\_rest(14193)---cvs(14194)  

|-sshd(12626)---bash(12630)---pstree(15588)  

\`-sshd(13324)---bash(13328)  

### [top,实时显示进程的资源占用情况](http://www.cnblogs.com/peida/archive/2012/12/24/2831353.html)  

**\$&nbsp;top**  

**\$ top -hv|-bcHiOSs -d secs -n max -u|U user -p pid -o fld -w [cols]**  

-b&nbsp;以批处理模式显示程序信息  

-c&nbsp;显示完整的命令，包括命令名称、路径、参数等  

-I&nbsp;忽略失效过程  

-s&nbsp;保密模式。使用者将不能利用交互式指令来对进程下命令。  

-S&nbsp;以累积模式显示程序信息  

-d&nbsp;sec表示更新周期为sec秒  

-u user &nbsp;指定用户名  

-p pid 显示指定进程的信息。  

-n max&nbsp;设置更新显示的次数，更新max次后退出。  

显示当前系统正在执行的进程的相关信息，包括进程ID、内存占用率、CPU占用率等  

top是一个**动态**显示过程，即可以通过用户按键来不断刷新当前状态。如果在前台执行该命令，它将独占前台，直到用户终止该程序为止。比较准确的说，top命令提供了**实时**的对系统处理器的状态监视。它将显示系统中CPU最“敏感”的任务列表。该命令可以按CPU使用。内存使用和执行时间对任务进行排序；而且该命令的很多特性都可以通过交互式命令或者在个人定制文件中进行设定。  

**使用技巧**  

1.多核CPU监控  

在top基本视图中，按键盘数字“1”，可监控每个逻辑CPU的状况，再按数字键1，就会返回到top基本视图界面。  

2.高亮显示当前运行进程  

敲击键盘“b”(打开/关闭加亮效果)。可以通过敲击“y”键关闭或打开运行态进程的加亮效果。  

3.进程字段排序  

默认进入top时，各进程是按照CPU的占用量来排序的。敲击键盘“x”(打开/关闭排序列的加亮效果)。  

4.通过”shift&nbsp;+&nbsp;&gt;”或”shift&nbsp;+&nbsp;&lt;”可以向右或左改变排序列  

**top交互命令**  

在top&nbsp;命令执行过程中可以使用的一些交互命令。这些命令都是单字母的，如果在命令行中使用了s&nbsp;选项，&nbsp;其中一些命令可能会被屏蔽。  

h&nbsp;显示帮助画面，给出一些简短的命令总结说明  

k&nbsp;终止一个进程。  

i&nbsp;忽略闲置和僵死进程。这是一个开关式命令。  

q&nbsp;退出程序  

r&nbsp;重新安排一个进程的优先级别  

S&nbsp;切换到累计模式  

s&nbsp;改变两次刷新之间的延迟时间(单位为s)，如果有小数，就换算成m&nbsp;s。输入0值则系统将不断刷新，默认值是5&nbsp;s  

f或者F&nbsp;从当前显示中添加或者删除项目  

o或者O&nbsp;改变显示项目的顺序  

l&nbsp;切换显示平均负载和启动时间信息  

m&nbsp;切换显示内存信息  

t&nbsp;切换显示进程和CPU状态信息  

c&nbsp;切换显示命令名称和完整命令行  

M&nbsp;根据驻留内存大小进行排序  

P&nbsp;根据CPU使用百分比大小进行排序  

T&nbsp;根据时间/累计时间进行排序  

W&nbsp;将当前设置写入\~/。toprc文件中  

**实例：显示进程信息**  

[root@TG1704&nbsp;log]#&nbsp;top  

top&nbsp;-&nbsp;14:06:23&nbsp;up&nbsp;70&nbsp;days，&nbsp;16:44，&nbsp;&nbsp;2&nbsp;users，&nbsp;&nbsp;load&nbsp;average:&nbsp;1.25，&nbsp;1.32，&nbsp;1.35  

Tasks:&nbsp;206&nbsp;total，&nbsp;&nbsp;&nbsp;1&nbsp;running，&nbsp;205&nbsp;sleeping，&nbsp;&nbsp;&nbsp;0&nbsp;stopped，&nbsp;&nbsp;&nbsp;0&nbsp;zombie  

Cpu(s):&nbsp;&nbsp;5.9%us，&nbsp;&nbsp;3.4%sy，&nbsp;&nbsp;0.0%ni，&nbsp;90.4%id，&nbsp;&nbsp;0.0%wa，&nbsp;&nbsp;0.0%hi，&nbsp;&nbsp;0.2%si，&nbsp;&nbsp;0.0%st  

Mem:&nbsp;&nbsp;32949016k&nbsp;total，&nbsp;14411180k&nbsp;used，&nbsp;18537836k&nbsp;free，&nbsp;&nbsp;&nbsp;169884k&nbsp;buffers  

Swap:&nbsp;32764556k&nbsp;total，&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0k&nbsp;used，&nbsp;32764556k&nbsp;free，&nbsp;&nbsp;3612636k&nbsp;cached  

PID&nbsp;USER&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PR&nbsp;&nbsp;NI&nbsp;&nbsp;VIRT&nbsp;&nbsp;RES&nbsp;&nbsp;SHR&nbsp;S&nbsp;%CPU&nbsp;%MEM&nbsp;&nbsp;&nbsp;&nbsp;TIME+&nbsp;&nbsp;COMMAND  

28894&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22&nbsp;&nbsp;&nbsp;0&nbsp;1501m&nbsp;405m&nbsp;&nbsp;10m&nbsp;S&nbsp;52.2&nbsp;&nbsp;1.3&nbsp;&nbsp;&nbsp;2534:16&nbsp;java  

18249&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;18&nbsp;&nbsp;&nbsp;0&nbsp;3201m&nbsp;1.9g&nbsp;&nbsp;11m&nbsp;S&nbsp;35.9&nbsp;&nbsp;6.0&nbsp;569:39.41&nbsp;java  

2808&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;25&nbsp;&nbsp;&nbsp;0&nbsp;3333m&nbsp;1.0g&nbsp;&nbsp;11m&nbsp;S&nbsp;24.3&nbsp;&nbsp;3.1&nbsp;526:51.85&nbsp;java  

25668&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;23&nbsp;&nbsp;&nbsp;0&nbsp;3180m&nbsp;704m&nbsp;&nbsp;11m&nbsp;S&nbsp;14.0&nbsp;&nbsp;2.2&nbsp;360:44.53&nbsp;java  

574&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;25&nbsp;&nbsp;&nbsp;0&nbsp;3168m&nbsp;611m&nbsp;&nbsp;10m&nbsp;S&nbsp;12.6&nbsp;&nbsp;1.9&nbsp;556:59.63&nbsp;java  

1599&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20&nbsp;&nbsp;&nbsp;0&nbsp;3237m&nbsp;1.9g&nbsp;&nbsp;11m&nbsp;S&nbsp;12.3&nbsp;&nbsp;6.2&nbsp;262:01.14&nbsp;java  

1008&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21&nbsp;&nbsp;&nbsp;0&nbsp;3147m&nbsp;842m&nbsp;&nbsp;10m&nbsp;S&nbsp;&nbsp;0.3&nbsp;&nbsp;2.6&nbsp;&nbsp;&nbsp;4:31.08&nbsp;java  

13823&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;23&nbsp;&nbsp;&nbsp;0&nbsp;3031m&nbsp;2.1g&nbsp;&nbsp;10m&nbsp;S&nbsp;&nbsp;0.3&nbsp;&nbsp;6.8&nbsp;176:57.34&nbsp;java  

28218&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15&nbsp;&nbsp;&nbsp;0&nbsp;12760&nbsp;1168&nbsp;&nbsp;808&nbsp;R&nbsp;&nbsp;0.3&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:01.43&nbsp;top  

29062&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20&nbsp;&nbsp;&nbsp;0&nbsp;1241m&nbsp;227m&nbsp;&nbsp;10m&nbsp;S&nbsp;&nbsp;0.3&nbsp;&nbsp;0.7&nbsp;&nbsp;&nbsp;2:07.32&nbsp;java  

1&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15&nbsp;&nbsp;&nbsp;0&nbsp;10368&nbsp;&nbsp;684&nbsp;&nbsp;572&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;1:30.85&nbsp;init  

2&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:01.01&nbsp;migration/0  

3&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34&nbsp;&nbsp;19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.00&nbsp;ksoftirqd/0  

4&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.00&nbsp;watchdog/0  

5&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.80&nbsp;migration/1  

6&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34&nbsp;&nbsp;19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.00&nbsp;ksoftirqd/1  

7&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.00&nbsp;watchdog/1  

8&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:20.59&nbsp;migration/2  

9&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34&nbsp;&nbsp;19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.09&nbsp;ksoftirqd/2  

10&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.00&nbsp;watchdog/2  

11&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:23.66&nbsp;migration/3  

12&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34&nbsp;&nbsp;19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.03&nbsp;ksoftirqd/3  

13&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.00&nbsp;watchdog/3  

14&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:20.29&nbsp;migration/4  

15&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34&nbsp;&nbsp;19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.07&nbsp;ksoftirqd/4  

16&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.00&nbsp;watchdog/4  

17&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:23.07&nbsp;migration/5  

18&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34&nbsp;&nbsp;19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.07&nbsp;ksoftirqd/5  

19&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.00&nbsp;watchdog/5  

20&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:17.16&nbsp;migration/6  

21&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34&nbsp;&nbsp;19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.05&nbsp;ksoftirqd/6  

22&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:00.00&nbsp;watchdog/6  

23&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RT&nbsp;&nbsp;-5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;S&nbsp;&nbsp;0.0&nbsp;&nbsp;0.0&nbsp;&nbsp;&nbsp;0:58.28&nbsp;migration/7  

**说明：**  

**统计信息区：**  

前五行是当前系统情况整体的统计信息区。下面我们看每一行信息的具体意义。  

**第一行，任务队列信息，同&nbsp;uptime&nbsp;命令的执行结果，具体参数说明情况如下：**  

14:06:23&nbsp;—&nbsp;当前系统时间  

up&nbsp;70&nbsp;days，&nbsp;16:44&nbsp;—&nbsp;系统已经运行了70天16小时44分钟(在这期间系统没有重启过的吆！)  

2&nbsp;users&nbsp;—&nbsp;当前有2个用户登录系统  

load&nbsp;average:&nbsp;1.15，&nbsp;1.42，&nbsp;1.44&nbsp;—&nbsp;load&nbsp;average后面的三个数分别是1分钟、5分钟、15分钟的负载情况。  

load&nbsp;average数据是每隔5秒钟检查一次活跃的进程数，然后按特定算法计算出的数值。如果这个数除以逻辑CPU的数量，结果高于5的时候就表明系统在超负荷运转了。  

**第二行，Tasks&nbsp;—&nbsp;任务(进程)，具体信息说明如下：**  

系统现在共有206个进程，其中处于运行中的有1个，205个在休眠(sleep)，stoped状态的有0个，zombie状态(僵尸)的有0个。  

**第三行，cpu状态信息，具体属性说明如下：**  

5.9%us&nbsp;—&nbsp;用户空间占用CPU的百分比.  

3.4%&nbsp;sy&nbsp;—&nbsp;内核空间占用CPU的百分比.  

0.0%&nbsp;ni&nbsp;—&nbsp;改变过优先级的进程占用CPU的百分比  

90.4%&nbsp;id&nbsp;—&nbsp;空闲CPU百分比  

0.0%&nbsp;wa&nbsp;—&nbsp;IO等待占用CPU的百分比  

0.0%&nbsp;hi&nbsp;—&nbsp;硬中断(Hardware&nbsp;IRQ)占用CPU的百分比  

0.2%&nbsp;si&nbsp;—&nbsp;软中断(Software&nbsp;Interrupts)占用CPU的百分比  

**备注：在这里CPU的使用比率和windows概念不同，需要理解linux系统用户空间和内核空间的相关知识！**  

**第四行,内存状态，具体信息如下：**  

32949016k&nbsp;total&nbsp;—&nbsp;物理内存总量(32GB)  

14411180k&nbsp;used&nbsp;—&nbsp;使用中的内存总量(14GB)  

18537836k&nbsp;free&nbsp;—&nbsp;空闲内存总量(18GB)  

169884k&nbsp;buffers&nbsp;—&nbsp;缓存的内存量&nbsp;(169M)  

**第五行，swap交换分区信息，具体信息说明如下：**  

32764556k&nbsp;total&nbsp;—&nbsp;交换区总量(32GB)  

0k&nbsp;used&nbsp;—&nbsp;使用的交换区总量(0K)  

32764556k&nbsp;free&nbsp;—&nbsp;空闲交换区总量(32GB)  

3612636k&nbsp;cached&nbsp;—&nbsp;缓冲的交换区总量(3.6GB)  

备注：  

第四行中使用中的内存总量(used)指的是现在系统内核控制的内存数，空闲内存总量(free)是内核还未纳入其管控范围的数量。纳入内核管理的内存不见得都在使用中，还包括过去使用过的现在可以被重复利用的内存，内核并不把这些可被重新使用的内存交还到free中去，因此在linux上free内存会越来越少，但不用为此担心。  

如果出于习惯去**计算可用内存数**，这里有个近似的计算公式：第四行的free&nbsp;+&nbsp;第四行的buffers&nbsp;+&nbsp;第五行的cached，按这个公式此台服务器的可用内存：18537836k&nbsp;+169884k&nbsp;+3612636k&nbsp;=&nbsp;22GB左右。  

对于内存监控，在top里我们要时刻监控第五行swap交换分区的used，如果这个数值在不断的变化，说明内核在不断进行内存和swap的数据交换，这是真正的内存不够用了。  

**第六行，空行。**  

**第七行以下：各进程(任务)的状态监控，项目列信息说明如下：**  

PID&nbsp;—&nbsp;进程id  

USER&nbsp;—&nbsp;进程所有者  

PR&nbsp;—&nbsp;进程优先级  

NI&nbsp;—&nbsp;nice值。负值表示高优先级，正值表示低优先级  

VIRT&nbsp;—&nbsp;进程使用的虚拟内存总量，单位kb。VIRT=SWAP+RES  

RES&nbsp;—&nbsp;进程使用的、未被换出的物理内存大小，单位kb。RES=CODE+DATA  

SHR&nbsp;—&nbsp;共享内存大小，单位kb  

S&nbsp;—&nbsp;进程状态。D=不可中断的睡眠状态&nbsp;R=运行&nbsp;S=睡眠&nbsp;T=跟踪/停止&nbsp;Z=僵尸进程  

%CPU&nbsp;—&nbsp;上次更新到现在的CPU时间占用百分比  

%MEM&nbsp;—&nbsp;进程使用的物理内存百分比  

TIME+&nbsp;—&nbsp;进程使用的CPU时间总计，单位1/100秒  

COMMAND&nbsp;—&nbsp;进程名称(命令名/命令行)  

### kill,终止进程  

#### kill详解  

\$&nbsp;ps&nbsp;-ef | grep&nbsp;vim  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3268&nbsp;&nbsp;2884&nbsp;&nbsp;0&nbsp;16:21&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;vim&nbsp;install。log  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3370&nbsp;&nbsp;2822&nbsp;&nbsp;0&nbsp;16:21&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;vim  

\$&nbsp;kill&nbsp;3268  

\$ kill -9 pid //-9 强行终止进程  

\$ kill -HUP 456 //重跑pid为456的进程  

**kill [-s signal | -p ] [ -a ] pid …**  

**kill -l [signal]** //列出所有信号名称  

向指定的进程发送信号或终止进程。kill送出一个特定的信号给进程id为pid的进程，进程收到该信号后做特定的动作。如果没有指定信号，默认发送终止(SIGTERM)信号。如果仍无法终止该程序可用“-KILL”参数，其发送的信号为SIGKILL(9)&nbsp;，将强制结束进程。  

**选项和参数：**  

-l&nbsp;&nbsp;列出所有可用的信号名称。若果不加信号的编号参数，则使用“-l”参数会列出全部的信号名称。  

-a&nbsp;&nbsp;当处理当前进程时，不限制命令名和进程号的对应关系  

-p&nbsp;&nbsp;打印pid，并不送出信号。  

-s (signal): 指定发送信号，可用的信号有HUP(1)、KILL(9)、TERM(15)，分别表示重跑、强制杀死、结束。  

-u&nbsp;&nbsp;指定用户  

使用ps命令或者jobs&nbsp;命令可以查看进程号。  

root用户将影响用户的进程，非root用户只能影响自己的进程。  

kill发送的信号大部份都是用来杀掉process的SIGKILL或SIGHUP，因此称为kill。  

Linux中的kill命令用来终止指定的进程(terminate&nbsp;a&nbsp;process)的运行，是Linux下进程管理的常用命令。通常，终止一个**前台**进程可以使用Ctrl+C键，但是，对于一个**后台**进程就须用kill命令来终止，我们就需要先使用ps/pidof/pstree/top等工具获取进程PID，然后使用kill命令来杀掉该进程。kill命令是通过向进程发送指定的信号来结束相应进程的。在默认情况下，采用编号为15的SIGTERM信号。SIGTERM信号将终止所有不能捕获该信号的进程。对于那些可以捕获该信号的进程就要用编号为9的SIGKILL信号，强行“杀掉”该进程。  

**备注：**  

1、kill命令可以带信号号码选项，也可以不带。如果没有信号号码，kill命令就会发出终止信号(15)，这个信号可以被进程捕获，使得进程在退出之前可以清理并释放资源。也可以用kill向进程发送特定的信号。如：kill&nbsp;-2&nbsp;123，它的效果等同于在前台运行PID为123的进程时按下Ctrl+C键。但是，普通用户只能使用不带signal参数的kill命令或最多使用-9信号。  

2、kill可以带有进程ID号作为参数。当用kill向这些进程发送信号时，必须是这些进程的主人。如果试图撤销一个没有权限撤销的进程或撤销一个不存在的进程，就会得到一个错误信息。  

3、可以向多个进程发信号或终止它们。  

4、当kill成功地发送了信号后，shell会在屏幕上显示出进程的终止信息。有时这个信息不会马上显示，只有当按下Enter键使shell的命令提示符再次出现时，才会显示出来。  

5、应注意，信号使进程强行终止，这常会带来一些副作用，如数据丢失或者终端无法恢复到正常状态。发送信号时必须小心，只有在万不得已时，才用kill信号(9)，因为进程不能首先捕获它。要撤销所有的后台作业，可以输入kill&nbsp;0。因为有些在后台运行的命令会启动多个进程，跟踪并找到所有要杀掉的进程的PID是件很麻烦的事。这时，使用kill&nbsp;0来终止所有由当前shell启动的进程，是个有效的方法。  

6.kill命令不一定就是用来杀掉某个进程的，同样可以用来传递信号。  

man kill中对于-0信号参数的解释是：**exit** code indicates **if** a signal may be sent，一般用来测试指定PID的进程是否存  

在。kill -0 PID 向某一进程发送一个无效的信号，如果该进程存在(能够接收信号)，则echo \$?为0，否则为1，用来证明此进程是否存在。  

**实例1：列出所有信号名称**  

[root@localhost&nbsp;test6]#&nbsp;kill&nbsp;-l  

1)&nbsp;SIGHUP&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2)&nbsp;SIGINT&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3)&nbsp;SIGQUIT&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4)&nbsp;SIGILL  

5)&nbsp;SIGTRAP&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6)&nbsp;SIGABRT&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7)&nbsp;SIGBUS&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8)&nbsp;SIGFPE  

9)&nbsp;SIGKILL&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10)&nbsp;SIGUSR1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11)&nbsp;SIGSEGV&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12)&nbsp;SIGUSR2  

13)&nbsp;SIGPIPE&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;14)&nbsp;SIGALRM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15)&nbsp;SIGTERM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;16)&nbsp;SIGSTKFLT  

17)&nbsp;SIGCHLD&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;18)&nbsp;SIGCONT&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19)&nbsp;SIGSTOP&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20)&nbsp;SIGTSTP  

21)&nbsp;SIGTTIN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22)&nbsp;SIGTTOU&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;23)&nbsp;SIGURG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24)&nbsp;SIGXCPU  

25)&nbsp;SIGXFSZ&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;26)&nbsp;SIGVTALRM&nbsp;&nbsp;&nbsp;27)&nbsp;SIGPROF&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;28)&nbsp;SIGWINCH  

29)&nbsp;SIGIO&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30)&nbsp;SIGPWR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;31)&nbsp;SIGSYS&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34)&nbsp;SIGRTMIN  

35)&nbsp;SIGRTMIN+1&nbsp;&nbsp;36)&nbsp;SIGRTMIN+2&nbsp;&nbsp;37)&nbsp;SIGRTMIN+3&nbsp;&nbsp;38)&nbsp;SIGRTMIN+4  

39)&nbsp;SIGRTMIN+5&nbsp;&nbsp;40)&nbsp;SIGRTMIN+6&nbsp;&nbsp;41)&nbsp;SIGRTMIN+7&nbsp;&nbsp;42)&nbsp;SIGRTMIN+8  

43)&nbsp;SIGRTMIN+9&nbsp;&nbsp;44)&nbsp;SIGRTMIN+10&nbsp;45)&nbsp;SIGRTMIN+11&nbsp;46)&nbsp;SIGRTMIN+12  

47)&nbsp;SIGRTMIN+13&nbsp;48)&nbsp;SIGRTMIN+14&nbsp;49)&nbsp;SIGRTMIN+15&nbsp;50)&nbsp;SIGRTMAX-14  

51)&nbsp;SIGRTMAX-13&nbsp;52)&nbsp;SIGRTMAX-12&nbsp;53)&nbsp;SIGRTMAX-11&nbsp;54)&nbsp;SIGRTMAX-10  

55)&nbsp;SIGRTMAX-9&nbsp;&nbsp;56)&nbsp;SIGRTMAX-8&nbsp;&nbsp;57)&nbsp;SIGRTMAX-7&nbsp;&nbsp;58)&nbsp;SIGRTMAX-6  

59)&nbsp;SIGRTMAX-5&nbsp;&nbsp;60)&nbsp;SIGRTMAX-4&nbsp;&nbsp;61)&nbsp;SIGRTMAX-3&nbsp;&nbsp;62)&nbsp;SIGRTMAX-2  

63)&nbsp;SIGRTMAX-1&nbsp;&nbsp;64)&nbsp;SIGRTMAX  

**说明：** 只有第9种信号(SIGKILL)才可以无条件终止进程，其他信号进程都有权利忽略。 **下面是常用的信号：**  

HUP&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;终端断线  

INT&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;中断(同&nbsp;Ctrl&nbsp;+&nbsp;C)  

QUIT&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;退出(同&nbsp;Ctrl&nbsp;+&nbsp;\)  

TERM&nbsp;&nbsp;&nbsp;15&nbsp;&nbsp;&nbsp;&nbsp;终止  

KILL&nbsp;&nbsp;&nbsp;&nbsp;9&nbsp;&nbsp;&nbsp;&nbsp;强制终止  

CONT&nbsp;&nbsp;&nbsp;18&nbsp;&nbsp;&nbsp;&nbsp;继续(与STOP相反，&nbsp;fg/bg命令)  

STOP&nbsp;&nbsp;&nbsp;&nbsp;19&nbsp;&nbsp;&nbsp;&nbsp;暂停(同&nbsp;Ctrl&nbsp;+&nbsp;Z)  

**实例2：得到指定信号的数值**  

[root@localhost&nbsp;test6]#&nbsp;kill&nbsp;-l&nbsp;KILL  

9[root@localhost&nbsp;test6]#&nbsp;kill&nbsp;-l&nbsp;SIGKILL  

9[root@localhost&nbsp;test6]#&nbsp;kill&nbsp;-l&nbsp;TERM  

15[root@localhost&nbsp;test6]#&nbsp;kill&nbsp;-l&nbsp;SIGTERM  

15[root@localhost&nbsp;test6]#  

**实例3：先用ps查找进程，然后用kill杀掉**  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;-ef|grep&nbsp;vim  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3268&nbsp;&nbsp;2884&nbsp;&nbsp;0&nbsp;16:21&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;vim&nbsp;install。log  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3370&nbsp;&nbsp;2822&nbsp;&nbsp;0&nbsp;16:21&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;vim  

[root@localhost&nbsp;test6]#&nbsp;kill&nbsp;3268  

[root@localhost&nbsp;test6]#&nbsp;kill&nbsp;3268  

-bash:&nbsp;kill:&nbsp;(3268)&nbsp;-&nbsp;没有那个进程  

**实例4：彻底杀死进程**  

[root@localhost&nbsp;test6]#&nbsp;ps&nbsp;-ef|grep&nbsp;vim  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3268&nbsp;&nbsp;2884&nbsp;&nbsp;0&nbsp;16:21&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;vim&nbsp;install。log  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3370&nbsp;&nbsp;2822&nbsp;&nbsp;0&nbsp;16:21&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;vim  

[root@localhost&nbsp;test6]#&nbsp;kill&nbsp;–9&nbsp;3268  

[root@localhost&nbsp;test6]#&nbsp;kill&nbsp;3268  

-bash:&nbsp;kill:&nbsp;(3268)&nbsp;-&nbsp;没有那个进程  

[root@localhost&nbsp;test6]#  

**实例5：杀死指定用户所有进程**  

#&nbsp;kill&nbsp;-9&nbsp;\$(ps&nbsp;-ef&nbsp;|&nbsp;grep&nbsp;peidalinux)  

#&nbsp;kill&nbsp;-u&nbsp;peidalinux  

方法一，过滤出hnlinux用户进程并杀死  

**实例6：init进程是不可杀的**  

#&nbsp;ps&nbsp;-ef|grep&nbsp;init  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;init&nbsp;[3]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17563&nbsp;17534&nbsp;&nbsp;0&nbsp;17:37&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;init  

#&nbsp;kill&nbsp;-9&nbsp;1  

#&nbsp;kill&nbsp;-HUP&nbsp;1  

#&nbsp;ps&nbsp;-ef|grep&nbsp;init  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;init&nbsp;[3]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17565&nbsp;17534&nbsp;&nbsp;0&nbsp;17:38&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;init  

#&nbsp;kill&nbsp;-KILL&nbsp;1  

#&nbsp;ps&nbsp;-ef|grep&nbsp;init  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;Nov02&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;init&nbsp;[3]  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17567&nbsp;17534&nbsp;&nbsp;0&nbsp;17:38&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;init  

#  

**说明：** init是Linux系统操作中不可缺少的程序之一。所谓的init进程，它是一个由内核启动的用户级进程。内核自行启动(已经被载入内存，开始运行，并已初始化所有的设备驱动程序和数据结构等)之后，就通过启动一个用户级程序init的方式，完成引导进程。所以，init始终是第一个进程(其进程编号始终为1)。&nbsp;其它所有进程都是init进程的子孙。init进程是不可杀的！  

#### 杀掉多个进程  

kill后面可以写多个进程号，杀死多个进程。  

\$ kill -9 pid1 pid2 pid3 …  

kill和grep、xargs一起使用，杀死满足条件的多个进程  

\$ ps x|grep gas|grep -v grep |awk '{print \$1}'|xargs kill -9  

\$ ps -ef|grep LOCAL=NO|grep -v grep|cut -c 9-15|xargs kill -9  

说明：运行这条命令将会杀掉所有含有关键字"LOCAL=NO"的进程。"cut -c 9-15"是截取输入行的第9个字符到第15个字符，而这正好是进程号PID。 -- 这方法太土  

有时候需要将符合某一条件的所有进程kill掉，又不能用killall直接杀掉某一进程名称包含的所有运行中进程(我们可能只需要杀掉其中的某一类或运行指定参数命令的进程)，这个时候我们需要运用ps, grep, cut和kill一起操作。  

#### 杀掉指定名字的进程  

pidof命令获取进程名对应的进程号，  

\$ kill -9 \$(pidof goahead)  

也可以使用grep、xargs获取进程号，  

\$ ps -ef|grep goahead |grep -v grep |awk '{print \$1}'|xargs kill -9  

可以杀死符合条件的多个进程。  

在某些嵌入式设备没有xargs命令，使用\`\`和awk一起获取进程号，  

\$ kill -9 \`ps -ef|grep goahead|grep -v grep|awk '{print \$1}'\`  

如果也没有awk，可以试试cut  

\$ kill -9 \`ps -ef|grep goahead|grep -v grep| cut -c 9-15\`  

如果pidof、xargs、awk、cut都没有，那只能手动输kill命令了。  

### [killall命令](http://www.cnblogs.com/peida/archive/2012/12/21/2827366.html)  

**killall [-Z CONTEXT] [-u USER] [ -eIgiqrvw ] [ -SIGNAL ] NAME...**  

**killall -l, --list** //列出所有信号名称  

结束同名的的所有进程。  

**选项和参数：**  

-Z&nbsp;只杀死拥有scontext&nbsp;的进程  

-e&nbsp;要求匹配进程名称  

-I&nbsp;忽略小写  

-g&nbsp;杀死进程组而不是进程  

-i&nbsp;交互模式，杀死进程前先询问用户  

-l&nbsp;列出所有的已知信号名称  

-q&nbsp;不输出警告信息  

-s&nbsp;发送指定的信号  

-v&nbsp;报告信号是否成功发送  

-w&nbsp;等待进程死亡  

--help&nbsp;显示帮助信息  

--version&nbsp;显示版本显示  

Linux系统中的killall命令用于杀死指定名字的进程(kill&nbsp;processes&nbsp;by&nbsp;name)。我们可以使用kill命令杀死指定进程PID的进程，如果要找到我们需要杀死的进程，我们还需要在之前使用ps等命令再配合grep来查找进程，而killall把这两个过程合二为一，是一个很好用的命令。  

**实例：列出所有信号名称**  

\$ killall -l  

HUP INT QUIT ILL TRAP ABRT IOT BUS FPE KILL USR1 SEGV USR2 PIPE ALRM TERM  

STKFLT CHLD CONT STOP TSTP TTIN TTOU URG XCPU XFSZ VTALRM PROF WINCH IO PWR SYS  

UNUSED  

**实例1：杀死所有同名进程**  

#&nbsp;ps&nbsp;-ef|grep&nbsp;vi  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17581&nbsp;17398&nbsp;&nbsp;0&nbsp;17:51&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;vi&nbsp;test.txt  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17640&nbsp;17612&nbsp;&nbsp;0&nbsp;17:51&nbsp;pts/2&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;vi&nbsp;test.log  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17642&nbsp;17582&nbsp;&nbsp;0&nbsp;17:51&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;vi  

#&nbsp;killall&nbsp;vi  

#&nbsp;ps&nbsp;-ef|grep&nbsp;vi  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17645&nbsp;17582&nbsp;&nbsp;0&nbsp;17:52&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;vi  

**实例2：向进程发送指定信号**  

#&nbsp;vi&nbsp;&amp;  

[1]&nbsp;17646#&nbsp;killall&nbsp;-TERM&nbsp;vi  

[1]+&nbsp;&nbsp;Stopped&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vi  

#&nbsp;vi&nbsp;&amp;  

[2]&nbsp;17648#&nbsp;ps&nbsp;-ef|grep&nbsp;vi  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17646&nbsp;17582&nbsp;&nbsp;0&nbsp;17:54&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;vi  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17648&nbsp;17582&nbsp;&nbsp;0&nbsp;17:54&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;vi  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17650&nbsp;17582&nbsp;&nbsp;0&nbsp;17:55&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;vi  

[2]+&nbsp;&nbsp;Stopped&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vi  

#&nbsp;killall&nbsp;-TERM&nbsp;vi  

#&nbsp;ps&nbsp;-ef|grep&nbsp;vi  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17646&nbsp;17582&nbsp;&nbsp;0&nbsp;17:54&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;vi  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17648&nbsp;17582&nbsp;&nbsp;0&nbsp;17:54&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;vi  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17653&nbsp;17582&nbsp;&nbsp;0&nbsp;17:55&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;vi  

#&nbsp;killall&nbsp;-KILL&nbsp;vi  

[1]-&nbsp;&nbsp;已杀死&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vi  

[2]+&nbsp;&nbsp;已杀死&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vi  

#&nbsp;ps&nbsp;-ef|grep&nbsp;vi  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17656&nbsp;17582&nbsp;&nbsp;0&nbsp;17:56&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;vi  

#  

**实例3：把所有的登录后的shell给杀掉**  

#&nbsp;w  

18:01:03&nbsp;up&nbsp;41&nbsp;days，&nbsp;18:53，&nbsp;&nbsp;3&nbsp;users，&nbsp;&nbsp;load&nbsp;average:&nbsp;0.00，&nbsp;0.00，&nbsp;0.00USER&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TTY&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FROM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LOGIN@&nbsp;&nbsp;&nbsp;IDLE&nbsp;&nbsp;&nbsp;JCPU&nbsp;&nbsp;&nbsp;PCPU&nbsp;WHAT  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;14:58&nbsp;&nbsp;&nbsp;&nbsp;9:52&nbsp;&nbsp;&nbsp;0.10s&nbsp;&nbsp;0.10s&nbsp;-bash  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pts/1&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17:51&nbsp;&nbsp;&nbsp;&nbsp;0.00s&nbsp;&nbsp;0.02s&nbsp;&nbsp;0.00s&nbsp;w  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pts/2&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17:51&nbsp;&nbsp;&nbsp;&nbsp;9:24&nbsp;&nbsp;&nbsp;0.01s&nbsp;&nbsp;0.01s&nbsp;-bash  

#&nbsp;killall&nbsp;-9&nbsp;bash  

#&nbsp;w  

18:01:48&nbsp;up&nbsp;41&nbsp;days，&nbsp;18:54，&nbsp;&nbsp;1&nbsp;user，&nbsp;&nbsp;load&nbsp;average:&nbsp;0.07，&nbsp;0.02，&nbsp;0.00USER&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TTY&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FROM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LOGIN@&nbsp;&nbsp;&nbsp;IDLE&nbsp;&nbsp;&nbsp;JCPU&nbsp;&nbsp;&nbsp;PCPU&nbsp;WHAT  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;18:01&nbsp;&nbsp;&nbsp;&nbsp;0.00s&nbsp;&nbsp;0.01s&nbsp;&nbsp;0.00s&nbsp;w  

**说明：** 运行命令：killall&nbsp;-9&nbsp;bash&nbsp;后，所有bash都会被卡掉了，所以当前所有连接丢失了。需要重新连接并登录。  

### pidof,查找某个名字的进程号  

**\$ kill -9 \$(pidof goahead)** //pidof 和 kill 命令一起使用，方便。  

**\$ pidof goahead | xargs kill -9**  

没有pidof命令，也可以用如下方法：ps+grep+awk  
**\$ ps -ef | grep goahead | awk '{print \$2}'| xargs kill -9**  

**\$ ps -ef | grep goahead | grep -v grep | awk '{print \$2}'| xargs kill -9** //排除ps本身(有的系统会将ps本身也列出来)  

**一、什么是pidof命令？**  

#man pidof中的解释：  
pidof — find the process ID of a running program.  
pidof–用于查找一个运行的程序的PID。  
pidof is actually the same program as killall5;  
[root@GoGo \~]# ls -l /sbin/pidof  
lrwxrwxrwx. 1 root root 8 Aug 25 00:40 /sbin/pidof -&gt; killall5 //的确如此。  

**二、pidof命令的参数**  
-s 表示只返回1个 pid  
-x 表示同时返回运行给定程序的 shell 的 pid  
-o 表示告诉 piod 表示忽略后面给定的 pid ，可以使用多个 -o 。  
pidof is simply a (symbolic) link to the killall5 program, which should also be located in /sbin.  
When pidof is invoked with a full pathname to the program it should find the pid of, it is reasonably safe. Otherwise it  
is possible that it returns pids of running programs that happen to have the same name as the program you're after but are  
actually other programs.  
如果 是一个 fullpath 则 pidof 不会出错，但如果不是则有可能返回和给定同名的程序。  

**三、pidof命令使用实例**  

[root@GoGo \~]# pidof nginx  
1476 1475 1473 1472 1471 1470 1469 1467 1466  
[root@GoGo \~]# ps -ef | grep nginx  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1450&nbsp; 1449&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 php-fpm: pool www  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1451&nbsp; 1449&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 php-fpm: pool www  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1452&nbsp; 1449&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 php-fpm: pool www  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1453&nbsp; 1449&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 php-fpm: pool www  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1454&nbsp; 1449&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 php-fpm: pool www  
root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1466&nbsp;&nbsp;&nbsp;&nbsp; 1&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx.conf  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1467&nbsp; 1466&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 nginx: worker process  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1469&nbsp; 1466&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 nginx: worker process  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1470&nbsp; 1466&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 nginx: worker process  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1471&nbsp; 1466&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 nginx: worker process  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1472&nbsp; 1466&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 nginx: worker process  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1473&nbsp; 1466&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 nginx: worker process  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1475&nbsp; 1466&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 nginx: worker process  
nginx&nbsp;&nbsp;&nbsp;&nbsp; 1476&nbsp; 1466&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 nginx: worker process  
root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2234&nbsp; 2141&nbsp; 0 20:24 pts/1&nbsp;&nbsp;&nbsp; 00:00:00 grep nginx  
[root@GoGo \~]# ps -ef | grep nginx | awk '{print \$2}'  
1450  
1451  
1476  
1452  
1453  
[root@GoGo \~]# pidof -s nginx  
1476  
[root@GoGo \~]# pidof sshd  
2139 1163  
[root@GoGo \~]# ps -ef | grep sshd  
root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1163&nbsp;&nbsp;&nbsp;&nbsp; 1&nbsp; 0 20:16 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 /usr/sbin/sshd  
root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2139&nbsp; 1163&nbsp; 0 20:20 ?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 00:00:00 sshd: root@pts/1  

### nice,更改过的优先序来执行程序  

**nice [-n adjustment] [-adjustment] [--adjustment=adjustment] [--help] [--version] [command [arg。。。]]**  

以更改过的优先序来执行程序，如果未指定程序，则会印出目前的进程优先序，内定的adjustment为10，  

范围为-20 (最高优先序) 到19 (最低优先序)。  

选项和参数:  

-n adjustment，-adjustment，--adjustment=adjustment 皆为将该原有优先序的增加adjustment  

范例：  

\$ nice -n 1 ls //将ls 的优先序加1 并执行  

\$ nice ls  //将ls 的优先序加10 并执行  

注意:优先序(priority) 为作业系统用来决定CPU 分配的参数，Linux 使用『回合制(round-robin)』的演算法来  

做CPU 排程，优先序越高，所可能获得的CPU 时间就越多。  

### renice,重新指定一个或多个行程(Process)的优先序  

**renice priority [[-p] pid …] [[-g] pgrp …] [[-u] user …]**  

重新指定一个或多个行程(Process)的优先序(一个或多个将根据所下的参数而定)  

选项和参数:  

-p pid 重新指定行程的id 为pid 的行程的优先序  

-g pgrp 重新指定行程群组(process group)的id 为pgrp 的行程(一个或多个) 的优先序  

-u user 重新指定行程拥有者为user 的行程的优先序  

例：  

renice +1 987 -u daemon root -p 32 //将行程id为987及32的进程与进程拥有者为daemon及root的优先序号码加1  

注意:每一个行程(Process)都有一个唯一的(unique) id  

### [free](http://www.cnblogs.com/peida/archive/2012/12/25/2831814.html),显示系统内存使用情况  

**free&nbsp;[options]**  

-b&nbsp;　以Byte为单位显示内存使用情况。  

-k&nbsp;　以KB为单位显示内存使用情况。  

-m&nbsp;　以MB为单位显示内存使用情况。  

-g&nbsp;&nbsp;&nbsp;以GB为单位显示内存使用情况。  

-o&nbsp;　不显示缓冲区调节列。  

-s &lt;间隔秒数&gt;&nbsp;　持续观察内存使用状况。  

-t&nbsp;　显示内存总和列。  

-V&nbsp;　显示版本信息。  

free&nbsp;命令显示系统使用和空闲的内存情况，包括物理内存、交互区内存(swap)和内核缓冲区内存。共享内存将被忽略。  

free命令可以显示Linux系统中空闲的、已用的物理内存及swap内存，及被内核使用的buffer。在Linux系统监控的工具中，free命令是最经常使用的命令之一。  

**实例1：显示内存使用情况**  

[root@SF1150&nbsp;service]#&nbsp;free  

total&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;used&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;free&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;shared&nbsp;&nbsp;&nbsp;&nbsp;buffers&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cached  

Mem:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32940112&nbsp;&nbsp;&nbsp;30841684&nbsp;&nbsp;&nbsp;&nbsp;2098428&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;4545340&nbsp;&nbsp;&nbsp;11363424  

-/+&nbsp;buffers/cache:&nbsp;&nbsp;&nbsp;14932920&nbsp;&nbsp;&nbsp;18007192  

Swap:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32764556&nbsp;&nbsp;&nbsp;&nbsp;1944984&nbsp;&nbsp;&nbsp;30819572  

[root@SF1150&nbsp;service]#&nbsp;free&nbsp;-g  

total&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;used&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;free&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;shared&nbsp;&nbsp;&nbsp;&nbsp;buffers&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cached  

Mem:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;31&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;29&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10  

-/+&nbsp;buffers/cache:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;14&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17  

Swap:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;31&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;29  

[root@SF1150&nbsp;service]#&nbsp;free&nbsp;-m  

total&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;used&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;free&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;shared&nbsp;&nbsp;&nbsp;&nbsp;buffers&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cached  

Mem:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32168&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30119&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2048&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4438&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11097  

-/+&nbsp;buffers/cache:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;14583&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17584  

Swap:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;31996&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1899&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30097  

**说明：** 下面是对这些数值的解释：  

total:总计物理内存的大小。  

used:已使用多大。  

free:可用有多少。  

Shared:多个进程共享的内存总额。  

Buffers/cached:磁盘缓存的大小。  

第三行(-/+&nbsp;buffers/cached):  

used:已使用多大。  

free:可用有多少。  

第四行是交换分区SWAP的，也就是我们通常所说的虚拟内存。  

区别：第二行(mem)的used/free与第三行(-/+&nbsp;buffers/cache)&nbsp;used/free的区别。&nbsp;这两个的区别在于使用的角度来看，第一行是从OS的角度来看，因为对于OS，buffers/cached&nbsp;都是属于被使用，所以他的可用内存是2098428KB，已用内存是30841684KB，其中包括，内核(OS)使用+Application(X，&nbsp;oracle，etc)使用的+buffers+cached。  

第三行所指的是从应用程序角度来看，对于应用程序来说，buffers/cached&nbsp;是等于可用的，因为buffer/cached是为了提高文件读取的性能，当应用程序需在用到内存的时候，buffer/cached会很快地被回收。  

所以从应用程序的角度来说，可用内存=系统free&nbsp;memory+buffers+cached。  

如本机情况的可用内存为：  

18007156=2098428KB+4545340KB+11363424KB  

**接下来解释什么时候内存会被交换，以及按什么方交换。**  

当可用内存少于额定值的时候，就会开会进行交换。如何看额定值：  

[root@SF1150&nbsp;service]#&nbsp;cat&nbsp;/proc/meminfo  

MemTotal:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32940112&nbsp;kB  

MemFree:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2096700&nbsp;kB  

Buffers:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4545340&nbsp;kB  

Cached:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11364056&nbsp;kB  

SwapCached:&nbsp;&nbsp;&nbsp;&nbsp;1896080&nbsp;kB  

Active:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22739776&nbsp;kB  

Inactive:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7427836&nbsp;kB  

HighTotal:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;kB  

HighFree:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;kB  

LowTotal:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32940112&nbsp;kB  

LowFree:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2096700&nbsp;kB  

SwapTotal:&nbsp;&nbsp;&nbsp;&nbsp;32764556&nbsp;kB  

SwapFree:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30819572&nbsp;kB  

Dirty:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;164&nbsp;kB  

Writeback:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;kB  

AnonPages:&nbsp;&nbsp;&nbsp;&nbsp;14153592&nbsp;kB  

Mapped:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20748&nbsp;kB  

Slab:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;590232&nbsp;kB  

PageTables:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;34200&nbsp;kB  

NFS\_Unstable:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;kB  

Bounce:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;kB  

CommitLimit:&nbsp;&nbsp;49234612&nbsp;kB  

Committed\_AS:&nbsp;23247544&nbsp;kB  

VmallocTotal:&nbsp;34359738367&nbsp;kB  

VmallocUsed:&nbsp;&nbsp;&nbsp;&nbsp;278840&nbsp;kB  

VmallocChunk:&nbsp;34359459371&nbsp;kB  

HugePages\_Total:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0HugePages\_Free:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0HugePages\_Rsvd:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0Hugepagesize:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2048&nbsp;kB  

交换将通过三个途径来减少系统中使用的物理页面的个数：  

1.减少缓冲与页面cache的大小，  

2.将系统V类型的内存页面交换出去，  

3.换出或者丢弃页面。(Application&nbsp;占用的内存页，也就是物理内存不足)。  

事实上，少量地使用swap是不是影响到系统性能的。  

**那buffers和cached都是缓存，两者有什么区别呢？**  

为了提高磁盘存取效率，&nbsp;Linux做了一些精心的设计，&nbsp;除了对dentry进行缓存(用于VFS，加速文件路径名到inode的转换)，&nbsp;还采取了两种主要Cache方式：Buffer&nbsp;Cache和Page&nbsp;Cache。前者针对磁盘块的读写，后者针对文件inode的读写。这些Cache有效缩短了&nbsp;I/O系统调用(比如read，write，getdents)的时间。  

磁盘的操作有逻辑级(文件系统)和物理级(磁盘块)，这两种Cache就是分别缓存逻辑和物理级数据的。  

Page&nbsp;cache实际上是针对文件系统的，是文件的缓存，在文件层面上的数据会缓存到page&nbsp;cache。文件的逻辑层需要映射到实际的物理磁盘，这种映射关系由文件系统来完成。当page&nbsp;cache的数据需要刷新时，page&nbsp;cache中的数据交给buffer&nbsp;cache，因为Buffer&nbsp;Cache就是缓存磁盘块的。但是这种处理在2。6版本的内核之后就变的很简单了，没有真正意义上的cache操作。  

Buffer&nbsp;cache是针对磁盘块的缓存，也就是在没有文件系统的情况下，直接对磁盘进行操作的数据会缓存到buffer&nbsp;cache中，例如，文件系统的元数据都会缓存到buffer&nbsp;cache中。  

简单说来，page&nbsp;cache用来缓存文件数据，buffer&nbsp;cache用来缓存磁盘数据。在有文件系统的情况下，对文件操作，那么数据会缓存到page&nbsp;cache，如果直接采用dd等工具对磁盘进行读写，那么数据会缓存到buffer&nbsp;cache。  

所以我们看linux，只要不用swap的交换空间，就不用担心自己的内存太少。如果常常swap用很多，可能你就要考虑加物理内存了。这也是linux看内存是否够用的标准。  

如果是应用服务器的话，一般只看第二行，+buffers/cache，即对应用程序来说free的内存太少了，也是该考虑优化程序或加内存了。  

**实例2：以总和的形式显示内存的使用信息**  

[root@SF1150&nbsp;service]#&nbsp;&nbsp;free&nbsp;-t  

total&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;used&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;free&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;shared&nbsp;&nbsp;&nbsp;&nbsp;buffers&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cached  

Mem:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32940112&nbsp;&nbsp;&nbsp;30845024&nbsp;&nbsp;&nbsp;&nbsp;2095088&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;4545340&nbsp;&nbsp;&nbsp;11364324  

-/+&nbsp;buffers/cache:&nbsp;&nbsp;&nbsp;14935360&nbsp;&nbsp;&nbsp;18004752Swap:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32764556&nbsp;&nbsp;&nbsp;&nbsp;1944984&nbsp;&nbsp;&nbsp;30819572Total:&nbsp;&nbsp;&nbsp;&nbsp;65704668&nbsp;&nbsp;&nbsp;32790008&nbsp;&nbsp;&nbsp;32914660  

**实例3：周期性的查询内存使用信息**  

[root@SF1150&nbsp;service]#&nbsp;&nbsp;free&nbsp;-s&nbsp;10  

total&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;used&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;free&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;shared&nbsp;&nbsp;&nbsp;&nbsp;buffers&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cached  

Mem:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32940112&nbsp;&nbsp;&nbsp;30844528&nbsp;&nbsp;&nbsp;&nbsp;2095584&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;4545340&nbsp;&nbsp;&nbsp;11364380  

-/+&nbsp;buffers/cache:&nbsp;&nbsp;&nbsp;14934808&nbsp;&nbsp;&nbsp;18005304Swap:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32764556&nbsp;&nbsp;&nbsp;&nbsp;1944984&nbsp;&nbsp;&nbsp;30819572  

total&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;used&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;free&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;shared&nbsp;&nbsp;&nbsp;&nbsp;buffers&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cached  

Mem:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32940112&nbsp;&nbsp;&nbsp;30843932&nbsp;&nbsp;&nbsp;&nbsp;2096180&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;4545340&nbsp;&nbsp;&nbsp;11364388  

-/+&nbsp;buffers/cache:&nbsp;&nbsp;&nbsp;14934204&nbsp;&nbsp;&nbsp;18005908Swap:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32764556&nbsp;&nbsp;&nbsp;&nbsp;1944984&nbsp;&nbsp;&nbsp;30819572  

**说明：** 每10s&nbsp;执行一次命令  

### [vmstat,虚拟内存统计](http://www.cnblogs.com/peida/archive/2012/12/25/2833108.html)  

**vmstat&nbsp;[-a]&nbsp;[-n]&nbsp;[-S&nbsp;unit]&nbsp;[delay&nbsp;[&nbsp;count]]**  

**vmstat&nbsp;[-s]&nbsp;[-n]&nbsp;[-S&nbsp;unit]**  

**vmstat&nbsp;[-m]&nbsp;[-n]&nbsp;[delay&nbsp;[&nbsp;count]]**  

**vmstat&nbsp;[-d]&nbsp;[-n]&nbsp;[delay&nbsp;[&nbsp;count]]**  

**vmstat&nbsp;[-p&nbsp;disk&nbsp;partition]&nbsp;[-n]&nbsp;[delay&nbsp;[&nbsp;count]]**  

**vmstat&nbsp;[-f]**  

**vmstat&nbsp;[-V]**  

显示虚拟内存的信息  

选项和参数：  

-a：显示活跃和非活跃内存  

-f：显示从系统启动至今的fork数量&nbsp;。  

-m：显示slabinfo  

-n：只在开始时显示一次各字段名称。  

-s：显示内存相关统计信息及多种系统活动数量。  

delay：刷新时间间隔。如果不指定，只显示一条结果。  

count：刷新次数。如果不指定刷新次数，但指定了刷新时间间隔，这时刷新次数为无穷。  

-d：显示磁盘相关统计信息。  

-p：显示指定磁盘分区统计信息  

-S：使用指定单位显示。参数有&nbsp;k&nbsp;、K&nbsp;、m&nbsp;、M&nbsp;，分别代表1000、1024、1000000、1048576字节(byte)。默认单位为K(1024&nbsp;bytes)  

-V：显示vmstat版本信息。  

vmstat是Virtual&nbsp;Meomory&nbsp;Statistics(虚拟内存统计)的缩写，可对操作系统的虚拟内存、进程、CPU活动进行监控。他是对系统的整体情况进行统计，不足之处是无法对某个进程进行深入分析。vmstat&nbsp;工具提供了一种低开销的系统性能观察方式。因为&nbsp;vmstat&nbsp;本身就是低开销工具，在非常高负荷的服务器上，你需要查看并监控系统的健康情况，在控制窗口还是能够使用vmstat&nbsp;输出结果。在学习vmstat命令前，我们先了解一下Linux系统中关于物理内存和虚拟内存相关信息。  

**物理内存和虚拟内存区别：**  

我们知道，直接从物理内存读写数据要比从硬盘读写数据要快的多，因此，我们希望所有数据的读取和写入都在内存完成，而内存是有限的，这样就引出了物理内存与虚拟内存的概念。  

物理内存就是系统硬件提供的内存大小，是真正的内存，相对于物理内存，在linux下还有一个虚拟内存的概念，虚拟内存就是为了满足物理内存的不足而提出的策略，它是利用磁盘空间虚拟出的一块逻辑内存，用作虚拟内存的磁盘空间被称为交换空间(Swap&nbsp;Space)。  

作为物理内存的扩展，linux会在物理内存不足时，使用交换分区的虚拟内存，更详细的说，就是内核会将暂时不用的内存块信息写到交换空间，这样以来，物理内存得到了释放，这块内存就可以用于其它目的，当需要用到原始的内容时，这些信息会被重新从交换空间读入物理内存。  

linux的内存管理采取的是分页存取机制，为了保证物理内存能得到充分的利用，内核会在适当的时候将物理内存中不经常使用的数据块自动交换到虚拟内存中，而将经常使用的信息保留到物理内存。  

要深入了解linux内存运行机制，需要知道下面提到的几个方面：  

首先，Linux系统会不时的进行页面交换操作，以保持尽可能多的空闲物理内存，即使并没有什么事情需要内存，Linux也会交换出暂时不用的内存页面。这可以避免等待交换所需的时间。  

其次，linux进行页面交换是有条件的，不是所有页面在不用时都交换到虚拟内存，linux内核根据”最近最经常使用“算法，仅仅将一些不经常使用的页面文件交换到虚拟内存，有时我们会看到这么一个现象：linux物理内存还有很多，但是交换空间也使用了很多。其实，这并不奇怪，例如，一个占用很大内存的进程运行时，需要耗费很多内存资源，此时就会有一些不常用页面文件被交换到虚拟内存中，但后来这个占用很多内存资源的进程结束并释放了很多内存时，刚才被交换出去的页面文件并不会自动的交换进物理内存，除非有这个必要，那么此刻系统物理内存就会空闲很多，同时交换空间也在被使用，就出现了刚才所说的现象了。关于这点，不用担心什么，只要知道是怎么一回事就可以了。  

最后，交换空间的页面在使用时会首先被交换到物理内存，如果此时没有足够的物理内存来容纳这些页面，它们又会被马上交换出去，如此以来，虚拟内存中可能没有足够空间来存储这些交换页面，最终会导致linux出现假死机、服务异常等问题，linux虽然可以在一段时间内自行恢复，但是恢复后的系统已经基本不可用了。  

因此，合理规划和设计linux内存的使用，是非常重要的。  

**虚拟内存原理：**  

在系统中运行的每个进程都需要使用到内存，但不是每个进程都需要每时每刻使用系统分配的内存空间。当系统运行所需内存超过实际的物理内存，内核会释放某些进程所占用但未使用的部分或所有物理内存，将这部分资料存储在磁盘上直到进程下一次调用，并将释放出的内存提供给有需要的进程使用。  

在Linux内存管理中，主要是通过“调页Paging”和“交换Swapping”来完成上述的内存调度。调页算法是将内存中最近不常使用的页面换到磁盘上，把活动页面保留在内存中供进程使用。交换技术是将整个进程，而不是部分页面，全部交换到磁盘上。  

分页(Page)写入磁盘的过程被称作Page-Out，分页(Page)从磁盘重新回到内存的过程被称作Page-In。当内核需要一个分页时，但发现此分页不在物理内存中(因为已经被Page-Out了)，此时就发生了分页错误(Page&nbsp;Fault)。  

当系统内核发现可运行内存变少时，就会通过Page-Out来释放一部分物理内存。经管Page-Out不是经常发生，但是如果Page-out频繁不断的发生，直到当内核管理分页的时间超过运行程序的时间时，系统效能会急剧下降。这时的系统已经运行非常慢或进入暂停状态，这种状态亦被称作thrashing(颠簸)。  

**实例1：显示虚拟内存使用情况**  

#&nbsp;vmstat&nbsp;5&nbsp;6  
procs&nbsp;-----------memory----------&nbsp;---swap--&nbsp;-----io----&nbsp;--system--&nbsp;-----cpu------  
&nbsp;r&nbsp;&nbsp;b&nbsp;&nbsp;&nbsp;swpd&nbsp;&nbsp;&nbsp;free&nbsp;&nbsp;&nbsp;buff&nbsp;&nbsp;cache&nbsp;&nbsp;&nbsp;si&nbsp;&nbsp;&nbsp;so&nbsp;&nbsp;&nbsp;&nbsp;bi&nbsp;&nbsp;&nbsp;&nbsp;bo&nbsp;&nbsp;&nbsp;in&nbsp;&nbsp;&nbsp;cs&nbsp;us&nbsp;sy&nbsp;id&nbsp;wa&nbsp;st  
&nbsp;0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029876&nbsp;199616&nbsp;690980&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  
&nbsp;0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029752&nbsp;199616&nbsp;690980&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;41&nbsp;1009&nbsp;&nbsp;&nbsp;39&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  
&nbsp;0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029752&nbsp;199616&nbsp;690980&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;1004&nbsp;&nbsp;&nbsp;36&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  
&nbsp;0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029752&nbsp;199616&nbsp;690980&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;1004&nbsp;&nbsp;&nbsp;36&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  
&nbsp;0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029752&nbsp;199616&nbsp;690980&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;1003&nbsp;&nbsp;&nbsp;33&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  

0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029752&nbsp;199616&nbsp;690980&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;1003&nbsp;&nbsp;&nbsp;33&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  

**说明：**  

字段说明：  

Procs(进程)：  

r:&nbsp;运行队列中进程数量  

b:&nbsp;等待IO的进程数量  

Memory(内存)：  

swpd:&nbsp;使用虚拟内存大小  

free:&nbsp;可用内存大小  

buff:&nbsp;用作缓冲的内存大小  

cache:&nbsp;用作缓存的内存大小  

Swap：  

si:&nbsp;每秒从交换区写到内存的大小  

so:&nbsp;每秒写入交换区的内存大小  

IO：(现在的Linux版本块的大小为1024bytes)  

bi:&nbsp;每秒读取的块数  

bo:&nbsp;每秒写入的块数  

系统：  

in:&nbsp;每秒中断数，包括时钟中断。  

cs:&nbsp;每秒上下文切换数。  

CPU(以百分比表示)：  

us:&nbsp;用户进程执行时间(user&nbsp;time)  

sy:&nbsp;系统进程执行时间(system&nbsp;time)  

id:&nbsp;空闲时间(包括IO等待时间)，中央处理器的空闲时间&nbsp;。以百分比表示。  

wa:&nbsp;等待IO时间  

备注：&nbsp;如果&nbsp;r经常大于&nbsp;4&nbsp;，且id经常少于40，表示cpu的负荷很重。如果pi，po&nbsp;长期不等于0，表示内存不足。如果disk&nbsp;经常不等于0，&nbsp;且在&nbsp;b中的队列&nbsp;大于3，&nbsp;表示&nbsp;io性能不好。Linux在具有高稳定性、可靠性的同时，具有很好的可伸缩性和扩展性，能够针对不同的应用和硬件环境调整，优化出满足当前应用需要的最佳性能。因此企业在维护Linux系统、进行系统调优时，了解系统性能分析工具是至关重要的。  

命令：  

vmstat&nbsp;5&nbsp;5  

表示在5秒时间内进行5次采样。将得到一个数据汇总他能够反映真正的系统情况。  

**实例2：显示活跃和非活跃内存**  

#&nbsp;vmstat&nbsp;-a&nbsp;2&nbsp;5  
procs&nbsp;-----------memory----------&nbsp;---swap--&nbsp;-----io----&nbsp;--system--&nbsp;-----cpu------  
&nbsp;r&nbsp;&nbsp;b&nbsp;&nbsp;&nbsp;swpd&nbsp;&nbsp;&nbsp;free&nbsp;&nbsp;inact&nbsp;active&nbsp;&nbsp;&nbsp;si&nbsp;&nbsp;&nbsp;so&nbsp;&nbsp;&nbsp;&nbsp;bi&nbsp;&nbsp;&nbsp;&nbsp;bo&nbsp;&nbsp;&nbsp;in&nbsp;&nbsp;&nbsp;cs&nbsp;us&nbsp;sy&nbsp;id&nbsp;wa&nbsp;st  
&nbsp;0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029752&nbsp;387728&nbsp;513008&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  
&nbsp;0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029752&nbsp;387728&nbsp;513076&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;1005&nbsp;&nbsp;&nbsp;34&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  
&nbsp;0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029752&nbsp;387728&nbsp;513076&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;22&nbsp;1004&nbsp;&nbsp;&nbsp;36&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  
&nbsp;0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029752&nbsp;387728&nbsp;513076&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;1004&nbsp;&nbsp;&nbsp;33&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  
&nbsp;0&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;3029752&nbsp;387728&nbsp;513076&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;1003&nbsp;&nbsp;&nbsp;32&nbsp;&nbsp;0&nbsp;&nbsp;0&nbsp;100&nbsp;&nbsp;0&nbsp;&nbsp;0  

**说明：**  

使用-a选项显示活跃和非活跃内存时，所显示的内容除增加inact和active外，其他显示内容与例子1相同。  

字段说明：  

Memory(内存)：  

inact:&nbsp;非活跃内存大小(当使用-a选项时显示)  

active:&nbsp;活跃的内存大小(当使用-a选项时显示)  

**实例3：查看系统已经fork了多少次**  

[root@SCF1129&nbsp;\~]#&nbsp;vmstat&nbsp;-f  

12744849&nbsp;forks  

[root@SCF1129&nbsp;\~]#  

说明：这个数据是从/proc/stat中的processes字段里取得的  

**实例4：查看内存使用的详细信息**  

#&nbsp;vmstat&nbsp;-s  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4043760&nbsp;&nbsp;total&nbsp;memory  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1013884&nbsp;&nbsp;used&nbsp;memory  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;513012&nbsp;&nbsp;active&nbsp;memory  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;387728&nbsp;&nbsp;inactive&nbsp;memory  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3029876&nbsp;&nbsp;free&nbsp;memory  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;199616&nbsp;&nbsp;buffer&nbsp;memory  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;690980&nbsp;&nbsp;swap&nbsp;cache  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6096656&nbsp;&nbsp;total&nbsp;swap  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;used&nbsp;swap  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6096656&nbsp;&nbsp;free&nbsp;swap  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;83587&nbsp;non-nice&nbsp;user&nbsp;cpu&nbsp;ticks  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;132&nbsp;nice&nbsp;user&nbsp;cpu&nbsp;ticks  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;278599&nbsp;system&nbsp;cpu&nbsp;ticks  
&nbsp;&nbsp;&nbsp;&nbsp;913344692&nbsp;idle&nbsp;cpu&nbsp;ticks  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;814550&nbsp;IO-wait&nbsp;cpu&nbsp;ticks  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10547&nbsp;IRQ&nbsp;cpu&nbsp;ticks  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21261&nbsp;softirq&nbsp;cpu&nbsp;ticks  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;stolen&nbsp;cpu&nbsp;ticks  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;310215&nbsp;pages&nbsp;paged&nbsp;in  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;14254652&nbsp;pages&nbsp;paged&nbsp;out  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;pages&nbsp;swapped&nbsp;in  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;pages&nbsp;swapped&nbsp;out  
&nbsp;&nbsp;&nbsp;&nbsp;288374745&nbsp;interrupts  
&nbsp;&nbsp;&nbsp;&nbsp;146680577&nbsp;CPU&nbsp;context&nbsp;switches  
&nbsp;&nbsp;&nbsp;1351868832&nbsp;boot&nbsp;time  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;367291&nbsp;forks  

**说明：** 这些信息的分别来自于/proc/meminfo，/proc/stat和/proc/vmstat。  

#&nbsp;vmstat&nbsp;-d  
disk-&nbsp;------------reads------------&nbsp;------------writes-----------&nbsp;-----IO------  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;total&nbsp;merged&nbsp;sectors&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ms&nbsp;&nbsp;total&nbsp;merged&nbsp;sectors&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ms&nbsp;&nbsp;&nbsp;&nbsp;cur&nbsp;&nbsp;&nbsp;&nbsp;sec  
ram0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram10&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram13&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram14&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
ram15&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda&nbsp;&nbsp;&nbsp;&nbsp;33381&nbsp;&nbsp;&nbsp;6455&nbsp;&nbsp;615407&nbsp;&nbsp;&nbsp;63224&nbsp;2068111&nbsp;1495416&nbsp;28508288&nbsp;15990289&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;10491  
hdc&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
fd0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
md0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  

**说明：** 这些信息主要来自于/proc/diskstats。  

merged:表示一次来自于合并的写/读请求，一般系统会把多个连接/邻近的读/写请求合并到一起来操作。  

**实例6：查看/dev/sda1磁盘的读/写**  

[root@SCF1129&nbsp;\~]#&nbsp;df  

文件系统&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1K-块&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;已用&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;可用&nbsp;已用%&nbsp;挂载点  

/dev/sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1119336548&nbsp;&nbsp;27642068&nbsp;1034835500&nbsp;&nbsp;&nbsp;3%&nbsp;/tmpfs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32978376&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;32978376&nbsp;&nbsp;&nbsp;0%&nbsp;/dev/shm  

/dev/sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1032088&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59604&nbsp;&nbsp;&nbsp;&nbsp;920056&nbsp;&nbsp;&nbsp;7%&nbsp;/boot  

[root@SCF1129&nbsp;\~]#&nbsp;vmstat&nbsp;-p&nbsp;/dev/sda1  

sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;reads&nbsp;&nbsp;&nbsp;read&nbsp;sectors&nbsp;&nbsp;writes&nbsp;&nbsp;&nbsp;&nbsp;requested&nbsp;writes  

18607&nbsp;&nbsp;&nbsp;&nbsp;4249978&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;48[root@SCF1129&nbsp;\~]#&nbsp;vmstat&nbsp;-p&nbsp;/dev/sda3  

sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;reads&nbsp;&nbsp;&nbsp;read&nbsp;sectors&nbsp;&nbsp;writes&nbsp;&nbsp;&nbsp;&nbsp;requested&nbsp;writes  

429350&nbsp;&nbsp;&nbsp;35176268&nbsp;&nbsp;&nbsp;28998789&nbsp;&nbsp;980301488[root@SCF1129&nbsp;\~]#  

**说明：**  

这些信息主要来自于/proc/diskstats。  

reads:来自于这个分区的读的次数。  

read&nbsp;sectors:来自于这个分区的读扇区的次数。  

writes:来自于这个分区的写的次数。  

requested&nbsp;writes:来自于这个分区的写请求次数。  

**实例7：查看系统的slab信息**  

#&nbsp;vmstat&nbsp;-m  
Cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Num&nbsp;&nbsp;Total&nbsp;&nbsp;&nbsp;Size&nbsp;&nbsp;Pages  
ip\_conntrack\_expect&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;136&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;28  
ip\_conntrack&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;13&nbsp;&nbsp;&nbsp;&nbsp;304&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;13  
ip\_fib\_alias&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;64&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59  
ip\_fib\_hash&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;64&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59  
AF\_VMCI&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;960&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4  
…  

ext2\_xattr&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;88&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;44  
dnotify\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;40&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;92  
dquot&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;256&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15  
eventpoll\_pwq&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;53&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;72&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;53  
eventpoll\_epi&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;192&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20  
…  

biovec-16&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15&nbsp;&nbsp;&nbsp;&nbsp;256&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15  
biovec-4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;64&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59  
biovec-1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;23&nbsp;&nbsp;&nbsp;&nbsp;202&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;16&nbsp;&nbsp;&nbsp;&nbsp;202  
bio&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;270&nbsp;&nbsp;&nbsp;&nbsp;270&nbsp;&nbsp;&nbsp;&nbsp;128&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;30  
utrace\_engine\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;64&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59  
Cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Num&nbsp;&nbsp;Total&nbsp;&nbsp;&nbsp;Size&nbsp;&nbsp;Pages  
utrace\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;64&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59  
sock\_inode\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;33&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;48&nbsp;&nbsp;&nbsp;&nbsp;640&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6  
skbuff\_fclone\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;&nbsp;&nbsp;&nbsp;512&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7  
skbuff\_head\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;319&nbsp;&nbsp;&nbsp;&nbsp;390&nbsp;&nbsp;&nbsp;&nbsp;256&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15  
file\_lock\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22&nbsp;&nbsp;&nbsp;&nbsp;176&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22  
Acpi-Operand&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4136&nbsp;&nbsp;&nbsp;4248&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;64&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59  
…  

buffer\_head&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;164045&nbsp;164800&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;96&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;40  
mm\_struct&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;51&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;56&nbsp;&nbsp;&nbsp;&nbsp;896&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4  
vm\_area\_struct&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1142&nbsp;&nbsp;&nbsp;1958&nbsp;&nbsp;&nbsp;&nbsp;176&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22  
fs\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;35&nbsp;&nbsp;&nbsp;&nbsp;177&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;64&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59  
files\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;36&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;55&nbsp;&nbsp;&nbsp;&nbsp;768&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5  
signal\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;72&nbsp;&nbsp;&nbsp;&nbsp;162&nbsp;&nbsp;&nbsp;&nbsp;832&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9  
sighand\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;68&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;84&nbsp;&nbsp;&nbsp;2112&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3  
task\_struct&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;76&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;80&nbsp;&nbsp;&nbsp;1888&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2  
anon\_vma&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;458&nbsp;&nbsp;&nbsp;&nbsp;864&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24&nbsp;&nbsp;&nbsp;&nbsp;144  
pid&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;83&nbsp;&nbsp;&nbsp;&nbsp;295&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;64&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;59  
shared\_policy\_node&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;48&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;77  
Cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Num&nbsp;&nbsp;Total&nbsp;&nbsp;&nbsp;Size&nbsp;&nbsp;Pages  
numa\_policy&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;37&nbsp;&nbsp;&nbsp;&nbsp;144&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24&nbsp;&nbsp;&nbsp;&nbsp;144  
size-131072(DMA)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;131072&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1  
size-131072&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;131072&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1  
size-65536(DMA)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;65536&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1  
size-65536&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;65536&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1  
…  

size-512&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;433&nbsp;&nbsp;&nbsp;&nbsp;480&nbsp;&nbsp;&nbsp;&nbsp;512&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8  
size-256(DMA)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;256&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15  
size-256&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1139&nbsp;&nbsp;&nbsp;1155&nbsp;&nbsp;&nbsp;&nbsp;256&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15  
…  

size-32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3005&nbsp;&nbsp;&nbsp;3024&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;&nbsp;&nbsp;&nbsp;112  
kmem\_cache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;137&nbsp;&nbsp;&nbsp;&nbsp;137&nbsp;&nbsp;&nbsp;2688&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1  

这组信息来自于/proc/slabinfo。  

slab:由于内核会有许多小对象，这些对象构造销毁十分频繁，比如i-node，dentry，这些对象如果每次构建的时候就向内存要一个页(4kb)，而其实只有几个字节，这样就会非常浪费，为了解决这个问题，就引入了一种新的机制来处理在同一个页框中如何分配小存储区，而slab可以对小对象进行分配，这样就不用为每一个对象分配页框，从而节省了空间，内核对一些小对象创建析构很频繁，slab对这些小对象进行缓冲，可以重复利用，减少内存分配次数。  

### [iostat,输入/输出统计](http://www.cnblogs.com/peida/archive/2012/12/28/2837345.html)  

**iostat[参数][时间][次数]**  

选项和参数：  

-C&nbsp;显示CPU使用情况  

-d&nbsp;显示磁盘使用情况  

-k&nbsp;以&nbsp;KB&nbsp;为单位显示  

-m&nbsp;以&nbsp;M&nbsp;为单位显示  

-N&nbsp;显示磁盘阵列(LVM)&nbsp;信息  

-n&nbsp;显示NFS&nbsp;使用情况  

-p[磁盘]&nbsp;显示磁盘和分区的情况  

-t&nbsp;显示终端和CPU的信息  

-x&nbsp;显示详细信息  

-V&nbsp;显示版本信息  

通过iostat方便查看CPU、网卡、tty设备、磁盘、CD-ROM&nbsp;等等设备的活动情况， 负载信息。  

Linux系统中的&nbsp;iostat是I/O&nbsp;statistics(输入/输出统计)的缩写，iostat工具将对系统的磁盘操作活动进行监视。它的特点是汇报磁盘活动统计情况，同时也会汇报出CPU使用情况。同vmstat一样，iostat也有一个弱点，就是它不能对某个进程进行深入分析，仅对系统的整体情况进行分析。iostat属于sysstat软件包。可以用yum&nbsp;install&nbsp;sysstat&nbsp;直接安装。  

**实例1：显示所有设备负载情况**  

[root@CT1186&nbsp;\~]#&nbsp;iostat  
Linux&nbsp;2.6.18-128.el5&nbsp;(CT1186)&nbsp;&nbsp;&nbsp;2012年12月28日  
avg-cpu:&nbsp;&nbsp;%user&nbsp;&nbsp;&nbsp;%nice&nbsp;%system&nbsp;%iowait&nbsp;&nbsp;%steal&nbsp;&nbsp;&nbsp;%idle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.30&nbsp;&nbsp;&nbsp;&nbsp;0.02&nbsp;&nbsp;&nbsp;&nbsp;5.07&nbsp;&nbsp;&nbsp;&nbsp;0.17&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;86.44  
Device:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tps&nbsp;&nbsp;&nbsp;Blk\_read/s&nbsp;&nbsp;&nbsp;Blk\_wrtn/s&nbsp;&nbsp;&nbsp;Blk\_read&nbsp;&nbsp;&nbsp;Blk\_wrtn  
sda&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22.73&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;43.70&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;487.42&nbsp;&nbsp;674035705&nbsp;7517941952  
sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2658&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;536  
sda2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.74&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.51&nbsp;&nbsp;&nbsp;57721595&nbsp;&nbsp;&nbsp;54202216  
sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.98&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.61&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17.51&nbsp;&nbsp;&nbsp;&nbsp;9454172&nbsp;&nbsp;270023368  
sda4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.95&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;108.73&nbsp;&nbsp;&nbsp;&nbsp;1924834&nbsp;1677123536  
sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.18&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;31.22&nbsp;&nbsp;&nbsp;&nbsp;2837260&nbsp;&nbsp;481488056  
sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.48&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;39.04&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;326.45&nbsp;&nbsp;602094508&nbsp;5035104240  

**说明：**  

**cpu属性值说明：**  

%user：CPU处在用户模式下的时间百分比。  

%nice：CPU处在带NICE值的用户模式下的时间百分比。  

%system：CPU处在系统模式下的时间百分比。  

%iowait：CPU等待输入输出完成时间的百分比。  

%steal：管理程序维护另一个虚拟处理器时，虚拟CPU的无意识等待时间百分比。  

%idle：CPU空闲时间百分比。  

**备注：** 如果%iowait的值过高，表示硬盘存在I/O瓶颈，%idle值高，表示CPU较空闲，如果%idle值高但系统响应慢时，有可能是CPU等待分配内存，此时应加大内存容量。%idle值如果持续低于10，那么系统的CPU处理能力相对较低，表明系统中最需要解决的资源是CPU。  

**disk属性值说明：**  

rrqm/s:&nbsp;&nbsp;每秒进行&nbsp;merge&nbsp;的读操作数目。即&nbsp;rmerge/s  

wrqm/s:&nbsp;&nbsp;每秒进行&nbsp;merge&nbsp;的写操作数目。即&nbsp;wmerge/s  

r/s:&nbsp;&nbsp;每秒完成的读&nbsp;I/O&nbsp;设备次数。即&nbsp;rio/s  

w/s:&nbsp;&nbsp;每秒完成的写&nbsp;I/O&nbsp;设备次数。即&nbsp;wio/s  

rsec/s:&nbsp;&nbsp;每秒读扇区数。即&nbsp;rsect/s  

wsec/s:&nbsp;&nbsp;每秒写扇区数。即&nbsp;wsect/s  

rkB/s:&nbsp;&nbsp;每秒读K字节数。是&nbsp;rsect/s&nbsp;的一半，因为每扇区大小为512字节。  

wkB/s:&nbsp;&nbsp;每秒写K字节数。是&nbsp;wsect/s&nbsp;的一半。  

avgrq-sz:&nbsp;&nbsp;平均每次设备I/O操作的数据大小&nbsp;(扇区)。  

avgqu-sz:&nbsp;&nbsp;平均I/O队列长度。  

await:&nbsp;&nbsp;平均每次设备I/O操作的等待时间&nbsp;(毫秒)。  

svctm:&nbsp;平均每次设备I/O操作的服务时间&nbsp;(毫秒)。  

%util:&nbsp;&nbsp;一秒中有百分之多少的时间用于&nbsp;I/O&nbsp;操作，即被io消耗的cpu百分比  

**备注：** 如果&nbsp;%util&nbsp;接近&nbsp;100%，说明产生的I/O请求太多，I/O系统已经满负荷，该磁盘可能存在瓶颈。如果&nbsp;svctm&nbsp;比较接近&nbsp;await，说明&nbsp;I/O&nbsp;几乎没有等待时间；如果&nbsp;await&nbsp;远大于&nbsp;svctm，说明I/O&nbsp;队列太长，io响应太慢，则需要进行必要优化。如果avgqu-sz比较大，也表示有当量io在等待。  

**实例2：定时显示所有信息**  

[root@CT1186&nbsp;\~]#&nbsp;iostat&nbsp;2&nbsp;3  
Linux&nbsp;2.6.18-128.el5&nbsp;(CT1186)&nbsp;&nbsp;&nbsp;2012年12月28日  

avg-cpu:&nbsp;&nbsp;%user&nbsp;&nbsp;&nbsp;%nice&nbsp;%system&nbsp;%iowait&nbsp;&nbsp;%steal&nbsp;&nbsp;&nbsp;%idle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.30&nbsp;&nbsp;&nbsp;&nbsp;0.02&nbsp;&nbsp;&nbsp;&nbsp;5.07&nbsp;&nbsp;&nbsp;&nbsp;0.17&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;86.44  

Device:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tps&nbsp;&nbsp;&nbsp;Blk\_read/s&nbsp;&nbsp;&nbsp;Blk\_wrtn/s&nbsp;&nbsp;&nbsp;Blk\_read&nbsp;&nbsp;&nbsp;Blk\_wrtn  
sda&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22.73&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;43.70&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;487.42&nbsp;&nbsp;674035705&nbsp;7517947296  
sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2658&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;536  
sda2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.74&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.51&nbsp;&nbsp;&nbsp;57721595&nbsp;&nbsp;&nbsp;54202216  
sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.98&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.61&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17.51&nbsp;&nbsp;&nbsp;&nbsp;9454172&nbsp;&nbsp;270023608  
sda4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.95&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;108.73&nbsp;&nbsp;&nbsp;&nbsp;1924834&nbsp;1677125640  
sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.18&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;31.22&nbsp;&nbsp;&nbsp;&nbsp;2837260&nbsp;&nbsp;481488152  
sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.48&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;39.04&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;326.44&nbsp;&nbsp;602094508&nbsp;5035107144  

avg-cpu:&nbsp;&nbsp;%user&nbsp;&nbsp;&nbsp;%nice&nbsp;%system&nbsp;%iowait&nbsp;&nbsp;%steal&nbsp;&nbsp;&nbsp;%idle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.88&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;7.94&nbsp;&nbsp;&nbsp;&nbsp;0.19&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;83.00  

Device:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tps&nbsp;&nbsp;&nbsp;Blk\_read/s&nbsp;&nbsp;&nbsp;Blk\_wrtn/s&nbsp;&nbsp;&nbsp;Blk\_read&nbsp;&nbsp;&nbsp;Blk\_wrtn  
sda&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;124.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;248  
sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;124.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;248  

avg-cpu:&nbsp;&nbsp;%user&nbsp;&nbsp;&nbsp;%nice&nbsp;%system&nbsp;%iowait&nbsp;&nbsp;%steal&nbsp;&nbsp;&nbsp;%idle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9.12&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;7.81&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;83.07  

Device:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tps&nbsp;&nbsp;&nbsp;Blk\_read/s&nbsp;&nbsp;&nbsp;Blk\_wrtn/s&nbsp;&nbsp;&nbsp;Blk\_read&nbsp;&nbsp;&nbsp;Blk\_wrtn  
sda&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;84.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;168  
sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;84.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;168  
sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  

**说明：** 每隔&nbsp;2秒刷新显示，且显示3次  

**实例3：** 显示指定磁盘信息  

[root@CT1186&nbsp;\~]#&nbsp;iostat&nbsp;-d&nbsp;sda1  
Linux&nbsp;2.6.18-128.el5&nbsp;(CT1186)&nbsp;&nbsp;&nbsp;2012年12月28日  

Device:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tps&nbsp;&nbsp;&nbsp;Blk\_read/s&nbsp;&nbsp;&nbsp;Blk\_wrtn/s&nbsp;&nbsp;&nbsp;Blk\_read&nbsp;&nbsp;&nbsp;Blk\_wrtn  
sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2658&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;536  

**实例4：显示tty和Cpu信息**  

[root@CT1186&nbsp;\~]#&nbsp;iostat&nbsp;-t  
Linux&nbsp;2.6.18-128.el5&nbsp;(CT1186)&nbsp;&nbsp;&nbsp;2012年12月28日  

Time:&nbsp;14时58分35秒  
avg-cpu:&nbsp;&nbsp;%user&nbsp;&nbsp;&nbsp;%nice&nbsp;%system&nbsp;%iowait&nbsp;&nbsp;%steal&nbsp;&nbsp;&nbsp;%idle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.30&nbsp;&nbsp;&nbsp;&nbsp;0.02&nbsp;&nbsp;&nbsp;&nbsp;5.07&nbsp;&nbsp;&nbsp;&nbsp;0.17&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;86.44  

Device:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tps&nbsp;&nbsp;&nbsp;Blk\_read/s&nbsp;&nbsp;&nbsp;Blk\_wrtn/s&nbsp;&nbsp;&nbsp;Blk\_read&nbsp;&nbsp;&nbsp;Blk\_wrtn  
sda&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22.73&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;43.70&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;487.41&nbsp;&nbsp;674035705&nbsp;7517957864  
sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2658&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;536  
sda2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.74&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.51&nbsp;&nbsp;&nbsp;57721595&nbsp;&nbsp;&nbsp;54202216  
sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.98&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.61&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17.51&nbsp;&nbsp;&nbsp;&nbsp;9454172&nbsp;&nbsp;270024344  
sda4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.95&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;108.73&nbsp;&nbsp;&nbsp;&nbsp;1924834&nbsp;1677128808  
sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.18&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;31.22&nbsp;&nbsp;&nbsp;&nbsp;2837260&nbsp;&nbsp;481488712  
sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.48&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;39.04&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;326.44&nbsp;&nbsp;602094508&nbsp;5035113248  

**实例5：以M为单位显示所有信息**  

[root@CT1186&nbsp;\~]#&nbsp;iostat&nbsp;-m  
Linux&nbsp;2.6.18-128.el5&nbsp;(CT1186)&nbsp;&nbsp;&nbsp;2012年12月28日  

avg-cpu:&nbsp;&nbsp;%user&nbsp;&nbsp;&nbsp;%nice&nbsp;%system&nbsp;%iowait&nbsp;&nbsp;%steal&nbsp;&nbsp;&nbsp;%idle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.30&nbsp;&nbsp;&nbsp;&nbsp;0.02&nbsp;&nbsp;&nbsp;&nbsp;5.07&nbsp;&nbsp;&nbsp;&nbsp;0.17&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;86.44  

Device:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tps&nbsp;&nbsp;&nbsp;&nbsp;MB\_read/s&nbsp;&nbsp;&nbsp;&nbsp;MB\_wrtn/s&nbsp;&nbsp;&nbsp;&nbsp;MB\_read&nbsp;&nbsp;&nbsp;&nbsp;MB\_wrtn  
sda&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22.72&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.02&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.24&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;329119&nbsp;&nbsp;&nbsp;&nbsp;3670881  
sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;28184&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;26465  
sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.98&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.01&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4616&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;131848  
sda4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.95&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.05&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;939&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;818911  
sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.02&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1385&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;235102  
sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.48&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.02&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.16&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;293991&nbsp;&nbsp;&nbsp;&nbsp;2458553  

**实例6：查看TPS和吞吐量信息**  

[root@CT1186&nbsp;\~]#&nbsp;iostat&nbsp;-d&nbsp;-k&nbsp;1&nbsp;1  
Linux&nbsp;2.6.18-128.el5&nbsp;(CT1186)&nbsp;&nbsp;&nbsp;2012年12月28日  

Device:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tps&nbsp;&nbsp;&nbsp;&nbsp;kB\_read/s&nbsp;&nbsp;&nbsp;&nbsp;kB\_wrtn/s&nbsp;&nbsp;&nbsp;&nbsp;kB\_read&nbsp;&nbsp;&nbsp;&nbsp;kB\_wrtn  
sda&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;22.72&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21.85&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;243.71&nbsp;&nbsp;337017916&nbsp;3758984340  
sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1329&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;268  
sda2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.87&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.76&nbsp;&nbsp;&nbsp;28860797&nbsp;&nbsp;&nbsp;27101108  
sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.98&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.31&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.75&nbsp;&nbsp;&nbsp;&nbsp;4727086&nbsp;&nbsp;135012508  
sda4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  
sda5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.95&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.06&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;54.37&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;962481&nbsp;&nbsp;838566148  
sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.09&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15.61&nbsp;&nbsp;&nbsp;&nbsp;1418630&nbsp;&nbsp;240744712  
sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12.48&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19.52&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;163.22&nbsp;&nbsp;301047254&nbsp;2517559596  

**说明：**  

tps：该设备每秒的传输次数(Indicate&nbsp;the&nbsp;number&nbsp;of&nbsp;transfers&nbsp;per&nbsp;second&nbsp;that&nbsp;were&nbsp;issued&nbsp;to&nbsp;the&nbsp;device。)。“一次传输”意思是“一次I/O请求”。多个逻辑请求可能会被合并为“一次I/O请求”。“一次传输”请求的大小是未知的。  

kB\_read/s：每秒从设备(drive&nbsp;expressed)读取的数据量；  

kB\_wrtn/s：每秒向设备(drive&nbsp;expressed)写入的数据量；  

kB\_read：读取的总数据量；kB\_wrtn：写入的总数量数据量；  

这些单位都为Kilobytes。  

上面的例子中，我们可以看到磁盘sda以及它的各个分区的统计数据，当时统计的磁盘总TPS是22。73，下面是各个分区的TPS。(因为是瞬间值，所以总TPS并不严格等于各个分区TPS的总和)  

**实例7：查看设备使用率(%util)、响应时间(await)**  

[root@CT1186&nbsp;\~]#&nbsp;iostat&nbsp;-d&nbsp;-x&nbsp;-k&nbsp;1&nbsp;1  
Linux&nbsp;2.6.18-128.el5&nbsp;(CT1186)&nbsp;&nbsp;&nbsp;2012年12月28日  

Device:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rrqm/s&nbsp;&nbsp;&nbsp;wrqm/s&nbsp;&nbsp;&nbsp;r/s&nbsp;&nbsp;&nbsp;w/s&nbsp;&nbsp;&nbsp;&nbsp;rkB/s&nbsp;&nbsp;&nbsp;&nbsp;wkB/s&nbsp;avgrq-sz&nbsp;avgqu-sz&nbsp;&nbsp;&nbsp;await&nbsp;&nbsp;svctm&nbsp;&nbsp;%util  
sda&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.44&nbsp;&nbsp;&nbsp;&nbsp;38.59&nbsp;&nbsp;0.40&nbsp;22.32&nbsp;&nbsp;&nbsp;&nbsp;21.85&nbsp;&nbsp;&nbsp;243.71&nbsp;&nbsp;&nbsp;&nbsp;23.37&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.04&nbsp;&nbsp;&nbsp;&nbsp;1.78&nbsp;&nbsp;&nbsp;4.20&nbsp;&nbsp;&nbsp;9.54  
sda1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;0.00&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;18.90&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;8.26&nbsp;&nbsp;&nbsp;6.46&nbsp;&nbsp;&nbsp;0.00  
sda2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.36&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.43&nbsp;&nbsp;0.11&nbsp;&nbsp;0.01&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.87&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.76&nbsp;&nbsp;&nbsp;&nbsp;63.57&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.01&nbsp;&nbsp;&nbsp;63.75&nbsp;&nbsp;&nbsp;1.94&nbsp;&nbsp;&nbsp;0.02  
sda3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.24&nbsp;&nbsp;0.04&nbsp;&nbsp;0.95&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.31&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.75&nbsp;&nbsp;&nbsp;&nbsp;18.42&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.04&nbsp;&nbsp;&nbsp;39.77&nbsp;&nbsp;&nbsp;8.73&nbsp;&nbsp;&nbsp;0.86  
sda4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;0.00&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;19.67&nbsp;&nbsp;19.67&nbsp;&nbsp;&nbsp;0.00  
sda5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.65&nbsp;&nbsp;0.00&nbsp;&nbsp;6.94&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.06&nbsp;&nbsp;&nbsp;&nbsp;54.37&nbsp;&nbsp;&nbsp;&nbsp;15.67&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.26&nbsp;&nbsp;&nbsp;36.81&nbsp;&nbsp;&nbsp;4.48&nbsp;&nbsp;&nbsp;3.11  
sda6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.71&nbsp;&nbsp;0.01&nbsp;&nbsp;2.19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.09&nbsp;&nbsp;&nbsp;&nbsp;15.61&nbsp;&nbsp;&nbsp;&nbsp;14.29&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.03&nbsp;&nbsp;&nbsp;12.40&nbsp;&nbsp;&nbsp;5.84&nbsp;&nbsp;&nbsp;1.28  
sda7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.08&nbsp;&nbsp;&nbsp;&nbsp;28.56&nbsp;&nbsp;0.25&nbsp;12.24&nbsp;&nbsp;&nbsp;&nbsp;19.52&nbsp;&nbsp;&nbsp;163.22&nbsp;&nbsp;&nbsp;&nbsp;29.28&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.27&nbsp;&nbsp;&nbsp;21.46&nbsp;&nbsp;&nbsp;5.00&nbsp;&nbsp;&nbsp;6.25  

**说明：**  

rrqm/s：&nbsp;&nbsp;每秒进行&nbsp;merge&nbsp;的读操作数目。即&nbsp;delta(rmerge)/s  

wrqm/s：&nbsp;每秒进行&nbsp;merge&nbsp;的写操作数目。即&nbsp;delta(wmerge)/s  

r/s：&nbsp;&nbsp;每秒完成的读&nbsp;I/O&nbsp;设备次数。即&nbsp;delta(rio)/s  

w/s：&nbsp;&nbsp;每秒完成的写&nbsp;I/O&nbsp;设备次数。即&nbsp;delta(wio)/s  

rsec/s：&nbsp;&nbsp;每秒读扇区数。即&nbsp;delta(rsect)/s  

wsec/s：&nbsp;每秒写扇区数。即&nbsp;delta(wsect)/s  

rkB/s：&nbsp;&nbsp;每秒读K字节数。是&nbsp;rsect/s&nbsp;的一半，因为每扇区大小为512字节。(需要计算)  

wkB/s：&nbsp;&nbsp;每秒写K字节数。是&nbsp;wsect/s&nbsp;的一半。(需要计算)  

avgrq-sz：平均每次设备I/O操作的数据大小&nbsp;(扇区)。delta(rsect+wsect)/delta(rio+wio)  

avgqu-sz：平均I/O队列长度。即&nbsp;delta(aveq)/s/1000&nbsp;(因为aveq的单位为毫秒)。  

await：&nbsp;&nbsp;平均每次设备I/O操作的等待时间&nbsp;(毫秒)。即&nbsp;delta(ruse+wuse)/delta(rio+wio)  

svctm：&nbsp;平均每次设备I/O操作的服务时间&nbsp;(毫秒)。即&nbsp;delta(use)/delta(rio+wio)  

%util：&nbsp;一秒中有百分之多少的时间用于&nbsp;I/O&nbsp;操作，或者说一秒中有多少时间&nbsp;I/O&nbsp;队列是非空的，即&nbsp;delta(use)/s/1000&nbsp;(因为use的单位为毫秒)  

如果&nbsp;%util&nbsp;接近&nbsp;100%，说明产生的I/O请求太多，I/O系统已经满负荷，该磁盘可能存在瓶颈。  

idle小于70%&nbsp;IO压力就较大了，一般读取速度有较多的wait。  

同时可以结合vmstat&nbsp;查看查看b参数(等待资源的进程数)和wa参数(IO等待所占用的CPU时间的百分比，高过30%时IO压力高)。  

另外&nbsp;await&nbsp;的参数也要多和&nbsp;svctm&nbsp;来参考。差的过高就一定有&nbsp;IO&nbsp;的问题。  

avgqu-sz&nbsp;也是个做&nbsp;IO&nbsp;调优时需要注意的地方，这个就是直接每次操作的数据的大小，如果次数多，但数据拿的小的话，其实&nbsp;IO&nbsp;也会很小。如果数据拿的大，才IO&nbsp;的数据会高。也可以通过&nbsp;avgqu-sz&nbsp;×&nbsp;(&nbsp;r/s&nbsp;or&nbsp;w/s&nbsp;)&nbsp;=&nbsp;rsec/s&nbsp;or&nbsp;wsec/s。也就是讲，读定速度是这个来决定的。  

svctm&nbsp;一般要小于&nbsp;await&nbsp;(因为同时等待的请求的等待时间被重复计算了)，svctm&nbsp;的大小一般和磁盘性能有关，CPU/内存的负荷也会对其有影响，请求过多也会间接导致&nbsp;svctm&nbsp;的增加。await&nbsp;的大小一般取决于服务时间(svctm)&nbsp;以及&nbsp;I/O&nbsp;队列的长度和&nbsp;I/O&nbsp;请求的发出模式。如果&nbsp;svctm&nbsp;比较接近&nbsp;await，说明&nbsp;I/O&nbsp;几乎没有等待时间；如果&nbsp;await&nbsp;远大于&nbsp;svctm，说明&nbsp;I/O&nbsp;队列太长，应用得到的响应时间变慢，如果响应时间超过了用户可以容许的范围，这时可以考虑更换更快的磁盘，调整内核&nbsp;elevator&nbsp;算法，优化应用，或者升级&nbsp;CPU。  

队列长度(avgqu-sz)也可作为衡量系统&nbsp;I/O&nbsp;负荷的指标，但由于&nbsp;avgqu-sz&nbsp;是按照单位时间的平均值，所以不能反映瞬间的&nbsp;I/O&nbsp;洪水。  

**形象的比喻：**  
&nbsp; &nbsp; &nbsp; &nbsp;r/s+w/s&nbsp;类似于交款人的总数  
&nbsp; &nbsp; &nbsp; 平均队列长度(avgqu-sz)类似于单位时间里平均排队人的个数  
&nbsp; &nbsp; &nbsp; 平均服务时间(svctm)类似于收银员的收款速度  
&nbsp; &nbsp; &nbsp; 平均等待时间(await)类似于平均每人的等待时间  
&nbsp; &nbsp; &nbsp; 平均I/O数据(avgrq-sz)类似于平均每人所买的东西多少  
&nbsp; &nbsp; &nbsp; &nbsp;I/O&nbsp;操作率&nbsp;(%util)类似于收款台前有人排队的时间比例  

&nbsp; &nbsp; &nbsp; &nbsp;设备IO操作:总IO(io)/s&nbsp;=&nbsp;r/s(读)&nbsp;+w/s(写)&nbsp;=1。46&nbsp;+&nbsp;25。28=26。74  
&nbsp; &nbsp; &nbsp; 平均每次设备I/O操作只需要0。36毫秒完成，现在却需要10。57毫秒完成，因为发出的 请求太多(每秒26。74个)，假如请求时同时发出的，可以这样计算平均等待时间:  
&nbsp; &nbsp; &nbsp; 平均等待时间=单个I/O服务器时间\*(1+2+。。。+请求总数-1)/请求总数&nbsp;  
&nbsp; &nbsp; &nbsp; &nbsp;每秒发出的I/0请求很多，但是平均队列就4，表示这些请求比较均匀，大部分处理还是比较及时。  

**实例8：查看cpu状态**  

[root@CT1186&nbsp;\~]#&nbsp;&nbsp;iostat&nbsp;-c&nbsp;1&nbsp;3  
Linux&nbsp;2.6.18-128.el5&nbsp;(CT1186)&nbsp;&nbsp;&nbsp;2012年12月28日  

avg-cpu:&nbsp;&nbsp;%user&nbsp;&nbsp;&nbsp;%nice&nbsp;%system&nbsp;%iowait&nbsp;&nbsp;%steal&nbsp;&nbsp;&nbsp;%idle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.30&nbsp;&nbsp;&nbsp;&nbsp;0.02&nbsp;&nbsp;&nbsp;&nbsp;5.07&nbsp;&nbsp;&nbsp;&nbsp;0.17&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;86.44  

avg-cpu:&nbsp;&nbsp;%user&nbsp;&nbsp;&nbsp;%nice&nbsp;%system&nbsp;%iowait&nbsp;&nbsp;%steal&nbsp;&nbsp;&nbsp;%idle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8.64&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;5.38&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;85.98  

avg-cpu:&nbsp;&nbsp;%user&nbsp;&nbsp;&nbsp;%nice&nbsp;%system&nbsp;%iowait&nbsp;&nbsp;%steal&nbsp;&nbsp;&nbsp;%idle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7.62&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;&nbsp;5.12&nbsp;&nbsp;&nbsp;&nbsp;0.50&nbsp;&nbsp;&nbsp;&nbsp;0.00&nbsp;&nbsp;&nbsp;86.75  

### [lsof,列出当前系统打开文件](http://www.cnblogs.com/peida/archive/2013/02/26/2932972.html)  

**lsof&nbsp;[参数][文件]**  

选项和参数：  

-a&nbsp;列出打开文件存在的进程  

-c&lt;进程名&gt;&nbsp;列出指定进程所打开的文件  

-g&nbsp;&nbsp;列出GID号进程详情  

-d&lt;文件号&gt;&nbsp;列出占用该文件号的进程  

+d&lt;目录&gt;&nbsp;&nbsp;列出目录下被打开的文件  

+D&lt;目录&gt;&nbsp;&nbsp;递归列出目录下被打开的文件  

-n&lt;目录&gt;&nbsp;&nbsp;列出使用NFS的文件  

-i&lt;条件&gt;&nbsp;&nbsp;列出符合条件的进程。(4、6、协议、:端口、&nbsp;@ip&nbsp;)  

-p&lt;进程号&gt;&nbsp;列出指定进程号所打开的文件  

-u&nbsp;&nbsp;列出UID号进程详情  

-h&nbsp;显示帮助信息  

-v&nbsp;显示版本信息  

查看进程开打的文件，打开文件的进程，进程打开的端口(TCP、UDP)。找回/恢复删除的文件。是十分方便的系统监视工具，因为&nbsp;lsof&nbsp;需要访问核心内存和各种文件，所以需要root用户执行。  

lsof打开的文件可以是：  

1.普通文件  

2.目录  

3.网络文件系统的文件  

4.字符或设备文件  

5.(函数)共享库  

6.管道，命名管道  

7.符号链接  

8.网络文件(例如：NFS&nbsp;file、网络socket，unix域名socket)  

9.还有其它类型的文件，等等  

lsof(list&nbsp;open&nbsp;files)是一个列出当前系统打开文件的工具。在linux环境下，任何事物都以文件的形式存在，通过文件不仅仅可以访问常规数据，还可以访问网络连接和硬件。所以如传输控制协议&nbsp;(TCP)&nbsp;和用户数据报协议&nbsp;(UDP)&nbsp;套接字等，系统在后台都为该应用程序分配了一个文件描述符，无论这个文件的本质如何，该文件描述符为应用程序与基础操作系统之间的交互提供了通用接口。因为应用程序打开文件的描述符列表提供了大量关于这个应用程序本身的信息，因此通过lsof工具能够查看这个列表对系统监测以及排错将是很有帮助的。  

**实例1：无任何参数**  

#&nbsp;**lsof**  

COMMAND&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PID&nbsp;USER&nbsp;&nbsp;&nbsp;FD&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TYPE&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DEVICE&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SIZE&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NODE&nbsp;NAME  
init&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
init&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;root&nbsp;&nbsp;rtd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
init&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;root&nbsp;&nbsp;txt&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;43496&nbsp;&nbsp;&nbsp;&nbsp;6121706&nbsp;/sbin/init  
init&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;root&nbsp;&nbsp;mem&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;143600&nbsp;&nbsp;&nbsp;&nbsp;7823908&nbsp;/lib64/ld-2。5。so  
init&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;root&nbsp;&nbsp;mem&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;1722304&nbsp;&nbsp;&nbsp;&nbsp;7823915&nbsp;/lib64/libc-2。5。so  
init&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;root&nbsp;&nbsp;mem&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;23360&nbsp;&nbsp;&nbsp;&nbsp;7823919&nbsp;/lib64/libdl-2。5。so  
init&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;root&nbsp;&nbsp;mem&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;95464&nbsp;&nbsp;&nbsp;&nbsp;7824116&nbsp;/lib64/libselinux。so。1  
init&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;root&nbsp;&nbsp;mem&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;247496&nbsp;&nbsp;&nbsp;&nbsp;7823947&nbsp;/lib64/libsepol。so。1  
init&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;root&nbsp;&nbsp;&nbsp;10u&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FIFO&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0，17&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1233&nbsp;/dev/initctl  
migration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
migration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;root&nbsp;&nbsp;rtd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
migration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;root&nbsp;&nbsp;txt&nbsp;&nbsp;&nbsp;unknown&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/proc/2/exe  
ksoftirqd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
ksoftirqd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;root&nbsp;&nbsp;rtd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
ksoftirqd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;root&nbsp;&nbsp;txt&nbsp;&nbsp;&nbsp;unknown&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/proc/3/exe  
migration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
migration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;root&nbsp;&nbsp;rtd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
migration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;root&nbsp;&nbsp;txt&nbsp;&nbsp;&nbsp;unknown&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/proc/4/exe  
ksoftirqd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
ksoftirqd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;root&nbsp;&nbsp;rtd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
ksoftirqd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;root&nbsp;&nbsp;txt&nbsp;&nbsp;&nbsp;unknown&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/proc/5/exe  
events/0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
events/0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;root&nbsp;&nbsp;rtd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  
events/0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;root&nbsp;&nbsp;txt&nbsp;&nbsp;&nbsp;unknown&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/proc/6/exe  
events/1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;/  

**说明：**  

**lsof输出各列信息的意义如下：**  

COMMAND：进程的名称  

PID：进程标识符  

PPID：父进程标识符(需要指定-R参数)  

USER：进程所有者  

PGID：进程所属组  

FD：文件描述符，应用程序通过文件描述符识别该文件。如cwd、txt等  

(1)cwd：表示current&nbsp;work&nbsp;dirctory，即：应用程序的当前工作目录，这是该应用程序启动的目录，除非它本身对这个目录进行更改  

(2)txt&nbsp;：该类型的文件是程序代码，如应用程序二进制文件本身或共享库，如上列表中显示的&nbsp;/sbin/init&nbsp;程序  

(3)lnn：library&nbsp;references&nbsp;(AIX);  

(4)er：FD&nbsp;information&nbsp;error&nbsp;(see&nbsp;NAME&nbsp;column);  

(5)jld：jail&nbsp;directory&nbsp;(FreeBSD);  

(6)ltx：shared&nbsp;library&nbsp;text&nbsp;(code&nbsp;and&nbsp;data);  

(7)mxx&nbsp;：hex&nbsp;memory-mapped&nbsp;type&nbsp;number&nbsp;xx。  

(8)m86：DOS&nbsp;Merge&nbsp;mapped&nbsp;file;  

(9)mem：memory-mapped&nbsp;file;  

(10)mmap：memory-mapped&nbsp;device;  

(11)pd：parent&nbsp;directory;  

(12)rtd：root&nbsp;directory;  

(13)tr：kernel&nbsp;trace&nbsp;file&nbsp;(OpenBSD);  

(14)v86&nbsp;&nbsp;VP/ix&nbsp;mapped&nbsp;file;  

(15)0：表示标准输出  

(16)1：表示标准输入  

(17)2：表示标准错误  

一般在标准输出、标准错误、标准输入后还跟着文件状态模式：r、w、u等  

(1)u：表示该文件被打开并处于读取/写入模式  

(2)r：表示该文件被打开并处于只读模式  

(3)w：表示该文件被打开并处于  

(4)空格：表示该文件的状态模式为unknow，且没有锁定  

(5)-：表示该文件的状态模式为unknow，且被锁定  

同时在文件状态模式后面，还跟着相关的锁  

(1)N：for&nbsp;a&nbsp;Solaris&nbsp;NFS&nbsp;lock&nbsp;of&nbsp;unknown&nbsp;type;  

(2)r：for&nbsp;read&nbsp;lock&nbsp;on&nbsp;part&nbsp;of&nbsp;the&nbsp;file;  

(3)R：for&nbsp;a&nbsp;read&nbsp;lock&nbsp;on&nbsp;the&nbsp;entire&nbsp;file;  

(4)w：for&nbsp;a&nbsp;write&nbsp;lock&nbsp;on&nbsp;part&nbsp;of&nbsp;the&nbsp;file;(文件的部分写锁)  

(5)W：for&nbsp;a&nbsp;write&nbsp;lock&nbsp;on&nbsp;the&nbsp;entire&nbsp;file;(整个文件的写锁)  

(6)u：for&nbsp;a&nbsp;read&nbsp;and&nbsp;write&nbsp;lock&nbsp;of&nbsp;any&nbsp;length;  

(7)U：for&nbsp;a&nbsp;lock&nbsp;of&nbsp;unknown&nbsp;type;  

(8)x：for&nbsp;an&nbsp;SCO&nbsp;OpenServer&nbsp;Xenix&nbsp;lock&nbsp;on&nbsp;part&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;of&nbsp;the&nbsp;file;  

(9)X：for&nbsp;an&nbsp;SCO&nbsp;OpenServer&nbsp;Xenix&nbsp;lock&nbsp;on&nbsp;the&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;entire&nbsp;file;  

(10)space：if&nbsp;there&nbsp;is&nbsp;no&nbsp;lock。  

TYPE：文件类型，如DIR、REG等，常见的文件类型  

(1)DIR：表示目录  

(2)CHR：表示字符类型  

(3)BLK：块设备类型  

(4)UNIX：&nbsp;UNIX&nbsp;域套接字  

(5)FIFO：先进先出&nbsp;(FIFO)&nbsp;队列  

(6)IPv4：网际协议&nbsp;(IP)&nbsp;套接字  

DEVICE：指定磁盘的名称  

SIZE：文件的大小  

NODE：索引节点(文件在磁盘上的标识)  

NAME：打开文件的确切名称  

**实例2：** 查看谁正在使用某个文件，也就是说查找某个文件相关的进程  

#&nbsp;lsof&nbsp;/bin/bash  
COMMAND&nbsp;&nbsp;&nbsp;PID&nbsp;USER&nbsp;&nbsp;FD&nbsp;&nbsp;&nbsp;TYPE&nbsp;DEVICE&nbsp;&nbsp;&nbsp;SIZE&nbsp;&nbsp;&nbsp;&nbsp;NODE&nbsp;NAME  
bash&nbsp;&nbsp;&nbsp;&nbsp;24159&nbsp;root&nbsp;txt&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;801528&nbsp;5368780&nbsp;/bin/bash  
bash&nbsp;&nbsp;&nbsp;&nbsp;24909&nbsp;root&nbsp;txt&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;801528&nbsp;5368780&nbsp;/bin/bash  
bash&nbsp;&nbsp;&nbsp;&nbsp;24941&nbsp;root&nbsp;txt&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;801528&nbsp;5368780&nbsp;/bin/bash  
#  

**实例3：递归查看某个目录的文件信息**  

#&nbsp;cd&nbsp;/opt/soft/  
[root@localhost&nbsp;soft]#&nbsp;lsof&nbsp;test/test3  
COMMAND&nbsp;&nbsp;&nbsp;PID&nbsp;USER&nbsp;&nbsp;&nbsp;FD&nbsp;&nbsp;&nbsp;TYPE&nbsp;DEVICE&nbsp;SIZE&nbsp;&nbsp;&nbsp;&nbsp;NODE&nbsp;NAME  
bash&nbsp;&nbsp;&nbsp;&nbsp;24941&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;4096&nbsp;2258872&nbsp;test/test3  
vi&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24976&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;4096&nbsp;2258872&nbsp;test/test3  
[root@localhost&nbsp;soft]#  

**说明：** 使用了+D，对应目录下的所有子目录和文件都会被列出  

**实例4：不使用+D选项，遍历查看某个目录的所有文件信息的方法**  

[root@localhost soft]#&nbsp;lsof&nbsp;|grep&nbsp;'test/test3'  

bash&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24941&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;2258872&nbsp;/opt/soft/test/test3  
vi&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24976&nbsp;root&nbsp;&nbsp;cwd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DIR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4096&nbsp;&nbsp;&nbsp;&nbsp;2258872&nbsp;/opt/soft/test/test3  
vi&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24976&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;4u&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;&nbsp;&nbsp;&nbsp;12288&nbsp;&nbsp;&nbsp;&nbsp;2258882&nbsp;/opt/soft/test/test3/。log2013。log。swp  

**实例5：列出某个用户打开的文件信息**  

lsof&nbsp;-u&nbsp;username  

**说明:**-u&nbsp;选项，u其实是user的缩写  

**实例6：列出某个程序进程所打开的文件信息**  

lsof&nbsp;-c&nbsp;mysql  

**说明:**-c&nbsp;选项将会列出所有以mysql这个进程开头的程序的文件，其实你也可以写成&nbsp;lsof&nbsp;|&nbsp;grep&nbsp;mysql，&nbsp;但是第一种方法明显比第二种方法要少打几个字符了  

**实例7：列出多个进程多个打开的文件信息**  

lsof&nbsp;-c&nbsp;mysql&nbsp;-c&nbsp;apache  

**实例8：列出某个用户以及某个进程所打开的文件信息**  

lsof&nbsp;&nbsp;-u&nbsp;test&nbsp;-c&nbsp;mysql  

**说明：** 用户与进程可相关，也可以不相关  

**实例9：列出除了某个用户外的被打开的文件信息**  

lsof&nbsp;-u&nbsp;^root  

**说明：**^这个符号在用户名之前，将会把是root用户打开的进程不让显示  

**实例10：通过某个进程号显示该进行打开的文件**  

lsof&nbsp;-p&nbsp;1  

**实例11：列出多个进程号对应的文件信息**  

lsof&nbsp;-p&nbsp;1，2，3  

**实例12：列出除了某个进程号，其他进程号所打开的文件信息**  

lsof&nbsp;-p&nbsp;^1  

**实例13：列出所有的网络连接**  

lsof&nbsp;-i  

**实例14：列出所有tcp&nbsp;网络连接信息**  

lsof&nbsp;-i&nbsp;tcp  

**实例15：列出所有udp网络连接信息**  

lsof&nbsp;-i&nbsp;udp  

**实例16：列出谁在使用某个端口**  

lsof&nbsp;-i&nbsp;:3306  

**实例17：列出谁在使用某个特定的udp端口**  

lsof&nbsp;-i&nbsp;udp:55  

**或者：特定的tcp端口**  

lsof&nbsp;-i&nbsp;tcp:80  

**实例18：列出某个用户的所有活跃的网络端口**  

lsof&nbsp;-a&nbsp;-u&nbsp;test&nbsp;-i  

**实例19：列出所有网络文件系统**  

lsof&nbsp;-N  

**实例20：域名socket文件**  

lsof&nbsp;-u  

**实例21：某个用户组所打开的文件信息**  

lsof&nbsp;-g&nbsp;5555  

**实例22：根据文件描述列出对应的文件信息**  

lsof&nbsp;-d&nbsp;description(like&nbsp;2)  

例如：lsof&nbsp;&nbsp;-d&nbsp;&nbsp;txt  

例如：lsof&nbsp;&nbsp;-d&nbsp;&nbsp;1  

例如：lsof&nbsp;&nbsp;-d&nbsp;&nbsp;2  

**说明：** 0表示标准输入，1表示标准输出，2表示标准错误，从而可知：所以大多数应用程序所打开的文件的&nbsp;FD&nbsp;都是从&nbsp;3&nbsp;开始。  

**实例23：根据文件描述范围列出文件信息**  

lsof&nbsp;-d&nbsp;2-3  

**实例24：列出COMMAND列中包含字符串"&nbsp;sshd"，且文件描符的类型为txt的文件信息**  

[root@localhost&nbsp;soft]#&nbsp;lsof&nbsp;-c&nbsp;sshd&nbsp;-a&nbsp;-d&nbsp;txt  
COMMAND&nbsp;&nbsp;&nbsp;PID&nbsp;USER&nbsp;&nbsp;FD&nbsp;&nbsp;&nbsp;TYPE&nbsp;DEVICE&nbsp;&nbsp;&nbsp;SIZE&nbsp;&nbsp;&nbsp;&nbsp;NODE&nbsp;NAME  
sshd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2756&nbsp;root&nbsp;txt&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;409488&nbsp;1027867&nbsp;/usr/sbin/sshd  
sshd&nbsp;&nbsp;&nbsp;&nbsp;24155&nbsp;root&nbsp;txt&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;409488&nbsp;1027867&nbsp;/usr/sbin/sshd  
sshd&nbsp;&nbsp;&nbsp;&nbsp;24905&nbsp;root&nbsp;txt&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;409488&nbsp;1027867&nbsp;/usr/sbin/sshd  
sshd&nbsp;&nbsp;&nbsp;&nbsp;24937&nbsp;root&nbsp;txt&nbsp;&nbsp;&nbsp;&nbsp;REG&nbsp;&nbsp;&nbsp;&nbsp;8，2&nbsp;409488&nbsp;1027867&nbsp;/usr/sbin/sshd  

**实例25：列出被进程号为1234的进程所打开的所有IPV4&nbsp;network&nbsp;files**  

lsof&nbsp;-i&nbsp;4&nbsp;-a&nbsp;-p&nbsp;1234  

**实例26：** 列出目前连接主机peida.linux上端口为：20，21，22，25，53，80相关的所有文件信息，且每隔3秒不断的执行lsof指令  

lsof&nbsp;-i&nbsp;@peida。linux:20，21，22，25，53，80&nbsp;&nbsp;-r&nbsp;&nbsp;3  

### [watch,监测一个命令的运行结果](http://www.cnblogs.com/peida/archive/2012/12/31/2840241.html)  

**watch[参数][命令]**  

可以将命令的输出结果输出到标准输出设备，多用于周期性执行命令/定时执行命令  

**选项和参数：**  

-n或--interval&nbsp;&nbsp;watch缺省每2秒运行一下程序，可以用-n或-interval来指定间隔的时间。  

-d或--differences&nbsp;&nbsp;用-d或--differences&nbsp;选项watch&nbsp;会高亮显示变化的区域。&nbsp;而-d=cumulative选项会把变动过的地方(不管最近的那次有没有变动)都高亮显示出来。  

-t&nbsp;或-no-title&nbsp;&nbsp;会关闭watch命令在顶部的时间间隔，命令，当前时间的输出。  

-h，&nbsp;--help&nbsp;查看帮助文档  

watch是一个非常实用的命令，基本所有的Linux发行版都带有这个小工具，如同名字一样，watch可以帮你监测一个命令的运行结果，省得你一遍遍的手动运行。在Linux下，watch是周期性的执行下个程序，并全屏显示执行结果。你可以拿他来监测你想要的一切命令的结果变化，比如&nbsp;tail&nbsp;一个&nbsp;log&nbsp;文件，ls&nbsp;监测某个文件的大小变化，看你的想象力了！  

**实例1：每隔一秒高亮显示网络链接数的变化情况**  

watch&nbsp;-n&nbsp;1&nbsp;-d&nbsp;netstat&nbsp;-ant  

**其它操作：**  
切换终端：&nbsp;Ctrl+x  
退出watch：Ctrl+g  

**实例2：每隔一秒高亮显示http链接数的变化情况**  

watch&nbsp;-n&nbsp;1&nbsp;-d&nbsp;'pstree|grep&nbsp;http'  

**说明：** 每隔一秒高亮显示http链接数的变化情况。&nbsp;后面接的命令若带有管道符，需要加''将命令区域归整。  

**实例3：实时查看模拟攻击客户机建立起来的连接数**  

watch&nbsp;'netstat&nbsp;-an&nbsp;|&nbsp;grep:21&nbsp;|&nbsp;\&nbsp;grep&lt;模拟攻击客户机的IP&gt;|&nbsp;wc&nbsp;-l'  

**实例4：监测当前目录中&nbsp;scf'&nbsp;的文件的变化**  

watch&nbsp;-d&nbsp;'ls&nbsp;-l|grep&nbsp;scf'  

**实例5：10秒一次输出系统的平均负载**  

watch&nbsp;-n&nbsp;10&nbsp;'cat&nbsp;/proc/loadavg'  

### [crontab命令](http://www.cnblogs.com/peida/archive/2013/01/08/2850483.html)  

前一天学习了&nbsp;at&nbsp;命令是针对仅运行一次的任务，循环运行的例行性计划任务，linux系统则是由&nbsp;cron&nbsp;(crond)&nbsp;这个系统服务来控制的。Linux&nbsp;系统上面原本就有非常多的计划性工作，因此这个系统服务是默认启动的。另外，&nbsp;由于使用者自己也可以设置计划任务，所以，&nbsp;Linux&nbsp;系统也提供了使用者控制计划任务的命令&nbsp;:crontab&nbsp;命令。  

**一、crond简介**  

crond是linux下用来周期性的执行某种任务或等待处理某些事件的一个守护进程，与windows下的计划任务类似，当安装完成操作系统后，默认会安装此服务工具，并且会自动启动crond进程，crond进程每分钟会定期检查是否有要执行的任务，如果有要执行的任务，则自动执行该任务。  

Linux下的任务调度分为两类，系统任务调度和用户任务调度。  

系统任务调度：系统周期性所要执行的工作，比如写缓存数据到硬盘、日志清理等。在/etc目录下有一个crontab文件，这个就是系统任务调度的配置文件。  

/etc/crontab文件包括下面几行：  

#&nbsp;cat&nbsp;/etc/crontab  

SHELL=/bin/bash  

PATH=/sbin:/bin:/usr/sbin:/usr/bin  

MAILTO=""HOME=/  

#&nbsp;run-parts  

51&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;root&nbsp;run-parts&nbsp;/etc/cron。hourly  

24&nbsp;7&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;root&nbsp;run-parts&nbsp;/etc/cron。daily  

22&nbsp;4&nbsp;\*&nbsp;\*&nbsp;0&nbsp;root&nbsp;run-parts&nbsp;/etc/cron。weekly  

42&nbsp;4&nbsp;1&nbsp;\*&nbsp;\*&nbsp;root&nbsp;run-parts&nbsp;/etc/cron。monthly  

#  

前四行是用来配置crond任务运行的环境变量，第一行SHELL变量指定了系统要使用哪个shell，这里是bash，第二行PATH变量指定了系统执行命令的路径，第三行MAILTO变量指定了crond的任务执行信息将通过电子邮件发送给root用户，如果MAILTO变量的值为空，则表示不发送任务执行信息给用户，第四行的HOME变量指定了在执行命令或者脚本时使用的主目录。第六至九行表示的含义将在下个小节详细讲述。这里不在多说。  

用户任务调度：用户定期要执行的工作，比如用户数据备份、定时邮件提醒等。用户可以使用&nbsp;crontab&nbsp;工具来定制自己的计划任务。所有用户定义的crontab&nbsp;文件都被保存在&nbsp;/var/spool/cron目录中。其文件名与用户名一致。  

**使用者权限文件：**  

文件：  

/etc/cron。deny  

说明：  

该文件中所列用户不允许使用crontab命令  

文件：  

/etc/cron。allow  

说明：  

该文件中所列用户允许使用crontab命令  

文件：  

/var/spool/cron/  

说明：  

所有用户crontab文件存放的目录，以用户名命名  

**crontab文件的含义：**  

用户所建立的crontab文件中，每一行都代表一项任务，每行的每个字段代表一项设置，它的格式共分为六个字段，前五段是时间设定段，第六段是要执行的命令段，格式如下：  

minute&nbsp;&nbsp;&nbsp;hour&nbsp;&nbsp;&nbsp;day&nbsp;&nbsp;&nbsp;month&nbsp;&nbsp;&nbsp;week&nbsp;&nbsp;&nbsp;command  

其中：  

minute：&nbsp;表示分钟，可以是从0到59之间的任何整数。  

hour：表示小时，可以是从0到23之间的任何整数。  

day：表示日期，可以是从1到31之间的任何整数。  

month：表示月份，可以是从1到12之间的任何整数。  

week：表示星期几，可以是从0到7之间的任何整数，这里的0或7代表星期日。  

command：要执行的命令，可以是系统命令，也可以是自己编写的脚本文件。  

![](images/476ae3726b877fb49b770095790b5e2c5b8a59a0a83528f8764e1aa088caa703.png)  

**在以上各个字段中，还可以使用以下特殊字符：**  

星号(\*)：代表所有可能的值，例如month字段如果是星号，则表示在满足其它字段的制约条件后每月都执行该命令操作。  

逗号(，)：可以用逗号隔开的值指定一个列表范围，例如，“1，2，5，7，8，9”  

中杠(-)：可以用整数之间的中杠表示一个整数范围，例如“2-6”表示“2，3，4，5，6”  

正斜线(/)：可以用正斜线指定时间的间隔频率，例如“0-23/2”表示每两小时执行一次。同时正斜线可以和星号一起使用，例如\*/10，如果用在minute字段，表示每十分钟执行一次。  

**二、crond服务**  

安装crontab：  

yum&nbsp;install&nbsp;crontabs  

服务操作说明：  

/sbin/service&nbsp;crond&nbsp;start&nbsp;//启动服务  

/sbin/service&nbsp;crond&nbsp;stop&nbsp;//关闭服务  

/sbin/service&nbsp;crond&nbsp;restart&nbsp;//重启服务  

/sbin/service&nbsp;crond&nbsp;reload&nbsp;//重新载入配置  

查看crontab服务状态：  

service&nbsp;crond&nbsp;status  

手动启动crontab服务：  

service&nbsp;crond&nbsp;start  

查看crontab服务是否已设置为开机启动，执行命令：  

ntsysv  

加入开机自动启动：  

chkconfig&nbsp;–level&nbsp;35&nbsp;crond&nbsp;on  

**三、crontab命令详解**  

**1．命令格式：**  

crontab&nbsp;[-u&nbsp;user]&nbsp;file  

crontab&nbsp;[-u&nbsp;user]&nbsp;[&nbsp;-e&nbsp;|&nbsp;-l&nbsp;|&nbsp;-r&nbsp;]  

**2．命令功能：**  

通过crontab&nbsp;命令，我们可以在固定的间隔时间执行指定的系统指令或&nbsp;shell&nbsp;script脚本。时间间隔的单位可以是分钟、小时、日、月、周及以上的任意组合。这个命令非常设合周期性的日志分析或数据备份等工作。  

**3．命令参数：**  

-u&nbsp;user：用来设定某个用户的crontab服务，例如，“-u&nbsp;ixdba”表示设定ixdba用户的crontab服务，此参数一般有root用户来运行。  

file：file是命令文件的名字，表示将file做为crontab的任务列表文件并载入crontab。如果在命令行中没有指定这个文件，crontab命令将接受标准输入(键盘)上键入的命令，并将它们载入crontab。  

-e：编辑某个用户的crontab文件内容。如果不指定用户，则表示编辑当前用户的crontab文件。  

-l：显示某个用户的crontab文件内容，如果不指定用户，则表示显示当前用户的crontab文件内容。  

-r：从/var/spool/cron目录中删除某个用户的crontab文件，如果不指定用户，则默认删除当前用户的crontab文件。  

-i：在删除用户的crontab文件时给确认提示。  

**4．常用方法：**  

**1).&nbsp;创建一个新的crontab文件**  

在考虑向cron进程提交一个crontab文件之前，首先要做的一件事情就是设置环境变量EDITOR。cron进程根据它来确定使用哪个编辑器编辑crontab文件。9&nbsp;9&nbsp;%的UNIX和LINUX用户都使用vi，如果你也是这样，那么你就编辑\$&nbsp;HOME目录下的。&nbsp;profile文件，在其中加入这样一行：  

EDITOR=vi;&nbsp;export&nbsp;EDITOR  

然后保存并退出。不妨创建一个名为<user>&nbsp;cron的文件，其中<user>是用户名，例如，&nbsp;davecron。在该文件中加入如下的内容。  

#&nbsp;(put&nbsp;your&nbsp;own&nbsp;initials&nbsp;here)echo&nbsp;the&nbsp;date&nbsp;to&nbsp;the&nbsp;console&nbsp;every  

#&nbsp;15minutes&nbsp;between&nbsp;6pm&nbsp;and&nbsp;6am  

0，15，30，45&nbsp;18-06&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;/bin/echo&nbsp;'date'&nbsp;&gt;&nbsp;/dev/console  

保存并退出。确信前面5个域用空格分隔。  

在上面的例子中，系统将每隔1&nbsp;5分钟向控制台输出一次当前时间。如果系统崩溃或挂起，从最后所显示的时间就可以一眼看出系统是什么时间停止工作的。在有些系统中，用tty1来表示控制台，可以根据实际情况对上面的例子进行相应的修改。为了提交你刚刚创建的crontab文件，可以把这个新创建的文件作为cron命令的参数：  

\$&nbsp;crontab&nbsp;davecron  

现在该文件已经提交给cron进程，它将每隔1&nbsp;5分钟运行一次。  

同时，新创建文件的一个副本已经被放在/var/spool/cron目录中，文件名就是用户名(即dave)。  

**2).&nbsp;列出crontab文件**  

为了列出crontab文件，可以用：  

\$&nbsp;crontab&nbsp;-l  

0，15，30，45，18-06&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;/bin/echo&nbsp;\`date\`&nbsp;&gt;&nbsp;dev/tty1  

你将会看到和上面类似的内容。可以使用这种方法在\$&nbsp;H&nbsp;O&nbsp;M&nbsp;E目录中对crontab文件做一备份：  

\$&nbsp;crontab&nbsp;-l&nbsp;&gt;&nbsp;\$HOME/mycron  

这样，一旦不小心误删了crontab文件，可以用上一节所讲述的方法迅速恢复。  

**3).&nbsp;编辑crontab文件**  

如果希望添加、删除或编辑crontab文件中的条目，而E&nbsp;D&nbsp;I&nbsp;TO&nbsp;R环境变量又设置为v&nbsp;i，那么就可以用v&nbsp;i来编辑crontab文件，相应的命令为：  

\$&nbsp;crontab&nbsp;-e  

可以像使用v&nbsp;i编辑其他任何文件那样修改crontab文件并退出。如果修改了某些条目或添加了新的条目，那么在保存该文件时，&nbsp;c&nbsp;r&nbsp;o&nbsp;n会对其进行必要的完整性检查。如果其中的某个域出现了超出允许范围的值，它会提示你。  

我们在编辑crontab文件时，没准会加入新的条目。例如，加入下面的一条：  

#&nbsp;DT:delete&nbsp;core&nbsp;files，at&nbsp;3。30am&nbsp;on&nbsp;1，7，14，21，26，26&nbsp;days&nbsp;of&nbsp;each&nbsp;month  

30&nbsp;3&nbsp;1，7，14，21，26&nbsp;\*&nbsp;\*&nbsp;/bin/find&nbsp;-name&nbsp;"core'&nbsp;-exec&nbsp;rm&nbsp;{}&nbsp;\;  

现在保存并退出。最好在crontab文件的每一个条目之上加入一条注释，这样就可以知道它的功能、运行时间，更为重要的是，知道这是哪位用户的作业。  

现在让我们使用前面讲过的crontab&nbsp;-l命令列出它的全部信息：  

\$&nbsp;crontab&nbsp;-l  

#&nbsp;(crondave&nbsp;installed&nbsp;on&nbsp;Tue&nbsp;May&nbsp;4&nbsp;13:07:43&nbsp;1999)  

#&nbsp;DT:ech&nbsp;the&nbsp;date&nbsp;to&nbsp;the&nbsp;console&nbsp;every&nbsp;30&nbsp;minites  

0，15，30，45&nbsp;18-06&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;/bin/echo&nbsp;\`date\`&nbsp;&gt;&nbsp;/dev/tty1  

#&nbsp;DT:delete&nbsp;core&nbsp;files，at&nbsp;3。30am&nbsp;on&nbsp;1，7，14，21，26，26&nbsp;days&nbsp;of&nbsp;each&nbsp;month  

30&nbsp;3&nbsp;1，7，14，21，26&nbsp;\*&nbsp;\*&nbsp;/bin/find&nbsp;-name&nbsp;"core'&nbsp;-exec&nbsp;rm&nbsp;{}&nbsp;\;  

**4).&nbsp;删除crontab文件**  

要删除crontab文件，可以用：  

\$&nbsp;crontab&nbsp;-r  

**5).&nbsp;恢复丢失的crontab文件**  

如果不小心误删了crontab文件，假设你在自己的\$&nbsp;H&nbsp;O&nbsp;M&nbsp;E目录下还有一个备份，那么可以将其拷贝到/var/spool/cron/<username>，其中<username>是用户名。如果由于权限问题无法完成拷贝，可以用：  

\$&nbsp;crontab&nbsp;<filename>  

其中，<filename>是你在\$&nbsp;H&nbsp;O&nbsp;M&nbsp;E目录中副本的文件名。  

我建议你在自己的\$&nbsp;H&nbsp;O&nbsp;M&nbsp;E目录中保存一个该文件的副本。我就有过类似的经历，有数次误删了crontab文件(因为r键紧挨在e键的右边)。这就是为什么有些系统文档建议不要直接编辑crontab文件，而是编辑该文件的一个副本，然后重新提交新的文件。  

有些crontab的变体有些怪异，所以在使用crontab命令时要格外小心。如果遗漏了任何选项，crontab可能会打开一个空文件，或者看起来像是个空文件。这时敲delete键退出，不要按<ctrl-d>，否则你将丢失crontab文件。  

**5．使用实例**  

实例1：每1分钟执行一次command  

命令：  

\*&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;command  

实例2：每小时的第3和第15分钟执行  

命令：  

3，15&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;command  

实例3：在上午8点到11点的第3和第15分钟执行  

命令：  

3，15&nbsp;8-11&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;command  

实例4：每隔两天的上午8点到11点的第3和第15分钟执行  

命令：  

3，15&nbsp;8-11&nbsp;\*/2&nbsp;\*&nbsp;\*&nbsp;command  

实例5：每个星期一的上午8点到11点的第3和第15分钟执行  

命令：  

3，15&nbsp;8-11&nbsp;\*&nbsp;\*&nbsp;1&nbsp;command  

实例6：每晚的21:30重启smb  

命令：  

30&nbsp;21&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;/etc/init。d/smb&nbsp;restart  

实例7：每月1、10、22日的4&nbsp;:&nbsp;45重启smb  

命令：  

45&nbsp;4&nbsp;1，10，22&nbsp;\*&nbsp;\*&nbsp;/etc/init。d/smb&nbsp;restart  

实例8：每周六、周日的1&nbsp;:&nbsp;10重启smb  

命令：  

10&nbsp;1&nbsp;\*&nbsp;\*&nbsp;6，0&nbsp;/etc/init。d/smb&nbsp;restart  

实例9：每天18&nbsp;:&nbsp;00至23&nbsp;:&nbsp;00之间每隔30分钟重启smb  

命令：  

0，30&nbsp;18-23&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;/etc/init。d/smb&nbsp;restart  

实例10：每星期六的晚上11&nbsp;:&nbsp;00&nbsp;pm重启smb  

命令：  

0&nbsp;23&nbsp;\*&nbsp;\*&nbsp;6&nbsp;/etc/init。d/smb&nbsp;restart  

实例11：每一小时重启smb  

命令：  

\*&nbsp;\*/1&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;/etc/init。d/smb&nbsp;restart  

实例12：晚上11点到早上7点之间，每隔一小时重启smb  

命令：  

\*&nbsp;23-7/1&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;/etc/init。d/smb&nbsp;restart  

实例13：每月的4号与每周一到周三的11点重启smb  

命令：  

0&nbsp;11&nbsp;4&nbsp;\*&nbsp;mon-wed&nbsp;/etc/init。d/smb&nbsp;restart  

实例14：一月一号的4点重启smb  

命令：  

0&nbsp;4&nbsp;1&nbsp;jan&nbsp;\*&nbsp;/etc/init。d/smb&nbsp;restart  

实例15：每小时执行/etc/cron.hourly目录内的脚本  

命令：  

01&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;root&nbsp;run-parts&nbsp;/etc/cron。hourly  

说明：run-parts这个参数了，如果去掉这个参数的话，后面就可以写要运行的某个脚本名，而不是目录名了  

**四、使用注意事项**  

**1.&nbsp;注意环境变量问题**  

有时我们创建了一个crontab，但是这个任务却无法自动执行，而手动执行这个任务却没有问题，这种情况一般是由于在crontab文件中没有配置环境变量引起的。  

在crontab文件中定义多个调度任务时，需要特别注意的一个问题就是环境变量的设置，因为我们手动执行某个任务时，是在当前shell环境下进行的，程序当然能找到环境变量，而系统自动执行任务调度时，是不会加载任何环境变量的，因此，就需要在crontab文件中指定任务运行所需的所有环境变量，这样，系统执行任务调度时就没有问题了。  

不要假定cron知道所需要的特殊环境，它其实并不知道。所以你要保证在shelll脚本中提供所有必要的路径和环境变量，除了一些自动设置的全局变量。所以注意如下3点：  

1)脚本中涉及文件路径时写全局路径；  

2)脚本执行要用到java或其他环境变量时，通过source命令引入环境变量，如：  

cat&nbsp;start\_cbp。sh  

#!/bin/sh  

source&nbsp;/etc/profile  

export&nbsp;RUN\_CONF=/home/d139/conf/platform/cbp/cbp\_jboss。conf  

/usr/local/jboss-4。0。5/bin/run。sh&nbsp;-c&nbsp;mev&nbsp;&amp;  

3)当手动执行脚本OK，但是crontab死活不执行时。这时必须大胆怀疑是环境变量惹的祸，并可以尝试在crontab中直接引入环境变量解决问题。如：  

0&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;。&nbsp;/etc/profile;/bin/sh&nbsp;/var/www/java/audit\_no\_count/bin/restart\_audit。sh  

**2.&nbsp;注意清理系统用户的邮件日志**  

每条任务调度执行完毕，系统都会将任务输出信息通过电子邮件的形式发送给当前系统用户，这样日积月累，日志信息会非常大，可能会影响系统的正常运行，因此，将每条任务进行重定向处理非常重要。  

例如，可以在crontab文件中设置如下形式，忽略日志输出：  

0&nbsp;\*/3&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;/usr/local/apache2/apachectl&nbsp;restart&nbsp;&gt;/dev/null&nbsp;2&gt;&amp;1  

“/dev/null&nbsp;2&gt;&amp;1”表示先将标准输出重定向到/dev/null，然后将标准错误重定向到标准输出，由于标准输出已经重定向到了/dev/null，因此标准错误也会重定向到/dev/null，这样日志输出问题就解决了。  

**3.&nbsp;系统级任务调度与用户级任务调度**  

系统级任务调度主要完成系统的一些维护操作，用户级任务调度主要完成用户自定义的一些任务，可以将用户级任务调度放到系统级任务调度来完成(不建议这么做)，但是反过来却不行，root用户的任务调度操作可以通过“crontab&nbsp;–uroot&nbsp;–e”来设置，也可以将调度任务直接写入/etc/crontab文件，需要注意的是，如果要定义一个定时重启系统的任务，就必须将任务放到/etc/crontab文件，即使在root用户下创建一个定时重启系统的任务也是无效的。  

**4.&nbsp;其他注意事项**  

新创建的cron&nbsp;job，不会马上执行，至少要过2分钟才执行。如果重启cron则马上执行。  

当crontab突然失效时，可以尝试/etc/init。d/crond&nbsp;restart解决问题。或者查看日志看某个job有没有执行/报错tail&nbsp;-f&nbsp;/var/log/cron。  

千万别乱运行crontab&nbsp;-r。它从Crontab目录(/var/spool/cron)中删除用户的Crontab文件。删除了该用户的所有crontab都没了。  

在crontab中%是有特殊含义的，表示换行的意思。如果要用的话必须进行转义\%，如经常用的date&nbsp;‘+%Y%m%d’在crontab里是不会执行的，应该换成date&nbsp;‘+\%Y\%m\%d’。  

## 九、网络命令  

### [ifconfig,获取/设置网络接口配置信息](http://www.cnblogs.com/peida/archive/2013/02/27/2934525.html)  

许多windows非常熟悉ipconfig命令行工具，它被用来获取网络接口配置信息并对此进行修改。Linux系统拥有一个类似的工具，也就是ifconfig(interfaces&nbsp;config)。通常需要以root身份登录或使用sudo以便在Linux机器上使用ifconfig工具。依赖于ifconfig命令中使用一些选项属性，ifconfig工具不仅可以被用来简单地获取网络接口配置信息，还可以修改这些配置。  

**1．命令格式：**  

ifconfig&nbsp;[网络设备]&nbsp;[参数]  

**2．命令功能：**  

ifconfig&nbsp;命令用来查看和配置网络设备。当网络环境发生改变时可通过此命令对网络进行相应的配置。  

**3．命令参数：**  

up&nbsp;启动指定网络设备/网卡。  

down&nbsp;关闭指定网络设备/网卡。该参数可以有效地阻止通过指定接口的IP信息流，如果想永久地关闭一个接口，我们还需要从核心路由表中将该接口的路由信息全部删除。  

arp&nbsp;设置指定网卡是否支持ARP协议。  

-promisc&nbsp;设置是否支持网卡的promiscuous模式，如果选择此参数，网卡将接收网络中发给它所有的数据包  

-allmulti&nbsp;设置是否支持多播模式，如果选择此参数，网卡将接收网络中所有的多播数据包  

-a&nbsp;显示全部接口信息  

-s&nbsp;显示摘要信息(类似于&nbsp;netstat&nbsp;-i)  

add&nbsp;给指定网卡配置IPv6地址  

del&nbsp;删除指定网卡的IPv6地址  

&lt;硬件地址&gt;&nbsp;配置网卡最大的传输单元  

mtu&lt;字节数&gt;&nbsp;设置网卡的最大传输单元&nbsp;(bytes)  

netmask&lt;子网掩码&gt;&nbsp;设置网卡的子网掩码。掩码可以是有前缀0x的32位十六进制数，也可以是用点分开的4个十进制数。如果不打算将网络分成子网，可以不管这一选项；如果要使用子网，那么请记住，网络中每一个系统必须有相同子网掩码。  

tunel&nbsp;建立隧道  

dstaddr&nbsp;设定一个远端地址，建立点对点通信  

-broadcast&lt;地址&gt;&nbsp;为指定网卡设置广播协议  

-pointtopoint&lt;地址&gt;&nbsp;为网卡设置点对点通讯协议  

multicast&nbsp;为网卡设置组播标志  

address&nbsp;为网卡设置IPv4地址  

txqueuelen&lt;长度&gt;&nbsp;为网卡设置传输列队的长度  

**4．使用实例：**  

**实例1：显示网络设备信息(激活状态的)**  

#&nbsp;ifconfig  
eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link&nbsp;encap:Ethernet&nbsp;&nbsp;HWaddr&nbsp;00:50:56:BF:26:20&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inet&nbsp;addr:192.168.120.204&nbsp;&nbsp;Bcast:192.168.120.255&nbsp;&nbsp;Mask:255.255.255.0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UP&nbsp;BROADCAST&nbsp;RUNNING&nbsp;MULTICAST&nbsp;&nbsp;MTU:1500&nbsp;&nbsp;Metric:1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;packets:8700857&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;frame:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TX&nbsp;packets:31533&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;carrier:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisions:0&nbsp;txqueuelen:1000&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;bytes:596390239&nbsp;(568.7&nbsp;MiB)&nbsp;&nbsp;TX&nbsp;bytes:2886956&nbsp;(2.7&nbsp;MiB)  

lo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link&nbsp;encap:Local&nbsp;Loopback&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inet&nbsp;addr:127.0.0.1&nbsp;&nbsp;Mask:255.0.0.0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UP&nbsp;LOOPBACK&nbsp;RUNNING&nbsp;&nbsp;MTU:16436&nbsp;&nbsp;Metric:1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;packets:68&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;frame:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TX&nbsp;packets:68&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;carrier:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisions:0&nbsp;txqueuelen:0&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;bytes:2856&nbsp;(2.7&nbsp;KiB)&nbsp;&nbsp;TX&nbsp;bytes:2856&nbsp;(2.7&nbsp;KiB)  

**说明：**  

eth0&nbsp;表示第一块网卡，&nbsp;其中&nbsp;HWaddr&nbsp;表示网卡的物理地址，可以看到目前这个网卡的物理地址(MAC地址)是&nbsp;00:50:56:BF:26:20  

inet&nbsp;addr&nbsp;用来表示网卡的IP地址，此网卡的&nbsp;IP地址是&nbsp;192。168。120。204，广播地址，&nbsp;Bcast:192。168。120。255，掩码地址Mask:255。255。255。0  

lo&nbsp;是表示主机的回坏地址，这个一般是用来测试一个网络程序，但又不想让局域网或外网的用户能够查看，只能在此台主机上运行和查看所用的网络接口。比如把&nbsp;HTTPD服务器的指定到回坏地址，在浏览器输入&nbsp;127。0。0。1&nbsp;就能看到你所架WEB网站了。但只是您能看得到，局域网的其它主机或用户无从知道。  

第一行：连接类型：Ethernet(以太网)HWaddr(硬件mac地址)  

第二行：网卡的IP地址、子网、掩码  

第三行：UP(代表网卡开启状态)RUNNING(代表网卡的网线被接上)MULTICAST(支持组播)MTU:1500(最大传输单元)：1500字节  

第四、五行：接收、发送数据包情况统计  

第七行：接收、发送数据字节数统计信息。  

**实例2：启动关闭指定网卡**  

ifconfig&nbsp;eth0&nbsp;up  

ifconfig&nbsp;eth0&nbsp;down  

**说明：** ifconfig&nbsp;eth0&nbsp;up&nbsp;为启动网卡eth0&nbsp;；ifconfig&nbsp;eth0&nbsp;down&nbsp;为关闭网卡eth0。ssh登陆linux服务器操作要小心，关闭了就不能开启了，除非你有多网卡。  

**实例3：为网卡配置和删除IPv6地址**  

ifconfig&nbsp;eth0&nbsp;add&nbsp;33ffe:3240:800:1005::2/64  

ifconfig&nbsp;eth0&nbsp;del&nbsp;33ffe:3240:800:1005::2/64  

**说明：**  

ifconfig&nbsp;eth0&nbsp;add&nbsp;33ffe:3240:800:1005::2/64&nbsp;为网卡eth0配置IPv6地址；  

ifconfig&nbsp;eth0&nbsp;add&nbsp;33ffe:3240:800:1005::2/64&nbsp;为网卡eth0删除IPv6地址；  

练习的时候，ssh登陆linux服务器操作要小心，关闭了就不能开启了，除非你有多网卡。  

**实例4：** 用ifconfig修改MAC地址  

#&nbsp;ifconfig&nbsp;eth0&nbsp;down&nbsp;//关闭网卡  
#&nbsp;ifconfig&nbsp;eth0&nbsp;hw&nbsp;ether&nbsp;00:AA:BB:CC:DD:EE&nbsp;//修改MAC地址  
#&nbsp;ifconfig&nbsp;eth0&nbsp;up&nbsp;//启动网卡  
#&nbsp;ifconfig  
eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link&nbsp;encap:Ethernet&nbsp;&nbsp;HWaddr&nbsp;00:AA:BB:CC:DD:EE&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inet&nbsp;addr:192.168.120.204&nbsp;&nbsp;Bcast:192.168.120.255&nbsp;&nbsp;Mask:255.255.255.0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UP&nbsp;BROADCAST&nbsp;RUNNING&nbsp;MULTICAST&nbsp;&nbsp;MTU:1500&nbsp;&nbsp;Metric:1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;packets:8700857&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;frame:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TX&nbsp;packets:31533&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;carrier:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisions:0&nbsp;txqueuelen:1000&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;bytes:596390239&nbsp;(568.7&nbsp;MiB)&nbsp;&nbsp;TX&nbsp;bytes:2886956&nbsp;(2.7&nbsp;MiB)  

lo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link&nbsp;encap:Local&nbsp;Loopback&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inet&nbsp;addr:127.0.0.1&nbsp;&nbsp;Mask:255.0.0.0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UP&nbsp;LOOPBACK&nbsp;RUNNING&nbsp;&nbsp;MTU:16436&nbsp;&nbsp;Metric:1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;packets:68&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;frame:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TX&nbsp;packets:68&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;carrier:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisions:0&nbsp;txqueuelen:0&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;bytes:2856&nbsp;(2.7&nbsp;KiB)&nbsp;&nbsp;TX&nbsp;bytes:2856&nbsp;(2.7&nbsp;KiB)  
#&nbsp;ifconfig&nbsp;eth0&nbsp;down ;&nbsp;ifconfig&nbsp;eth0&nbsp;hw&nbsp;ether&nbsp;00:50:56:BF:26:20 ; &nbsp;ifconfig&nbsp;eth0&nbsp;up   
#&nbsp;ifconfig  
eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link&nbsp;encap:Ethernet&nbsp;&nbsp;HWaddr&nbsp;00:50:56:BF:26:20&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inet&nbsp;addr:192.168.120.204&nbsp;&nbsp;Bcast:192.168.120.255&nbsp;&nbsp;Mask:255.255.255.0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UP&nbsp;BROADCAST&nbsp;RUNNING&nbsp;MULTICAST&nbsp;&nbsp;MTU:1500&nbsp;&nbsp;Metric:1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;packets:8700857&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;frame:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TX&nbsp;packets:31533&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;carrier:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisions:0&nbsp;txqueuelen:1000&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;bytes:596390239&nbsp;(568.7&nbsp;MiB)&nbsp;&nbsp;TX&nbsp;bytes:2886956&nbsp;(2.7&nbsp;MiB)  

lo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link&nbsp;encap:Local&nbsp;Loopback&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inet&nbsp;addr:127.0.0.1&nbsp;&nbsp;Mask:255.0.0.0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UP&nbsp;LOOPBACK&nbsp;RUNNING&nbsp;&nbsp;MTU:16436&nbsp;&nbsp;Metric:1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;packets:68&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;frame:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TX&nbsp;packets:68&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;carrier:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisions:0&nbsp;txqueuelen:0&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;bytes:2856&nbsp;(2.7&nbsp;KiB)&nbsp;&nbsp;TX&nbsp;bytes:2856&nbsp;(2.7&nbsp;KiB)  

**修改mac/ip步骤：先down再设置ip最后up。** 如果不先down直接设置ip，ip会很快丢失。  

**实例5：配置IP地址**  

#&nbsp;ifconfig&nbsp;eth0&nbsp;192.168.120.56   
#&nbsp;ifconfig&nbsp;eth0&nbsp;192.168.120.56&nbsp;netmask&nbsp;255.255.255.0&nbsp;  
#&nbsp;ifconfig&nbsp;eth0&nbsp;192.168.120.56&nbsp;netmask&nbsp;255.255.255.0&nbsp;broadcast&nbsp;192.168.120.255  

**说明：**  

ifconfig&nbsp;eth0&nbsp;192.168.120.56  

给eth0网卡配置IP地：192.168.120.56  

ifconfig&nbsp;eth0&nbsp;192.168.120.56&nbsp;netmask&nbsp;255.255.255.0  

给eth0网卡配置IP地址：192.168.120.56&nbsp;，并加上子掩码：255.255.255.0  

ifconfig&nbsp;eth0&nbsp;192.168.120.56&nbsp;netmask&nbsp;255.255.255.0&nbsp;broadcast&nbsp;192.168.120.255  

/给eth0网卡配置IP地址：192.168.120.56，加上子掩码：255.255.255.0，加上个广播地址：&nbsp;192.168.120.255  

**实例6：启用和关闭ARP协议**  

#&nbsp;ifconfig&nbsp;eth0&nbsp;arp&nbsp;  
#&nbsp;ifconfig&nbsp;eth0&nbsp;-arp  

**说明：**  

ifconfig&nbsp;eth0&nbsp;arp&nbsp;开启网卡eth0&nbsp;的arp协议；  

ifconfig&nbsp;eth0&nbsp;-arp&nbsp;关闭网卡eth0&nbsp;的arp协议；  

**实例7：设置最大传输单元**  

#&nbsp;ifconfig&nbsp;eth0&nbsp;mtu&nbsp;1480  
#&nbsp;ifconfig  
eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link&nbsp;encap:Ethernet&nbsp;&nbsp;HWaddr&nbsp;00:50:56:BF:26:1F&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inet&nbsp;addr:192。168。120。203&nbsp;&nbsp;Bcast:192。168。120。255&nbsp;&nbsp;Mask:255。255。255。0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UP&nbsp;BROADCAST&nbsp;RUNNING&nbsp;MULTICAST&nbsp;&nbsp;MTU:1480&nbsp;&nbsp;Metric:1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;packets:8712395&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;frame:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TX&nbsp;packets:36631&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;carrier:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisions:0&nbsp;txqueuelen:1000&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;bytes:597062089&nbsp;(569。4&nbsp;MiB)&nbsp;&nbsp;TX&nbsp;bytes:2643973&nbsp;(2。5&nbsp;MiB)  

lo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link&nbsp;encap:Local&nbsp;Loopback&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inet&nbsp;addr:127。0。0。1&nbsp;&nbsp;Mask:255。0。0。0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UP&nbsp;LOOPBACK&nbsp;RUNNING&nbsp;&nbsp;MTU:16436&nbsp;&nbsp;Metric:1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;packets:9973&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;frame:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TX&nbsp;packets:9973&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;carrier:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisions:0&nbsp;txqueuelen:0&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;bytes:518096&nbsp;(505。9&nbsp;KiB)&nbsp;&nbsp;TX&nbsp;bytes:518096&nbsp;(505。9&nbsp;KiB)  

#&nbsp;ifconfig&nbsp;eth0&nbsp;mtu&nbsp;1500  
#&nbsp;ifconfig  
eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link&nbsp;encap:Ethernet&nbsp;&nbsp;HWaddr&nbsp;00:50:56:BF:26:1F&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inet&nbsp;addr:192。168。120。203&nbsp;&nbsp;Bcast:192。168。120。255&nbsp;&nbsp;Mask:255。255。255。0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UP&nbsp;BROADCAST&nbsp;RUNNING&nbsp;MULTICAST&nbsp;&nbsp;MTU:1500&nbsp;&nbsp;Metric:1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;packets:8712548&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;frame:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TX&nbsp;packets:36685&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;carrier:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisions:0&nbsp;txqueuelen:1000&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;bytes:597072333&nbsp;(569。4&nbsp;MiB)&nbsp;&nbsp;TX&nbsp;bytes:2650581&nbsp;(2。5&nbsp;MiB)  

lo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Link&nbsp;encap:Local&nbsp;Loopback&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inet&nbsp;addr:127。0。0。1&nbsp;&nbsp;Mask:255。0。0。0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UP&nbsp;LOOPBACK&nbsp;RUNNING&nbsp;&nbsp;MTU:16436&nbsp;&nbsp;Metric:1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;packets:9973&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;frame:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TX&nbsp;packets:9973&nbsp;errors:0&nbsp;dropped:0&nbsp;overruns:0&nbsp;carrier:0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisions:0&nbsp;txqueuelen:0&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RX&nbsp;bytes:518096&nbsp;(505。9&nbsp;KiB)&nbsp;&nbsp;TX&nbsp;bytes:518096&nbsp;(505。9&nbsp;KiB)  

**说明：** 设置能通过的最大数据包大小为&nbsp;1500&nbsp;bytes  

备注：用ifconfig命令配置的网卡信息，在网卡重启后机器重启后，配置就不存在。要想将上述的配置信息永远的存的电脑里，那就要修改网卡的配置文件了。  

### [route,显示和操作IP路由表](http://www.cnblogs.com/peida/archive/2013/03/05/2943698.html)  

**route&nbsp;[-f]&nbsp;[-p]&nbsp;[Command&nbsp;[Destination]&nbsp;[mask&nbsp;Netmask]&nbsp;[Gateway]&nbsp;[metric&nbsp;Metric]]&nbsp;[if&nbsp;Interface]]**  

Route命令是用于操作基于内核ip路由表，它的主要作用是创建一个静态路由让指定一个主机或者一个网络通过一个网络接口，如eth0。当使用"add"或者"del"参数时，路由表被修改，如果没有参数，则显示路由表当前的内容。  

**选项和参数：**  

-c&nbsp;显示更多信息  

-n&nbsp;不解析名字  

-v&nbsp;显示详细的处理信息  

-F&nbsp;显示发送信息  

-C&nbsp;显示路由缓存  

-f&nbsp;清除所有网关入口的路由表。  

-p&nbsp;与&nbsp;add&nbsp;命令一起使用时使路由具有永久性。  

add:添加一条新路由。  

del:删除一条路由。  

-net:目标地址是一个网络。  

-host:目标地址是一个主机。  

netmask:当添加一个网络路由时，需要使用网络掩码。  

gw:路由数据包通过网关。注意，你指定的网关必须能够达到。  

metric：设置路由跳数。  

Command&nbsp;指定您想运行的命令&nbsp;(Add/Change/Delete/Print)。  

Destination&nbsp;指定该路由的网络目标。  

mask&nbsp;Netmask&nbsp;指定与网络目标相关的网络掩码(也被称作子网掩码)。  

Gateway&nbsp;指定网络目标定义的地址集和子网掩码可以到达的前进或下一跃点&nbsp;IP&nbsp;地址。  

metric&nbsp;Metric&nbsp;为路由指定一个整数成本值标(从&nbsp;1&nbsp;至&nbsp;9999)，当在路由表(与转发的数据包目标地址最匹配)的多个路由中进行选择时可以使用。  

if&nbsp;Interface&nbsp;为可以访问目标的接口指定接口索引。若要获得一个接口列表和它们相应的接口索引，使用&nbsp;route&nbsp;print&nbsp;命令的显示功能。可以使用十进制或十六进制值进行接口索引。  

Linux系统的route命令用于显示和操作IP路由表(show/manipulate&nbsp;the&nbsp;IP&nbsp;routing&nbsp;table)。要实现两个不同的子网之间的通信，需要一台连接两个网络的路由器，或者同时位于两个网络的网关来实现。在Linux系统中，设置路由通常是为了解决以下问题：该Linux系统在一个局域网中，局域网中有一个网关，能够让机器访问Internet，那么就需要将这台机器的IP地址设置为Linux机器的默认路由。要注意的是，直接在命令行下执行route命令来添加路由，不会永久保存，当网卡重启或者机器重启之后，该路由就失效了；可以在/etc/rc。local中添加route命令来保证该路由设置永久有效。  

**实例1：显示当前路由**  

#&nbsp;route  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;Metric&nbsp;Ref&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
e192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.240&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
#&nbsp;route&nbsp;-n  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;Metric&nbsp;Ref&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.240&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  

**说明：** 第一行表示主机所在网络的地址为192.168.120.0，若数据传送目标是在本局域网内通信，则可直接通过eth0转发数据包;  

第四行表示数据传送目的是访问Internet，则由接口eth0，将数据包发送到网关192.168.120.240  

其中Flags为路由标志，标记当前网络节点的状态。  

Flags标志说明：  

U&nbsp;Up表示此路由当前为启动状态  

H&nbsp;Host，表示此网关为一主机  

G&nbsp;Gateway，表示此网关为一路由器  

R&nbsp;Reinstate&nbsp;Route，使用动态路由重新初始化的路由  

D&nbsp;Dynamically，此路由是动态性地写入  

M&nbsp;Modified，此路由是由路由守护程序或导向器动态修改  

!&nbsp;表示此路由当前为关闭状态  

备注：  

route&nbsp;-n&nbsp;(-n&nbsp;表示不解析名字，列出速度会比route&nbsp;快)  

**实例2：添加网关/设置网关**  

#&nbsp;route&nbsp;add&nbsp;-net&nbsp;224。0。0。0&nbsp;netmask&nbsp;240。0。0。0&nbsp;dev&nbsp;eth0  
#&nbsp;route  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;Metric&nbsp;Ref&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
224.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;240.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.240&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  

**说明：** 增加一条&nbsp;到达244.0.0.0的路由  

**实例3：屏蔽一条路由**  

#&nbsp;route&nbsp;add&nbsp;-net&nbsp;224.0.0.0&nbsp;netmask&nbsp;240.0.0.0&nbsp;reject  
#&nbsp;route  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;Metric&nbsp;Ref&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
224.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;240.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;!&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;-  
224.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;240.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.240&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  

**说明：** 增加一条屏蔽的路由，目的地址为&nbsp;224。x。x。x&nbsp;将被拒绝  

**实例4：删除路由记录**  

#&nbsp;route  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;Metric&nbsp;Ref&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
224.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;240.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;!&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;-  
224.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;240.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.240&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
#&nbsp;route&nbsp;del&nbsp;-net&nbsp;224.0.0.0&nbsp;netmask&nbsp;240.0.0.0  
#&nbsp;route  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;Metric&nbsp;Ref&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
224.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;240.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;!&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;-  
default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.240&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
#&nbsp;route&nbsp;del&nbsp;-net&nbsp;224.0.0.0&nbsp;netmask&nbsp;240.0.0.0&nbsp;reject  
#&nbsp;route  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;Metric&nbsp;Ref&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.240&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  

**实例5：删除和添加设置默认网关**  

#&nbsp;route&nbsp;del&nbsp;default&nbsp;gw&nbsp;192.168.120.240  
#&nbsp;route  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;Metric&nbsp;Ref&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
#&nbsp;route&nbsp;add&nbsp;default&nbsp;gw&nbsp;192.168.120.240  
#&nbsp;route  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;Metric&nbsp;Ref&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.240&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
#  

### [ping,测试与目标主机的连通性](http://www.cnblogs.com/peida/archive/2013/03/06/2945407.html)  

**ping&nbsp;[参数]&nbsp;[主机名或IP地址]**  

选项和参数：  

-d&nbsp;使用Socket的SO\_DEBUG功能。  

-f&nbsp;&nbsp;极限检测。大量且快速地送网络封包给一台机器，看它的回应。  

-n&nbsp;只输出数值。  

-q&nbsp;不显示任何传送封包的信息，只显示最后的结果。  

-r&nbsp;忽略普通的Routing&nbsp;Table，直接将数据包送到远端主机上。通常是查看本机的网络接口是否有问题。  

-R&nbsp;记录路由过程。  

-v&nbsp;详细显示指令的执行过程。  

<p>-c&nbsp;数目：在发送指定数目的包后停止。  

-i&nbsp;秒数：设定间隔几秒送一个网络封包给一台机器，预设值是一秒送一次。  

-I&nbsp;网络界面：使用指定的网络界面送出数据包。  

-l&nbsp;前置载入：设置在送出要求信息之前，先行发出的数据包。  

-p&nbsp;范本样式：设置填满数据包的范本样式。  

-s&nbsp;字节数：指定发送的数据字节数，预设值是56，加上8字节的ICMP头，一共是64ICMP数据字节。  

-t&nbsp;存活数值：设置存活数值TTL的大小。  

ping命令用于：确定网络和各外部主机的状态；跟踪和隔离硬件和软件问题；测试、评估和管理网络。如果主机正在运行并连在网上，它就对回送信号进行响应。每个回送信号请求包含一个网际协议(IP)和&nbsp;ICMP&nbsp;头，后面紧跟一个&nbsp;tim&nbsp;结构，以及来填写这个信息包的足够的字节。缺省情况是连续发送回送信号请求直到接收到中断信号(Ctrl-C)。  

ping&nbsp;命令每秒发送一个数据报并且为每个接收到的响应打印一行输出。ping&nbsp;命令计算信号往返时间和(信息)包丢失情况的统计信息，并且在完成之后显示一个简要总结。ping&nbsp;命令在程序超时或当接收到&nbsp;SIGINT&nbsp;信号时结束。Host&nbsp;参数或者是一个有效的主机名或者是因特网地址。  

Linux系统的ping命令是常用的网络命令，它通常用来测试与目标主机的连通性，我们经常会说“ping一下某机器，看是不是开着”、不能打开网页时会说“你先ping网关地址192。168。1。1试试”。它通过发送ICMP&nbsp;ECHO\_REQUEST数据包到网络主机(send&nbsp;ICMP&nbsp;ECHO\_REQUEST&nbsp;to&nbsp;network&nbsp;hosts)，并显示响应情况，这样我们就可以根据它输出的信息来确定目标主机是否可访问(但这不是绝对的)。有些服务器为了防止通过ping探测到，通过防火墙设置了禁止ping或者在内核参数中禁止ping，这样就不能通过ping确定该主机是否还处于开启状态。  

linux下的ping和windows下的ping稍有区别，linux下ping不会自动终止，需要按ctrl+c终止或者用参数-c指定要求完成的回应次数。  

**实例1：ping的通的情况**  

#&nbsp;ping&nbsp;192.168.120.205  
PING&nbsp;192.168.120.205&nbsp;(192.168.120.205)&nbsp;56(84)&nbsp;bytes&nbsp;of&nbsp;data.  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.205:&nbsp;icmp\_seq=1&nbsp;ttl=64&nbsp;time=0.720&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.205:&nbsp;icmp\_seq=2&nbsp;ttl=64&nbsp;time=0.181&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.205:&nbsp;icmp\_seq=3&nbsp;ttl=64&nbsp;time=0.191&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.205:&nbsp;icmp\_seq=4&nbsp;ttl=64&nbsp;time=0.188&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.205:&nbsp;icmp\_seq=5&nbsp;ttl=64&nbsp;time=0.189&nbsp;ms  

---&nbsp;192.168.120.205&nbsp;ping&nbsp;statistics&nbsp;---  
5&nbsp;packets&nbsp;transmitted，&nbsp;5&nbsp;received，&nbsp;0%&nbsp;packet&nbsp;loss，&nbsp;time&nbsp;4000ms  
rtt&nbsp;min/avg/max/mdev&nbsp;=&nbsp;0.181/0.293/0.720/0.214&nbsp;ms  
#  

**实例2：ping不通的情况**  

#&nbsp;ping&nbsp;192.168.120.202  
PING&nbsp;192.168.120.202&nbsp;(192.168.120.202)&nbsp;56(84)&nbsp;bytes&nbsp;of&nbsp;data.  
From&nbsp;192.168.120.204&nbsp;icmp\_seq=1&nbsp;Destination&nbsp;Host&nbsp;Unreachable  
From&nbsp;192.168.120.204&nbsp;icmp\_seq=2&nbsp;Destination&nbsp;Host&nbsp;Unreachable  
From&nbsp;192.168.120.204&nbsp;icmp\_seq=3&nbsp;Destination&nbsp;Host&nbsp;Unreachable  
From&nbsp;192.168.120.204&nbsp;icmp\_seq=4&nbsp;Destination&nbsp;Host&nbsp;Unreachable  
From&nbsp;192.168.120.204&nbsp;icmp\_seq=5&nbsp;Destination&nbsp;Host&nbsp;Unreachable  
From&nbsp;192.168.120.204&nbsp;icmp\_seq=6&nbsp;Destination&nbsp;Host&nbsp;Unreachable  
---&nbsp;192.168.120.202&nbsp;ping&nbsp;statistics&nbsp;---  
8&nbsp;packets&nbsp;transmitted，&nbsp;0&nbsp;received，&nbsp;+6&nbsp;errors，&nbsp;100%&nbsp;packet&nbsp;loss，&nbsp;time&nbsp;7005ms  
，&nbsp;pipe&nbsp;4  

**实例3：ping网关**  

#&nbsp;route  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;Metric&nbsp;Ref&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.240&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
#&nbsp;ping&nbsp;-b&nbsp;192.168.120.1  
PING&nbsp;192.168.120.1&nbsp;(192.168.120.1)&nbsp;56(84)&nbsp;bytes&nbsp;of&nbsp;data.  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.1:&nbsp;icmp\_seq=1&nbsp;ttl=255&nbsp;time=2.02&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.1:&nbsp;icmp\_seq=2&nbsp;ttl=255&nbsp;time=1.83&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.1:&nbsp;icmp\_seq=3&nbsp;ttl=255&nbsp;time=1.68&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.1:&nbsp;icmp\_seq=4&nbsp;ttl=255&nbsp;time=1.98&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.1:&nbsp;icmp\_seq=5&nbsp;ttl=255&nbsp;time=1.88&nbsp;ms  

---&nbsp;192.168.120.1&nbsp;ping&nbsp;statistics&nbsp;---  
5&nbsp;packets&nbsp;transmitted，&nbsp;5&nbsp;received，&nbsp;0%&nbsp;packet&nbsp;loss，&nbsp;time&nbsp;4000ms  
rtt&nbsp;min/avg/max/mdev&nbsp;=&nbsp;1.682/1.880/2.020/0.129&nbsp;ms  

**实例4：ping指定次数**  

#&nbsp;ping&nbsp;-c&nbsp;10&nbsp;192.168.120.206  
PING&nbsp;192.168.120.206&nbsp;(192.168.120.206)&nbsp;56(84)&nbsp;bytes&nbsp;of&nbsp;data.  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=1&nbsp;ttl=64&nbsp;time=1.25&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=2&nbsp;ttl=64&nbsp;time=0.260&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=3&nbsp;ttl=64&nbsp;time=0.242&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=4&nbsp;ttl=64&nbsp;time=0.271&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=5&nbsp;ttl=64&nbsp;time=0.274&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=6&nbsp;ttl=64&nbsp;time=0.295&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=7&nbsp;ttl=64&nbsp;time=0.269&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=8&nbsp;ttl=64&nbsp;time=0.270&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=9&nbsp;ttl=64&nbsp;time=0.253&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=10&nbsp;ttl=64&nbsp;time=0.289&nbsp;ms  
---&nbsp;192.168.120.206&nbsp;ping&nbsp;statistics&nbsp;---  
10&nbsp;packets&nbsp;transmitted，&nbsp;10&nbsp;received，&nbsp;0%&nbsp;packet&nbsp;loss，&nbsp;time&nbsp;9000ms  
rtt&nbsp;min/avg/max/mdev&nbsp;=&nbsp;0.242/0.367/1.251/0.295&nbsp;ms  
#  

**实例5：时间间隔和次数限制的ping**  

#&nbsp;ping&nbsp;-c&nbsp;10&nbsp;-i&nbsp;0.5&nbsp;192.168.120.206  
PING&nbsp;192.168.120.206&nbsp;(192.168.120.206)&nbsp;56(84)&nbsp;bytes&nbsp;of&nbsp;data.  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=1&nbsp;ttl=64&nbsp;time=1.24&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=2&nbsp;ttl=64&nbsp;time=0.235&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=3&nbsp;ttl=64&nbsp;time=0.244&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=4&nbsp;ttl=64&nbsp;time=0.300&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=5&nbsp;ttl=64&nbsp;time=0.255&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=6&nbsp;ttl=64&nbsp;time=0.264&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=7&nbsp;ttl=64&nbsp;time=0.263&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=8&nbsp;ttl=64&nbsp;time=0.331&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=9&nbsp;ttl=64&nbsp;time=0.247&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=10&nbsp;ttl=64&nbsp;time=0.244&nbsp;ms  

---&nbsp;192.168.120.206&nbsp;ping&nbsp;statistics&nbsp;---  
10&nbsp;packets&nbsp;transmitted，&nbsp;10&nbsp;received，&nbsp;0%&nbsp;packet&nbsp;loss，&nbsp;time&nbsp;4499ms  
rtt&nbsp;min/avg/max/mdev&nbsp;=&nbsp;0.235/0.362/1.241/0.294&nbsp;ms  
#&nbsp;ping&nbsp;-c&nbsp;10&nbsp;-i&nbsp;0.01&nbsp;192.168.120.206  
PING&nbsp;192.168.120.206&nbsp;(192.168.120.206)&nbsp;56(84)&nbsp;bytes&nbsp;of&nbsp;data.  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=1&nbsp;ttl=64&nbsp;time=0.244&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=2&nbsp;ttl=64&nbsp;time=0.195&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=3&nbsp;ttl=64&nbsp;time=0.219&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=4&nbsp;ttl=64&nbsp;time=0.204&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=5&nbsp;ttl=64&nbsp;time=3.56&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=6&nbsp;ttl=64&nbsp;time=1.93&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=7&nbsp;ttl=64&nbsp;time=0.193&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=8&nbsp;ttl=64&nbsp;time=0.193&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=9&nbsp;ttl=64&nbsp;time=0.202&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=10&nbsp;ttl=64&nbsp;time=0.211&nbsp;ms  

---&nbsp;192.168.120.206&nbsp;ping&nbsp;statistics&nbsp;---  
10&nbsp;packets&nbsp;transmitted，&nbsp;10&nbsp;received，&nbsp;0%&nbsp;packet&nbsp;loss，&nbsp;time&nbsp;90ms  
rtt&nbsp;min/avg/max/mdev&nbsp;=&nbsp;0.193/0.716/3.564/1.080&nbsp;ms  
#  

**实例6：通过域名ping公网上的站点**  

peida-VirtualBox&nbsp;\~&nbsp;#&nbsp;ping&nbsp;-c&nbsp;5&nbsp;www.58.com  
PING&nbsp;www.58.com&nbsp;(211.151.111.30)&nbsp;56(84)&nbsp;bytes&nbsp;of&nbsp;data.  
64&nbsp;bytes&nbsp;from&nbsp;211.151.111.30:&nbsp;icmp\_req=1&nbsp;ttl=49&nbsp;time=14.7&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;211.151.111.30:&nbsp;icmp\_req=2&nbsp;ttl=49&nbsp;time=16.4&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;211.151.111.30:&nbsp;icmp\_req=3&nbsp;ttl=49&nbsp;time=15.2&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;211.151.111.30:&nbsp;icmp\_req=4&nbsp;ttl=49&nbsp;time=14.6&nbsp;ms  
64&nbsp;bytes&nbsp;from&nbsp;211.151.111.30:&nbsp;icmp\_req=5&nbsp;ttl=49&nbsp;time=19.9&nbsp;ms  
---&nbsp;www.58.com&nbsp;ping&nbsp;statistics&nbsp;---  
5&nbsp;packets&nbsp;transmitted，&nbsp;5&nbsp;received，&nbsp;0%&nbsp;packet&nbsp;loss，&nbsp;time&nbsp;20101ms  
rtt&nbsp;min/avg/max/mdev&nbsp;=&nbsp;14.618/16.192/19.917/1.965&nbsp;ms  
peida-VirtualBox&nbsp;\~&nbsp;#  

**实例7：多参数使用**  

#&nbsp;ping&nbsp;-i&nbsp;3&nbsp;-s&nbsp;1024&nbsp;-t&nbsp;255&nbsp;192.168.120.206  
PING&nbsp;192.168.120.206&nbsp;(192.168.120.206)&nbsp;1024(1052)&nbsp;bytes&nbsp;of&nbsp;data.  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=1&nbsp;ttl=64&nbsp;time=1.99&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=2&nbsp;ttl=64&nbsp;time=0.694&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=3&nbsp;ttl=64&nbsp;time=0.300&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=4&nbsp;ttl=64&nbsp;time=0.481&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=5&nbsp;ttl=64&nbsp;time=0.415&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=6&nbsp;ttl=64&nbsp;time=0.600&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=7&nbsp;ttl=64&nbsp;time=0.411&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=8&nbsp;ttl=64&nbsp;time=0.281&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=9&nbsp;ttl=64&nbsp;time=0.318&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=10&nbsp;ttl=64&nbsp;time=0.362&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=11&nbsp;ttl=64&nbsp;time=0.408&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=12&nbsp;ttl=64&nbsp;time=0.445&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=13&nbsp;ttl=64&nbsp;time=0.397&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=14&nbsp;ttl=64&nbsp;time=0.406&nbsp;ms  
1032&nbsp;bytes&nbsp;from&nbsp;192.168.120.206:&nbsp;icmp\_seq=15&nbsp;ttl=64&nbsp;time=0.458&nbsp;ms  
---&nbsp;192.168.120.206&nbsp;ping&nbsp;statistics&nbsp;---  
15&nbsp;packets&nbsp;transmitted，&nbsp;15&nbsp;received，&nbsp;0%&nbsp;packet&nbsp;loss，&nbsp;time&nbsp;41999ms  
rtt&nbsp;min/avg/max/mdev&nbsp;=&nbsp;0.281/0.531/1.993/0.404&nbsp;ms  
#  

**说明：**-i&nbsp;3&nbsp;发送周期为&nbsp;3秒&nbsp;-s&nbsp;设置发送包的大小为1024&nbsp;-t&nbsp;设置TTL值为&nbsp;255  

### nslookup  

**nslookup [IP地址/域名]**  

nslookup命令的功能是查询一台机器的IP地址和其对应的域名。使用权限所有用户。它通常需要一台域名服务器来提供域名服务。如果用户已经设置好域名服务器，就可以用这个命令查看不同主机的IP地址对应的域名。  

(1)在本地计算机上使用nslookup命令  

\$ nslookup  
Default Server: name.cao.com.cn  
Address: 192.168.1.9  
&gt;  

在符号“&gt;”后面输入要查询的IP地址域名，并回车即可.如果要退出该命令，输入“exit”，并回车即可.  

(2)使用nslookup命令测试named  
输入下面命令：  
nslookup  

然后就进入交换式nslookup环境.如果named正常启动，则nslookup会显示当前DNS服务器的地址和域名，否则表示named没能正常启动.  

下面简单介绍一些基本的DNS诊断.  
◆ 检查正向DNS解析，在nslookup提示符下输入带域名的主机名，如hp712.my.com，nslookup应能显示该主机名对应的IP地址.如果只输入hp712，nslookup会根据/etc/resolv.conf的定义，自动添加my.com域名，并回答对应的IP地址.  
◆检查反向DNS解析，在nslookup提示符下输入某个IP地址，如192.22.33.20，nslookup应能回答该IP地址所对应的主机名.  
◆检查MX邮件地址记录在nslookup提示符下输入：  
set q=mx  

然后输入某个域名，输入my.com和mail.my.com，nslookup应能够回答对应的邮件服务器地址，即support.my.com和support2.my.com.  

动手练习  

1.危险的网络命令  
互联网的发展使安全成为一个不能忽视的问题，finger、ftp、rcp和telnet在本质上都是不安全的，因为它们在网络上用明文传送口令和数据，嗅探器可以非常容易地截获这些口令和数据.而且，这些服务程序的安全验证方式也是有弱点的，很容易受到“中间服务器”方式的攻击.这里笔者把一些不安全的命令根据危险等级列出，见表3所示.  

现在ftp、telnet可以被SSH命令代替绑定在端口22上，其连接采用协商方式，使用RSA加密.身份鉴别完成之后，后面的所有流量都使用IDEA 进行加密.SSH(Secure　shell)程序可以通过网络登录到远程主机，并执行命令.rcp、rlogin等远程调用命令也逐渐被VNC软件代替.  

2.在一张网卡上绑定多个IP地址  
在Linux下，可以使用ifconfig方便地绑定多个IP地址到一张网卡.例如，eth0接口的原有IP地址为192.168.0 .254，可以执行下面命令：  

ifconfig eth0:0 192.168.0.253 netmask 255.255.255.0  
ifconfig eth0:1 192.168.0.252 netmask 255.255.255.0  
......  

3.修改网卡MAC地址  
首先必须关闭网卡设备，命令如下：  
/sbin/ifconfig eth0 down  

修改MAC地址，命令如下：  
/sbin/ifconfig eth0 hw ether 00:AA:BB:CC:DD:EE  

重新启用网卡：  
/sbin/ifconfig eht0 up  

这样网卡的MAC地址就更改完成了.每张网卡的MAC地址是惟一，但不是不能修改的，只要保证在网络中的MAC地址的惟一性就可以了.  

4.初步部署IPv6  
IPv4 技术在网络发展中起到了巨大的作用，不过随着时间的流逝它无论在网络地址的提供、服务质量、安全性等方面都越来越力不从心，IPv6呼之欲出.Linux 是所有操作系统中最先支持IPv6的，一般Linux基于2.4内核的Linux发行版本都可以直接使用IPv6，不过主要发行版本没有加载IPv6模块，可以使用命令手工加载，需要超级用户的权限.  

(1)加载IPv6模块  
使用命令检测，其中inet6 addr: fe80::5054:abff:fe34:5b09/64，就是eth0网卡的IPv6地址.  

\# modprobe IPv6  
＃ifconfig  
eth0 Link encap:Ethernet HWaddr 52:54:AB:34:5B:09  
inet addr:192.168.1.2 Bcast:192.168.1.255 Mask:255.255.255.0  
inet6 addr: fe80::5054:abff:fe34:5b09/64 Scope:Link  
UP BROADCAST RUNNING MULTICAST MTU:1500 Metric:1  
RX packets:0 errors:0 dropped:0 overruns:0 frame:0  
TX packets:21 errors:0 dropped:0 overruns:0 carrier:0  
collisions:0 txqueuelen:100  
RX bytes:0 (0.0 b) TX bytes:1360 (1.3 Kb)  
Interrupt:5 Base address:0xec00  

(2)使用ping命令检测网卡的IPv6地址是否有效  
#ping6 -I eth0 -c 2 fe80::200:e8ff:fea0:2586  

和IPv4不一样，使用ping6命令时必须指定一个网卡界面，否则系统不知道将数据包发送到哪个网络设备.I表示Interface、eth0是第一个网卡，－c表示回路，2表示ping6操作两次.结果见图1所示.  

图1 IPv6网络下的ping6命令  

(3)使用ip命令在IPv6下为eth0增加一个IP地址  
#ip -6 addr add 3ffe:ffff:0:f101::1/64 dev eth0  

使用ifconfig命令，查看网卡是否出现第二个IPv6地址.  

Linux网络的主要优点是能够实现资源和信息的共享，并且用户可以远程访问信息.Linux提供了一组强有力的网络命令来为用户服务，这些工具能够帮助用户进行网络设定、检查网络状况、登录到远程计算机上、传输文件和执行远程命令等.  

上面介绍了Linux中比较重要的网络命令，其实Linux还有许多命令需要学习.Linux网络操作命令的一个特点就是命令参数选项很多，并不要求全部记住，关键在于理解命令的主要用途和学会使用帮助信息.  

### [traceroute,追踪网络数据包的路由途径](http://www.cnblogs.com/peida/archive/2013/03/07/2947326.html)  

**traceroute[参数][主机]**  

**traceroute&nbsp;[-dFlnrvx][-f&lt;存活数值&gt;][-g&lt;网关&gt;…][-i&lt;网络界面&gt;][-m&lt;存活数值&gt;][-p&lt;通信端口&gt;][-s&lt;来源地址&gt;][-t&lt;服务类型&gt;][-w&lt;超时秒数&gt;][主机名称或IP地址][数据包大小]**  

选项和参数：  

-d&nbsp;使用Socket层级的排错功能。  

-f&nbsp;设置第一个检测数据包的存活数值TTL的大小。  

-F&nbsp;设置勿离断位。  

-g&nbsp;设置来源路由网关，最多可设置8个。  

-i&nbsp;使用指定的网络界面送出数据包。  

-I&nbsp;使用ICMP回应取代UDP资料信息。  

-m&nbsp;设置检测数据包的最大存活数值TTL的大小。  

-n&nbsp;直接使用IP地址而非主机名称。  

-p&nbsp;设置UDP传输协议的通信端口。  

-r&nbsp;忽略普通的Routing&nbsp;Table，直接将数据包送到远端主机上。  

-s&nbsp;设置本地主机送出数据包的IP地址。  

-t&nbsp;设置检测数据包的TOS数值。  

-v&nbsp;详细显示指令的执行过程。  

-w&nbsp;设置等待远端主机回报的时间。  

-x&nbsp;开启或关闭数据包的正确性检验。  

traceroute指令让你追踪网络数据包的路由途径，预设数据包大小是40Bytes，用户可另行设置。  

通过traceroute我们可以知道信息从你的计算机到互联网另一端的主机是走的什么路径。当然每次数据包由某一同样的出发点(source)到达某一同样的目的地(destination)走的路径可能会不一样，但基本上来说大部分时候所走的路由是相同的。linux系统中，我们称之为traceroute，在MS&nbsp;Windows中为tracert。&nbsp;traceroute通过发送小的数据包到目的设备直到其返回，来测量其需要多长时间。一条路径上的每个设备traceroute要测3次。输出结果中包括每次测试的时间(ms)和设备的名称(如有的话)及其IP地址。  

在大多数情况下，我们会在linux主机系统下，直接执行命令行：traceroute&nbsp;hostname  

而在Windows系统下是执行tracert的命令：tracert&nbsp;hostname  

**实例1：** traceroute&nbsp;用法简单、最常用的用法  

#&nbsp;traceroute&nbsp;www.baidu.com  
traceroute&nbsp;to&nbsp;www.baidu.com&nbsp;(61.135.169.125)，&nbsp;30&nbsp;hops&nbsp;max，&nbsp;40&nbsp;byte&nbsp;packets  
&nbsp;1&nbsp;&nbsp;192.168.74.2&nbsp;(192.168.74.2)&nbsp;&nbsp;2.606&nbsp;ms&nbsp;&nbsp;2.771&nbsp;ms&nbsp;&nbsp;2.950&nbsp;ms  
&nbsp;2&nbsp;&nbsp;211.151.56.57&nbsp;(211.151.56.57)&nbsp;&nbsp;0.596&nbsp;ms&nbsp;&nbsp;0.598&nbsp;ms&nbsp;&nbsp;0.591&nbsp;ms  
&nbsp;3&nbsp;&nbsp;211.151.227.206&nbsp;(211.151.227.206)&nbsp;&nbsp;0.546&nbsp;ms&nbsp;&nbsp;0.544&nbsp;ms&nbsp;&nbsp;0.538&nbsp;ms  
&nbsp;4&nbsp;&nbsp;210.77.139.145&nbsp;(210.77.139.145)&nbsp;&nbsp;0.710&nbsp;ms&nbsp;&nbsp;0.748&nbsp;ms&nbsp;&nbsp;0.801&nbsp;ms  
&nbsp;5&nbsp;&nbsp;202.106.42.101&nbsp;(202.106.42.101)&nbsp;&nbsp;6.759&nbsp;ms&nbsp;&nbsp;6.945&nbsp;ms&nbsp;&nbsp;7.107&nbsp;ms  
&nbsp;6&nbsp;&nbsp;61.148.154.97&nbsp;(61.148.154.97)&nbsp;&nbsp;718.908&nbsp;ms&nbsp;\*&nbsp;bt-228-025.bta.net.cn&nbsp;(202.106.228.25)&nbsp;&nbsp;5.177&nbsp;ms  
&nbsp;7&nbsp;&nbsp;124.65.58.213&nbsp;(124.65.58.213)&nbsp;&nbsp;4.343&nbsp;ms&nbsp;&nbsp;4.336&nbsp;ms&nbsp;&nbsp;4.367&nbsp;ms  
&nbsp;8&nbsp;&nbsp;202.106.35.190&nbsp;(202.106.35.190)&nbsp;&nbsp;1.795&nbsp;ms&nbsp;61.148.156.138&nbsp;(61.148.156.138)&nbsp;&nbsp;1.899&nbsp;ms&nbsp;&nbsp;1.951&nbsp;ms  
&nbsp;9&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  
30&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  

**说明：**  

记录按序列号从1开始，每个纪录就是一跳&nbsp;，每跳表示一个网关，我们看到每行有三个时间，单位是&nbsp;ms，其实就是-q的默认参数。探测数据包向每个网关发送三个数据包后，网关响应后返回的时间；如果您用&nbsp;traceroute&nbsp;-q&nbsp;4&nbsp;www。58。com&nbsp;，表示向每个网关发送4个数据包。  

有时我们traceroute&nbsp;一台主机时，会看到有一些行是以星号表示的。出现这样的情况，可能是防火墙封掉了ICMP的返回信息，所以我们得不到什么相关的数据包返回数据。  

有时我们在某一网关处延时比较长，有可能是某台网关比较阻塞，也可能是物理设备本身的原因。当然如果某台DNS出现问题时，不能解析主机名、域名时，也会&nbsp;有延时长的现象；您可以加-n&nbsp;参数来避免DNS解析，以IP格式输出数据。  

如果在局域网中的不同网段之间，我们可以通过traceroute&nbsp;来排查问题所在，是主机的问题还是网关的问题。如果我们通过远程来访问某台服务器遇到问题时，我们用到traceroute&nbsp;追踪数据包所经过的网关，提交IDC服务商，也有助于解决问题；但目前看来在国内解决这样的问题是比较困难的，就是我们发现问题所在，IDC服务商也不可能帮助我们解决。  

**实例2：跳数设置**  

#&nbsp;traceroute&nbsp;-m&nbsp;10&nbsp;www.baidu.com  
traceroute&nbsp;to&nbsp;www.baidu.com&nbsp;(61.135.169.105)，&nbsp;10&nbsp;hops&nbsp;max，&nbsp;40&nbsp;byte&nbsp;packets  
&nbsp;1&nbsp;&nbsp;192.168.74.2&nbsp;(192.168.74.2)&nbsp;&nbsp;1.534&nbsp;ms&nbsp;&nbsp;1.775&nbsp;ms&nbsp;&nbsp;1.961&nbsp;ms  
&nbsp;2&nbsp;&nbsp;211.151.56.1&nbsp;(211.151.56.1)&nbsp;&nbsp;0.508&nbsp;ms&nbsp;&nbsp;0.514&nbsp;ms&nbsp;&nbsp;0.507&nbsp;ms  
&nbsp;3&nbsp;&nbsp;211.151.227.206&nbsp;(211.151.227.206)&nbsp;&nbsp;0.571&nbsp;ms&nbsp;&nbsp;0.558&nbsp;ms&nbsp;&nbsp;0.550&nbsp;ms  
&nbsp;4&nbsp;&nbsp;210.77.139.145&nbsp;(210.77.139.145)&nbsp;&nbsp;0.708&nbsp;ms&nbsp;&nbsp;0.729&nbsp;ms&nbsp;&nbsp;0.785&nbsp;ms  
&nbsp;5&nbsp;&nbsp;202.106.42.101&nbsp;(202.106.42.101)&nbsp;&nbsp;7.978&nbsp;ms&nbsp;&nbsp;8.155&nbsp;ms&nbsp;&nbsp;8.311&nbsp;ms  
&nbsp;6&nbsp;&nbsp;bt-228-037.bta.net.cn&nbsp;(202.106.228.37)&nbsp;&nbsp;772.460&nbsp;ms&nbsp;bt-228-025.bta.net.cn&nbsp;(202.106.228.25)&nbsp;&nbsp;2.152&nbsp;ms&nbsp;61.148.154.97&nbsp;(61.148.154.97)&nbsp;&nbsp;772.107&nbsp;ms  
&nbsp;7&nbsp;&nbsp;124.65.58.221&nbsp;(124.65.58.221)&nbsp;&nbsp;4.875&nbsp;ms&nbsp;61.148.146.29&nbsp;(61.148.146.29)&nbsp;&nbsp;2.124&nbsp;ms&nbsp;124.65.58.221&nbsp;(124.65.58.221)&nbsp;&nbsp;4.854&nbsp;ms  
&nbsp;8&nbsp;&nbsp;123.126.6.198&nbsp;(123.126.6.198)&nbsp;&nbsp;2.944&nbsp;ms&nbsp;61.148.156.6&nbsp;(61.148.156.6)&nbsp;&nbsp;3.505&nbsp;ms&nbsp;123.126.6.198&nbsp;(123.126.6.198)&nbsp;&nbsp;2.885&nbsp;ms  
&nbsp;9&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  
10&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  
#  

**实例3：显示IP地址，不查主机名**  

#&nbsp;traceroute&nbsp;-n&nbsp;www.baidu.com  
traceroute&nbsp;to&nbsp;www.baidu.com&nbsp;(61.135.169.125)，&nbsp;30&nbsp;hops&nbsp;max，&nbsp;40&nbsp;byte&nbsp;packets  
&nbsp;1&nbsp;&nbsp;211.151.74.2&nbsp;&nbsp;5.430&nbsp;ms&nbsp;&nbsp;5.636&nbsp;ms&nbsp;&nbsp;5.802&nbsp;ms  
&nbsp;2&nbsp;&nbsp;211.151.56.57&nbsp;&nbsp;0.627&nbsp;ms&nbsp;&nbsp;0.625&nbsp;ms&nbsp;&nbsp;0.617&nbsp;ms  
&nbsp;3&nbsp;&nbsp;211.151.227.206&nbsp;&nbsp;0.575&nbsp;ms&nbsp;&nbsp;0.584&nbsp;ms&nbsp;&nbsp;0.576&nbsp;ms  
&nbsp;4&nbsp;&nbsp;210.77.139.145&nbsp;&nbsp;0.703&nbsp;ms&nbsp;&nbsp;0.754&nbsp;ms&nbsp;&nbsp;0.806&nbsp;ms  
&nbsp;5&nbsp;&nbsp;202.106.42.101&nbsp;&nbsp;23.683&nbsp;ms&nbsp;&nbsp;23.869&nbsp;ms&nbsp;&nbsp;23.998&nbsp;ms  
&nbsp;6&nbsp;&nbsp;202.106.228.37&nbsp;&nbsp;247.101&nbsp;ms&nbsp;\*&nbsp;\*  
&nbsp;7&nbsp;&nbsp;61.148.146.29&nbsp;&nbsp;5.256&nbsp;ms&nbsp;124.65.58.213&nbsp;&nbsp;4.386&nbsp;ms&nbsp;&nbsp;4.373&nbsp;ms  
&nbsp;8&nbsp;&nbsp;202.106.35.190&nbsp;&nbsp;1.610&nbsp;ms&nbsp;61.148.156.138&nbsp;&nbsp;1.786&nbsp;ms&nbsp;61.148.3.34&nbsp;&nbsp;2.089&nbsp;ms  
&nbsp;9&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  
30&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  
#&nbsp;traceroute&nbsp;www.baidu.com  
traceroute&nbsp;to&nbsp;www.baidu.com&nbsp;(61.135.169.125)，&nbsp;30&nbsp;hops&nbsp;max，&nbsp;40&nbsp;byte&nbsp;packets  
&nbsp;1&nbsp;&nbsp;211.151.74.2&nbsp;(211.151.74.2)&nbsp;&nbsp;4.671&nbsp;ms&nbsp;&nbsp;4.865&nbsp;ms&nbsp;&nbsp;5.055&nbsp;ms  
&nbsp;2&nbsp;&nbsp;211.151.56.57&nbsp;(211.151.56.57)&nbsp;&nbsp;0.619&nbsp;ms&nbsp;&nbsp;0.618&nbsp;ms&nbsp;&nbsp;0.612&nbsp;ms  
&nbsp;3&nbsp;&nbsp;211.151.227.206&nbsp;(211.151.227.206)&nbsp;&nbsp;0.620&nbsp;ms&nbsp;&nbsp;0.642&nbsp;ms&nbsp;&nbsp;0.636&nbsp;ms  
&nbsp;4&nbsp;&nbsp;210.77.139.145&nbsp;(210.77.139.145)&nbsp;&nbsp;0.720&nbsp;ms&nbsp;&nbsp;0.772&nbsp;ms&nbsp;&nbsp;0.816&nbsp;ms  
&nbsp;5&nbsp;&nbsp;202.106.42.101&nbsp;(202.106.42.101)&nbsp;&nbsp;7.667&nbsp;ms&nbsp;&nbsp;7.910&nbsp;ms&nbsp;&nbsp;8.012&nbsp;ms  
&nbsp;6&nbsp;&nbsp;bt-228-025.bta.net.cn&nbsp;(202.106.228.25)&nbsp;&nbsp;2.965&nbsp;ms&nbsp;&nbsp;2.440&nbsp;ms&nbsp;61.148.154.97&nbsp;(61.148.154.97)&nbsp;&nbsp;431.337&nbsp;ms  
&nbsp;7&nbsp;&nbsp;124.65.58.213&nbsp;(124.65.58.213)&nbsp;&nbsp;5.134&nbsp;ms&nbsp;&nbsp;5.124&nbsp;ms&nbsp;&nbsp;5.044&nbsp;ms  
&nbsp;8&nbsp;&nbsp;202.106.35.190&nbsp;(202.106.35.190)&nbsp;&nbsp;1.917&nbsp;ms&nbsp;&nbsp;2.052&nbsp;ms&nbsp;&nbsp;2.059&nbsp;ms  
&nbsp;9&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  
30&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  

**实例4：探测包使用的基本UDP端口设置6888**  

#&nbsp;traceroute&nbsp;-p&nbsp;6888&nbsp;www.baidu.com  
traceroute&nbsp;to&nbsp;www.baidu.com&nbsp;(220.181.111.147)，&nbsp;30&nbsp;hops&nbsp;max，&nbsp;40&nbsp;byte&nbsp;packets  
&nbsp;1&nbsp;&nbsp;211.151.74.2&nbsp;(211.151.74.2)&nbsp;&nbsp;4.927&nbsp;ms&nbsp;&nbsp;5.121&nbsp;ms&nbsp;&nbsp;5.298&nbsp;ms  
&nbsp;2&nbsp;&nbsp;211.151.56.1&nbsp;(211.151.56.1)&nbsp;&nbsp;0.500&nbsp;ms&nbsp;&nbsp;0.499&nbsp;ms&nbsp;&nbsp;0.509&nbsp;ms  
&nbsp;3&nbsp;&nbsp;211.151.224.90&nbsp;(211.151.224.90)&nbsp;&nbsp;0.637&nbsp;ms&nbsp;&nbsp;0.631&nbsp;ms&nbsp;&nbsp;0.641&nbsp;ms  
&nbsp;4&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  
&nbsp;5&nbsp;&nbsp;220.181.70.98&nbsp;(220.181.70.98)&nbsp;&nbsp;5.050&nbsp;ms&nbsp;&nbsp;5.313&nbsp;ms&nbsp;&nbsp;5.596&nbsp;ms  
&nbsp;6&nbsp;&nbsp;220.181.17.94&nbsp;(220.181.17.94)&nbsp;&nbsp;1.665&nbsp;ms&nbsp;!X&nbsp;\*&nbsp;\*  

**实例5：把探测包的个数设置为值4**  

#&nbsp;traceroute&nbsp;-q&nbsp;4&nbsp;www.baidu.com  
traceroute&nbsp;to&nbsp;www.baidu.com&nbsp;(61.135.169.125)，&nbsp;30&nbsp;hops&nbsp;max，&nbsp;40&nbsp;byte&nbsp;packets  
&nbsp;1&nbsp;&nbsp;211.151.74.2&nbsp;(211.151.74.2)&nbsp;&nbsp;40.633&nbsp;ms&nbsp;&nbsp;40.819&nbsp;ms&nbsp;&nbsp;41.004&nbsp;ms&nbsp;&nbsp;41.188&nbsp;ms  
&nbsp;2&nbsp;&nbsp;211.151.56.57&nbsp;(211.151.56.57)&nbsp;&nbsp;0.637&nbsp;ms&nbsp;&nbsp;0.633&nbsp;ms&nbsp;&nbsp;0.627&nbsp;ms&nbsp;&nbsp;0.619&nbsp;ms  
&nbsp;3&nbsp;&nbsp;211.151.227.206&nbsp;(211.151.227.206)&nbsp;&nbsp;0.505&nbsp;ms&nbsp;&nbsp;0.580&nbsp;ms&nbsp;&nbsp;0.571&nbsp;ms&nbsp;&nbsp;0.569&nbsp;ms  
&nbsp;4&nbsp;&nbsp;210.77.139.145&nbsp;(210.77.139.145)&nbsp;&nbsp;0.753&nbsp;ms&nbsp;&nbsp;0.800&nbsp;ms&nbsp;&nbsp;0.853&nbsp;ms&nbsp;&nbsp;0.904&nbsp;ms  
&nbsp;5&nbsp;&nbsp;202.106.42.101&nbsp;(202.106.42.101)&nbsp;&nbsp;7.449&nbsp;ms&nbsp;&nbsp;7.543&nbsp;ms&nbsp;&nbsp;7.738&nbsp;ms&nbsp;&nbsp;7.893&nbsp;ms  
&nbsp;6&nbsp;&nbsp;61.148.154.97&nbsp;(61.148.154.97)&nbsp;&nbsp;316.817&nbsp;ms&nbsp;bt-228-025.bta.net.cn&nbsp;(202.106.228.25)&nbsp;&nbsp;3.695&nbsp;ms&nbsp;&nbsp;3.672&nbsp;ms&nbsp;\*  
&nbsp;7&nbsp;&nbsp;124.65.58.213&nbsp;(124.65.58.213)&nbsp;&nbsp;3.056&nbsp;ms&nbsp;&nbsp;2.993&nbsp;ms&nbsp;&nbsp;2.960&nbsp;ms&nbsp;61.148.146.29&nbsp;(61.148.146.29)&nbsp;&nbsp;2.837&nbsp;ms  
&nbsp;8&nbsp;&nbsp;61.148.3.34&nbsp;(61.148.3.34)&nbsp;&nbsp;2.179&nbsp;ms&nbsp;&nbsp;2.295&nbsp;ms&nbsp;&nbsp;2.442&nbsp;ms&nbsp;202.106.35.190&nbsp;(202.106.35.190)&nbsp;&nbsp;7.136&nbsp;ms  
&nbsp;9&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;\*  
30&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;\*  

**实例6：绕过正常的路由表，直接发送到网络相连的主机**  

#&nbsp;traceroute&nbsp;-r&nbsp;www.baidu.com  
traceroute&nbsp;to&nbsp;www.baidu.com&nbsp;(61.135.169.125)，&nbsp;30&nbsp;hops&nbsp;max，&nbsp;40&nbsp;byte&nbsp;packets  
connect:&nbsp;网络不可达  
#  

**实例7：** 把对外发探测包的等待响应时间设置为3秒  

#&nbsp;traceroute&nbsp;-w&nbsp;3&nbsp;www.baidu.com  
traceroute&nbsp;to&nbsp;www.baidu.com&nbsp;(61.135.169.105)，&nbsp;30&nbsp;hops&nbsp;max，&nbsp;40&nbsp;byte&nbsp;packets  
&nbsp;1&nbsp;&nbsp;211.151.74.2&nbsp;(211.151.74.2)&nbsp;&nbsp;2.306&nbsp;ms&nbsp;&nbsp;2.469&nbsp;ms&nbsp;&nbsp;2.650&nbsp;ms  
&nbsp;2&nbsp;&nbsp;211.151.56.1&nbsp;(211.151.56.1)&nbsp;&nbsp;0.621&nbsp;ms&nbsp;&nbsp;0.613&nbsp;ms&nbsp;&nbsp;0.603&nbsp;ms  
&nbsp;3&nbsp;&nbsp;211.151.227.206&nbsp;(211.151.227.206)&nbsp;&nbsp;0.557&nbsp;ms&nbsp;&nbsp;0.560&nbsp;ms&nbsp;&nbsp;0.552&nbsp;ms  
&nbsp;4&nbsp;&nbsp;210.77.139.145&nbsp;(210.77.139.145)&nbsp;&nbsp;0.708&nbsp;ms&nbsp;&nbsp;0.761&nbsp;ms&nbsp;&nbsp;0.817&nbsp;ms  
&nbsp;5&nbsp;&nbsp;202.106.42.101&nbsp;(202.106.42.101)&nbsp;&nbsp;7.520&nbsp;ms&nbsp;&nbsp;7.774&nbsp;ms&nbsp;&nbsp;7.902&nbsp;ms  
&nbsp;6&nbsp;&nbsp;bt-228-025.bta.net.cn&nbsp;(202.106.228.25)&nbsp;&nbsp;2.890&nbsp;ms&nbsp;&nbsp;2.369&nbsp;ms&nbsp;61.148.154.97&nbsp;(61.148.154.97)&nbsp;&nbsp;471.961&nbsp;ms  
&nbsp;7&nbsp;&nbsp;124.65.58.221&nbsp;(124.65.58.221)&nbsp;&nbsp;4.490&nbsp;ms&nbsp;&nbsp;4.483&nbsp;ms&nbsp;&nbsp;4.472&nbsp;ms  
&nbsp;8&nbsp;&nbsp;123.126.6.198&nbsp;(123.126.6.198)&nbsp;&nbsp;2.948&nbsp;ms&nbsp;61.148.156.6&nbsp;(61.148.156.6)&nbsp;&nbsp;7.688&nbsp;ms&nbsp;&nbsp;7.756&nbsp;ms  
&nbsp;9&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  
30&nbsp;&nbsp;\*&nbsp;\*&nbsp;\*  

**Traceroute的工作原理：**  

Traceroute最简单的基本用法是：traceroute&nbsp;hostname  

Traceroute程序的设计是利用ICMP及IP&nbsp;header的TTL(Time&nbsp;To&nbsp;Live)栏位(field)。首先，traceroute送出一个TTL是1的IP&nbsp;datagram(其实，每次送出的为3个40字节的包，包括源地址，目的地址和包发出的时间标签)到目的地，当路径上的第一个路由器(router)收到这个datagram时，它将TTL减1。此时，TTL变为0了，所以该路由器会将此datagram丢掉，并送回一个「ICMP&nbsp;time&nbsp;exceeded」消息(包括发IP包的源地址，IP包的所有内容及路由器的IP地址)，traceroute&nbsp;收到这个消息后，便知道这个路由器存在于这个路径上，接着traceroute&nbsp;再送出另一个TTL是2&nbsp;的datagram，发现第2&nbsp;个路由器。。。。。。&nbsp;traceroute&nbsp;每次将送出的datagram的TTL&nbsp;加1来发现另一个路由器，这个重复的动作一直持续到某个datagram&nbsp;抵达目的地。当datagram到达目的地后，该主机并不会送回ICMP&nbsp;time&nbsp;exceeded消息，因为它已是目的地了，那么traceroute如何得知目的地到达了呢？  

Traceroute在送出UDP&nbsp;datagrams到目的地时，它所选择送达的port&nbsp;number&nbsp;是一个一般应用程序都不会用的号码(30000&nbsp;以上)，所以当此UDP&nbsp;datagram&nbsp;到达目的地后该主机会送回一个「ICMP&nbsp;port&nbsp;unreachable」的消息，而当traceroute&nbsp;收到这个消息时，便知道目的地已经到达了。所以traceroute&nbsp;在Server端也是没有所谓的Daemon&nbsp;程序。  

Traceroute提取发&nbsp;ICMP&nbsp;TTL到期消息设备的IP地址并作域名解析。每次&nbsp;，Traceroute都打印出一系列数据，包括所经过的路由设备的域名及&nbsp;IP地址，三个包每次来回所花时间。  

### [netstat,查看路由表](http://www.cnblogs.com/peida/archive/2013/03/08/2949194.html)  

**netstat -rn**  

**netstat&nbsp;[-acCeFghilMnNoprstuvVwx][-A&lt;网络类型&gt;][--ip]**  

显示与IP、TCP、UDP和ICMP协议相关的统计数据，一般用于检验本机各端口的网络连接情况。  

选项和参数：  

-a或–all&nbsp;显示所有连线中的Socket。  

-A&lt;网络类型&gt;或–&lt;网络类型&gt;&nbsp;列出该网络类型连线中的相关地址。  

-c或–continuous&nbsp;持续列出网络状态。  

-C或–cache&nbsp;显示路由器配置的快取信息。  

-e或–extend&nbsp;显示网络其他相关信息。  

-F或–fib&nbsp;显示FIB。  

-g或–groups&nbsp;显示多重广播功能群组组员名单。  

-h或–help&nbsp;在线帮助。  

-i或–interfaces&nbsp;显示网络界面信息表单。  

-l或–listening&nbsp;显示监控中的服务器的Socket。  

-M或–masquerade&nbsp;显示伪装的网络连线。  

-n或–numeric&nbsp;直接使用IP地址，而不通过域名服务器。  

-N或–netlink或–symbolic&nbsp;显示网络硬件外围设备的符号连接名称。  

-o或–timers&nbsp;显示计时器。  

-p或–programs&nbsp;显示正在使用Socket的程序识别码和程序名称。  

-r或–route&nbsp;显示Routing&nbsp;Table。  

-s或–statistice&nbsp;显示网络工作信息统计表。  

-t或–tcp&nbsp;显示TCP传输协议的连线状况。  

-u或–udp&nbsp;显示UDP传输协议的连线状况。  

-v或–verbose&nbsp;显示指令执行过程。  

-V或–version&nbsp;显示版本信息。  

-w或–raw&nbsp;显示RAW传输协议的连线状况。  

-x或–unix&nbsp;此参数的效果和指定”-A&nbsp;unix”参数相同。  

–ip或–inet&nbsp;此参数的效果和指定”-A&nbsp;inet”参数相同。  

netstat是在内核中访问网络及相关信息的程序，它能提供TCP连接，TCP和UDP监听，进程内存管理的相关报告。  

如果你的计算机有时候接收到的数据报导致出错数据或故障，你不必感到奇怪，TCP/IP可以容许这些类型的错误，并能够自动重发数据报。但如果累计的出错情况数目占到所接收的IP数据报相当大的百分比，或者它的数目正迅速增加，那么你就应该使用netstat查一查为什么会出现这些情况了。  

**实例1：无参数使用**  

#&nbsp;netstat  
Active&nbsp;Internet&nbsp;connections&nbsp;(w/o&nbsp;servers)  
Proto&nbsp;Recv-Q&nbsp;Send-Q&nbsp;Local&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Foreign&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;268&nbsp;192.168.120.204:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68:62420&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;192.168.120.204:4371&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.58.119.119:domain&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;  
Active&nbsp;UNIX&nbsp;domain&nbsp;sockets&nbsp;(w/o&nbsp;servers)  
Proto&nbsp;RefCnt&nbsp;Flags&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I-Node&nbsp;Path  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1491&nbsp;&nbsp;&nbsp;@/org/kernel/udev/udevd  
unix&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7337&nbsp;&nbsp;&nbsp;/dev/log  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;708823&nbsp;  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7539&nbsp;&nbsp;&nbsp;  
unix&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONNECTED&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7287&nbsp;&nbsp;&nbsp;  
unix&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONNECTED&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7286  

**说明：**  

从整体上看，netstat的输出结果可以分为两个部分：  

一个是Active&nbsp;Internet&nbsp;connections，称为有源TCP连接，其中"Recv-Q"和"Send-Q"指的是接收队列和发送队列。这些数字一般都应该是0。如果不是则表示软件包正在队列中堆积。这种情况只能在非常少的情况见到。  

另一个是Active&nbsp;UNIX&nbsp;domain&nbsp;sockets，称为有源Unix域套接口(和网络套接字一样，但是只能用于本机通信，性能可以提高一倍)。  

Proto显示连接使用的协议，RefCnt表示连接到本套接口上的进程号，Types显示套接口的类型，State显示套接口当前的状态，Path表示连接到套接口的其它进程使用的路径名。  

**套接口类型：**  

-t&nbsp;：TCP  

-u&nbsp;：UDP  

-raw&nbsp;：RAW类型  

--unix&nbsp;：UNIX域类型  

--ax25&nbsp;：AX25类型  

--ipx&nbsp;：ipx类型  

--netrom&nbsp;：netrom类型  

**状态说明：**  

LISTEN：侦听来自远方的TCP端口的连接请求  

SYN-SENT：再发送连接请求后等待匹配的连接请求(如果有大量这样的状态包，检查是否中招了)  

SYN-RECEIVED：再收到和发送一个连接请求后等待对方对连接请求的确认(如有大量此状态，估计被flood攻击了)  

ESTABLISHED：代表一个打开的连接  

FIN-WAIT-1：等待远程TCP连接中断请求，或先前的连接中断请求的确认  

FIN-WAIT-2：从远程TCP等待连接中断请求  

CLOSE-WAIT：等待从本地用户发来的连接中断请求  

CLOSING：等待远程TCP对连接中断的确认  

LAST-ACK：等待原来的发向远程TCP的连接中断请求的确认(不是什么好东西，此项出现，检查是否被攻击)  

TIME-WAIT：等待足够的时间以确保远程TCP接收到连接中断请求的确认  

CLOSED：没有任何连接状态  

**实例2：列出所有端口**  

#&nbsp;netstat&nbsp;-a  
Active&nbsp;Internet&nbsp;connections&nbsp;(servers&nbsp;and&nbsp;established)  
Proto&nbsp;Recv-Q&nbsp;Send-Q&nbsp;Local&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Foreign&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;localhost:smux&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:svn&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;284&nbsp;192.168.120.204:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68:62420&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;localhost:syslog&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:snmp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
Active&nbsp;UNIX&nbsp;domain&nbsp;sockets&nbsp;(servers&nbsp;and&nbsp;established)  
Proto&nbsp;RefCnt&nbsp;Flags&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I-Node&nbsp;Path  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;ACC&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTENING&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;708833&nbsp;/tmp/ssh-yKnDB15725/agent.15725  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;ACC&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTENING&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7296&nbsp;&nbsp;&nbsp;/var/run/audispd\_events  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1491&nbsp;&nbsp;&nbsp;@/org/kernel/udev/udevd  
unix&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7337&nbsp;&nbsp;&nbsp;/dev/log  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;708823&nbsp;  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7539&nbsp;&nbsp;&nbsp;  
unix&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONNECTED&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7287&nbsp;&nbsp;&nbsp;  
unix&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONNECTED&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7286  

**说明：** 显示一个所有的有效连接信息列表，包括已建立的连接(ESTABLISHED)，也包括监听连接请(LISTENING)的那些连接。  

**实例3：显示当前UDP连接状况**  

[root@andy&nbsp;\~]#&nbsp;netstat&nbsp;-nu  
Active&nbsp;Internet&nbsp;connections&nbsp;(w/o&nbsp;servers)  
Proto&nbsp;Recv-Q&nbsp;Send-Q&nbsp;Local&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Foreign&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:53392&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:10000&nbsp;&nbsp;ESTABLISHED&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:56723&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:10000&nbsp;&nbsp;ESTABLISHED&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:56480&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:10000&nbsp;&nbsp;ESTABLISHED&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:58154&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:10000&nbsp;&nbsp;ESTABLISHED&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:44227&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:10000&nbsp;&nbsp;ESTABLISHED&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:36954&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:10000&nbsp;&nbsp;ESTABLISHED&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:53984&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:10000&nbsp;&nbsp;ESTABLISHED&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:57703&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:10000&nbsp;&nbsp;ESTABLISHED&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:53613&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:10000&nbsp;&nbsp;ESTABLISHED&nbsp;  
[root@andy&nbsp;\~]#  

**实例4：显示UDP端口号的使用情况**  

[root@andy&nbsp;\~]#&nbsp;netstat&nbsp;-apu  
Active&nbsp;Internet&nbsp;connections&nbsp;(servers&nbsp;and&nbsp;established)  
Proto&nbsp;Recv-Q&nbsp;Send-Q&nbsp;Local&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Foreign&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PID/Program&nbsp;name&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:57604&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;28094/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:40583&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;21220/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:45451&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;14583/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:53392&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:ndmp&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;19327/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:52370&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15841/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:56723&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:ndmp&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;15841/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:44182&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;31757/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:48155&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5476/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:59808&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;17333/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:56480&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:ndmp&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;28094/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:58154&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:ndmp&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;15429/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:36780&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10091/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:36795&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:41922&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20506/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:44227&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:ndmp&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;17333/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:34258&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8866/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:55508&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11667/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:36055&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;12425/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:36954&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:ndmp&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;16532/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:53984&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:ndmp&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;20506/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:57703&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:ndmp&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;31757/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.12:53613&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;::ffff:192.168.9.120:ndmp&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;3199/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:56309&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15429/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:54007&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;16532/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:39544&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3199/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:43900&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19327/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
[root@andy&nbsp;\~]#  

**实例5：显示网卡列表**  

[root@andy&nbsp;\~]#&nbsp;netstat&nbsp;-i  
Kernel&nbsp;Interface&nbsp;table  
Iface&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MTU&nbsp;Met&nbsp;&nbsp;&nbsp;&nbsp;RX-OK&nbsp;RX-ERR&nbsp;RX-DRP&nbsp;RX-OVR&nbsp;&nbsp;&nbsp;&nbsp;TX-OK&nbsp;TX-ERR&nbsp;TX-DRP&nbsp;TX-OVR&nbsp;Flg  
eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1500&nbsp;&nbsp;&nbsp;0&nbsp;151818887&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;198928403&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;BMRU  
lo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;16436&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;107235&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;107235&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;LRU  
[root@andy&nbsp;\~]#  

**实例6：显示组播组的关系**  

[root@andy&nbsp;\~]#&nbsp;netstat&nbsp;-g  
IPv6/IPv4&nbsp;Group&nbsp;Memberships  
Interface&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RefCnt&nbsp;Group  
---------------&nbsp;------&nbsp;---------------------  
lo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;all-systems.mcast.net  
eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;all-systems.mcast.net  
lo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ff02::1  
eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ff02::1:ffff:9b0c  
eth0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ff02::1  

**实例7：显示网络统计信息**  

#&nbsp;netstat&nbsp;-s  
Ip:  
&nbsp;&nbsp;&nbsp;&nbsp;530999&nbsp;total&nbsp;packets&nbsp;received  
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;forwarded  
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;incoming&nbsp;packets&nbsp;discarded  
&nbsp;&nbsp;&nbsp;&nbsp;530999&nbsp;incoming&nbsp;packets&nbsp;delivered  
&nbsp;&nbsp;&nbsp;&nbsp;8258&nbsp;requests&nbsp;sent&nbsp;out  
&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;dropped&nbsp;because&nbsp;of&nbsp;missing&nbsp;route  
Icmp:  
&nbsp;&nbsp;&nbsp;&nbsp;90&nbsp;ICMP&nbsp;messages&nbsp;received  
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;input&nbsp;ICMP&nbsp;message&nbsp;failed.  
&nbsp;&nbsp;&nbsp;&nbsp;ICMP&nbsp;input&nbsp;histogram:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;destination&nbsp;unreachable:&nbsp;17  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;requests:&nbsp;1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;replies:&nbsp;72  
&nbsp;&nbsp;&nbsp;&nbsp;106&nbsp;ICMP&nbsp;messages&nbsp;sent  
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;ICMP&nbsp;messages&nbsp;failed  
&nbsp;&nbsp;&nbsp;&nbsp;ICMP&nbsp;output&nbsp;histogram:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;destination&nbsp;unreachable:&nbsp;8  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;request:&nbsp;97  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo&nbsp;replies:&nbsp;1  
IcmpMsg:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;InType0:&nbsp;72  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;InType3:&nbsp;17  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;InType8:&nbsp;1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OutType0:&nbsp;1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OutType3:&nbsp;8  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OutType8:&nbsp;97  
Tcp:  
&nbsp;&nbsp;&nbsp;&nbsp;8&nbsp;active&nbsp;connections&nbsp;openings  
&nbsp;&nbsp;&nbsp;&nbsp;15&nbsp;passive&nbsp;connection&nbsp;openings  
&nbsp;&nbsp;&nbsp;&nbsp;8&nbsp;failed&nbsp;connection&nbsp;attempts  
&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;connection&nbsp;resets&nbsp;received  
&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;connections&nbsp;established  
&nbsp;&nbsp;&nbsp;&nbsp;3132&nbsp;segments&nbsp;received  
&nbsp;&nbsp;&nbsp;&nbsp;2617&nbsp;segments&nbsp;send&nbsp;out  
&nbsp;&nbsp;&nbsp;&nbsp;53&nbsp;segments&nbsp;retransmited  
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;bad&nbsp;segments&nbsp;received.  
&nbsp;&nbsp;&nbsp;&nbsp;252&nbsp;resets&nbsp;sent  
Udp:  
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;packets&nbsp;received  
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;packets&nbsp;to&nbsp;unknown&nbsp;port&nbsp;received.  
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;packet&nbsp;receive&nbsp;errors  
&nbsp;&nbsp;&nbsp;&nbsp;5482&nbsp;packets&nbsp;sent  
TcpExt:  
&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;invalid&nbsp;SYN&nbsp;cookies&nbsp;received  
&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;TCP&nbsp;sockets&nbsp;finished&nbsp;time&nbsp;wait&nbsp;in&nbsp;fast&nbsp;timer  
&nbsp;&nbsp;&nbsp;&nbsp;57&nbsp;delayed&nbsp;acks&nbsp;sent  
&nbsp;&nbsp;&nbsp;&nbsp;Quick&nbsp;ack&nbsp;mode&nbsp;was&nbsp;activated&nbsp;50&nbsp;times  
&nbsp;&nbsp;&nbsp;&nbsp;60&nbsp;packets&nbsp;directly&nbsp;queued&nbsp;to&nbsp;recvmsg&nbsp;prequeue.  
&nbsp;&nbsp;&nbsp;&nbsp;68&nbsp;packets&nbsp;directly&nbsp;received&nbsp;from&nbsp;backlog  
&nbsp;&nbsp;&nbsp;&nbsp;4399&nbsp;packets&nbsp;directly&nbsp;received&nbsp;from&nbsp;prequeue  
&nbsp;&nbsp;&nbsp;&nbsp;520&nbsp;packets&nbsp;header&nbsp;predicted  
&nbsp;&nbsp;&nbsp;&nbsp;51&nbsp;packets&nbsp;header&nbsp;predicted&nbsp;and&nbsp;directly&nbsp;queued&nbsp;to&nbsp;user  
&nbsp;&nbsp;&nbsp;&nbsp;1194&nbsp;acknowledgments&nbsp;not&nbsp;containing&nbsp;data&nbsp;received  
&nbsp;&nbsp;&nbsp;&nbsp;21&nbsp;predicted&nbsp;acknowledgments  
&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;TCP&nbsp;data&nbsp;loss&nbsp;events  
&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;timeouts&nbsp;after&nbsp;reno&nbsp;fast&nbsp;retransmit  
&nbsp;&nbsp;&nbsp;&nbsp;9&nbsp;retransmits&nbsp;in&nbsp;slow&nbsp;start  
&nbsp;&nbsp;&nbsp;&nbsp;42&nbsp;other&nbsp;TCP&nbsp;timeouts  
&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;connections&nbsp;aborted&nbsp;due&nbsp;to&nbsp;timeout  
IpExt:  
&nbsp;&nbsp;&nbsp;&nbsp;InBcastPkts:&nbsp;527777  

**说明：** 按照各个协议分别显示其统计数据。如果我们的应用程序(如Web浏览器)运行速度比较慢，或者不能显示Web页之类的数据，那么我们就可以用本选项来查看一下所显示的信息。我们需要仔细查看统计数据的各行，找到出错的关键字，进而确定问题所在。  

**实例8：显示监听的套接口**  

#&nbsp;netstat&nbsp;-l  
Active&nbsp;Internet&nbsp;connections&nbsp;(only&nbsp;servers)  
Proto&nbsp;Recv-Q&nbsp;Send-Q&nbsp;Local&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Foreign&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;localhost:smux&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:svn&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;localhost:syslog&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
udp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:snmp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
Active&nbsp;UNIX&nbsp;domain&nbsp;sockets&nbsp;(only&nbsp;servers)  
Proto&nbsp;RefCnt&nbsp;Flags&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I-Node&nbsp;Path  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;ACC&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTENING&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;708833&nbsp;/tmp/ssh-yKnDB15725/agent.15725  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;ACC&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTENING&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7296&nbsp;&nbsp;&nbsp;/var/run/audispd\_events  

**实例9：显示所有已建立的有效连接**  

#&nbsp;netstat&nbsp;-n  
Active&nbsp;Internet&nbsp;connections&nbsp;(w/o&nbsp;servers)  
Proto&nbsp;Recv-Q&nbsp;Send-Q&nbsp;Local&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Foreign&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;268&nbsp;192.168.120.204:22&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68:62420&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;  
Active&nbsp;UNIX&nbsp;domain&nbsp;sockets&nbsp;(w/o&nbsp;servers)  
Proto&nbsp;RefCnt&nbsp;Flags&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I-Node&nbsp;Path  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1491&nbsp;&nbsp;&nbsp;@/org/kernel/udev/udevd  
unix&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7337&nbsp;&nbsp;&nbsp;/dev/log  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;708823&nbsp;  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7539&nbsp;&nbsp;&nbsp;  
unix&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONNECTED&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7287&nbsp;&nbsp;&nbsp;  
unix&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONNECTED&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7286  

**实例10：显示关于以太网的统计数据**  

#&nbsp;netstat&nbsp;-e  
Active&nbsp;Internet&nbsp;connections&nbsp;(w/o&nbsp;servers)  
Proto&nbsp;Recv-Q&nbsp;Send-Q&nbsp;Local&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Foreign&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;User&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Inode&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;248&nbsp;192.168.120.204:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68:62420&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;708795&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
Active&nbsp;UNIX&nbsp;domain&nbsp;sockets&nbsp;(w/o&nbsp;servers)  
Proto&nbsp;RefCnt&nbsp;Flags&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I-Node&nbsp;Path  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1491&nbsp;&nbsp;&nbsp;@/org/kernel/udev/udevd  
unix&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7337&nbsp;&nbsp;&nbsp;/dev/log  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;708823&nbsp;  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DGRAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7539&nbsp;&nbsp;&nbsp;  
unix&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONNECTED&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7287&nbsp;&nbsp;&nbsp;  
unix&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONNECTED&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7286  

**说明：** 用于显示关于以太网的统计数据。它列出的项目包括传送的数据报的总字节数、错误数、删除数、数据报的数量和广播的数量。这些统计数据既有发送的数据报数量，也有接收的数据报数量。这个选项可以用来统计一些基本的网络流量)  

**实例11：显示关于路由表的信息**  

#&nbsp;netstat&nbsp;-r  
Kernel&nbsp;IP&nbsp;routing&nbsp;table  
Destination&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gateway&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genmask&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Flags&nbsp;&nbsp;&nbsp;MSS&nbsp;Window&nbsp;&nbsp;irtt&nbsp;Iface  
192.168.120.0&nbsp;&nbsp;&nbsp;\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;255.255.255.0&nbsp;&nbsp;&nbsp;U&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
192.168.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.255.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
10.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.1&nbsp;&nbsp;&nbsp;255.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  
default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.240&nbsp;0.0.0.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;eth0  

**实例12：列出所有&nbsp;tcp&nbsp;端口**  

#&nbsp;netstat&nbsp;-at  
Active&nbsp;Internet&nbsp;connections&nbsp;(servers&nbsp;and&nbsp;established)  
Proto&nbsp;Recv-Q&nbsp;Send-Q&nbsp;Local&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Foreign&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;localhost:smux&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:svn&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;284&nbsp;192.168.120.204:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68:62420&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;  
#  

**实例13：统计机器中网络连接各个状态个数**  

#&nbsp;netstat&nbsp;-a&nbsp;|&nbsp;awk&nbsp;'/^tcp/&nbsp;{++S[\$NF]}&nbsp;END&nbsp;{for(a&nbsp;in&nbsp;S)&nbsp;print&nbsp;a，&nbsp;S[a]}'  
ESTABLISHED&nbsp;1  
LISTEN&nbsp;3  
#  

**实例14：** 把状态全都取出来后使用uniq&nbsp;-c统计后再进行排序  

[root@andy&nbsp;\~]#&nbsp;netstat&nbsp;-nat&nbsp;|awk&nbsp;'{print&nbsp;\$6}'|sort|uniq&nbsp;-c  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;14&nbsp;CLOSE\_WAIT  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;established)  
&nbsp;&nbsp;&nbsp;&nbsp;578&nbsp;ESTABLISHED  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;Foreign  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;43&nbsp;LISTEN  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;TIME\_WAIT  
[root@andy&nbsp;\~]#&nbsp;netstat&nbsp;-nat&nbsp;|awk&nbsp;'{print&nbsp;\$6}'|sort|uniq&nbsp;-c|sort&nbsp;-rn  
&nbsp;&nbsp;&nbsp;&nbsp;576&nbsp;ESTABLISHED  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;43&nbsp;LISTEN  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;14&nbsp;CLOSE\_WAIT  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;TIME\_WAIT  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;Foreign  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;established)  

**实例15：查看连接某服务端口最多的的IP地址**  

[root@andy&nbsp;\~]#&nbsp;netstat&nbsp;-nat&nbsp;|&nbsp;grep&nbsp;"192.168.120.20:16067"&nbsp;|awk&nbsp;'{print&nbsp;\$5}'|awk&nbsp;-F:&nbsp;'{print&nbsp;\$4}'|sort|uniq&nbsp;-c|sort&nbsp;-nr|head&nbsp;-20  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;8&nbsp;10.2.1.68  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7&nbsp;192.168.119.13  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;192.168.119.201  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;192.168.119.20  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6&nbsp;192.168.119.10  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;10.2.1.199  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3&nbsp;10.2.1.207  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;192.168.120.20  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;192.168.120.15  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;192.168.119.197  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;192.168.119.11  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;10.2.1.206  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;10.2.1.203  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;10.2.1.189  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;10.2.1.173  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;192.168.120.18  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;192.168.119.19  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;10.2.2.227  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;10.2.2.138  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;10.2.1.208  

**实例16：找出程序运行的端口**  

[root@andy&nbsp;\~]#&nbsp;netstat&nbsp;-ap&nbsp;|&nbsp;grep&nbsp;ssh  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;\*:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2570/sshd&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.206:ssh&nbsp;&nbsp;::ffff:10.2.1.205:54508&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;13883/14&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.206:ssh&nbsp;&nbsp;::ffff:10.2.0.68:62886&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;20900/6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.206:ssh&nbsp;&nbsp;::ffff:10.2.2.131:52730&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;20285/sshd:&nbsp;root@no&nbsp;  
unix&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;ACC&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTENING&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;194494461&nbsp;20900/6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/tmp/ssh-cXIJj20900/agent.20900  
unix&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONNECTED&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;194307443&nbsp;20285/sshd:&nbsp;root@no&nbsp;  
unix&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STREAM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONNECTED&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;194307441&nbsp;20285/sshd:&nbsp;root@no  

**实例17：在&nbsp;netstat&nbsp;输出中显示&nbsp;PID&nbsp;和进程名称**  

#&nbsp;netstat&nbsp;-pt  
Active&nbsp;Internet&nbsp;connections&nbsp;(w/o&nbsp;servers)  
Proto&nbsp;Recv-Q&nbsp;Send-Q&nbsp;Local&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Foreign&nbsp;Address&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PID/Program&nbsp;name&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;248&nbsp;192.168.120.204:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68:62420&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;15725/0  

**说明：** netstat&nbsp;-p&nbsp;可以与其它开关一起使用，就可以添加&nbsp;“PID/进程名称”&nbsp;到&nbsp;netstat&nbsp;输出中，这样&nbsp;debugging&nbsp;的时候可以很方便的发现特定端口运行的程序。  

**实例18：找出运行在指定端口的进程**  

[root@andy&nbsp;\~]#&nbsp;netstat&nbsp;-anpt&nbsp;|&nbsp;grep&nbsp;':16064'  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;:::16064&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:::\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:192.168.119.201:6462&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:192.168.119.20:26341&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:192.168.119.20:32208&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:192.168.119.20:32207&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:10.2.1.68:51303&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:10.2.1.68:51302&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:10.2.1.68:50020&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:10.2.1.68:50019&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:10.2.1.68:56155&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:10.2.1.68:50681&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:10.2.1.68:50680&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:10.2.1.68:52136&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:10.2.1.68:56989&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;24594/java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
tcp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;::ffff:192.168.120.20:16064&nbsp;::ffff:10.2.1.68:56988&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESTABLISHED&nbsp;24594/java  

**说明：** 运行在端口16064的进程id为24596，再通过ps命令就可以找到具体的应用程序了。  

### ssh命令  

[https://mp.weixin.qq.com/s/IVsvO4NamiUR8WHq56bwVg](https://mp.weixin.qq.com/s/IVsvO4NamiUR8WHq56bwVg)  

**\$ ssh dukang@192.168.101.184** //连接到远程主机, ssh username@remote\_host  

**\$ ssh -p 12345 dukang@192.168.101.184** //指定端口  

\$ **ssh dukang@192.168.1.199 ls** //用SSH连接到远程服务器上再运行命令  

\$ **ssh -X dukang@192.168.1.199 firefox** //打开远程桌面的图形界面程序--MobaXterm可以使用  

ssh登录碰到的问题：  

1.报错：no matching key exchange method found. Their offer: diffie-hellman-group1-sha1  

解决：以cygwin为例，编辑\~/.ssh/config文件，添加如下内容，  

Host \*  

KexAlgorithms +diffie-hellman-group1-sha1  

2.报错：no matching host key type found. Their offer: ssh-dss  

解决：同上，在\~/.ssh/config文件添加HostKeyAlgorithms +ssh-dss，或者直接在命令行添加，如ssh -oHostKeyAlgorithms=+ssh-dss user@host。  

**ssh(Secure Shell)命令是用于安全登录到远程系统的协议**，它可用于在远程服务器上记录或执行命令。  

ssh(SSH 客户端)是用于登录到远程计算机并在远程计算机上执行命令的程序。可以在不安全的网络中于两个不受信任的主机之间提供安全的加密通信。  

语法格式: **ssh [options] [-p port] [user@]hostname [command]**  

-4 #强制ssh协议只使用IPv4地址  

-6 #强制ssh协议只使用IPv6地址  

-A #启用来自身份验证代理的连接转发  

-a #禁用身份验证代理连接的转发  

-B bind\_interface  #绑定到的地址bind\_interface在尝试连接到目标主机之前  

-b bind\_address    #使用bind\_address在本地计算机上作为连接的源地址  

-C  #请求压缩所有数据  

-c cipher\_spec  #指定用于加密会话的密码规范  

-D [bind\_address:] 端口  #指定本地“动态”应用程序级端口转发  

-E log\_file   #将调试日志附加到 log\_file 而非标准错误  

-e escape\_char  #设置带有pty的会话的转义字符(默认值：' \~')  

-F config\_file  #指定每用户ssh的配置文件  

-f  #配置ssh在执行命令之前将请求转到后台  

-g  #允许远程主机连接到本地转发的端口  

-i identity\_file  #指定从这个文件中去读取用于公共密钥身份验证的标识(私有密钥)  

-K  #启用基于GSSAPI的身份验证  

-k   #禁用将GSSAPI凭据  

-L local\_socket:remote\_socket  #指定将与本地(客户端)主机上给定的TCP端口或Unix套接字的连接转发到远程的给定主机和端口或Unix套接字。  

-N  #禁止执行远程命令  

-p port  #指定SSH连接端口  

-q  #静默模式  

-s  #用于请求调用远程系统上的子系统  

-T  #禁用分配伪终端  

-t  #强制分配伪终端  

-V  #打印SSH版本号并退出  

-v  #详细模式(输出SSH连接的过程信息)  

-X  #启用X11转发  

-x  #禁用X11转发  

-Y  #启用受信任的X11转发  

-y  #指定发送日志信息 syslog(3)系统模块  

\$ ssh username@remote\_host //连接到远程主机  

\$ ssh -i path/to/key\_file username@remote\_host //使用特定身份(私钥)连接到远程主机  

\$ ssh username@remote\_host -p 9999 //使用特定端口连接到远程主机  

\$ ssh 192.168.1.199 ls //用SSH连接到远程服务器上再运行命令  

\$ ssh -v root@192.168.1.199 //查看一下SSH远程登录过程的详细信息。ssh连接不上、不知原因断开的时候可以使用-v选项查看详细log。  

\$ ssh -v root@192.168.1.199  

OpenSSH\_7.4p1, OpenSSL 1.0.2k-fips  26 Jan 2017  

debug1: Reading configuration data /etc/ssh/ssh\_config  

debug1: /etc/ssh/ssh\_config line 58: Applying options for \*  

debug1: Connecting to 192.168.1.199 [192.168.1.199] port 22.  

debug1: Connection established.  

debug1: permanently\_set\_uid: 0/0  

debug1: key\_load\_public: No such file or directory  

debug1: identity file /root/.ssh/id\_rsa type -1  

debug1: key\_load\_public: No such file or directory  

debug1: identity file /root/.ssh/id\_rsa-cert type -1  

debug1: key\_load\_public: No such file or directory  

debug1: identity file /root/.ssh/id\_dsa type -1  

debug1: key\_load\_public: No such file or directory  

debug1: identity file /root/.ssh/id\_dsa-cert type -1  

debug1: key\_load\_public: No such file or directory  

debug1: identity file /root/.ssh/id\_ecdsa type -1  

debug1: key\_load\_public: No such file or directory  

debug1: identity file /root/.ssh/id\_ecdsa-cert type -1  

debug1: key\_load\_public: No such file or directory  

debug1: identity file /root/.ssh/id\_ed25519 type -1  

debug1: key\_load\_public: No such file or directory  

debug1: identity file /root/.ssh/id\_ed25519-cert type -1  

debug1: Enabling compatibility mode for protocol 2.0  

debug1: Local version string SSH-2.0-OpenSSH\_7.4  

debug1: Remote protocol version 2.0, remote software version OpenSSH\_7.4  

debug1: match: OpenSSH\_7.4 pat OpenSSH\* compat 0x04000000  

debug1: Authenticating to 192.168.1.199:22 as 'root'  

debug1: SSH2\_MSG\_KEXINIT sent  

debug1: SSH2\_MSG\_KEXINIT received  

debug1: kex: algorithm: curve25519-sha256  

debug1: kex: host key algorithm: ecdsa-sha2-nistp256  

debug1: kex: server-&gt;client cipher: chacha20-poly1305@openssh.com MAC: <implicit> compression: none  

debug1: kex: client-&gt;server cipher: chacha20-poly1305@openssh.com MAC: <implicit> compression: none  

debug1: kex: curve25519-sha256 need=64 dh\_need=64  

debug1: kex: curve25519-sha256 need=64 dh\_need=64  

debug1: expecting SSH2\_MSG\_KEX\_ECDH\_REPLY  

debug1: Server host key: ecdsa-sha2-nistp256 SHA256:mF2QLxkGH/mWhHu/NlaKOrx4nKkyVvhYV6BRPA8TdEk  

debug1: Host '192.168.1.199' is known and matches the ECDSA host key.  

debug1: Found key in /root/.ssh/known\_hosts:1  

debug1: rekey after 134217728 blocks  

debug1: SSH2\_MSG\_NEWKEYS sent  

debug1: expecting SSH2\_MSG\_NEWKEYS  

debug1: SSH2\_MSG\_NEWKEYS received  

debug1: rekey after 134217728 blocks  

debug1: SSH2\_MSG\_EXT\_INFO received  

debug1: kex\_input\_ext\_info: server-sig-algs=<rsa-sha2-256,rsa-sha2-512>  

debug1: SSH2\_MSG\_SERVICE\_ACCEPT received  

debug1: Authentications that can continue: publickey,gssapi-keyex,gssapi-with-mic,password  

debug1: Next authentication method: gssapi-keyex  

debug1: No valid Key exchange context  

debug1: Next authentication method: gssapi-with-mic  

debug1: Unspecified GSS failure.  Minor code may provide more information  

No Kerberos credentials available (default cache: KEYRING:persistent:0)  

debug1: Unspecified GSS failure.  Minor code may provide more information  

No Kerberos credentials available (default cache: KEYRING:persistent:0)  

debug1: Next authentication method: publickey  

debug1: Trying private key: /root/.ssh/id\_rsa  

debug1: Trying private key: /root/.ssh/id\_dsa  

debug1: Trying private key: /root/.ssh/id\_ecdsa  

debug1: Trying private key: /root/.ssh/id\_ed25519  

debug1: Next authentication method: password  

root@192.168.1.199's password:  

debug1: Authentication succeeded (password).  

Authenticated to 192.168.1.199 ([192.168.1.199]:22).  

debug1: channel 0: new [client-session]  

debug1: Requesting no-more-sessions@openssh.com  

debug1: Entering interactive session.  

debug1: pledge: network  

debug1: client\_input\_global\_request: rtype hostkeys-00@openssh.com want\_reply 0  

debug1: Sending environment.  

debug1: Sending env LANG = en\_US.UTF-8  

Last login: Sun Jan 17 14:26:28 2021 from 192.168.1.93  

### telnet,远程登录  

**telnet[参数][主机]**  

选项和参数：  

-8&nbsp;允许使用8位字符资料，包括输入与输出。  

-a&nbsp;尝试自动登入远端系统。  

-b&lt;主机别名&gt;&nbsp;使用别名指定远端主机名称。  

-c&nbsp;不读取用户专属目录里的。telnetrc文件。  

-d&nbsp;启动排错模式。  

-e&lt;脱离字符&gt;&nbsp;设置脱离字符。  

-E&nbsp;滤除脱离字符。  

-f&nbsp;此参数的效果和指定"-F"参数相同。  

-F&nbsp;使用Kerberos&nbsp;V5认证时，加上此参数可把本地主机的认证数据上传到远端主机。  

-k&lt;域名&gt;&nbsp;使用Kerberos认证时，加上此参数让远端主机采用指定的领域名，而非该主机的域名。  

-K&nbsp;不自动登入远端主机。  

-l&lt;用户名称&gt;&nbsp;指定要登入远端主机的用户名称。  

-L&nbsp;允许输出8位字符资料。  

-n&lt;记录文件&gt;&nbsp;指定文件记录相关信息。  

-r&nbsp;使用类似rlogin指令的用户界面。  

-S&lt;服务类型&gt;&nbsp;设置telnet连线所需的IP&nbsp;TOS信息。  

-x&nbsp;假设主机有支持数据加密的功能，就使用它。  

-X&lt;认证形态&gt;&nbsp;关闭指定的认证形态。  

telnet命令通常用来远程登录。telnet程序是基于TELNET协议的远程登录客户端程序。Telnet协议是TCP/IP协议族中的一员，是Internet远程登陆服务的标准协议和主要方式。它为用户提供了在本地计算机上完成远程主机工作的&nbsp;能力。在终端使用者的电脑上使用telnet程序，用它连接到服务器。终端使用者可以在telnet程序中输入命令，这些命令会在服务器上运行，就像直接在服务器的控制台上输入一样。可以在本地就能控制服务器。要开始一个&nbsp;telnet会话，必须输入用户名和密码来登录服务器。Telnet是常用的远程控制Web服务器的方法。  

但是，telnet因为采用明文传送报文，安全性不好，很多Linux服务器都不开放telnet服务，而改用更安全的ssh方式了。但仍然有很多别的系统可能采用了telnet方式来提供远程登录，因此弄清楚telnet客户端的使用方式仍是很有必要的。  

telnet命令还可做别的用途，比如确定远程服务的状态，比如确定远程服务器的某个端口是否能访问。  

**实例1：远程服务器无法访问**  

#&nbsp;telnet&nbsp;192.168.120.209  
Trying&nbsp;192.168.120.209...  
telnet:&nbsp;connect&nbsp;to&nbsp;address&nbsp;192.168.120.209:&nbsp;No&nbsp;route&nbsp;to&nbsp;host  
telnet:&nbsp;Unable&nbsp;to&nbsp;connect&nbsp;to&nbsp;remote&nbsp;host:&nbsp;No&nbsp;route&nbsp;to&nbsp;host  

**说明：**  

处理这种情况方法：  

(1)确认ip地址是否正确？  

(2)确认ip地址对应的主机是否已经开机？  

(3)如果主机已经启动，确认路由设置是否设置正确？(使用route命令查看)  

(4)如果主机已经启动，确认主机上是否开启了telnet服务？(使用netstat命令查看，TCP的23端口是否有LISTEN状态的行)  

(5)如果主机已经启动telnet服务，确认防火墙是否放开了23端口的访问？(使用iptables-save查看)  

**实例2：** 域名无法解析  

#&nbsp;telnet&nbsp;www.baidu.com  
www.baidu.com/telnet:&nbsp;Temporary&nbsp;failure&nbsp;in&nbsp;name&nbsp;resolution  

**说明：**  

处理这种情况方法：  

(1)确认域名是否正确  

(2)确认本机的域名解析有关的设置是否正确(/etc/resolv.conf中nameserver的设置是否正确，如果没有，可以使用nameserver&nbsp;8.8.8.8)  

(3)确认防火墙是否放开了UDP53端口的访问(DNS使用UDP协议，端口53，使用iptables-save查看)  

**实例3：**  

#&nbsp;telnet&nbsp;192.168.120.206  
Trying&nbsp;192.168.120.206...  
telnet:&nbsp;connect&nbsp;to&nbsp;address&nbsp;192.168.120.206:&nbsp;Connection&nbsp;refused  
telnet:&nbsp;Unable&nbsp;to&nbsp;connect&nbsp;to&nbsp;remote&nbsp;host:&nbsp;Connection&nbsp;refused  

处理这种情况：  

(1)确认ip地址或者主机名是否正确？  

(2)确认端口是否正确，是否默认的23端口  

**实例4：启动telnet服务**  

#&nbsp;cd&nbsp;/etc/xinetd.d/  
[root@localhost&nbsp;xinetd.d]#&nbsp;ll  
总计&nbsp;124  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1157&nbsp;2011-05-31&nbsp;chargen-dgram  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1159&nbsp;2011-05-31&nbsp;chargen-stream  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;523&nbsp;2009-09-04&nbsp;cvs  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1157&nbsp;2011-05-31&nbsp;daytime-dgram  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1159&nbsp;2011-05-31&nbsp;daytime-stream  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1157&nbsp;2011-05-31&nbsp;discard-dgram  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1159&nbsp;2011-05-31&nbsp;discard-stream  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1148&nbsp;2011-05-31&nbsp;echo-dgram  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1150&nbsp;2011-05-31&nbsp;echo-stream  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;323&nbsp;2004-09-09&nbsp;eklogin  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;347&nbsp;2005-09-06&nbsp;ekrb5-telnet  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;326&nbsp;2004-09-09&nbsp;gssftp  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;310&nbsp;2004-09-09&nbsp;klogin  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;323&nbsp;2004-09-09&nbsp;krb5-telnet  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;308&nbsp;2004-09-09&nbsp;kshell  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;&nbsp;317&nbsp;2004-09-09&nbsp;rsync  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1212&nbsp;2011-05-31&nbsp;tcpmux-server  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1149&nbsp;2011-05-31&nbsp;time-dgram  
-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1150&nbsp;2011-05-31&nbsp;time-stream  
[root@localhost&nbsp;xinetd.d]#&nbsp;cat&nbsp;krb5-telnet&nbsp;  
#&nbsp;default:&nbsp;off  
#&nbsp;description:&nbsp;The&nbsp;kerberized&nbsp;telnet&nbsp;server&nbsp;accepts&nbsp;normal&nbsp;telnet&nbsp;sessions，&nbsp;\  
#&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;but&nbsp;can&nbsp;also&nbsp;use&nbsp;Kerberos&nbsp;5&nbsp;authentication.  
service&nbsp;telnet  
{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;flags&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;REUSE  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;socket\_type&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;stream&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;wait&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;no  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;user&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;root  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;server&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;/usr/kerberos/sbin/telnetd  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;log\_on\_failure&nbsp;&nbsp;+=&nbsp;USERID  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;disable&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;=&nbsp;yes  
}  

**配置参数，通常的配置如下：**  

service&nbsp;telnet  

{  

disable&nbsp;=&nbsp;no&nbsp;#启用  

flags&nbsp;=&nbsp;REUSE&nbsp;#socket可重用  

socket\_type&nbsp;=&nbsp;stream&nbsp;#连接方式为TCP  

wait&nbsp;=&nbsp;no&nbsp;#为每个请求启动一个进程  

user&nbsp;=&nbsp;root&nbsp;#启动服务的用户为root  

server&nbsp;=&nbsp;/usr/sbin/in。telnetd&nbsp;#要激活的进程  

log\_on\_failure&nbsp;+=&nbsp;USERID&nbsp;#登录失败时记录登录用户名  

}  

如果要配置允许登录的客户端列表，加入  

only\_from&nbsp;=&nbsp;192.168.0.2&nbsp;#只允许192.168.0.2登录  

如果要配置禁止登录的客户端列表，加入  

no\_access&nbsp;=&nbsp;192.168.0.{2，3，4}&nbsp;#禁止192.168.0.2、192.168.0.3、192.168.0.4登录  

如果要设置开放时段，加入  

access\_times&nbsp;=&nbsp;9:00-12:00&nbsp;13:00-17:00&nbsp;#&nbsp;每天只有这两个时段开放服务(我们的上班时间：P)  

如果你有两个IP地址，一个是私网的IP地址如192.168.0.2，一个是公网的IP地址如218.75.74.83，如果你希望用户只能从私网来登录telnet服务，那么加入  

bind&nbsp;=&nbsp;192.168.0.2  

各配置项具体的含义和语法可参考xined配置文件属性说明(man&nbsp;xinetd。conf)  

配置端口，修改services文件：  

#&nbsp;vi&nbsp;/etc/services  

找到以下两句  

telnet&nbsp;23/tcp  

telnet&nbsp;23/udp  

如果前面有#字符，就去掉它。telnet的默认端口是23，这个端口也是黑客端口扫描的主要对象，因此最好将这个端口修改掉，修改的方法很简单，就是将23这个数字修改掉，改成大一点的数字，比如61123。注意，1024以下的端口号是internet保留的端口号，因此最好不要用，还应该注意不要与其它服务的端口冲突。  

启动服务：service&nbsp;xinetd&nbsp;restart  

**实例5：正常telnet**  

[root@andy&nbsp;\~]#&nbsp;telnet&nbsp;192.168.120.204  
Trying&nbsp;192.168.120.204...  
Connected&nbsp;to&nbsp;192.168.120.204&nbsp;(192.168.120.204).  
Escape&nbsp;character&nbsp;is&nbsp;'^]'.  

&nbsp;&nbsp;&nbsp;&nbsp;localhost&nbsp;(Linux&nbsp;release&nbsp;2.6.18-274.18.1.el5&nbsp;#1&nbsp;SMP&nbsp;Thu&nbsp;Feb&nbsp;9&nbsp;12:45:44&nbsp;EST&nbsp;2012)&nbsp;(1)  

login:&nbsp;root  
Password:&nbsp;  
Login&nbsp;incorrect  

**说明：** 一般情况下不允许root从远程登录，可以先用普通账号登录，然后再用su&nbsp;-切到root用户。  

#### telnet指定端口  

#&nbsp;telnet&nbsp;192.168.120.209 10008  
telnet ip port，端口号房子ip后面。  

### [rcp,远程文件拷贝](http://www.cnblogs.com/peida/archive/2013/03/14/2958685.html)  

**rcp&nbsp;[参数]&nbsp;[源文件]&nbsp;[目标文件]**  

选项和参数：  

-r&nbsp;递归地把源目录中的所有内容拷贝到目的目录中。要使用这个选项，目的必须是一个目录。  

-p&nbsp;试图保留源文件的修改时间和模式，忽略umask。  

-k&nbsp;请求rcp获得在指定区域内的远程主机的Kerberos&nbsp;许可，而不是获得由krb\_relmofhost⑶确定的远程主机区域内的远程主机的Kerberos许可。  

-x&nbsp;为传送的所有数据打开DES加密。这会影响响应时间和CPU利用率，但是可以提高安全性。如果在文件名中指定的路径不是完整的路径名，那么这个路径被解释为相对远程机上同名用户的主目录。如果没有给出远程用户名，就使用当前用户名。如果远程机上的路径包含特殊shell字符，需要用反斜线(\\)、双引号(”)或单引号(’)括起来，使所有的shell元字符都能被远程地解释。需要说明的是，rcp不提示输入口令，它通过rsh命令来执行拷贝。  

directory&nbsp;每个文件或目录参数既可以是远程文件名也可以是本地文件名。远程文件名具有如下形式：rname@rhost：path，其中rname是远程用户名，rhost是远程计算机名，path是这个文件的路径。  

rcp命令用在远端复制文件或目录，如同时指定两个以上的文件或目录，且最后的目的地是一个已经存在的目录，则它会把前面指定的所有文件或目录复制到该目录中。  

rcp代表“remote&nbsp;file&nbsp;copy”(远程文件拷贝)。该命令用于在计算机之间拷贝文件。rcp命令有两种格式。第一种格式用于文件到文件的拷贝；第二种格式用于把文件或目录拷贝到另一个目录中。  

**要使用&nbsp;rcp，需要具备以下条件：**  

如果系统中有&nbsp;/etc/hosts&nbsp;文件，系统管理员应确保该文件包含要与之进行通信的远程主机的项。  

/etc/hosts&nbsp;文件中有一行文字，其中包含每个远程系统的以下信息：  

internet\_address&nbsp;&nbsp;&nbsp;official\_name&nbsp;&nbsp;&nbsp;alias  

如：9.186.10.\*\*\*&nbsp;&nbsp;webserver1.com.58.webserver  

.rhosts&nbsp;文件  

.rhosts&nbsp;文件位于远程系统的主目录下，其中包含本地系统的名称和本地登录名。  

例如，远程系统的.rhosts&nbsp;文件中的项可能是：webserver1&nbsp;root  

其中，webserver1&nbsp;是本地系统的名称，root&nbsp;是本地登录名。这样，webserver1&nbsp;上的&nbsp;root&nbsp;即可在包含&nbsp;。rhosts&nbsp;文件的远程系统中来回复制文件。  

**配置过程:**  

只对root用户生效  

1.&nbsp;在双方root用户根目录下建立.rhosts文件，并将双方的hostname加进去.在此之前应在双方的&nbsp;/etc/hosts文件中加入对方的IP和hostname  

2.&nbsp;把rsh服务启动起来，redhat默认是不启动的.  

方法：用执行ntsysv命令，在rsh选项前用空格键选中，确定退出.然后执行：service&nbsp;xinetd&nbsp;restart即可。  

3.&nbsp;到/etc/pam.d/目录下，把rsh文件中的auth&nbsp;required&nbsp;/lib/security/pam\_securetty.so一行用“#”注释掉即可。(只有注释掉这一行，才能用root用户登录)  

**命令使用:**  

将文件复制到远程系统  

要将本地系统中的文件复制到远程系统，请使用以下命令：  

rcplocal\_fileremote\_hostname:remote\_fileEnter  

注意，如果当前目录下没有&nbsp;local\_file，则除本地文件名外，还需要提供相对路径(自当前目录开始)或绝对路径名(自&nbsp;/&nbsp;开始)。  

仅当希望将&nbsp;remote\_hostname&nbsp;上的&nbsp;remote\_file&nbsp;放到其他目录(远程主目录除外)下时，才需要为其指定完整的(绝对)路径。  

**使用实例1:** 将当前目录下的&nbsp;test1&nbsp;复制到名为&nbsp;webserver1的远程系统  

**\$** rcp&nbsp;test1&nbsp;webserver1:/home/root/test3  

在这种情况下，test1&nbsp;被复制到远程子目录&nbsp;test3下，名称仍为&nbsp;test1&nbsp;。如果仅提供了远程主机名，rcp&nbsp;将把&nbsp;test1&nbsp;复制到远程主目录下，名称仍为&nbsp;test1&nbsp;。  

还可以在目的目录中包含文件名。例如，将文件复制到名为&nbsp;webserver1的系统中：  

rcp&nbsp;test1&nbsp;webserver1:/home/root/test3  

在这种情况下，将&nbsp;test1&nbsp;复制到远程目录root&nbsp;下并将其命名为&nbsp;test3。  

**使用实例2：从远程系统复制文件：要将远程系统中的文件复制到本地目录下**  

rcp&nbsp;remote\_hostname:remote\_file&nbsp;local\_fileEnter  

**使用实例:3:将远程系统&nbsp;webserver1中的&nbsp;test2&nbsp;复制到当前目录：**  

\$ rcp&nbsp;webserver1:/home/root/test2&nbsp;.  

点&nbsp;(.)&nbsp;是“当前目录”的简写形式。在这种情况下，远程目录中的&nbsp;test2&nbsp;被复制到当前目录下，名称仍为&nbsp;test2&nbsp;。  

如果希望用新名称复制文件，请提供目标文件名。  

如果希望将&nbsp;test2&nbsp;复制到本地系统中的其他目录下，请使用以下绝对或相对路径名：  

rcp&nbsp;webserver1:/home/root/test2&nbsp;otherdir/  

或者，如果希望用其他文件名将文件复制到其他目录下：  

rcp&nbsp;webserver1:/home/root/test2&nbsp;otherdir/otherfile  

**使用实例4：将目录复制到远程系统：要将本地目录及其文件和子目录复制到远程系统，请同时使用&nbsp;rcp&nbsp;和&nbsp;-r(递归)选项。**  

**\$** rcp&nbsp;-r&nbsp;local\_dir&nbsp;remote\_hostname:remote\_dir  

如果当前目录下没有&nbsp;local\_dir，则除本地目录名外，还需要提供相对路径名(自当前目录开始)或绝对路径名(自&nbsp;/&nbsp;顶级目录开始)。另外，如果主目录下没有&nbsp;remote\_dir，则&nbsp;remote\_dir&nbsp;将需要一个相对路径(自主目录开始)或绝对路径(自&nbsp;/&nbsp;开始)。  

**使用实例5:**  

要将名为&nbsp;work&nbsp;的子目录完整地复制到&nbsp;webserver1远程计算机中的主目录下名为&nbsp;products&nbsp;的目录，请键入以下内容：  

\$ rcp&nbsp;-r&nbsp;work&nbsp;webserver1:/home/root/products  

此命令在&nbsp;webserver1:/home/root/products&nbsp;下创建名为&nbsp;work&nbsp;的目录及其全部内容(假定&nbsp;/home/root/products&nbsp;已存在于&nbsp;webserver1中)。  

本示例假定用户处于包含&nbsp;work&nbsp;的本地目录下。否则，必须提供该目录的相对或绝对路径，如&nbsp;/home/root/work。  

**使用实例6：从远程系统复制目录：**  

要将远程目录及其所有文件和子目录复制到本地目录，请在以下语法中使用&nbsp;rcp&nbsp;和&nbsp;-r(递归)选项。  

**\$** rcp&nbsp;-r&nbsp;remote\_hostname:remote\_dir&nbsp;local\_dir  

要将名为&nbsp;work&nbsp;的远程目录复制到当前目录，请键入以下内容：  

\$ rcp&nbsp;-r&nbsp;webserver1:/home/root/work&nbsp;.  

点&nbsp;(.)&nbsp;表示当前目录。将在此目录下创建&nbsp;work&nbsp;目录。  

### [scp,远程文件拷贝](http://www.cnblogs.com/peida/archive/2013/03/15/2960802.html)  

scp是secure&nbsp;copy的简写，用于在Linux下进行远程拷贝文件的命令，和它类似的命令有cp，不过cp只是在本机进行拷贝不能跨服务器，而且scp传输是加密的。可能会稍微影响一下速度。当你服务器硬盘变为只读&nbsp;read&nbsp;only&nbsp;system时，用scp可以帮你把文件移出来。另外，scp还非常不占资源，不会提高多少系统负荷，在这一点上，rsync就远远不及它了。虽然&nbsp;rsync比scp会快一点，但当小文件众多的情况下，rsync会导致硬盘I/O非常高，而scp基本不影响系统正常使用。  

**1．命令格式：**  

scp&nbsp;[参数]&nbsp;[源路径]&nbsp;[目标路径]  

**2．命令功能：**  

scp是&nbsp;secure&nbsp;copy的缩写，&nbsp;scp是linux系统下基于ssh登陆进行安全的远程文件拷贝命令。linux的scp命令可以在linux服务器之间复制文件和目录。  

**3．命令参数：**  

-1&nbsp;&nbsp;强制scp命令使用协议ssh1  

-2&nbsp;&nbsp;强制scp命令使用协议ssh2  

-4&nbsp;&nbsp;强制scp命令只使用IPv4寻址  

-6&nbsp;&nbsp;强制scp命令只使用IPv6寻址  

-B&nbsp;&nbsp;使用批处理模式(传输过程中不询问传输口令或短语)  

-C&nbsp;&nbsp;允许压缩。(将-C标志传递给ssh，从而打开压缩功能)  

-p&nbsp;保留原文件的修改时间，访问时间和访问权限。  

-q&nbsp;&nbsp;不显示传输进度条。  

-r&nbsp;&nbsp;递归复制整个目录。  

-v&nbsp;详细方式显示输出。scp和ssh(1)会显示出整个过程的调试信息。这些信息用于调试连接，验证和配置问题。  

-c&nbsp;cipher&nbsp;&nbsp;以cipher将数据传输进行加密，这个选项将直接传递给ssh。  

-F&nbsp;ssh\_config&nbsp;&nbsp;指定一个替代的ssh配置文件，此参数直接传递给ssh。  

-i&nbsp;identity\_file&nbsp;&nbsp;从指定文件中读取传输时使用的密钥文件，此参数直接传递给ssh。  

-l&nbsp;limit&nbsp;&nbsp;限定用户所能使用的带宽，以Kbit/s为单位。  

-o&nbsp;ssh\_option&nbsp;&nbsp;如果习惯于使用ssh\_config(5)中的参数传递方式，  

-P&nbsp;port&nbsp;&nbsp;注意是大写的P，&nbsp;port是指定数据传输用到的端口号  

-S&nbsp;program&nbsp;&nbsp;指定加密传输时所使用的程序。此程序必须能够理解ssh(1)的选项。  

**4．使用实例：**  

**scp命令的实际应用概述：**  

**从本地服务器复制到远程服务器：**  

(1)&nbsp;复制文件  

scp&nbsp;file&nbsp; username@ip:folder  

scp&nbsp;file&nbsp; username@ip:file  

scp&nbsp;file&nbsp; ip:folder  

scp&nbsp;file&nbsp; ip:file  

第1，2个指定了用户名，命令执行后需要输入用户密码，第1个仅指定了远程的目录，文件名字不变，第2个指定了文件名。  

第3，4个没有指定用户名，命令执行后需要输入用户名和密码，第3个仅指定了远程的目录，文件名字不变，第4个指定了文件名。  

(2)&nbsp;复制目录  

scp&nbsp;-r&nbsp;folder&nbsp; username@ip:folder  

scp&nbsp;-r&nbsp;folder&nbsp; ip:folder  

第1个指定了用户名，命令执行后需要输入用户密码；  

第2个没有指定用户名，命令执行后需要输入用户名和密码；  

实例1：从远处复制文件到本地目录  

[root@localhost&nbsp;soft]#&nbsp;scp&nbsp;root@192.168.120.204:/opt/soft/nginx-0.5.38.tar.gz&nbsp;/opt/soft/  
root@192.168.120.204's&nbsp;password:&nbsp;  
nginx-0.5.38.tar.gz&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;100%&nbsp;&nbsp;479KB&nbsp;478.7KB/s&nbsp;&nbsp;&nbsp;00:00  

说明：从192.168.120.204机器上的/opt/soft/的目录中下载nginx-0.5.38.tar.gz&nbsp;文件到本地/opt/soft/目录中  

实例2：上传本地文件到远程机器指定目录  

[root@localhost&nbsp;soft]#&nbsp;scp&nbsp;/opt/soft/nginx-0.5.38.tar.gz&nbsp;root@192.168.120.204:/opt/soft/scptest  
root@192.168.120.204's&nbsp;password:&nbsp;  
nginx-0.5.38.tar.gz&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;100%&nbsp;&nbsp;479KB&nbsp;478.7KB/s&nbsp;&nbsp;&nbsp;00:00  

说明：复制本地opt/soft/目录下的文件nginx-0.5.38.tar.gz&nbsp;到远程机器192.168.120.204的opt/soft/scptest目录  

#### scp中路径的写法(Windows &amp; Linux)  

在linux中复制文件到windows：  

\# scp  /oracle/a.txt  administrator@192.168.3.181:/d:/  

在linux中将windows下的文件复制到linux中：  

\# scp  administrator@192.168.3.181:/d:/test/abc.txt  /oracle  

其中的administrator是windows的用户名，比如我的windows用户名是fts。192.168.3.181是你windows的ip/oracle是你要存放的Windows路径。  

需要注意的是：因为windows系统本身不支持ssh协议，所以，要想上面的命令成功执行，必须在windows客户端安装ssh for windows的客户端软件，比如winsshd，使windows系统支持ssh协议才行。  

windows查看端口占用命令  

1、Windows平台  

在windows命令行窗口下执行：  

C:\&gt;netstat -aon|findstr "80"  

TCP    127.0.0.1:80        0.0.0.0:0              LISTENING      2448  

看到了吗，端口被进程号为2448的进程占用，继续执行下面命令：  

C:\&gt;tasklist|findstr "2448"  

thread.exe                    2016 Console                0    16,064 K  

很清楚吧，thread占用了你的端口,Kill it  

如果第二步查不到，那就开任务管理器，看哪个进程是2448，然后杀之即可。 如果需要查看其他端口。把 80 改掉即可。  

Windows下工具  

**工具1： winscp**  

为可视化界面工具，支持sftp, ftp, scp 三种传输协议。  

软件主页：[http://winscp.net/eng/docs/commandline](http://winscp.net/eng/docs/commandline)  

**工具2：scp.exe**  

下载连接如下：[http://download.csdn](http://download.csdn.net/detail/bluehawksky/7972457)[.NET](http://lib.csdn.net/base/dotnet)/detail/bluehawksky/7972457  

下载后解压，得到scp.exe  

执行该工具需要在命令行中运行，进入开始-.运行 输入 cmd进入刚才scp解压目录。  

若想在任意路径下都能运行scp.exe，需要把scp.exe所在路径写入系统的环境变量PATH：  

右击 我的电脑 -&gt; 属性 -&gt; 高级 -&gt;环境变量 ， 编辑 PATH，在最后面加上scp.exe所在目录。  

### [ss命令](http://www.cnblogs.com/peida/archive/2013/03/11/2953420.html)  

**ss&nbsp;[参数]&nbsp;[过滤]**  

选项和参数：  

-h，&nbsp;--help 帮助信息  

-V，&nbsp;--version 程序版本信息  

-n，&nbsp;--numeric 不解析服务名称  

-r，&nbsp;--resolve&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;解析主机名  

-a，&nbsp;--all 显示所有套接字(sockets)  

-l，&nbsp;--listening 显示监听状态的套接字(sockets)  

-o，&nbsp;--options&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;显示计时器信息  

-e，&nbsp;--extended&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;显示详细的套接字(sockets)信息  

-m，&nbsp;--memory&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;显示套接字(socket)的内存使用情况  

-p，&nbsp;--processes 显示使用套接字(socket)的进程  

-i，&nbsp;--info 显示&nbsp;TCP内部信息  

-s，&nbsp;--summary 显示套接字(socket)使用概况  

-4，&nbsp;--ipv4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;仅显示IPv4的套接字(sockets)  

-6，&nbsp;--ipv6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;仅显示IPv6的套接字(sockets)  

-0，&nbsp;--packet &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;显示&nbsp;PACKET&nbsp;套接字(socket)  

-t，&nbsp;--tcp 仅显示&nbsp;TCP套接字(sockets)  

-u，&nbsp;--udp 仅显示&nbsp;UCP套接字(sockets)  

-d，&nbsp;--dccp 仅显示&nbsp;DCCP套接字(sockets)  

-w，&nbsp;--raw 仅显示&nbsp;RAW套接字(sockets)  

-x，&nbsp;--unix 仅显示&nbsp;Unix套接字(sockets)  

-f，&nbsp;--family=FAMILY&nbsp;&nbsp;显示&nbsp;FAMILY类型的套接字(sockets)，FAMILY可选，支持&nbsp;&nbsp;unix，&nbsp;inet，&nbsp;inet6，&nbsp;link，&nbsp;netlink  

-A，&nbsp;--query=QUERY，&nbsp;--socket=QUERY  

QUERY&nbsp;:=&nbsp;{all|inet|tcp|udp|raw|unix|packet|netlink}[，QUERY]  

-D，&nbsp;--diag=FILE&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;将原始TCP套接字(sockets)信息转储到文件  

-F，&nbsp;--filter=FILE&nbsp;&nbsp;&nbsp;从文件中都去过滤器信息  

FILTER&nbsp;:=&nbsp;[&nbsp;state&nbsp;TCP-STATE&nbsp;]&nbsp;[&nbsp;EXPRESSION&nbsp;]  

ss(Socket&nbsp;Statistics的缩写)命令可以用来获取&nbsp;socket统计信息，此命令输出的结果类似于&nbsp;netstat输出的内容，但它能显示更多更详细的&nbsp;TCP连接状态的信息，且比&nbsp;netstat&nbsp;更快速高效。它使用了&nbsp;TCP协议栈中&nbsp;tcp\_diag(是一个用于分析统计的模块)，能直接从获得第一手内核信息，这就使得&nbsp;ss命令快捷高效。在没有&nbsp;tcp\_diag，ss也可以正常运行。  

ss是Socket&nbsp;Statistics的缩写。顾名思义，ss命令可以用来获取socket统计信息，它可以显示和netstat类似的内容。但ss的优势在于它能够显示更多更详细的有关TCP和连接状态的信息，而且比netstat更快速更高效。  

当服务器的socket连接数量变得非常大时，无论是使用netstat命令还是直接cat&nbsp;/proc/net/tcp，执行速度都会很慢。可能你不会有切身的感受，但请相信我，当服务器维持的连接达到上万个的时候，使用netstat等于浪费&nbsp;生命，而用ss才是节省时间。  

天下武功唯快不破。ss快的秘诀在于，它利用到了TCP协议栈中tcp\_diag。tcp\_diag是一个用于分析统计的模块，可以获得Linux&nbsp;内核中第一手的信息，这就确保了ss的快捷高效。当然，如果你的系统中没有tcp\_diag，ss也可以正常运行，只是效率会变得稍慢。(但仍然比&nbsp;netstat要快。)  

**实例1：显示TCP连接**  

#&nbsp;ss&nbsp;-t&nbsp;-a  
State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;&nbsp;&nbsp;  
LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;127.0.0.1:smux&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:3690&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
LISTEN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.204:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.0.68:49368&nbsp;&nbsp;&nbsp;  
#  

**实例2：显示&nbsp;Sockets&nbsp;摘要**  

#&nbsp;ss&nbsp;-s  
Total:&nbsp;34&nbsp;(kernel&nbsp;48)  
TCP:&nbsp;&nbsp;&nbsp;4&nbsp;(estab&nbsp;1，&nbsp;closed&nbsp;0，&nbsp;orphaned&nbsp;0，&nbsp;synrecv&nbsp;0，&nbsp;timewait&nbsp;0/0)，&nbsp;ports&nbsp;3  

Transport&nbsp;Total&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IP&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IPv6  
\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;48&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
RAW&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
UDP&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
TCP&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
INET&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
FRAG&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0  

**说明：** 列出当前的established，&nbsp;closed，&nbsp;orphaned&nbsp;and&nbsp;waiting&nbsp;TCP&nbsp;sockets  

**实例3：** 列出所有打开的网络连接端口  

#&nbsp;ss&nbsp;-l  
Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;&nbsp;&nbsp;  
0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;127.0.0.1:smux&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:3690&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*  

**实例4：查看进程使用的socket**  

#&nbsp;ss&nbsp;-pl  
Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;&nbsp;&nbsp;  
0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;127.0.0.1:smux&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;users:(("snmpd"，2716，8))  
0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:3690&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;users:(("svnserve"，3590，3))  
0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:ssh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;users:(("sshd"，2735，3))  

**实例5：找出打开套接字/端口应用程序**  

#&nbsp;ss&nbsp;-lp|grep&nbsp;1935  
0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:1935&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;users:(("fmsedge"，2913，18))  
0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;127.0.0.1:19350&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;users:(("fmsedge"，2913，17))  
#&nbsp;ss&nbsp;-lp|grep&nbsp;3306  
0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:3306&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;users:(("mysqld"，2871，10))  

**实例6：显示所有UDP&nbsp;Sockets**  

#&nbsp;ss&nbsp;-u&nbsp;-a  
State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;&nbsp;&nbsp;  
UNCONN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;127.0.0.1:syslog&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
UNCONN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:snmp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*:\*&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.120.203:39641&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.58.119.119:domain  

**实例7：显示所有状态为established的SMTP连接**  

#&nbsp;ss&nbsp;-o&nbsp;state&nbsp;established&nbsp;'(&nbsp;dport&nbsp;=&nbsp;:smtp&nbsp;or&nbsp;sport&nbsp;=&nbsp;:smtp&nbsp;)'&nbsp;  
Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;&nbsp;&nbsp;  
#  

**实例8：显示所有状态为Established的HTTP连接**  

#&nbsp;ss&nbsp;-o&nbsp;state&nbsp;established&nbsp;'(&nbsp;dport&nbsp;=&nbsp;:http&nbsp;or&nbsp;sport&nbsp;=&nbsp;:http&nbsp;)'&nbsp;  
Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;&nbsp;&nbsp;  
0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;75.126.153.214:2164&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.10.42:http  

**实例9：列举出处于&nbsp;FIN-WAIT-1状态的源端口为&nbsp;80或者&nbsp;443，目标网络为&nbsp;193.233.7/24所有&nbsp;tcp套接字**  

ss&nbsp;-o&nbsp;state&nbsp;fin-wait-1&nbsp;'(&nbsp;sport&nbsp;=&nbsp;:http&nbsp;or&nbsp;sport&nbsp;=&nbsp;:https&nbsp;)'&nbsp;dst&nbsp;193.233.7/24  

**实例10：用TCP&nbsp;状态过滤Sockets:**  

#ss&nbsp;-4&nbsp;state&nbsp;closing&nbsp;  
Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;  
1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11094&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;75.126.153.214:http&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.10.42:4669  

**说明：**  

FILTER-NAME-HERE&nbsp;可以代表以下任何一个：  

established  

syn-sent  

syn-recv  

fin-wait-1  

fin-wait-2  

time-wait  

closed  

close-wait  

last-ack  

listen  

closing  

all&nbsp;:&nbsp;所有以上状态  

connected&nbsp;:&nbsp;除了listen&nbsp;and&nbsp;closed的所有状态  

synchronized&nbsp;:所有已连接的状态除了syn-sent  

bucket&nbsp;:&nbsp;显示状态为maintained&nbsp;as&nbsp;minisockets，如：time-wait和syn-recv.  

big&nbsp;:&nbsp;和bucket相反.  

**实例11：匹配远程地址和端口号**  

#&nbsp;ss&nbsp;dst&nbsp;192.168.119.113  
State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16014&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.113:20229&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16014&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.113:61056&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16014&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.113:61623&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16014&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.113:60924&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16050&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.113:43701&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16073&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.113:32930&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16073&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.113:49318&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16014&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.113:3844&nbsp;&nbsp;&nbsp;&nbsp;  
#&nbsp;ss&nbsp;dst&nbsp;192.168.119.113:http  
State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;&nbsp;&nbsp;  
#&nbsp;ss&nbsp;dst&nbsp;192.168.119.113:3844  
State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16014&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.113:3844  

**实例12：匹配本地地址和端口号**  

#&nbsp;ss&nbsp;src&nbsp;192.168.119.103:16021  
State&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recv-Q&nbsp;Send-Q&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Local&nbsp;Address:Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Peer&nbsp;Address:Port&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.201:63054&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.201:62894&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.201:63055&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.201:2274&nbsp;&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.201:44784&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.201:7233&nbsp;&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:58660&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.201:44822&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.1.206:56737&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.1.206:57487&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.1.206:56736&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.1.206:64652&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.1.206:56586&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.1.206:64653&nbsp;&nbsp;&nbsp;  
ESTAB&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;192.168.119.103:16021&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2.1.206:56587  

**实例13：将本地或者远程端口和一个数比较**  

#&nbsp;ss&nbsp;&nbsp;sport&nbsp;=&nbsp;:http&nbsp;  
#&nbsp;ss&nbsp;&nbsp;dport&nbsp;=&nbsp;:http&nbsp;  
#&nbsp;ss&nbsp;&nbsp;dport&nbsp;\&gt;&nbsp;:1024&nbsp;  
#&nbsp;ss&nbsp;&nbsp;sport&nbsp;\&gt;&nbsp;:1024&nbsp;  
#&nbsp;ss&nbsp;sport&nbsp;\&lt;&nbsp;:32000&nbsp;  
#&nbsp;ss&nbsp;&nbsp;sport&nbsp;eq&nbsp;:22&nbsp;  
#&nbsp;ss&nbsp;&nbsp;dport&nbsp;!=&nbsp;:22&nbsp;  
#&nbsp;ss&nbsp;&nbsp;state&nbsp;connected&nbsp;sport&nbsp;=&nbsp;:http&nbsp;  
#&nbsp;ss&nbsp;\(&nbsp;sport&nbsp;=&nbsp;:http&nbsp;or&nbsp;sport&nbsp;=&nbsp;:https&nbsp;\)&nbsp;  
#&nbsp;ss&nbsp;-o&nbsp;state&nbsp;fin-wait-1&nbsp;\(&nbsp;sport&nbsp;=&nbsp;:http&nbsp;or&nbsp;sport&nbsp;=&nbsp;:https&nbsp;\)&nbsp;dst&nbsp;192.168.1/24  

**说明：**  

ss&nbsp;dport&nbsp;OP&nbsp;PORT&nbsp;远程端口和一个数比较；ss&nbsp;sport&nbsp;OP&nbsp;PORT&nbsp;本地端口和一个数比较.  

**OP&nbsp;可以代表以下任意一个:**  

&lt;=&nbsp;or&nbsp;le&nbsp;:&nbsp;小于或等于端口号  

&gt;=&nbsp;or&nbsp;ge&nbsp;:&nbsp;大于或等于端口号  

==&nbsp;or&nbsp;eq&nbsp;:&nbsp;等于端口号  

!=&nbsp;or&nbsp;ne&nbsp;:&nbsp;不等于端口号  

&lt;&nbsp;or&nbsp;gt&nbsp;:&nbsp;小于端口号  

&gt;&nbsp;or&nbsp;lt&nbsp;:&nbsp;大于端口号  

**实例14：ss&nbsp;和&nbsp;netstat&nbsp;效率对比**  

#&nbsp;time&nbsp;ss&nbsp;&nbsp;&nbsp;  
real&nbsp;&nbsp;&nbsp;&nbsp;0m0.739s  
user&nbsp;&nbsp;&nbsp;&nbsp;0m0.019s  
sys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0m0.013s  
#&nbsp;  
#&nbsp;time&nbsp;netstat&nbsp;-at  
real&nbsp;&nbsp;&nbsp;&nbsp;2m45.907s  
user&nbsp;&nbsp;&nbsp;&nbsp;0m0.063s  
sys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0m0.067s  
**说明：**  

用time&nbsp;命令分别获取通过netstat和ss命令获取程序和概要占用资源所使用的时间.在服务器连接数比较多的时候，netstat的效率完全没法和ss比.  

### [wget,文件下载](http://www.cnblogs.com/peida/archive/2013/03/18/2965369.html)  

**wget&nbsp;[参数]&nbsp;[URL地址]**  

用于从网络上下载资源，没有指定目录，下载资源回默认为当前目录。  

wget虽然功能强大，但是使用起来还是比较简单。  

1)支持断点下传功能；这一点，也是网络蚂蚁和FlashGet当年最大的卖点，现在，Wget也可以使用此功能，那些网络不是太好的用户可以放心了；  

2)同时支持FTP和HTTP下载方式；尽管现在大部分软件可以使用HTTP方式下载，但是，有些时候，仍然需要使用FTP方式下载软件；  

3)支持代理服务器；对安全强度很高的系统而言，一般不会将自己的系统直接暴露在互联网上，所以，支持代理是下载软件必须有的功能；  

4)设置方便简单；可能，习惯图形界面的用户已经不是太习惯命令行了，但是，命令行在设置上其实有更多的优点，最少，鼠标可以少点很多次，也不要担心是否错点鼠标；  

5)程序小，完全免费；程序小可以考虑不计，因为现在的硬盘实在太大了；完全免费就不得不考虑了，即使网络上有很多所谓的免费软件，但是，这些软件的广告却不是我们喜欢的。  

**选项和参数：**  

**启动参数：**  

-V，&nbsp;–version&nbsp;显示wget的版本后退出  

-h，&nbsp;–help&nbsp;打印语法帮助  

-b，&nbsp;–background&nbsp;启动后转入后台执行  

-e，&nbsp;–execute=COMMAND&nbsp;执行\`。wgetrc’格式的命令，wgetrc格式参见/etc/wgetrc或\~/。wgetrc  

**记录和输入文件参数：**  

-o，&nbsp;–output-file=FILE&nbsp;把记录写到FILE文件中  

-a，&nbsp;–append-output=FILE&nbsp;把记录追加到FILE文件中  

-d，&nbsp;–debug&nbsp;打印调试输出  

-q，&nbsp;–quiet&nbsp;安静模式(没有输出)  

-v，&nbsp;–verbose&nbsp;冗长模式(这是缺省设置)  

-nv，&nbsp;–non-verbose&nbsp;关掉冗长模式，但不是安静模式  

-i，&nbsp;–input-file=FILE&nbsp;下载在FILE文件中出现的URLs  

-F，&nbsp;–force-html&nbsp;把输入文件当作HTML格式文件对待  

-B，&nbsp;–base=URL&nbsp;将URL作为在-F&nbsp;-i参数指定的文件中出现的相对链接的前缀  

–sslcertfile=FILE&nbsp;可选客户端证书  

–sslcertkey=KEYFILE&nbsp;可选客户端证书的KEYFILE  

–egd-file=FILE&nbsp;指定EGD&nbsp;socket的文件名  

**下载参数：**  

–bind-address=ADDRESS&nbsp;指定本地使用地址(主机名或IP，当本地有多个IP或名字时使用)  

-t，&nbsp;–tries=NUMBER&nbsp;设定最大尝试链接次数(0&nbsp;表示无限制)。  

-O&nbsp;–output-document=FILE&nbsp;把文档写到FILE文件中  

-nc，&nbsp;–no-clobber&nbsp;不要覆盖存在的文件或使用。#前缀  

-c，&nbsp;–continue&nbsp;接着下载没下载完的文件  

–progress=TYPE&nbsp;设定进程条标记  

-N，&nbsp;–timestamping&nbsp;不要重新下载文件除非比本地文件新  

-S，&nbsp;–server-response&nbsp;打印服务器的回应  

–spider&nbsp;不下载任何东西  

-T，&nbsp;–timeout=SECONDS&nbsp;设定响应超时的秒数  

-w，&nbsp;–wait=SECONDS&nbsp;两次尝试之间间隔SECONDS秒  

–waitretry=SECONDS&nbsp;在重新链接之间等待1…SECONDS秒  

–random-wait&nbsp;在下载之间等待0…2\*WAIT秒  

-Y，&nbsp;–proxy=on/off&nbsp;打开或关闭代理  

-Q，&nbsp;–quota=NUMBER&nbsp;设置下载的容量限制  

–limit-rate=RATE&nbsp;限定下载输率  

**目录参数：**  

-nd&nbsp;–no-directories&nbsp;不创建目录  

-x，&nbsp;–force-directories&nbsp;强制创建目录  

-nH，&nbsp;–no-host-directories&nbsp;不创建主机目录  

-P，&nbsp;–directory-prefix=PREFIX&nbsp;将文件保存到目录&nbsp;PREFIX/…  

–cut-dirs=NUMBER&nbsp;忽略&nbsp;NUMBER层远程目录  

**HTTP&nbsp;选项参数：**  

–http-user=USER&nbsp;设定HTTP用户名为&nbsp;USER。  

–http-passwd=PASS&nbsp;设定http密码为&nbsp;PASS  

-C，&nbsp;–cache=on/off&nbsp;允许/不允许服务器端的数据缓存&nbsp;(一般情况下允许)  

-E，&nbsp;–html-extension&nbsp;将所有text/html文档以。html扩展名保存  

–ignore-length&nbsp;忽略&nbsp;\`Content-Length’头域  

–header=STRING&nbsp;在headers中插入字符串&nbsp;STRING  

–proxy-user=USER&nbsp;设定代理的用户名为&nbsp;USER  

–proxy-passwd=PASS&nbsp;设定代理的密码为&nbsp;PASS  

–referer=URL&nbsp;在HTTP请求中包含&nbsp;\`Referer:&nbsp;URL’头  

-s，&nbsp;–save-headers&nbsp;保存HTTP头到文件  

-U，&nbsp;–user-agent=AGENT&nbsp;设定代理的名称为&nbsp;AGENT而不是&nbsp;Wget/VERSION  

–no-http-keep-alive&nbsp;关闭&nbsp;HTTP活动链接&nbsp;(永远链接)  

–cookies=off&nbsp;不使用&nbsp;cookies  

–load-cookies=FILE&nbsp;在开始会话前从文件&nbsp;FILE中加载cookie  

–save-cookies=FILE&nbsp;在会话结束后将&nbsp;cookies保存到&nbsp;FILE文件中  

**FTP&nbsp;选项参数：**  

-nr，&nbsp;–dont-remove-listing&nbsp;不移走&nbsp;\`。listing’文件  

-g，&nbsp;–glob=on/off&nbsp;打开或关闭文件名的&nbsp;globbing机制  

–passive-ftp&nbsp;使用被动传输模式&nbsp;(缺省值)。  

–active-ftp&nbsp;使用主动传输模式  

–retr-symlinks&nbsp;在递归的时候，将链接指向文件(而不是目录)  

**递归下载参数：**  

-r，&nbsp;–recursive&nbsp;递归下载－－慎用!  

-l，&nbsp;–level=NUMBER&nbsp;最大递归深度&nbsp;(inf&nbsp;或&nbsp;0&nbsp;代表无穷)  

–delete-after&nbsp;在现在完毕后局部删除文件  

-k，&nbsp;–convert-links&nbsp;转换非相对链接为相对链接  

-K，&nbsp;–backup-converted&nbsp;在转换文件X之前，将之备份为&nbsp;X。orig  

-m，&nbsp;–mirror&nbsp;等价于&nbsp;-r&nbsp;-N&nbsp;-l&nbsp;inf&nbsp;-nr  

-p，&nbsp;–page-requisites&nbsp;下载显示HTML文件的所有图片  

**递归下载中的包含和不包含(accept/reject)：**  

-A，&nbsp;–accept=LIST&nbsp;分号分隔的被接受扩展名的列表  

-R，&nbsp;–reject=LIST&nbsp;分号分隔的不被接受的扩展名的列表  

-D，&nbsp;–domains=LIST&nbsp;分号分隔的被接受域的列表  

–exclude-domains=LIST&nbsp;分号分隔的不被接受的域的列表  

–follow-ftp&nbsp;跟踪HTML文档中的FTP链接  

–follow-tags=LIST&nbsp;分号分隔的被跟踪的HTML标签的列表  

-G，&nbsp;–ignore-tags=LIST&nbsp;分号分隔的被忽略的HTML标签的列表  

-H，&nbsp;–span-hosts&nbsp;当递归时转到外部主机  

-L，&nbsp;–relative&nbsp;仅仅跟踪相对链接  

-I，&nbsp;–include-directories=LIST&nbsp;允许目录的列表  

-X，&nbsp;–exclude-directories=LIST&nbsp;不被包含目录的列表  

-np，&nbsp;–no-parent&nbsp;不要追溯到父目录  

wget&nbsp;-S&nbsp;–spider&nbsp;url&nbsp;不下载只显示过程  

Linux系统中的wget是一个下载文件的工具，它用在命令行下。对于Linux用户是必不可少的工具，我们经常要下载一些软件或从远程服务器恢复备份到本地服务器。wget支持HTTP，HTTPS和FTP协议，可以使用HTTP代理。所谓的自动下载是指，wget可以在用户退出系统的之后在后台执行。这意味这你可以登录系统，启动一个wget下载任务，然后退出系统，wget将在后台执行直到任务完成，相对于其它大部分浏览器在下载大量数据时需要用户一直的参与，这省去了极大的麻烦。  

wget&nbsp;可以跟踪HTML页面上的链接依次下载来创建远程服务器的本地版本，完全重建原始站点的目录结构。这又常被称作”递归下载”。在递归下载的时候，wget&nbsp;遵循Robot&nbsp;Exclusion标准(/robots。txt)。&nbsp;wget可以在下载的同时，将链接转换成指向本地文件，以方便离线浏览。  

wget&nbsp;非常稳定，它在带宽很窄的情况下和不稳定网络中有很强的适应性。如果是由于网络的原因下载失败，wget会不断的尝试，直到整个文件下载完毕。如果是服务器打断下载过程，它会再次联到服务器上从停止的地方继续下载。这对从那些限定了链接时间的服务器上下载大文件非常有用。  

**实例1：使用wget下载单个文件**  

wget&nbsp;http://www.minjieren.com/wordpress-3.1-zh\_CN.zip  

以下的例子是从网络下载一个文件并保存在当前目录，在下载的过程中会显示进度条，包含(下载完成百分比，已经下载的字节，当前下载速度，剩余下载时间).  

**实例2：使用wget&nbsp;-O下载并以不同的文件名保存**  

wget&nbsp;-O&nbsp;wordpress.zip&nbsp;http://www.minjieren.com/download.aspx?id=1080  

wget默认会以最后一个符合”/”的后面的字符来命令，对于动态链接的下载通常文件名会不正确.  

错误：下面的例子会下载一个文件并以名称download.aspx?id=1080保存  

wget&nbsp;http://www.minjieren.com/download?id=1  

即使下载的文件是zip格式，它仍然以download.php?id=1080命令.  

正确：为了解决这个问题，我们可以使用参数-O来指定一个文件名：  

wget&nbsp;-O&nbsp;wordpress.zip&nbsp;http://www.minjieren.com/download.aspx?id=1080  

**实例3：使用wget&nbsp;–limit&nbsp;-rate限速下载**  

wget&nbsp;--limit-rate=300k&nbsp;http://www.minjieren.com/wordpress-3.1-zh\_CN.zip  

当你执行wget的时候，它默认会占用全部可能的宽带下载.但是当你准备下载一个大文件，而你还需要下载其它文件时就有必要限速了.  

**实例4：使用wget&nbsp;-c断点续传**  

wget&nbsp;-c&nbsp;http://www.minjieren.com/wordpress-3.1-zh\_CN.zip  

使用wget&nbsp;-c重新启动下载中断的文件，对于我们下载大文件时突然由于网络等原因中断非常有帮助，我们可以继续接着下载而不是重新下载一个文件.需要继续中断的下载时可以使用-c参数.  

**实例5：使用wget&nbsp;-b后台下载**  

wget&nbsp;-b&nbsp;http://www.minjieren.com/wordpress-3.1-zh\_CN.zip  

对于下载非常大的文件的时候，我们可以使用参数-b进行后台下载.  

wget&nbsp;-b&nbsp;http://www.minjieren.com/wordpress-3.1-zh\_CN.zip  

Continuing&nbsp;in&nbsp;background，&nbsp;pid&nbsp;1840.  

Output&nbsp;will&nbsp;be&nbsp;written&nbsp;to&nbsp;\`wget-log'.  

你可以使用以下命令来察看下载进度：  

tail&nbsp;-f&nbsp;wget-log  

**实例6：伪装代理名称下载**  

wget&nbsp;--user-agent="Mozilla/5.0&nbsp;(Windows;&nbsp;U;&nbsp;Windows&nbsp;NT&nbsp;6.1;&nbsp;en-US)&nbsp;AppleWebKit/534.16&nbsp;(KHTML，&nbsp;like&nbsp;Gecko)&nbsp;Chrome/10.0.648.204&nbsp;Safari/534.16"&nbsp;http://www.minjieren.com/wordpress-3.1-zh\_CN.zip  

有些网站能通过根据判断代理名称不是浏览器而拒绝你的下载请求.不过你可以通过–user-agent参数伪装.  

**实例7：使用wget&nbsp;–spider测试下载链接**  

wget&nbsp;--spider&nbsp;URL  

当你打算进行定时下载，你应该在预定时间测试下载链接是否有效.我们可以增加–spider参数进行检查.  

wget&nbsp;--spider&nbsp;URL  

如果下载链接正确，将会显示  

wget&nbsp;--spider&nbsp;URL  

Spider&nbsp;mode&nbsp;enabled.&nbsp;Check&nbsp;if&nbsp;remote&nbsp;file&nbsp;exists.  

HTTP&nbsp;request&nbsp;sent，&nbsp;awaiting&nbsp;response...&nbsp;200&nbsp;OK  

Length:&nbsp;unspecified&nbsp;[text/html]  

Remote&nbsp;file&nbsp;exists&nbsp;and&nbsp;could&nbsp;contain&nbsp;further&nbsp;links，  

but&nbsp;recursion&nbsp;is&nbsp;disabled&nbsp;--&nbsp;not&nbsp;retrieving.  

这保证了下载能在预定的时间进行，但当你给错了一个链接，将会显示如下错误  

wget&nbsp;--spider&nbsp;url  

Spider&nbsp;mode&nbsp;enabled.&nbsp;Check&nbsp;if&nbsp;remote&nbsp;file&nbsp;exists.  

HTTP&nbsp;request&nbsp;sent，&nbsp;awaiting&nbsp;response...&nbsp;404&nbsp;Not&nbsp;Found  

Remote&nbsp;file&nbsp;does&nbsp;not&nbsp;exist&nbsp;--&nbsp;broken&nbsp;link!!!  

你可以在以下几种情况下使用spider参数：  

定时下载之前进行检查  

间隔检测网站是否可用  

检查网站页面的死链接  

**实例8：使用wget&nbsp;–tries增加重试次数**  

wget&nbsp;--tries=40&nbsp;URL  

如果网络有问题或下载一个大文件也有可能失败.wget默认重试20次连接下载文件.如果需要，你可以使用–tries增加重试次数.  

**实例9：使用wget&nbsp;-i下载多个文件**  

wget&nbsp;-i&nbsp;filelist.txt  

首先，保存一份下载链接文件  

cat&nbsp;&gt;&nbsp;filelist.txt  

url1  

url2  

url3  

url4  

接着使用这个文件和参数-i下载  

**实例10：使用wget&nbsp;–mirror镜像网站**  

wget&nbsp;--mirror&nbsp;-p&nbsp;--convert-links&nbsp;-P&nbsp;./LOCAL&nbsp;URL  

下载整个网站到本地.  

–miror:开户镜像下载  

-p:下载所有为了html页面显示正常的文件  

–convert-links:下载后，转换成本地的链接  

-P&nbsp;./LOCAL：保存所有文件和目录到本地指定目录  

**实例11：使用wget&nbsp;–reject过滤指定格式下载**  

wget&nbsp;--reject=gif&nbsp;ur  

下载一个网站，但你不希望下载图片，可以使用以下命令.  

**实例12：使用wget&nbsp;-o把下载信息存入日志文件**  

wget&nbsp;-o&nbsp;download.log&nbsp;URL  

不希望下载信息直接显示在终端而是在一个日志文件，可以使用  

**实例13：使用wget&nbsp;-Q限制总下载文件大小**  

wget&nbsp;-Q5m&nbsp;-i&nbsp;filelist.txt  

当你想要下载的文件超过5M而退出下载，你可以使用.注意：这个参数对单个文件下载不起作用，只能递归下载时才有效.  

**实例14：使用wget&nbsp;-r&nbsp;-A下载指定格式文件**  

wget&nbsp;-r&nbsp;-A.pdf&nbsp;url  

可以在以下情况使用该功能：  

下载一个网站的所有图片  

下载一个网站的所有视频  

下载一个网站的所有PDF文件  

**实例15：使用wget&nbsp;FTP下载**  

wget&nbsp;--ftp-user=USERNAME&nbsp;--ftp-password=PASSWORD&nbsp;url  

可以使用wget来完成ftp链接的下载.  

使用wget匿名ftp下载：  

wget&nbsp;ftp-url  

使用wget用户名和密码认证的ftp下载  

wget&nbsp;--ftp-user=USERNAME&nbsp;--ftp-password=PASSWORD&nbsp;url  

**wget的编译安装**  

#&nbsp;tar&nbsp;zxvf&nbsp;wget-1.9.1.tar.gz  

#&nbsp;cd&nbsp;wget-1.9.1  

#&nbsp;./configure  

#&nbsp;make  

#&nbsp;make&nbsp;install  

### ftp,文件传输  

**\$ ftp hostname**  

网络文件传输及远程操作。ftp : file transfer program。  

ftp命令：  

cd [dirname]  进入远程机的目录  

lcd [dirname] 设置本地机的目录  

dir/ls        显示远程的目录文件  

bin           以二进制方式进行传输  

asc           以文本文件方式进行传输  

get/mget      从远程机取一个或多个文件  

put/mput      向远程机送一个或多个文件  

prompt        打开或关闭多个文件传送时的交互提示  

close         关闭与远程机的连接  

quit          退出ftp  

!/exit ftp登陆状态下，!表示暂时退出ftp状态回到本地目录，exit表示返回ftp状态  

### VSFTP服务-启动、停止  

即时启动： /etc/init.d/vsftpd start  

即时停止： /etc/init.d/vsftpd stop  

开机默认VSFTP服务自动启动:  

方法一:(常用\方便)  

[root@localhost etc]# chkconfig --list|grep vsftpd ( 查看情况)  

vsftpd          0:off   1:off   2:off   3:off   4:off   5:off   6:off  

[root@localhost etc]# chkconfig vsftpd on  (执行ON设置)  

或者:方法二:  

修改文件 /etc/rc.local ， 把行/usr/local/sbin/vsftpd &amp; 插入文件中，以实现开机自动启动.  

### 防火墙-启动、关闭  

永久打开或则关闭  

chkconfig iptables on  

chkconfig iptables off  

即时生效：重启后还原  

service iptables start  

service iptables stop  

或者：  

/etc/init.d/iptables start  

/etc/init.d/iptables stop  

## 十、日期和时间,计划任务  

### date:显示日期  

\$ date  

\$ date +%Y%m%d%H%M%S 得到的结果是20150428111830  

\$ date "+%Y-%m-%d，%H:%M:%S"  

2015-04-28，11:17:52  

**date [-u] [-d datestr] [-s datestr] [--utc] [--universal] [--date=datestr] [--set=datestr] [--help] [--version] [+FORMAT][MMDDhhmm[[CC]YY][.ss]]**  

-d&lt;字符串&gt;&nbsp;　显示字符串所指的日期与时间。字符串前后必须加上双引号。  

-s&lt;字符串&gt;&nbsp;　根据字符串来设置日期与时间。字符串前后必须加上双引号。  

-u&nbsp;　显示GMT。  

**1.显示时间**  
date命令可以按照指定格式显示日期，只键入date则以默认格式显示当前时间。  
如果需要以指定的格式显示日期，可以**使用“+”开头的字符串指定其格式**，详细格式如下：  

%n : 下一行  
%t : 跳格  
%H : 小时(00-23)  
%I : 小时(01-12)  
%k : 小时(0-23)  
%l : 小时(1-12)  
%M : 分钟(00-59)  
%p : 显示本地 AM 或 PM  
%r : 直接显示时间 (12 小时制，格式为 hh:mm:ss [AP]M)  
%s : 从 1970 年 1 月 1 日 00:00:00 UTC 到目前为止的秒数  
%S : 秒(00-60)  
%T : 直接显示时间 (24 小时制)  
%X : 相当于 %H:%M:%S  
%Z : 显示时区  
%a : 星期几 (Sun-Sat)  
%A : 星期几 (Sunday-Saturday)  
%b : 月份 (Jan-Dec)  
%B : 月份 (January-December)  
%c : 直接显示日期与时间  
%d : 日 (01-31)  
%D : 直接显示日期 (mm/dd/yy)  
%h : 同 %b  
%j : 一年中的第几天 (001-366)  
%m : 月份 (01-12)  
%U : 一年中的第几周 (00-53) (以 Sunday 为一周的第一天的情形)  
%w : 一周中的第几天 (0-6)  
%W : 一年中的第几周 (00-53) (以 Monday 为一周的第一天的情形)  
%x : 直接显示日期 (mm/dd/yy)  
%y : 年份的最后两位数字 (00.99)  
%Y : 完整年份 (0000-9999)  

上述格式不必全都记住，只需要掌握几个常用的即可。例如%Y表示年，%m表示月，%d表示日，%H表示小时，%M表示分钟，%S表示秒，%s表示从 1970 年 1 月 1 日 00:00:00 UTC 到目前为止的秒数，相当于time函数，%w表示一周中的第几天。实例见下：  

![](images/312ff41b098ec20ca66afc562731992db18a7f9503efe593b93e05bc02129d0b.jpg)  

，**以”+”号开头**，\$ date "**+**%Y-%m-%d，%H:%M:%S"  
如果要显示的时间不是当前时间，而是经过运算的时间，则可以用-d选项。例如显示三年前的时间：  

![](images/8624803c747a85764451ae13c436f27d7d3214e085dbd3b2c9660a1ab44927ec.jpg)  

看到这个命令我很受伤，过去的时间再也回不去了，只能用命令看看。显示三个月后的时间：  

![](images/bb609d8237445854604b85cc05ed7df2579c878dc58d10c410e16b087692a73b.jpg)  

显示十天后的时间：  

![](images/b4904d09445d59f3941c7f17973232c94f64739edec73fee322528ca3ae45502.jpg)  

有时候需要获取当前时间距离1970年0时0分0秒所经历的秒数，保存在变量中：  

![](images/039384ec45477e2c0e47f899893480d2d14b69fd600c4d78c4bdc43bbefcbaac.jpg)  

**2.设置时间**  
用-s选项可以设置系统时间：  

![](images/2331c85beb7c99eb15fc19674b57b7b70f1e9ebed38aab2499c313bf9844cb43.jpg)  

方式多种多样，任你选：  

![](images/da2009904a0458af6fe591a1facfd4ed57a8850c6413bb1d275b838b5ee80597.jpg)  

你要足够相信date的智能。  

date&nbsp;-s&nbsp;//设置当前时间，只有root权限才能设置，其他只能查看。  

date&nbsp;-s&nbsp;20080523&nbsp;//设置成20080523，这样会把具体时间设置成空00:00:00  

date&nbsp;-s&nbsp;01:01:01&nbsp;//设置具体时间，不会对日期做更改  

date&nbsp;-s&nbsp;“01:01:01&nbsp;2008-05-23″&nbsp;//这样可以设置全部时间  

date&nbsp;-s&nbsp;“01:01:01&nbsp;20080523″&nbsp;//这样可以设置全部时间  

date&nbsp;-s&nbsp;“2008-05-23&nbsp;01:01:01″&nbsp;//这样可以设置全部时间  

date&nbsp;-s&nbsp;“20080523&nbsp;01:01:01″&nbsp;//这样可以设置全部时间  

**3.加减：**  

date&nbsp;+%Y%m%d&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//显示前天年月日  

date&nbsp;+%Y%m%d&nbsp;--date="+1&nbsp;day"&nbsp;&nbsp;//显示前一天的日期  

date&nbsp;+%Y%m%d&nbsp;--date="-1&nbsp;day"&nbsp;&nbsp;//显示后一天的日期  

date&nbsp;+%Y%m%d&nbsp;--date="-1&nbsp;month"&nbsp;&nbsp;//显示上一月的日期  

date&nbsp;+%Y%m%d&nbsp;--date="+1&nbsp;month"&nbsp;&nbsp;//显示下一月的日期  

date&nbsp;+%Y%m%d&nbsp;--date="-1&nbsp;year"&nbsp;&nbsp;//显示前一年的日期  

date&nbsp;+%Y%m%d&nbsp;--date="+1&nbsp;year"&nbsp;&nbsp;//显示下一年的日期  

**实例1：显示当前时间**  

#&nbsp;date  

2012年&nbsp;12月&nbsp;08日&nbsp;星期六&nbsp;08:31:35&nbsp;CST  

#&nbsp;date&nbsp;'+%c'  

2012年12月08日&nbsp;星期六&nbsp;08时34分44秒  

#&nbsp;date&nbsp;'+%D'  

12/08/12#&nbsp;date&nbsp;'+%x'  

2012年12月08日  

#&nbsp;date&nbsp;'+%T'  

08:35:36#&nbsp;date&nbsp;'+%X'  

08时35分54秒  

**实例2：显示日期和设定时间**  

#&nbsp;date&nbsp;'+%c'  

2012年12月08日&nbsp;星期六&nbsp;08时41分37秒  

#&nbsp;date&nbsp;--date&nbsp;08:42:00  

2012年&nbsp;12月&nbsp;08日&nbsp;星期六&nbsp;08:42:00&nbsp;CST  

#&nbsp;date&nbsp;'+%c'&nbsp;--date&nbsp;08:45:00  

2012年12月08日&nbsp;星期六&nbsp;08时45分00秒  

**实例3：date&nbsp;-d参数使用**  

#&nbsp;date&nbsp;-d&nbsp;"nov&nbsp;22"  

2012年&nbsp;11月&nbsp;22日&nbsp;星期四&nbsp;00:00:00&nbsp;CST  

#&nbsp;date&nbsp;-d&nbsp;'2&nbsp;weeks'  

2012年&nbsp;12月&nbsp;22日&nbsp;星期六&nbsp;08:50:21&nbsp;CST  

#&nbsp;date&nbsp;-d&nbsp;'next&nbsp;monday'  

2012年&nbsp;12月&nbsp;10日&nbsp;星期一&nbsp;00:00:00&nbsp;CST  

#&nbsp;&nbsp;date&nbsp;-d&nbsp;next-day&nbsp;+%Y%m%d  

20121209#&nbsp;date&nbsp;-d&nbsp;tomorrow&nbsp;+%Y%m%d  

20121209#&nbsp;date&nbsp;-d&nbsp;last-day&nbsp;+%Y%m%d  

20121207#&nbsp;date&nbsp;-d&nbsp;yesterday&nbsp;+%Y%m%d  

20121207#&nbsp;date&nbsp;-d&nbsp;last-month&nbsp;+%Y%m  

201211#&nbsp;date&nbsp;-d&nbsp;next-month&nbsp;+%Y%m  

201301#&nbsp;date&nbsp;-d&nbsp;'30&nbsp;days&nbsp;ago'  

2012年&nbsp;11月&nbsp;08日&nbsp;星期四&nbsp;08:51:37&nbsp;CST  

#&nbsp;date&nbsp;-d&nbsp;'-100&nbsp;days'  

2012年&nbsp;08月&nbsp;30日&nbsp;星期四&nbsp;08:52:03&nbsp;CST  

#&nbsp;&nbsp;date&nbsp;-d&nbsp;'dec&nbsp;14&nbsp;-2&nbsp;weeks'  

2012年&nbsp;11月&nbsp;30日&nbsp;星期五&nbsp;00:00:00&nbsp;CST  

#&nbsp;date&nbsp;-d&nbsp;'50&nbsp;days'  

2013年&nbsp;01月&nbsp;27日&nbsp;星期日&nbsp;08:52:27&nbsp;CST  

date&nbsp;命令的另一个扩展是&nbsp;-d&nbsp;选项，该选项非常有用。使用这个功能强大的选项，通过将日期作为引号括起来的参数提供，您可以快速地查明一个特定的日期。-d&nbsp;选项还可以告诉您，相对于当前日期若干天的究竟是哪一天，从现在开始的若干天或若干星期以后，或者以前(过去)。通过将这个相对偏移使用引号括起来，作为&nbsp;-d&nbsp;选项的参数，就可以完成这项任务。  

**具体说明如下：**  

date&nbsp;-d&nbsp;"nov&nbsp;22"&nbsp;&nbsp;今年的&nbsp;11&nbsp;月&nbsp;22&nbsp;日是星期三  

date&nbsp;-d&nbsp;'2&nbsp;weeks'&nbsp;2周后的日期  

date&nbsp;-d&nbsp;'next&nbsp;monday'&nbsp;(下周一的日期)  

date&nbsp;-d&nbsp;next-day&nbsp;+%Y%m%d(明天的日期)或者：date&nbsp;-d&nbsp;tomorrow&nbsp;+%Y%m%d  

date&nbsp;-d&nbsp;last-day&nbsp;+%Y%m%d(昨天的日期)&nbsp;或者：date&nbsp;-d&nbsp;yesterday&nbsp;+%Y%m%d  

date&nbsp;-d&nbsp;last-month&nbsp;+%Y%m(上个月是几月)  

date&nbsp;-d&nbsp;next-month&nbsp;+%Y%m(下个月是几月)  

使用&nbsp;ago&nbsp;指令，您可以得到过去的日期：  

date&nbsp;-d&nbsp;'30&nbsp;days&nbsp;ago'&nbsp;(30天前的日期)  

使用负数以得到相反的日期：  

date&nbsp;-d&nbsp;'dec&nbsp;14&nbsp;-2&nbsp;weeks'&nbsp;(相对:dec&nbsp;14这个日期的两周前的日期)  

date&nbsp;-d&nbsp;'-100&nbsp;days'&nbsp;(100天以前的日期)  

date&nbsp;-d&nbsp;'50&nbsp;days'(50天后的日期)  

**实例4：显示月份和日数**  

#&nbsp;date&nbsp;&nbsp;'+%B&nbsp;%d'  

十二月&nbsp;08#  

**实例5：显示时间后跳行，再显示目前日期**  

#&nbsp;date&nbsp;'+%T%n%D'  

09:00:30  

12/08/12#  

### cal:显示日历  

\$ cal 1998  

**cal [options] [month] year**  

显示某年内指定的日历。  

cal命令可以用来显示公历(阳历)日历。公历是现在国际通用的历法，又称格列历，通称阳历。“阳历”又名“太阳历”，系以地球绕行太阳一周为一年，为西方各国所通用，故又名“西历”。  

选项和参数：  

-1&nbsp;显示一个月的月历  

-3&nbsp;显示系统前一个月，当前月，下一个月的月历  

-s&nbsp;&nbsp;显示星期天为一个星期的第一天，默认的格式  

-m&nbsp;显示星期一为一个星期的第一天  
-j&nbsp;&nbsp;显示在当年中的第几天(一年日期按天算，从1月1号算起，默认显示当前月在一年中的天数)  
-y&nbsp;&nbsp;显示当前年份的日历  

**实例1：显示当前月份日历**  

#&nbsp;cal  

十二月&nbsp;2012  

日&nbsp;一&nbsp;二&nbsp;三&nbsp;四&nbsp;五&nbsp;六  

1  

2&nbsp;&nbsp;3&nbsp;&nbsp;4&nbsp;&nbsp;5&nbsp;&nbsp;6&nbsp;&nbsp;7&nbsp;&nbsp;8  

9&nbsp;10&nbsp;11&nbsp;12&nbsp;13&nbsp;14&nbsp;15  

16&nbsp;17&nbsp;18&nbsp;19&nbsp;20&nbsp;21&nbsp;22  

23&nbsp;24&nbsp;25&nbsp;26&nbsp;27&nbsp;28&nbsp;29  

30&nbsp;31#  

**实例2：显示指定月份的日历**  

#&nbsp;cal&nbsp;9&nbsp;2012  

九月&nbsp;2012  

日&nbsp;一&nbsp;二&nbsp;三&nbsp;四&nbsp;五&nbsp;六  

1  

2&nbsp;&nbsp;3&nbsp;&nbsp;4&nbsp;&nbsp;5&nbsp;&nbsp;6&nbsp;&nbsp;7&nbsp;&nbsp;8  

9&nbsp;10&nbsp;11&nbsp;12&nbsp;13&nbsp;14&nbsp;15  

16&nbsp;17&nbsp;18&nbsp;19&nbsp;20&nbsp;21&nbsp;22  

23&nbsp;24&nbsp;25&nbsp;26&nbsp;27&nbsp;28&nbsp;29  

30  

**实例3：显示2013年日历**  

#&nbsp;cal&nbsp;-y&nbsp;2013  

2013  

January               February               March  

Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa  

1  2  3  4  5                  1  2                  1  2  

6  7  8  9 10 11 12   3  4  5  6  7  8  9   3  4  5  6  7  8  9  

13 14 15 16 17 18 19  10 11 12 13 14 15 16  10 11 12 13 14 15 16  

20 21 22 23 24 25 26  17 18 19 20 21 22 23  17 18 19 20 21 22 23  

27 28 29 30 31        24 25 26 27 28        24 25 26 27 28 29 30  

31  

April                  May                   June  

Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa  Su Mo Tu We Th Fr Sa  

1  2  3  4  5  6            1  2  3  4                     1  

7  8  9 10 11 12 13   5  6  7  8  9 10 11   2  3  4  5  6  7  8  

14 15 16 17 18 19 20  12 13 14 15 16 17 18   9 10 11 12 13 14 15  

21 22 23 24 25 26 27  19 20 21 22 23 24 25  16 17 18 19 20 21 22  

28 29 30              26 27 28 29 30 31     23 24 25 26 27 28 29  

30  

……  

**实例4：显示自1月1日的天数**  

#&nbsp;cal&nbsp;-j  

十二月&nbsp;2012  

日&nbsp;&nbsp;&nbsp;一&nbsp;&nbsp;&nbsp;二&nbsp;&nbsp;&nbsp;三&nbsp;&nbsp;&nbsp;四&nbsp;&nbsp;&nbsp;五&nbsp;&nbsp;&nbsp;六  

336  

337&nbsp;338&nbsp;339&nbsp;340&nbsp;341&nbsp;342&nbsp;343  

344&nbsp;345&nbsp;346&nbsp;347&nbsp;348&nbsp;349&nbsp;350  

351&nbsp;352&nbsp;353&nbsp;354&nbsp;355&nbsp;356&nbsp;357  

358&nbsp;359&nbsp;360&nbsp;361&nbsp;362&nbsp;363&nbsp;364  

365&nbsp;366#  

**实例5：星期一显示在第一列**  

#&nbsp;cal&nbsp;-m  

十二月&nbsp;2012  

一&nbsp;二&nbsp;三&nbsp;四&nbsp;五&nbsp;六&nbsp;日  

1&nbsp;&nbsp;2  

3&nbsp;&nbsp;4&nbsp;&nbsp;5&nbsp;&nbsp;6&nbsp;&nbsp;7&nbsp;&nbsp;8&nbsp;&nbsp;9  

10&nbsp;11&nbsp;12&nbsp;13&nbsp;14&nbsp;15&nbsp;16  

17&nbsp;18&nbsp;19&nbsp;20&nbsp;21&nbsp;22&nbsp;23  

24&nbsp;25&nbsp;26&nbsp;27&nbsp;28&nbsp;29&nbsp;30  

31#  

### [at](http://www.cnblogs.com/peida/archive/2013/01/05/2846152.html),计划任务  

**at -V [-q queue] [-f file] [-mldbv] TIME**  

选项和参数:  

-V:印出版本编号  

-c 打印任务的内容到标准输出  

-q:使用指定的伫列(Queue)来储存，at 的资料是存放在所谓的queue 中，使用者可以同时使用多个queue，而queue 的编号为a，b，c... z 以及A，B，... Z共52 个  

-m:即使程序/指令执行完成后没有输出结果， 也要寄封信给使用者  

-f file:读入预先写好的命令档.使用者不一定要使用交谈模式来输入，可以先将所有的指定先写入文件后再一次读入  

-l:列出所有的指定(使用者也可以直接使用atq 而不用at -l)  

-d:删除指定(使用者也可以直接使用atrm 而不用at -d)  

-t&lt;时间参数&gt; 以时间参数的形式提交要运行的任务  

-v:列出所有已经完成但尚未删除的指定  

at可以让使用者指定在TIME这个特定时刻执行某个程序或指令，TIME 的格式是HH:MM 其中的HH为小时，MM为分钟，甚至你也可以指定am/pm/midnight/noon/teatime(就是下午4点钟)等口语词。  

如果想要指定超过一天内的时间，则可以用MMDDYY 或者MM/DD/YY 的格式，其中MM 是分钟，DD 是第几日，YY 是指年份。另外，使用者甚至也可以使用像是now+时间间隔来弹性指定时间，其中的时间间隔可以是minutes/hours/ days/weeks。另外，使用者也可指定today或tomorrow来表示今天或明天。当指定了时间并按下enter之后，at会进入交谈模式并要求输入指令或程序，当你输入完后按下ctrl+D 即可完成所有动作，至于执行的结果将会寄回你的帐号中。  

在一个指定的时间执行一个指定任务，只能执行一次，且需要开启atd进程。  

可以使用ps -ef | grep atd查看， 开启用/etc/init.d/atd start or restart； 开机即启动则需要运行 chkconfig --level 2345 atd on。  

例子:  

at 5pm + 3 days /bin/ls，三天后的下午5 点锺执行/bin/ls  

at 5pm + 2 weeks /bin/ls，三个星期后的下午5 点锺执行/bin/ls  

at 17:20 tomorrow /bin/date，明天的17:20 执行/bin/date  

at 23:59 12/31/1999 echo the end of world !，1999 年的最后一天的最后一分钟印出the end of world !  

at允许使用一套相当复杂的指定时间的方法。他能够接受在当天的hh:mm(小时:分钟)式的时间指定。假如该时间已过去，那么就放在第二天执行。当然也能够使用midnight(深夜)，noon(中午)，teatime(饮茶时间，一般是下午4点)等比较模糊的&nbsp;词语来指定时间。用户还能够采用12小时计时制，即在时间后面加上AM(上午)或PM(下午)来说明是上午还是下午。&nbsp;也能够指定命令执行的具体日期，指定格式为month&nbsp;day(月&nbsp;日)或mm/dd/yy(月/日/年)或dd。mm。yy(日。月。年)。指定的日期必须跟在指定时间的后面。&nbsp;上面介绍的都是绝对计时法，其实还能够使用相对计时法，这对于安排不久就要执行的命令是很有好处的。指定格式为：now&nbsp;+&nbsp;count&nbsp;time-units&nbsp;，now就是当前时间，time-units是时间单位，这里能够是minutes(分钟)、hours(小时)、days(天)、weeks(星期)。count是时间的数量，究竟是几天，还是几小时，等等。&nbsp;更有一种计时方法就是直接使用today(今天)、tomorrow(明天)来指定完成命令的时间。  

TIME：时间格式，这里可以定义出什么时候要进行&nbsp;at&nbsp;这项任务的时间，格式有：  

HH:MM  

ex&gt;&nbsp;04:00  

在今日的&nbsp;HH:MM&nbsp;时刻进行，若该时刻已超过，则明天的&nbsp;HH:MM&nbsp;进行此任务。  

HH:MM&nbsp;YYYY-MM-DD  

ex&gt;&nbsp;04:00&nbsp;2009-03-17  

强制规定在某年某月的某一天的特殊时刻进行该项任务  

HH:MM[am|pm]&nbsp;[Month]&nbsp;[Date]  

ex&gt;&nbsp;04pm&nbsp;March&nbsp;17  

也是一样，强制在某年某月某日的某时刻进行该项任务  

HH:MM[am|pm]&nbsp;+&nbsp;number&nbsp;[minutes|hours|days|weeks]  

ex&gt;&nbsp;now&nbsp;+&nbsp;5&nbsp;minutes  

ex&gt;&nbsp;04pm&nbsp;+&nbsp;3&nbsp;days  

就是说，在某个时间点再加几个时间后才进行该项任务。  

**4．使用实例：**  

**实例1：三天后的下午&nbsp;5&nbsp;点锺执行&nbsp;/bin/ls**  

#&nbsp;at&nbsp;5pm+3&nbsp;days  

at&gt;&nbsp;/bin/ls  

at&gt;&nbsp;<eot>  

job&nbsp;7&nbsp;at&nbsp;2013-01-08&nbsp;17:00  

**实例2：明天17点钟，输出时间到指定文件内**  

#&nbsp;at&nbsp;17:20&nbsp;tomorrow  

at&gt;&nbsp;date&nbsp;&gt;/root/2013。log  

at&gt;&nbsp;<eot>  

job&nbsp;8&nbsp;at&nbsp;2013-01-06&nbsp;17:20  

**实例3：计划任务设定后，在没有执行之前我们可以用atq命令来查看系统没有执行工作任务**  

#&nbsp;atq  

8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-01-06&nbsp;17:20&nbsp;a&nbsp;root  

7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-01-08&nbsp;17:00&nbsp;a&nbsp;root  

**实例4：删除已经设置的任务**  

#&nbsp;atq  

8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-01-06&nbsp;17:20&nbsp;a&nbsp;root  

7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-01-08&nbsp;17:00&nbsp;a&nbsp;root  

#&nbsp;atrm&nbsp;7  

#&nbsp;atq  

8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2013-01-06&nbsp;17:20&nbsp;a&nbsp;root  

**实例5：显示已经设置的任务内容**  

#&nbsp;at&nbsp;-c&nbsp;8  

#!/bin/sh  

#&nbsp;atrun&nbsp;uid=0&nbsp;gid=0  

#&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;root&nbsp;0  

umask&nbsp;22此处省略n个字符  

date&nbsp;&gt;/root/2013。log  

#  

**实例6：**  

**5.atd&nbsp;的启动与&nbsp;at&nbsp;运行的方式：**  

**5.1&nbsp;atd&nbsp;的启动**  

要使用一次性计划任务时，我们的&nbsp;Linux&nbsp;系统上面必须要有负责这个计划任务的服务，那就是&nbsp;atd&nbsp;服务。&nbsp;不过并非所有的&nbsp;Linux&nbsp;destributions&nbsp;都默认会把他打开的，所以，某些时刻我们需要手动将atd&nbsp;服务激活才行。&nbsp;激活的方法很简单，就是这样：  

[root@localhost&nbsp;/]#&nbsp;/etc/init.d/atd&nbsp;start  

[root@localhost&nbsp;/]#&nbsp;/etc/init.d/atd  

用法：/etc/init.d/atd&nbsp;{start|stop|restart|condrestart|status}  

[root@localhost&nbsp;/]#&nbsp;/etc/init.d/atd&nbsp;stop  

停止&nbsp;atd：[确定]  

[root@localhost&nbsp;/]#&nbsp;ps&nbsp;-ef|grep&nbsp;atd  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;25062&nbsp;24951&nbsp;&nbsp;0&nbsp;14:53&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;atd  

[root@localhost&nbsp;/]#&nbsp;/etc/init.d/atd&nbsp;start  

[确定]td：[确定]  

[root@localhost&nbsp;/]#&nbsp;ps&nbsp;-ef|grep&nbsp;atd  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;25068&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1&nbsp;&nbsp;0&nbsp;14:53&nbsp;?&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;/usr/sbin/atd  

root&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;25071&nbsp;24951&nbsp;&nbsp;0&nbsp;14:53&nbsp;pts/0&nbsp;&nbsp;&nbsp;&nbsp;00:00:00&nbsp;grep&nbsp;atd  

[root@localhost&nbsp;/]#&nbsp;/etc/init.d/atd&nbsp;restart  

停止&nbsp;atd：[确定]  

[确定]td：[确定]  

/etc/init.d/atd&nbsp;start&nbsp;没有启动的时候，直接启动atd服务  

/etc/init.d/atd&nbsp;restart&nbsp;服务已经启动后，重启&nbsp;atd&nbsp;服务  

**备注：配置一下启动时就启动这个服务，免得每次重新启动都得再来一次**  

[root@localhost&nbsp;/]#&nbsp;chkconfig&nbsp;atd&nbsp;on  

[root@localhost&nbsp;/]#  

**5.2&nbsp;at&nbsp;的运行方式**  

既然是计划任务，那么应该会有任务执行的方式，并且将这些任务排进行程表中。那么产生计划任务的方式是怎么进行的?&nbsp;事实上，我们使用&nbsp;at&nbsp;这个命令来产生所要运行的计划任务，并将这个计划任务以文字档的方式写入&nbsp;/var/spool/at/&nbsp;目录内，该工作便能等待&nbsp;atd&nbsp;这个服务的取用与运行了。就这么简单。  

不过，并不是所有的人都可以进行&nbsp;at&nbsp;计划任务。为什么?&nbsp;因为系统安全的原因。很多主机被所谓的攻击破解后，最常发现的就是他们的系统当中多了很多的黑客程序，&nbsp;这些程序非常可能运用一些计划任务来运行或搜集你的系统运行信息，并定时的发送给黑客。&nbsp;所以，除非是你认可的帐号，否则先不要让他们使用&nbsp;at&nbsp;命令。那怎么达到使用&nbsp;at&nbsp;的可控呢?  

我们可以利用&nbsp;/etc/at。allow&nbsp;与&nbsp;/etc/at。deny&nbsp;这两个文件来进行&nbsp;at&nbsp;的使用限制。加上这两个文件后，&nbsp;at&nbsp;的工作情况是这样的：  

先找寻&nbsp;/etc/at。allow&nbsp;这个文件，写在这个文件中的使用者才能使用&nbsp;at&nbsp;，没有在这个文件中的使用者则不能使用&nbsp;at&nbsp;(即使没有写在&nbsp;at。deny&nbsp;当中);  

如果&nbsp;/etc/at。allow&nbsp;不存在，就寻找&nbsp;/etc/at。deny&nbsp;这个文件，若写在这个&nbsp;at。deny&nbsp;的使用者则不能使用&nbsp;at&nbsp;，而没有在这个&nbsp;at。deny&nbsp;文件中的使用者，就可以使用&nbsp;at&nbsp;命令了。  

如果两个文件都不存在，那么只有&nbsp;root&nbsp;可以使用&nbsp;at&nbsp;这个命令。  

透过这个说明，我们知道&nbsp;/etc/at。allow&nbsp;是管理较为严格的方式，而&nbsp;/etc/at。deny&nbsp;则较为松散&nbsp;(因为帐号没有在该文件中，就能够运行&nbsp;at&nbsp;了)。在一般的&nbsp;destributions&nbsp;当中，由于假设系统上的所有用户都是可信任的，&nbsp;因此系统通常会保留一个空的&nbsp;/etc/at。deny&nbsp;文件，意思是允许所有人使用&nbsp;at&nbsp;命令的意思&nbsp;(您可以自行检查一下该文件)。&nbsp;不过，万一你不希望有某些使用者使用&nbsp;at&nbsp;的话，将那个使用者的帐号写入&nbsp;/etc/at。deny&nbsp;即可！&nbsp;一个帐号写一行。  

### sleep,将目前动作延迟一段时间  

date; sleep 1m; date  

**sleep number [smhd]**  

sleep可以用来将目前动作延迟一段时间。  

参数：  

number:时间长度，后面可接s/m/h/d，s为秒，m为分钟，h为小时，d为日数。  

例: 显示目前时间后延迟1 分钟，之后再次显示时间:  

date; sleep 1m; date  

### time,量测特定指令执行时所需消耗的时间及系统资源  

**\$ time make**  

**\$ time ps -aux**  

**time [options] COMMAND [arguments]**  

time 指令的用途，在于**量测特定指令执行时所需消耗的时间及系统资源**等资讯。例如CPU 时间，记忆体，输入输出等等。需要特别注意的是，部分资讯在Linux 上显示不出来。这是因为在Linux 上部分资源的分配函式与time 指令所预设的方式并不相同，以致于time 指令无法取得这些资料。  

选项和参数:  

-o or --output=FILE，设定结果输出档。这个选项会将time 的输出写入所指定的文件中。如果文件已经存在，系统将覆写其内容。  

-a or --append，配合-o 使用，会将结果写到文件的末端，而不会覆盖掉原来的内容。  

-f FORMAT or --format=FORMAT，以FORMAT 字串设定显示方式。当这个选项没有被设定的时候，会用系统预设的格式。不过你可以用环境变数time 来设定这个格式，如此一来就不必每次登入系统都要设定一次。  

一般设定上，你可以用\t表示跳栏，或者是用\n表示换行。每一项资料要用%做为前导。如果要在字串中使用百分比符号，就用%%。  

-p or -portability，这个选项会自动把显示格式设定成为如下：  

real %e  

user %U  

sys %S  

这么做的目的是为了与POSIX 规格相容。  

-v or -verbose，这个选项会把所有程序中用到的资源通通列出来，不但如一般英文语句，还有说明。对不想花时间去熟习格式设定或是刚刚开始接触这个指令的人相当有用。  

time 指令可以显示的资源有四大项，分别是：  

Time resources  

Memory resources  

IO resources  

Command info  

详细的内容如下：  

Time Resources  

E 执行指令所花费的时间，格式是：[hour]:minute:second。请注意这个数字并不代表实际的CPU 时间。  

e 执行指令所花费的时间，单位是秒。请注意这个数字并不代表实际的CPU 时间。  

S 指令执行时在核心模式(kernel mode)所花费的时间，单位是秒。  

U 指令执行时在使用者模式(user mode)所花费的时间，单位是秒。  

P 执行指令时CPU 的占用比例。其实这个数字就是核心模式加上使用者模式的CPU 时间除以总时间。  

Memory Resources  

M 执行时所占用的实体记忆体的最大值。单位是KB  

t 执行时所占用的实体记忆体的平均值，单位是KB  

K 执行程序所占用的记忆体总量(stack+data+text)的平均大小，单位是KB  

D 执行程序的自有资料区(unshared data area)的平均大小，单位是KB  

p 执行程序的自有堆叠(unshared stack)的平均大小，单位是KB  

X 执行程序间共享内容(shared text)的平均值，单位是KB  

Z 系统记忆体页的大小，单位是byte。对同一个系统来说这是个常数  

IO Resources  

F 此程序的主要记忆体页错误发生次数。所谓的主要记忆体页错误是指某一记忆体页已经置换到置换档(swap  

file)中，而且已经分配给其他程序。此时该页的内容必须从置换档里再读出来。  

R 此程序的次要记忆体页错误发生次数。所谓的次要记忆体页错误是指某一记忆体页虽然已经置换到置换档中，  

但尚未分配给其他程序。此时该页的内容并未被破坏，不必从置换档里读出来  

W 此程序被交换到置换档的次数  

c 此程序被强迫中断(像是分配到的CPU 时间耗尽)的次数  

w 此程序自愿中断(像是在等待某一个I/O 执行完毕，像是磁碟读取等等)的次数  

I 此程序所输入的文件数  

O 此程序所输出的文件数  

r 此程序所收到的Socket Message  

s 此程序所送出的Socket Message  

k 此程序所收到的信号( Signal )数量  

Command Info  

C 执行时的参数以及指令名称  

x 指令的结束代码( Exit Status )  

例子：  

利用下面的指令  

\$ time -v ps -aux  

我们可以获得执行ps -aux 的结果和所花费的系统资源。  

## 十一、系统相关  

### uname,查看系统基本信息  

**uname [options]…**  
-a， --all 按照如下次序输出所有信息。其中若 -p 和 -i 的探测结果不可知则被省略：  
-s， --kernel-name 输出内核名称  
-n， --nodename 输出网络节点上的主机名  
-r， --kernel-release 输出内核发行版  
-v， --kernel-version 输出内核版本  
-m， --machine 输出主机的硬件架构名称  
-p， --processor 输出处理器类型或“unkown”  
-i， --hardware-platform 输出硬件平台或“unknown”  
-o， --operating-system 输出操作系统名称  
--help 显示此帮助信息并退出  
--version 输出版本信息并退出  

### cpuinfo,查看CPU信息  

**cat /proc/cpuinfo,查看CPU信息**  

1. 查看CPU信息(型号)  

\# cat /proc/cpuinfo | grep name | cut -f2 -d: | uniq -c  

8  Intel(R) Xeon(R) CPU            E5410   @ 2.33GHz  

看到有8个逻辑CPU, 也知道了CPU型号  

2. 查看物理cpu数量  

\# cat /proc/cpuinfo| grep "physical id"| sort| uniq| wc -l  

2  

2表示当前机器的物理cpu个数  

3. 查看cpu核数  

#cat /proc/cpuinfo| grep "cpu cores"| uniq  

cpu cores	: 8  

单块CPU上面能处理数据的芯片组的数量，如双核、四核等。当前机器的物理cpu个数为8  

4. 逻辑cpu数量  

#cat /proc/cpuinfo| grep "processor"| wc -l  

32  

一般情况下，逻辑cpu=物理CPU个数×每颗核数，如果不相等的话，则表示服务器的CPU支持超线程技术(HT：简单来说，它可使处理器中的1 颗内核如2 颗内核那样在操作系统中发挥作用。这样一来，操作系统可使用的执行资源扩大了一倍，大幅提高了系统的整体性能，此时逻辑cpu=物理CPU个数×每颗核数x2)  

5. CPU其他信息  

\# cat /proc/cpuinfo | grep physical | uniq -c  

4 physical id      : 0  

4 physical id      : 1  

说明实际上是两颗4核的CPU  

\# getconf LONG\_BIT  

32  

说明当前CPU运行在32bit模式下, 但不代表CPU不支持64bit  

\# cat /proc/cpuinfo | grep flags | grep ' lm ' | wc -l  

8  

结果大于0, 说明支持64bit计算. lm指long mode, 支持lm则是64bit  

\# dmidecode | grep 'Processor Information'  

完整看cpu详细信息, 不过大部分我们都不关心而已.  

### meminfo,查看内存信息  

cat /proc/meminfo  

1. 查看内存使用情况以及详细信息  

cat /proc/meminfo  

2. 查看内存总量  

grep MemTotal /proc/meminfo  

3. 查看空闲内存总量  

grep MemFree /proc/meminfo  

4. 查看内存槽及内存条  

dmidecode -t memory  

5. 查看内存的插槽数,已经使用多少插槽.每条内存多大  

dmidecode -t memory | grep Size  

### arch查看硬件结构  

linux中Arch指令主要用于显示当前主机的硬件结构类型，查询结果与uname一致，我们可以看到它输出的结果有：i386、i486、mips、alpha等。  

参数  

--help        显示此帮助信息并退出  

--version     显示版本信息并退出  

arch的输出是通过uname系统调用获取的。是utsname结构中的machine的值。  

实例  

\# arch  

i686      //可以看到当前是32位的i686机器  

\# arch --version  

arch (GNU coreutils) 8.4  

### uptime,获取主机运行时间和查询系统负载等信息  

**\$ uptime**  //获取主机运行时间和查询系统负载等信息  

10:19:04 up 257 days, 18:56,  12 users,  load average: 2.10, 2.10,2.09  

信息显示依次为：现在时间，系统已经运行了多长时间，目前有多少登陆用户，系统在过去的1分钟、5分钟、15分钟内的平均负载。  

显示内容说明：  

10:19:04 //系统当前时间  

up 257 days, 18:56 //主机已运行时间，时间越大，说明你的机器越稳定。  

12 user  //用户连接数，是总连接数而不是用户数  

load average   // 系统平均负载，统计最近1，5，15分钟的系统平均负载那么什么是系统平均负载呢？ 系统平均负载是指在特定时间间隔内运行队列中的平均进程数。  

如果每个CPU内核的当前活动进程数不大于3的话，那么系统的性能是良好的。如果每个CPU内核的任务数大于5，那么这台机器的性能有严重问题。  

如果你的linux主机是1个双核CPU的话，当Load Average 为6的时候说明机器已经被充分使用了。  

### shutdown  

**shutdown [-h][-i][-k][-m][-t]**  

shutdown命令的作用是关闭计算机，它的使用权限是超级用户.  

选项和参数：  

-t：在改变到其它运行级别之前，告诉init程序多久以后关机.  

-k：并不真正关机，只是送警告信号给每位登录者.  

-h：关机后关闭电源.  

-c：cancel current process取消目前正在执行的关机程序.所以这个选项当然没有时间参数，但是可以输入一个用来解释的讯息，而这信息将会送到每位使用者.  

-F：在重启计算机时强迫fsck.  

-time：设定关机前的时间.  

-m: 将系统改为单用户模式.  

-i：关机时显示系统信息.  

shutdown命令可以安全地将系统关机.有些用户会使用直接断掉电源的方式来关闭Linux系统，这是十分危险的.因为Linux与Windows不同，其后台运行着许多进程，所以强制关机可能会导致进程的数据丢失，使系统处于不稳定的状态，甚至在有的系统中会损坏硬件设备(硬盘).在系统关机前使用 shutdown命令，系统管理员会通知所有登录的用户系统将要关闭，并且login指令会被冻结，即新的用户不能再登录.  

### halt  

**halt [-n] [-w] [-d] [-f] [-i] [-p]**  

halt命令的作用是关闭系统，它的使用权限是超级用户.  

选项和参数：  

-n：防止sync系统调用，它用在用fsck修补根分区之后，以阻止内核用老版本的超级块覆盖修补过的超级块.  

-w：并不是真正的重启或关机，只是写wtmp(/var/log/wtmp)纪录.  

-f：没有调用shutdown，而强制关机或重启.  

-i：关机(或重启)前，关掉所有的网络接口.  

-f：强迫关机，不呼叫shutdown这个指令.  

-p: 当关机的时候顺便做关闭电源的动作.  

-d：关闭系统，但不留下纪录.  

halt就是调用shutdown -h.halt执行时，杀死应用进程，执行sync(将存于buffer中的资料强制写入硬盘中)系统调用，文件系统写操作完成后就会停止内核.若系统的运行级别为0或6，则关闭系统；否则以shutdown指令(加上-h参数)来取代.  

### reboot  

**reboot [-n] [-w] [-d] [-f] [-i]**  

reboot命令的作用是重新启动计算机，它的使用权限是系统管理者。  

选项和参数：  

-n: 在重开机前不做将记忆体资料写回硬盘的动作。  

-w: 并不会真的重开机，只是把记录写到/var/log/wtmp文件里。  

-d: 不把记录写到/var/log/wtmp文件里(-n这个参数包含了-d)。  

-i: 在重开机之前先把所有与网络相关的装置停止。  

### exit  

exit命令的作用是退出系统，它的使用权限是所有用户。  

exit命令没有参数，运行后退出系统进入登录界面。  

### install  

(1)install [选项]... 来源 目的地  

(2)install [选项]... 来源... 目录  

(3)install -d [选项]... 目录...  

install命令的作用是安装或升级软件或备份数据，它的使用权限是所有用户.  

在前两种格式中，会将&lt;来源&gt;复制至&lt;目的地&gt;或将多个&lt;来源&gt;文件复制至已存在的&lt;目录&gt;，同时设定权限模式及所有者/所属组.在第三种格式中，会创建所有指定的目录及它们的主目录.长选项必须用的参数在使用短选项时也是必须的.  

选项和参数：  

--backup[=CONTROL]：为每个已存在的目的地文件进行备份.  

-b：类似 --backup，但不接受任何参数.  

-c：(此选项不作处理).  

-d，--directory：所有参数都作为目录处理，而且会创建指定目录的所有主目录.  

-D：创建&lt;目的地&gt;前的所有主目录，然后将&lt;来源&gt;复制至 &lt;目的地&gt;；在第一种使用格式中有用.  

-g，--group=组：自行设定所属组，而不是进程目前的所属组.  

-m，--mode=模式：自行设定权限模式 (像chmod)，而不是rwxr-xr-x.  

-o，--owner=所有者：自行设定所有者 (只适用于超级用户).  

-p，--preserve-timestamps：以&lt;来源&gt;文件的访问/修改时间作为相应的目的地文件的时间属性.  

-s，--strip：用strip命令删除symbol table，只适用于第一及第二种使用格式.  

-S，--suffix=后缀：自行指定备份文件的&lt;后缀&gt;.  

-v，--verbose：处理每个文件/目录时印出名称.  

--help：显示此帮助信息并离开.  

--version：显示版本信息并离开.  

### mount  

**mount -a [-fv] [-t vfstype] [-n] [-rw] [-F] device dir**  

mount命令的作用是加载文件系统，它的用权限是超级用户或/etc/fstab中允许的使用者.  

选项和参数：  

-h：显示辅助信息.  

-v：显示信息，通常和-f用来除错.  

-a：将/etc/fstab中定义的所有文件系统挂上.  

-F：这个命令通常和-a一起使用，它会为每一个mount的动作产生一个行程负责执行.在系统需要挂上大量NFS文件系统时可以加快加载的速度.  

-f：通常用于除错.它会使mount不执行实际挂上的动作，而是模拟整个挂上的过程，通常会和-v一起使用.  

-t vfstype：显示被加载文件系统的类型.  

-n：一般而言，mount挂上后会在/etc/mtab中写入一笔资料，在系统中没有可写入文件系统的情况下，可以用这个选项取消这个动作.  

在Linux和Unix系统上，所有文件都是作为一个大型树(以/为根)的一部分访问的.要访问CD-ROM上的文件，需要将CD-ROM设备挂装在文件树中的某个挂装点.如果发行版安装了自动挂装包，那么这个步骤可自动进行.在Linux中，如果要使用硬盘、光驱等储存设备，就得先将它加载，当储存设备挂上了之后，就可以把它当成一个目录来访问.挂上一个设备使用mount命令.在使用mount这个指令时，至少要先知道下列三种信息：要加载对象的文件系统类型、要加载对象的设备名称及要将设备加载到哪个目录下.  

(1)Linux可以识别的文件系统  

◆ Windows 95/98常用的FAT 32文件系统：vfat ；  

◆ Win NT/2000 的文件系统：ntfs ；  

◆ OS/2用的文件系统：hpfs；  

◆ Linux用的文件系统：ext2、ext3；  

◆ CD-ROM光盘用的文件系统：iso9660.  

虽然vfat是指FAT 32系统，但事实上它也兼容FAT 16的文件系统类型.  

(2)确定设备的名称  

在Linux中，设备名称通常都存在/dev里.这些设备名称的命名都是有规则的，可以用“推理”的方式把设备名称找出来.例如，/dev/hda1这个 IDE设备，hd是Hard Disk(硬盘)的，sd是SCSI Device，fd是Floppy Device(或是Floppy Disk?).a代表第一个设备，通常IDE接口可以接上4个IDE设备(比如4块硬盘).所以要识别IDE硬盘的方法分别就是hda、hdb、hdc、 hdd.hda1中的“1”代表hda的第一个硬盘分区 (partition)，hda2代表hda的第二主分区，第一个逻辑分区从hda5开始，依此类推.此外，可以直接检查/var/log/messages文件，在该文件中可以找到计算机开机后系统已辨认出来的设备代号.  

(3)查找挂接点  

在决定将设备挂接之前，先要查看一下计算机是不是有个/mnt的空目录，该目录就是专门用来当作挂载点(Mount Point)的目录.建议在/mnt里建几个/mnt/cdrom、/mnt/floppy、/mnt/mo等目录，当作目录的专用挂载点.举例而言，如要挂载下列5个设备，其执行指令可能如下 (假设都是Linux的ext2系统，如果是Windows XX请将ext2改成vfat)：  

软盘 ===&gt;mount -t ext2 /dev/fd0 /mnt/floppy  
cdrom ===&gt;mount -t iso9660 /dev/hdc /mnt/cdrom  
SCSI cdrom ===&gt;mount -t iso9660 /dev/sdb /mnt/scdrom  
SCSI cdr ===&gt;mount -t iso9660 /dev/sdc /mnt/scdr  

不过目前大多数较新的Linux发行版本(包括红旗 Linux、中软Linux、Mandrake Linux等)都可以自动挂装文件系统，但Red Hat Linux除外.  

### umount  

**unmount -a [-fFnrsvw] [-t vfstype] [-n] [-rw] [-F] device dir**  

umount命令的作用是卸载一个文件系统，它的使用权限是超级用户或/etc/fstab中允许的使用者.  

umount命令是mount命令的逆操作，它的参数和使用方法和mount命令是一样的.Linux挂装CD-ROM后，会锁定CD—ROM，这样就不能用CD-ROM面板上的Eject按钮弹出它.但是，当不再需要光盘时，如果已将/cdrom作为符号链接，请使用umount/cdrom来卸装它.仅当无用户正在使用光盘时，该命令才会成功.该命令包括了将带有当前工作目录当作该光盘中的目录的终端窗口.  

### lsmod  

[**linux命令详解：lsmod命令**](http://www.cnblogs.com/lwgdream/p/3413574.html)  

lsmod命令用于查看已经加载的模块。通常会lsmod | grep 来查看指定的模块是否已经加载以使用模块提供的功能支持。  

使用举例  

**lsmod 列出当前系统已经加载的模块。**  

lsmod命令的信息是来源于**/proc/modules文件**。  

以前的linux老版本，会将一些重要的模块加入到内核功能中，这种对不利于模块的开发和系统的稳定，主要使用模块化的驱动来支持某些功能，在需要某功能的时候，加载该模块。  

ls显示内容的说明：  

第一列：模块名 比如iptable\_net 模块，来提供iptable防火墙功能  

第二列：Size：模块大小  

第三列：Used by 表示当前有几个模块依赖于该模块；之后内容为 依赖模块的信息  

1: [root@master lianxi]# lsmod  

2: Module                  Size  Used by  

3: ipt\_MASQUERADE          7617  1  

4: iptable\_nat            11077  1  

5: ip\_nat                 21101  2 ipt\_MASQUERADE，iptable\_nat  

6: bridge                 53469  0  

7: autofs4                29253  3  

8: hidp                   23105  2  

9: rfcomm                 42457  0  

10: l2cap                  29505  10 hidp，rfcomm  

11: bluetooth              53925  5 hidp，rfcomm，l2cap  

12: lockd                  63337  0  

13: sunrpc                146685  2 lockd  

14: ip\_conntrack\_netbios\_ns     6977  0  

15: ipt\_REJECT              9665  3  

16: xt\_state                6209  3  

17: ip\_conntrack           53281  5 ipt\_MASQUERADE，iptable\_nat，ip\_nat，ip\_conntrack\_netbios\_ns，xt\_state  

18: nfnetlink              10713  2 ip\_nat，ip\_conntrack  

19: iptable\_filter          7105  1  

20: ip\_tables              17029  2 iptable\_nat，iptable\_filter  

21: ip6t\_REJECT             9409  1  

22: xt\_tcpudp               7105  14  

23: ip6table\_filter         6849  1  

24: ip6\_tables             18053  1 ip6table\_filter  

25: x\_tables               17349  8 ipt\_MASQUERADE，iptable\_nat，ipt\_REJECT，xt\_state，ip\_tables，ip6t\_REJECT，xt\_tcpudp，ip6\_tables  

26: be2iscsi               56781  0  

27: ib\_iser                37273  0  

28: rdma\_cm                35449  1 ib\_iser  

29: ib\_cm                  39213  1 rdma\_cm  

30: iw\_cm                  13125  1 rdma\_cm  

31: ib\_sa                  39093  2 rdma\_cm，ib\_cm  

32: ib\_mad                 37845  2 ib\_cm，ib\_sa  

33: ib\_core                63685  6 ib\_iser，rdma\_cm，ib\_cm，iw\_cm，ib\_sa，ib\_mad  

34: ib\_addr                11845  1 rdma\_cm  

35: iscsi\_tcp              19785  0  

36: bnx2i                  40413  0  

37: cnic                   44877  1 bnx2i  

38: ipv6                  270305  22 ip6t\_REJECT，cnic  

39: xfrm\_nalgo             13381  1 ipv6  

40: crypto\_api             12609  1 xfrm\_nalgo  

41: uio                    14793  1 cnic  

42: cxgb3i                 43017  0  

43: cxgb3                 166425  1 cxgb3i  

44: 8021q                  25033  1 cxgb3  

45: libiscsi\_tcp           21957  2 iscsi\_tcp，cxgb3i  

46: libiscsi2              42693  6 be2iscsi，ib\_iser，iscsi\_tcp，bnx2i，cxgb3i，libiscsi\_tcp  

47: scsi\_transport\_iscsi2    37709  8 be2iscsi，ib\_iser，iscsi\_tcp，bnx2i，cxgb3i，libiscsi2  

48: scsi\_transport\_iscsi     6085  1 scsi\_transport\_iscsi2  

49: acpiphp                27089  0  

50: loop                   18761  0  

51: dm\_mirror              24393  0  

52: dm\_multipath           25421  0  

53: scsi\_dh                12097  1 dm\_multipath  

54: video                  21192  0  

55: backlight              10049  1 video  

56: sbs                    18533  0  

57: power\_meter            16461  0  

58: hwmon                   7365  1 power\_meter  

59: i2c\_ec                  9025  1 sbs  

60: dell\_wmi                8401  0  

61: wmi                    12137  1 dell\_wmi  

62: button                 10705  0  

63: battery                13637  0  

64: asus\_acpi              19289  0  

65: ac                      9157  0  

66: lp                     15849  0  

67: joydev                 13185  0  

68: sg                     36573  0  

69: floppy                 57125  0  

70: pcspkr                  7104  0  

71: i2c\_piix4              13133  0  

72: i2c\_core               24001  2 i2c\_ec，i2c\_piix4  

73: snd\_ens1371            28513  0  

74: gameport               18633  1 snd\_ens1371  

75: snd\_rawmidi            26561  1 snd\_ens1371  

76: snd\_ac97\_codec         93025  1 snd\_ens1371  

77: ac97\_bus                6337  1 snd\_ac97\_codec  

78: snd\_seq\_dummy           7877  0  

79: snd\_seq\_oss            32577  0  

80: snd\_seq\_midi\_event     11073  1 snd\_seq\_oss  

81: snd\_seq                49585  5 snd\_seq\_dummy，snd\_seq\_oss，snd\_seq\_midi\_event  

82: snd\_seq\_device         11725  4 snd\_rawmidi，snd\_seq\_dummy，snd\_seq\_oss，snd\_seq  

83: snd\_pcm\_oss            42817  0  

84: snd\_mixer\_oss          19009  1 snd\_pcm\_oss  

85: snd\_pcm                72133  3 snd\_ens1371，snd\_ac97\_codec，snd\_pcm\_oss  

86: pcnet32                35269  0  

87: snd\_timer              24517  2 snd\_seq，snd\_pcm  

88: snd                    55749  10 snd\_ens1371，snd\_rawmidi，snd\_ac97\_codec，snd\_seq\_oss，snd\_seq，snd\_seq\_device，snd\_pcm\_oss，snd\_mixer\_oss，snd\_pcm，snd\_timer  

89: mii                     9409  1 pcnet32  

90: soundcore              11553  1 snd  

91: parport\_pc             29157  1  

92: snd\_page\_alloc         14281  1 snd\_pcm  

93: parport                37513  2 lp，parport\_pc  

94: serio\_raw              10693  0  

95: ide\_cd                 40161  0  

96: cdrom                  36577  1 ide\_cd  

97: dm\_raid45              67145  0  

98: dm\_message              6977  1 dm\_raid45  

99: dm\_region\_hash         15681  1 dm\_raid45  

100: dm\_log                 14657  3 dm\_mirror，dm\_raid45，dm\_region\_hash  

101: dm\_mod                 63225  4 dm\_mirror，dm\_multipath，dm\_raid45，dm\_log  

102: dm\_mem\_cache            9537  1 dm\_raid45  

103: ata\_piix               23621  0  

104: libata                157317  1 ata\_piix  

105: mptspi                 23497  2  

106: mptscsih               36545  1 mptspi  

107: mptbase                83717  2 mptspi，mptscsih  

108: scsi\_transport\_spi     26304  1 mptspi  

109: sd\_mod                 25281  3  

110: scsi\_mod              141973  14 be2iscsi，ib\_iser，iscsi\_tcp，bnx2i，cxgb3i，libiscsi2，scsi\_transport\_iscsi2，scsi\_dh，sg，libata，mptspi，mptscsih，scsi\_transport\_spi，sd\_mod  

111: ext3                  125513  1  

112: jbd                    57321  1 ext3  

113: uhci\_hcd               25421  0  

114: ohci\_hcd               25065  0  

115: ehci\_hcd               33869  0  

通常会配合grep来查看指定模块是否已经加载  

若没有加载，先确认模块是否已经安装，安装完成后可以用modprobe 来加载，  

1: [root@master lianxi]# lsmod | grep ext3  

2: ext3                  125513  1  

3: jbd                    57321  1 ext3  

总结  

通过lsmod来查看当前系统中已经加载的模块，还可以通过modprobe加载模块，rmmod来卸载已经加载的模块。  

### lsusb  

linux lsusb查看USB信息  

linux中lsusb用来显示系统中以及连接到系统的USB总线信息的工具，lsusb会显示驱动和内部连接到你系统的设备，包括PID和VID等，以及简单的设备描述。  

参数  

-v：显示USB设备的详细信息；  

-s&lt;总线：设备号&gt;仅显示指定的总线和(或)设备号的设备；  

-d&lt;厂商：产品&gt;：仅显示指定厂商和产品编号的设备；  

-t：以树状结构显示无理USB设备的层次；  

-V：显示命令的版本信息。  

实例  

\$ lsusb -v |grep -Ei ‘(idVendor|Mass\ Storage)’  

idVendor 0×1005 Apacer Technology, Inc.  

bInterfaceClass 8 Mass Storage  

输出非常详细的信息，包括设备的电流等等。配合grep命令指定特定的信息，大容量存储设备会有一个供应商名和ID。  

Bus 008 : 指明设备连接到哪(哪条总线)  

Device 002 : 表明这是连接到总线上的第二台设备  

ID : 设备的ID  

Broadcom Corp. Bluetooth Controller :生产商名字和设备名  

\$ lsusb -t  

/: Bus 08.Port 1: Dev 1, Class=root\_hub, Driver=uhci\_hcd/2p, 12M  

/: Bus 07.Port 1: Dev 1, Class=root\_hub, Driver=uhci\_hcd/2p, 12M  

/: Bus 06.Port 1: Dev 1, Class=root\_hub, Driver=uhci\_hcd/2p, 12M  

/: Bus 05.Port 1: Dev 1, Class=root\_hub, Driver=uhci\_hcd/2p, 12M  

/: Bus 04.Port 1: Dev 1, Class=root\_hub, Driver=uhci\_hcd/2p, 12M  

/: Bus 03.Port 1: Dev 1, Class=root\_hub, Driver=uhci\_hcd/2p, 12M  

/: Bus 02.Port 1: Dev 1, Class=root\_hub, Driver=ehci\_hcd/6p, 480M  

|\_\_ Port 1: Dev 4, If 0, Class=stor., Driver=usb-storage, 480M  

|\_\_ Port 6: Dev 3, If 0, Class=’bInterfaceClass 0x0e not yet handled’, Driver=uvcvideo, 480M  

|\_\_ Port 6: Dev 3, If 1, Class=’bInterfaceClass 0x0e not yet handled’, Driver=uvcvideo, 480M  

/: Bus 01.Port 1: Dev 1, Class=root\_hub, Driver=ehci\_hcd/6p, 480M  

12M 意味着 USB 1.0 / 1.1的速率是 12Mbit/s  

480M 意味着 USB 2.0的速率是 480Mbit/s  

如果你找到5.0G，那意味这你有USB 3.0类型接口。它有5.0Gbit/s的传输速率。Linux从/var/lib/usbutils/usb.ids识别USB设备的详细信息。或者你可以访问Linux-USB.org获取最新的USB ID列表。  

\$ lsusb -v |grep -Ei ‘(idVendor|Mass\ Storage)’  

idVendor 0×1005 Apacer Technology, Inc.  

bInterfaceClass 8 Mass Storage  

lsusb -v给我们很详细的信息,我们可以使用grep命令指定特定的信息。找出大容量存储设备,你可以看到，我们系统上有一个来自Apacer Technology, Inc的USB大容量存储设备。  

### sdio  

ls /sys/bus/sdio/devices  

### lspci  

linux lspci查看pci总线设备信息  

linux中lspci是一个用来显示系统中所有PCI总线设备或连接到该总线上的所有设备的工具，比如查看网卡、存储等信息。  

参数  

-v 使得 lspci 以冗余模式显示所有设备的详细信息。  

-vv 使得 lspci 以过冗余模式显示更详细的信息 (事实上是 PCI 设备能给出的所有东西)。这些数据的确切意义没有在此手册页中解释，如果你想知道更多，请参照 /usr/include/linux/pci.h 或者 PCI 规范。  

-n 以数字形式显示 PCI 生产厂商和设备号，而不是在 PCI ID 数据库中查找它们。  

-x 以十六进制显示 PCI 配置空间 (configuration space) 的前64个字节映像 (标准头部信息)。此参数对调试驱动和 lspci 本身很有用。  

-xxx 以十六进制显示所有 PCI 配置空间的映像。此选项只有 root 可用，并且很多 PCI 设备在你试图读取配置空间的未定义部分时会崩溃 (此操作可能不违反PCI标准，但是它至少非常愚蠢)。  

-b 以总线为中心进行查看。显示所有 IRQ 号和记忆体地址，就像 PCI 总线上的卡看到的一样，而不是核心看到的内容。  

-t 以树形方式显示包含所有总线、桥、设备和它们的连接的图表。  

-s [[]:][][.[]] 仅显示指定总线、插槽上的设备或设备上的功能块信息。设备地址的任何部分都可以忽略，或以「\*」代替 (意味著所有值)。所有数字都是十六进制。例如：「0：」指的是在0号总线上的所有设备；「0」指的是在任意总线上0号设备的所有功能块；「0.3」选择 了所有总线上0号设备的第三个功能块；「.4」则是只列出每一设备上的第四个功能块。  

-d []:[] 只显示指定生产厂商和设备 ID 的设备。 这两个 ID 都以十六进制表示，可以忽略或者以「\*」代替 (意味著所有值)。  

-i使用作为 PCI ID 数据库而不是使用预设的 /usr/share/hwdata/pci.ids。  

-m 以机器可读的方式转储 PCI 设备数据 (支持两种模式：普通和冗余)，便於稿本解析。  

-M 使用总线映射模式，这种模式对总线进行全面地扫描以查明总线上的所有设备，包括配置错误的桥之后的设备。请注意，此操作只应在调试时使 用，并可能造成系统崩溃 (只在设备有错误的时候，但是不幸的是它们存在)，此命令只有 root 可以使用。同时，在不直接接触硬体的 PCI 访问模式中使用 -M 参数没有意义，因为显示的结果 (排除 lspci 中的 bug 的影响) 与普通的列表模式相同。  

--version 显示 lspci 的版本。这个选项应当单独使用。  

-P使用 linux 2.1 风格的配置，直接访问目录而非 /proc/bus/pci 目录。(只能在linux 2.1或以上版本中使用)  

-H1 通过 Intel 架构 1 来实现直接硬体访问。(只能用於 i386 及其相容机)  

-H2 通过Intel 架构2来实现直接硬体访问。警告：此模式只能寻址任何总线上的前16个设备，并且在很多情况下相当不可靠。(只能用於 i386 及其相容机)  

-S 使用 PCI 系统调用访问。(只能用於 Alpha 和 Ultra-Sparc 上的 Linux)  

-F从所给的包含 lspci -x 命令输出的档案中获取相关信息。这在分析使用者提交的错误报告时很有用，因为你可以用任何方式来显示硬体配置信息而无需为了获取更多信息打扰使用者。(可用於所有系统)  

-G 增加库的调试等级。(可用於所有系统)  

实例  

lspci -s [B:D.F]，显示指定BDF号的设备信息。  

lspci -m/-mm，以一种机器可读的格式来显示pci设备信息。  

\# lspci -s ff:13.1  

ff:13.1 System peripheral: Intel Corporation Broadwell Memory Controller 0 - Target Address/Thermal/RAS (rev 03)  

\# lspci -mm -s ff:13.1  

ff:13.1 "System peripheral" "Intel Corporation" "Broadwell Memory Controller 0 - Target Address/Thermal/RAS" -r03 "Intel Corporation" "Broadwell Memory Controller 0 - Target Address/Thermal/RAS"  

lspci -t：以树的形式显示pci设备信息。  

lspci -v/-vv/-vvv：显示详细的pci设备信息，v越多，越详细，当然，上限3个。  

lspci -x/-xxx/-xxxx：-x以16进制信息显示pci配置空间；-xxx显示部分读配置空间会crash的设备；-xxxx显示PCI-x2.0或者PCI-e总线扩展的配置空间。  

lspci -b：以总线的角度来显示所有的IRQ和地址。根据我的观察，大部分信息和不带参数时显示一致，除了SR-IOV设备分配出的Virtual Function设备。如下示例：物理网卡PF(physical function )显示一直 ，但VF(virtual function )显示却不同。  

\# lspci -b -s 0a:00.1; lspci -b -s 0a:10.0  

0a:00.1 Ethernet controller: Intel Corporation Ethernet Controller 10-Gigabit X540-AT2 (rev 01)  

0a:10.0 Ethernet controller: Illegal Vendor ID Device ffff (rev 01)  

\# lspci -s 0a:00.1; lspci -s 0a:10.0  

0a:00.1 Ethernet controller: Intel Corporation Ethernet Controller 10-Gigabit X540-AT2 (rev 01)  

0a:10.0 Ethernet controller: Intel Corporation X540 Ethernet Controller Virtual Function (rev 01)  

lspci -D：显示PCI domain号，默认的不加参数命令并不显示该值。  

lspci -n/-nn：显示设备的vendor厂商号和device设备号；显示厂商等信息和名称。  

\# lspci -nn | grep ff:1f.2  

ff:1f.2 System peripheral [0880]: Intel Corporation Broadwell Power Control Unit [8086:6f8a] (rev 03)  

\# lspci -n | grep ff:1f.2  

ff:1f.2 0880: 8086:6f8a (rev 03)  

lspci -D：显示设备的厂商号、设备号、Class号。  

\# lspci -Q -s 0c:00.1  

0c:00.1 Class 0200: Device 8086:1528 (rev 01)  

### vmstat  

vmstat -s  

### hdparm查看磁盘信息  

linux中hdparm用来显示与设定硬盘的参数。hdparm可检测，显示与设定IDE或SCSI硬盘的参数，可以用来检测、显示及设定IDE或SCSI硬盘的参数， 是测试硬盘读性能的常用工具。hdparm功能图如下：  

![](images/68f5095db7818766424844aa69990f6076ab2153fe2d4922d8b38a02596e60d5.png)  

参数  

-a&lt;快取分区&gt;   设定读取文件时，预先存入块区的分区数，若不加上&lt;快取分区&gt;选项，则显示目前的设定。  

-A&lt;0或1&gt;   启动或关闭读取文件时的快取功能。  

-c   设定IDE32位I/O模式。  

-C   检测IDE硬盘的电源管理模式。  

-d&lt;0或1&gt;   设定磁盘的DMA模式。  

-f   将内存缓冲区的数据写入硬盘，并清楚缓冲区。  

-g   显示硬盘的磁轨，磁头，磁区等参数。  

-h   显示帮助。  

-i   显示硬盘的硬件规格信息，这些信息是在开机时由硬盘本身所提供。  

-I   直接读取硬盘所提供的硬件规格信息。  

-k&lt;0或1&gt;   重设硬盘时，保留-dmu参数的设定。  

-K&lt;0或1&gt;   重设硬盘时，保留-APSWXZ参数的设定。  

-m&lt;磁区数&gt;   设定硬盘多重分区存取的分区数。  

-n&lt;0或1&gt;   忽略硬盘写入时所发生的错误。  

-p   设定硬盘的PIO模式。  

-P&lt;磁区数&gt;   设定硬盘内部快取的分区数。  

-q   在执行後续的参数时，不在屏幕上显示任何信息。  

-r&lt;0或1&gt;   设定硬盘的读写模式。  

-S&lt;时间&gt;   设定硬盘进入省电模式前的等待时间。  

-t   评估硬盘的读取效率。  

-T   平谷硬盘快取的读取效率。  

-u&lt;0或1&gt;   在硬盘存取时，允许其他中断要求同时执行。  

-v   显示硬盘的相关设定。  

-W&lt;0或1&gt;   设定硬盘的写入快取。  

-X&lt;传输模式&gt;   设定硬盘的传输模式。  

-y   使IDE硬盘进入省电模式。  

-Y   使IDE硬盘进入睡眠模式。  

-Z   关闭某些Seagate硬盘的自动省电功能。  

实例  

1、显示硬盘的相关设置  

\# hdparm /dev/sda  

/dev/sda:  

readonly = 0 (off)  

readahead = 256 (on)  

geometry = 36351/255/63, sectors = 583983104, start = 0  

36351：柱面数  

255：磁头数  

63：扇区数  

583983104：总扇区数  

0：起始扇区数  

2、显示硬盘的柱面、磁头、扇区数  

\# hdparm -g /dev/sda  

/dev/sda:  

geometry = 36351/255/63, sectors = 583983104, start = 0  

3、测试硬盘的读取速度  

\# hdparm -t /dev/sda  

/dev/sda:  

Timing buffered disk reads: 536 MB in 3.02 seconds = 177.77 MB/sec  

4、测试硬盘缓存的读取速度  

\# hdparm -T /dev/sda  

/dev/sda:  

Timing cached reads: 22372 MB in 2.00 seconds = 11196.42 MB/sec  

5、检测硬盘的电源管理模式  

\# hdparm -C /dev/sda  

/dev/sda:  

drive state is: standby  

6、查询并设置硬盘多重扇区存取的扇区数，以增进硬盘的存取效率  

\# hdparm -m [整数值] /dev/sda  

例如：[root@localhost 7637]# hdparm -m 8 /dev/sda  

7、硬盘坏道修复方法  

检查：smartctl -l selftest /dev/sda  

卸载：umount /dev/sda\*  

修复：badblocks /dev/sda  

### dmidecode查看服务器硬件信息  

linux中dmidecode的作用是将DMI数据库中的信息解码，以可读的文本方式显示，该命令可以查询BIOS、系统、主板、处理器、内存、缓存等非常重要信息。由于DMI信息可以人为修改，因此里面的信息不一定是系统准确的信息。  

安装  

apt-get install dmidecode   (Debian/Ubuntu)  

yum install dmidecode    (RHEL/CentOS/Fedora)  

pacman -S dmidecode      (Arch Linux)  

emerge -av dmidecode      (Gentoo)  

参数  

-t   只显示指定条目的信息  

-s   只显示指定DMI字符串关键字的信息  

-d   从设备文件读信息，输出内容与不加参数标准输出相同  

-h   显示帮助信息  

-q   显示更少的简化信息  

-u   显示未解码的原始条目内容  

-V   显示版本信息  

实例  

\# dmidecode | grep 'Product Name'                           // 查看服务器型号  

\# dmidecode | grep 'Serial Number'                         // 查看主板的序列号  

\# dmidecode -s system-serial-number                        // 查看系统序列号  

\# dmidecode -t memory                                          // 查看内存信息  

\# dmidecode -t 11                                               // 查看OEM信息  

\# dmidecode | grep -A16 "Memory Device" | grep "Size" |sed 's/^[ \t]\*//'  // 现有内存数量和内存大小  

\# dmidecode | grep "Maximum Capacity" |sed  "s/^[ \t]\*//"                     // 最大支持内存容量：  

### /etc/aliases  

使用权限：系统管理者  

使用方式： 请用newaliases 更新资料库  

sendmail 会使用一个在/etc/aliases中的文件做使用者名称转换的动作。当sendmail 收到一个要送给xxx 的  

信时，它会依据aliases 档的内容送给另一个使用者。这个功能可以创造一个只有在信件系统内才有效的使用者。例  

如mailing list 就会用到这个功能，在mailinglist 中，我们可能会创造一个叫redlinux@link。ece。uci。edu 的mailinglist，  

但实际上并没有一个叫redlinux 的使用者。实际aliases 档的内容是将送给这个使用者的信都收给mailing list 处理程序负责分送的工作。  

/etc/aliases 是一个文字模式的文件，sendmail 需要一个二进位格式的/etc/aliases。db。newaliases 的功能传是将  

/etc/aliases 转换成一个sendmail 所能了解的资料库。范例：  

\# newaliases  

下面命令会做相同的事，  

\# sendmail -bi  

## 十二、其他命令  

### bc,浮点计算器、进制转换  

Bash内置了对整数四则运算的支持，但是并不支持浮点运算，而bc命令可以很方便的进行浮点运算，当然整数运算也不再话下。手册页上说bc是An arbitrary precision calculator language，即一个任意精度的计算语言，注意是一种语言，它提供了一些语法结构，比如条件判断、循环等，可以说是很强大的，但是我在实际中还没有找到需要这个用途的场合。另外一个用途就是用来进行进制转换。  

一般情况下，我们使用不带任何参数的bc命令。  
bc  
如果需要bc不输出提示信息，可以加上-q参数：  
bc -q  
如果要使用强大的数学库，比如计算三角函数，需要加上-l参数：  
bc -l  
因为bc本身是一个命令解释器，要退出它只要直接输入quit回车或者按Ctrl+D终止。  

使用示例  
示例一 命令行方式使用bc  
[root@localhost centos39]# bc  
bc 1.06  
Copyright 1991-1994， 1997， 1998， 2000 Free Software Foundation， Inc.  
This is free software with ABSOLUTELY NO WARRANTY.  
For details type \`warranty'.  
3+4  
7  
3-4  
-1  
3\*4  
12  
3/4  
0  
scale=2;3/4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; # 保留小数点精度只对除法、取余、乘幂有效  
.75  
3/4  
.75  
3%4  
0  
scale=0  
3%4  
3  
3^4  
81  
Ctrl+D  
[root@localhost centos39]#  
示例二 通过管道使用bc来计算  
[root@localhost centos39]# echo 3 \* 4 | bc  
(standard\_in) 1: parse error  
[root@localhost centos39]# echo "3 \* 4" | bc  
12  
[root@localhost centos39]# echo "scale=7; 355/113" | bc  
3.1415929  
[root@localhost centos39]#  
示例三 进制转换  
[root@rhel55 \~]# echo "ibase=16; FFFF" | bc  
65535  
[root@rhel55 \~]# echo "obase=16; 1000" | bc  
3E8  
[root@rhel55 \~]#  

我们用到bc的ibase和obase方法。  
　　ibase是输入数字的进制，而obase就是输出数字的进制了.很好记，i是input，o是output.  
　　如果用一条命令来转数字，可以用echo命令和管道结合bc.如下：  
　　10进制转2进制：  
　　\$ echo "obase=2;ibase=10;100" | bc1100100  
　　10进制转16进制：  
　　\$ echo "obase=16;ibase=10;100" | bc64  
　　16进制转10进制：  
　　\$ echo "ibase=16;obase=2;F1" | bc11110001  
　　注意，16进制数字的F要大写，如果小写结果是不对的.像最上面没有指定的时候，默认是10进制.  

示例四 将多个表达式写在一个文件中一起计算  
[root@rhel55 \~]# cat test.bc  
123\*321  
123/321  
scale=4;123/321  
&nbsp;  
[root@rhel55 \~]# bc test.bc  
bc 1.06  
Copyright 1991-1994， 1997， 1998， 2000 Free Software Foundation， Inc.  
This is free software with ABSOLUTELY NO WARRANTY.  
For details type \`warranty'.  
39483  
0  
.3831  
Ctrl+D  
[root@rhel55 \~]#  
[root@rhel55 \~]# cat test.bc | bc  
39483  
0  
.3831  
[root@rhel55 \~]#  
示例五 一个计算三角形面积的Bash脚本  
先复习一下初中的知识：b表示三角形的底，h表示三角形的高，那么三角形的面积计算公式是b\*h/2 .  
&nbsp;  
文件 ：area\_of\_triangle.sh  
Bash代码&nbsp;  
#!/bin/bash&nbsp;  
&nbsp;&nbsp;  
shell program/script to read the base and height of a traingle and find its area&nbsp;  
-------------------------------------------------------------------------&nbsp;  
Copyright (c) 2005 nixCraft project <http: cyberciti.biz="" fb="">&nbsp;  
This script is licensed under GNU GPL version 2.0 or above&nbsp;  
-------------------------------------------------------------------------&nbsp;  
This script is part of nixCraft shell script collection (NSSC)&nbsp;  
Visit http://bash.cyberciti.biz/ for more information.&nbsp;  
-------------------------------------------------------------------------&nbsp;  
Formula info: http://www.mste.uiuc.edu/dildine/heron/triarea.[html](http://www.2cto.com/kf/qianduan/css/)&nbsp;  
Area=(1/2) x Base x Height&nbsp;  
&nbsp;  
echo -n "Enter base of a triangle : "&nbsp;  
read b&nbsp;  
&nbsp;  
echo -n "Enter height of a triangle : "&nbsp;  
read h&nbsp;  
&nbsp;  
# calculate it and display back&nbsp;  
area=\$(echo "scale=2;(1/2) \* \$b \* \$h"|bc)&nbsp;  
echo "Area of a triangle is \$area"&nbsp;  
&nbsp;&nbsp;  
[root@smsgw academic]# ./area\_of\_triangle.sh  
Enter base of a triangle : 123  
Enter height of a triangle : 321  
Area of a triangle is 19741.50  
[root@smsgw academic]#  
&nbsp;示例六 使用bc命令的脚本片段  
Bash代码&nbsp;  
# usage: calc\_sum <num1> <num2>&nbsp;  
# 计算两个数的和&nbsp;  
calc\_sum()&nbsp;  
{&nbsp;  
bc -q &lt;<eof  \$1+\$2 ="" eof ="" } =""  ="" #="" usage:="" calc\_free="" <count="">&nbsp;  
# 计算费用，单价0.05元&nbsp;  
calc\_fee()&nbsp;  
{&nbsp;  
bc -q &lt;<eof  0.05\*\$1 ="" eof ="" } =""  ="" 将以上代码粘贴到终端.="" [root@web="" \~]#="" #="" usage:="" calc\_sum="" <num1=""> <num2>  
[root@web \~]# # 计算两个数的和  
[root@web \~]# calc\_sum()  
&gt; {  
&gt; bc -q &lt;<eof> \$1+\$2  
&gt; EOF  
&gt; }  
[root@web \~]#  
[root@web \~]# # usage: calc\_free <count>  
[root@web \~]# # 计算费用，单价0.05元  
[root@web \~]# calc\_fee()  
&gt; {  
&gt; bc -q &lt;<eof> 0.05\*\$1  
&gt; EOF  
&gt; }  
[root@web \~]#  
[root@web \~]#  
[root@web \~]# calc\_sum 123 321  
444  
[root@web \~]# calc\_fee 1000  
50.00  
[root@web \~]#  
示例七 使用数学库  
有文章称可以计算100位的圆周率pi值.  
[root@web \~]# echo "scale=100; a(1)\*4" | bc  
Runtime error (func=(main)， adr=11): Function a not defined.  
[root@web \~]# echo "scale=100; a(1)\*4" | bc -l  
3.141592653589793238462643383279502884197169399375105820974944592307\  
8164062862089986280348253421170676  
[root@web \~]#  

### stty命令   

#### stty命令使用方法  

stty命令用于检查和修改当前注册的**终端的通信参数**。UNIX系统为键盘的输入和终端的输出提供了重要的控制手段，可以通过stty命令对特定终端或通信线路设置选项。stty还可用于控制一些具有特殊控制功能的键。比如系统可能已经使用CTRL-D作为文件结束符，但你可能喜欢使用CTRL-C。这时我们可以使用stty命令改变这些默认设置。  

语法格式  

stty [参数]  

常用参数：  

</eof></count></eof></num2></eof ></eof ></num2></num1></http:></eot></eot></rsa-sha2-256,rsa-sha2-512></implicit></implicit></p>  

| -a | 以容易阅读的方式打印当前的所有配置 |  
| --- | --- |  
| -g | 以stty可读方式打印当前的所有配置 |  



参考实例  

在命令行下禁止输出大写的方法：  

[root@linux265 \~]# stty iuclc stty -iuclc  

在命令行下禁止输出小写：  

[root@linux265 \~]# stty olcuc stty -olcuc  

打印出终端的行数和列数：  

[root@linux265 \~]# stty size  

改变Ctrl+D的方法：  

[root@linux265 \~]# stty eof "string"  

屏蔽显示：  

[root@linux265 \~]# stty -echo stty echo  

测试方法:  

[root@linux265 \~]# stty -echo;read;stty echo;read  

忽略回车符：  

[root@linux265 \~]# stty igncr  

实例  

**在命令行下，禁止输出大写的方法：**  

stty iuclc     #开启  

stty -iuclc    #恢复  

**在命令行下禁止输出小写：**  

stty olcuc    #开启  

stty -olcuc   #恢复  

**打印出终端的行数和列数：**  

stty size  

**改变Ctrl+D的方法:**  

stty eof "string"  

系统默认是Ctrl+D来表示文件的结束，而通过这种方法，可以改变！  

**屏蔽显示：**  

stty -echo   #禁止回显  

stty echo    #打开回显  

测试方法:  

stty -echo;read;stty echo;read  

**忽略回车符：**  

stty igncr     #开启  

stty -igncr    #恢复  

**定时输入：**  

timeout\_read() {  

timeout=\$1  

old\_stty\_settings=\`stty -g\`　　#save current settings  

stty -icanon min 0 time 100　　#set 10seconds,not 100seconds  

eval read varname　　          #=read \$varname  

stty "\$old\_stty\_settings"　　  #recover settings  

}  

更简单的方法就是利用read命令的-t选项：  

read -t 10 varname  

#### Linux中stty命令  

https://blog.csdn.net/suliangkuanjiayou/article/details/86665901  

![](images/21de1fa371d1e6e3a16396a5039c75362f71ad640b56e2aea1a71e103727e687.png)  

![](images/804703c629846a34a28a801fe18ffb9e2143fed61a4445623496cc76c5e11993.png)  

- 设备文件处理的时与磁盘文件的区别  
&nbsp; &nbsp; &nbsp;先说几个比较直观的感觉。首先，在你通过键盘(一般是标准的输入的终端设备)，输入字符，直到你输入的回车键(键盘上面的Enter为回车键，不是换行键；换行的ACCII为10，回车为13；换行在程序中的体现就是\n),你的程序才会有“反应”，给人一种好像就是回车后你的程序才接受到你输入的数据； 其次，你在程序中写一个printf(“This is a demo\n”);你会发现你的下一个输出就是在下一行的最左边开始输出的，但是，回车与换行的本身功能是：\r 为 return，回车，即使光标回到当前行的头。\n为 newline，换行，即光标移动到当前位置的下一行。 所以，说明进程将你的\n转化为了\r\n。而在Linux下出现这些的原因，就是因为在终端设备与进程之间的中间，还有一个终端驱动器，里面有终端驱动函数。这里有两张图，便于大家理解。  
- stty命令的作用  
&nbsp; &nbsp; &nbsp;为了自己能够编写适合自己的终端驱动函数，即去修改终端驱动程序里面的设置。在Linux中有这个命令，就是stty。但是，这里我们自己来编写stty的命令。  
- 所要用到的函数和结构体的解释  
&nbsp; &nbsp; &nbsp;int result=tegetattr(int fd,strcut termios \*info);  
&nbsp; &nbsp; &nbsp;int result=tesetattr(int fd,int when,struct termios \*info);  
对于 struct termios结构体而言，基本上很多功能的改变都是通过掩码技术来解决的。关于struct termios的掩码的定义在#include<termios.h>中。  
- 设置终端是否回显  

//如果输入的命令参数是 y就打开回显，反之，关闭回显！  

#include<stdio.h>  

#include<termios.h>  

#include<stdlib.h>  

#define oops(s,x) {perror(s),exit(x);}  

int main(int agc,char \*agv[]) {  

struct termios info;  

if(agc==1)  {  

exit(0);  

}  

if(tcgetattr(0,&amp;info)==-1)  {  

oops("tcgetattar",1);  

}  

if(agv[1][0]=='y') {  

info.c\_lflag|=ECHO;  

printf("\n");  

}  else {  

info.c\_lflag&amp;=\~ECHO;  

printf("\n");  

}  

if(tcsetattr(0,TCSANOW,&amp;info)==-1)  

oops("tcsetattr",2);  

return 0;  

}  

- 代码说明  
&nbsp; &nbsp; &nbsp;通过看到这个代码，你就可以知道，对于你执行一次这个程序，如果是关闭回显，那么是对所有的程序，命令都是有效的。因为不同终端对应的内核驱动程序的是不同的，但是一个终端仅仅对应一个子程序而已，所以，你的程序在以后本次登陆注销之前，都是有效的！  
- 终端设备小结  
&nbsp; &nbsp; &nbsp;进程和终端间的数据传输和数据处理是由终端设备驱动程序来负责的，终端驱动程序是内核的一部分。可以通过tesetattr和tegetattr函数来改变终端驱动程序里里面的设置  

#### stty 命令中文使用详解  

https://blog.csdn.net/lqxandroid2012/article/details/78929506  

用法：stty [-F 设备 | --file=设备] [设置]...  

或：stty [-F 设备 | --file=设备] [-a|--all]  

或：stty [-F 设备 | --file=设备] [-g|--save]  

输出或修改终端参数。  

-a, --all&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 以可读性较好的方式输出全部当前设置  

-g, --save&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 以stty 可读取的格式输出当前全部设置  

-F, --file=设备&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 打开并使用指定设备代替标准输入  

--help&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 显示此帮助信息并退出  

--version&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 显示版本信息并退出  

可选- 在设置前的指示中，\* 标记出了非POSIX 标准的设置。以下系  

统定义象征了哪些设置是有效的。  

特殊字符：  

\* dsusp 字符&nbsp;&nbsp; 每当输入刷新时会发送一个用于终端阻塞信号的字符  

eof&nbsp; 字符&nbsp;&nbsp;&nbsp; 表示文件末尾而发送的字符(用于终止输入)  

eol&nbsp; 字符&nbsp;&nbsp;&nbsp; 为表示行尾而发送的字符  

\* eol2 字符&nbsp;&nbsp;&nbsp; 为表示行尾而发送的另一个可选字符  

erase 字符&nbsp;&nbsp; 擦除前一个输入文字的字符  

intr 字符&nbsp;&nbsp;&nbsp; 用于发送中断信号的字符  

kill 字符&nbsp;&nbsp;&nbsp; 用于擦除当前终端行的字符  

\* lnext 字符&nbsp;&nbsp; 用于输入下一个引用文字的字符  

quit 字符&nbsp;&nbsp;&nbsp; 用于发送退出信号的字符  

\* rprnt 字符&nbsp;&nbsp; 用于重绘当前行的字符  

start 字符&nbsp;&nbsp; 在停止后重新开启输出的字符  

stop 字符&nbsp;&nbsp;&nbsp; 停止输出的字符  

susp 字符&nbsp;&nbsp;&nbsp; 发送终端阻断信号的字符  

\* swtch 字符&nbsp;&nbsp; 在不同的shell 层次间切换的字符  

\* werase 字符&nbsp; 擦除前一个输入的单词的字符  

特殊设置：  

N&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 设置输入输出速度为N 波特  

\* cols N&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 统治内核终端上有N 栏  

\* columns N&nbsp;&nbsp;&nbsp; 等于cols N  

ispeed N&nbsp;&nbsp;&nbsp;&nbsp; 设置输入速度为N 波特  

\* line N&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 设置行约束规则为N  

min N&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 和 -icanon 配合使用，设置每次一完整读入的最小字符数为<n>  

ospeed N&nbsp;&nbsp;&nbsp;&nbsp; 设置输出速度为N 波特  

\* rows N&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 向内核通告此终端有N 行  

\* size 根据内核信息输出当前终端的行数和列数  

speed&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 输出终端速度(单位为波特)  

time N&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 和-icanon 配合使用，设置读取超时为N 个十分之一秒  

控制设置：  

[-]clocal&nbsp;&nbsp;&nbsp; 禁用调制解调器控制信号  

[-]cread&nbsp;&nbsp;&nbsp;&nbsp; 允许接收输入  

\* [-]crtscts&nbsp;&nbsp; 启用RTS/CTS 握手  

csN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 设置字符大小为N 位，N 的范围为5 到8  

[-]cstopb&nbsp;&nbsp;&nbsp; 每个字符使用2 位停止位 (要恢复成1 位配合"-"即可)  

[-]hup&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 当最后一个进程关闭标准终端后发送挂起信号  

[-]hupcl&nbsp;&nbsp;&nbsp;&nbsp; 等于[-]hup  

[-]parenb&nbsp;&nbsp;&nbsp; 对输出生成奇偶校验位并等待输入的奇偶校验位  

[-]parodd&nbsp;&nbsp;&nbsp; 设置校验位为奇数 (配合"-"则为偶数)  

输入设置：  

[-]brkint&nbsp;&nbsp;&nbsp; 任务中断会触发中断信号  

[-]icrnl&nbsp;&nbsp;&nbsp;&nbsp; 将回车转换为换行符  

[-]ignbrk&nbsp;&nbsp;&nbsp; 忽略中断字符  

[-]igncr&nbsp;&nbsp;&nbsp;&nbsp; 忽略回车  

[-]ignpar&nbsp;&nbsp;&nbsp; 忽略含有奇偶不对称错误的字符  

\* [-]imaxbel&nbsp;&nbsp; 发出终端响铃但不刷新字符的完整输入缓冲  

[-]inlcr&nbsp;&nbsp;&nbsp;&nbsp; 将换行符转换为回车  

[-]inpck&nbsp;&nbsp;&nbsp;&nbsp; 启用输入奇偶性校验  

[-]istrip&nbsp;&nbsp;&nbsp; 剥除输入字符的高8 位比特  

\* [-]iutf8&nbsp;&nbsp;&nbsp;&nbsp; 假定输入字符都是UTF-8 编码  

\* [-]iuclc&nbsp;&nbsp;&nbsp;&nbsp; 将大写字母转换为小写  

\* [-]ixany&nbsp;&nbsp;&nbsp;&nbsp; 使得任何字符都会重启输出，不仅仅是起始字符  

[-]ixoff&nbsp;&nbsp;&nbsp;&nbsp; 启用开始/停止字符传送  

[-]ixon&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 启用XON/XOFF 流控制  

[-]parmrk&nbsp;&nbsp;&nbsp; 标记奇偶校验错误 (结合255-0 字符序列)  

[-]tandem&nbsp;&nbsp;&nbsp; 等于[-]ixoff  

输出设置：  

\* bsN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 退格延迟的风格，N 的值为0 至1  

\* crN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 回车延迟的风格，N 的值为0 至3  

\* ffN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 换页延迟的风格，N 的值为0 至1  

\* nlN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 换行延迟的风格，N 的值为0 至1  

\* [-]ocrnl&nbsp;&nbsp;&nbsp;&nbsp; 将回车转换为换行符  

\* [-]ofdel&nbsp;&nbsp;&nbsp;&nbsp; 使用删除字符代替空字符作填充  

\* [-]ofill&nbsp;&nbsp;&nbsp;&nbsp; 延迟时使用字符填充代替定时器同步  

\* [-]olcuc&nbsp;&nbsp;&nbsp;&nbsp; 转换小写字母为大写  

\* [-]onlcr&nbsp;&nbsp;&nbsp;&nbsp; 将换行符转换为回车  

\* [-]onlret&nbsp;&nbsp;&nbsp; 使得换行符的行为表现和回车相同  

\* [-]onocr&nbsp;&nbsp;&nbsp;&nbsp; 不在第一列输出回车  

[-]opost&nbsp;&nbsp;&nbsp;&nbsp; 后续进程输出  

\* tabN 水平制表符延迟的风格，N 的值为0 至3  

\* tabs 等于tab0  

\* -tabs&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于tab3  

\* vtN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 垂直制表符延迟的风格，N 的值为0 至1  

本地设置：  

[-]crterase&nbsp; 擦除字符回显为退格符  

\* crtkill&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 依照echoprt 和echoe 的设置清除所有行  

\* -crtkill&nbsp;&nbsp;&nbsp;&nbsp; 依照echoctl 和echol 的设置清除所有行  

\* [-]ctlecho&nbsp;&nbsp; 在头字符中输出控制符号("^c")  

[-]echo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 回显输入字符  

\* [-]echoctl&nbsp;&nbsp; 等于[-]ctlecho  

[-]echoe&nbsp;&nbsp;&nbsp; 等于[-]crterase  

[-]echok&nbsp;&nbsp;&nbsp;&nbsp; 在每清除一个字符后输出一次换行  

\* [-]echoke&nbsp;&nbsp;&nbsp; 等于[-]crtkill 意义相同  

[-]echonl&nbsp;&nbsp;&nbsp; 即使没有回显任何其它字符也输出换行  

\* [-]echoprt&nbsp;&nbsp; 在"\"和"/"之间向后显示擦除的字符  

[-]icanon&nbsp;&nbsp;&nbsp; 启用erase、kill、werase 和rprnt 等特殊字符  

[-]iexten&nbsp;&nbsp;&nbsp; 允许POSIX 标准以外的特殊字符  

[-]isig&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 启用interrupt、quit和suspend 等特殊字符  

[-]noflsh&nbsp;&nbsp;&nbsp; 在interrupt 和 quit 特殊字符后禁止刷新  

\* [-]prterase&nbsp; 等于[-]echoprt  

\* [-]tostop&nbsp;&nbsp;&nbsp; 中止尝试向终端写入数据的后台任务  

\* [-]xcase&nbsp;&nbsp;&nbsp;&nbsp; 和icanon 配合使用，用转义符"\"退出大写状态  

综合设置：  

\* [-]LCASE&nbsp;&nbsp;&nbsp;&nbsp; 等于[-]lcase  

cbreak&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于-icanon  

-cbreak&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于icanon  

cooked&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于brkint ignpar istrip icrnl ixon opost isig icanon eof&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; eol 等的默认值  

-cooked&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于-raw  

crt&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于echoe echoctl echoke  

dec&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于echoe echoctl echoke -ixany intr ^c erase 0177 kill ^u  

\* [-]decctlq&nbsp;&nbsp; 等于[-]ixany  

ek&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 清除所有字符，将它们回溯为默认值  

evenp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于parenb -parodd cs7  

-evenp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于-parenb cs8  

\* [-]lcase&nbsp;&nbsp;&nbsp;&nbsp; 等于xcase iuclc olcuc  

litout&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于-parenb -istrip -opost cs8  

-litout&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于parenb istrip opost cs7  

nl&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于-icrnl -onlcr  

-nl&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于icrnl -inlcr -igncr onlcr -ocrnl -onlret  

oddp 等于parenb parodd cs7  

-oddp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于-parenb cs8  

[-]parity&nbsp;&nbsp;&nbsp; 等于[-]evenp  

pass8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于-parenb -istrip cs8  

-pass8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于parenb istrip cs7  

raw&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 等于-ignbrk -brkint -ignpar -parmrk -inpck -istrip  

-inlcr -igncr -icrnl -ixon -ixoff -iuclc -ixany  

-imaxbel -opost -isig -icanon -xcase min 1 time 0  

-raw 等于cooked  

sane 等于cread -ignbrk brkint -inlcr -igncr icrnl -iutf8  

-ixoff -iuclc -ixany imaxbel opost -olcuc -ocrnl onlcr  

-onocr -onlret -ofill -ofdel nl0 cr0 tab0 bs0 vt0 ff0  

isig icanon iexten echo echoe echok -echonl -noflsh  

-xcase -tostop -echoprt echoctl echoke，所有特殊字符均  

使用默认值  

处理连接到标准输入的tty 终端行设置。当不附加参数时，程序会输出波特率、行约束  

规则以及与标准stty 设置间的偏差。在设置中，字符会被逐字读取或是被编码为^c、  

0x37、0177 或127 这样的字符，其中有特殊值^- 或undef 被用于禁止特殊字符。  

# 1.专题讲解  

## 通配符  

### \*的使用  

\$ find -name .git -type d  

./arm64/.git  

./armv7-a-neon/.git  

./common/.git  

./goldfish/.git  

./mini-emulator-arm64/.git  

./mini-emulator-armv7-a-neon/.git  

./mini-emulator-mips/.git  

./mini-emulator-x86/.git  

./mini-emulator-x86\_64/.git  

./mips/.git  

./qemu/.git  

./x86/.git  

./x86\_64/.git  

列出以mini-emulator-开头的目录下的.git目录下的文件。省去了分别cd到不同目录ls的麻烦，而且这样可以通观大局。  

\$ ls mini-emulator-\*/.git  

mini-emulator-arm64/.git:  

config  description  HEAD  hooks  index  info  logs  objects  packed-refs  refs  rr-cache  shallow  svn  

mini-emulator-armv7-a-neon/.git:  

config  description  HEAD  hooks  index  info  logs  objects  packed-refs  refs  rr-cache  shallow  svn  

mini-emulator-mips/.git:  

config  description  HEAD  hooks  index  info  logs  objects  packed-refs  refs  rr-cache  shallow  svn  

mini-emulator-x86/.git:  

config  description  HEAD  hooks  index  info  logs  objects  packed-refs  refs  rr-cache  shallow  svn  

mini-emulator-x86\_64/.git:  

config  description  HEAD  hooks  index  info  logs  objects  packed-refs  refs  rr-cache  shallow  svn  

## 压缩与解压缩  

### \*常用命令  

tar -xvf FileName.tar  

tar -cvf FileName.tar DirName  

tar -zxvf FileName.tar.gz  

tar -zcvf FileName.tar.gz DirName  

tar -jxvf FileName.tar.bz2  

tar -jcvf FileName.tar.bz2 DirName  

tar -Jxvf FileName.tar.xz  

tar -Jcvf FileName.tar.xz DirName  

### 1) 打包/压缩/解压缩, 常见压缩格式  

1)对于.tar结尾的文件  

解包：tar -xvf FileName.tar  

打包：tar -cvf FileName.tar DirName  

注：tar是打包，不是压缩  

2)对于.gz结尾的文件  

解压1：gunzip FileName.gz  

解压2：gzip -d FileName.gz  

压缩：gzip FileName  

3)对于.tgz或.tar.gz结尾的文件  

解压：tar -zxvf FileName.tgz  

解压：tar -zxvf FileName.tar.gz  

压缩：tar -zcvf FileName.tgz DirName  

压缩：tar -zcvf FileName.tar.gz DirName  

4)对于.bz2结尾的文件  

解压1：bzip2 -d FileName.bz2  

解压2：bunzip2 FileName.bz2  

压缩：  bzip2 -z FileName  

5)对于tar.bz2结尾的文件  

解压：tar -jxvf FileName.tar.bz2  

压缩：tar -jcvf FileName.tar.bz2 DirName  

6)对于.bz结尾的文件  

解压1：bzip2 -d FileName.bz  

解压2：bunzip2 FileName.bz  

压缩：未知  

7)对于.tar.bz结尾的文件  

解压：tar -jxvf FileName.tar.bz  

压缩：tar -jcvf FileName.tar.bz DirName  

8)对于.Z结尾的文件  

解压：uncompress FileName.Z  

压缩：compress FileName  

9)对于.tar.Z结尾的文件  

解压：tar -Zxvf FileName.tar.Z  

压缩：tar -Zcvf FileName.tar.Z DirName  

10)对于.zip结尾的文件  

解压：unzip FileName.zip  

压缩：zip FileName.zip DirName  

11)对于.rar结尾的文件  

解压：rar x FileName.rar  

压缩：rar a FileName.rar DirName  

首先要弄清两个概念：**打包和压缩**。打包是指将多个文件或多个目录变成一个总的文件，压缩则是将一个大文件通过一些压缩算法变成一个小文件。为什么要区分这两个概念呢？其实这源于Linux中的很多压缩程序只能针对一个文件进行压缩，这样当你想要压缩一大堆文件时，你就得先借助其他的工具将这一大堆文件先打成一个包，然后再使用压缩程序进行压缩。  

linux下最**常用的打包程序就是tar**了，使用tar程序打出来的包我们常称为tar包，tar包文件通常以.tar结尾。生成tar包后，就可以**调用其它的程序来进行压缩**了，如tar -z使用gizp/gunzip来进行压缩解压缩，tar -j使用bzip2/bunzip2来进行压缩/解压缩。  

tar不是压缩程序，只是打包程序，gzip/bzip2等才是压缩程序，**tar先打包**，再**调用压缩程序**来完成压缩的过程。  

**tar -zcf test.tar.gz test相当于两条命令，先打包成.tar文件：tar -cf test.tar test，再调用gzip压缩：gzip test.tar。**  

有时记不起来了.gz/.bz2/.xz/.Z使用什么**压缩参数**，可以直接写**压缩程序**的名字，直观，如gzip/bzip2/xz/compress等。  

\$ tar --gzip -cf test.tar.gz test  // = tar -cf test.tar test + gzip test.tar  

\$ tar --gzip -xf test.tar.gz     // = gunzip test.tar.gz + tar -xf test.tar  

\$ tar --xz -cf test.tar.xz test   // = tar -cf test.tar test + xz test.tar  

\$ tar --xz -xf test.tar.xz      // = xz -d test.tar + tar -xf test.tar.xz  

**常用压缩程序**：  

**-z**, **--gzip**, **--ungzip**, **--gunzip**    Filter the archive through **gzip**(1).  // **.tar.gz**  

**-j**, **--bzip2**  Filter the archive through **bzip2**(1). // **.tar.bz2**  

**-J**, **--xz**     Filter the archive through **xz**(1).   // **.tar.xz**  

**-Z**, **--compress**, **--uncompress**   Filter the archive through **compress**(1). // **.tar.Z**  

### 2) tar  

#### 基本用法  

**# tar -cf all.tar \*.jpg**  

这条命令是将所有.jpg的文件打成一个名为all.tar的包。**-c**表示**创建**新的包，-f指定包的文件名。(c:create,x:extract)  

**# tar -rf all.tar \*.gif**  

这条命令是将所有.gif的文件增加到all.tar的包里面去，-r是表示增加文件的意思。  

**# tar -uf all.tar logo.gif**  

这条命令是更新原来tar包all.tar中logo.gif文件，-u是表示更新文件的意思。  

**# tar -tf all.tar**  

这条命令是列出all.tar包中所有文件，-t是列出文件的意思。  

**# tar -xf all.tar**  

这条命令是解出all.tar包中所有文件，-x是抽取extract的意思。  

**# tar -xvf all.tar**  

-v, --verbose  verbosely list files processed，加上-v参数显示打包/解包的进度。  

以上就是tar的最基本的用法。为了方便用户在打包解包的同时可以压缩或解压文件，tar提供了一种特殊的功能。这就是**tar在打包或解包的同时调用其它的压缩程序，比如调用gzip、bzip2等**。  

#### 1) .tar.gz，tar调用gzip  

gzip是GNU组织(GNU是一个自由软件工程项目)开发的一个压缩程序，.gz结尾的文件就是gzip压缩的结果.与gzip相对的解压程序是gunzip.tar中**使用-z这个参数来调用gzip**.下面来举例说明一下：  

**# tar -zcf all.tar.gz \*.jpg**  

这条命令是将所有.jpg的文件打成一个tar包，并且用gzip压缩，生成一个gzip压缩过的包，包名为all.tar.gz  

**# tar -zxf all.tar.gz**  

这条命令是将上面产生的包解开  

#### 2) .tar.bz2，tar调用bzip2  

bzip2是一个压缩能力更强的压缩程序，.bz2结尾的文件就是bzip2压缩的结果。  

与bzip2相对的解压程序是bunzip2.tar中**使用-j这个参数来调用gzip**。下面来举例说明一下：  

**# tar -jcf all.tar.bz2 \*.jpg**  

这条命令是将所有.jpg的文件打成一个tar包，并且将其用bzip2压缩，生成一个bzip2压缩过的包，包名为all.tar.bz2  

**# tar -jxf all.tar.bz2**  

这条命令是将上面产生的包解开  

#### 3) .tar.xz，tar调用xz utils  

**# tar -Jcf linux-3.12.tar.xz linux-3.12/**   //压缩  

**# tar -Jxf linux-3.12.tar.xz**            //解压缩  

#### 4) .tar.Z，tar调用compress  

compress也是一个压缩程序，但是好象使用compress的人不如gzip和bzip2的人多。.Z结尾的文件就是bzip2压缩的结果。与compress相对的解压程序是uncompress.tar中**使用-Z这个参数来调用compress**.下面来举例说明一下：  

**# tar -Zcf all.tar.Z \*.jpg**  

这条命令是将所有.jpg的文件打成一个tar包，并且将其用compress压缩，生成一个uncompress压缩过的包，包名为all.tar.Z  

**# tar -Zxf all.tar.Z**  

这条命令是将上面产生的包解开  

<strong>-C</strong>, <strong>--directory</strong>=<u>DIR</u>  

Change to <u>DIR</u> before performing any operations. This option is order-sensitive, i.e. it affects all options that follow.  

<strong>--exclude</strong>=<u>PATTERN</u>  

Exclude files matching <u>PATTERN</u>, a <strong>glob</strong>(3)-style wildcard pattern.  

#### 例子  

**范例一：将整个/etc目录下的文件全部打包成为 /tmp/etc.tar**  

\# tar -cvf /tmp/etc.tar /etc     &lt;==仅打包，不压缩  
# tar -zcvf /tmp/etc.tar.gz /etc  &lt;==打包后，以 gzip 压缩  
# tar -jcvf /tmp/etc.tar.bz2 /etc  &lt;==打包后，以 bzip2 压缩  

在参数f之后的文件名是自己取的，我们习惯上都用.tar 来作为辨识。  
如果加z参数，则以.tar.gz 或.tgz作为gzip压缩格式  
如果加j参数，则以.tar.bz2作为压缩格式  
上述指令在执行时，会显示一个警告信息：tar: Removing leading \`/' from member names,那是关于绝对路径的特殊设定。  

**范例二：查阅上述 /tmp/etc.tar.gz 文件内有哪些文件**  
# tar -ztvf /tmp/etc.tar.gz  
由於我们使用gzip压缩，所以要查阅该tar file内的文件时，就得要加上z这个参数了。  

**范例三：将 /tmp/etc.tar.gz 文件解压缩到/usr/local/src目录**  
# cd /usr/local/src  
[root@linux src]# tar -zxvf /tmp/etc.tar.gz  
在预设的情况下，我们可以将压缩档在任何地方解开的。以这个范例来说，我先将工作目录变换到/usr/local/src，并且解开/tmp/etc.tar.gz，则解压到/usr/local/src/etc。另外，如果您进入/usr/local/src/etc则会发现，该目录下的文件属性与/etc/可能会有所不同。  

**范例四：我只想要将/tmp/etc.tar.gz内的etc/passwd解开而已**  
[root@linux tmp]# tar -zxvf /tmp/etc.tar.gz etc/passwd  
我可以透过 tar -ztvf 来查阅 tarfile 内的文件名称，如果单只要一个文件，就可以透过这个方式来下达。  

注意到：etc.tar.gz内的根目录/是被拿掉了的  

**范例五：将/etc/内的所有文件备份下来，并且保存其权限**  
# tar -zxvpf /tmp/etc.tar.gz /etc  
选项-p：保留原本文件的属性  

**范例六：在/home当中，比2005/06/01新的文件才备份**  
# tar -N '2005/06/01' –zcvf  home.tar.gz /home  

**范例七：我要备份/home, /etc，但不要/home/dmtsai**  
# tar --exclude /home/dmtsai -zcvf myfile.tar.gz /home/ /etc/  

**范例八：将/etc/打包后直接解开在/tmp底下，而不产生文件**  
# cd /tmp  
[root@linux tmp]# tar -cvf - /etc | tar -xvf -  
这个动作有点像是cp -r /etc /tmp。  
要注意的地方在于输出变成-，而输入也变成-，又有一个|存在。这分别代表 standard output, standard input与管道命令。  

#### 问题  

tar Jcf test.tar.xz test在ubuntu失败，将虚拟机ubuntu文件夹映射到windows、然后windows cygwin使用同一条命令成功。原因：上述test目录是一个ln -s创建的链接文件，不是真实目录，因此在ubuntu压缩出错，在windows会根据ln -s查找真实文件？可以正常压缩。  

#### tar --help  

**tar** [-] A --catenate --concatenate | c --create | d --diff --compare | --delete | r --append | t --list | --test-label | u --update | x --extract --get [options] [pathname ...]  

Main operation mode  

**-c, --create   create a new archive,建立新的压缩文件**  

**-x, --extract, --get   extract files from an archive,从压缩的文件中提取文件**  

-t, --list   list the contents of an archive显示压缩文件的内容。注:选项c/x/t 仅能存在一个，不可同时存在，因为不可能同时压缩与解压缩。  

-A, --catenate, --concatenate  append **tar** files to an archive,新增压缩文件到**已存在的**压缩  

-B 设置区块大小  

-b 设置区块数目  

**-C**, --directory=DIR change to directory DIR。**解压到-C指定的目录，C:change to directory,首字母c**  

-d, --diff, --compare   find differences between archive and file system,记录文件的差别  

--delete   delete from the archive (not on mag tapes!)  

-r, --append   append files to the end of an archive,添加文件到已经压缩的文件  

--test-label   test the archive volume label and exit  

-u, --update   only append files newer than copy in archive  

**-f, --file ARCHIVE  use archive file or device ARCHIVE,指定压缩文件名。注意，在f之后要立即接文件名，不要再加其他参数。例如使用”tar -zcvfP tfile.tgz sfile”就是错误的写法，要写成”tar -zcvPf tfile.tgz sfile”才对。**  

**-v, --verbose   verbosely list files processed,显示操作过程**  

**-j, --bzip2, 支持bzip2解压文件，tar.bz2**  

**-J, --xz**  

-l 文件系统边界设置  

-k 保留原有文件不覆盖  

-m 保留文件不被覆盖  

-W 确认压缩文件的正确性  

**-z, --gzip, --gunzip --ungzip, 支持gzip解压文件，tar.gz**  

**-Z 支持compress解压文件**  

-p ：使用原文件的原来属性(属性不会依据使用者而变)  

-P ：可以使用绝对路径来压缩  

-N ：比后面接的日期(yyyy/mm/dd)还要新的才会被打包进新建的文件中  

--exclude FILE：在压缩的过程中，不要将 FILE 打包  

### 3) zip、.rar、.7z  

#### 1、小结  

.unzip	解压，unzip FileName.zip  

.zip	压缩，zip FileName.zip DirName  //例：zip all.zip \*.jpg，将所有.jpg的文件压缩成一个zip包  

.unrar	解压，unrar x FileName.rar或rar x FileName.rar  // unrar x和rar x的结果是一样的  

.rar	压缩，rar a FileName.rar DirName  //例：rar a all \*.jpg，将所有.jpg的文件压缩成一个rar包，名为all.rar，该程序会将.rar扩展名将自动附加到包名后。  

小结：  

1、相同：rar、unzip的l/v参数的含义是一样的，unzip -l file.zip / rar l file.rar，unzip的参数前要加-，rar不需要加。  

2、不同：rar的x参数是解压，unzip的x参数是排除的意思。  

3、rar既可以用于压缩，也可以用于解压缩，unrar用于解压缩，rar/unrar使用l/v/e/x参数含义是一样的。  

4、zip用于压缩，unzip用于解压。x参数表示排除，和rar/unrar的x参数意义不同。  

使用之前先安装  

安装 sudo apt install rar unrar  

卸载 sudo apt remove rar unrar  

#### 1、unzip / zip使用 分析  

.unzip	解压，unzip FileName.zip  

.zip	压缩，zip FileName.zip DirName  //例：zip all.zip \*.jpg，将所有.jpg的文件压缩成一个zip包  

解压：  

\$ unzip 8223A-UU.zip //默认解压到当前目录  

\$ unzip 8223A-UU.zip -d 8233A  //指定解压目录。相对路径，解压到当前路径下的8233A目录下  

\$ unzip 8223A-UU.zip -d /cygdrive/h/F/work/ozt/realtek/8223A-UU/hahaha //绝对路径  

列出压缩包里的文件信息：  

\$ unzip -v 8223A-UU-1.zip // -v/-l列举压缩包内容。-v更详细，-v列举详细信息，-l列举简短信息  

Archive:  8223A-UU-1.zip  

Length   Method    Size  Cmpr    Date    Time   CRC-32   Name  

--------  ------  ------- ---- ---------- ----- --------  ----  

1608842  Defl:N  1512861   6% 12-09-2020 13:40 a6057e3f  8223A-UU QRCT?+?-?+?.docx  

8124  Defl:N      996  88% 12-15-2020 11:49 186a1e1a  8223A-UU\_V1.4\_ozt\_20181120.bin  

3530655  Defl:N  3528164   0% 12-15-2020 11:38 869f01c1  QCA1023\_Win7\_usb\_+?????.rar  

36779472  Defl:N 36784888   0% 12-15-2020 11:42 1a759808  qcmbr.rar  

6278092  Defl:N  5427845  14% 12-15-2020 11:57 e188a82a  ????.zip  

--------          -------  ---                            -------  

48205185         47254754   2%                            5 files  

\$ unzip -v 8223A-UU-2.zip  

Archive:  8223A-UU-2.zip  

Length   Method    Size  Cmpr    Date    Time   CRC-32   Name  

--------  ------  ------- ---- ---------- ----- --------  ----  

0  Stored        0   0% 03-17-2021 18:49 00000000  **8223A-UU-2/** //以’/’结尾说明是文件夹  

1608842  Defl:N  1512861   6% 12-09-2020 13:40 a6057e3f  **8223A-UU-2/** 8223A-UU QRCT?+?-?+?.docx  

8124  Defl:N      996  88% 12-15-2020 11:49 186a1e1a  **8223A-UU-2/** 8223A-UU\_V1.4\_ozt\_20181120.bin  

3530655  Defl:N  3528164   0% 12-15-2020 11:38 869f01c1  **8223A-UU-2/** QCA1023\_Win7\_usb\_+?????.rar  

36779472  Defl:N 36784888   0% 12-15-2020 11:42 1a759808  **8223A-UU-2/** qcmbr.rar  

6278092  Defl:N  5427845  14% 12-15-2020 11:57 e188a82a  **8223A-UU-2/**????.zip  

--------          -------  ---                            -------  

48205185         47254754   2%                            6 files  

分析：  

0  Stored        0   0% 03-17-2021 18:49 00000000  **8223A-UU-2/** //以’/’结尾说明是文件夹，和8223A-UU-1相比，多了这一行，说明8223A-UU-2.zip里面有一个名为8223A-UU-2的文件夹；里面的文件Name都是以8223A-UU-2/\*开头，说明所有文件都存放在8223A-UU-2/文件夹下。  

\$ unzip -v new.zip  

Archive:  new.zip  

Length   Method    Size  Cmpr    Date    Time   CRC-32   Name  

--------  ------  ------- ---- ---------- ----- --------  ----  

0  Stored        0   0% 03-17-2021 18:56 00000000  new\_test/  

47255622  Defl:N 47262426   0% 03-17-2021 18:44 f88b211d  new\_test/8223A-UU-1.zip  

47255888  Defl:N 47262582   0% 03-17-2021 18:49 a5336728  new\_test/8223A-UU-2.zip  

0  Stored        0   0% 03-17-2021 18:56 00000000  new\_test/hahah/  

47255888  Defl:N 47262582   0% 03-17-2021 18:49 a5336728  **new\_test/hahah/** inner.zip  

27  Defl:N       32 -19% 03-17-2021 18:59 fe1ea868  readme.txt  

--------          -------  ---                            -------  

141767425         141787622   0%                            6 files  

分析：**new\_test/hahah/** inner.zip，说明inner.zip存放在new.zip里的**new\_test/hahah/** 目录下，  

即new.zip/new\_test/hahah/inner.zip。  

qdir等等打开zip的文件浏览器就是以：H:\F\work\ozt\realtek\8223A-UU\new.zip\new\_test\hahah\inner.zip的方式来显示压缩文件路径的。  

\$ unzip new.zip  

解压后目录结构如下：  

\$ tree  

├── new\_test  

│&nbsp;&nbsp; ├── 8223A-UU-1.zip  

│&nbsp;&nbsp; ├── 8223A-UU-2.zip  

│&nbsp;&nbsp; └── hahah  

│&nbsp;&nbsp;     └── inner.zip  

└── readme.txt  

#### 1、rar / unrar 使用  

.unrar	解压，unrar x FileName.rar或rar x FileName.rar  // rar也可以解压，unrar x和rar x的结果是一样的  

.rar	压缩，rar a FileName.rar DirName  //例：rar a all \*.jpg，将所有.jpg的文件压缩成一个rar包，名为all.rar，该程序会将.rar扩展名将自动附加到包名后。  

解压:  

**x 带路径解压文档中内容到当前目录(常用)**  

例:**rar x test.rar**。  

**这样解压的话，dir1就会保持原来的目录结构。**  

**e 将文件解压到当前目录**  

例:rar e test.rar //不实用  

注:用e解压的话，**不能保持压缩前的目录结构，如果想保持压缩前的目录结构，用x解压。**  

压缩：  

**a 添加文件到操作文档**  

例:**rar a test.rar file1.txt** 若test.rar文件不存在，则打包file1.txt文件成test.rar  

例:rar a test.rar file2.txt 若test.rar文件已经存在，则添加file2.txt文件到test.rar中(这样test.rar中就有两个文件了)  

注：如果操作文档中已有某文件的一份拷贝，则a命令更新该文件，对目录也可以进行操作  

例:**rar a test.rar dir1**  

#### 1、7z / 7za 使用  

\$ **apt install p7zip-full**  

注：7z和7za用法是一样的，结果也一样。  

解压缩  
**\$ 7z x /home/admin/images/afish.7z   
\$ 7z x /home/admin/images/afish.7z -r -o/home/admin/images** //解压到指定目录  
参数含义：  
x 代表解压缩文件，并且是**按原始目录树解压**(还有个参数e也是解压缩文件，但其会将所有文件都解压到根下，而不是自己原有的文件夹下)  
-r 表示递归解压缩所有的子文件夹  
-o解压到指定目录，-o后是没有空格的，直接接目录。  

压缩  
**\$ 7z a -r afish.7z /home/admin/images/afish/\*  
\$ 7z a -t7z -r afish.7z /home/admin/images/afish/\***  
参数含义：  
a 代表添加文件/文件夹到压缩包  
-t 是指定压缩类型，这里定为7z，可不指定，因为7za默认压缩类型就是7z。  
-r 表示递归所有的子文件夹  
afish.7z 是压缩好后的压缩包名  
/home/admin/images/afish/\*：是压缩目标。  
注意：7za不仅仅支持.7z压缩格式，还支持.tar.bz2等压缩类型的。如上所述，用-t指定即可。  

#### help帮助  

##### unzip  

**\$ unzip --help**  

UnZip 6.00 of 20 April 2009, by Info-ZIP.  Maintained by C. Spieler.  Send  

bug reports using http://www.info-zip.org/zip-bug.html; see README for details.  

Usage: unzip [-Z] [-opts[modifiers]] file[.zip] [list] [-x xlist] [-d exdir]  

Default action is to extract files in list, except those in xlist, to exdir;  

file[.zip] may be a wildcard.  -Z =&gt; ZipInfo mode ("unzip -Z" for usage).  

-p  extract files to pipe, no messages     -l  list files (short format)  

-f  freshen existing files, create none    -t  test compressed archive data  

-u  update files, create if necessary      -z  display archive comment only  

-v  list verbosely/show version info       -T  timestamp archive to latest  

-x  exclude files that follow (in xlist)   -d  extract files into exdir  

modifiers:  

-n  never overwrite existing files         -q  quiet mode (-qq =&gt; quieter)  

-o  overwrite files WITHOUT prompting      -a  auto-convert any text files  

-j  junk paths (do not make directories)   -aa treat ALL files as text  

-U  use escapes for all non-ASCII Unicode  -UU ignore any Unicode fields  

-C  match filenames case-insensitively     -L  make (some) names lowercase  

-X  restore UID/GID info                   -V  retain VMS version numbers  

-K  keep setuid/setgid/tacky permissions   -M  pipe through "more" pager  

See "unzip -hh" or unzip.txt for more help.  Examples:  

unzip data1 -x joe   =&gt; extract all files except joe from zipfile data1.zip  

unzip -p foo | more  =&gt; send contents of foo.zip via pipe into program more  

unzip -fo foo ReadMe =&gt; quietly replace existing ReadMe if archive file newer  

**\$ unzip -hh** //更详细的帮助  

##### zip  

**\$ zip**  

Copyright (c) 1990-2008 Info-ZIP - Type 'zip "-L"' for software license.  

Zip 3.0 (July 5th 2008). Usage:  

zip [-options] [-b path] [-t mmddyyyy] [-n suffixes] [zipfile list] [-xi list]  

The default action is to add or replace zipfile entries from list, which  

can include the special name - to compress standard input.  

If zipfile and list are omitted, zip compresses stdin to stdout.  

-f   freshen: only changed files  -u   update: only changed or new files  

-d   delete entries in zipfile    -m   move into zipfile (delete OS files)  

-r   recurse into directories     -j   junk (don't record) directory names  

-0   store only                   -l   convert LF to CR LF (-ll CR LF to LF)  

-1   compress faster              -9   compress better  

-q   quiet operation              -v   verbose operation/print version info  

-c   add one-line comments        -z   add zipfile comment  

-@   read names from stdin        -o   make zipfile as old as latest entry  

-x   exclude the following names  -i   include only the following names  

-F   fix zipfile (-FF try harder) -D   do not add directory entries  

-A   adjust self-extracting exe   -J   junk zipfile prefix (unzipsfx)  

-T   test zipfile integrity       -X   eXclude eXtra file attributes  

-y   store symbolic links as the link instead of the referenced file  

-e   encrypt                      -n   don't compress these suffixes  

-h2  show more help  

##### rar  

**\$ rar**  

用法: **rar** <command> -<switch 1=""> -<switch n=""> <archive> <files...> &lt;@listfiles...&gt; <path\_to\_extract\>  

&lt;**Commands**&gt;  

a             添加文件到压缩文档  

c             添加添加压缩文档注释  

ch           更改压缩文档参数  

cw            写入压缩文档注释到文件  

d             从压缩文档删除文件  

e             提取文件不带压缩路径  

f             刷新压缩文档中的文件  

i[par]=<str>  在压缩文档里查找字符串  

k             锁定压缩文档  

l[t[a],b]     列出压缩文档内容 [technical[all], bare]  

m[f]         移动到压缩文档 [仅文件]  

p             打印文件到 stdout  

r             修复压缩文档  

rc            重新构建丢失的卷  

rn            重命名归档的文件  

rr[N]         添加数据恢复记录  

rv[N]         创建恢复卷  

s[name|-]     转换压缩文档到或从 SFX  

t             测试压缩文档的文件  

u             更新压缩文档中的文件  

v[t[a],b]     详细列出压缩文档的内容 [technical[all],bare]  

x             解压文件带完整路径  

##### unrar  

**# unrar**  

UNRAR 5.30 beta 2 freeware      Copyright (c) 1993-2015 Alexander Roshal  

Usage: unrar <command> -<switch 1=""> -<switch n=""> <archive> <files...> &lt;@listfiles...&gt; <path\_to\_extract\>  

&lt;**Commands**&gt;  

e             Extract files without archived paths  

l[t[a],b]     List archive contents [technical[all], bare]  

p             Print file to stdout  

t             Test archive files  

v[t[a],b]     Verbosely list archive contents [technical[all],bare]  

x             Extract files with full path  

&lt;**Switches**&gt;  

\-             Stop switches scanning  

@[+]          Disable [enable] file lists  

ad            Append archive name to destination path  

ag[format]    Generate archive name using the current date  

ai            Ignore file attributes  

ap<path>      Set path inside archive  

c-            Disable comments show  

cfg-          Disable read configuration  

cl            Convert names to lower case  

cu            Convert names to upper case  

dh            Open shared files  

ep            Exclude paths from names  

ep3           Expand paths to full including the drive letter  

f             Freshen files  

id[c,d,p,q]   Disable messages  

ierr          Send all messages to stderr  

inul          Disable all messages  

kb            Keep broken extracted files  

n<file>       Additionally filter included files  

n@            Read additional filter masks from stdin  

n@<list>      Read additional filter masks from list file  

o[+|-]        Set the overwrite mode  

ol[a]         Process symbolic links as the link [absolute paths]  

or            Rename files automatically  

ow            Save or restore file owner and group  

p[password]   Set password  

p-            Do not query password  

r             Recurse subdirectories  

sc<chr>[obj]  Specify the character set  

sl<size>      Process files with size less than specified  

sm<size>      Process files with size more than specified  

ta<date>      Process files modified after <date> in YYYYMMDDHHMMSS format  

tb<date>      Process files modified before <date> in YYYYMMDDHHMMSS format  

tn<time>      Process files newer than <time>  

to<time>      Process files older than <time>  

ts<m,c,a>[N]  Save or restore file time (modification, creation, access)  

u             Update files  

v             List all volumes  

ver[n]        File version control  

vp            Pause before each volume  

x<file>       Exclude specified file  

x@            Read file names to exclude from stdin  

x@<list>      Exclude files listed in specified list file  

y             Assume Yes on all queries  

##### 7z  

**# 7z --help**  

7-Zip [64] 16.02 : Copyright (c) 1999-2016 Igor Pavlov : 2016-05-21  

p7zip Version 16.02 (locale=en\_US.UTF-8,Utf16=on,HugeFiles=on,64 bits,4 CPUs Intel(R) Core(TM) i3-7100 CPU @ 3.90GHz (906E9),ASM,AES-NI)  

**Usage: 7z <command> [<switches>...] <archive\_name> [<file\_names>...] [&lt;@listfiles...&gt;]**  

**<commands>**  

a : Add files to archive  

b : Benchmark  

d : Delete files from archive  

e : Extract files from archive (without using directory names)  

h : Calculate hash values for files  

i : Show information about supported formats  

l : List contents of archive  

rn : Rename files in archive  

t : Test integrity of archive  

u : Update files to archive  

x : eXtract files with full paths  

**<switches>**  

-- : Stop switches parsing  

-ai[r[-|0]]{@listfile|!wildcard} : Include archives  

-ax[r[-|0]]{@listfile|!wildcard} : eXclude archives  

-ao{a|s|t|u} : set Overwrite mode  

-an : disable archive\_name field  

-bb[0-3] : set output log level  

-bd : disable progress indicator  

-bs{o|e|p}{0|1|2} : set output stream for output/error/progress line  

-bt : show execution time statistics  

-i[r[-|0]]{@listfile|!wildcard} : Include filenames  

-m{Parameters} : set compression Method  

-mmt[N] : set number of CPU threads  

-o{Directory} : set Output directory  

-p{Password} : set Password  

-r[-|0] : Recurse subdirectories  

-sa{a|e|s} : set Archive name mode  

-scc{UTF-8|WIN|DOS} : set charset for for console input/output  

-scs{UTF-8|UTF-16LE|UTF-16BE|WIN|DOS|{id}} : set charset for list files  

-scrc[CRC32|CRC64|SHA1|SHA256|\*] : set hash function for x, e, h commands  

-sdel : delete files after compression  

-seml[.] : send archive by email  

-sfx[{name}] : Create SFX archive  

-si[{name}] : read data from stdin  

-slp : set Large Pages mode  

-slt : show technical information for l (List) command  

-snh : store hard links as links  

-snl : store symbolic links as links  

-sni : store NT security information  

-sns[-] : store NTFS alternate streams  

-so : write data to stdout  

-spd : disable wildcard matching for file names  

-spe : eliminate duplication of root folder for extract command  

-spf : use fully qualified file paths  

-ssc[-] : set sensitive case mode  

-ssw : compress shared files  

-stl : set archive timestamp from the most recently modified file  

-stm{HexMask} : set CPU thread affinity mask (hexadecimal number)  

-stx{Type} : exclude archive type  

-t{Type} : Set type of archive  

-u[-][p#][q#][r#][x#][y#][z#][!newArchiveName] : Update options  

-v{Size}[b|k|m|g] : Create volumes  

-w[{path}] : assign Work directory. Empty path means a temporary directory  

-x[r[-|0]]{@listfile|!wildcard} : eXclude filenames  

-y : assume Yes on all queries  

注：**x是commands，-x是Switches，x表示解压，-x表示排除。**  

### tar.xz格式  

tar.xz是目前压缩率最高的之一,20150122  

**解压xz格式文件**  

方法一：需要用到两步命令，首先利用 xz-utils 的 xz 命令将 linux-3.12.tar.xz 解压为 linux-3.12.tar，其次用 tar 命令将 linux-3.12.tar 完全解压。  

xz -d linux-3.12.tar.xz  

tar -xf linux-3.12.tar  

方法二：推荐  

**tar -Jxf linux-3.12.tar.xz** //解压到linux-3.12目录  

**创建xz格式文件**  
方法一：也是用到两步命令，首先利用 tar 命令将 linux-3.12 文件夹打包成 linux-3.12.tar，其次用 xz-utils 的xz命令将linux-3.12.tar 压缩成 linux-3.12.tar.xz。  

tar -cf linux-3.12.tar linux-3.12/  

xz -z linux-3.12.tar  

方法二：推荐  

**tar -Jcf linux-3.12.tar.xz linux-3.12/**  

**XZ Utils** 是为 POSIX 平台开发具有高压缩率的工具。它使用 LZMA2 压缩算法，生成的压缩文件比 POSIX 平台传统使用的gzip、bzip2 生成的压缩文件更小，而且解压缩速度也很快。最初 XZ Utils 的是基于 LZMA-SDK 开发，但是 LZMA-SDK 包含了一些WINDOWS 平台的特性，所以 XZ Utils 为以适应 POSIX 平台作了大幅的修改。XZ Utils 的出现也是为了取代 POSIX 系统中旧的LZMA Utils。  

XZ Utils 主要包含了下列部分：  

1.命令行程序 xz，用来生成和解压缩 .xz 压缩文件。  

2.一组实用的脚本工具 (xzcat, xdiff, xzgrep 等)提供浏览，查找以及比较 .xz 文件内容等功能。  

3.liblzma压缩库，提供算法的实现和近似于 ZLIB 的编程接口。  

4.提供对 LZMA Utils 的一些兼容  

![](images/0fc38174e9af8b0fa5f2641e9b44c36b04ecf139aa7af48c9a8f06b066117484.jpg)  

认识tar.xz格式文件是在Linux内核的官方网站上，比如最新的Linux内核3.12，就是.xz后缀的文件。  

根据维基百科的解释， xz 是一个使用 LZMA压缩算法的无损数据压缩文件格式。和gzip与bzip2一样，同样支持多文件压缩，但是约定不能将多于一个的目标文件压缩进同一个档案文件。相反，xz通常作为一种归档文件自身的压缩格式，例如使用tar或cpioUnix程序创建的归档。xz 在GNU coreutils(版本 7.1 或更新)中被使用。xz 作为压缩软件包被收录在 Fedora (自Fedora 12起), Arch Linux, FreeBSD、 Slackware Linux、CRUX 和 Funtoo中。  

由于 xz 文件格式的压缩率更高，已在 Linux 各发行版中广泛使用。最典型的就是Linux内核，3.12版本的xz压缩包仅72.85MB，解压后能达到518.77MB。  

XZ Utils的官方网站为：[http://tukaani.org/xz/](http://tukaani.org/xz/)。  

直接标识的很清楚，XZ压缩程序，而且好像我的Ubuntu已经自带的安装好了(没有的话就用 apt-get 安装)！遇事找男人(man一下)呗：man xz 看看怎么操作。  

可以看到，xz的用法为：xz [option]... &nbsp;[file]...  

而对应的操作有：  

-z, --compress&nbsp; &nbsp; Compress. &nbsp;This is the default operation mode when no operation mode option is specified and no other operation &nbsp;mode &nbsp;is&nbsp;implied from the command name (for example, unxz implies --decompress).压缩，而且这是默认的操作，也就是说没有操作数的话 xz 加上文件就是压缩！(unxz 可以用来解压)  
-d, --decompress, --uncompress&nbsp; &nbsp;Decompress.解压缩。和 -z 效果相反  
-t, --test   &nbsp;Test &nbsp;the integrity of compressed files. &nbsp;This option is equivalent to --decompress --stdout except that the decompressed&nbsp;data is discarded instead of being written to standard output. &nbsp;No files are created or removed.  
测试压缩文件的完整性，这个操作不会生成解压缩文件。  
-l, --list   Print information about compressed files. &nbsp;No uncompressed output is produced, and no files are created or &nbsp;removed. &nbsp; In&nbsp;list mode, the program cannot read the compressed data from standard input or from other unseekable sources.  

这个操作会打印文件的信息，不会生成解压缩文件！  

所以，我们从内核官网下载的压缩文件可以使用下面两个操作进行解压：  

1.首先使用xz解压 tar.xz文件： &nbsp;xz &nbsp;-d &nbsp;&nbsp;linux-3.8.4.tar.xz  

这个操作会将linux-3.8.4.tar.xz文件解压成&nbsp;linux-3.8.4.tar，然后我们再对&nbsp;linux-3.8.4.tar 进行解压。  

【注】：使用 xz 进行压缩和解压过程中都会直接在原文件上进行，比如说对 tar.xz 解压后直接就剩下 tar 了，而没有了原 tar.xz 文件。可以加 -k 参数(keep)进行保留原文件  

2.对linux-3.8.4.tar解压：tar -xvf &nbsp;linux-3.8.4.tar&nbsp;&nbsp; 操作完成  

最后再补充下&nbsp;xz utils 的知识：  

xz utils 是 lzma utils 的下一代lzma utils 改名 xz utils。  
压缩时 xz utils 耗时比 bzip2 长一倍，  
压缩时 xz utils 耗时是 lzma utils 一半，  
压缩时 xz utils 生成文件体积是 bzip2 的一半，  
压缩时 xz utils 生成文件体积比 lzma utils 略大，  
解压时 xz utils 耗时是 bzip2 的三分之一，  
解压时 xz utils 速度比 lzma utils 略快，  
解压时 xz utils 耗时仅比 gzip 多一倍。  
压缩时 xz utils 使用 \*.xz 格式 生成文件 比 \*.lzma 格式 略大，  
测试样本较小，多次测试结果有出入，无法判断 xz utils 使用 \*.xz 与 \*.lzma 格式 压缩与解压时间 谁占优势。  

到目前为止，lzma utils 的压缩率仍是最大的，xz utils 解压时间占优势。  
一个 xz 文件格式的实现XZ 实用程序已可在网上自由获得。GNU tar自版本1.22起使用这一软件透明支持xz文件格式(就如同其处理gzip格式或者bzip2格式一样)。 &nbsp;随着大量软件进入了公有领域(例如 liblzma等) 程序的4.999.9beta版本实现在GNU LGPL 和 GNU GPL条款下发布。  
7-Zip在9.04 beta版支持了xz文件格式，也就是说在windows下遇到 xz 压缩文件可以使用 7-Zip 解压。  

### gzip, gunzip, zcat  

**gzip** [-acdfhklLnNrtvV19 ] [--rsyncable] [-S suffix] [name ...]  

**gunzip** [-acfhklLnNrtvV ] [-S suffix] [name ...]  

**zcat** [-fhLV] [name ... ]  

gzip是在Linux系统中经常使用的一个对文件进行压缩和解压缩的命令，既方便又好用。gzip不仅可以用来压缩大的、较少使用的文件以节省磁盘空间，还可以和tar命令一起构成Linux操作系统中比较流行的压缩文件格式。据统计，gzip命令对文本文件有60%～70%的压缩率。  

**选项和参数：**  

-a或--ascii&nbsp;　使用ASCII文字模式。  

-c或--stdout或--to-stdout&nbsp;　把压缩后的文件输出到标准输出设备，不去更动原始文件。  

-d或--decompress或----uncompress&nbsp;　解开压缩文件。  

-f或--force&nbsp;　强行压缩文件。不理会文件名称或硬连接是否存在以及该文件是否为符号连接。  

-h或--help&nbsp;　在线帮助。  

-k --keep  Keep (don't delete) input files during compression or decompression.  

-l或--list&nbsp;　列出压缩文件的相关信息。  

-L或--license&nbsp;　显示版本与版权信息。  

-n或--no-name&nbsp;　压缩文件时，不保存原来的文件名称及时间戳记。  

-N或--name&nbsp;　压缩文件时，保存原来的文件名称及时间戳记。  

-q或--quiet&nbsp;　不显示警告信息。  

-r或--recursive&nbsp;　递归处理，将指定目录下的所有文件及子目录一并处理。  

-S&lt;压缩字尾字符串&gt;或--suffix&lt;压缩字尾字符串&gt;&nbsp;　更改压缩字尾字符串。  

-t或--test&nbsp;　测试压缩文件是否正确无误。  

-v或--verbose&nbsp;　显示指令执行过程。  

-V或--version&nbsp;　显示版本信息。  

-num&nbsp;用指定的数字num调整压缩的速度，-1或--fast表示最快压缩方法(低压缩比)，-9或--best表示最慢压缩方法(高压缩比)。系统缺省值为6。  

**使用实例：**  

范例一：将 /etc/man.config 复制到 /tmp ，并且以gzip压缩  

\# cd /tmp  

[root@linux tmp]# cp /etc/man.config .  

[root@linux tmp]# gzip man.config  

此时 man.config 会变成 man.config.gz  

范例二：将范例一的文件内容读出来  

[root@linux tmp]# zcat man.config.gz  

此时萤幕上会显示 man.config.gz 解压缩之后的文件内容  

范例三：将范例一的文件解压缩  

[root@linux tmp]# gzip -d man.config.gz  

范例四：将范例三解开的 man.config 用最佳的压缩比压缩，并保留原本的文件  

[root@linux tmp]# gzip -9 -c man.config &gt; man.config.gz  

**实例1：把test6目录下的每个文件压缩成.gz文件**  

[root@localhost&nbsp;test6]#&nbsp;ll  

总计&nbsp;604  

---xr--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;linklog.log  

---xr--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-30&nbsp;08:39&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2014.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2015.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2016.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2017.log  

[root@localhost&nbsp;test6]#&nbsp;gzip&nbsp;\*  

[root@localhost&nbsp;test6]#&nbsp;ll  **//注：源文件被删除了,使用选项-k可以保留源文件**  

总计&nbsp;28  

---xr--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;1341&nbsp;11-30&nbsp;08:39&nbsp;linklog.log.gz  

---xr--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;1341&nbsp;11-30&nbsp;08:39&nbsp;log2012.log.gz  

-rw-r--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;&nbsp;&nbsp;70&nbsp;11-30&nbsp;08:39&nbsp;log2013.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2014.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2015.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2016.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2017.log.gz  

**实例2：把例1中每个压缩的文件解压，并列出详细的信息**  

[root@localhost&nbsp;test6]#&nbsp;ll  

总计&nbsp;28  

---xr--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;1341&nbsp;11-30&nbsp;08:39&nbsp;linklog.log.gz  

---xr--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;1341&nbsp;11-30&nbsp;08:39&nbsp;log2012.log.gz  

-rw-r--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;&nbsp;&nbsp;70&nbsp;11-30&nbsp;08:39&nbsp;log2013.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2014.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2015.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2016.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2017.log.gz  

[root@localhost&nbsp;test6]#&nbsp;gzip&nbsp;-dv&nbsp;\*  

linklog.log.gz:&nbsp;&nbsp;99.6%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;linklog.log  

log2012.log.gz:&nbsp;&nbsp;99.6%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;log2012.log  

log2013.log.gz:&nbsp;&nbsp;47.5%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;log2013.log  

log2014.log.gz:&nbsp;&nbsp;&nbsp;0.0%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;log2014.log  

log2015.log.gz:&nbsp;&nbsp;&nbsp;0.0%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;log2015.log  

log2016.log.gz:&nbsp;&nbsp;&nbsp;0.0%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;log2016.log  

log2017.log.gz:&nbsp;&nbsp;&nbsp;0.0%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;log2017.log  

[root@localhost&nbsp;test6]#&nbsp;ll  **//注：同样，源文件被删除了,使用选项-k可以保留源文件**  

总计&nbsp;604  

---xr--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;linklog.log  

---xr--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-30&nbsp;08:39&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2014.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2015.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2016.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2017.log  

**实例3：详细显示例1中每个压缩的文件的信息，并不解压**  

[root@localhost&nbsp;test6]#&nbsp;gzip&nbsp;-l&nbsp;\*  

compressed&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;uncompressed&nbsp;&nbsp;ratio&nbsp;uncompressed\_name  

1341&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;302108&nbsp;&nbsp;99.6%&nbsp;linklog.log  

1341&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;302108&nbsp;&nbsp;99.6%&nbsp;log2012.log  

70&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;&nbsp;47.5%&nbsp;log2013.log  

32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0.0%&nbsp;log2014.log  

32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0.0%&nbsp;log2015.log  

32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0.0%&nbsp;log2016.log  

32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;0.0%&nbsp;log2017.log  

2880&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;604277&nbsp;&nbsp;99.5%&nbsp;(totals)  

**实例4：压缩一个tar备份文件，此时压缩文件的扩展名为.tar.gz**  

#&nbsp;ls&nbsp;-al&nbsp;log.tar  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;307200&nbsp;11-29&nbsp;17:54&nbsp;log.tar  

#&nbsp;gzip&nbsp;-r&nbsp;log.tar  

#&nbsp;ls&nbsp;-al&nbsp;log.tar.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;root&nbsp;1421&nbsp;11-29&nbsp;17:54&nbsp;log.tar.gz  

**实例5：递归的压缩目录**  

[root@localhost&nbsp;test6]#&nbsp;ll  

总计&nbsp;604  

---xr--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;linklog.log  

---xr--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-30&nbsp;08:39&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2014.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2015.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2016.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2017.log  

[root@localhost&nbsp;test6]#&nbsp;cd&nbsp;..  

#&nbsp;gzip&nbsp;-rv&nbsp;test6  

test6/log2014.log:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.0%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;test6/log2014.log.gz  

test6/linklog.log:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;99.6%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;test6/linklog.log.gz  

test6/log2015.log:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.0%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;test6/log2015.log.gz  

test6/log2013.log:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;47.5%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;test6/log2013.log.gz  

test6/log2012.log:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;99.6%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;test6/log2012.log.gz  

test6/log2017.log:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.0%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;test6/log2017.log.gz  

test6/log2016.log:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.0%&nbsp;--&nbsp;replaced&nbsp;with&nbsp;test6/log2016.log.gz  

#&nbsp;cd&nbsp;test6  

[root@localhost&nbsp;test6]#&nbsp;ll  

总计&nbsp;28  

---xr--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;1341&nbsp;11-30&nbsp;08:39&nbsp;linklog.log.gz  

---xr--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;1341&nbsp;11-30&nbsp;08:39&nbsp;log2012.log.gz  

-rw-r--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;&nbsp;&nbsp;70&nbsp;11-30&nbsp;08:39&nbsp;log2013.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2014.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2015.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2016.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2017.log.gz  

**说明：** 这样，所有test下面的文件都变成了\*.gz，目录依然存在只是目录里面的文件相应变成了\*.gz.这就是压缩，和打包不同.因为是对目录操作，所以需要加上-r选项，这样也可以对子目录进行递归了.  

**实例6：递归地解压目录**  

[root@localhost&nbsp;test6]#&nbsp;ll  

总计&nbsp;28  

---xr--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;1341&nbsp;11-30&nbsp;08:39&nbsp;linklog.log.gz  

---xr--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;1341&nbsp;11-30&nbsp;08:39&nbsp;log2012.log.gz  

-rw-r--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;&nbsp;&nbsp;70&nbsp;11-30&nbsp;08:39&nbsp;log2013.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2014.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2015.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2016.log.gz  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;11-30&nbsp;08:39&nbsp;log2017.log.gz  

[root@localhost&nbsp;test6]#&nbsp;cd&nbsp;..  

#&nbsp;gzip&nbsp;-dr&nbsp;test6  

#&nbsp;cd&nbsp;test6  

[root@localhost&nbsp;test6]#&nbsp;ll  

总计&nbsp;604  

---xr--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;linklog.log  

---xr--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;302108&nbsp;11-30&nbsp;08:39&nbsp;log2012.log  

-rw-r--r--&nbsp;1&nbsp;mail&nbsp;users&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;61&nbsp;11-30&nbsp;08:39&nbsp;log2013.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2014.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2015.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2016.log  

-rw-r--r--&nbsp;1&nbsp;root&nbsp;mail&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;11-30&nbsp;08:39&nbsp;log2017.log  

[root@localhost&nbsp;test6]#  

### bzip2, bzcat命令  

**# bzip2 [-cdz] 档名**  

**# bzcat 档名.bz2**  

参数：  

-c ：将压缩的过程产生的资料输出到萤幕上  

-d ：解压缩的参数  

-z ：压缩的参数  

-# ：与 gzip 同样的，都是在计算压缩比的参数，-9 最佳，-1 最快  

范例：  

范例一：将/tmp/man.config以bzip2 压缩  

[root@linux tmp]# bzip2 -z man.config  

此时 man.config 会变成 man.config.bz2  

范例二：将范例一的文件内容读出来  

[root@linux tmp]# bzcat man.config.bz2  

此时萤幕上会显示 man.config.bz2 解压缩之后的文件内容  

范例三：将范例一的文件解压缩  

[root@linux tmp]# bzip2 -d man.config.bz2  

范例四：将范例三解开的 man.config 用最佳的压缩比压缩，并保留原本的文件  

[root@linux tmp]# bzip2 -9 -c man.config &gt; man.config.bz2  

### compress  

**compress [-dfvcV] [-b maxbits] [file ...]**  

compress 是一个相当古老的unix 文件压缩指令，压缩后的文件会加上一个.Z 延伸档名以区别未压缩的文件，  

压缩后的文件可以以uncompress 解压.若要将数个文件压成一个压缩档，必须先将文件tar 起来再压缩.由于gzip  

可以产生更理想的压缩比例，一般人多已改用gzip 为文件压缩工具。  

选项和参数：  

c 输出结果至标准输出设备(一般指荧幕)  

f 强迫写入文件，若目的档已经存在，则会被覆盖(force)  

v 将程序执行的讯息印在荧幕上(verbose)  

b 设定共同字串数的上限，以位元计算，可以设定的值为9 至16 bits .由于值越大，能使用的共同字串就越多，  

压缩比例就越大，所以一般使用预设值16 bits (bits)  

d 将压缩档解压缩  

V 列出版本讯息  

范例：  

将source.dat 压缩成source.dat.Z ，若source.dat.Z 已经存在，内容则会被压缩档覆盖.  

\$ compress -f source.dat  //将source.dat 压缩成source.dat.Z ，并列印出压缩比例.  

-v 与-f 可以一起使用  

\$ compress -vf source.dat  

将压缩后的资料输出后再导入target.dat.Z 可以改变压缩档名  

\$ compress -c source.dat &gt; target.dat.Z  

-b 的值越大，压缩比例就越大，范围是9-16 ，预设值是16  

\$ compress -b 12 source.dat  

将source.dat.Z 解压成source.dat ，若文件已经存在，使用者按y 以确定覆盖文件，若使用-df 程序则会自动覆  

盖文件。由于系统会自动加入.Z 为延伸档名，所以source.dat 会自动当作source.dat.Z 处理。  

\$ compress -d source.dat  

\$ compress -d source.dat.Z  

### \*压缩指定目录  

需求：将/work/project/android/platform/call目录压缩为call.tar.gz，保存到/work/backup/android/目录。  

tar -czvf /work/backup/android/call.tar.gz -C /work/project/android/platform call  

**命令参数解析：**  

- -c：创建新的压缩档案（create）。  
- -z：通过 gzip 进行压缩，生成&nbsp;.tar.gz&nbsp;格式。  
- -v：显示压缩过程的详细信息（可选，如果不需要看过程可以去掉）。  
- -f：指定生成的压缩包文件名及路径。  
- -C /work/project/android/platform：关键参数，在打包前先将工作目录切换到该路径。  
- call：指定要打包的目录名称。  

**为什么推荐使用&nbsp;-C&nbsp;参数？**  
如果不使用&nbsp;-C&nbsp;参数，直接写绝对路径（如&nbsp;tar -czvf ... /work/project/android/platform/call），解压时会在当前目录下生成完整的&nbsp;/work/project/android/platform/call&nbsp;这一长串目录结构。使用&nbsp;-C&nbsp;切换到父目录后再打包&nbsp;call，解压时就会直接得到干净的&nbsp;call&nbsp;目录。  

**注意事项：** 在执行命令前，请确保目标保存目录&nbsp;/work/backup/android/&nbsp;已经存在。如果不存在，可以先执行&nbsp;mkdir -p /work/backup/android/&nbsp;创建它。  

### \*解压到指定目录  

tar -xzvf /work/backup/android/call.tar.gz -C /work/project/android/platform  

**命令参数解析：**  

- -x：从归档文件中提取（解压）文件。  
- -z：通过 gzip 进行解压缩。  
- -v：显示详细的解压过程（可选）。  
- -f：指定要解压的压缩包文件名及路径。  
- -C /work/project/android/platform：关键参数，指定将文件解压到的目标目录。  

**重要注意事项：**  
与打包不同，tar&nbsp;命令在执行时**不会自动创建目标目录**。如果&nbsp;/work/project/android/platform这个目录不存在，命令会直接报错（提示&nbsp;Cannot change to directory...）。  

因此，在运行上述解压命令前，请务必先执行以下命令确保目标目录存在：  

mkdir -p /work/project/android/platform  

如果不想记住那么多参数，那就用更直接的方法：使用默认解压，之后再mv重命名或移动到指定目录。  

\$ tar czvf mysql.tar.gz /var/lib/mysql  
压缩的文件，我想解压到当前目录下，而不是绝对路径下，该如何解压？  
tar cxvf mysql.tar.gz的话，会覆盖 /var/lib/mysql下全部文件吧？我现在就一个表坏了，想单独恢复一个表的资料，而不是恢复全部数据库，所以要**解压到指定的目录**，再把那个表资料找出来恢复。  

\$ tar zxvf mysql.tar.gz -C /home/aaa  

这样的话，解压后的目录结构是怎么样的？--/home/aaa/var/lib/mysql/  

**压缩包里所有文件均是相对引用**，解压缩时**总是释放到当前目录**，为的是防止破坏文件系统中重名的文件。所以，楼主的解压缩不会覆盖/var/lib/mysql，只会释放在当前目录，即./var/lib/mysql。如果想**覆盖**的话，在**压缩和解压时**使用-P参数：  
\$ tar zcvf mysql.tar.gz -P /var/lib/mysql  
\$ tar -Pzxvf mysql.tar.gz  

### \*目录参数 -C、-P  

在&nbsp;tar&nbsp;命令中，-C（大写）和&nbsp;-P（大写）是两个功能完全不同、使用场景也截然不同的参数。它们的核心区别在于：**-C&nbsp;用于控制“工作目录”和“路径层级”，而&nbsp;-P&nbsp;用于控制“绝对路径的保留”**。  

以下是它们的详细对比与使用场景：  

**1.&nbsp;-C&nbsp;参数 (Change Directory)**  

- 核心作用：临时切换&nbsp;tar&nbsp;命令的工作目录。它不会自动去除源路径前缀，而是改变了起点位置。  
- 使用场景：  

- 解压时指定目标位置：当你不想把文件解压到当前目录，而是想把它放到特定目录下时使用。例如：tar -xzf backup.tar.gz -C /opt/。  
- 打包时剥离多余的父级路径：如果你只想打包某个文件夹本身，而不想把它的完整绝对路径（如&nbsp;/home/user/data）打包进去，可以先用&nbsp;-C&nbsp;切换到其父目录，再打包该文件夹。例如：tar -czf data.tar.gz -C /home/user data，这样解压后只会得到干净的&nbsp;data&nbsp;目录。  

- 注意事项：-C&nbsp;参数后面必须紧跟一个空格和目标路径。  

**2.&nbsp;-P&nbsp;参数 (Absolute Names)**  

- 核心作用：允许在打包和解压时保留绝对路径（即不移除文件名开头的&nbsp;/&nbsp;号）。  
- 使用场景：  

- 系统级全量备份与恢复：当你在备份整个系统的某些配置或数据时，希望解压时能够原封不动地还原到系统原来的绝对路径下。例如：tar -czPf system\_backup.tar.gz /etc/nginx。  

- 安全警告：默认情况下，出于安全考虑，tar&nbsp;会自动去掉绝对路径前的&nbsp;/，防止恶意压缩包在解压时覆盖系统关键文件。使用&nbsp;-P&nbsp;属于危险操作，如果随意解压带有绝对路径的未知压缩包，可能会导致系统文件被意外覆盖。  

**总结与对比**  



| 特性 | -C(Change Directory) | -P(Absolute Names) |  
| --- | --- | --- |  
| 主要目的 | 改变执行操作的起始目录或输出目录 | 强制保留文件开头的绝对路径 / |  
| 对路径的影响 | 改变相对路径的基准点，使打包结构更干净 | 不改变目录结构，仅决定是否保留根目录 / |  
| 安全性 | 安全，常用于日常操作 | 危险，可能导致系统文件被覆盖 |  
| 典型用法 | tar -czf a.tar.gz -C /path/to parent_dir | tar -czPf b.tar.gz /etc/configs |  



**结合你之前的提问：**  
在你之前压缩&nbsp;call&nbsp;目录并保存为&nbsp;call.tar.gz&nbsp;的场景中，我们使用了&nbsp;-C&nbsp;来剥离冗长的父级路径，让包内只包含干净的&nbsp;call&nbsp;目录；而在解压时同样使用了&nbsp;-C&nbsp;来指定释放的目标位置。这两个操作都没有用到&nbsp;-P，这是最安全且符合常规运维规范的做法。  

### 解压指定文件  

解压指定文件，例如只解压/tmp/etc.tar.gz内的etc/passwd文件  

\$ tar -Jxvf tools.tar.xz tools/Makefile  

也可以解压指定文件夹，  

\$ tar -Jxf tools.tar.xz tools/curl  

使用tar -Jtf tools.tar.xz查看压缩包内有哪些文件，tar -Jtf tools.tar.xz tools/curl查看压缩包内的指定目录。  

### 不压缩指定文件  

我要备份/etc/，但不要/etc/dmtsai  

\# tar --exclude /etc/dmtsai -zcvf myfile.tar.gz /etc/  

### 从压缩tar包中删除文件  

tar --delete -vf xxx.tar file  

注意，这个只能从.tar后缀中删除，如果是.tar.gz则不行。  

### 忽略指定目录/文件  

以tomcat为例，打包的时候要排除tomcat/logs目录，命令如下：  

tar -zcvf tomcat.tar.gz --exclude=tomcat/logs tomcat  

如果要排除多个目录，增加--exclude即可，如下命令排除logs和libs两个目录及文件xiaoshan.txt：  

tar -zcvf tomcat.tar.gz --exclude=tomcat/logs --exclude=tomcat/libs --exclude=tomcat/xiaoshan.txt tomcat  

指定的目录/文件被忽略掉不打进包内。  

注意写的次序：--exclude=要写在被打包的目录的前面、打包后文件的后面。  

## 文件(夹)大小、文件内容统计  

**参考ls、du、df三个命令。**  

### 查看文件大小  

\$du -sh / du -h -d 2 / du -hd2 //查看文件大小，显示两级目录的大小.参考: 1.1.df和du，文件.磁盘空间查看.doc  

\$du -hd1 device / du -hd1 device.tar.gz //查看指定文件的大小  

\$ls -lh  

使用ls -lh命令显示当前目录下的所有文件，其中有一列就是显示这个文件的大小。  

如果要看一个文件夹的大小，可以用du -sh \*  

首先我们使用ls命令，列出当前文件夹下的所有文件和文件夹，然后我们使用cd命令打开我们需要查看文件夹大小的文件夹，然后我们使用du -s命令，此时我们可能会看到一长串的数字，这就是我们先要的文件夹的大小，只不过显示的是文件夹的字节数。  

![](images/d4f2f410ed819c291f7493efa83daccd60915b9aac9739266e4523649b3c7591.jpg)  

很多朋友可能不习惯字节数，不知道它到底是代表多大，此时我们可以再次使用du命令，只不过把后面的参数多加一个h，具体命令是du -sh，然后我们再来看看数值，是不是变了呢，已经变成了以M结尾的数字。  

![](images/b86d59511f6701c9f1358f7fc1c67ff55cb3f86c73ec560e173c88d6876ab10b.jpg)  

当然du命令除了这种用法之外还有其他的用法，那就直接在du -sh /输入你想要查询的文件夹路径即可，例如du -sh /home/fengshenlong/vm就是查询vm文件夹的大小，输入命令即可看到，跟直接进入目录输入的结果是一致的。  

![](images/d647d16ae66552c5314b599e6b28fdddbd3622c94fd47b37460efc8c3a7cf740.jpg)  

当然除了du命令之外还有ls命令也可以查询文件和目录的大小，但是小编使用命令之后查询出来的大小都是4。0k不知道是用法不对还是其他的原因，故在此没有详细的做出介绍，如果有兴趣的朋友可以研究一下它的具体用法。  

![](images/fd21e8dcbe814bc1bbaef866ce17aa69be95b2857d18b089719c5cb762101b05.jpg)  

### 查看磁盘大小  

**\$ df -h**  

### 查看文件夹大小  

当磁盘大小超过标准时会有报警提示，这时如果掌握df和du命令是非常明智的选择。  

df可以查看一级文件夹大小、使用比例、文件系统及其挂入点，但对文件却无能为力。  
du可以查看文件及文件夹的大小。  

两者配合使用，非常有效。比如用df查看哪个一级目录过大，然后用df查看文件夹或文件的大小，如此便可迅速确定症结。  

**df命令可以显示目前所有文件系统的可用空间及使用情形**，请看下列这个例子：  



| [yayug@yayu ~]$ df -hFilesystem Size Used Avail Use% Mounted on/dev/sda1 3。9G 300M 3。4G 8% //dev/sda7 100G 188M 95G 1% /data0/dev/sdb1 133G 80G 47G 64% /data1/dev/sda6 7。8G 218M 7。2G 3% /var/dev/sda5 7。8G 166M 7。2G 3% /tmp/dev/sda3 9。7G 2。5G 6。8G 27% /usrtmpfs 2。0G 0 2。0G 0% /dev/shm |  
| --- |  



参数-h表示使用「Human-readable」的输出，也就是在文件系统大小使用 GB、MB 等易读的格式。  

上面的命令输出的第一个字段(Filesystem)及最后一个字段(Mounted on)分别是文件系统及其挂入点。我们可以看到 /dev/sda1 这个分割区被挂在根目录下。  

接下来的四个字段 Size、Used、Avail、及 Use% 分别是该分割区的容量、已使用的大小、剩下的大小、及使用的百分比。 FreeBSD下，当硬盘容量已满时，您可能会看到已使用的百分比超过 100%，因为 FreeBSD 会留一些空间给 root，让 root 在文件系统满时，还是可以写东西到该文件系统中，以进行管理。  

**du：查询文件或文件夹的磁盘使用空间**  

如果当前目录下文件和文件夹很多，使用不带参数du的命令，可以循环列出所有文件和文件夹所使用的空间。这对查看究竟是那个地方过大是不利的，所以得指定深入目录的层数，参数：--max-depth=，这是个极为有用的参数！如下，注意使用“\*”，可以得到文件的使用空间大小。  

**提醒**：一向命令比linux复杂的FreeBSD，它的du命令指定深入目录的层数却是比linux简化，为 -d。  



| [root@bsso yayu]# du -h --max-depth=1 work/testing27M work/testing/logs35M work/testing[root@bsso yayu]# du -h --max-depth=1 work/testing/*8。0K work/testing/func。php27M work/testing/logs8。1M work/testing/nohup。out8。0K work/testing/testing_c。php12K work/testing/testing_func_reg。php8。0K work/testing/testing_get。php8。0K work/testing/testing_g。php8。0K work/testing/var。php[root@bsso yayu]# du -h --max-depth=1 work/testing/logs/27M work/testing/logs/[root@bsso yayu]# du -h --max-depth=1 work/testing/logs/*24K work/testing/logs/errdate。log_show。log8。0K work/testing/logs/pertime_show。log27M work/testing/logs/show。log |  
| --- |  



值得注意的是，看见一个针对du和df命令异同的文章：《[du df 差异导致文件系统误报解决](http://www.diybl.com/course/6_system/linux/Linuxjs/2008716/133217.html)》。  

du 统计文件大小相加&nbsp;  
&nbsp;&nbsp;&nbsp; df&nbsp; 统计数据块使用情况  

如果有一个进程在打开一个大文件的时候，这个大文件直接被rm 或者mv掉，则du会更新统计数值，df不会更新统计数值，还是认为空间没有释放。直到这个打开大文件的进程被Kill掉。  

如此一来在定期删除 /var/spool/clientmqueue下面的文件时，如果没有杀掉其进程，那么空间一直没有释放。  

使用下面的命令杀掉进程之后，系统恢复。  
&nbsp;&nbsp;&nbsp; fuser -u /var/spool/clientmqueue  

### 文件内容统计  

参考：wc命令  

## 环境变量  

### env   

#### env,设置命令的执行环境  

用法：**env [选项]... [-] [名称=值]... [命令 [参数]...]**  

**Set each NAME to VALUE in the environment and run COMMAND.**  

Mandatory arguments to long options are mandatory for short options too.  

-i, --ignore-environment  开始一个新的空的环境  

-0, --null           end each output line with 0 byte rather than newline  

-u, --unset=NAME     从当前环境中删除指定的变量  

--help		显示此帮助信息并退出  

--version		显示版本信息并退出  

单纯的 - 意味着 -i。如果没有命令，则打印结果环境。  

GNU coreutils online help: <http: www.gnu.org="" software="" coreutils="">  

请向<http: translationproject.org="" team="" zh\_cn.html=""> 报告env 的翻译错误  

要获取完整文档，请运行：info coreutils 'env invocation'  

\$ **env** //如没指定参数，env显示当前用户的环境变量  

\$ **env -i NAME1=VALUE1 NAME2=VALUE2 <command-line>** //使用指定的环境变量执行命令<command-line>  

env: 用于显示系统中已存在的环境变量，以及**在定义的环境中执行指令**。  

变量定义：定义在新的环境中变量，格式为“变量名=值”，定义多个变量定义用空格隔开。  

在命令执行之前，name=value所定义的变量和值被合并到所继承的环境中。标志"-"使所继承的环境完全被忽视。  

env命令可以显示当前用户的环境变量，还可以用来在指定环境变量下执行其他命令。下面来比较一下set,env和export命令的异同：set命令显示当前shell的变量，包括当前用户的变量;env命令显示当前用户的变量;export命令显示当前导出成用户变量的shell变量。每个shell有自己特有的变量(set)显示的变量，这个和用户变量是不同的，当前用户变量和你用什么shell无关，不管你用什么shell都在，比如HOME,SHELL等这些变量，但shell自己的变量不同shell是不同的，比如BASH\_ARGC， BASH等，这些变量只有set才会显示，是bash特有的，export不加参数的时候，显示哪些变量被导出成了用户变量，因为一个shell自己的变量可以通过export “导出”变成一个用户变量。  

**printenv打印全部环境变量。**  

#### env命令详解  

https://www.cnblogs.com/litifeng/p/8550914.html  

env命令时gnu的coreutils包内的一个软件，它的功能是：在一个修改后的环境里执行命令。  

通俗的讲：一个linux软件可能被安装在好几个地方，举个例子：在最新的centos中perl的版本为5.16，而我在home目录下安装了最新的5.26.1版本，这样在同一个系统内，有2个perl的执行程序：  

[root@noi \~]# man env  

[root@noi \~]# which -a perl  

/root/perl5/perlbrew/perls/perl-5.26.1/bin/perl  

/usr/bin/perl  

到底执行哪一个，取决于PATH环境变量内路径的排列顺序  

[root@noi \~]# echo \$PATH  

/root/perl5/perlbrew/bin:/root/perl5/perlbrew/perls/perl-5.26.1/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin  

在被环境中，显然执行的是home目录下的5.26版本。但是这个时候，我想执行一个程序在5.16版本下，我可以使用：  

[root@noi \~]# /usr/bin/perl --version  

This is perl 5, version 16, subversion 3 (v5.16.3) built for x86\_64-linux-thread-multi  

(with 33 registered patches, see perl -V for more detail)  

同时，我也可以利用env命令，来达到相同的目的：  

[root@noi \~]# env PATH=/usr/bin perl --version  

This is perl 5, version 16, subversion 3 (v5.16.3) built for x86\_64-linux-thread-multi  

(with 33 registered patches, see perl -V for more detail)  

注意：这里PATH变量被我修改为&nbsp;/usr/bin&nbsp;，这就是man手册说的，env可以在一个修改了的环境下，执行命令的含义。看下面，没有修改PATH时，执行的情况：  

[root@noi \~]# env perl --version  

This is perl 5, version 26, subversion 1 (v5.26.1) built for x86\_64-linux  

(with 1 registered patch, see perl -V for more detail)  

看到没，执行的是home目录版本，也就是依据上面PATH原值，来执行的。  

依据这个特性，有时候我们在写脚本，比如perl脚本的时候，如果想运行当前perl环境下的脚本，而不是固定目录的&nbsp;/usr/bin/perl&nbsp;，可以用下面的写法替代&nbsp;/usr/bin/perl  

#!/usr/bin/env perl  

这样写，其实就是把perl放到当前环境下，来执行perl了。  

### set  

set命令打印的信息最多，包括自定义函数等。  

### export  

less查看中文日志乱码  

可以使用别的命令，比如说tail来查看日志，  

或者，修改less相关环境变量，改变less命令的编码：export LESSCHARSET="utf-8"。  

export仅修改当前终端窗口的环境变量，不影响其他终端窗口。关闭当前的终端窗口后，export的环境变量会失效。  

或者，在less命令前加上LESSCHARSET=utf-8，  

\$ LESSCHARSET=utf-8 less file  

这种方法设置的变量只在命令执行的时候生效？  

### 环境变量的有效性  

/etc/profile、/etc/bashrc中设置的环境变量对所有用户的所有终端有效，  

\~/.bash\_profile、\~/.bashrc中设置的环境变量对当前用户的所有终端有效，  

export设置的环境变量对当前打开的终端窗口有效，对其他终端窗口不生效，当前终端窗口关闭后就失效，例如export LESSCHARSET=utf-8，  

加在命令前面的环境变量只对这个命令有效，例如LESSCHARSET=utf-8 less file。  

## 查找与替换  

### 单个文件查找替换   

单个文件查找替换，两种方法：  

①.使用vi，**/string**查找，**:%s/findstr/replace/g**替换  

②.使用sed，**sed -i 's/findstr /replace/g' filename**  

### 多个文件查找替换  

多个文件查找替换，使用sed。  

**\$ sed -i "s/findstr/replace/g" \`grep findstr -rl /modules/\`**  

**\$ sed -i "s/zhangsan/lisi/g" \`grep zhangsan -rl /modules/\`** //将目录/modules/下面所有文件中的zhangsan都修改成lisi。  

sed : -i 表示inplace edit，就地修改文件  

grep : -r 表示搜索子目录，-l 表示输出匹配的文件名  

注意：只修改文件中的文件内容的字符串，不修改文件名、文件夹名。  

### sed命令  

#### 基本语法  

[https://blog.csdn.net/Olivia\_Vang/article/details/104091358](https://blog.csdn.net/Olivia_Vang/article/details/104091358)  

s (substitute)为查找替换命令  

\# 在输出或打印中，替换字符串。并不改变原文件内容  

sed '作用范围s/替换查找目标/替换成为/替换目标option' 文件名  

\# 替换字符串，并更改原文件内容，在sed后面加-i，即编辑文档“edit files in place”选项  

sed -i '作用范围s/替换查找目标/替换成为/替换目标option' 文件名  

例，*sed ‘s/cat/dog/g’ pet.txt*  
在全局范围(s前的作用范围无内容)查找cat并替换为dog，作用范围内每一行出现的不仅第一个目标，而是所有目标都会被替换(g)。  

#### 作用范围选项  

作用范围在全文的每一行，不写内容  

\# 作用范围在全文  

sed 's/cat/dog/g' pet.txt  

这一点这vim中的作用范围不太一样，vim中不写作用范围是作用于光标所在的当前行，而sed是指全文范围的每一行。  

指定行，写上行号；指定某行到某行，用逗号连接行号  

\# 作用范围在第1行  

sed '1s/cat/dog/g' pet.txt  

\# 作用范围在第6行到第10行  

sed '6,10s/cat/dog/g' pet.txt  

\# 作用范围在第6行到最后一行  

sed '6,\$s/cat/dog/g' pet.txt  

\# 作用范围在指定行到其后2行，用加号(减号不可用)  

sed '1,+2s/cat/dog/g' pet.txt  

#### 替换查找目标 写法  

替换某个字符串，就写这个字符串。这是最基本的用法。  

\# 替换cat这个字符串  

sed '1s/cat/dog/g' pet.txt  

替换整行，用.\*  
个人经验，替换一整行的情况是用的最多的。  

\# 替换第1行一整行为dog  

sed '1s/.\*/dog/' pet.txt  

\# 这里因为.\*已代表一整行，所有后面写上/g和上面相同效果  

sed '1s/.\*/dog/g' pet.txt  

\# 替换全文的每1行为dog  

sed 's/.\*/dog/' pet.txt  

\# 这里因为.\*已代表一整行，所有后面写上/g和上面相同效果  

sed 's/.\*/dog/g' pet.txt  

例，  

\$ cat test.txt  

a,b,c  

a,b,c  

\# 替换第1行整行  

\$ sed '1s/.\*/hello/g' test.txt  

hello  

a,b,c  

\$ sed '1s/.\*/hello/' test.txt  

hello  

a,b,c  

\# 替换全文每一行的全部内容  

\$ sed 's/.\*/hello/g' test.txt  

hello  

hello  

\$ sed 's/.\*/hello/' test.txt  

hello  

hello  

替换一个字符，用.  
这个用的相对少一些。  

\# 替换第1行的每一个字符  

sed '1s/./dog/g' pet.txt  

\# 替换第1行的第1个字符  

sed '1s/./dog/' pet.txt  

\# 替换第1行的第5个字符  

sed '1s/./dog/5' pet.txt  

例，  

\$ echo '123'|sed 's/./dog/g'  

dogdogdog  

\$ echo '123'|sed 's/./dog/'  

dog23  

\$ echo '123'|sed 's/./dog/3'  

12dog  

\# 字符也包括符号  

\$ echo ',123'|sed 's/./dog/1'  

dog123  

#### 替换目标option  

前面出现的g，作用范围内行的所有查找目标，而不仅是第一个查找目标  

\# 替换全文每一行的每一个 cat 为 dog  

sed 's/cat/dog/g' pet.txt  

没有g，作用范围内所在行的第1个目标  

\# 替换全文每一行的第1个 cat 为 dog  

sed 's/cat/dog/' pet.txt  

不打印出全文，仅打印更改所涉及行，或者说仅打印受影响的行  
在sed后面加 -n,是阻止默认的自动打印模式的选项，同时在 替换目标option 的位置 写上 p，表明打印print。  

\# 打印发生替换的行  

sed -n 's/cat/dog/gp' pet.txt  

#### sed的y命令  

不同于上面的s命令，以字符串或模式为单位替换为一个整体，y是罗列置换每个对应的字符。  

**语法**  

sed 'y/查找的各个字符/对应替换后的各个字符/' 文件名  

*sed ‘y/abc/123’ test.txt* ，这个命令会依次替换a，b，c为1，2，3 。  
查找的各个字符与对应替换后的各个字符的长度要一致。  

\$ echo 'a,b,c,d,e'|sed 'y/abcde/12345/'  

1,2,3,4,5  

\$ cat test.txt  

a,b,c  

a,b,c  

\$ sed 'y/abcde/12345/' test.txt  

1,2,3  

1,2,3  

再比如 *\$ sed ‘1,5y/abcde/ABCDE/’ test.txt* 是把1-5行内所有abcde转变为大写，但是，正则表达式元字符不能使用这个命令。  

\$ cat copy.txt  

wang yi  

zhang san  

li qi  

\# 想要把1-2行的小写转化为大写，正则表达式不可用  

\$ sed '1,2y/[a-z]/[A-Z]/' copy.txt  

wAng yi  

ZhAng sAn  

li qi  

\# 罗列全部字母，来替换  

\$ sed '1,2y/abcdefghijklmnopqrstuvwxyz/ABCDEFGHIJKLMNOPQRSTUVWXYZ/' copy.txt  

WANG YI  

ZHANG SAN  

li qi  

#### sed例子  

使用 sed 命令替换/删除 文本字符的 20 个例子  

简述  

在以下的文章中会介绍使用 linux sed 命令删除和替换文件中指定字符的 20 个例子。sed 替换字符的命令格式 如下：  

\$ sed&nbsp;'s/find/replace/'&nbsp;file  

示例文件：  

\$ cat file  

Linux  

Solaris  

Ubuntu  

Fedora  

RedHat  

1. 删除指定的字符，比如&nbsp;**'a'**  

\$ sed 's/a//' file  

Linux  

Solris  

Ubuntu  

Fedor  

RedHt  

以上命令会删除每一行匹配到的第一个&nbsp;'a'&nbsp;字符，如果要移除每一行的所有&nbsp;'a'&nbsp;字符：  

\$ sed&nbsp;'s/a//g'&nbsp;file  

2. 移除每一行的第一个字符  

\$ sed 's/^.//' file  

inux  

olaris  

buntu  

edora  

edHat  

.&nbsp;谁匹配任意的单个字符，^&nbsp;指定匹配每一行的开头。以下的命令也可以达到同样的效果  

\$ sed&nbsp;'s/.//'&nbsp;file  

因为 sed 命令默认是从开头匹配字符串的，所以使用&nbsp;.&nbsp;可以匹配开头的第一个字符。  

3. 移除每一行的最后一个字符  

\$ sed 's/.\$//' file  

Linu  

Solari  

Ubunt  

Fedor  

RedHa  

\$&nbsp;会匹配每一行字符串的结尾。  

4. 同时移除每一行的第一个字符和最后一个字符  

\$ sed 's/^.//;s/.\$//' file  

inu  

olari  

bunt  

edor  

edHa  

sed命令可以结合多个操作指令，每个指令之间通过';'分割  

5. 移除每一行的匹配到的第一个字符，如果没有匹配不做处理  

\$ sed 's/^F//' file  

Linux  

Solaris  

Ubuntu  

edora  

RedHat  

以上命令移除了第一个且匹配F的字符  

6. 移除每一行的匹配到的最后一个字符，如果没有匹配不做处理  

\$ sed 's/x\$//' file  

Linu  

Solaris  

Ubuntu  

Fedora  

RedHat  

以上命令只会删除每一行结尾是&nbsp;x&nbsp;的字符  

7. 删除每一行的第一到第三个字符  

\$ sed 's/...//' file  

ux  

aris  

ntu  

ora  

Hat  

8. 删除每一行的第一个到第 n 个字符  

\$ sed -r 's/.{4}//' file  

x  

ris  

tu  

ra  

at  

.{n}&nbsp;匹配 n 次一个任意的字符  

9. 删除每一行的最后 n 个字符  

\$ sed -r 's/.{3}\$//' file  

Li  

Sola  

Ubu  

Fed  

Red  

10. 除了每一行的第一到第n个字符外，剩下的都要删除  

\$ sed -r 's/(.{3}).\*/\1/' file  

Lin  

Sol  

Ubu  

Fed  

Red  

.{3}匹配每一行开头3个字符，且用&nbsp;()&nbsp;分组；.\*&nbsp;表示匹配任意多个字符。在替换位通过&nbsp;\1&nbsp;表示保留第一个分组的内容。  

11. 删除每一行所有字符且保留结尾的n个字符  

\$ sed -r 's/.\*(.{3})/\1/' file  

nux  

ris  

ntu  

ora  

Hat  

12. 删除每一行匹配到的多个字符  

\$ sed 's/[aoe]//g' file  

Linux  

Slris  

Ubuntu  

Fdr  

RdHt  

[]&nbsp;指定需要匹配的多个字符，g&nbsp;表示删除每一行匹配到的所有字符  

13. 删除匹配到的字符串  

\$ sed 's/lari//g' file  

Linux  

Sos  

Ubuntu  

Fedora  

RedHat  

'lari'&nbsp;从&nbsp;'Solaris'&nbsp;中删除  

14. 删除每一行匹配到的第 n 个字符  

\$ sed 's/u//2' file  

Linux  

Solaris  

Ubunt  

Fedora  

RedHat  

默认 sed 只会处理匹配到的第一个字符，可以指定处理匹配到的第几个字符，如上，Ubuntu&nbsp;将匹配的第二个字符删除了。  

15. 删除每一行以某个字符开头的子字符串  

\$ sed 's/a.\*//' file  

Linux  

Sol  

Ubuntu  

Fedor  

RedH  

16. 删除文件中每一行中出现的所有数字  

\$ sed&nbsp;'s/[0-9]//g'&nbsp;file  

17. 删除每一行中出现的小写字符  

\$ sed 's/[a-z]//g' file  

L  

S  

U  

F  

RH  

18. 删除除了小写字符之外的其他所有字符  

\$ sed 's/[^a-z]//g' file  

inux  

olaris  

buntu  

edora  

edat  

19. 删除每一行所有的字母和数字字符  

\$ sed&nbsp;'s/[a-z][A-Z][0-9]//g'&nbsp;file  

20. 删除每一行的一个字符，且忽略大小写  

\$ sed 's/[uU]//g'  

Linx  

Solaris  

bnt  

Fedora  

RedHat  

#### sed例子2  

(一)通过vi编辑器来替换。  
vi/vim 中可以使用 :s 命令来替换字符串。  
:s/well/good/ 替换当前行第一个 well 为 good  
:s/well/good/g 替换当前行所有 well 为 good  
:n,\$s/well/good/ 替换第 n 行开始到最后一行中每一行的第一个 well 为 good  
:n,\$s/well/good/g 替换第 n 行开始到最后一行中每一行所有 well 为 good  
n 为数字，若 n 为 .，表示从当前行开始到最后一行  
:%s/well/good/(等同于 :g/well/s//good/) 替换每一行的第一个 well 为 good  
:%s/well/good/g(等同于 :g/well/s//good/g) 替换每一行中所有 well 为 good  
可以使用 # 作为分隔符，此时中间出现的 / 不会作为分隔符  
:s#well/#good/# 替换当前行第一个 well/ 为 good/  
:%s#/usr/bin#/bin#g 可以把文件中所有路径/usr/bin换成/bin  

(二)直接替换文件中的字符串。(此法不用打开文件即可替换字符串，而且可以批量替换多个文件。)  
1.perl命令替换，参数含义如下：  
-a&nbsp;&nbsp;&nbsp; 自动分隔模式，用空格分隔\$\_并保存到@F中。相当于@F = split ”。分隔符可以使用-F参数指定  
-F&nbsp;&nbsp;&nbsp; 指定-a的分隔符，可以使用正则表达式  
-e&nbsp;&nbsp;&nbsp; 执行指定的脚本。  
-i&lt;扩展名&gt;&nbsp;&nbsp; 原地替换文件，并将旧文件用指定的扩展名备份。不指定扩展名则不备份。  
-l&nbsp;&nbsp;&nbsp; 对输入内容自动chomp，对输出内容自动添加换行  
-n&nbsp;&nbsp;&nbsp; 自动循环，相当于 while(&lt;&gt;) { 脚本; }  
-p&nbsp;&nbsp;&nbsp; 自动循环+自动输出，相当于 while(&lt;&gt;) { 脚本; print; }  
用法示例：  
perl -p -i.bak -e 's/\bfoo\b/bar/g' \*.c  
将所有C程序中的foo替换成bar，旧文件备份成.bak  

perl -p -i -e "s/shan/hua/g" ./lishan.txt ./lishan.txt.bak&nbsp;  
将当前文件夹下lishan.txt和lishan.txt.bak中的“shan”都替换为“hua”  

perl -i.bak -pe 's/(\d+)/ 1 + \$1 /ge' file1 file2&nbsp;  
将每个文件中出现的数值都加一  

2.sed命令下批量替换文件内容  

格式: sed -i "s/查找字段/替换字段/g" \`grep 查找字段 -rl 路径\` 文件名  

-i 表示inplace edit，就地修改文件  

-r 表示搜索子目录  

-l 表示输出匹配的文件名  
s表示替换，d表示删除  

示例：sed -i "s/shan/hua/g"&nbsp; lishan.txt  //把当前目录下lishan.txt里的shan都替换为hua  

sed的其他用法如下：  

1、删除行首空格  
&nbsp;&nbsp; sed 's/^[ ]\*//g' filename  
&nbsp;&nbsp; sed 's/^ \*//g' filename  
&nbsp;&nbsp; sed 's/^[[:space:]]\*//g' filename  

2、行后和行前添加新行  
&nbsp;&nbsp; 行后：sed 's/pattern/&amp;\n/g' filename  
&nbsp;&nbsp; 行前：sed 's/pattern/\n&amp;/g' filename  
&nbsp;&nbsp; &amp;代表pattern  

3、使用变量替换(使用双引号)  
&nbsp;&nbsp;&nbsp; sed -e "s/\$var1/\$var2/g" filename  

4、在第一行前插入文本  
&nbsp;&nbsp;&nbsp; sed -i '1 i\插入字符串' filename  

5、在最后一行插入  
&nbsp;&nbsp;&nbsp; sed -i '\$ a\插入字符串' filename  

6、在匹配行前插入  
&nbsp;&nbsp;&nbsp; sed -i '/pattern/ i "插入字符串"' filename  

7、在匹配行后插入  
&nbsp;&nbsp; sed -i '/pattern/ a "插入字符串"' filename  

8、删除文本中空行和空格组成的行以及#号注释的行  
&nbsp;&nbsp; grep -v ^# filename | sed /^[[:space:]]\*\$/d | sed /^\$/d  

#### 参考  

https://www.computerhope.com/unix/used.htm  

## 一次重命名多个文件  

你可能已经知道，我们使用 mv&nbsp;<u>命令</u>在类 Unix 操作系统中重命名或者移动文件和目录。 但是，mv&nbsp;<u>命令</u>不支持一次重命名多个文件。 不用担心。 在本教程中，我们将学习使用&nbsp;<u>Linux</u>中的 mmv 命令一次重命名多个文件。 此命令用于在类 Unix 操作系统中使用标准通配符批量移动、复制、追加和重命名文件。  

**在 Linux 中一次重命名多个文件**  

mmv 程序可在基于 Debian 的系统的默认仓库中使用。 要想在 Debian、Ubuntu、Linux Mint 上安装它，请运行以下命令：  

\$ sudoapt-get install mmv  

我们假设你在当前目录中有以下文件。  

\$ ls  

a1.txt a2.txt a3.txt  

现在，你想要将所有以字母 “a” 开头的文件重命名为以 “b” 开头的。 当然，你可以在几秒钟内手动执行此操作。 但是想想你是否有数百个文件想要重命名？ 这是一个非常耗时的过程。 这时候 mmv 命令就很有帮助了。  

要将所有以字母 “a” 开头的文件重命名为以字母 “b” 开头的，只需要运行：  

\$ mmv a\* b\#1  

让我们检查一下文件是否都已经重命名了。  

\$ ls  

b1.txt b2.txt b3.txt  

如你所见，所有以字母 “a” 开头的文件（即 a1.txt、a2.txt、a3.txt）都重命名为 b1.txt、b2.txt、b3.txt。  

**解释**  

在上面的例子中，第一个参数（a\*）是 “from” 模式，第二个参数是 “to” 模式（b\#1）。根据上面的例子，mmv 将查找任何以字母 “a” 开头的文件名，并根据第二个参数重命名匹配的文件，即 “to” 模式。我们可以使用通配符，例如用 \*、? 和 [] 来匹配一个或多个任意字符。请注意，你必须转义使用通配符，否则它们将被&nbsp;<u>shell</u>扩展，mmv 将无法理解。  

“to” 模式中的 #1 是通配符索引。它匹配 “from” 模式中的第一个通配符。 “to” 模式中的 #2 将匹配第二个通配符（如果有的话），依此类推。在我们的例子中，我们只有一个通配符（星号），所以我们写了一个 #1。并且，# 符号也应该被转义。此外，你也可以用引号括起模式。  

你甚至可以将具有特定扩展名的所有文件重命名为其他扩展名。例如，要将当前目录中的所有 .txt 文件重命名为 .doc 文件格式，只需运行：  

\$ mmv \*.txt \#1.doc  

这是另一个例子。 我们假设你有以下文件。  

\$ ls  

abcd1.txt abcd2.txt abcd3.txt  

你希望在当前目录下的所有文件中将第一次出现的 “abc” 替换为 “xyz”。 你会怎么做呢？  

很简单。  

\$ mmv '\*abc\*''#1xyz#2'  

请注意，在上面的示例中，模式被单引号括起来了。  

让我们检查下 “abc” 是否实际上被替换为 “xyz”。  

\$ ls  

xyzd1.txt xyzd2.txt xyzd3.txt  

看到没？ 文件 abcd1.txt、abcd2.txt 和 abcd3.txt 已经重命名为 xyzd1.txt、xyzd2.txt 和 xyzd3.txt。  

mmv 命令的另一个值得注意的功能是你可以使用 -n 选项打印输出而不是重命名文件，如下所示。  

\$ mmv -n a\* b\#1  

a1.txt -&gt; b1.txt  

a2.txt -&gt; b2.txt  

a3.txt -&gt; b3.txt  

这样，你可以在重命名文件之前简单地验证 mmv 命令实际执行的操作。  

有关更多详细信息，请参阅 man 页面。  

\$ man mmv  

**更新：Thunar 文件管理器**  

Thunar 文件管理器默认具有内置批量重命名选项。 如果你正在使用 Thunar，那么重命名文件要比使用 mmv 命令容易得多。  

Thunar 在大多数 Linux 发行版的默认仓库库中都可用。  

要在基于 Arch 的系统上安装它，请运行：  

\$ sudo pacman -S thunar  

在 RHEL、<u>CentOS</u>上:  

\$ sudoyum install thunar  

在 Fedora 上:  

\$ sudo dnf install thunar  

在 openSUSE 上:  

\$ sudo zypper install thunar  

在 Debian、Ubuntu、Linux Mint 上:  

\$ sudoapt-get install thunar  

安装后，你可以从菜单或应用程序启动器中启动批量重命名程序。 要从终端启动它，请使用以下命令：  

\$ thunar -B  

批量重命名方式如下。  

![](images/6b07980a468a578e0339c18da68cb9bfcff05eb1319d292cc452fc01ccc6f62b.jpg)  

单击“+”，然后选择要重命名的文件列表。 批量重命名可以重命名文件的名称、文件的后缀或者同时重命名文件的名称和后缀。 Thunar 目前支持以下批量重命名：  

- 插入日期或时间  
- 插入或覆盖  
- 编号  
- 删除字符  
- 搜索和替换  
- 大写或小写  

当你从选项列表中选择其中一个条件时，你将在“新名称”列中看到更改的预览，如下面的屏幕截图所示。  

![](images/3d3e95a63c99750ca26ef4658a8dff795dc485c891b53852d444306ef908f77f.jpg)  

选择条件后，单击“重命名文件”选项来重命名文件。  

你还可以通过选择两个或更多文件从 Thunar 中打开批量重命名器。 选择文件后，按 F2 或右键单击并选择“重命名”。  

嗯，这就是本次的所有内容了。希望有所帮助。更多干货即将到来。  

via:&nbsp;<u>https://www.ostechnix.com/how-to-rename-multiple-files-at-once-in-linux/</u>  

https://www.linuxprobe.com/linux-change-files.html  

# 问题  

\$ bash -xe -c "false &amp;&amp; true"; echo \$?  

\$ bash -xe xxx.sh  

上面两条命令啥意思？？  

# 应用  

## [用SecureCRT来上传和下载文件](http://www.cnblogs.com/peida/archive/2012/11/28/2793181.html)  

用SSH管理linux服务器时经常需要远程与本地之间交互文件.而直接用SecureCRT自带的上传下载功能无疑是最方便的，SecureCRT下的文件传输协议有ASCII、Xmodem、Zmodem.  
	**文件传输协议：**  
	文件传输是数据交换的主要形式.在进行文件传输时，为使文件能被正确识别和传送，我们需要在两台计算机之间建立统一的传输协议.这个协议包括了文件的识别、传送的起止时间、错误的判断与纠正等内容.常见的传输协议有以下几种：&nbsp;  
	ASCII：这是最快的传输协议，但只能传送文本文件.&nbsp;  
	Xmodem：这种古老的传输协议速度较慢，但由于使用了CRC错误侦测方法，传输的准确率可高达99.6%.&nbsp;  
	Ymodem：这是Xmodem的改良版，使用了1024位区段传送，速度比Xmodem要快  
	Zmodem：Zmodem采用了串流式(streaming)传输方式，传输速度较快，而且还具有自动改变区段大小和断点续传、快速错误侦测等功能.这是目前最流行的文件传输协议.&nbsp;  
除以上几种外，还有Imodem、Jmodem、Bimodem、Kermit、Lynx等协议，由于没有多数厂商支持，这里就略去不讲.  

**SecureCRT可以使用linux下的zmodem协议来快速的传送文件,使用非常方便.具体步骤：**  

**一．在使用SecureCRT上传下载之前需要给服务器安装lrzsz：**  

1、从下面的地址下载&nbsp;lrzsz-0.12.20.tar.gz  

http://down1.chinaunix.net/destfiles/lrzsz-0.12.20.tar.gz  

2、查看里面的INSTALL文档了解安装参数说明和细节  

3、解压文件  

tar&nbsp;zxvf&nbsp;lrzsz-0.12.20.tar.gz  

4、进入目录  

cd&nbsp;lrzsz-0.12.20  

5、./configure&nbsp;--prefix=/usr/local/lrzsz  

6、make  

7、make&nbsp;install  

8、建立软链接  

#cd&nbsp;/usr/bin  

#ln&nbsp;-s&nbsp;/usr/local/lrzsz/bin/lrz&nbsp;rz  

#ln&nbsp;-s&nbsp;/usr/local/lrzsz/bin/lsz&nbsp;sz  

9、测试  

运行&nbsp;rz&nbsp;弹出SecureCRT上传窗口，用SecureCRT来上传和下载文件.  

**二．设置SecureCRT上传和下载的默认目录就行**  

options-&gt;session&nbsp;options&nbsp;-&gt;Terminal-&gt;Xmodem/Zmodem&nbsp;下  
在右栏directory设置上传和下载的目录  

**三．使用Zmodem从客户端上传文件到linux服务器**  

1.在用SecureCRT登陆linux终端.  
2.选中你要放置上传文件的路径，在目录下然后输入rz命令，SecureCRT会弹出文件选择对话框，在查找范围中找到你要上传的文件，按Add按钮.然后OK就可以把文件上传到linux上了.  
或者在Transfer-&gt;Zmodem&nbsp;Upoad&nbsp;list弹出文件选择对话框，选好文件后按Add按钮.然后OK窗口自动关闭.然后在linux下选中存放文件的目录，输入rz命令.liunx就把那个文件上传到这个目录下了.  

**四．使用Zmodem下载文件到客户端：**  
sz&nbsp;filename  
zmodem接收可以自行启动.下载的文件存放在你设定的默认下载目录下.  
rz，sz是Linux/Unix同Windows进行ZModem文件传输的命令行工具windows端需要支持ZModem的telnet/ssh客户端，SecureCRT就可以用SecureCRT登陆到Unix/Linux主机(telnet或ssh均可)O&nbsp;运行命令rz，即是接收文件，SecureCRT就会弹出文件选择对话框，选好文件之后关闭对话框，文件就会上传到当前目录&nbsp;O&nbsp;运行命令sz&nbsp;file1&nbsp;file2就是发文件到windows上(保存的目录是可以配置)&nbsp;比ftp命令方便多了，而且服务器不用再开FTP服务了  

## 自动删除n天前日志  

[http://www.cnblogs.com/peida/archive/2013/03/25/2980121.html](http://www.cnblogs.com/peida/archive/2013/03/25/2980121.html)  

linux是一个很能自动产生文件的系统，日志、邮件、备份等.虽然现在硬盘廉价，我们可以有很多硬盘空间供这些文件浪费，让系统定时清理一些不需要的文件很有一种爽快的事情.不用你去每天惦记着是否需要清理日志，不用每天收到硬盘空间不足的报警短信，想好好休息的话，让我们把这个事情交给机器定时去执行吧.  

**1.删除文件命令：**  

find&nbsp;对应目录&nbsp;-mtime&nbsp;+天数&nbsp;-name&nbsp;"文件名"&nbsp;-exec&nbsp;rm&nbsp;-rf&nbsp;{}&nbsp;\;  

实例命令：  

find&nbsp;/opt/soft/log/&nbsp;-mtime&nbsp;+30&nbsp;-name&nbsp;"\*.log"&nbsp;-exec&nbsp;rm&nbsp;-rf&nbsp;{}&nbsp;\;  

说明：  

将/opt/soft/log/目录下所有30天前带".log"的文件删除.具体参数说明如下：  

find：linux的查找命令，用户查找指定条件的文件；  

/opt/soft/log/：想要进行清理的任意目录；  

-mtime：标准语句写法；  

+30：查找30天前的文件，这里用数字代表天数；  

"\*.log"：希望查找的数据类型，"\*.jpg"表示查找扩展名为jpg的所有文件，"\*"表示查找所有文件，这个可以灵活运用，举一反三；  

-exec：固定写法；  

rm&nbsp;-rf：强制删除文件，包括目录；  

{}&nbsp;\;&nbsp;：固定写法，一对大括号+空格+\+;  

**2.计划任务：**  

若嫌每次手动执行语句太麻烦，可以将这小语句写到一个可执行shell脚本文件中，再设置cron调度执行，那就可以让系统自动去清理相关文件.  

**2.1创建shell：**  

touch&nbsp;/opt/soft/bin/auto-del-30-days-ago-log.sh  

chmod&nbsp;+x&nbsp;auto-del-30-days-ago-log.sh  

新建一个可执行文件auto-del-30-days-ago-log.sh，并分配可运行权限  

**2.2编辑shell脚本：**  

vi&nbsp;auto-del-30-days-ago-log.sh  

编辑auto-del-30-days-ago-log.sh文件如下：  

#!/bin/sh  

find&nbsp;/opt/soft/log/&nbsp;-mtime&nbsp;+30&nbsp;-name&nbsp;"\*.log"&nbsp;-exec&nbsp;rm&nbsp;-rf&nbsp;{}&nbsp;\;  

ok，保存退出(:wq).  

**2.3计划任务：**  

#crontab&nbsp;-e  

将auto-del-30-days-ago-log.sh执行脚本加入到系统计划任务，到点自动执行  

输入：  

10&nbsp;0&nbsp;\*&nbsp;\*&nbsp;\*&nbsp;/opt/soft/log/auto-del-7-days-ago-log.sh&nbsp;&gt;/dev/null&nbsp;2&gt;&amp;1  

这里的设置是每天凌晨0点10分执行auto-del-7-days-ago-log.sh文件进行数据清理任务了.  

完成以上三步，你就再也不每天惦记是否硬盘空间满了，该清理日志文件了，再也不会受到服务器硬盘空间不足的报警信息了，放心的去看书喝咖啡去吧。</command-line></command-line></http:></http:></switches></commands></file\_names></archive\_name></switches></command></list></file></m,c,a></time></time></time></time></date></date></date></date></size></size></chr></list></file></path></path\_to\_extract\></files...></archive></switch></switch></command></str></path\_to\_extract\></files...></archive></switch></switch></command></n></stdlib.h></termios.h></stdio.h></termios.h></ctrl-d></filename></filename></username></username></user></user></shell></shell></shell></http:></http:></i18n-zh@googlegroups.com></filename></offset></fileno.fieldno></eof></http:></http:></directory></hallo，键盘输入hallo时停止输入。></eof></eof>  