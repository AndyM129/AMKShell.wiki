# Templates

## 程序&版权说明

```sh
echo -e "
              \033[1;32m开始执行 ${0##*/} 程序\033[0m
                  \033[1;36m[andy_m129@163.com]\033[0m
           [$(date "+%Y-%m-%d %H:%M:%S")][MacOS $(/usr/bin/sw_vers -productVersion)]
              \033[1;36m https://github.com/andyM129 \033[0m
"
```
示例：
```shell
 ./example.sh 
```
![image-20200517111110475](Templates.assets/image-20200517111110475.png)



## 程序模板

```shell
#!/bin/bash
#
# File: <ScriptName>.sh
# auther: andy_m129@163.com
# date: 2020-01-01
#
# Desc: <Script Desc>
# DEBUG: sh -x <ScriptName>.sh
# Usage: sh <ScriptName>.sh
#

##################################################################### 环境变量 #####################################################################
readonly AUTHER_NAME="Andy Meng" # 作者
readonly AUTHER_EMAIL="andy_m129@163.com" # 作者邮箱
readonly MACOS_VER="$(/usr/bin/sw_vers -productVersion)" # 当前 MacOS 版本
readonly DATE=$(date "+%Y-%m-%d %H:%M:%S") # 当前时间
readonly DIRPATH=$(dirname $0); # 文件路径
readonly BASENAME=$(basename $0); # 文件名
readonly BASENAME_WITHOUT_SUFFIX=${BASENAME%.*} # 文件名（不含后缀）
readonly BASENAME_SUFFIX=${BASENAME##*.} # 文件后缀

##################################################################### 文件说明 #####################################################################
readonly HEAD_DESC="
==============================================================================================================
\033[1;32m开始执行 $BASENAME 程序\033[0m
\033[1;36m[$AUTHER_NAME]\033[0m
\033[1;36m[$AUTHER_EMAIL]\033[0m
\033[0;37m[$(date "+%Y-%m-%d %H:%M:%S")][MacOS $(/usr/bin/sw_vers -productVersion)]\033[0m
\033[1;36mhttps://github.com/AndyM129\033[0m
==============================================================================================================
"

readonly USAGE="
说明：
    * \033[1;32m==> 绿色字体输出\033[0m 为执行输出
    * \033[1;36m==> 蓝色字体输出\033[0m 为说明性输出
    * \033[1;33m==> 黄色字体输出\033[0m 为提示输出，如危险操作、等待输入等
    * \033[1;31m==> 红色字体输出\033[0m 为异常输出，如执行失败等
    * 其他则为执行命令过程中的输出
==============================================================================================================
"

##################################################################### 函数定义 #####################################################################

# https://www.cnblogs.com/SoaringLee/p/10532427.html
function echoc() {
  local text=$1
  text=${text// /□}

  # 计算最大列数
  if [ ! $width ]; then
    width=0
    for line in $text
    do
      len=${#line}
      if [ $len > $width ]; then
        width=$len
      fi
    done
  fi
  # echo "最大宽度：$width"

  # 逐行补全空格以居中打印
  for line in $text
  do
    line=${line//□/ }
    len=${#line}
    let spacenum=(${width}-${len})/2

    if [ $spacenum == 0 ]; then
        spaces=''
      else
        spaces=$(seq -s ' ' $spacenum | sed 's/[0-9]//g')
    fi

    # line="$len\t$spacenum\t|$spaces$line"
    line="$spaces$line"
    echo -e "$line"
  done
}

##################################################################### 执行程序 #####################################################################

# 文件说明
echoc "$HEAD_DESC"
echo -e "$USAGE"

echo -e "Coding ...\n"

# 完成
echo -e -n "\033[0;32m==> $BASENAME 程序执行完毕! \033[0m\n"
```

示例：

![image-20200517153638063](Templates.assets/image-20200517153638063.png)

其他参考：

![IMG_2993](Templates.assets/IMG_2993.PNG)

