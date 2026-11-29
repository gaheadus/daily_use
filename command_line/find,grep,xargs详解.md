# 1.参考文献  

**1.鸟哥的Linux私房菜 基础学习篇(第四版) -- 基础**  

1.**Linux常用命令手册**，曹江华,王涛, 电子工业出版社, 2015.05  -- 查询，手册  

**1.Linux命令应用大词典,於岳,2015**    -- 查询，手册  

1.**Linux系统命令及Shell脚本实践指南**,王军,2014  

1.官方文档，如：[http://man.linuxde.net/](http://man.linuxde.net/)  

https://www.computerhope.com/  

# 查找文件内容  

linux下查找文件内容 [http://zhidao.baidu.com/question/246537617.html](http://zhidao.baidu.com/question/246537617.html)  

2011-04-01 10:01[jxj40](http://www.baidu.com/p/jxj40?from=zhidao) | 分类：[Linux](http://zhidao.baidu.com/browse/1285) | 浏览18346次  

比如说 我在当前目录下，是否有命令可以检索系统所有文件中的内容，比如，我不知道一个变量在哪个文件中定义了,我只知道这个变量的名字，也记不得这个变量定义的文件的路径了，是否可以通过名字找到这个文件？  

提问者采纳  

比如查找 /home/znsys/下所有含VoIP的文件名称:  
grep -l 'VoIP' /home/znsys/\*  
比如查找 /home/znsys/文件夹下的所有第三层目录内所有文件中包含“networking"的行：  
如这些目录：  
/home/znsys/client\_1/data/  
/home/znsys/client\_2/data/   
/home/znsys/vendor\_1/data/  
命令为：  

grep -i /home/znsys/\*/data/\* 'networking'  

以上建议是需要时间练习才会使用的，下面的是简便方法：  
1，假设你要寻找的变量叫var，它在xx文件夹下的某个文件中  
2，cd xx  
3, grep -R "var" **\***  

# find,grep  

**基本用法，参考：总结,Linux命令.doc -> find, grep**  

find、grep的区别：  

**find**：**查找文件(目录也是文件)。**  

**grep**：**查找文件内容。**  

(1)**find**命令是根据**文件的属性**进行**查找文件**，如文件名，文件大小，所有者，所属组，是否为空，访问时间，修改时间等。  

(2)**grep**是根据**文件的内容**进行查找，会对文件的每一行按照给定的模式(patter)进行匹配查找。  

注：awk、sed也用于文件内容查找。  

**windows工具**  

Windows下可替代这两个命令的工具:Notepad++,XYplorer。  

Notepad++:**按文件内容查找,** 在指定文件中查找,支持正则表达式，还可以标记、跳转。相当于**find+grep**命令。  

XYplorer: **按文件名/目录名查找,** 在指定目录查找。相当于**find**命令。  

参考：C:\ziliao\资料\1.1.开发工具,开发网址,源码网址\  

# 1.平时使用,综合  

**find**  

find和cp来实现文件的查找和复制、删除  

**\$ find /storage/sdcard/ -name cable.jpg -exec cp {} /tmp/cable2.jpg \;**  

描述：手机sd卡里有个cable.jpg文件在windows下无法看到，且其路径中包含中文，无法直接adb pull出来，怎么拷出来？  

1.cmd -> adb shell -> find /storage/sdcard/ -name cable.jpg -exec cp {} /tmp/cable2.jpg \; //拷贝到英文路径下  

2.cmd -> adb pull /tmp/cable2.jpg  d:\tempo\cable3.jpg  //pull到windows电脑中  

改进,windows cmd直接执行android shell命令:adb shell command …  

1.cmd -> adb shell find /storage/sdcard/ -name cable.jpg -exec cp {} /tmp/test\_find.jpg \; //拷贝到英文路径下  

find /home -name 'test-file-\*' | xargs rm -rf  

find /home -name '\*.conf'|xargs -I {} cp -r {} /home/conf/  

\$ find . -name ‘testfile.c’ -print0 | xargs -0 grep ---color -n “ARBEL\_IMAGE\_PATH”  

\$ find . -name ‘\*.c’ -print0 | xargs -0 grep ---color -n -rw “ARBEL\_IMAGE\_PATH”  

\$ find . -name ‘\*.\*’ -print0 | xargs -0 grep ---color -n “ARBEL\_IMAGE\_PATH”  

\$ find . -name ‘\*’ -print0 | xargs -0 grep ---color -n “ARBEL\_IMAGE\_PATH”  

参考：androidsoucecode/build/envsetup.sh  

查找一个java类，这个类扩展了StateMachine类，或者实现了OnScrollListener接口：  

\$ find -name .repo -prune -o -name .git -prune -o -name \*.java -type f -print | xargs grep “\bextends\b.\*\bStateMachine\b” -n --color  

\$ find \( -name .repo -o -name .git \) -prune -o -name \*.java -type f -print | xargs grep “\bextends\b.\*\bStateMachine\b” -n --color  

\$ find \( -name .repo -o -name .git \) -prune -o -name \*.java -type f -print0 | xargs -0 grep “\bextends\b.\*\bStateMachine\b” -n --color  

查找,排除java文件：  

\$ find \( -name .git -o -name .repo -o -name \*.java \) -prune -o -type f -print | xargs grep mms -n --color  

shell函数：  

function cgrep(){  

find . \( -name .repo -o -name .git -o -name out \) -prune -o -type f \( -name ‘\*c’ -o -name ‘\*.cc’ -o -name ‘\*.cpp’ -o -name ‘\*.h’ \) -print0|xargs -0 grep --color -n “\$@” }  

小结:虽然type和name选项的位置谁前谁后没有强制规定，但是按照思维逻辑，先匹配type再匹配name，效率应该比先  

匹配name再匹配type高，因为如果先匹配name则需要每个文件包括目录文件也匹配其name。最好把type放在name之  

前。  

//Android4.4.3/build/envsetup.sh  

function sgrep(){ find . -name .repo -prune -o -name .git -prune -o -type f -iregex '.\*\.\(c\|h\|cpp\|S\|java\|xml\|sh\|mk\)' -print0 | xargs -0 grep --color -n "\$@" }  

function jgrep(){ find . -name .repo -prune -o -name .git -prune -o  -type f -name "\*\.java" -print0 | xargs -0 grep ---color -n "\$@" }  

function cgrep(){find . -name .repo -prune -o -name .git -prune -o -type f \( -name '\*.c' -o -name '\*.cc' -o -name '\*.cpp' -o -name '\*.h' \) -print0|xargs -0 grep --color -n "\$@"}  

function resgrep(){ for dir in \`find . -name .repo -prune -o -name .git -prune -o -name res -type d\`; do find \$dir -type f -name '\*\.xml' -print0 | xargs -0 grep --color -n "\$@"; done; }  

function mangrep(){ find . -name .repo -prune -o -name .git -prune -o -path ./out -prune -o -type f -name 'AndroidManifest.xml' -print0 | xargs -0 grep --color -n "\$@" }  

选项-0是什么意思？  

# 1.技巧  

**忽略大小写:-i选项**  

\$ find -name SendTo  

\$ find -iname sendto  

\$ ls | grep SendTo  

\$ ls | grep -i sendto  

# 1.错误和注意事项  

## 1.xargs错误  

### xargs rm错误 之一  

**使用git碰到的问题：git status | xargs rm \*.o ，本意只想删除.o文件，结果删除了所有被修改过的文件，包括.o文件、非.o文件，造成严重后果。**  

**同样，ls | xargs rm \*.o**，**并不是期望的那样只删除.o文件，会删除当前目录下全部普通文件，包括包括.o文件、非.o文件。**  

**ls | xargs rm \*.o**删除了当前目录下所有普通文件？为什么？  

**git status | xargs rm \*.o**删除了所有修改过的文件？为什么？  

ls | xargs rm \*.o，xargs后面的'\*.'被当做正则表达式了？当做正则表达式解释也不对，\*.o表示文件名中必须有一个字母o，不应该删除全部普通文件。而且正则表达式不应该以量词\*开头。  

**rm \*.o是对的，只会删除.o文件，不会删除其他文件。  
然而，把rm \*.o放到xargs后面，command | xargs rm \*.o，其意义和单独的rm \*.o不一样了。为什么？  
--- 根本原因是没有理解xargs的原理**  

### xargs rm错误 之二  

**命令的输入是什么？输出是什么？**  

没有理解**输入、输出、管道**等基本概念。  

**管道里面每个命令的输出都经由管道与下一个命令的输入相连接,也就是说，每个命令都去读取上一个命令的输出。** 这种连接早**在命令中指定的任何重定向之前就已经进行了**。  

如果使用了 |&，则命令一的标准错误输出将会和命令二的标准输出相连，这是 2>&1 | 的简写形式。这种对标准错误输出的隐含重定向是在命令中指定的任何重定向之后进行的。                     --《1.1.1.BASH中文文档.pdf》  

管道|会重定向标准错误输出吗？ -- 不会，所以才需要2>&1。  

回到git status | xargs rm \*.o，那么，**git status只输出文件名吗？显然不是，git status出了输出修改的文件名，还会输出git信息，如**git分支、git提示、文件名前面有modified: / deleted:，等内容，**这些字符是不能作为rm命令的合法输入**的，从这个角度上讲git status | xargs rm \*.o不符合语法。  

lenovo@DK /cygdrive/f/temp/test/git/xdiff  

\$ git status  

On branch master  

Your branch is up to date with 'origin/master'.      --  这些字符是不能作为rm命令的输入的  

Changes not staged for commit:  

(use "git add <file>..." to update what will be committed)  

(use "git checkout -- <file>..." to discard changes in working directory)  

modified:   xdiffi.c                   --  文件名xdiffi.c前面的modified:字符不能作为rm命令的输入  

modified:   xmerge.c  

Untracked files:  

(use "git add <file>..." to include in what will be committed)  

newfile.c  

no changes added to commit (use "git add" and/or "git commit -a")  

**总结：要注意命令输出的额外信息，如果作为管道输入给后一个命令，那么这些额外信息并不是期望的，或者多余，或者不符合后一个命令输入语法，造成错误。**  

解决办法：如果只想要修改过的文件的文件名，那么可以git status的结果复制到txt文档里，进行**手工处理**，删除不需要的内容。如果想删除git跟踪的.o文件，可以notepad++将.o文件前面的modified:替换成rm，modified: filename替换成rm filename，然后粘贴到命令行窗口执行。  

为什么find -name test.c | xargs rm是正确的？  

\$ find -name xdiffi.c  

./xdiff/xdiffi.c  

find命令的结果就是**带路径的完整的文件名**，如./xdiff/xdiffi.c，可以作为rm命令的合法输入，因此find -name xdiffi.c | xargs rm是正确的。  

区分：输入的方式，输入的内容。  

**输入的方式**包括标准输入如键盘、文件重定向输入。**输入的内容**则是从键盘的输入的字符，从文件读取的内容。  

### xargs rm错误 之三  

### 1.最终解释  

**xargs做了三件事：读取字符、组建命令、执行命令。**  详细解释参考：**xargs命令 -> 1.xargs有什么作用？**  

**ls | xargs rm \*.o**删除了当前目录下所有普通文件？为什么？  

**git status | xargs rm \*.o**删除了所有修改过的文件？为什么？  

ls例举当前目录下所有文件，通过管道|输出给xargs，**xargs从管道|读取ls的输出，如filename，和rm \*.o一起组装成命令：rm filename \*.o，然后执行命令，删除filename文件、和\*.o文件**。**由于ls例举了当前目录下所有文件，因此ls | xargs rm \*.o执行的结果就是删除当前目录下所有文件**。  

git status | xargs rm \*.o，也一样，git status例举所有修改过的文件，因此……。  

## 1.find错误  

一个shell函数如下：  

function cgrep(){  

find . -name .repo -prune -o -name .git -prune -o -name .svn -prune -o -name out -prune -o -name '\*.o' -prune -o -type f \( -name '\*.c' -o -name '\*.cc' -o -name '\*.cpp' -o -name '\*.h' -o -name '\*.hpp' \) \  

-exec grep --color -n "\$@" {} +  

}  

执行的时候报错：  

find: paths must precede expression  

Usage: find [-H] [-L] [-P] [path...] [expression]  

解释  

在一天早上，想在服务器 /tmp 目录清除一些pdf文件，在执行命令的时候  

find /tmp -maxdepth 1 -mtime 30 -name \*.pdf  

出现了错误：  

find: paths must precede expression  

Usage: find [-H] [-L] [-P] [path...] [expression]  

然后就上网查了一下,结果搜索到一篇,大概是这样说的:**多文件的查找的时候需要增加单引号**,一直是使用的双引号,没想到找多文件的时候居然要单引号.好吧,又学了一招,修改后:  

find /tmp -maxdepth 1 -mtime 30 -name '\*.pdf'  

这样执行后就没有再报错了,一个小问题得到解决.  

例子说明：  

\# 进入tmp目录新建4个文本文件  

\# cd /tmp  

\# touch {1,2,3,4}.txt  

\# find . -name \*.txt  

find: paths must precede expression: 2.txt  

出现这个提示是因为**星号被展开为当前目录下所有的文件**，这样的匹配当然会出错。看这个就知道了：  

\# echo \*  

1.txt 2.txt 3.txt 4.txt  

\# echo '\*'  

\*  

\# echo \*  

\*  

想要星号不被展开就需要加上括号或者反斜杠转义，知道了这些我们就知道该怎么find了  

\# find . -name '\*.txt'  

./4.txt  

./2.txt  

./3.txt  

./1.txt  

#或者使用反斜杠  

\# find . -name \*.txt  

./4.txt  

./2.txt  

./3.txt  

./1.txt  

参考：https://www.cnblogs.com/peter1994/p/7297656.html  

# 1.find:文件查找(文件&目录)  

## 1.例子和解释 : 重要  

源码Android4.4.3  

\$find  //不加任何参数，列出当前路径下所有文件，包括**文件、目录、子目录。**(**Linux下一切皆文件**。目录也是文件)  

.  

./get\_android\_omapzoom\_master\_standalone\_sync.sh  

./repo\_count.txt  

./testdir  

./testdir/repo\_count\_testdir.txt  

\$ find -type d  //例举当前目录下的**目录**  

.  

./testdir  

\$ find -type f  //例举当前目录下的**普通文件**  

./adblog-for-cygwin.sh  

./get\_android\_omapzoom\_master\_standalone\_sync.sh  

./repo\_count.txt  

./testdir/repo\_count\_testdir.txt  

\$ find packages/apps/Contacts //在**指定目录**下查找  

packages/apps/Contacts  

packages/apps/Contacts/Android.mk  

\$ find packages/apps/Contacts -name Android.mk //在**指定目录**下查找**指定文件名**  

packages/apps/Contacts/Android.mk  

packages/apps/Contacts/tests/Android.mk  

\$ find -name PhoneApp.java  

./services/Telephony/src/com/android/phone/PhoneApp.java  

\$ find -name apps  

./apps  

./apps/Tag/canon/src/com/android/apps  

./apps/Tag/src/com/android/apps  

\$ find -name apps -o -name PhoneApp.java  

./apps  

./apps/Tag/canon/src/com/android/apps  

./apps/Tag/src/com/android/apps  

./services/Telephony/src/com/android/phone/PhoneApp.java  

名字为apps或名字为PhoneApp.java，是find -name apps和find -name PhoneApp.java的并集。  

find -name apps -o -name PhoneApp.java，-o表示或/并集，名字为apps或名字我PhoneApp.java。  

\$ find -name Android.mk  

./BasicSmsReceiver/Android.mk  

./BasicSmsReceiver/tests/Android.mk  

./Bluetooth/Android.mk  

./Bluetooth/jni/Android.mk  

\$ find -name BasicSmsReceiver -o -name Android.mk  

./BasicSmsReceiver  

./BasicSmsReceiver/Android.mk  

./BasicSmsReceiver/tests/Android.mk  

./Bluetooth/Android.mk  

./Bluetooth/jni/Android.mk  

\$ find -name BasicSmsReceiver -prune -o -name Android.mk -print  

./Bluetooth/Android.mk  

./Bluetooth/jni/Android.mk  

\$find . -name .repo -prune -o -name .git -prune -o -path ./out -prune -o -type f -name 'AndroidManifest.xml' -print0  

通配符  

\$ find . -name 'my\*' //搜索当前目录(含子目录，以下同)中，所有文件名以my开头的文件。  

\$ find . -name 'my\*' -ls //搜索当前目录中，所有文件名以my开头的文件，并显示它们的详细信息。  

\$ find /etc -name "\*.log"  

## ()括号的使用  

./apps/Settings/src/com/android/settings/location目录下的文件：  

\$ ls ./apps/Settings/src/com/android/settings/location  

InjectedSetting.java       RadioButtonPreference.java  

LocationMode.java          RecentLocationApps.java  

LocationSettingsBase.java  SettingsInjector.java  

LocationSettings.java  

搜索指定目录名、指定文件名：  

\$ find . -path ./apps/Settings/src/com/android/settings/location -o -name LocationSettings.java  

./apps/Settings/src/com/android/settings/location  

./apps/Settings/src/com/android/settings/location/LocationSettings.java  

加上exec操作：  

\$ find . -path ./apps/Settings/src/com/android/settings/location -o -name LocationSettings.java -exec ls -l {} \;  

-rwxrwxrwx 1 root root 10228 Apr 11  2014 ./apps/Settings/src/com/android/settings/location/LocationSettings.java  

不是希望的结果，哪里错了？  

如果对所有搜索结果使用同样的操作,那么必须**使用()括起来作为一个整体**，**将操作写在()整体的后面**。**如果没有()，那么操作将只是针对最后一个表达式，例子中操作-exec ls -l {} \;只对-name LocationSettings.java有效，对-path ./apps/Settings/src/com/android/settings/location无效**。加上()后结果正确，如下：  

\$ find . \( -path ./apps/Settings/src/com/android/settings/location -o -name LocationSettings.java \) -exec ls -l {} \;  

total 53  

-rwxrwxrwx 1 root root  4458 Apr 11  2014 InjectedSetting.java  

-rwxrwxrwx 1 root root  4810 Apr 11  2014 LocationMode.java  

-rwxrwxrwx 1 root root  4545 Apr 11  2014 LocationSettingsBase.java  

-rwxrwxrwx 1 root root 10228 Apr 11  2014 LocationSettings.java  

-rwxrwxrwx 1 root root  2533 Apr 11  2014 RadioButtonPreference.java  

-rwxrwxrwx 1 root root  7572 Apr 11  2014 RecentLocationApps.java  

-rwxrwxrwx 1 root root 18501 Apr 11  2014 SettingsInjector.java  

-rwxrwxrwx 1 root root 10228 Apr 11  2014 ./apps/Settings/src/com/android/settings/location/LocationSettings.java  

这才是希望的结果。  

\$ find -name Contacts -prune -o -name Mms -prune -o -name PhoneApp.java -print  

\$ find \( -name Contacts -o -name Mms \) -prune -o -name PhoneApp.java -print  

./Phone/src/com/android/phone/PhoneApp.java  

**注意：1.小括号必须用\转义，2.而且\(之后、\)之前必须有空格，即括号与内容之间必须有空格，否则报错。**  

不正确的写法，报错，如下：  

\$ find (-name Contacts -o -name Mms) -prune -o -name PhoneApp.java –print //没有转义  

-bash: syntax error near unexpected token \`-name'  

\$ find \(-name Contacts -o -name Mms \) -prune -o -name PhoneApp.java –print //\(之后没有空格，或\)之前没有空格  

find: invalid expression; you have used a binary operator '-o' with nothing before it.  

## -print/-print0/-0  

### -print和-prune  

\$ find -name Contacts -prune -o -name Mms -prune -o -name PhoneApp.java  

./Contacts //为什么会打印无关信息？  

./Mms       //为什么会打印？  

./Phone/src/com/android/phone/PhoneApp.java  

\$ find -name Contacts -prune -o -name Mms -prune -o -name PhoneApp.java **-print**  

./Phone/src/com/android/phone/PhoneApp.java     → **加-print才能显示正确的结果**  

**结论**：**find有-prune选项时，必须加-print / -print0**？**不加-print会打印一些无关信息。为什么？**  

\$ find -name .repo -prune -o -name .git -prune -o -name AndroidManifest.xml | xargs grep PhoneApp -n ---color  

grep: ./.repo: Is a directory  

grep: ./abi/cpp/.git: Is a directory  

grep: ./art/.git: Is a directory  

grep: ./bionic/.git: Is a directory  

./packages/services/Telephony/AndroidManifest.xml:101:    <application android:name="PhoneApp"  

grep: ./packages/wallpapers/Basic/.git: Is a directory  

grep: ./packages/wallpapers/Galaxy4/.git: Is a directory  

…  

\$ find -name .repo -prune -o -name .git -prune -o -name AndroidManifest.xml **-print** | xargs grep PhoneApp -n ---color  

./packages/services/Telephony/AndroidManifest.xml:101:    <application android:name="PhoneApp"  

\$find -name CallLog.java -print  

**默认就有-print,不需要写？写成\$find . -name CallLog.java就可以。**  

**但是上述有-prune选项的例子中必须要交-print，为什么？**  2013年 SGK  

### find加-prune后显示问题的解决办法  

man find查看帮助文档，证明上述结论是正确的：find有-prune选项时，必须加-print / -print0？--**是的**。不加-print会打印一些无关信息。  

**The -print action is performed on all files for which the whole expression is true, unless it contains an action other than -prune or -quit. Actions which inhibit the default -print are -delete, -exec, -execdir, -ok, -okdir, -fls, -fprint, -fprintf, -ls, -print and -printf. 默认在find的每一个结果为ture的文件上执行-print，除-prune和-quit之外，继承默认-print的包括-delete,-exec,-ok,-ls…**  

### -print、-print0、-0  

如果文件名里包含空格或换行符，xargs 会把文件名截断导致报错。  

建议用 -print0 和 -0 配合：  

find . -name "\*.txt" -print0 | xargs -0 grep -n --color "searchstring"  

更现代的写法(如果系统支持)：可以直接用 find 的 -exec，连 xargs 都省了，既安全又自动带文件名：  

find . -name "\*.txt" -exec grep -n --color "searchstring" {} +  

这样无论找到几个文件，输出格式都会是统一的：文件名:行号:内容。  

**-print在每一个输出后会添加一个回车换行符，而-print0则不会。**  

[root@AaronWong shell\_test]# find /home/AaronWong/ABC/ -type l -**print**  

/home/AaronWong/ABC/libcvaux.so  

/home/AaronWong/ABC/libgomp.so.1  

/home/AaronWong/ABC/libcvaux.so.4  

/home/AaronWong/ABC/libcv.so  

[root@AaronWong shell\_test]# find /home/AaronWong/ABC/ -type l -**print0**  

/home/AaronWong/ABC/libcvaux.so/home/AaronWong/ABC/libgomp.so.1/home/AaronWong/ABC/libcvaux.so.4…  

**注:**  

-print  True; print the full file name on the standard output, followed by a newline. If you are piping the output of find int another program and there is the faintest possibility that the files which you are searching for might contain a newline, then you should seriously consider using the -print0 option instead of -print. See UNUSUAL FILENAMES section for information about how unusual characters in filenames are handled.  

-print0  True; print the full file name on the standard output, followed by a null character (instead of the newline character that -print uses). This allows file names that contain newlines or other types of white space to be correctly interpreted by programs that process the find output. This option corresponds to the -0 option of xargs.  

**find中的-print0和xargs中-0的奥妙**  

**默认情况下, find命令每输出一个文件名,后面都会接着输出一个换行符('\n'), 因此find的输出都是一行一行的。**  

平常我们经常把find和xargs搭配使用，例如：  

find . -name "\*.txt" | xargs rm  

但是这个命令如果遇到文件名里有空格或者换行符，就会出错。因为xargs识别字符段的标识是空格或者换行符，所以如果一个文件名里有空格或者换行符，xargs就会把它识别成两个字符串，自然就出错了。  

这时候就需要-print0和-0了。  

find的默认在每一个结果后加一个'\n'，所以输出结果是一行一行的。  

find -print0表示在find的每一个结果之后加一个NULL字符，而不是默认加一个换行符。当使用了-print0之后，输出就只有一行了。  

[root@hsdatalab3 tmp]# find . -name a.txt  

./jhj\_tmp/a.txt  

./a.txt  

[root@hsdatalab3 tmp]# find . -name a.txt -print0  

./jhj\_tmp/a.txt./a.txt  

xargs -0表示xargs用NULL来作为分隔符。这样前后搭配就不会出现空格和换行符的错误了。选择NULL做分隔符，是因为一般编程语言把NULL作为字符串结束的标志，所以文件名不可能以NULL结尾，这样确保万无一失。  

所以比较我们推荐的比较保险的命令是：  

find . -name "\*.txt" -print0 | xargs -0 rm  

**-print0表示输出以null分隔(-print使用换行\n分隔)；-0表示输入以null分隔。这样要比默认使用-print效率高的多。**  

**默认**情况下,**find每输出一个文件名,后面都会接着输出一个换行符('\n'),因此我们看到的find的输出都是一行一行的**:  

[**注:结果中'\n'是find命令加上去的,是不是其他命令也会"在每个输出结果的结尾加上换行符'\n' ? 是,默认.**]  

\$ ls -l  
total 0  
-rw-r--r-- 1 root root 0 2010-08-02 18:09 file1.logs  
-rw-r--r-- 1 root root 0 2010-08-02 18:09 file2.log  
\$ find -name '\*.log'  
./file2.log  
./file1.log  

比如我想把所有的.log 文件删掉, 可以这样配合xargs一起用:  

\$ find -name '\*.log'  
./file2.log  
./file1.log  
\$ find -name '\*.log' | xargs rm  
\$ find -name '\*.log'  

嗯, 不错, find+xargs 真的很强大. 然而:  

\$ ls -l  
total 0  
-rw-r--r-- 1 root root 0 2010-08-02 18:12 file 1.log  
-rw-r--r-- 1 root root 0 2010-08-02 18:12 file 2.log  
\$ find -name '\*.log'  
./file 1.log  
./file 2.log  
\$ find -name '\*.log' | xargs rm  
rm: cannot remove \`./file': No such file or directory  
rm: cannot remove \`1.log': No such file or directory  
rm: cannot remove \`./file': No such file or directory  
rm: cannot remove \`2.log': No such file or directory  

原因其实很简单,**xargs默认是以空白字符(空格,TAB,换行符)来分割记录的**,因此文件名**./file 1.log**被解释成了两个记录**./file**和**1.log**,不幸的是rm找不到这两个文件。  
为了解决此类问题,聪明的人想出了一个办法,**让find在打印出一个文件名之后接着输出一个NULL字符'\0'而不是换行符'\n', 然后再告诉xargs也用NULL字符来作为记录的分隔符,这就是find -print0和xargs -0的来历**吧。  

\$ ls -l  
total 0  
-rw-r--r-- 1 root root 0 2010-08-02 18:12 file 1.log  
-rw-r--r-- 1 root root 0 2010-08-02 18:12 file 2.log  
\$ find -name '\*.log' -print0 | xargs -0 rm  
\$ find -name '\*.log'  

你可能要问了,**为什么要选'\0'而不是其他字符做分隔符呢? 这个也容易理解:一般的编程语言中都用'\0'来作为字符串的结束标志,文件的路径名中不可能包含'\0'字符.**  

参考：  

[http://blog.sina.com.cn/s/blog\_5f99444c010144iz.html](http://blog.sina.com.cn/s/blog_5f99444c010144iz.html)  

[http://www.linuxeden.com/forum/thread-208739-1-1.html](http://www.linuxeden.com/forum/thread-208739-1-1.html)  

[https://blog.csdn.net/u012772803/article/details/113703029](https://blog.csdn.net/u012772803/article/details/113703029)  

## \* -exec：建议使用更现代的写法  

find . -name "\*.txt" -exec grep -n --color "searchstring" {} +  

## 1.-prune  

-prune经常和-path或-wholename一起使用，以避开某个目录，常见的形式是：  

**\$ find PATH (-path <don't want this path #1> -o -path <don't want this path #2>) -prune -o -path <global expression for what I do want>**  

例子：  

\$ find -name Contacts -prune -o -name Mms -prune -o -name PhoneApp.java -print  

\$ find \( -name Contacts -o -name Mms \) -prune -o -name PhoneApp.java -print  

./Phone/src/com/android/phone/PhoneApp.java  

find查找文件的时候**排除某个/几个文件或目录。**  

比如要在/usr/sam目录下查找不在dir1子目录之内的所有文件，  

**find /usr/sam -path "./dir1" -prune -o -print**  

find [-path ..] [expression] 在路径列表的后面的是表达式  

**-path "./dir1" -prune -o -print是-path "./dir1" -a -prune -o -print的简写表达式**。-a和-o都是**短路求值**，与shell的&&和||类似。  

如果-path "./dir1"为真，则求值-prune ,**-prune返回真并且忽略该路径**，**-a逻辑表达式为真**，于是，**-o之前的表达式为真，将不再执行-o之后的语句**，**不求值-print**，整个或逻辑表达式为真。((注意,**不要把-prune理解为非’!’**))  

如果-path "./dir1"为假，**则不求值-prune**，**-a逻辑表达式为假**，从而，**-o之前的表达式为假，将继续执行-o之后的语句**，即**求值-print:打印**, -print返回真，或逻辑表达式为真。(**-a优先级比-o高**。)  

这个表达式组合特例可以用伪码写为：  

**if -path "/usr/sam" then**  

**-prune**  

**else**  

**-print**  

用于避开多个文件夹。  

find /usr/sam \( -path /usr/sam/dir1 -o -path /usr/sam/file1 \) -prune -o -print  

1.圆括号表示表达式的结合。  

2.\表示引用，即指示shell不对后面的字符作特殊解释，而留给find命令去解释其意义。  

3.查找某一确定文件，-name等选项加在-o 之后  

#find /usr/sam \( -path /usr/sam/dir1 -o -path /usr/sam/file1 \) -prune -o -name "temp" -print  

\$ find . \(-name apps -o -name PhoneApp.java \)  

find: invalid expression; you have used a binary operator '-o' with nothing before it.  

\$ find . \( -name apps -o -name PhoneApp.java \) //OK，**左括号(之后要加空格**，为什么？  

**例1.**\$ find -name Android.mk  

./BasicSmsReceiver/Android.mk  

./BasicSmsReceiver/tests/Android.mk  

./Bluetooth/Android.mk  

./Bluetooth/jni/Android.mk  

**例2.**\$ find -name BasicSmsReceiver -o -name Android.mk  

./BasicSmsReceiver  

./BasicSmsReceiver/Android.mk  

./BasicSmsReceiver/tests/Android.mk  

./Bluetooth/Android.mk  

./Bluetooth/jni/Android.mk  

**例3.**\$ find -name BasicSmsReceiver -prune -o -name Android.mk  

./BasicSmsReceiver  // 为什么会打印这个？  

./Bluetooth/Android.mk  

./Bluetooth/jni/Android.mk  

**例4.**\$ find -name BasicSmsReceiver -prune -o -name Android.mk -print  //加上-print就不会打印./BasicSmsReceiver了  

./Bluetooth/Android.mk                                          // → **加-print才能显示正确的结果**  

./Bluetooth/jni/Android.mk  

\$find -name BasicSmsReceiver -prune -o -name Android.mk要**拆分**成几个段来理解，是\$find -name BasicSmsReceiver -a -print -a -prune -o -name Android.mk -a -print的简写，因此，其**执行流程**是，找到BasicSmsReceiver目录时，返回真，于是执行-a后的部分，-print打印./BasicSmsReceiver并返回真，-prune之前部的分返回真，**-prune返回真并且忽略这个目录**，**-o之前的部分返回真，-o后的部分不再执行。** 找到不是BasicSmsReceiver目录时，-a之前的部分返回假，-print后的部分不执行，-a表达式返回假，-prune之前的部分返回假，**-prune返回假**，**-o之前部分返回假，继续执行-o之后的部分**，打印./Bluetooth/Android.mk、./Bluetooth/jni/Android.mk。  

**关键：拆分成可执行最小单元，对执行流程一步一步的分析**。  

**问题：这样可以解释例3，但是无法解释例4末尾加了-print后就不打印了。**→ **加-print才能显示正确的结果**  

\$ find . -name .repo -prune -o -name .git -prune -o -path ./out -prune -o -type f -name 'AndroidManifest.xml' -print0  

linux下的常用命令find，加上不同的参数，可以使你很容易的找到需要的文件，但是有些时候，你在查找文件的同时，可能不需要在某文件夹下查找，这时候-prune就用上了：  

\$ find . -path './scripts' -prune -o -name '\*.pl' -print //在当前目录下寻找pl后缀的文件，不在scripts下寻找  

\$ find ./cache ! -name '\*.html' -type f //查找cache目录下不是html的文件  

\$ find . -path './includes' -prune -o -type d -maxdepth 1 –print //列出当前目录下的目录名,排除includes目录,后面的-print不能少  

\$ find / \( -path /home/ -o -path /root \) -prune -nouser -type f -exec ls -l {} \; //排除多个目录,”(“前是带”\”的  

排除某个路径，有两种方法，用-path或-name参数  

\$ find . -path ./apps -prune -o -name PhoneApp.java  

./apps  

./apps/Phone/src/com/android/phone/PhoneApp.java  

\$ find . -name apps -prune -o -name PhoneApp.java  

./apps  

prune 英 [pru:n] 美 [prun]  

vi. 删除；减少 vt. 修剪(树木等)；删除；剪去；精简某事物，除去某事物多余的部分  

n. 西梅脯，西梅干；深紫红色；傻瓜；〈美〉没趣的人，讨厌的人  

## 1.总结  

**1.逻辑，真、假，短路求值，-a/-o/!/&&/||。**  

**2.-prune的逻辑值等于-prune前面表达式的逻辑值，用于匹配一个目录，如果-prune的逻辑值为真，则忽略该目录。**  

## -name  

-name属于表达式中的**测试项(test)**，它**按照文件名模式来匹配文件**，**若匹配则返回true，否则返回false**--理解这个才能理解多个条件写在一起的原理  

文件名最好用引号将文件名模式引起来，防止shell自己解析要匹配的字符串。单引号或双引号都可以。  

文件名支持'\*','?','[]'三个元字符，例如查找test.c、test.h文件，find -name "test.[ch]"。  
例如，想要的当前目录及子目录中查找文件名以一个大写字母开头或者以小写a或b开头的文件，可以用：  

![](images/0036f7110a8d43362c6b0bbf75aea96c060a52b294f9a1d5c43217d8f17f47b7.png)  

\$ find . -name **"[A-Za-b]\*"**   
./a\_book\_of\_c.chm  
./TMP1234  

如果想在当前目录查找文件名不以大写字母开头，之后跟一个小写字母，再之后是两个数字，最后是.txt的文件，可以这么用：  

\$ find . -name **"[^A-Z][a-z][0-9][0-9].txt"**  

./@y38.txt  

**注意：此处的模式匹配是通配符，不是正则表达式。**  
-name对大小写字母敏感，如果想匹配时不考虑大小写可以使用-iname测试项。'i'可以加在许多选项前面，比如-ipath,-iregex,-iwholename等等，都是表示大小写不敏感。  

**\$ find -path apps** //错误  

**\$ find -path ./apps**  

**./apps**  

**\$ find -name apps**  

./apps  

./apps/Tag/canon/src/com/android/apps  

./apps/Tag/src/com/android/apps  

**\$ find -name ./apps  //执行报错**  

结论：文件名为apps，注意**目录也是文件**。**Linux一切皆文件**。  

./apps/Tag/canon/src/com/android/apps，./apps/Tag/canon/src/com/android/目录下的apps文件。  

**注意：./、./apps/Tag/canon/src/com/android/是路径，不是名字，名字是apps，名字不包括路径。**  

**因此，-name参数中不能带路径，而-path参数必须带路径。**  

## path参数、-path选项  

**\$ find . -name Mms -prune -o -name Android.mk -print**  

./Contacts/Android.mk  

./Settings/Android.mk  

**\$ find /mnt/hgfs/test/apps -name Mms -prune -o -name Android.mk -print**  

/mnt/hgfs/test/apps/Contacts/Android.mk  

/mnt/hgfs/test/apps/Settings/Android.mk  

**结论：find的路径参数使用相对路径，那么其结果也是相对路径，如果路径参数使用绝对路径，那么其结果也是绝对路径。**  

**\$ find -name Mms -prune -o -name Android.mk -print**  

./Contacts/Android.mk  

./Settings/Android.mk  

**结论：如果省略路径参数，那么默认是当前目录，搜索结果是相对路径。**  

\$ find ./apps -name PhoneApp.java  

./apps/Phone/src/com/android/phone/PhoneApp.java  

\$ find apps -name PhoneApp.java  

apps/Phone/src/com/android/phone/PhoneApp.java  

原则上是必须使用相对路径的，简化写成apps也可以。但是在shell脚本代码中必须使用相对路径，不可以简化写。  

\$ find test -path "test/test3" -prune -o -print  

\$ find ./test -path "./test/test3" -prune -o -print  

\$ find /mnt/hgfs/test -path "/mnt/hgfs/test/test3" -prune -o -print  

**注意：命令参数path的写法和选项-path的参数的写法必须一致。**  

\$ find . -path "./test3" -prune -o -print  

\$ find -path "./test3" -prune -o -print  

path参数省略时默认是当前目录，而且是相对路径，-path选项的参数使用相对路径。  

-path只是匹配**find出来的路径名**，**如果"命令参数path"用的是绝对路径，那么"选项path的参数"也必须用绝对路径，如果"命令path"用的是相对路径，那么"选项-path的参数"也必须用相对路径。**  

并且**-path的参数中路径末尾不能加/**，例如，查找当前目录(/home/student)下的tmp.txt文件，但是想要避开sep目录：  

\$ find /home/student -path /home/student/sep -prune -o -name "tmp.txt" -print //正确  

\$ find /home/student -path /home/student/sep/ -prune -o -name "tmp.txt" -print //错误  

sep后面不能加/，即/home/student/sep/是错误的，如果当前目录为/home/student也可以这样  

\$ find . -path ./sep -prune -o -name "tmp.txt" -print //正确  

\$ find . -path ./sep/ -prune -o -name "tmp.txt" -print //错误  

**find命令中使用路径**  

\$ find . -path 'kernel' –prune //错。这里并没有起到忽略当前目录下kernel目录的作用  

\$ find . -path './kernel' –prune //对。相对路径必须加./。  

日常使用cd命令的时候并没有使用**相对路径符号./**，这是**简化**写法，但是**写在表达式或代码中必须加上相对路径符号**。  

**\$ find -path apps //错**  

**\$ find -path ./apps //对。是\$ find . -path ./apps的简写。**  

**./apps**  

**\$ find -name apps //对。是\$ find . -name apps的简写。**  

./apps  

./apps/Tag/canon/src/com/android/apps  

./apps/Tag/src/com/android/apps  

**\$ find -name ./apps  //错。执行报错**  

\$ find /cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/ -name apps  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/Tag/canon/src/com/android/apps  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/Tag/src/com/android/apps  

\$ find /cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages -path /cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages  

**小结：**  

注意：**文件名是apps，不是./apps。** 注意：**目录也是文件**，目录文件。**Linux一切皆文件**。  

**注意：./、./apps/Tag/canon/src/com/android/是路径，不是name，name是apps，name不包括路径部分。**  

**因此，-name参数中不能带路径部分，而-path参数必须带路径部分，相对路径前加./，绝对路径前加/。**  

\$ ls ./services/telephony/src/com/android/phone | grep PhoneApp.java  

PhoneApp.java  

\$ find ./services/telephony/src/com/android/phone -name PhoneApp.java  //可以  

./services/telephony/src/com/android/phone/PhoneApp.java  

\$ find -path ./services/telephony/src/com/android/phone -name PhoneApp.java  //为什么不可以？  

两个条件-path和-name之间不可以用-a连接？只能用-o？  

参考：总结,Linux命令.doc -> find,文件查找  

-path p:按照路径名查找文件,**路径名称符合p的文件**, -ipath p会忽略大小写  

-name name:按照文件名查找文件,**文件名称符合name 的文件**。-iname name会忽略大小写  

**注意**：-path和-name一样，都是**按照名字查找**，只不过一个代表目录名字，一个代表文件名字：普通文件。  

**注意**：目录也是文件：目录文件。  

find -path /path1/path2/dir应该等效于find -type d -name dir。  

对于find -path ./services/telephony/src/com/android/phone -name PhoneApp.java，等效于find -path ./services/telephony/src/com/android/phone -a -name PhoneApp.java，因为目录也是文件，这里，文件名字既是./services/telephony/src/com/android/phone、又是PhoneApp.java，当然不存在这样的文件。因此只能用-o、不能用-a。  

find . -path ./apps && find . -name PhoneApp.java和find . -path ./apps -o -name PhoneApp.java结果一样，原理和执行过程不一样  

./apps  

./apps/Phone/src/com/android/phone/PhoneApp.java  

\$ find . -path ./apps || find -name PhoneApp.java  

./apps   //短路求值  

\$ find . -name .git  

./BasicSmsReceiver/.git  

./Bluetooth/.git  

./Browser/.git  

\$ find . -path BasicSmsReceiver -prune -o -name .git -print //错误。  

./BasicSmsReceiver/.git  //这里并没有起到忽略当前目录下BasicSmsReceiver目录的作用  

./Bluetooth/.git  

./Browser/.git  

\$ find . -path ./BasicSmsReceiver -prune -o -name .git -print //正确。  

./Bluetooth/.git  

./Browser/.git  

\$ find . -name BasicSmsReceiver -prune -o -name .git -print //正确。注意name是不包含路径部分的，不要写成./BasicSmsReceiver，参考  

./Bluetooth/.git  

./Browser/.git  

\$ find /cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps -name .git -print  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/BasicSmsReceiver/.git  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/Bluetooth/.git  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/Browser/.git  

\$ find /cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps -path \  

'/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/BasicSmsReceiver**/**' -prune -o -name .git -print  

find: warning: -path /cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/BasicSmsReceiver/ will not match anything because it ends with /.  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/BasicSmsReceiver/.git  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/Bluetooth/.git  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/Browser/.git  

\$ find /cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps -path \  

'/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/BasicSmsReceiver' -prune -o -name .git -print  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/Bluetooth/.git  

/cygdrive/c/ziliao/sourcecode/android-4.4.3\_r1\_linaro/packages/apps/Browser/.git  

## 1.-a/-o/!  

\$ find -path .repo -prune -o -name .git -prune -o -name AndroidManifest.xml | xargs grep -w PhoneApp -n ---color  

\$ find \( -path .repo -o -name .git \) -prune -o -name AndroidManifest.xml | xargs grep -w PhoneApp -n ---color  

./packages/services/Telephony/AndroidManifest.xml:101:    <application android:name=”PhoneApp”  

**逻辑运算符：！，-and(-a)，-or(-o)。**  

(1)find /tmp -size +10000c -and -mtime +2 #在/tmp目录下查找大于10000字节并在最后2分钟内修改的文件  
(2)find / -user fred -or -user george #在/目录下查找用户是fred或者george的文件文件  
(3)find /tmp ! -user panda　　#在/tmp目录中查找所有不属于panda用户的文件  

function jgrep(){ find . -name .repo -prune -o -name .git -prune -o -type f -name "\*\.java" -print0 | xargs -0 grep ---color -n "\$@" } #摘自android源码，myandroid/build/envsetup.sh  

function cgrep(){ find . -name .repo -prune -o -name .git -prune -o -type f \( -name '\*.c' -o -name '\*.cc' -o -name '\*.cpp' -o -name '\*.h' \) -print0 | xargs -0 grep ---color -n "\$@"}  

**逻辑，真、假，短路求值，-a/-o/!/&&/||**，参考-prune参数的总结。  

①\$ find . -path ./services -name PhoneApp.java //为什么这样不可以？  

②\$ find . -path ./services -a -name PhoneApp.java //为什么这样不可以？  

③\$ find . -path ./services -o -name PhoneApp.java //为什么这样可以？短路求值？  

./services  

./services/Telephony/src/com/android/phone/PhoneApp.java  

④\$ find ./services -name PhoneApp.java  

./services/Telephony/src/com/android/phone/PhoneApp.java  

⑤\$ find . -name services -a -name PhoneApp.java//为什么这样不可以？ -a选项不可用？  

**解释如下：**  

了解其**原理、执行过程。**  

①\$ find . -path ./services -name PhoneApp.java，**等效于**②\$ find . -path ./services -a -name PhoneApp.java，  

**执行过程**，找到./services目录，返回真，则继续执行后续步骤，在./services目录下查找PhoneApp.java文件，由于./services  

目录下不存在这个文件，故找不到。查找到./services以外的目录时，例如查找到./services/Telephony目录，不满足./services  

的条件，返回假，不再执行后续步骤。  

**注意：PhoneApp.java在./services/Telephony/src/com/android/phone/目录(./services的子目录)，而不是./services目录，** 所  

以找不到。  

③\$ find . -path ./services -o -name PhoneApp.java 和④\$ find ./services -name PhoneApp.java 是不一样的。  

find ./services -name PhoneApp.java是**在./services目录及其子目录下查找PhoneApp.java文件**，而find . -path ./services -o  

-name PhoneApp.java是查找-path名为./services的目录、或者名字为PhoneApp.java的文件，其**执行过程：** 查找到./services  

目录，返回真，不再执行后续步骤，此时打印./services目录；而查找到./services以外的目录返回假，继续查找PhoneApp.java  

文件，打印查找到的PhoneApp.java文件。  

因此find -path ./services -o -name PhoneApp.java会返回./services和./services/Telephony/src/com/android/phone/PhoneApp.java。  

而find ./services -name PhoneApp.java在./services目录及其子目录下查找PhoneApp.java文件，只返回查找到  

的./services/Telephony/src/com/android/phone/PhoneApp.java文件。  

⑤\$ find . -name services -a -name PhoneApp.java//为什么这样不可以？ -a选项不可用？  

解释：名字既然是services又是PhoneApp.java，逻辑上错误，两者不能用-a连接。名字services表示services目录，名字  

PhoneApp.java表示PhoneApp.java文件。\$ find . \( -name apps -o -name PhoneApp.java \) //这样是可以的  

⑥\$ find . \(-name apps -o -name PhoneApp.java \)  

find: invalid expression; you have used a binary operator '-o' with nothing before it.  

\$ find . \( -name apps -o -name PhoneApp.java \)  //OK，左括号(之后加空格，为什么？-- **\(之后、\)之前必须有空格**  

./apps  

./apps/Phone/src/com/android/phone/PhoneApp.java  

./apps/Tag/canon/src/com/android/apps  

./apps/Tag/src/com/android/apps  

./apps/Tag/tests/src/com/android/apps  

## 1.-a,-o,-path,-name,-prnue拆分和理解  

[http://blog.csdn.net/sosodream/article/details/6410846](http://blog.csdn.net/sosodream/article/details/6410846)  

晚上群里有人讨论起find命令，为find命令的-o,-a困扰，相当混乱的感觉，特整理了一下。  

首先得要提几点find命令的基本知识点，以此为基础进行find命令解析  

一：find的基本模式和默认规则  

find的基本模式是: **find [path] [express]**  /\*man find最上边的命令格式 \*/  

path可以省略，默认是当前目录，  

**express又分为options(选项)+test(条件)+actions(动作)**,express可以逻辑复合  

options  

test条件是的结果是**真和假**，可以省略的，若条件省略，则默认为true，ture则执行动作actions。  

actions动作也是可以省略的，默认的action是-print，即做输出。  

由上二条可以看也，整个express省略的话，就是执行-print,打印出所有目录项(包括目录和文件)。  

搞清楚了find的模式了，再来看命令就清楚多了  

第一条命令： find -true -o -name -print  

是复合的expression,分为二个子expression做逻辑或  

前部分-true,只有test没有action,默认是-print  

由于是逻辑或，前边为真，后部分-name -print就可以省略不看了  

这个命令相当于：find，即打出所有目录项(目录和文件)  

第二条： find -true -name -print  

只是一个expression  

-true -name 这是二个条件，相当于-true -and -name  相当于-name  

-name的完整格式是-name pattern,后边若不加文件模式pattern，则pattern为null,目录项(文件和目录)都是不可能为null，所以匹配失败，test成false  

这条命令相当于：find -name -print ,相当于find -false  

第三条命令：find -true -a -print -a -name a -a -print  

这条命令跟第一条命令差别关健在于，第一条命令是或操作，这条命令是与操作；  

或操作的话，前边正确了，就不执行后边的了，(**短路逻辑**)；  

与操作的话，相当于把-a前后的命令写在一起，从左到右开始，遇到操作就执行操作，遇到test就在原来的条件基础上再and新条件  

看第三条命令： find -true -a -print -a -name a -a -print  

这条命令等价于：find -true -print -name a -print  

从左到右开始：  

-true,是个test,此时条件为真(此时expression未结束，所以没执行默认的-print)  

-print,是个action,输出  

-name a,是个test,与前一个-true形成and : -true -and -name a,如果文件名为a即为true,否则false  

-print ，是个action,在当前test为true时执行  

所以这条命令的结果是：a文件打二次，其他文件打一次  

第四条命令： find -true -a -print -o -name a -a -print  

这条命令注意命令的**优先级**，在逻辑操作中，与操作忧先于或操作(与c语言同)  

所以这条命令相当于： find -true -print -o -name a -print  

-o,参考第一条第二条命令的处理，不再解释  

第五条命令，是man find里的一个例子：  

find . -path ’./src/emacs’ -prune -o -print  

先提二点  

这条命令,用到了-prune，注意这里-prune是个action,而不是test。  

**对这条find命令拆分**  

path为.,即当前目录，  

expression为复合句，用-o拆分成二个子句,**只有前一子句false时，才执行第二子句**。  

第一个：-path ’./src/emacs’ -prune  

这里**test条件**为：-path ’./src/emacs’，  

**action**为：-prune ，执行“跳过子目录解析”，  

**若test 结果为false，即没匹配到./src/emacs，是不执行action的，expression为假，继续执行后续动作print。**  

**若test 结果为true，即匹配到  ./src/emacs ，则执行action：跳过，expression为真，不再执行后续动作print。**  

第二个：-print  

这个子句省略了test,默认即为true,-print是acion，即输出，  

**在前一个语句的false的情况下才执行第二个语句**，  

所以整个复合的expression为，跳过目录./src/emacs，输出其他目录项。  

## 1.find中子目录的写法,在指定目录下查找  

\$ find ./dir0 -prune -o -name \*.txt -print  

\$ find ./frameworks/ -name \*.java -type f -print | xargs grep "\bimplements\b.\*\bIState\b" -n --color  

\$ find ./ \( -path './dir0\*' -o -path './dir1\*' \) -name \*.txt –print //在dir0、dir1及子目录下查找txt后缀文件  

\$ find ./ \( -path './dir0\*' -o -path './dir1\*' \) -prune -o -name \*.txt -print  

\$ find . -path "\*dir[12]" -prune -o -name file -print  

./file  

./dir/file  

./dir/dir555/file  

\$ find . -path "\*dir\*" -prune -o -name file -print  

./file  

小结：-path "\*dir[12]"，-path选项的参数可以使用通配符。  

假如在当前目录下查找文件，且当前目录下有很多文件及目录(多层目录)，包括dir0、dir1和dir2 ...等目录及dir00、dir01...dir10、dir11...等子目录。  

1. 在当前目录下查找所有txt后缀文件  

find ./ -name \*.txt  

2.在当前目录下的dir0目录及子目录下查找txt后缀文件  

find ./ -path './dir0\*' -name \*.txt  

3.在当前目录下的dir0目录下的子目录dir00及其子目录下查找txt后缀文件  

find ./ -path '\*dir00\*' -name \*.txt  

4.在除dir0及子目录以外的目录下查找txt后缀文件  

find ./ -path './dir0\*' -a -prune -o -name \*.txt -print  

说明：-a 应该是and的缩写，意思是逻辑运算符‘或’(&&); -o应该是or的缩写,意思是逻辑运算符‘与’(||), -not 表示非.  

命令行的意思是：如果目录dir0存在(即-a左边为真)，则求-prune的值，-prune 返回真，‘与’逻辑表达式为真(即-path './dir0\*' -a -prune 为真)，find命令将在除这个目录以外的目录下查找txt后缀文件并打印出来；如果目录dir0不存在(即-a左边为假)，则不求值-prune ，‘与’逻辑表达式为假，则在当前目录下查找所有txt后缀文件。  

5.在除dir0、dir1及子目录以外的目录下查找txt后缀文件  

find ./ \( -path './dir0\*' -o -path './dir1\*' \) -a -prune -o -name \*.txt -print  

注意：圆括号()表示表达式的结合。即指示shell不对后面的字符作特殊解释，而留给 find 命令去解释其意义。由于命令行不能直接使用圆括号，所以需要用反斜杠'\'进行转意(即'\'转意字符使命令行认识圆括号)。同时注意'\('，'\)'两边都需空格。  

6.在dir0、dir1及子目录下查找txt后缀文件  

find ./ \( -path './dir0\*' -o -path './dir1\*' \) -a -name \*.txt -print  

+1. 在所有以名为dir\_general的目录下查找txt后缀文件  

find ./ -path '\*/dir\_general/\*' -name \*.txt -print  

附：[Linux中find命令-path -prune用法详解](Linux中find命令-path%20-prune用法详解)[http://www.cnblogs.com/hopeworld/archive/2011/04/08/2009252.html](http://www.cnblogs.com/hopeworld/archive/2011/04/08/2009252.html)  

## 1.使用通配符  

可以使用通配符模式来匹配文件，**记住要用引号将文件名模式引起来**。  

在\$HOME目录查找文件名符合\*.txt的文件。  

\$ find \~ -name "\*.txt" -print  

想要在当前目录及子目录中查找所有的‘ \*.txt’文件，可以用：  

\$ find . -name "\*.txt" -print  

想要的当前目录及子目录中查找文件名以一个大写字母开头的文件，可以用：  

\$ find . -name "[A-Z]\*" -print  

想要在/etc目录中查找文件名以host开头的文件，可以用：  

\$ find /etc -name "host\*" -print  

想要查找\$HOME目录中的文件，可以用：  

\$ find \~ -name "\*" -print 或find . -print  

要想让系统高负荷运行，就从根目录开始查找所有的文件。  

\$ find / -name "\*" -print  

如果想在当前目录查找文件名以两个小写字母开头，跟着是两个数字，最后是.txt的文件，下面的命令就能够返回名为  

ax37.txt的文件：  

\$find . -name "[a-z][a-z][0--9][0--9].txt" -print  

**包含通配符时必须加双引号**  

\$ find -name AtChannel.java  

\$ find -name "\*.java"  

\$ find -name "AtChan\*.java"  

\$ find -name "AtChan\*.java" -o -name "Vo\*.java"  

\$ find -name "AtChan\*.java" -o -name "Vo\*.java" -type f  

## 1.使用正则表达式  

function sgrep() {  

find . -name .repo -prune -o -name .git -prune -o -type f -iregex '.\*\.\(c\|h\|cpp\|S\|java\|xml\|sh\|mk\)' -print0 | xargs -0 grep --color -n "\$@"  

}  //-regex,使用正则表达式，-iregex,不区分大小写。  

使用-regex时有一点要注意：**-regex**不是匹配文件名，而是**匹配完整的文件名(包括路径)**。例如，当前目录下有一个文件"abar9"，如果你用"ab.\*9"来匹配，将查找不到任何结果，正确的方法是使用".\*ab.\*9"或者".\*/ab.\*9"来匹配。  
针对上面的那个查找c代码的问题，可以这么写：  

\$ find . -regex **".\*[0-9]\*\.c"** –print  

./2234.c  

还有一个设置项(option)'-regextype'，可以让你根据自己的喜好选择使用的正则表达式类型，大家可以试试。  

find path -regex "xxx"  

find path -iregex "xxx"  

这两条命令都是运用base-regexp对文件路径进行匹配，iregex忽略大小写。  

但是给出的正则表达式必须要匹配完整的文件路径  

比如：find / -regex "find" 这样子是找不到/usr/bin/find的，要像这样find / -regex ".\*find"或者更精确一点find / -regex ".\*/find"  

如果要使用扩展的正则表达式，对于BSD系的find可以在路径名前加一个"-E"选项  

GNU的find支持多种风格的正则表达式，用-regextype 指定所使用的正则表达式类型，可选的有emacs(默认)，posix-awk，posix-basic，posix-egrep，posix-extended，喜欢了grep -E，所以我就用posix-egrep了  

find / -regextype "posix-egrep" -regex ".\*/find"  

注意：\$find \*.c，表示查找以.c结尾的文件，这里的\*是**通配符**，而**不是正则表达式**中的\*，其含义也不一样，通配符\*表示该位置出现0**个或多个任意**字符**，** 正则表达式中\*表示**\*前面的字符出现0次或多次**。  

参考文档：1.1.1.正则,总结,知识点,经验.doc  

\$ find \( -name "\*.htm" -o -name "\*.html" \) -a -ctime -30 \  

-exec ln {} /var/www/obsolete \;  

注意：-name "\*.htm" -o -name "\*.html"，其中的\*是通配符，不是正则表达式。  

\$ find . -regex **".\*/[0-9]\*/.c"** –print  

./2234.c  

这里的\*才是正则表达式符号。  

直接跟在find等命令的参数和选项中的\*/?是通配符，只有-regex等明确使用正则表达式的选项参数中的\*/?才是正则表达式  

符号。  

## 1.find的原理  

**功能强大的find**  

[http://blog.csdn.net/jakee304/article/details/1792830](http://blog.csdn.net/jakee304/article/details/1792830)  

find之强大毋庸置疑，此处只是带领大家一窥find门径，更详细的说明见man find和info find。  
整篇文章循序渐进，从最常用的文件名测试项开始步步深入，到第六节基本讲完find处理文件的规则，再之后的章节是一些常用表达式的说明。  

(此篇中所有选项及例子基于GNU find version 4.2.28)  

## (一)Get Start  

最简单的find用法莫过于如此：  

\$ find .  

查找当前目录下的所有文件(包括目录和普通文件)。  

find命令的一般格式为：  

**find [-H] [-L] [-P] [path...] [expression]**  

其中，'-H' '-L' '-P'三个选项主要是用来处理符号连接，'-H'表示只跟随命令行中指定的符号连接，'-L'表示跟随所有的符号连接，'-P'是默认的选项，表示不跟随符号连接。  
例如，在我的当前目录下有一个符号连接e1000，现在我想查找文件名中最后一个字母是数字的源文件，那么  

\$ find -H . -name **"\*[0-9].c"** –print  

![](images/0036f7110a8d43362c6b0bbf75aea96c060a52b294f9a1d5c43217d8f17f47b7.png)  

./2234.c  

像上面这样写只能查找出当前目录下符合要求的文件，却找不出e1000下的文件。因此可以这么写：  

\$ find -H e1000 . -name **"\*[0-9].c"** -print  

或者使用 '-L'选项  

\$ find -L . -name **"\*[0-9].c"** -print  

格式中的**[path...]** 部分表示以此目录为根目录进行搜索。  

格式中的**[expression]** 是一个表达式。**最基本的表达式分为三类：设置项(option)、测试项(test)、动作项(action)，** 这三类又可以通过逻辑运算符(operator)组合在一起形成更大更复杂的表达式。设置项(如-depth,-maxdepth等)针对这次查找任务，而不是仅仅针对某一个文件，设置项总是返回true；测试项(test)则不同，它针对具体的一个文件进行匹配测试，如-name,-num,-user等，返回true或者false；动作项(action)则是对某一个文件进行某种动作(最常见的如-print)，返回true或者false。  
**正是[expression]部分的丰富，才使得find如此强大。** 此部分较复杂，后面慢慢说明。  

## (二)文件名  

根据文件名来查找一个文件是大家经常遇到的事情，第一节中的'-name'正是解决此问题的。  
-name属于表达式中的测试项(test)，它按照文件名模式来匹配文件，若匹配则返回true，否则返回false。最好用引号将文件名模式引起来，防止shell自己解析要匹配的字符串。(可以用单引号也可以用双引号，单引号和双引号在shell环境中的区别见后续部分)  
例如，想要的当前目录及子目录中查找文件名以一个大写字母开头或者以小写a或b开头的文件，可以用：  

\$ find . -name **"[A-Za-b]\*"** –print  

./a\_book\_of\_c.chm  

![](images/0036f7110a8d43362c6b0bbf75aea96c060a52b294f9a1d5c43217d8f17f47b7.png)  

./TMP1234  

如果想在当前目录查找文件名不以大写字母开头，之后跟一个小写字母，再之后是两个数字，最后是.txt的文件，可以这么用：  

\$ find . -name **"[^A-Z][a-z][0-9][0-9].txt"** –print  

![](images/0036f7110a8d43362c6b0bbf75aea96c060a52b294f9a1d5c43217d8f17f47b7.png)  

./@y38.txt  

注意：此处的模式匹配并不符合正则表达式。  

-name对大小写字母敏感，如果想匹配时不考虑大小写可以使用-iname测试项。'i'可以加在许多选项前面，比如-ipath,-iregex,-iwholename等等，都是表示大小写不敏感。  

## (三)正则表达式  

使用上面的-name测试项能解决许多问题，但是有些还是不太好办，比如：查找当前目录下名称全部为数字的c源代码文件，这时就该'-regex'出手了。正则表达式绝对值得你去好好研究一下，在unix系统下太有用了，这里不做过多说明，请读者自行学习。  
-regex同样属于测试项。**使用-regex时有一点要注意：-regex不是匹配文件名，而是匹配完整的文件名(包括路径)**。例如，当前目录下有一个文件"abar9"，如果你用"ab.\*9"来匹配，将查找不到任何结果，正确的方法是使用".\*ab.\*9"或者".\*/ab.\*9"来匹配。  
针对上面的那个查找c代码的问题，可以这么写：  

\$ find . -regex **".\*[0-9]\*\.c"** –print  

![](images/0036f7110a8d43362c6b0bbf75aea96c060a52b294f9a1d5c43217d8f17f47b7.png)  

./2234.c  

还有一个设置项(option)'-regextype'，可以让你根据自己的喜好选择使用的正则表达式类型，大家可以试试。  

注意：\$find \*.c，表示查找以.c结尾的文件，这里的\*是**通配符**，而**不是正则表达式**中的\*，其含义也不一样，通配符\*表示该位置出现**1**  

**个或多个任意**字符**，** 正则表达式中\*表示**\*前面的字符出现0次或多次**。参考《1.1.1.A正则表达式(基础教程).docx》  

## (四)wholename与path  

既然上一节提到了完整文件名(包括路径名)，那么这里不妨说一下-wholename和-path。  
-wholename和-path都属于测试项(test)，而且功能也一样。-path从字面上看给人一种错觉，好像只匹配路径名(或者目录名)，其实它也可以匹配文件名，因此-wholename这个名字更贴切一些。  
看看这个例子，当前目录下有一个phone目录，phone目录里有一个文件名称是puk.txt，使用-path：  

\$ find . -path **'\*phone/pu\*'**  

./phone/puk.txt  

另外要提一点：使用-path的一般格式是：**find [path ...] -path pattern ...**  
它的意思是：在[path ...]部分指明的路径上，使用pattern匹配所有文件的完整文件名；而不是说在类似的pattern目录下查找文件。  

## (五)逻辑运算符  

有了上面三个选项，你现在应该对文件名的相关匹配得心应手了，对于不是很复杂的查找应该也胜任了。但是看看这个例子，解释一下它在做什么？  

**\$ find . -size +0c -wholename "\*e\*[0-9]\*" -o ! /( -name "." -o -name "\*phone" /) -prune  -name "\*.c" -user xixi -o -name "\*phone"**  

下面是当前目录下的所有文件：  

\$ ls -l  
total 224  
-rw-r--r-- 1 xixi  admin      0 2007-11-01 17:34 0dfe.c  
-rw-r--r-- 1 abc admin      0 2007-10-30 15:56 0s8a.txt  
-rw-r--r-- 1 abc admin      0 2007-11-04 01:00 0TMP123  
-rw-r--r-- 1 abc admin     73 2007-11-05 15:33 2234.c  
-rw-r--r-- 1 abc admin     72 2007-11-05 15:34 3e10.c  
-rw------- 1 abc admin 224017 2006-03-16 12:16 a\_book\_of\_c.chm  
lrwxrwxrwx 1 abc admin     15 2007-11-04 11:48 e1000 -> ../e1000-7.6.9/  
-rw-r--r-- 1 abc admin     70 2007-11-05 14:57 e100.dat  
lrwxrwxrwx 1 abc admin     13 2007-11-05 14:59 e100puk.txt -> phone/puk.txt  
-rw-r--r-- 1 abc admin      0 2007-11-06 22:21 e680phone  
drwxr-xr-x 2 abc admin     37 2007-11-06 22:24 phone  
drwxr-xr-x 2 abc admin     20 2007-11-07 01:07 phone1  
drwxr-xr-x 2 abc admin      6 2007-11-05 15:37 phone2  
-rw-r--r-- 1 abc admin     67 2007-11-04 12:23 @y38.txt  

phone\$ ls -l  
total 4  
-rw-r--r-- 1 abc admin  0 2007-11-06 22:24 e680gphone  
-rw------- 1 abc admin 38 2007-11-05 14:58 puk.txt  

phone1\$ ls -l  
total 0  
-rw-r--r-- 1 xixi admin 0 2007-11-07 01:07 hello.c  

phone2\$ ls -l  
total 0  

要想解决上面的问题就得学习一下find中的逻辑运算符。逻辑运算符主要有以下几个，按照优先级从高到低的顺序如下：  
 *( expr )*  

括号优先级最高，首先对括号内的求值  

*! expr*  

对expr表达式的值取反  

*-not expr*  

同上，但是POSIX不支持  

*expr1 expr2*  

不加任何运算符，相当于两个之间加and，即与运算，两个表达式值都为true整个才返回true。先对expr1表达式求值，若为false，则不对expr2求值。  

*expr1 -a expr2*  

同上  

*expr1 -and expr2*  

同上，但是POSIX不支持  

*expr1 -o expr2*  

表示对expr1和expr2两个表达式的值求或，左右两个值只要有一个为ture，整个表达式就是true。先对expr1表达式求值，若为ture，则不对expr2求值。  

*expr1 -or expr2*  

同上，但是POSIX不支持  

*expr1 , expr2*  

逗号表达式。expr1和expr2都会求值，但是只返回expr2的值，expr1的值会被丢弃  

正是因为有一个求值的顺序，所以你才有可能见到这样的写法：  

\$ find . -name **"\*.txt"** -o -print  

表示，如果表达式-name "\*.txt"为真，就不再执行另一个表达式-print，即查找所有不是以.txt结尾的文件。  

再有，要查找当前目录下，文件名中包括字母'e'，在'e'之后又有数字的不是目录文件的所有文件，可以这么写：  

\$ find . -name **"\*e\*[0-9]\*"** ! -type d –print  

./e1000  

./e100.dat  

./e100puk.txt  

./3e10.c  

大家可以自己多举几个例子试一下。  

## (六)-prune  

-prune是一个**动作项**，它表示当文件是一个目录文件时，不进入此目录进行搜索。  
要理解-prune动作，首先得理解find命令的搜索规则(也可以说find命令的算法)。  
find命令递归遍历所指定的目录树，针对**每个文件依次执行find命令中的表达式**，表达式首先根据逻辑运算符进行结合，然后依次**从左至右**对表达式求值。以下面代码为例，进行说明  

**find PATHP1 OPT1 TEST1 ACT1 ( TEST2 or TEST3 ) ACT2**  

(1) 根据OPT1设置项进行find命令的整体设置，若没有-depth设置项，依次进行下面的步骤  
(2) 令文件变量File = **PATHP1**  
(3) 对File文件进行**TEST1**测试，若执行结果为false，转(8)  
(4) 对File文件进行**ACT1**动作，若执行结果为false，转(8)  
(5) 对File文件进行**TEST2**测试，若执行结果为true，转(7)  
(6) 对File文件进行**TEST3**测试，若执行结果为false，转(8)  
(7) 对File文件进行**ACT2**动作  
(8) 若File文件是一个目录，并且没有被执行过-prune动作，则进入此目录  
(9) 当前目录下是否还有文件，若有依次取一个文件，令File指向此文件，转(3)；  
(10) 判断当前目录是否是**PATHP1**，若是则程序退出；若不是，则返回上一层目录，转(9)  
理解了上面的流程，那么不难理解下面的代码为什么只输出一个'.'  

\$ find . –prune  

.  

再有，当前目录下大于4090字节的文件有两个，而大于4096字节的文件只有一个，如下：  

\$ find . -size +4090c -print  

.  

./a\_book\_of\_c.chm  
\$ find . -size +4096c –print  

./a\_book\_of\_c.chm  

那么，将上面两个-print都替换为-prune，这两条命令分别输出什么？  

\$ find . -size +4090c –prune  

.  
\$ find . -size +4096c –prune  

./a\_book\_of\_c.chm  

这就是答案，如果你答对了，恭喜你，你已经掌握了find命令！  

-prune经常和-path或-wholename一起使用，以避开某个目录，常见的形式是：  

**\$ find PATH (-path <don't want this path #1> -o -path <don't want this path #2>) -prune -o -path <global expression for what I do want>**  

注意:**如果同时使用-depth设置项，那么-prune将被find命令忽略**。man手册页中这么说："If -depth is given, false; no effect."  
说到这里，又得说说-depth设置项。网上好多资料说-depth设置项的功能是“在查找文件时，首先查找当前目录中的文件，然后再在其子目录中查找”，这明显是错误的，man手册页中如是说："-depth Process each directory's contents before the directory itself."。这有点像树的后序遍历，先遍历当前节点的所有子节点，然后再访问当前节点...  
**考考你：**  
下面的命令输出什么？为什么？  

\$ find . -depth -prune -name **"\*.c"** -print  

## (七)时间戳  

理解了上面几节，你已经掌握了find命令的“道” ^\_^ ，下面这几节只是介绍一些常用、好用的“招式”。这一节介绍时间戳。  
文件有三个时间属性：创建时间、最近修改时间、最近访问时间。  
最近修改时间又包括两种，一是文件的状态(也即权限如rwx等)最近被修改时间，一是文件的数据(也即内容)最近被修改时间。touch命令改变的即是文件数据最近被修改时间。  
最近访问时间，指的是最近一次文件数据(内容)被访问的时间。因此，使用ls命令输出文件的相关信息并不会修改文件的最近访问时间。  

find命令提供了针对文件的最近访问时间、文件状态最近被修改时间、文件数据最近被修改时间进行匹配的测试项，分别是-amin, -cmin, -mmin和-atime, -ctime, -mtime两组，第一组基于分钟，第二组基于天。  
以-amin为例，假设当前时间tnow="2007-11-12 14:42:10"、t1="2007-11-12 14:39:10"、t2="2007-11-12 14:40:10"，那么要查找最近访问时间属于**[t1,t2]** 时间段的文件，可以这么写：  

\$ find . -amin 3  

若测试项参数是数字，则基本上都可以在数字参数前加"+"或者"-"号，表示“大于”或“小于”的意思，因此，要查找最近访问时间属于**[t1,tnow]** 时间段的文件，可以这么写：  

\$ find . -amin -3  

"-amin <u>n</u>"和"-atime <u>n</u>"的处理方法都是：根据当前时间和文件的相应时间属性求n值，然后比较n值和参数<u>n</u>，看是否符合要求。但是这个求n值的过程却有很大不同，他们的不同也代表了两组(基于分钟和基于天)的不同：  
<strong>"-amin</strong> <strong><u>n</u>"</strong>  

1、求Δt，用当前时间减去文件对应属性的时间值即得到Δt，Δt = tnow - tfile;  
2、求浮点数f，用Δt除以1分钟，f = Δt / 1min;  
3、将f的小数部分入到整数部分，得到n。即，不管f是6.0102还是6.8901，n都等于7  

<strong>"-atime</strong> <strong><u>n</u>"</strong>  

1、求Δt，用当前时间减去文件对应属性的时间值即得到Δt，Δt = tnow - tfile;  
2、求浮点数f，用Δt处以24小时，f = Δt / 24hours;  
3、将f的小数部分都舍掉，得到n。即，不管f是6.0102还是6.8901，n都等于6  

大家可以多做实验，试一下。  

## (八)权限位  

很多人都在用windows，从windows系统拷过来的文件经常被加上了可执行权限，比如我现在想把主目录下所有的后缀名为.txt .pdf .rm并且具有可执行权限位的文件查找出来，该怎么写呢？  

这里就不得不说一说权限位测试项：-perm。-perm支持符号权限位表示法也支持绝对(八进制)权限位表示法，但是最好使用八进制的权限表示法(这只是个建议^\_^ )。  
-perm基本上有下面这几中形式：  

![](images/0036f7110a8d43362c6b0bbf75aea96c060a52b294f9a1d5c43217d8f17f47b7.png)  

-perm *mode*       File's  permission  bits  are  exactly *mode*.  
-perm -*mode*     All  of the permission bits *mode* are set for the file.  
-perm /*mode*     Any of the permission bits *mode* are set for the file.  
-perm +*mode* (此形式已经不推荐使用，功能与/*mode*相同)  

好好理解上面蓝色部分，理解了，-perm测试项也就掌握了。  

**考考你**：  

看看下面这句话是什么意思？  

find . -perm -444 -perm /222 ! -perm /111  

现在再来解决本节最开始提出的问题：查找主目录下所有的后缀名为.txt .pdf .rm并且具有可执行权限位的文件。  

![](images/0036f7110a8d43362c6b0bbf75aea96c060a52b294f9a1d5c43217d8f17f47b7.png)  

\$ find \~ /( -name **"\*.txt"** -o -name **"\*.pdf"** -o -name **"\*.rm"** /)  /  
   -not /( -type d -o -type l /)  /  
   -perm /111 -print  

## (九)文件类型  

有一个问题：我只想查找符号连接文件，可是查找结果中却包括了普通文件、目录文件等等，不相关的东西太多了，怎么把不是符号连接文件的查找结果去掉？  
-type测试项刚好可以满足你的要求，-type c即可，其中c表示文件类型，find中支持如下类型：  

b      block (buffered) special  
              c      character (unbuffered) special  
              d      directory  
              p      named pipe (FIFO)  
              f       regular file  
              l       symbolic link;  
              s      socket  
              D     door (Solaris)  

针对上面的问题，可以这么写：  

![](images/0036f7110a8d43362c6b0bbf75aea96c060a52b294f9a1d5c43217d8f17f47b7.png)  

\$ find . -name **"e100\*"** -type l -print  
./e1000  
./e100puk.txt  

但是，不要这么写：  

\$ find -L . -name **"e100\*"** -type l -print  

加上'-L'选项之后，你将查不到需要的东西，除非符号连接已经失效了。  

## (十)文件大小  

前面一再使用-size测试项，这里简单介绍一下。  
-size测试项根据文件的大小查找文件，文件大小既可以用块(block)来计量，也可以用字节来计量。默认情况下以块计量文件大小，若想使用字节来计量只需要在数字参数后加c即可。find支持的其他计量方式有：  
-size n[cwbkMG]，分别表示  

‘b’    for 512-byte blocks (this is the default if no suffix  is used)  
              ‘c’    for bytes  
              ‘w’    for two-byte words  
              ‘k’    for Kilobytes (units of 1024 bytes)  
              ‘M’    for Megabytes (units of 1048576 bytes)  
              ‘G’    for Gigabytes (units of 1073741824 bytes)  

## (十一)用户、用户组  

根据用户、用户组来查找文件，这个没有太多要说的，记住命令格式即可：  

-uid <u>n</u>  
-user <u>username</u> or <u>uid</u>  
-nouser  
-gid <u>n</u>  
-group <u>gname</u>or <u>gid</u>  
-nogroup  

## (十二)输出格式  

如果你不想查找到你想要的文件事单调的输出文件名，你可以使用-printf动作项输出你想要的格式，下面举几个-printf动作的参数：  

%p    输出文件名，包括路径名  
%f     输出文件名，不包括路径名  
%m    以8进制方式输出文件的权限  
%g    输出文件所属的组  
%h    输出文件所在的目录名  
%u    输出文件的属主名  
...  

例如：  

\$ find . -user xixi -printf **"%m %p //n"**  
644 ./phone1/hello.c   
644 ./0dfe.c  

其余的，看man手册页吧。  

## (十三)执行外部命令  

这又是一个很容易出彩的地方。find真是强大，对查找到的文件竟然可以调用外部命令进行处理。-exec动作项就是来完成这个功能的，格式是：  

**find . EXPR1 -exec command {} /;**  

注意：后一个花括号'}'和'/'之间有一个空格。  
例如，查找当前目录下的所有普通文件，并用ls命令输出：  

find . -type f -exec ls -l {} /;  

有些操作系统中出于安全考虑只允许-exec选项执行诸如l s或ls -l这样的命令。  
也可以使用-exec动作项的安全模式：-ok动作项。它的功能和语法都跟-exec一样，只不过它以更安全的模式运行，当要删除文件时，它会给出提示，让你选择到底删除还是不删。  
例如：  

\$ find logs -name **"\*abc\*"** -ok rm {} /;  

使用-exec动作项处理匹配到的文件时，find命令会将所有匹配到的文件一起传递给exec执行。但有些系统对能够传递给exec的命令长度有限制，这样在find命令运行几分钟之后，就会出现溢出错误。错误信息通常是“参数列太长”或“参数列溢出”。这就是xargs命令的用处所在，特别是与find命令一起使用。  
xargs的使用格式是：  

**find PATH EXPR1 EXPR2 | xargs command**  

利用管道，把find命令匹配到的文件名传递给xargs命令，而xargs命令每次只获取一部分文件而不是全部。这样它可以先处理最先获取的一部分文件，然后是下一批，并如此继续下去。  
在有些系统中，使用-exec动作项会为处理每一个匹配到的文件而发起一个相应的进程，并非将匹配到的文件全部作为参数一次执行；这样在有些情况下就会出现进程过多，系统性能下降的问题，因而效率不高；而使用xargs命令则只有一个进程。另外，在使用xargs命令时，究竟是一次获取所有的参数，还是分批取得参数，以及每一次获取参数的数目都会根据该命令的选项及系统内核中相应的可调参数来确定。  
例如，要在普通文件中查找文件内容中包含"io"的文件，可以这么写：  

\$ find . -type f | xargs grep **"io"**  
Binary file ./a\_book\_of\_c.chm matches  

./2234.c:#include <stdio.h>  

./3e10.c:#include <stdio.h>  

find命令配合exec和xargs可以对所匹配到的文件执行几乎所有的命令。  

## (十四)总结  

理解并运用find，关键是掌握find命令的处理规则(见第五节)：**递归遍历所指定的目录树，针对每个文件依次执行find命令中的表达式，表达式首先根据逻辑运算符进行结合，然后依次从左至右对表达式求值。** 把这个理解了，需要什么功能查一下man就可以了。  
find命令还有好多功能这里没有涉及到，具体的大家看man手册页吧。在任何时候，man都是一个极好的帮助工具。   ^\_^  

## (十五)附  

第五节提出的问题，答案如下:  

![](images/0036f7110a8d43362c6b0bbf75aea96c060a52b294f9a1d5c43217d8f17f47b7.png)  

\$ find . -size +0c -wholename **"\*e\*[0-9]\*"** -o   /  
         !  /( -name **"."** -o -name **"\*phone"** /) -prune  -name **"\*.c"** -user xixi   /  
         -o -name **"\*phone"**  
./e1000./e100.dat  
./phone  
./phone/e680gphone  
./e100puk.txt  
./3e10.c  
./phone1  
./phone1/hello.c  
./phone2  
./0dfe.c  
./e680phone  

这篇文章断断续续写了好久，今天终于基本完工。参考了man手册页以及一些网上的资料。  
要把自己心中所想有条理的写出来感觉真是不易，希望对大家有所帮助。  
欢迎批评指正。  
**Jakee  
2007-11-12**  

## 我的命令—待整理  

\$ find . -name ‘\*.java’ -a -path ‘./src/’  //报错，why？  

\$ find . -name ‘\*.java’ -a -path ‘./src/\*’  //这样就可以了，why？  

\$ find . -name ‘\*.java’ -a -path ‘./src\*’  //这样也可以。  

//-path ‘./src/’不能代表其子目录？-path ‘./src\*’代表src目录和其子目录？ -path ‘./src/\*’ 代表其子目录？待验证  

\$ find . -name ‘\*.java’ -path ‘./src\*’ //-a加不加都可以，因为这里-name -path代表两个参数，也可以理解为两个同时成立的条件。  

\$ find . -path ‘./src/\*’ -n -name ‘\*.java’  / \$ find . -path ‘./src/\*’ -a -n -name ‘\*.java’  

\$ find . -path ‘./src/\*’ -n –name “\*.java”  

\$ find . -path ‘./src/\*’ -n -name “\*\.java”  

\$ find . -name ‘\*.java’ -a -path ‘./src/\*’ | xargs grep -rw ‘PhoneApp’ ---color  

\$ find . -name ‘\*.java’ -a -path ‘./src/\*’ | xargs grep -rw ‘PhoneApp’ ---color -n //标出所在文件的行号  

![](images/771a82a81497c65771dbec5e1d89fb7848d3d5cb7a658e7a431d97f0d686ea3b.jpg)  

1.-path在-name之间不加-a不可以，为什么？为什么不能用-a? 要用-o?  

2.-path在-name之前，-name在-path之前，搜索的结果一样，但是搜索时匹配的先后次序不一样。  

3.可以看出来，./src\*代表src目录和其子目录，而./src/\*表示其子目录不包括src目录本身，  

-prune参数用法  

![](images/c26515bfa6f230e8ecfb7f3dd4bc9b7af0e6a520319e5eba1809669eff668cab.jpg)  

function cgrep(){  

find . -name .repo -prune -o -name .git -prune -o -name out -prune -o -type f \( -name '\*.c' -o -name '\*.cc' -o -name '\*.cpp' -o -name '\*.h' \) -print0 | xargs -0 grep ---color -n "\$@" }//参考：Android/build/envsetup.sh  

# 1.find与grep结合  

grep基础，参考：总结,Linux命令.doc -> grep,搜索文件中匹配符  

## find grep结合  

**find用于文件查找，grep用于文件内容查找，find、grep结合，可实现对指定文件的内容的查找。**  

\$ find -type f |  grep adb -n --color //**grep过滤的是find的结果**，过滤的是**文件名**  

1:./adblog-for-cygwin.sh  

2:./adblog.sh  

\$ find -type f|xargs grep adblogmain -n --color//加xargs参数,grep过滤的是**find的结果所表示的文件中的内容,** 过滤的是**文件的内容**  

./adblog-for-cygwin.sh:4:#2.▒▒▒▒log▒▒▒▒▒▒▒▒▒▒▒▒▒▒adblog main▒▒adblog radio▒▒adblog events▒▒▒▒adblogmain▒▒adblogradio▒▒adblogevents▒▒  

./adblog-for-cygwin.sh:20:function adblogmain(){  

./adblog-for-cygwin.sh:54:  adblogmain &  

./adblog.sh:4:#2.▒▒▒▒log▒▒▒▒▒▒▒▒▒▒▒▒▒▒adblog main▒▒adblog radio▒▒adblog events▒▒▒▒adblogmain▒▒adblogradio▒▒adblogevents▒▒  

./adblog.sh:20:function adblogmain(){  

./adblog.sh:54:  adblogmain &  

\$ find -type f | xargs grep LauncherApplication -n --color  | tee ../useful/LauncherApplication.txt  

# 1.[xargs](http://www.cnblogs.com/wdpp/archive/2012/02/28/2386683.html):从标准输入组装并执行命令  

## 1.xargs有什么作用？  

\$ ls main2015\*  

./main20150428111123.log  

./main20150428111215.log  

…  

\$ find -type f | grep main2015.\*  

\$ find -type f | xargs grep main2015.\*  

**1.加xargs、不加xargs的不同：**  

①**首先，要理解find -type f的输出是什么**？  

find的输出是**字符**，这些字符是**文件名**(包括普通文件和目录文件)，find -type f输出的是普通文件的文件名。  

②find -type f | grep "main2015.\*"，grep是对find的**结果字符本身**进行过滤，如./main20150428111123.log。  

③find -type f | xargs grep "main2015.\*"，grep是把find的**结果字符当做文件名，然后对文件名所代表的文件的内容**进行过滤，如./main20150428111123.log的内容。  

**xargs, a UNIX and Linux command for building and executing command lines from standard input. Examples of cutting by character, byte position, cutting based on delimiter and how to modify the output delimiter.**  

**xargs的作用：从标准输入读取字符，将读取到的字符和xargs后其他字符一起组建成命令，然后执行该命令。**  

**-- 总结：xargs做了三件事：读取字符、组建命令、执行命令。**  

**例find -type f | xargs grep "something.\*"，xargs从管道|读取find -type f的输出字符，如./filename.txt，将读取到的字符和grep "something.\*"一起组建成命令，如grep "something.\*" ./filename.txt，并执行该命令。**  

**但是，如果没有xargs，那么就没有组建命令的步骤，管道|后面的命令将管道前面命令的输出作为输入，直接执行管道后面的命令。**  

**xargs一次读取多少字符呢？ 默认读取一行，可以指定delimiter，一次读取字符个数由分隔符delimiter决定。**  

参考：https://shapeshed.com/unix-xargs/  

--很多书上的中文完全没有将这个意思翻译出来，大多偏重于介绍xargs可以接收很长的输出。看这种资料还是看英文原文好。  

**2.通配符和正则表达式特殊字符的不同：**  

\$ find main2015\* //这里\*是通配符，匹配任意字符，main2015之后可以是任意字符，如main2015、main2015a、main2015b、main2015bb。  

\$ find -type f | grep main2015.\* //这里\*是正则表达式特殊字符，匹配前面的字符出现任意次，如main2015、main2015aa、main2015aaa、main2015b、main2015bb，但是main2015ab不匹配。  

find后的\*?是通配符，grep后的\*?是正则表达式特殊字符。PS:参考 正则表达式.通配符和正则表达式特殊字符的区别。  

**通配符由shell本身解释，正则表达式由grep/sed/awk等命令解释**。(SGK20140924)  

bash shell可以使用正则表达式中的一些元字符实现通配（Globbing）功能。  

bash shell本身不支持正则表达式，使用正则表达式的是shell命令和工具，如grep，sed，awk。  

\*.？在什么时候表示通配符？在什么时候表示正则表达式元字符？  

rm \*.o表示通配符，但是在grep "\*.o"表示正则表达式元字符，而且需要加双引号。  

## [xargs命令简介](http://blog.csdn.net/hudashi/article/details/7066228)  

当命令行过长时,报Too many arguments错误时,可以使用xargs。  

语法：  

xargs [-0prtx] [--interactive] [--null] [-d|--delimiter=delim]  

[-E eof-str] [-e[eof-str]]  [--eof[=eof-str]]  

[-L max-lines] [-l[max-lines]] [--max-lines[=max-lines]]  

[-I replace-str] [-i[replace-str]] [--replace[=replace-str]]  

[-n max-args] [--max-args=max-args]  

[-s max-chars] [--max-chars=max-chars]  

[-P max-procs]  [--max-procs=max-procs] [--show-limits]  

[--verbose] [--exit] [--no-run-if-empty] [--arg-file=file]  

[--version] [--help] [command [initial-arguments]]  

选项：  

-e[EOFString]/ -E EOFString  

将 EOFString 参数用作逻辑 EOF 字符串。如果不指定 -e 或 -E 标志，则采用下划线\_为逻辑 EOF 字符串。xargs 命令读取标准输入直到达到 EOF 或指定的字符串。  

-i[ReplaceString]/ -I ReplaceStrin  

该选项用于设置在Command 参数中用什么字符表示标准输入的当前行。ReplaceStrings 不能在超过 5 个自变量中使用。在每个标准输入行开始的空字符被忽略。每个 Argument能包含一个或多个 ReplaceStrings，但不能大于 255 字节。如果没有指定 ReplaceString 参数，使用字符串 "{}"。注：-I(大写 i)和 -i 标志是互相排斥的；最后指定的标志生效。  

示例1：ls | xargs -t -i mv {} {}.bak  

示例2：ls | xargs -t -I [] echo {}.er  

-l[Number]/ -L Number  

用于指定。从标准输入的哪一个非空行开始读取字符串到数Command 命令。默认值为1.  

-n Number  

用于指定xargs每次最多传递标准输入的多少行内容到Command命令。默认值为1.  

-p  

询问是否运行 Command 参数。它显示构造的命令行，后跟一个 ?...(问号和省略号)提示。输入肯定的、特定于语言环境的响应以运行 Command 参数。任何其它响应都会引起 xargs 命令跳过那个特定的参数调用。每个调用都将询问您。  

[-P max-procs]  [--max-procs=max-procs] [--show-limits]  

这个什么意思呢？难道表示最大的进程数？  

-t  

启用跟踪方式，这样就可以看到实际构造的Command命令及参数  

实例1  

find . -name "\*.java" | xargs grep 'AsyncTask'  

实例2  

find -name ‘.svn’ |xargs rm -rf  

实例3  

ls | xargs -n 20 rm -fr  

ls当然是输出所有的文件名(用空格分割)  

xargs就是将ls的输出，每20个为一组(以空格为分隔符)，作为rm -rf的参数  

也就是说将所有文件名20个为一组，由rm -rf删除，这样就不会超过命令行的长度了  

当然我可以直接使用rm -rf  \*实现这个功能  

## [xargs命令](http://www.cnblogs.com/wdpp/archive/2012/02/28/2386683.html)  

xargs是**给命令传递参数的一个过滤器**，也是**组合多个命令**的一个工具。它把一个数据流分割为一些足够小的块，以方便过滤器和命令进行处理。通常情况下，**xargs从管道或者stdin中读取数据**，但是它也能够从文件的输出中读取数据。xargs的默认命令是echo，这意味着通过管道传递给xargs的输入将会包含换行和空白，不过通过xargs的处理，换行和空白将被空格取代。  

**xargs** 是一个强有力的命令，它**能够捕获一个命令的输出，然后传递给另外一个命令，** 下面是一些如何有效使用xargs 的实用例子。  

1. 当你尝试用rm 删除太多的文件，你可能得到一个错误信息：/bin/rm Argument list too long. 用xargs 去避免这个问题  

find \~ -name ‘\*.log’ -print0 | xargs -0 rm -f  

2. 获得/etc/ 下所有\*.conf 结尾的文件列表，有几种不同的方法能得到相同的结果，下面的例子仅仅是示范怎么使用xargs ，在这个例子中实用 xargs将find 命令的输出传递给ls -l  

\# find /etc -name "\*.conf" | xargs ls –l  

3. 假如你有一个文件包含了很多你希望下载的URL, 你能够使用xargs 下载所有链接  

\# cat url-list.txt | xargs wget –c  

4. 查找所有的jpg 文件，并且压缩它  

\# find / -name \*.jpg -type f -print | xargs tar -cvzf images.tar.gz  

5. 拷贝所有的图片文件到一个外部的硬盘驱动  

\# ls \*.jpg | xargs -n 1 -i cp {} /external-hard-drive/directory  

**EXAMPLES**  
\$ find /tmp -name core -type f -print | xargs /bin/rm -f  
Find files named core in or below the directory /tmp and delete them.  Note that this will work incorrectly if there are any filenames containing newlines or spaces.  
\$ find /tmp -name core -type f -print0 | xargs -0 /bin/rm -f  
Find  files  named core in or below the directory /tmp and delete them, processing filenames in such a way that file or directory names containing spaces or newlines are correctly handled.  
\$ find /tmp -depth -name core -type f -delete  
Find files named core in or below the directory /tmp and delete them, but more efficiently than in the previous example (because we avoid the need to use fork(2) and exec(2) to launch rm and we don't need the extra xargs process).  
\$ cut -d: -f1 < /etc/passwd | sort | xargs echo  
Generates a compact listing of all the users on the system.  
\$ xargs sh -c 'emacs "\$@" < /dev/tty' emacs  
Launches the minimum number of copies of Emacs needed, one after the other, to edit the files listed on xargs' standard input.  This example achieves the same effect as BSD's -o option, but in a more flexible and portable way.  

[http://www.cnblogs.com/wdpp/archive/2012/02/28/2386683.html](http://www.cnblogs.com/wdpp/archive/2012/02/28/2386683.html)  

## [xargs](http://blog.csdn.net/hudashi/article/details/7066228)用法详解  

**简介**  
之所以能用到这个命令，关键是由于很多命令不支持|管道来传递参数，而日常工作中有有这个必要，所以就有了xargs命令，例如：  

这个命令是错误的  
find /sbin -perm +700 |ls -l  

这样才是正确的  
find /sbin -perm +700 |xargs ls -l     
xargs可以读入stdin的资料，并且以空白字元或断行字元作为分辨，将stdin的资料分隔成为arguments。因为是以空白字元作为分隔，所以，如果有一些档名或者是其他意义的名词内含有空白字元的时候，xargs可能就会误判了,如果需要处理特殊字符，需要使用-0参数进行处理。  
**选项解释**  
-0：当sdtin含有特殊字元时候，将其当成一般字符，如/'空格等  
\$ echo "/ /  "|xargs echo  
/ /  
\$ echo "/ /  "|xargs -0 echo  
/ /    
-a file 从文件中读入作为sdtin  

\$ cat 1.txt   
aaa  bbb ccc ddd  
a    b  
\$ xargs -a 1.txt echo  
aaa bbb ccc ddd a b  
-e flag ，注意有的时候可能会是-E，flag必须是一个以空格分隔的标志，当xargs分析到含有flag这个标志的时候就停止。  

\$ xargs -E 'ddd'  -a 1.txt echo  
aaa bbb ccc  

\$ cat 1.txt |xargs -E 'ddd' echo  
aaa bbb ccc  

-n num 后面加次数，表示命令在执行的时候一次用的argument的个数，默认是用所有的。  

\$ cat 1.txt |xargs -n 2 echo  
aaa bbb  
ccc ddd  
a b  
-p 操作具有可交互性，每次执行comand都交互式提示用户选择，当每次执行一个argument的时候询问一次用户  

\$ cat 1.txt |xargs -p echo  
echo aaa bbb ccc ddd a b ?...y  
aaa bbb ccc ddd a b  
\$ cat 1.txt |xargs -p echo  
echo aaa bbb ccc ddd a b ?...n  
-t 表示先打印命令，然后再执行。  

\$ cat 1.txt |xargs -t echo  
echo aaa bbb ccc ddd a b   
aaa bbb ccc ddd a b  
-i 或者是-I，这得看linux支持了，将xargs的每项名称，一般是一行一行赋值给{}，可以用{}代替。  

\$ ls  
1.txt  2.txt  3.txt  log.xml  
\$ ls \*.txt |xargs -t -i mv {} {}.bak  
mv 1.txt 1.txt.bak   
mv 2.txt 2.txt.bak   
mv 3.txt 3.txt.bak   
\$ ls  
1.txt.bak  2.txt.bak  3.txt.bak  log.xml  

注意，-I 必须指定替换字符，-i 是否指定替换字符-可选  
find . | xargs -I {} cp {} \$D\_PATH  
与  
find . | xargs -i cp {} \$D\_PATH  

注意：cshell和tcshell中，需要将{}用单引号、双引号或反斜杠，否则不认识。bash可以不用。  
find /shell -maxdepth 2 -name a -print | xargs -t -i sed -i '1 i\111' ‘{}‘  
-r  no-run-if-empty 如果没有要处理的参数传递给xargsxargs 默认是带 空参数运行一次，如果你希望无参数时，停止 xargs，直接退出，使用 -r 选项即可，其可以防止xargs 后面命令带空参数运行报错。  

\$ echo ""|xargs -t mv  
mv   
mv: missing file operand  
Try \`mv --help' for more information.  
\$ echo ""|xargs -t -r mv         #直接退出  
-s num xargs后面那个命令的最大命令行字符数(含空格)   
\$ cat 1.txt.bak |xargs  -s 9 echo  
aaa  
bbb  
ccc  
ddd  
a b  
\$ cat 1.txt.bak |xargs  -s 4 echo  
xargs: can not fit single argument within argument list size limit      #length(echo)=4  
\$ cat 1.txt.bak |xargs  -s 8 echo  
xargs: argument line too long      #length(echo)=4,length(aaa)=3,length(null)=1,total\_length=8  
-L  从标准输入一次读取num行送给Command命令 ，-l和-L功能一样  

\$ cat 1.txt.bak   
aaa bbb ccc ddd  
a b  
ccc  
dsds  
\$ cat 1.txt.bak |xargs  -L 4 echo  
aaa bbb ccc ddd a b ccc dsds  
\$ cat 1.txt.bak |xargs  -L 1 echo  
aaa bbb ccc ddd  
a b  
ccc  
dsds  
-d delim 分隔符，默认的xargs分隔符是回车，argument的分隔符是空格，这里修改的是xargs的分隔符  

\$ cat 1.txt.bak   
aaa@ bbb ccc@ ddd  
a b  

\$ cat 1.txt.bak |xargs  -d '@' echo  
aaa  bbb ccc  ddd  
a b  

-x exit的意思，如果有任何 Command 行大于 -s Size 标志指定的字节数，停止运行 xargs 命令，-L -I -n 默认打开-x参数，主要是配合-s使用  
-P 修改最大的进程数，默认是1，为0时候为as many as it can。  

**xargs和find**  
在使用find命令的-exec选项处理匹配到的文件时， find命令将所有匹配到的文件一起传递给exec执行。但有些系统对能够传递给exec的命令长度有限制，这样在find命令运行几分钟之后，就会出现 溢出错误。错误信息通常是“参数列太长”或“参数列溢出”。这就是xargs命令的用处所在，特别是与find命令一起使用。find命令把匹配到的文件 传递给xargs命令，而xargs命令每次只获取一部分文件而不是全部，不像-exec选项那样。这样它可以先处理最先获取的一部分文件，然后是下一 批，并如此继续下去。  

在有些系统中，使用-exec选项会 为处理每一个匹配到的文件而发起一个相应的进程，并非将匹配到的文件全部作为参数一次执行；这样在有些情况下就会出现进程过多，系统性能下降的问题，因而 效率不高；而使用xargs命令则只有一个进程。另外，在使用xargs命令时，究竟是一次获取所有的参数，还是分批取得参数，以及每一次获取参数的数目 都会根据该命令的选项及系统内核中相应的可调参数来确定。  

管 道是把一个命令的输出传递给另一个命令作为输入，比如：command1 | command2但是command2仅仅把输出的内容作为输入参数。find . -name "install.log" -print打印出的是install.log这个字符串，如果仅仅使用管道，那么command2能够使用的仅仅是install.log这个字符串， 不能把它当作文件来进行处理。  

当然这个command2除了xargs。xargs就是为了能够对find搜索到的文件进行操作而编写的。它能把管道传来的字符串当作文件交给其后的命令执行。  
举个例子：  
\$find . -name "install.log" -print | cat  
./install.log                                                 #显示从管道传来的内容，仅仅作为字符串来处理  
\$find . -name "install.log" -print | xargs cat  
aaaaaa                                                      #将管道传来的内容作为文件，交给cat执行。也就是说，该命令执行的是如果存在install.log，那么就打印出这个文件的内容。  
来看看xargs命令是如何同find命令一起使用的，并给出一些例子。  

1、在当前目录下查找所有用户具有读、写和执行权限的文件，并收回相应的写权限：  
# find . -perm -7 -print | xargs chmod o-w  
2、查找系统中的每一个普通文件，然后使用xargs命令来测试它们分别属于哪类文件  
# find . -type f -print | xargs file  
./liyao: empty  

3、尝试用rm 删除太多的文件，你可能得到一个错误信息：/bin/rm Argument list too long. 用xargs 去避免这个问题  
\$find \~ -name ‘\*.log’ -print0 | xargs -i -0 rm -f {}  

4、查找所有的jpg 文件，并且压缩它  
# find / -name \*.jpg -type f -print | xargs tar -cvzf images.tar.gz  
5、拷贝所有的图片文件到一个外部的硬盘驱动   
# ls \*.jpg | xargs -n1 -i cp {} /external-hard-drive/directory  

参考至：http://blog.csdn.net/zhangfn2011/article/details/6776925  
                   http://blog.csdn.net/hittata/article/details/8021500  
                   http://www.cnblogs.com/wdpp/archive/2012/02/28/2386683.html  

http://blog.163.com/ly\_89/blog/static/18690229920117208314257/  

http://aix.chinaunix.net/doc/2008/03/01/1108340.shtml  

http://blog.chinaunix.net/uid-15117916-id-4920.html  

本文原创，转载请注明出处、作者  

如有错误，欢迎指正  

邮箱:czmcj@163.com  

[http://czmmiao.iteye.com/blog/1949225](http://czmmiao.iteye.com/blog/1949225)  

# \*1.推荐使用-exec  

\$ find -name \*.md -exec grep visio {} +  

-exec是更现代的写法，比xargs更好用，速度更快，推荐。  

参考Android代码envsetup.sh文件cgrep等函数定义。  