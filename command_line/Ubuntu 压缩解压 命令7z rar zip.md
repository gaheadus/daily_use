# Ubuntu压缩解压命令总结  

**问：** Ubuntu命令如何压缩/解压.7z文件？rar文件呢？zip文件呢？  
<details>  
<summary>已深度思考(用时0秒)</summary>  
我们被问到Ubuntu命令如何压缩/解压.7z、.rar、.zip文件。需要分别给出命令。注意：对于.rar，可能需要安装rar/unrar；对于.zip，通常自带zip/unzip。要提供安装方法、压缩和解压的命令示例。同时注意区分压缩和解压。另外，用户可能希望知道常见用法  
</details>  
以下是 Ubuntu 下处理 .7z、.rar、.zip 文件的常用命令总结。  



## 1️⃣ .7z 文件  

### 安装  
```bash  
sudo apt install p7zip-full   # 提供 7z 命令（压缩+解压）  
```  

### 压缩  
```bash  
7z a 输出文件名.7z 要压缩的文件或文件夹  
```  

示例：  
```bash  
7z a myarchive.7z file1.txt dir/  
```  

### 解压  
```bash  
7z x 文件名.7z                 # 保留目录结构  
7z e 文件名.7z                 # 所有文件解压到当前目录（不保留目录）  
```  

常用参数：  
- -o路径：指定解压目标目录（如 7z x archive.7z -o/home/user/output）  
- -y：自动确认覆盖  



## 2️⃣ .rar 文件  

### 安装  
```bash  
sudo apt install unrar         # 只解压  
sudo apt install rar           # 压缩+解压（可选）  
```  

### 压缩（需安装 rar）  
```bash  
rar a 输出文件名.rar 要压缩的文件或文件夹  
```  

示例：  

```bash  
rar a myarchive.rar file1.txt dir/  
```  

### 解压  
```bash  
unrar x 文件名.rar             # 保留目录结构  
unrar e 文件名.rar             # 全部解压到当前目录  
```  

常用参数：    
- -o+：强制覆盖    
- -d 路径：指定目标目录（如 unrar x archive.rar /tmp/）    



## 3️⃣ .zip 文件  
Ubuntu 通常预装 zip 和 unzip，若未安装：  
```bash  
sudo apt install zip unzip  
```  

### 压缩  
```bash  
zip -r 输出文件名.zip 要压缩的文件或文件夹  
```  

示例：  

```bash  
zip -r myarchive.zip file1.txt dir/  
```  
- -r：递归压缩子目录（必加，否则忽略文件夹）  

### 解压  
```bash  
unzip 文件名.zip               # 解压到当前目录  
unzip 文件名.zip -d 目标路径    # 解压到指定目录  
```  

常用参数：    
- -o：覆盖已有文件而不提示    
- -l：列出内容（不解压）    


## 📌 快速对比表  

| 格式 | 压缩命令 | 解压命令 |  
| --- | --- | --- |  
| .7z | 7z a out.7z src | 7z x file.7z |  
| .rar | rar a out.rar src | unrar x file.rar |  
| .zip | zip -r out.zip src | unzip file.zip |  

如果需要图形界面，可以直接右键使用归档管理器（File Roller），它支持以上所有格式。  