# CodeSnippets

收集的各种通用的 Shell 命令/代码片段。

## 读取输入

```shell
echo -e "Do you want to continue [Y/N]?"
read -n1 -p "> " answer
case $answer in
Y | y)
      echo -e "\nfine ,continue";;
N | n)
      echo -e "\nok,good bye";;
*)
      echo -e "\nerror choice";;
esac
```

示例：

![image-20200517111533034](CodeSnippets.assets/image-20200517111533034.png)



## 打开指定目录

```shell
# 打开当前用户的桌面文件夹
open /Users/$USER/Desktop
```



## 获取当前 MacOS 版本

```shell
echo "$(/usr/bin/sw_vers -productVersion)"
```

示例：

![image-20200517112357208](CodeSnippets.assets/image-20200517112357208.png)



## 获取前面两个.的数据

```shell
major_minor() {
  echo "${1%%.*}.$(x="${1#*.}"; echo "${x%%.*}")"
}
```

示例：

```shell
# major_minor a.b.c
a.b
```



## 上一条命令是否执行成功

### JudgeSuccess

```shell
# 判断上一条命令是否执行成功
JudgeSuccess() {
    if [ $? -ne 0 ];then
        echo '\033[1;31m此步骤失败 '$1'\033[0m'
        if [[ "$2" == 'out' ]]; then
          exit 0
        fi
    else
        echo "\033[1;32m此步骤成功\033[0m"
    fi
}
```

示例：

```shell
# JudgeSuccess 我是错误提示 out
```

![image-20200517112956138](CodeSnippets.assets/image-20200517112956138.png)

### if...then...

```shell
if [ $? -ne 0 ];then
    echo -e "\033[1;31m上一个命令执行失败\033[0m"
    exit 0
else
    echo -e "\033[1;32m上一个命令执行成功\033[0m"
fi
```



## 判断是否有系统权限

```shell
# 判断是否有系统权限
have_sudo_access() {
  if [[ -z "${HAVE_SUDO_ACCESS-}" ]]; then
    /usr/bin/sudo -l mkdir &>/dev/null
    HAVE_SUDO_ACCESS="$?"
  fi

  if [[ "$HAVE_SUDO_ACCESS" -ne 0 ]]; then
    echo "\033[1;31m开机密码输入错误，获取权限失败!\033[0m"
  fi

  return "$HAVE_SUDO_ACCESS"
}
```

示例：

```shell
# have_sudo_access $0
```

![image-20200517113828899](CodeSnippets.assets/image-20200517113828899.png)



## 终止程序

```shell
abort() {
  printf "%s\n" "$1"
  exit 1
}
```

示例：

```shell
# abort 我是提示文案
```

![image-20200517114207073](CodeSnippets.assets/image-20200517114207073.png)



## 管理员权限执行

```shell
# 管理员运行
execute_sudo() {
  # local -a args=("$@")
  # if [[ -n "${SUDO_ASKPASS-}" ]]; then
  #   args=("-A" "${args[@]}")
  # fi
  if have_sudo_access; then
    execute "/usr/bin/sudo" "$@"
  else
    execute "sudo" "$@"
  fi
}
```



## 添加文件夹权限

```shell
# 添加文件夹权限
AddPermission() {
  execute_sudo "/bin/chmod" "-R" "a+rwx" "$1"
  execute_sudo "$CHOWN" "$USER" "$1"
  execute_sudo "$CHGRP" "$GROUP" "$1"
}
```



## 创建文件夹

```shell
# 创建文件夹
CreateFolder() {
    echo '-> 创建文件夹' $1
    execute_sudo "/bin/mkdir" "-p" "$1"
    JudgeSuccess
    AddPermission $1
}

# 删除后重建
RmCreate() {
    sudo rm -rf $1
    CreateFolder $1
}
```



## 版本比较

```shell
# version_gt 判断$1是否大于$2
version_gt() {
  [[ "${1%.*}" -gt "${2%.*}" ]] || [[ "${1%.*}" -eq "${2%.*}" && "${1#*.}" -gt "${2#*.}" ]]
}

# version_ge 判断$1是否大于等于$2
version_ge() {
  [[ "${1%.*}" -gt "${2%.*}" ]] || [[ "${1%.*}" -eq "${2%.*}" && "${1#*.}" -ge "${2#*.}" ]]
}

# version_lt 判断$1是否小于$2
version_lt() {
  [[ "${1%.*}" -lt "${2%.*}" ]] || [[ "${1%.*}" -eq "${2%.*}" && "${1#*.}" -lt "${2#*.}" ]]
}
```

示例：

```shell
if version_gt "$macos_version" "10.14"; then
    echo "$macos_version"
else
    echo '\033[1;31m检测到你不是最新系统，会有一些报错，请稍等Ruby下载安装;\033[0m
    '
fi
```

