# 📚 Ansible 自动化运维学习笔记
> 从零基础到实战，系统整理 Ansible 核心知识点

---

## 📋 目录

1. [Ansible 是什么？为什么要用它？](#一-ansible-是什么)
2. [Ansible vs Shell脚本 vs 手工配置](#二-三种方式对比)
3. [Ansible 工作原理（Push 模式）](#三-工作原理)
4. [Inventory 文件格式（INI vs YAML）](#四-inventory-格式)
5. [主机分组（Groups）](#五-主机分组)
6. [主机变量与组变量](#六-变量文件)
7. [Playbook 基本结构](#七-playbook-结构)
8. [常用模块深入](#八-常用模块)
9. [变量定义和使用](#九-变量)
10. [条件判断（when）](#十-条件判断)
11. [循环（loop）](#十一-循环)
12. [Handlers 触发器](#十二-handlers)
13. [实战练习记录](#十三-实战记录)

---

---

## 一、Ansible 是什么？

### 一句话理解

> **Ansible 就是你的"大堂经理"**——你只说一次指令，它自动通知所有服务器执行，并把结果汇报给你。

### 三大核心特点

| 特点 | 说明 |
|------|------|
| **无需 Agent** | 只要目标机器能 SSH 登录就能管，不需要装任何客户端 |
| **幂等性** | 执行一次和执行一百次结果完全相同，不会重复操作 |
| **YAML 语法** | 接近自然语言，零基础也能看懂 |

### 整体架构

```
控制节点（装了 Ansible）
        ↓ SSH
服务器A  服务器B  服务器C …（被管节点，什么都不用装）
```

| 组件 | 作用 | 类比 |
|------|------|------|
| Control Node | 安装 Ansible，发出指令 | 餐厅老板 |
| Managed Nodes | 被管理的服务器 | 服务员们 |
| Inventory | 记录有哪些被管节点 | 花名册 |
| Playbook | 描述任务的 YAML 文件 | 工作指令书 |
| Module | 执行具体操作的功能单元 | 具体技能 |

### Ansible 能干什么？

| 场景 | 举例 |
|------|------|
| 批量安装软件 | 100 台机器同时安装 Nginx |
| 批量配置系统 | 统一修改时区、hostname |
| 应用部署 | 自动拉代码、构建、重启服务 |
| 系统巡检 | 批量检查磁盘、CPU、内存 |
| 安全加固 | 批量关闭危险端口、更新密码策略 |

---

---

## 二、三种方式对比

### 场景对比

**任务：给 100 台服务器安装 Nginx 并重启服务**

```bash
# 手工配置：一台一台 SSH 进去执行，累死累活 😭
ssh root@192.168.1.1
apt install nginx -y && systemctl restart nginx
# 重复100遍……

# Shell 脚本：有进步，但没有幂等性，没有错误处理
for server in "${SERVERS[@]}"; do
  ssh root@$server "apt install nginx -y"
done

# Ansible：一条命令，优雅搞定 ✅
ansible webservers -m apt -a "name=nginx state=present" --become
```

### 全面对比表

| 维度 | 手工配置 | Shell 脚本 | Ansible |
|------|---------|-----------|---------|
| 执行速度 | 极慢 | 快 | 极快（并发） |
| 幂等性 | 无 | 需自己实现 | 原生支持 |
| 错误处理 | 全靠人 | 需自己写 | 内置自动报告 |
| 适合规模 | 1~5台 | 5~20台 | 几台到几千台 |
| 可读性 | 无记录 | 一般 | 极好（YAML） |
| 并发执行 | 不支持 | 要自己实现 | 原生支持 |

### 选择建议

```
1~3台，临时操作      → 手工 SSH 就够了
5~15台，逻辑简单     → Shell 脚本可以
10台以上，团队协作   → Ansible 是最佳选择 ✅
```

---

---

## 三、工作原理

### Push vs Pull

| 模式 | 代表工具 | 特点 |
|------|---------|------|
| Push（推送） | Ansible | 控制节点主动推送，立即执行，无需 Agent |
| Pull（拉取） | Puppet/Chef | 被管节点定时拉取，有延迟，需要安装 Agent |

### Push 模式完整流程

```
① 执行命令：ansible-playbook deploy.yml
       ↓
② 读取 Inventory（找到目标主机）
       ↓
③ 解析 Playbook（理解任务内容）
       ↓
④ 编译生成 Python 脚本（翻译成可执行代码）
       ↓
⑤ SSH 加密推送脚本到被管节点
       ↓
⑥ 被管节点执行脚本，返回 JSON 结果
       ↓
⑦ 控制节点汇总输出报告，删除临时文件

PLAY RECAP: ok=5  changed=2  failed=0 🎉
```

### 执行结果字段说明

| 字段 | 含义 |
|------|------|
| ok | 成功执行的任务数 |
| changed | 实际发生变更的任务数 |
| unreachable | 连不上的主机数 |
| failed | 执行失败的任务数 |

> 💡 `ok=5 changed=0` = 5个任务成功，没有任何变化，这就是**幂等性**的体现！

---

---

## 四、Inventory 格式

### INI 格式（简单直接）

```ini
# 基础分组
[webservers]
web01 ansible_host=192.168.1.11 ansible_user=root
web02 ansible_host=192.168.1.12 ansible_user=root

[dbservers]
db01 ansible_host=192.168.1.20

# 批量主机名简写
[appservers]
app[01:05]   # 等价于 app01, app02, app03, app04, app05

# 组变量
[webservers:vars]
http_port=80

# 父子组嵌套
[production:children]
webservers
dbservers
```

### YAML 格式（推荐）

```yaml
all:
  vars:
    ansible_user: root
    timezone: Asia/Shanghai

  children:
    webservers:
      hosts:
        web01:
          ansible_host: 192.168.1.11
        web02:
          ansible_host: 192.168.1.12
      vars:
        http_port: 80

    dbservers:
      hosts:
        db01:
          ansible_host: 192.168.1.20

    production:
      children:
        webservers:
        dbservers:
```

### 常用验证命令

```bash
# 树状图查看所有分组
ansible-inventory -i inventory.yml --graph

# 列出某组的主机
ansible webservers --list-hosts

# 查看某台主机的所有变量
ansible web01 -m debug -a "var=hostvars[inventory_hostname]"
```

---

---

## 五、主机分组

### 分组逻辑运算

```bash
# 交集：既在 webservers 又在 production 的主机
ansible 'webservers:&production' -m ping

# 并集：webservers 或 dbservers 的所有主机
ansible 'webservers:dbservers' -m ping

# 差集：在 webservers 但不在 production 的主机
ansible 'webservers:!production' -m ping
```

### 推荐分组策略

```
按功能分组（必须有）：
├── webservers    Web 服务器
├── dbservers     数据库服务器
└── cacheservers  缓存服务器

按环境分组（推荐有）：
├── production    生产环境
└── staging       测试环境
```

---

---

## 六、变量文件

### 推荐目录结构

```
project/
├── inventory.ini
├── group_vars/
│   ├── all.yml           # 所有主机生效
│   ├── webservers.yml    # 只对 webservers 组生效
│   └── production.yml    # 只对 production 组生效
└── host_vars/
    ├── web01.yml         # 只对 web01 生效（可覆盖组变量）
    └── db01.yml
```

### 变量覆盖示例

```yaml
# group_vars/all.yml
http_port: 8000       # 所有机器默认 8000

# group_vars/webservers.yml
http_port: 80         # web 服务器覆盖为 80

# host_vars/web01.yml
http_port: 8080       # web01 自己覆盖为 8080
```

```
最终结果：
web01 → 8080   （host_vars 优先）
web02 → 80     （group_vars/webservers）
db01  → 8000   （group_vars/all）
```

### 变量优先级（从低到高）

```
group_vars/all.yml        最低
    ↓
group_vars/组名.yml
    ↓
host_vars/主机名.yml
    ↓
Playbook vars:
    ↓
-e 命令行参数             最高！覆盖一切

口诀：越具体优先级越高，命令行最高！
```

---

---

## 七、Playbook 结构

### 完整结构

```yaml
---
- name: Play 的名称
  hosts: webservers          # 在哪些主机上执行
  become: yes                # 是否提权（sudo）
  gather_facts: yes          # 是否收集主机信息

  vars:                      # 变量定义
    http_port: 80
    web_root: /var/www/html

  tasks:                     # 任务列表
    - name: 任务名称（必写！）
      apt:
        name: nginx
        state: present
      when: 条件             # 满足条件才执行
      loop: [a, b, c]       # 循环列表
      register: result       # 保存执行结果
      ignore_errors: yes     # 出错继续执行
      notify: Handler名称   # 触发 handler
      tags: [install]        # 打标签

  handlers:
    - name: Handler名称
      service:
        name: nginx
        state: restarted
```

### 执行命令

```bash
ansible-playbook site.yml --syntax-check   # 语法检查
ansible-playbook site.yml --check          # 演习模式
ansible-playbook site.yml                  # 正式执行
ansible-playbook site.yml --tags "install" # 只执行某个 tag
ansible-playbook site.yml -v               # 详细输出
ansible-playbook site.yml -e "ver=1.3.0"  # 传入变量
```

---

---

## 八、常用模块

### yum / apt——软件包管理

```yaml
# 安装单个软件
- name: 安装 nginx
  apt:
    name: nginx
    state: present      # present=安装 absent=卸载 latest=最新版
    update_cache: yes

# 批量安装
- name: 安装多个软件包
  apt:
    name:
      - nginx
      - git
      - curl
    state: present

# 自动适配系统（推荐）
- name: 智能安装
  package:
    name: nginx
    state: present
```

### systemd——服务管理

```yaml
# 启动并设置开机自启（最常用）
- name: 启动 nginx
  systemd:
    name: nginx
    state: started      # started/stopped/restarted/reloaded
    enabled: yes

# 平滑重载（不中断现有连接，优于 restarted）
- name: 重载 nginx 配置
  systemd:
    name: nginx
    state: reloaded
```

### copy——复制文件

```yaml
# 上传本地文件
- name: 上传配置文件
  copy:
    src: files/nginx.conf
    dest: /etc/nginx/nginx.conf
    owner: root
    mode: '0644'
    backup: yes

# 直接写入内容
- name: 写入首页
  copy:
    content: "<h1>Hello Ansible!</h1>"
    dest: /var/www/html/index.html
```

### template——模板渲染

```jinja2
{# templates/nginx.conf.j2 #}
worker_processes {{ ansible_processor_vcpus }};

server {
    listen {{ http_port | default(80) }};
    server_name {{ inventory_hostname }};

    {% if enable_gzip | default(true) %}
    gzip on;
    {% endif %}
}
```

```yaml
- name: 渲染并部署配置
  template:
    src: templates/nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: 重载 nginx
```

### lineinfile——精准修改某一行

```yaml
# 修改 SSH 端口
- name: 修改 SSH 端口
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?Port\s'
    line: 'Port 2222'
    backup: yes

# 确保某行存在（不存在就追加）
- name: 添加内网解析
  lineinfile:
    path: /etc/hosts
    line: '192.168.1.20  db.internal'
    state: present

# 删除某行
- name: 删除测试配置
  lineinfile:
    path: /etc/hosts
    regexp: '.*test\.example\.com.*'
    state: absent
```

### 模块选择口诀

```
yum/apt    → "买工具"    需要什么装什么
systemd    → "开关灯"    服务该开就开，该关就关
copy       → "快递员"    原封不动把文件送过去
template   → "打印机"    按模板批量打印定制版文件
lineinfile → "手术刀"    精准修改文件的某一行
```

---

---

## 九、变量

### 六种定义方式

```yaml
# 方式1：Playbook 内 vars
vars:
  app_name: myapp
  app_port: 8080
  base_packages:
    - nginx
    - git
  db_config:
    host: 192.168.1.20
    port: 3306

# 方式2：vars_files 引入变量文件
vars_files:
  - vars/app.yml
  - vars/database.yml

# 方式3：group_vars / host_vars 目录（最推荐，自动加载）

# 方式4：命令行 -e（优先级最高）
# ansible-playbook deploy.yml -e "app_version=1.3.0"

# 方式5：register 保存任务结果
- name: 检查 nginx
  command: which nginx
  register: nginx_result
- debug:
    msg: "路径：{{ nginx_result.stdout }}"

# 方式6：set_fact 动态创建变量
- set_fact:
    deploy_time: "{{ ansible_date_time.date }}"
```

### 变量使用方式

```yaml
# 基础使用（字符串中必须加引号）
path: "{{ web_root }}/{{ app_name }}"

# 字典取值
msg: "{{ db_config.host }}:{{ db_config.port }}"

# 列表取值
msg: "{{ base_packages[0] }}"

# 常用过滤器
{{ app_name | upper }}           # 转大写
{{ app_name | lower }}           # 转小写
{{ items | length }}             # 列表长度
{{ items | join(', ') }}         # 列表转字符串
{{ var | default('默认值') }}    # 设置默认值
{{ path | basename }}            # 取文件名
{{ '42' | int }}                 # 类型转换
```

---

---

## 十、条件判断

### 基本语法

```yaml
- name: 任务名称
  模块名:
    参数: 值
  when: 条件为 True 才执行，False 就跳过
```

### 常用条件速查

```yaml
# 操作系统
when: ansible_os_family == "Debian"
when: ansible_os_family == "RedHat"
when: ansible_distribution == "Ubuntu"
when: ansible_distribution_major_version | int >= 20

# 硬件资源
when: ansible_memtotal_mb > 4096
when: ansible_processor_vcpus >= 4

# 变量判断
when: my_var is defined
when: my_var is undefined
when: my_var == "production"
when: my_var in ["a", "b", "c"]
when: my_var | length > 0

# register 结果
when: result.rc == 0
when: result.rc != 0
when: result.stat.exists
when: not result.stat.exists
when: '"关键词" in result.stdout'

# 主机组
when: '"webservers" in group_names'
when: inventory_hostname == groups['webservers'][0]

# 布尔值
when: enable_ssl
when: not debug_mode
```

### 多条件组合

```yaml
# AND（同时满足）—— 列表写法，推荐
when:
  - env == "production"
  - ansible_os_family == "Debian"
  - ansible_memtotal_mb > 2048

# OR（满足其一）
when: ansible_distribution in ["Ubuntu", "Debian"]

# AND + OR 组合
when: >
  (env == "production" and "webservers" in group_names)
  or
  (env == "staging" and is_primary | default(false))
```

---

---

## 十一、循环

### 基本语法

```yaml
- name: 任务名称
  模块名:
    参数: "{{ item }}"    # item = 当前循环的值
  loop:
    - 值1
    - 值2
    - 值3
```

### 简单列表循环

```yaml
- name: 安装基础工具
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - git
    - curl
    - vim

- name: 创建项目目录
  file:
    path: "{{ item }}"
    state: directory
  loop:
    - /var/www/html
    - /var/log/myapp
    - /data/backup
```

### 字典列表循环（最常用）

```yaml
# 批量创建用户
- name: 创建系统用户
  user:
    name: "{{ item.name }}"
    shell: "{{ item.shell }}"
    groups: "{{ item.groups }}"
  loop:
    - { name: alice, shell: /bin/bash, groups: sudo }
    - { name: bob,   shell: /bin/sh,   groups: www-data }

# 批量管理服务
- name: 管理多个服务
  systemd:
    name: "{{ item.name }}"
    state: "{{ item.state }}"
    enabled: "{{ item.enabled }}"
  loop:
    - { name: nginx, state: started, enabled: yes }
    - { name: mysql, state: started, enabled: yes }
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
  when: item.install
```

### loop_control 控制循环

```yaml
- name: 带序号的循环
  debug:
    msg: "第 {{ idx + 1 }} 个：{{ item }}"
  loop: [nginx, git, curl]
  loop_control:
    index_var: idx           # 添加序号（从0开始）
    label: "{{ item }}"      # 简化输出标签
```

---

---

## 十二、Handlers

### 核心规则

```
规则1：notify 名字 必须和 handler 的 name 完全一致
规则2：只有任务状态是 changed 才触发（ok/skip 不触发）
规则3：无论触发多少次，handler 只在所有任务结束后执行一次
```

### 基本用法

```yaml
tasks:
  - name: 修改 nginx 配置
    copy:
      src: nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: 重载 nginx

  - name: 修改网站配置
    copy:
      src: site.conf
      dest: /etc/nginx/conf.d/site.conf
    notify: 重载 nginx           # 同一个 handler，最终只执行一次

handlers:
  - name: 重载 nginx             # 名字必须完全一致！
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
      - 校验 nginx 配置
      - 重载 nginx               # 按 handlers 定义顺序执行

handlers:
  - name: 校验 nginx 配置
    command: nginx -t

  - name: 重载 nginx
    systemd:
      name: nginx
      state: reloaded
```

### 立即执行 Handler

```yaml
tasks:
  - name: 安装 nginx
    apt:
      name: nginx
    notify: 启动 nginx

  - name: 立即执行 handler
    meta: flush_handlers          # 强制立即执行，后续任务依赖时使用

  - name: 检查 nginx 响应
    uri:
      url: http://localhost
      status_code: 200

handlers:
  - name: 启动 nginx
    systemd:
      name: nginx
      state: started
```

### Handler 执行流程

```
任务1 → changed → 📌 标记"重启nginx"
任务2 → ok      → 不标记（没变化，不触发）
任务3 → changed → 📌 标记"重启nginx"（已标记，忽略重复）
任务4 → changed → 📌 标记"重启sshd"
         ↓
    所有任务结束
         ↓
重启 nginx  → 执行一次 ✅
重启 sshd   → 执行一次 ✅
重启 mysql  → 未被标记，不执行 ⏭️
```

---

---

## 十三、实战记录

### 练习1：获取服务器系统信息

```yaml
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

**实际执行结果：**

| 服务器 | 主机名 | IP | 系统 | CPU | 内存 | 角色 |
|--------|--------|-----|------|-----|------|------|
| server-82 | VM-24-12-ubuntu | 10.2.24.12 | Ubuntu 20.04 | 4核 | 3726MB | MySQL主库 |
| server-49 | VM-24-5-ubuntu | 10.2.24.5 | Ubuntu 20.04 | 4核 | 3726MB | 应用服务器 |
| server-local | iZbp1b35hl... | 172.26.51.215 | Ubuntu 22.04 | 2核 | 1608MB | 监控服务器 |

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

**install-tools.yml**

```yaml
---
- name: 批量安装基础工具包
  hosts: all
  become: yes

  tasks:
    - name: 批量安装基础工具
      apt:
        name: "{{ base_packages }}"
        state: present

    - name: 验证安装结果
      command: "which {{ item }}"
      loop: "{{ base_packages }}"
      register: check_result
      ignore_errors: yes

    - name: 输出验证结果
      debug:
        msg: "{{ item.item }}：{{ '✅ 已安装' if item.rc == 0 else '❌ 未找到' }}"
      loop: "{{ check_result.results }}"
      loop_control:
        label: "{{ item.item }}"
```

**config-system.yml**

```yaml
---
- name: 系统配置
  hosts: all
  become: yes

  tasks:
    - name: 设置系统时区
      timezone:
        name: "{{ timezone }}"

    - name: 配置 NTP 服务器
      lineinfile:
        path: /etc/ntp.conf
        line: "server {{ item }} iburst"
      loop: "{{ ntp_servers }}"
      notify: 重启 NTP 服务

    - name: 禁用 SELinux（如果存在）
      lineinfile:
        path: /etc/selinux/config
        regexp: '^SELINUX='
        line: 'SELINUX=disabled'
      when: selinux_config.stat.exists

  handlers:
    - name: 重启 NTP 服务
      systemd:
        name: ntp
        state: restarted
```

**执行结果**

```
PLAY RECAP *******************************************
server-49   : ok=5  changed=2  failed=0  ✅
server-82   : ok=5  changed=2  failed=0  ✅
server-local: ok=5  changed=2  failed=0  ✅
```

---

---

## 📝 速查卡

### 常用 Ad-hoc 命令

```bash
ansible all -m ping                                          # 测试连通性
ansible all -m command -a "uptime"                           # 批量执行命令
ansible all -m shell -a "df -h"                              # 查看磁盘
ansible webservers -m apt -a "name=nginx state=present" --become  # 安装软件
ansible all -m service -a "name=nginx state=restarted" --become   # 重启服务
ansible all -m setup -a "filter=ansible_distribution"        # 查看系统信息
```

### 项目推荐目录结构

```
my_project/
├── ansible.cfg
├── inventory/
│   ├── production.yml
│   └── staging.yml
├── group_vars/
│   ├── all.yml
│   ├── webservers.yml
│   └── dbservers.yml
├── host_vars/
│   └── web01.yml
├── roles/
│   ├── nginx/
│   └── mysql/
├── playbooks/
│   ├── install-tools.yml
│   └── config-system.yml
└── site.yml
```

### ansible.cfg 基础配置

```ini
[defaults]
inventory         = inventory/production.yml
host_key_checking = False
remote_user       = root
timeout           = 30

[ssh_connection]
pipelining = True
```

---

> 💬 **学习心得**
>
> 学 Ansible 最重要的三件事：
> 1. **动手！动手！动手！** 光看不练假把式
> 2. 报错不要慌，仔细读报错信息，基本都能找到原因
> 3. 从简单开始：Ad-hoc → Playbook → Role，循序渐进

---

*持续更新中… 🚀*
