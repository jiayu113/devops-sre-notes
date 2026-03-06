# 📚 Ansible 自动化运维完整学习笔记

> 从零基础到实战，系统整理 Ansible 全部核心知识点
> 适合人群：运维小白 / 想入门自动化运维的同学

---

## 📋 目录

1. [Ansible 是什么？为什么要用它？](#一ansible-是什么为什么要用它)
2. [Ansible vs Shell脚本 vs 手工配置](#二ansible-vs-shell脚本-vs-手工配置)
3. [Ansible 工作原理（Push 模式）](#三ansible-工作原理push-模式)
4. [Inventory 文件格式（INI vs YAML）](#四inventory-文件格式ini-vs-yaml)
5. [主机分组（Groups）](#五主机分组groups)
6. [主机变量与组变量（host_vars / group_vars）](#六主机变量与组变量)
7. [Playbook 基本结构](#七playbook-基本结构)
8. [常用模块深入](#八常用模块深入)
9. [变量定义和使用](#九变量定义和使用)
10. [条件判断（when）](#十条件判断when)
11. [循环（loop）](#十一循环loop)
12. [Handlers 触发器](#十二handlers-触发器)
13. [实战练习记录](#十三实战练习记录)
14. [速查卡片](#十四速查卡片)

---
---

## 一、Ansible 是什么？为什么要用它？

### 🌰 生活场景类比

想象你是一个**餐厅老板**，只有 1 个服务员时，你跑过去亲口说"端菜"，轻松搞定。

但餐厅火了，有了 **100 个服务员**，你需要他们同时换制服、背新菜单、调整流程……

**一个一个跑过去说？累死你！😱**

**Ansible 就是你的"大堂经理"** ——你只说一次，它自动通知所有人，并把结果汇报给你。

---

### 三大核心特点

#### ① 无需安装 Agent（免客户端）

> 类比：大堂经理不需要给每个服务员装对讲机，直接走过去用 SSH 说就行。

传统工具（Puppet、Chef）需要在每台被管服务器上装"客户端程序"，Ansible **完全不需要**！

```
你的电脑（控制节点，装了 Ansible）
           ↓ SSH
  ┌────────┼────────┐
  ↓        ↓        ↓
服务器A  服务器B  服务器C
（被管节点——什么都不用装！）
```

#### ② 幂等性（Idempotent）

> 类比：你让服务员"把椅子摆好"，椅子已经摆好了，他不会再搬一遍。

**执行一次和执行一百次，结果完全相同。**

```
第1次执行：nginx 未安装 → 安装 nginx ✅
第2次执行：nginx 已安装 → 跳过，不重复安装 ✅
第3次执行：nginx 已安装 → 跳过，不重复安装 ✅
```

#### ③ YAML 语法，人类可读

```yaml
# Ansible 任务示例，非常接近自然语言
- name: 安装 nginx
  apt:
    name: nginx
    state: present   # present = 确保已安装
```

---

### 整体架构

```
┌──────────────────────────────────────────┐
│            控制节点 Control Node           │
│   ┌─────────────┐   ┌─────────────────┐  │
│   │  Inventory  │   │    Playbooks    │  │
│   │  主机清单    │   │    任务剧本      │  │
│   └─────────────┘   └─────────────────┘  │
└──────────────────┬───────────────────────┘
                   │ SSH
         ┌─────────┼─────────┐
         ↓         ↓         ↓
    ┌─────────┐ ┌─────────┐ ┌─────────┐
    │  Web01  │ │  Web02  │ │  DB01   │
    └─────────┘ └─────────┘ └─────────┘
              被管节点 Managed Nodes
```

| 组件 | 作用 | 类比 |
|------|------|------|
| Control Node（控制节点） | 安装 Ansible，发出指令 | 餐厅老板 |
| Managed Nodes（被管节点） | 被管理的服务器 | 服务员们 |
| Inventory（主机清单） | 记录有哪些被管节点及分组 | 花名册 |
| Playbook（剧本） | 描述任务的 YAML 文件 | 工作指令书 |
| Module（模块） | 执行具体操作的功能单元 | 具体技能 |

---

### Ansible 能干什么？

| 使用场景 | 具体举例 |
|---------|---------|
| 🖥️ 批量安装软件 | 100 台机器同时安装 Nginx、MySQL |
| ⚙️ 批量配置系统 | 统一修改时区、hostname、内核参数 |
| 🚀 应用部署 | 自动拉取代码、构建、重启服务 |
| 🔍 系统巡检 | 批量检查磁盘、CPU、内存状态 |
| 🔒 安全加固 | 批量关闭危险端口、更新密码策略 |
| 🔄 定时运维 | 日志清理、备份、证书续签 |

---
---

## 二、Ansible vs Shell脚本 vs 手工配置

### 场景还原

**任务：给 100 台服务器安装 Nginx，修改配置，重启服务。**

```bash
# 手工配置：一台一台 SSH 进去，累死累活 😭
ssh root@192.168.1.1
apt install nginx -y
vim /etc/nginx/nginx.conf
systemctl restart nginx
exit
# 重复 100 遍……

# Shell 脚本：有进步，但问题很多
#!/bin/bash
SERVERS=(192.168.1.1 192.168.1.2 ...)
for server in "${SERVERS[@]}"; do
  ssh root@$server "apt install nginx -y"
  scp nginx.conf root@$server:/etc/nginx/nginx.conf
  ssh root@$server "systemctl restart nginx"
done
# 问题：第50台失败了不知道、nginx已装还是重复执行、没有错误处理...

# Ansible：一条命令，5分钟搞定 ✅
ansible-playbook deploy_nginx.yml
```

### Shell 脚本的四大硬伤

```
❌ 问题1：第50台安装失败，脚本继续跑，你不知道
❌ 问题2：nginx 已装过，还是重复执行 apt install
❌ 问题3：配置没变化，还是重启 nginx（影响线上服务）
❌ 问题4：没有统一的错误处理和执行报告
```

### 全面对比表

| 对比维度 | 手工配置 | Shell 脚本 | **Ansible** |
|---------|---------|-----------|------------|
| 执行速度 | 极慢 ⏱ | 快 | **极快（并发）** ⚡ |
| 学习成本 | 低 | 中 | **低（YAML）** |
| 幂等性 | 无 | 需自己实现 | **原生支持** ✅ |
| 错误处理 | 全靠人 | 需自己写 | **内置，自动报告** |
| 适合规模 | 1~5台 | 5~20台 | **几台到几千台** |
| 可读性 | 无记录 | 一般 | **极好** |
| 可复用性 | 无 | 低 | **高（Role）** |
| 并发执行 | ❌ | 要自己实现 | **✅ 原生支持** |
| 执行记录 | ❌ 靠记忆 | ❌ 要自己写日志 | **✅ 自动输出** |

### 选择建议

```
台数很少（1~3台），临时一次性操作
        → 手工 SSH 就够了

台数不多（5~15台），逻辑简单，不需要复用
        → Shell 脚本可以

台数较多（10台以上），需要反复执行、团队协作
        → Ansible 是最佳选择 ✅
```

### 一句话总结

> **手工配置**：你亲自跑腿，累死累活，还容易出错。
> **Shell 脚本**：你写了个"跑腿机器人"，但不够聪明，出错了不告诉你。
> **Ansible**：你有了"靠谱的大堂经理"，任务完没完成、哪里出问题，清清楚楚汇报给你。

---
---

## 三、Ansible 工作原理（Push 模式）

### Push vs Pull 两种模式

> **方式A（Pull 拉取）**：老板把任务贴公告栏，员工**自己定时去看**，然后自觉执行。（Puppet、Chef）
>
> **方式B（Push 推送）**：老板**主动找到每个员工**，当面下达指令，立刻执行，完成后汇报。（**Ansible**）

| 对比点 | Push（Ansible）| Pull（Puppet）|
|--------|--------------|--------------|
| 执行时机 | **立即执行** | 定时拉取（有延迟）|
| 需要客户端 | **不需要** | 需要安装 Agent |
| 网络要求 | 控制节点能 SSH 到被管节点 | 被管节点能访问配置服务器 |
| 上手难度 | **简单** | 较复杂 |

### Push 模式完整工作流程

```
① 你执行命令：ansible-playbook deploy.yml
            ↓
② 读取 Inventory
   知道要管理哪些机器、分哪些组
            ↓
③ 解析 Playbook
   知道要执行哪些任务、什么顺序
            ↓
④ 编译生成 Python 脚本（模块）
   把 YAML 任务翻译成目标机器能执行的代码
            ↓
⑤ 通过 SSH 加密推送脚本到被管节点
   临时存放在 /tmp/.ansible/tmp_xxxx.py
            ↓
⑥ 被管节点用 Python 执行脚本
   返回 JSON 格式结果给控制节点
            ↓
⑦ 控制节点删除临时文件，汇总输出报告

PLAY RECAP *****************************
web01 : ok=5  changed=2  unreachable=0  failed=0  🎉
```

### 执行结果字段说明

| 字段 | 含义 |
|------|------|
| `ok` | 成功执行的任务数 |
| `changed` | 实际发生了变更的任务数 |
| `unreachable` | 连不上的主机数 |
| `failed` | 执行失败的任务数 |
| `skipped` | 被跳过的任务数（when 条件不满足）|

> 💡 `ok=5 changed=0` = 5个任务成功，但没有任何变化，这就是**幂等性**的体现！

### 被管节点实际发生了什么

```bash
# Ansible 在被管节点做了三件事：
# 1. 接收临时 Python 脚本（存到 /tmp 目录）
# 2. 用 Python 执行这个脚本
python3 /tmp/.ansible/tmp_xxxxx/apt.py

# 3. 返回 JSON 结果
{
  "changed": true,
  "stdout": "...",
  "rc": 0             # 0=成功
}
# 4. 自动删除临时文件，不留痕迹
```

---
---

## 四、Inventory 文件格式（INI vs YAML）

### INI 格式（最常见，简单直接）

```ini
# /etc/ansible/hosts

# ===== 不分组，直接写 IP =====
192.168.1.11
web03.example.com

# ===== 用 [组名] 划分分组 =====
[webservers]
192.168.1.11
192.168.1.12

[dbservers]
192.168.1.20
192.168.1.21

[cacheservers]
192.168.1.30

# ===== 带参数写法（给主机起别名）=====
[webservers]
web01 ansible_host=192.168.1.11 ansible_user=root ansible_port=22
web02 ansible_host=192.168.1.12 ansible_user=deploy ansible_port=2222

# ===== 批量主机名简写 =====
[appservers]
web[01:05]      # 等价于 web01, web02, web03, web04, web05
db-[a:c]        # 等价于 db-a, db-b, db-c

# ===== 组变量 =====
[webservers:vars]
http_port=80
nginx_version=1.24
ansible_user=root

# ===== 组的嵌套（父子关系）=====
[production:children]
webservers
dbservers
cacheservers

[production:vars]
env=production
domain=www.mysite.com

# ===== 所有主机的变量 =====
[all:vars]
timezone=Asia/Shanghai
```

### YAML 格式（推荐，层次清晰）

```yaml
# inventory.yml
all:
  vars:                          # 所有主机公用变量
    ansible_user: root
    timezone: Asia/Shanghai

  children:

    webservers:
      hosts:
        web01:
          ansible_host: 192.168.1.11
          ansible_user: root
        web02:
          ansible_host: 192.168.1.12
          ansible_user: deploy
          ansible_port: 2222
      vars:
        http_port: 80
        nginx_version: "1.24"

    dbservers:
      hosts:
        db01:
          ansible_host: 192.168.1.20
        db02:
          ansible_host: 192.168.1.21
      vars:
        mysql_port: 3306

    cacheservers:
      hosts:
        redis01:
          ansible_host: 192.168.1.30

    # 父组：包含多个子组
    production:
      children:
        webservers:
        dbservers:
        cacheservers:
      vars:
        env: production
        domain: www.mysite.com
```

### 常用主机参数速查

| 参数 | 含义 |
|------|------|
| `ansible_host` | 实际 IP 地址 |
| `ansible_port` | SSH 端口（默认22） |
| `ansible_user` | SSH 登录用户名 |
| `ansible_password` | SSH 密码（不推荐明文）|
| `ansible_ssh_private_key_file` | 私钥文件路径 |
| `ansible_become` | 是否提权 |
| `ansible_python_interpreter` | Python 路径 |

### INI vs YAML 对比

| 对比维度 | INI 格式 | YAML 格式 |
|---------|---------|----------|
| 上手难度 | ⭐ 极简单 | ⭐⭐ 需注意缩进 |
| 可读性 | 一般 | **强，层次分明** |
| 适合规模 | 小型 | **中大型** |
| 团队协作 | 一般 | **更好** |

### 常用验证命令

```bash
# 树状图查看所有分组（最直观）
ansible-inventory -i inventory.yml --graph

# 列出某组的主机
ansible webservers -i inventory.yml --list-hosts

# 以 JSON 格式输出完整信息
ansible-inventory -i inventory.yml --list

# 查看某台主机的所有变量
ansible web01 -m debug -a "var=hostvars[inventory_hostname]"
```

---
---

## 五、主机分组（Groups）

### 为什么要分组？

```bash
# 不分组：危险！把不需要的机器也操作了
ansible all -m shell -a "systemctl restart mysql"
# 💀 web 服务器根本没装 mysql，报错！

# 分组后：精准安全
ansible dbservers -m shell -a "systemctl restart mysql"
# ✅ 只重启数据库服务器
```

### 分组的三个层次

```
第一层：单个主机
        web01  web02  db01  db02  redis01

第二层：基础分组（按功能）
        [webservers]    [dbservers]    [cacheservers]

第三层：父子分组（按环境）
              [production]
             /     |      \
     webservers  dbservers  cacheservers
```

### 完整分组示例（YAML）

```yaml
# inventory/production.yml
all:
  children:
    # 按功能分组
    webservers:
      hosts:
        web01:
          ansible_host: 192.168.1.11
        web02:
          ansible_host: 192.168.1.12

    dbservers:
      hosts:
        db01:
          ansible_host: 192.168.1.20

    cacheservers:
      hosts:
        redis01:
          ansible_host: 192.168.1.30

    # 按环境分组（父组）
    production:
      children:
        webservers:
        dbservers:
        cacheservers:
      vars:
        env: production

    staging:
      children:
        webservers:
        dbservers:
      vars:
        env: staging
```

### 分组后精准执行

```bash
ansible webservers -m ping          # 只对 web 服务器
ansible dbservers -m ping           # 只对数据库服务器
ansible production -m shell -a "df -h"  # 只对生产环境
ansible all -m ping                 # 对所有机器
```

### 高级用法：组的逻辑运算

```bash
# 交集：既在 webservers 组 又在 production 组
ansible 'webservers:&production' -m ping

# 并集：webservers 组 + dbservers 组（合并）
ansible 'webservers:dbservers' -m ping

# 差集：在 webservers 组 但不在 production 组
ansible 'webservers:!production' -m ping

# 组合使用：生产环境web服务器，排除 web01
ansible 'production:&webservers:!web01' -m ping
```

### 推荐分组策略

```
按功能分组（必须有）：
├── webservers    Web 服务器
├── dbservers     数据库服务器
├── cacheservers  缓存服务器
└── cicd          运维工具服务器

按环境分组（推荐有）：
├── production    生产环境
└── staging       测试环境

按地域分组（按需）：
├── beijing       北京机房
└── shanghai      上海机房
```

---
---

## 六、主机变量与组变量

### 生活类比

```
公司统一规定（all.yml，所有人）：
└── 上班时间 9:00，下班时间 18:00

部门规定（group_vars，组变量）：
├── 研发部：配备 Mac 电脑
├── 销售部：配备公司手机
└── 运维部：配备双显示器

个人专属（host_vars，主机变量）：
├── 张三（运维负责人）：额外配备独立办公室
└── 李四（销售冠军）：额外配备公司车

规则：个人配置 > 部门配置 > 公司统一配置
```

### 推荐目录结构

```
my_project/
├── inventory.ini
├── group_vars/              # 组变量目录（自动加载）
│   ├── all.yml              # 所有主机生效
│   ├── webservers.yml       # 只对 webservers 组生效
│   ├── dbservers.yml        # 只对 dbservers 组生效
│   └── production.yml       # 只对 production 组生效
└── host_vars/               # 主机变量目录（自动加载）
    ├── web01.yml            # 只对 web01 生效
    └── db01.yml             # 只对 db01 生效
```

### 各文件内容示例

```yaml
# group_vars/all.yml（所有机器公用）
ansible_user: root
timezone: Asia/Shanghai
ntp_server: ntp.aliyun.com
base_packages:
  - curl
  - wget
  - vim
  - git
```

```yaml
# group_vars/webservers.yml
http_port: 80
web_root: /var/www/html
nginx_worker_processes: auto
nginx_worker_connections: 1024
enable_gzip: true
```

```yaml
# group_vars/dbservers.yml
mysql_port: 3306
mysql_max_connections: 500
mysql_innodb_buffer_pool_size: "2G"
backup_enabled: true
```

```yaml
# group_vars/production.yml
env: production
log_level: warning
debug_mode: false
domain: www.mysite.com
monitor_enabled: true
```

```yaml
# host_vars/web01.yml（web01 专属，覆盖组变量）
http_port: 8080              # 覆盖组变量的 80
is_primary: true             # web01 独有属性
nginx_worker_processes: 4    # web01 配置更好，多开几个
keepalived_role: MASTER
```

```yaml
# host_vars/db01.yml
mysql_innodb_buffer_pool_size: "8G"   # 覆盖组变量的 2G
mysql_role: master
mysql_server_id: 1
mysql_binlog_enabled: true
```

### 变量覆盖演示

```yaml
# 问题：web01 的 http_port 最终是多少？

# group_vars/all.yml
http_port: 8000     # 第一层：所有机器默认 8000

# group_vars/webservers.yml
http_port: 80       # 第二层：web服务器覆盖为 80

# host_vars/web01.yml
http_port: 8080     # 第三层：web01 自己覆盖为 8080
```

```
最终结果：
web01 → http_port = 8080   ✅（host_vars 优先）
web02 → http_port = 80     ✅（group_vars/webservers）
db01  → http_port = 8000   ✅（group_vars/all）
```

### 变量优先级完整图谱（从低到高）

```
① group_vars/all.yml          所有主机公用（最低）
② group_vars/父组.yml          父组变量
③ group_vars/子组.yml          子组变量
④ host_vars/主机名.yml         主机专属
⑤ Playbook 的 vars:           Playbook 内定义
⑥ vars_files 引入的文件       变量文件
⑦ register 保存的结果         任务结果
⑧ set_fact 动态设置           动态变量
⑨ -e 命令行参数               最高！覆盖一切

口诀：越具体优先级越高，命令行最高！
```

---
---

## 七、Playbook 基本结构

### 生活类比

> Playbook 就是一本**电影剧本**：
> - `hosts` → 这场戏谁来演（哪些服务器）
> - `tasks` → 这场戏演什么（执行哪些任务）
> - `name`  → 每个动作叫什么名字（任务描述）
> - `module`→ 用什么道具来完成（使用哪个模块）

### 完整结构说明

```yaml
---                              # YAML 文件开始标志（建议写）
- name: Play 的描述名称           # Play 名称（强烈建议写！）
  hosts: webservers              # 在哪些主机/组上执行
  become: yes                    # 是否提权（sudo）
  become_user: root              # 提权到哪个用户
  gather_facts: yes              # 是否收集主机信息（默认yes）

  vars:                          # 变量定义（Play 内有效）
    http_port: 80
    web_root: /var/www/html
    base_packages:
      - nginx
      - git

  vars_files:                    # 引入外部变量文件
    - vars/app.yml
    - vars/database.yml

  tasks:                         # 任务列表
    - name: 任务描述（必写！）     # 任务名称
      apt:                       # 使用的模块
        name: nginx              # 模块参数
        state: present

      # 以下都是可选的附加选项：
      when: 条件表达式            # 满足条件才执行
      loop: [a, b, c]           # 循环列表
      register: result           # 保存执行结果到变量
      ignore_errors: yes         # 出错也继续往下执行
      notify: Handler名称        # 触发 handler
      tags: [install, nginx]    # 打标签
      become: yes                # 单任务提权
      timeout: 30                # 超时时间（秒）

  handlers:                      # 触发器（被 notify 调用）
    - name: Handler名称
      systemd:
        name: nginx
        state: restarted
```

### hosts 的多种写法

```yaml
hosts: webservers              # 指定单个组
hosts: web01                   # 指定单台主机
hosts: all                     # 所有主机
hosts: webservers,dbservers    # 多个组
hosts: all:!dbservers          # 排除某个组
hosts: webservers:&production  # 交集
hosts: web*                    # 通配符
```

### gather_facts 的用途

```yaml
# gather_facts: yes 后可以使用这些内置变量：
ansible_hostname           # 主机名
ansible_default_ipv4.address  # IP 地址
ansible_distribution       # 操作系统（Ubuntu/CentOS）
ansible_distribution_version  # 系统版本（20.04）
ansible_os_family          # 系统家族（Debian/RedHat）
ansible_processor_vcpus    # CPU 核心数
ansible_memtotal_mb        # 内存大小（MB）
ansible_kernel             # 内核版本
ansible_date_time.date     # 当前日期
```

### 一个 Playbook 可以包含多个 Play

```yaml
---
- name: 第一幕：配置所有服务器基础环境
  hosts: all
  become: yes
  tasks: ...

- name: 第二幕：部署 Web 服务
  hosts: webservers
  become: yes
  tasks: ...

- name: 第三幕：部署数据库
  hosts: dbservers
  become: yes
  tasks: ...
```

### 执行命令大全

```bash
# 语法检查（不执行）
ansible-playbook site.yml --syntax-check

# 演习模式（不真正执行，预览会做什么）
ansible-playbook site.yml --check

# 正式执行
ansible-playbook -i inventory/production.yml site.yml

# 只执行带某个 tag 的任务
ansible-playbook site.yml --tags "install"

# 跳过某个 tag
ansible-playbook site.yml --skip-tags "deploy"

# 列出所有 tags
ansible-playbook site.yml --list-tags

# 从某个任务开始执行（跳过前面的）
ansible-playbook site.yml --start-at-task="安装 nginx"

# 只对某台主机执行
ansible-playbook site.yml --limit web01

# 查看详细输出（v越多越详细）
ansible-playbook site.yml -v
ansible-playbook site.yml -vvv

# 传入变量（优先级最高）
ansible-playbook site.yml -e "app_version=1.3.0 env=production"
```

---
---

## 八、常用模块深入

### 模块选择口诀

```
yum/apt    → "买工具"    需要什么装什么
systemd    → "开关灯"    服务该开就开，该关就关
copy       → "快递员"    原封不动把文件送过去
template   → "打印机"    按模板批量打印定制版文件
lineinfile → "手术刀"    精准修改文件的某一行
```

---

### 1️⃣ yum / apt——软件包管理

```yaml
# Ubuntu 安装单个软件
- name: 安装 nginx
  apt:
    name: nginx
    state: present      # present=安装 absent=卸载 latest=最新版
    update_cache: yes   # 相当于先 apt update

# 安装指定版本
- name: 安装指定版本
  apt:
    name: nginx=1.20.1
    state: present

# 批量安装
- name: 安装多个软件包
  apt:
    name:
      - nginx
      - git
      - curl
      - vim
    state: present

# CentOS 安装
- name: 安装 nginx（CentOS）
  yum:
    name: nginx
    state: present

# 卸载软件
- name: 卸载 apache
  apt:
    name: apache2
    state: absent

# 升级所有软件包
- name: 全量更新
  apt:
    upgrade: dist

# 自动适配系统（推荐！不用写 when）
- name: 智能安装（自动判断 apt 还是 yum）
  package:
    name: nginx
    state: present

# 兼容两种系统的写法
- name: 安装（Ubuntu）
  apt:
    name: nginx
    state: present
  when: ansible_os_family == "Debian"

- name: 安装（CentOS）
  yum:
    name: nginx
    state: present
  when: ansible_os_family == "RedHat"
```

---

### 2️⃣ systemd——服务管理

```yaml
# 启动 + 开机自启（最常用组合）
- name: 启动 nginx 并设置开机自启
  systemd:
    name: nginx
    state: started      # started/stopped/restarted/reloaded
    enabled: yes        # 开机自启

# 平滑重载配置（推荐！不中断现有连接）
- name: 平滑重载 nginx
  systemd:
    name: nginx
    state: reloaded     # 比 restarted 更安全

# 强制重启（配置变化大时用）
- name: 重启 nginx
  systemd:
    name: nginx
    state: restarted

# 停止服务
- name: 停止 nginx
  systemd:
    name: nginx
    state: stopped

# 只设置开机自启，不改变当前状态
- name: 设置开机自启
  systemd:
    name: mysql
    enabled: yes

# 修改了 service 文件后必须先 daemon_reload
- name: 重载 systemd 守护进程
  systemd:
    daemon_reload: yes

# 检查服务状态（结合 register）
- name: 检查 nginx 状态
  systemd:
    name: nginx
  register: nginx_status

- name: 输出状态
  debug:
    msg: "nginx 状态：{{ nginx_status.status.ActiveState }}"
    # ActiveState 可能值：active / inactive / failed
```

---

### 3️⃣ copy——复制文件

> copy vs template：内容固定用 copy，内容需要根据主机变化用 template

```yaml
# 上传本地文件到远程
- name: 上传配置文件
  copy:
    src: files/nginx.conf       # 本地路径（相对于 Playbook）
    dest: /etc/nginx/nginx.conf # 远程路径
    owner: root
    group: root
    mode: '0644'
    backup: yes                 # 覆盖前先备份原文件

# 直接写入内容（不需要本地文件）
- name: 写入网站首页
  copy:
    content: |
      <html>
        <body>
          <h1>Hello from {{ inventory_hostname }}!</h1>
        </body>
      </html>
    dest: /var/www/html/index.html
    owner: www-data
    mode: '0644'

# 上传可执行脚本
- name: 上传备份脚本
  copy:
    src: scripts/backup.sh
    dest: /usr/local/bin/backup.sh
    mode: '0755'                # 可执行权限

# 上传整个目录（末尾加 / 表示上传目录内容）
- name: 上传静态资源
  copy:
    src: files/static/
    dest: /var/www/html/static/
    owner: www-data

# 验证文件是否上传成功
- name: 验证文件存在
  stat:
    path: /etc/nginx/nginx.conf
  register: config_file

- name: 输出验证结果
  debug:
    msg: "配置文件{{ '存在✅' if config_file.stat.exists else '不存在❌' }}"
```

---

### 4️⃣ template——模板渲染

Ansible 使用 **Jinja2** 模板引擎，文件后缀一般是 `.j2`

```jinja2
{# templates/nginx.conf.j2 #}
{# 大括号双花：输出变量值 #}
{# 百分号花括号：控制结构 #}
{# 井号花括号：注释 #}

# 自动生成，请勿手动修改！
# 生成时间：{{ ansible_date_time.date }}
# 目标主机：{{ inventory_hostname }}

user www-data;
worker_processes {{ ansible_processor_vcpus }};  {# 根据CPU核数自动设置 #}

events {
    worker_connections {{ nginx_worker_connections | default(1024) }};
}

http {
    {% if enable_gzip | default(true) %}
    gzip on;
    gzip_types text/plain text/css application/json;
    {% endif %}

    server {
        listen {{ http_port | default(80) }};
        server_name {{ server_name | default(inventory_hostname) }};
        root {{ web_root | default('/var/www/html') }};

        {% for location in proxy_locations | default([]) %}
        location {{ location.path }} {
            proxy_pass {{ location.backend }};
        }
        {% endfor %}
    }
}
```

```yaml
# Playbook 中使用 template
- name: 渲染并部署 nginx 配置
  template:
    src: templates/nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    mode: '0644'
    backup: yes
  notify: 重载 nginx
```

### 常用 Jinja2 过滤器

```yaml
{{ app_name | upper }}           # 转大写 → MYAPP
{{ app_name | lower }}           # 转小写 → myapp
{{ version | default('1.0') }}   # 未定义时用默认值
{{ items | length }}             # 列表长度
{{ path | basename }}            # 取文件名 /a/b/c.txt → c.txt
{{ path | dirname }}             # 取目录名 /a/b/c.txt → /a/b
{{ text | replace('a','b') }}    # 字符串替换
{{ list | join(',') }}           # 列表转字符串
{{ num | int }}                  # 转整数
{{ '42' | string }}              # 转字符串
```

---

### 5️⃣ lineinfile——精准修改配置文件

> copy 和 template 是"换整份合同"，lineinfile 是"只改合同里的某一个条款"，其他内容完全不动。

```yaml
# 修改 SSH 端口
- name: 修改 SSH 端口为 2222
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?Port\s'         # 用正则匹配目标行
    line: 'Port 2222'           # 替换成这行内容
    backup: yes
  notify: 重启 sshd

# 禁止 root 密码登录
- name: 禁止 root 密码登录
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PermitRootLogin'
    line: 'PermitRootLogin prohibit-password'

# 确保某行存在（不存在就追加，存在就跳过）
- name: 添加文件描述符配置
  lineinfile:
    path: /etc/security/limits.conf
    line: '* soft nofile 65535'
    state: present

# 确保某行不存在（存在就删除）
- name: 删除测试 hosts 记录
  lineinfile:
    path: /etc/hosts
    regexp: '.*test\.example\.com.*'
    state: absent

# 在指定行后面插入
- name: 在 [defaults] 后插入配置
  lineinfile:
    path: /etc/ansible/ansible.cfg
    insertafter: '^\[defaults\]'
    line: 'host_key_checking = False'

# 修改内网 hosts 域名解析
- name: 添加内网域名解析
  lineinfile:
    path: /etc/hosts
    regexp: '.*db\.internal.*'
    line: '192.168.1.20  db.internal'

# 修改内核参数
- name: 开启 IP 转发
  lineinfile:
    path: /etc/sysctl.conf
    regexp: '^#?net.ipv4.ip_forward'
    line: 'net.ipv4.ip_forward = 1'
  notify: 重载内核参数

handlers:
  - name: 重启 sshd
    systemd:
      name: sshd
      state: restarted
  - name: 重载内核参数
    command: sysctl -p
```

---
---

## 九、变量定义和使用

### 变量的六种定义方式

```yaml
# ① Playbook 内 vars（Play 内有效）
vars:
  app_name: myapp
  app_port: 8080
  app_version: "1.2.3"
  base_packages:         # 列表类型
    - nginx
    - git
  db_config:             # 字典类型
    host: 192.168.1.20
    port: 3306
    name: mydb

# ② vars_files（引入外部变量文件）
vars_files:
  - vars/app.yml
  - vars/database.yml

# ③ group_vars / host_vars（最推荐，自动加载）
# 放在对应目录下，Ansible 自动读取

# ④ 命令行 -e（优先级最高，可临时覆盖）
# ansible-playbook deploy.yml -e "app_version=1.3.0 env=prod"
# ansible-playbook deploy.yml -e "@vars/prod.yml"  # 引入文件

# ⑤ register（保存任务执行结果）
- name: 检查 nginx 是否安装
  command: which nginx
  register: nginx_result
  ignore_errors: yes

- name: 使用 register 结果
  debug:
    msg: "nginx 路径：{{ nginx_result.stdout }}"
  when: nginx_result.rc == 0

# register 常用字段：
# nginx_result.rc       → 返回码（0=成功）
# nginx_result.stdout   → 标准输出
# nginx_result.stderr   → 错误输出
# nginx_result.changed  → 是否发生变化
# nginx_result.stdout_lines → 按行分割的列表

# ⑥ set_fact（动态创建变量，后续任务可用）
- name: 设置动态变量
  set_fact:
    deploy_time: "{{ ansible_date_time.date }}"
    is_high_memory: "{{ ansible_memtotal_mb > 4096 }}"
    short_hostname: "{{ ansible_hostname.split('.')[0] }}"
```

### 变量的使用方式

```yaml
# 基础使用（变量值开头时必须加引号！）
path: "{{ web_root }}/{{ app_name }}"   # ✅ 正确
path: {{ web_root }}/myapp              # ❌ 错误

# 字典取值（两种方式都可以）
msg: "{{ db_config.host }}:{{ db_config.port }}"
msg: "{{ db_config['host'] }}"          # 键名有特殊字符时用这种

# 列表取值
msg: "{{ base_packages[0] }}"           # 第一个元素
msg: "{{ base_packages[-1] }}"          # 最后一个元素

# 嵌套取值
msg: "{{ servers.web.ip }}:{{ servers.web.port }}"

# 在任务名称里使用变量（动态显示）
- name: "安装 {{ item }} 软件包"
  apt:
    name: "{{ item }}"
  loop: [nginx, git]
```

### 常用过滤器速查

```yaml
# 字符串处理
{{ app_name | upper }}           # 转大写
{{ app_name | lower }}           # 转小写
{{ app_name | length }}          # 字符串长度
{{ version | replace('.', '-') }}# 字符串替换

# 默认值（变量未定义或为空时生效）
{{ description | default('暂无') }}
{{ http_port | default(80) }}

# 列表处理
{{ items | max }}                # 最大值
{{ items | min }}                # 最小值
{{ items | sort }}               # 排序
{{ items | length }}             # 列表长度
{{ items | join(', ') }}         # 列表转字符串
{{ items | first }}              # 第一个元素
{{ items | last }}               # 最后一个元素

# 路径处理
{{ path | basename }}            # /a/b/c.txt → c.txt
{{ path | dirname }}             # /a/b/c.txt → /a/b

# 类型转换
{{ '42' | int }}                 # 转整数
{{ 42 | string }}                # 转字符串
{{ 'true' | bool }}              # 转布尔值
```

### 内置魔法变量（Magic Variables）

```yaml
inventory_hostname       # 当前主机在 inventory 中的名称
ansible_host             # 当前主机的 IP 地址
ansible_user             # 当前 SSH 用户
ansible_hostname         # 主机名（hostname 命令的结果）
ansible_distribution     # 操作系统发行版
ansible_os_family        # 系统家族（Debian/RedHat）
ansible_memtotal_mb      # 总内存（MB）
ansible_processor_vcpus  # CPU 核心数
hostvars                 # 所有主机的变量字典
groups                   # 所有组的字典
group_names              # 当前主机所属的组列表
```

---
---

## 十、条件判断（when）

### 核心理解

> `when` 就是"如果……就……"：
> - 条件为 **True** → 执行任务（changed / ok）
> - 条件为 **False** → 跳过任务（skipping ⏭️）

### 基本语法

```yaml
- name: 任务名称
  模块名:
    参数: 值
  when: 条件表达式      # True 执行，False 跳过
```

### 判断操作系统

```yaml
# ansible_os_family 常见值：Debian（Ubuntu）、RedHat（CentOS）
- name: Ubuntu 安装 nginx
  apt:
    name: nginx
    state: present
  when: ansible_os_family == "Debian"

- name: CentOS 安装 nginx
  yum:
    name: nginx
    state: present
  when: ansible_os_family == "RedHat"

# 判断具体发行版
when: ansible_distribution == "Ubuntu"
when: ansible_distribution == "CentOS"

# 判断版本号
when: ansible_distribution_version == "20.04"
when: ansible_distribution_major_version | int >= 20
```

### 判断变量值

```yaml
# 字符串比较
when: env == "production"           # 等于
when: env != "production"           # 不等于
when: app_name in ["myapp", "app2"] # 包含
when: app_name not in ["test"]      # 不包含

# 数字比较
when: ansible_memtotal_mb > 4096    # 内存大于4G
when: ansible_processor_vcpus >= 4  # CPU 4核以上
when: disk_free.stdout | int < 1048576  # 磁盘不足1G

# 布尔值
when: enable_ssl                    # true 就执行
when: not debug_mode                # false 就执行

# 变量是否定义
when: my_var is defined             # 变量已定义
when: my_var is undefined           # 变量未定义
when: my_var | length > 0          # 变量不为空
when: my_var | default('') != ''   # 简洁写法
```

### 结合 register 做判断

```yaml
# 检查文件是否存在
- name: 检查配置文件
  stat:
    path: /etc/nginx/nginx.conf
  register: nginx_conf

- name: 文件不存在才创建
  copy:
    content: "# 默认配置"
    dest: /etc/nginx/nginx.conf
  when: not nginx_conf.stat.exists

# 根据命令返回码判断
- name: 检查端口是否被占用
  shell: ss -tlnp | grep ':80 '
  register: port_check
  ignore_errors: yes

- name: 端口空闲时启动服务
  systemd:
    name: nginx
    state: started
  when: port_check.rc != 0
```

### 多条件组合

```yaml
# AND（同时满足）—— 列表写法，推荐！
when:
  - env == "production"
  - ansible_os_family == "Debian"
  - ansible_memtotal_mb > 2048

# OR（满足其一）
when: ansible_distribution in ["Ubuntu", "Debian"]

# 行内 and / or
when: env == "production" and ansible_os_family == "Debian"

# AND + OR 复合
when: >
  (env == "production" and "webservers" in group_names)
  or
  (env == "staging" and is_primary | default(false))
```

### 判断主机组

```yaml
# 判断当前主机属于哪个组
when: '"webservers" in group_names'
when: '"dbservers" in group_names'

# 判断是否是第一台主机
when: inventory_hostname == groups['webservers'][0]

# 主机组 + 其他条件组合
when:
  - '"dbservers" in group_names'
  - is_primary | default(false)   # 且是主节点
```

### 循环 + 条件

```yaml
- name: 按需安装软件
  apt:
    name: "{{ item.name }}"
    state: present
  loop:
    - { name: nginx,   install: true }
    - { name: apache2, install: false }
    - { name: git,     install: true }
  when: item.install      # 每次循环都判断，false 就跳过
```

---
---

## 十一、循环（loop）

### 核心理解

> loop 就像工厂**流水线**——同一道工序，把不同原料一个个送进去处理，不用为每个原料单独建一条生产线！

### 基本语法

```yaml
- name: 任务名称
  模块名:
    参数: "{{ item }}"    # item 是固定写法，代表当前循环的值
  loop:
    - 值1
    - 值2
    - 值3
```

### 简单列表循环

```yaml
# 批量安装软件
- name: 安装基础工具
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - git
    - curl
    - vim
    - wget

# 批量创建目录
- name: 创建项目目录
  file:
    path: "{{ item }}"
    state: directory
    mode: '0755'
  loop:
    - /var/www/html
    - /var/log/myapp
    - /data/backup
    - /etc/myapp

# 批量删除文件
- name: 清理临时文件
  file:
    path: "{{ item }}"
    state: absent
  loop:
    - /tmp/install.log
    - /tmp/setup.sh
```

### 字典列表循环（最常用！）

```yaml
# 批量创建用户
- name: 创建系统用户
  user:
    name: "{{ item.name }}"
    shell: "{{ item.shell }}"
    groups: "{{ item.groups }}"
    comment: "{{ item.comment }}"
  loop:
    - name: alice
      shell: /bin/bash
      groups: sudo
      comment: "开发工程师"
    - name: bob
      shell: /bin/bash
      groups: www-data
      comment: "运维工程师"
    - name: deploy
      shell: /bin/sh
      groups: docker
      comment: "部署账号"

# 批量上传配置文件
- name: 批量部署配置文件
  copy:
    src: "files/{{ item.src }}"
    dest: "{{ item.dest }}"
    owner: "{{ item.owner | default('root') }}"
    mode: "{{ item.mode | default('0644') }}"
  loop:
    - { src: nginx.conf,  dest: /etc/nginx/nginx.conf, owner: root }
    - { src: mysql.cnf,   dest: /etc/mysql/my.cnf,     owner: mysql }
    - { src: redis.conf,  dest: /etc/redis/redis.conf,  mode: '0640' }

# 批量管理服务
- name: 启动所有服务
  systemd:
    name: "{{ item.name }}"
    state: "{{ item.state }}"
    enabled: "{{ item.enabled }}"
  loop:
    - { name: nginx,     state: started, enabled: yes }
    - { name: mysql,     state: started, enabled: yes }
    - { name: redis,     state: started, enabled: yes }
    - { name: firewalld, state: stopped, enabled: no }

# 批量添加 hosts 记录
- name: 添加内网域名解析
  lineinfile:
    path: /etc/hosts
    line: "{{ item.ip }}  {{ item.hostname }}"
    regexp: ".*{{ item.hostname }}.*"
  loop:
    - { ip: 192.168.1.11, hostname: web01.internal }
    - { ip: 192.168.1.12, hostname: web02.internal }
    - { ip: 192.168.1.20, hostname: db01.internal }
```

### 循环 + register 保存结果

```yaml
# 检查多个端口
- name: 检查关键端口
  shell: "ss -tlnp | grep ':{{ item }} '"
  loop:
    - 80
    - 443
    - 3306
    - 6379
  register: port_results
  ignore_errors: yes

# 遍历结果输出
- name: 输出端口状态
  debug:
    msg: "端口 {{ item.item }}：\
          {{ '开放 ✅' if item.rc == 0 else '未开放 ❌' }}"
  loop: "{{ port_results.results }}"   # 遍历 register 的结果列表
```

### 数字范围循环

```yaml
# 创建编号目录（1到5）
- name: 创建编号目录
  file:
    path: "/data/worker_{{ item }}"
    state: directory
  loop: "{{ range(1, 6) | list }}"
  # 生成：/data/worker_1 到 /data/worker_5
```

### loop_control——控制循环行为

```yaml
# 自定义循环变量名（默认是 item）
- name: 安装软件（改变量名）
  apt:
    name: "{{ pkg }}"
    state: present
  loop: [nginx, git, curl]
  loop_control:
    loop_var: pkg             # item 改名为 pkg

# 添加序号（index_var，从0开始）
- name: 带序号的循环
  debug:
    msg: "第 {{ idx + 1 }} 个：{{ item }}"
  loop: [nginx, git, curl]
  loop_control:
    index_var: idx

# 简化输出标签（字典内容复杂时很有用）
- name: 部署配置文件
  copy:
    src: "files/{{ item.src }}"
    dest: "{{ item.dest }}"
  loop:
    - { src: nginx.conf, dest: /etc/nginx/nginx.conf }
    - { src: mysql.cnf,  dest: /etc/mysql/my.cnf }
  loop_control:
    label: "{{ item.src }}"   # 只显示 src，不显示完整字典
```

### 循环 + 条件组合

```yaml
- name: 按需安装软件
  apt:
    name: "{{ item.name }}"
    state: present
  loop:
    - { name: nginx,   install: true,  os: Debian }
    - { name: apache2, install: false, os: Debian }
    - { name: git,     install: true,  os: Debian }
  when:
    - item.install
    - item.os == ansible_os_family
```

---
---

## 十二、Handlers 触发器

### 生活类比

> **普通任务**：每次都执行，不管有没有必要（浪费！）
>
> **Handler**：像"智能感应灯"——有人进来才亮，没人就不亮，同一时间多人进来灯只亮一次！

### 为什么需要 Handler？

```yaml
# ❌ 没有 Handler：每次都重启，太粗暴
tasks:
  - copy:
      src: nginx.conf
      dest: /etc/nginx/nginx.conf
  - systemd:
      name: nginx
      state: restarted    # 配置没变也重启！影响线上服务！

# ✅ 有了 Handler：只有配置真正变化才重启
tasks:
  - copy:
      src: nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: 重载 nginx    # 变化才触发

handlers:
  - name: 重载 nginx
    systemd:
      name: nginx
      state: reloaded     # 只在配置变化时才执行 ✅
```

### 三大核心规则

```
规则1：notify 的名字 必须和 handler 的 name 完全一致（包括空格）
规则2：只有任务状态是 changed 才触发（ok / skipped 不触发）
规则3：无论触发多少次，handler 只在所有任务结束后执行一次
```

### 基本用法

```yaml
---
- name: 配置 Nginx
  hosts: webservers
  become: yes

  tasks:
    - name: 部署 nginx 主配置
      copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: 重载 nginx          # 触发

    - name: 部署网站配置
      copy:
        src: files/site.conf
        dest: /etc/nginx/conf.d/site.conf
      notify: 重载 nginx          # 再次触发，但最终只执行一次！

    - name: 部署 SSL 配置
      copy:
        src: files/ssl.conf
        dest: /etc/nginx/conf.d/ssl.conf
      notify: 重载 nginx          # 第三次触发，仍然只执行一次！

  handlers:
    - name: 重载 nginx            # 三次触发，只在最后执行一次 ✅
      systemd:
        name: nginx
        state: reloaded
```

### 一个任务触发多个 Handler

```yaml
tasks:
  - name: 修改配置
    copy:
      src: nginx.conf
      dest: /etc/nginx/nginx.conf
    notify:
      - 校验 nginx 配置           # 触发第1个
      - 重载 nginx                # 触发第2个（按定义顺序执行）

handlers:
  - name: 校验 nginx 配置        # 先执行
    command: nginx -t
    register: nginx_test

  - name: 重载 nginx              # 后执行
    systemd:
      name: nginx
      state: reloaded
    when: nginx_test.rc == 0     # 校验通过才重载
```

### Handler 链式触发

```yaml
tasks:
  - name: 修改 nginx 配置
    copy:
      src: nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: 校验 nginx 配置

handlers:
  - name: 校验 nginx 配置
    command: nginx -t
    notify: 重载 nginx           # Handler 触发另一个 Handler

  - name: 重载 nginx
    systemd:
      name: nginx
      state: reloaded
```

### 立即执行 Handler（flush_handlers）

```yaml
# 默认：handler 在所有 tasks 结束后才执行
# 如果后续任务依赖 handler 的结果，就需要 flush_handlers 立即触发

tasks:
  - name: 安装 nginx
    apt:
      name: nginx
    notify: 启动 nginx

  - name: 立即执行所有待执行的 handler
    meta: flush_handlers          # ← 关键！强制立即执行

  - name: 检查 nginx 响应（nginx 必须已启动）
    uri:
      url: http://localhost
      status_code: 200

handlers:
  - name: 启动 nginx
    systemd:
      name: nginx
      state: started
```

### Handler 执行流程图

```
Tasks 执行阶段：
  任务1 → changed → 📌 标记"重载nginx"
  任务2 → ok      → 不标记（没变化）
  任务3 → changed → 📌 标记"重载nginx"（已标记，忽略）
  任务4 → changed → 📌 标记"重启sshd"
  任务5 → skipped → 不标记
              ↓
         所有任务结束
              ↓
Handlers 执行阶段（按定义顺序）：
  重载 nginx  → 执行一次 ✅
  重启 sshd   → 执行一次 ✅
  重启 mysql  → 未被标记，不执行 ⏭️
```

### 综合实战案例

```yaml
---
- name: LAMP 环境配置（综合使用 Handler）
  hosts: webservers
  become: yes

  tasks:
    # Nginx 配置变更
    - name: 部署 nginx 主配置
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify:
        - 校验 nginx 配置
        - 重载 nginx

    # PHP 配置变更
    - name: 部署 PHP-FPM 配置
      template:
        src: templates/php-fpm.conf.j2
        dest: /etc/php/8.1/fpm/php-fpm.conf
      notify: 重启 PHP-FPM

    # SSH 安全加固（多个任务触发同一个 handler）
    - name: 修改 SSH 端口
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?Port\s'
        line: 'Port 2222'
      notify: 重启 sshd

    - name: 禁止密码认证
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?PasswordAuthentication'
        line: 'PasswordAuthentication no'
      notify: 重启 sshd           # 与上面触发同一个，只执行一次

    # 内核参数优化
    - name: 优化内核参数
      lineinfile:
        path: /etc/sysctl.conf
        regexp: "^{{ item.key }}"
        line: "{{ item.key }} = {{ item.value }}"
      loop:
        - { key: net.ipv4.tcp_tw_reuse, value: "1" }
        - { key: net.core.somaxconn,    value: "65535" }
      notify: 重载内核参数

  handlers:
    - name: 校验 nginx 配置
      command: nginx -t
      register: nginx_test

    - name: 重载 nginx
      systemd:
        name: nginx
        state: reloaded
      when: nginx_test.rc == 0

    - name: 重启 PHP-FPM
      systemd:
        name: php8.1-fpm
        state: restarted

    - name: 重启 sshd
      systemd:
        name: sshd
        state: restarted

    - name: 重载内核参数
      command: sysctl -p
```

---
---

## 十三、实战练习记录

### 练习1：获取服务器系统信息

**Inventory 配置**

```yaml
# inventory/production.yml
all:
  children:
    db_servers:
      hosts:
        db-server:
          ansible_host: x.x.x.1
          ansible_user: root
          role: MySQL主库

    app_servers:
      hosts:
        app-server:
          ansible_host: x.x.x.2
          ansible_user: root
          role: 应用服务器

    monitoring:
      hosts:
        monitor-server:
          ansible_host: x.x.x.3
          ansible_user: root
          role: 监控服务器
```

**Playbook**

```yaml
# playbooks/test.yml
---
- name: 获取所有服务器系统信息
  hosts: all
  gather_facts: yes

  tasks:
    - name: "[ {{ inventory_hostname }} ] 系统信息汇总"
      debug:
        msg:
          - "====================================="
          - "主机名  : {{ ansible_hostname }}"
          - "IP地址  : {{ ansible_default_ipv4.address }}"
          - "OS版本  : {{ ansible_distribution }} {{ ansible_distribution_version }}"
          - "内核版本 : {{ ansible_kernel }}"
          - "CPU核心 : {{ ansible_processor_vcpus }} 核"
          - "内存大小 : {{ ansible_memtotal_mb }} MB"
          - "服务角色 : {{ role | default('未定义') }}"
          - "====================================="
```

**实际执行结果**

| 服务器 | 主机名 | IP | 系统 | CPU | 内存 | 角色 |
|--------|--------|-----|------|-----|------|------|
| db-server | web-node-01 | 192.168.1.11 | Ubuntu 20.04 | 4核 | 3726MB | MySQL主库 |
| app-server | web-node-02 | 192.168.1.12 | Ubuntu 20.04 | 4核 | 3726MB | 应用服务器 |
| monitor-server | monitor-node-01 | 192.168.1.13 | Ubuntu 22.04 | 2核 | 1608MB | 监控服务器 |

```
PLAY RECAP *******************************************
app-server   : ok=5  changed=0  unreachable=0  failed=0  ✅
db-server   : ok=5  changed=0  unreachable=0  failed=0  ✅
monitor-server: ok=5  changed=0  unreachable=0  failed=0  ✅
```

---

### 练习2：批量安装工具 + 系统配置

**group_vars/all.yml**

```yaml
timezone: "Asia/Shanghai"
base_packages:
  - vim
  - wget
  - curl
  - htop
  - net-tools
ntp_servers:
  - ntp.aliyun.com
  - ntp1.aliyun.com
```

**install-tools.yml（综合使用变量 + 循环 + register）**

```yaml
---
- name: 批量安装基础工具包
  hosts: all
  become: yes

  tasks:
    - name: 更新 apt 缓存
      apt:
        update_cache: yes
        cache_valid_time: 3600
      when: ansible_os_family == "Debian"

    - name: 批量安装基础工具（来自 group_vars）
      apt:
        name: "{{ base_packages }}"     # 直接使用组变量的列表
        state: present
      when: ansible_os_family == "Debian"

    - name: 验证每个工具是否安装成功
      command: "which {{ item }}"
      loop: "{{ base_packages }}"
      register: check_result
      ignore_errors: yes

    - name: 输出安装验证结果
      debug:
        msg: "{{ item.item }}：{{ '✅ 已安装' if item.rc == 0 else '❌ 未找到' }}"
      loop: "{{ check_result.results }}"
      loop_control:
        label: "{{ item.item }}"

    - name: 安装完成汇总
      debug:
        msg:
          - "=============================="
          - "🎉 {{ inventory_hostname }} 工具安装完成"
          - "已安装：{{ base_packages | join(', ') }}"
          - "=============================="
```

**config-system.yml（时区 + NTP + SELinux）**

```yaml
---
- name: 系统配置
  hosts: all
  become: yes

  tasks:
    # 1. 设置时区
    - name: 设置系统时区为 {{ timezone }}
      timezone:
        name: "{{ timezone }}"
      notify: 输出时区设置结果

    - name: 验证时区设置
      command: timedatectl show --property=Timezone --value
      register: current_timezone

    - name: 显示当前时区
      debug:
        msg: "当前时区：{{ current_timezone.stdout }} \
              {{ '✅' if current_timezone.stdout == timezone else '❌' }}"

    # 2. 配置 NTP 时间同步
    - name: 安装 NTP 服务
      apt:
        name: ntp
        state: present
      when: ansible_os_family == "Debian"

    - name: 配置 NTP 服务器
      lineinfile:
        path: /etc/ntp.conf
        regexp: "^server {{ item }}"
        line: "server {{ item }} iburst"
        create: yes
      loop: "{{ ntp_servers }}"
      notify: 重启 NTP 服务

    - name: 启动 NTP 服务
      systemd:
        name: ntp
        state: started
        enabled: yes
      ignore_errors: yes

    # 3. 禁用 SELinux（如果存在）
    - name: 检查 SELinux 是否存在
      stat:
        path: /etc/selinux/config
      register: selinux_config

    - name: 禁用 SELinux
      lineinfile:
        path: /etc/selinux/config
        regexp: '^SELINUX='
        line: 'SELINUX=disabled'
      when: selinux_config.stat.exists
      notify: 提示 SELinux 已禁用

    - name: SELinux 不存在时提示
      debug:
        msg: "ℹ️ {{ inventory_hostname }} 无 SELinux，跳过"
      when: not selinux_config.stat.exists

  handlers:
    - name: 重启 NTP 服务
      systemd:
        name: ntp
        state: restarted
      ignore_errors: yes

    - name: 提示 SELinux 已禁用
      debug:
        msg: "⚠️ SELinux 已禁用，重启后生效！"

    - name: 输出时区设置结果
      debug:
        msg: "🕐 时区已设置为 {{ timezone }}"
```

**执行命令**

```bash
cd ~/ansible-playbooks

# 安装工具
ansible-playbook -i inventory/production.yml playbooks/install-tools.yml

# 系统配置
ansible-playbook -i inventory/production.yml playbooks/config-system.yml
```

**执行结果**

```
PLAY RECAP *******************************************
app-server   : ok=6  changed=2  unreachable=0  failed=0  ✅
db-server   : ok=6  changed=2  unreachable=0  failed=0  ✅
monitor-server: ok=6  changed=2  unreachable=0  failed=0  ✅
```

---
---

## 十四、速查卡片

### 常用 Ad-hoc 命令

```bash
# 测试连通性
ansible all -m ping

# 执行命令
ansible all -m command -a "uptime"
ansible all -m shell -a "df -h | grep /dev"

# 软件管理
ansible webservers -m apt -a "name=nginx state=present" --become
ansible webservers -m yum -a "name=nginx state=present" --become

# 服务管理
ansible all -m service -a "name=nginx state=restarted" --become
ansible all -m systemd -a "name=nginx state=started enabled=yes" --become

# 文件操作
ansible all -m copy -a "src=test.txt dest=/tmp/test.txt"
ansible all -m file -a "path=/tmp/mydir state=directory mode=0755"

# 查看系统信息
ansible all -m setup -a "filter=ansible_distribution"
ansible all -m setup -a "filter=ansible_memtotal_mb"
```

### ansible-playbook 选项速查

```bash
--syntax-check          # 语法检查
--check                 # 演习模式（dry run）
-v / -vv / -vvv        # 详细程度（v越多越详细）
--tags "install"        # 只执行某个 tag
--skip-tags "deploy"   # 跳过某个 tag
--list-tags            # 列出所有 tags
--list-tasks           # 列出所有任务
--limit web01          # 只对某台主机执行
--start-at-task "xxx"  # 从某个任务开始
-e "key=value"         # 传入变量（优先级最高）
-e "@vars/prod.yml"    # 从文件传入变量
```

### 项目推荐目录结构

```
my_project/
├── ansible.cfg                 # Ansible 配置文件
├── inventory/
│   ├── production.yml          # 生产环境主机
│   └── staging.yml             # 测试环境主机
├── group_vars/
│   ├── all.yml                 # 所有主机公用变量
│   ├── webservers.yml          # Web 服务器变量
│   └── dbservers.yml           # 数据库变量
├── host_vars/
│   ├── web01.yml               # web01 专属变量
│   └── db01.yml                # db01 专属变量
├── roles/
│   ├── common/                 # 基础配置 role
│   ├── nginx/                  # nginx role
│   └── mysql/                  # mysql role
├── playbooks/
│   ├── install-tools.yml       # 安装基础工具
│   ├── config-system.yml       # 系统配置
│   └── deploy-app.yml          # 应用部署
└── site.yml                    # 主入口 Playbook
```

### ansible.cfg 推荐配置

```ini
[defaults]
inventory         = inventory/production.yml
host_key_checking = False
remote_user       = root
timeout           = 30
forks             = 10
log_path          = /var/log/ansible.log

[ssh_connection]
pipelining        = True
ssh_args          = -o ControlMaster=auto -o ControlPersist=60s
```

### when 条件速查

```yaml
# 系统类型
when: ansible_os_family == "Debian"       # Ubuntu/Debian
when: ansible_os_family == "RedHat"       # CentOS/RHEL
when: ansible_distribution == "Ubuntu"
when: ansible_distribution_major_version | int >= 20

# 资源
when: ansible_memtotal_mb > 4096          # 内存 > 4G
when: ansible_processor_vcpus >= 4        # CPU >= 4核

# 变量
when: my_var is defined
when: my_var == "production"
when: my_var in ["a", "b"]
when: enable_ssl                          # true 就执行
when: not debug_mode                      # not 取反

# register 结果
when: result.rc == 0                      # 命令成功
when: result.stat.exists                  # 文件存在
when: '"关键词" in result.stdout'

# 主机组
when: '"webservers" in group_names'
```

### loop 循环速查

```yaml
# 简单列表
loop: [nginx, git, curl]

# 字典列表
loop:
  - { name: alice, shell: /bin/bash }
  - { name: bob,   shell: /bin/sh }

# 使用变量列表
loop: "{{ my_list_var }}"

# 数字范围（1~10）
loop: "{{ range(1, 11) | list }}"

# 遍历 register 结果
loop: "{{ register_var.results }}"

# loop_control
loop_control:
  loop_var: pkg        # 改变量名
  index_var: idx       # 添加序号（从0开始）
  label: "{{ item.name }}"  # 简化输出
```

### Handler 速查

```yaml
# 触发条件：changed 才触发，ok/skip 不触发
# 执行时机：所有 tasks 结束后统一执行
# 执行次数：无论触发多少次，只执行一次
# 立即执行：meta: flush_handlers

# 基本写法
notify: Handler名称           # 单个
notify:                       # 多个
  - Handler名称1
  - Handler名称2

handlers:
  - name: Handler名称         # 必须和 notify 完全一致
    systemd:
      name: nginx
      state: reloaded
```

---

> 💬 **学习心得**
>
> 学 Ansible 最重要的三件事：
> 1. **动手！动手！动手！** 光看不练假把式
> 2. **报错不要慌** —— 仔细读报错信息，基本都能找到原因
> 3. **循序渐进** —— Ad-hoc → Playbook → 变量 → 循环 → Role
>
> 每一个报错都是最好的学习机会！💪

---

*持续学习，持续更新… 🚀*
