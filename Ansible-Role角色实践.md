# Ansible Role 角色实践笔记

> 本篇是 Ansible 系列笔记的实战篇，在掌握了变量、模板、Handler、循环、条件判断等基础之后，用 Role 把它们全部组合起来，完成三个真实场景的自动化部署。

---

## 目录

- [一、Role 是什么（回顾）](#一role-是什么回顾)
- [二、项目整体结构](#二项目整体结构)
- [三、base Role——系统基础配置](#三base-role系统基础配置)
- [四、mysql Role——MySQL 主从部署](#四mysql-rolemysql-主从部署)
- [五、monitoring Role——监控体系部署](#五monitoring-role监控体系部署)
- [六、Vault——敏感信息加密](#六vault敏感信息加密)
- [七、完整执行流程](#七完整执行流程)
- [八、知识点串联总结](#八知识点串联总结)

---

## 一、Role 是什么（回顾）

在学习了变量、模板、Handler、循环、条件判断之后，随着 Playbook 越来越大，会遇到一个问题：**所有内容全堆在一个文件里，难以维护**。

Role 的作用就是按功能拆分，每个 Role 自成一体：

```
没有 Role：                        有了 Role：
site.yml（几千行，乱成一锅粥）         site.yml（10行，清晰）
                                         ↓ 调用
                                   ├── base Role      系统初始化
                                   ├── mysql Role     数据库部署
                                   └── monitoring Role 监控部署
```

### Role 标准目录结构

```
roles/
└── myrole/
    ├── tasks/
    │   └── main.yml       # 核心任务（必须有）
    ├── handlers/
    │   └── main.yml       # Handler 触发器
    ├── templates/
    │   └── *.j2           # Jinja2 模板文件
    ├── files/             # 静态文件
    ├── defaults/
    │   └── main.yml       # 默认变量（低优先级，可被覆盖）
    ├── vars/
    │   └── main.yml       # 内部变量（高优先级，不建议覆盖）
    └── meta/
        └── main.yml       # Role 元信息
```

> 💡 `defaults` 和 `vars` 的区别：
> - `defaults/main.yml`：对外开放，用户可以在 `group_vars` / `host_vars` 里覆盖
> - `vars/main.yml`：Role 内部使用，优先级高，不建议外部修改

---

## 二、项目整体结构

本次实践基于三台真实服务器，完成以下部署：

```
server-82   → db_servers 组   → MySQL 主库
server-49   → app_servers 组  → 应用服务器
server-local → monitoring 组  → 监控服务器（也是 Ansible 控制节点）
```

```
ansible-playbooks/
├── ansible.cfg
├── inventory/
│   └── production.yml          # 主机清单
├── group_vars/
│   └── all/
│       ├── vars.yml            # 公用变量（可上传 GitHub）
│       └── vault.yml           # 加密的敏感变量（可上传 GitHub）
├── host_vars/
│   ├── server-82.yml           # 主库专属配置
│   ├── server-local.yml        # 监控服务器配置
│   └── db-slave.yml            # 从库配置（可选）
├── roles/
│   ├── base/                   # 系统基础配置
│   ├── mysql/                  # MySQL 部署
│   └── monitoring/             # 监控部署
└── playbooks/
    ├── setup-base.yml
    ├── setup-mysql.yml
    └── setup-monitoring.yml
```

**Inventory 主机清单**（`inventory/production.yml`）：

```yaml
all:
  vars:
    ansible_user: root

  children:
    db_servers:
      hosts:
        server-82:
          ansible_host: 10.0.0.1
          server_role: master_db
          mysql_server_id: 1

        # 从库（有时取消注释）
        # db-slave:
        #   ansible_host: x.x.x.x
        #   server_role: slave_db
        #   mysql_server_id: 2
        #   mysql_master_host: 10.0.0.1

    app_servers:
      hosts:
        server-49:
          ansible_host: 10.0.0.2

    monitoring:
      hosts:
        server-local:
          ansible_host: 10.0.0.3
          ansible_connection: local   # 本机直接执行，不走 SSH

    production:
      children:
        db_servers:
        app_servers:
        monitoring:
```

---

## 三、base Role——系统基础配置

**用途**：所有服务器上线后的第一步初始化，统一配置环境基线。

**涉及的知识点**：变量（defaults）、循环（loop）、条件判断（when）、Handler、lineinfile 模块

### 3.1 创建 Role

```bash
cd ~/ansible-playbooks
mkdir -p roles
ansible-galaxy role init roles/base
```

生成标准目录后，依次编写以下文件。

---

### 3.2 defaults/main.yml——默认变量

这里定义的是"可以被外部覆盖"的变量，例如某台服务器需要不同的工具包，在它的 `host_vars` 里覆盖 `base_packages` 即可。

```yaml
# roles/base/defaults/main.yml
---
# 时区
timezone: Asia/Shanghai

# NTP 服务器
ntp_servers:
  - ntp.aliyun.com
  - ntp1.aliyun.com
  - ntp2.aliyun.com

# 运维用户
ops_user: ops
ops_shell: /bin/bash
ops_groups: sudo          # Ubuntu 用 sudo；CentOS 用 wheel

# 基础工具包
base_packages:
  - vim
  - wget
  - curl
  - htop
  - net-tools
  - telnet
  - git
  - unzip

# SSH 端口（防火墙配置要用）
ssh_port: 22
```

---

### 3.3 tasks/main.yml——主任务

任务按功能分成 8 个模块，每个模块用注释分隔，方便阅读：

```yaml
# roles/base/tasks/main.yml
---

# ===== 1. 设置主机名 =====
# inventory_hostname 是内置魔法变量，自动读取 inventory 里的主机名
- name: 设置主机名
  hostname:
    name: "{{ inventory_hostname }}"

- name: 确保 hosts 文件包含本机解析
  lineinfile:
    path: /etc/hosts
    regexp: "^127.0.1.1"
    line: "127.0.1.1  {{ inventory_hostname }}"
    state: present

# ===== 2. 设置时区 =====
- name: 设置系统时区为 {{ timezone }}
  timezone:
    name: "{{ timezone }}"

- name: 验证时区设置
  command: timedatectl show --property=Timezone --value
  register: current_tz         # 用 register 保存命令结果
  changed_when: false          # 这个任务只读，不算 changed

- name: 输出当前时区
  debug:
    msg: "当前时区：{{ current_tz.stdout }} \
          {{ '[OK]' if current_tz.stdout == timezone else '[WARN]' }}"

# ===== 3. 配置 NTP 时间同步 =====
- name: 安装 chrony
  apt:
    name: chrony
    state: present
    update_cache: yes
  when: ansible_os_family == "Debian"   # when 条件判断系统类型

- name: 配置 NTP 服务器
  lineinfile:
    path: /etc/chrony/chrony.conf
    regexp: "^server {{ item }}"
    line: "server {{ item }} iburst"
    state: present
  loop: "{{ ntp_servers }}"             # loop 循环写入多个 NTP 服务器
  notify: 重启 chronyd 服务             # 配置变化时触发 Handler

- name: 启动 chronyd 并设置开机自启
  systemd:
    name: chrony
    state: started
    enabled: yes

# ===== 4. 创建运维用户 =====
- name: 创建运维用户 {{ ops_user }}
  user:
    name: "{{ ops_user }}"
    shell: "{{ ops_shell }}"
    groups: "{{ ops_groups }}"
    append: yes              # 追加组，不覆盖已有的组
    create_home: yes
    state: present

- name: 创建 ops 用户的 .ssh 目录
  file:
    path: "/home/{{ ops_user }}/.ssh"
    state: directory
    owner: "{{ ops_user }}"
    group: "{{ ops_user }}"
    mode: '0700'

# ===== 5. 配置 sudo 免密 =====
- name: 配置 ops 用户 sudo 免密
  lineinfile:
    path: "/etc/sudoers.d/{{ ops_user }}"
    line: "{{ ops_user }} ALL=(ALL) NOPASSWD: ALL"
    create: yes
    owner: root
    group: root
    mode: '0440'
    validate: 'visudo -cf %s'   # ⚠️ 写入前验证语法，防止锁死系统！

# ===== 6. 安装基础工具包 =====
- name: 更新 apt 缓存
  apt:
    update_cache: yes
    cache_valid_time: 3600     # 1小时内不重复更新
  when: ansible_os_family == "Debian"

- name: 安装基础工具包
  apt:
    name: "{{ base_packages }}"  # 直接传列表变量，批量安装
    state: present
  when: ansible_os_family == "Debian"

- name: 验证关键工具是否安装成功
  command: "which {{ item }}"
  loop: [vim, wget, curl, htop]
  register: tool_check
  changed_when: false
  ignore_errors: yes

- name: 输出工具安装验证
  debug:
    msg: "{{ item.item }}：{{ '[OK]' if item.rc == 0 else '[FAIL]' }}"
  loop: "{{ tool_check.results }}"
  loop_control:
    label: "{{ item.item }}"    # 简化输出，只显示工具名

# ===== 7. 配置防火墙 =====
- name: 安装 firewalld
  apt:
    name: firewalld
    state: present
  when: ansible_os_family == "Debian"

- name: 启动 firewalld
  systemd:
    name: firewalld
    state: started
    enabled: yes

- name: 确保 SSH 端口不被封锁（安全第一！）
  firewalld:
    service: ssh
    permanent: yes
    state: enabled
    immediate: yes

- name: 允许 HTTP/HTTPS 端口
  firewalld:
    port: "{{ item }}/tcp"
    permanent: yes
    state: enabled
    immediate: yes
  loop:
    - "80"
    - "443"
  notify: 重载防火墙

# ===== 8. 汇总输出 =====
- name: base Role 配置完成汇总
  debug:
    msg:
      - "======================================="
      - "[OK] {{ inventory_hostname }} 基础配置完成！"
      - "时区    : {{ timezone }}"
      - "NTP     : {{ ntp_servers[0] }}"
      - "运维用户 : {{ ops_user }}"
      - "系统    : {{ ansible_distribution }} {{ ansible_distribution_version }}"
      - "======================================="
```

---

### 3.4 handlers/main.yml——触发器

Handler 的核心规则（回顾）：
- 只有任务状态为 `changed` 时才触发
- 无论被 notify 多少次，只在所有任务完成后执行一次

```yaml
# roles/base/handlers/main.yml
---
- name: 重启 sshd 服务
  systemd:
    name: sshd
    state: restarted

- name: 重启 chronyd 服务
  systemd:
    name: chrony
    state: restarted
    enabled: yes

- name: 重载防火墙
  systemd:
    name: firewalld
    state: reloaded
```

---

### 3.5 执行 base Role

```bash
# playbooks/setup-base.yml
---
- name: 系统基础配置
  hosts: all
  become: yes
  roles:
    - role: base
```

```bash
# 语法检查
ansible-playbook playbooks/setup-base.yml --syntax-check

# 正式执行
ansible-playbook playbooks/setup-base.yml
```

**预期结果**：

```
TASK [base : 设置主机名] ****************************
changed: [server-82]

TASK [base : 安装 chrony] **************************
ok: [server-82]                    ← 已安装，跳过（幂等性）

TASK [base : 配置 NTP 服务器] ***********************
changed: [server-82] => (item=ntp.aliyun.com)
changed: [server-82] => (item=ntp1.aliyun.com)

TASK [base : 配置 ops 用户 sudo 免密] ***************
changed: [server-82]

PLAY RECAP ******************************************
server-82    : ok=12  changed=5  failed=0  ✅
server-49    : ok=12  changed=5  failed=0  ✅
server-local : ok=12  changed=5  failed=0  ✅
```

**验证**：

```bash
# 验证时区
ansible all -m shell -a "timedatectl | grep 'Time zone'"

# 验证 ops 用户
ansible all -m shell -a "id ops"

# 验证工具安装
ansible all -m shell -a "which vim wget curl htop"
```

---

## 四、mysql Role——MySQL 主从部署

**用途**：自动部署 MySQL，根据 `server_role` 变量自动区分主库和从库配置，并完成主从复制配置。

**涉及的知识点**：Jinja2 模板（if/elif）、Vault 加密、register + when 保护幂等性、no_log 安全

### 4.1 创建 Role

```bash
ansible-galaxy role init roles/mysql
```

---

### 4.2 理解主从角色如何区分

这是本 Role 的核心设计：**通过一个变量决定这台服务器的角色**。

```yaml
# host_vars/server-82.yml（主库）
server_role: master_db
mysql_server_id: 1

# host_vars/db-slave.yml（从库）
server_role: slave_db
mysql_server_id: 2
mysql_master_host: 10.0.0.1    # 主库 IP
```

然后 Jinja2 模板根据 `server_role` 自动生成不同配置：

```
server_role = master_db  →  生成主库配置（开启 binlog，可读写）
server_role = slave_db   →  生成从库配置（开启 relay log，只读）
```

---

### 4.3 defaults/main.yml——默认变量

```yaml
# roles/mysql/defaults/main.yml
---
# 基础配置
mysql_port: 3306
mysql_bind_address: "0.0.0.0"
mysql_max_connections: 200
mysql_datadir: /var/lib/mysql

# 字符集
mysql_character_set: utf8mb4
mysql_collation: utf8mb4_unicode_ci

# 主从复制
mysql_repl_user: replicator
mysql_binlog_format: ROW

# 慢查询
mysql_slow_query_log: 1
mysql_slow_query_time: 2

# 密码（引用 Vault 变量，不在这里明文写！）
mysql_root_password: "{{ vault_mysql_root_password }}"
mysql_repl_password: "{{ vault_mysql_repl_password }}"
```

---

### 4.4 templates/my.cnf.j2——Jinja2 主从配置模板

这是 Jinja2 模板最典型的应用场景：**同一个模板，根据变量生成不同的配置文件**。

```jinja2
# roles/mysql/templates/my.cnf.j2
# =============================================
# MySQL 配置文件
# 由 Ansible 自动生成，请勿手动修改！
# 生成时间：{{ ansible_date_time.date }}
# 目标主机：{{ inventory_hostname }}
# 服务角色：{{ server_role }}
# =============================================

[client]
port            = {{ mysql_port }}
socket          = /var/run/mysqld/mysqld.sock
default-character-set = {{ mysql_character_set }}

[mysqld]
# ===== 基础配置 =====
user            = mysql
socket          = /var/run/mysqld/mysqld.sock
port            = {{ mysql_port }}
datadir         = {{ mysql_datadir }}
bind-address    = {{ mysql_bind_address }}

# ===== 字符集 =====
character-set-server  = {{ mysql_character_set }}
collation-server      = {{ mysql_collation }}

# ===== 连接配置 =====
max_connections       = {{ mysql_max_connections }}
wait_timeout          = 600

# ===== 主从复制：服务器唯一 ID =====
server-id             = {{ mysql_server_id }}

{% if server_role == 'master_db' %}
# =============================================
# 主库专属配置
# =============================================
log-bin               = mysql-bin        # 开启 binlog（主从复制必须）
binlog_format         = {{ mysql_binlog_format }}
log-slave-updates     = 1
binlog_expire_logs_seconds = 604800      # binlog 保留 7 天
read_only             = 0               # 主库可写
binlog-ignore-db      = mysql
binlog-ignore-db      = information_schema
binlog-ignore-db      = performance_schema

{% elif server_role == 'slave_db' %}
# =============================================
# 从库专属配置
# =============================================
read_only             = 1               # 从库只读
super_read_only       = 1
relay_log             = relay-bin       # 开启 relay log
relay_log_index       = relay-bin.index
log_slave_updates     = 1
log-bin               = mysql-bin       # 从库也建议开 binlog
binlog_format         = {{ mysql_binlog_format }}

{% endif %}

# ===== 慢查询日志 =====
slow_query_log        = {{ mysql_slow_query_log }}
slow_query_log_file   = /var/log/mysql/slow.log
long_query_time       = {{ mysql_slow_query_time }}

# ===== InnoDB 配置 =====
# 根据服务器内存自动计算（使用 70%），也可在 host_vars 里手动覆盖
innodb_buffer_pool_size = {{ mysql_innodb_buffer_pool_size | default((ansible_memtotal_mb * 0.7) | int ~ 'M') }}
innodb_log_file_size    = 256M
innodb_file_per_table   = 1

[mysqldump]
quick
max_allowed_packet    = 64M

[mysql]
default-character-set = {{ mysql_character_set }}
```

**模板效果对比**：

```
主库（server_role=master_db）生成：    从库（server_role=slave_db）生成：
server-id = 1                          server-id = 2
log-bin   = mysql-bin                  read_only = 1
read_only = 0                          relay_log = relay-bin
```

---

### 4.5 tasks/main.yml——主任务

```yaml
# roles/mysql/tasks/main.yml
---

# ===== 1. 安装 MySQL =====
- name: 更新 apt 缓存
  apt:
    update_cache: yes
    cache_valid_time: 3600
  when: ansible_os_family == "Debian"

- name: 安装 MySQL 及依赖
  apt:
    name:
      - mysql-server
      - mysql-client
      - python3-mysqldb       # Ansible mysql_* 模块必须的依赖
      - libmysqlclient-dev
    state: present
  when: ansible_os_family == "Debian"
  notify: 启动 MySQL 服务

- name: 创建 MySQL 日志目录
  file:
    path: /var/log/mysql
    state: directory
    owner: mysql
    group: mysql
    mode: '0755'

# ===== 2. 部署配置文件（模板自动区分主从）=====
- name: "部署 MySQL 配置文件（角色：{{ server_role }}）"
  template:
    src: my.cnf.j2
    dest: /etc/mysql/mysql.conf.d/mysqld.cnf
    owner: root
    group: root
    mode: '0644'
    backup: yes              # 覆盖前先备份原文件
  notify: 重启 MySQL 服务   # 配置变化才重启，保证幂等

# ===== 3. 启动服务 =====
- name: 确保 MySQL 已启动并开机自启
  systemd:
    name: mysql
    state: started
    enabled: yes

- name: 等待 MySQL 端口就绪
  wait_for:
    port: "{{ mysql_port }}"
    delay: 3
    timeout: 30

# ===== 4. 设置 root 密码 =====
- name: 设置 MySQL root 密码
  mysql_user:
    name: root
    password: "{{ mysql_root_password }}"
    login_unix_socket: /var/run/mysqld/mysqld.sock
    host_all: yes
    state: present
  no_log: true              # 不在日志里显示密码！

- name: 创建 root 免密登录文件
  template:
    src: my_client.cnf.j2
    dest: /root/.my.cnf
    owner: root
    mode: '0600'
  no_log: true

# ===== 5. 安全清理 =====
- name: 删除匿名用户
  mysql_user:
    name: ''
    host_all: yes
    state: absent
    login_user: root
    login_password: "{{ mysql_root_password }}"

- name: 删除测试数据库
  mysql_db:
    name: test
    state: absent
    login_user: root
    login_password: "{{ mysql_root_password }}"

# ===== 6. 主库：创建复制用户 =====
- name: 创建复制用户（仅主库）
  mysql_user:
    name: "{{ mysql_repl_user }}"
    password: "{{ mysql_repl_password }}"
    priv: "*.*:REPLICATION SLAVE"
    host: "%"
    state: present
    login_user: root
    login_password: "{{ mysql_root_password }}"
  when: server_role == 'master_db'    # 条件判断：只在主库执行
  no_log: true

# ===== 7. 从库：配置主从复制（带幂等保护）=====

# 先检查复制是否已在运行
- name: 检查当前复制状态（仅从库）
  mysql_replication:
    mode: getreplica
    login_user: root
    login_password: "{{ mysql_root_password }}"
  register: current_replica_status
  when: server_role == 'slave_db'
  ignore_errors: yes
  no_log: true

# 用 set_fact 创建布尔变量，后续任务用 when 判断
- name: 判断复制是否已正常运行
  set_fact:
    replication_running: >-
      {{
        current_replica_status.Slave_IO_Running  | default('') == 'Yes' and
        current_replica_status.Slave_SQL_Running | default('') == 'Yes'
      }}
  when: server_role == 'slave_db'

- name: 显示当前复制状态
  debug:
    msg: "复制状态：{{ '已在正常同步，跳过配置' if replication_running else '未运行，开始配置' }}"
  when: server_role == 'slave_db'

# 以下三个任务：只有复制未运行时才执行，已同步就跳过
- name: 获取主库 binlog 位置
  mysql_replication:
    mode: getprimary
    login_user: root
    login_password: "{{ mysql_root_password }}"
    login_host: "{{ mysql_master_host }}"
  register: master_status
  when:
    - server_role == 'slave_db'
    - not replication_running         # 关键：已同步就不重复配置！
  no_log: true

- name: 配置从库连接主库
  mysql_replication:
    mode: changeprimary
    primary_host: "{{ mysql_master_host }}"
    primary_user: "{{ mysql_repl_user }}"
    primary_password: "{{ mysql_repl_password }}"
    primary_log_file: "{{ master_status.File }}"
    primary_log_pos: "{{ master_status.Position }}"
    login_user: root
    login_password: "{{ mysql_root_password }}"
  when:
    - server_role == 'slave_db'
    - not replication_running
  no_log: true

- name: 启动从库复制线程
  mysql_replication:
    mode: startreplica
    login_user: root
    login_password: "{{ mysql_root_password }}"
  when:
    - server_role == 'slave_db'
    - not replication_running

# ===== 8. 验证主从状态 =====
- name: 验证复制最终状态（从库）
  mysql_replication:
    mode: getreplica
    login_user: root
    login_password: "{{ mysql_root_password }}"
  register: final_replica_status
  when: server_role == 'slave_db'

- name: 输出复制状态
  debug:
    msg:
      - "======================================="
      - "主从复制状态"
      - "IO  线程: {{ final_replica_status.Slave_IO_Running }}"
      - "SQL 线程: {{ final_replica_status.Slave_SQL_Running }}"
      - "同步延迟: {{ final_replica_status.Seconds_Behind_Master }}秒"
      - "======================================="
  when: server_role == 'slave_db'
```

---

### 4.6 handlers/main.yml

```yaml
# roles/mysql/handlers/main.yml
---
- name: 启动 MySQL 服务
  systemd:
    name: mysql
    state: started
    enabled: yes

- name: 重启 MySQL 服务
  systemd:
    name: mysql
    state: restarted
    enabled: yes
```

---

### 4.7 执行 MySQL Role

> ⚠️ **必须先部署主库，再部署从库！** 从库配置需要连接主库获取 binlog 位置。

```bash
# playbooks/setup-mysql.yml
---
- name: 部署 MySQL
  hosts: db_servers
  become: yes
  roles:
    - role: mysql
```

```bash
# 先部署主库
ansible-playbook playbooks/setup-mysql.yml --limit server-82

# 再部署从库（如果有）
ansible-playbook playbooks/setup-mysql.yml --limit db-slave
```

**验证主从同步**：

```bash
# 在从库上检查复制状态
ansible db_servers -m shell \
  -a "mysql -e 'SHOW REPLICA STATUS\G' | grep -E 'Running|Behind'"

# 预期：
# Slave_IO_Running: Yes
# Slave_SQL_Running: Yes
# Seconds_Behind_Master: 0
```

**重复执行的幂等效果**：

```
首次执行：        changed=6  （安装、配置、设密码、配复制）
再次执行：        changed=0  （全部 ok 或 skipped，幂等！）
                             复制已运行 → 跳过配置步骤 ✅
```

---

## 五、monitoring Role——监控体系部署

**用途**：部署完整的 Prometheus 监控栈。Node Exporter 部署到所有服务器，Prometheus + Grafana 只部署到监控服务器。

**涉及的知识点**：`group_names` 魔法变量、`when` 条件控制部署范围、Jinja2 模板自动生成 Prometheus 抓取配置

### 5.1 架构设计

```
所有服务器（all）：
  └── Node Exporter（:9100）       暴露本机系统指标

仅 monitoring 组：
  ├── Prometheus（:9090）          定时抓取所有 Node Exporter
  └── Grafana（:3000）             可视化仪表盘，自动关联 Prometheus
```

用一个 Role 同时处理两种角色，通过 `when: '"monitoring" in group_names'` 控制哪些任务只在监控服务器执行，避免创建多个 Role。

---

### 5.2 创建 Role

```bash
ansible-galaxy role init roles/monitoring
```

---

### 5.3 defaults/main.yml——默认变量

```yaml
# roles/monitoring/defaults/main.yml
---
# Node Exporter
node_exporter_version: "1.7.0"
node_exporter_arch: "linux-amd64"
node_exporter_filename: "node_exporter-{{ node_exporter_version }}.{{ node_exporter_arch }}"
node_exporter_download_url: "https://github.com/prometheus/node_exporter/releases/download/v{{ node_exporter_version }}/{{ node_exporter_filename }}.tar.gz"
node_exporter_install_dir: /opt
node_exporter_bin: /usr/local/bin/node_exporter
node_exporter_port: 9100
node_exporter_user: node_exporter
node_exporter_web_listen: "0.0.0.0:{{ node_exporter_port }}"

# Prometheus
prometheus_version: "2.51.0"
prometheus_arch: "linux-amd64"
prometheus_filename: "prometheus-{{ prometheus_version }}.{{ prometheus_arch }}"
prometheus_download_url: "https://github.com/prometheus/prometheus/releases/download/v{{ prometheus_version }}/{{ prometheus_filename }}.tar.gz"
prometheus_install_dir: /opt
prometheus_bin: /usr/local/bin/prometheus
prometheus_config_dir: /etc/prometheus
prometheus_data_dir: /var/lib/prometheus
prometheus_port: 9090
prometheus_user: prometheus
prometheus_scrape_interval: 15s
prometheus_evaluation_interval: 15s

# Grafana
grafana_port: 3000
grafana_admin_user: admin
grafana_admin_password: "{{ vault_grafana_admin_password }}"  # 引用 Vault
grafana_data_dir: /var/lib/grafana
```

---

### 5.4 templates/node_exporter.service.j2——systemd 服务模板

```jinja2
# roles/monitoring/templates/node_exporter.service.j2
# 由 Ansible 自动生成，请勿手动修改！
# 生成时间：{{ ansible_date_time.date }}
# 目标主机：{{ inventory_hostname }}

[Unit]
Description=Node Exporter - Prometheus 监控指标采集器
Documentation=https://github.com/prometheus/node_exporter
After=network.target

[Service]
Type=simple
User={{ node_exporter_user }}
Group={{ node_exporter_user }}

ExecStart={{ node_exporter_bin }} \
    --web.listen-address={{ node_exporter_web_listen }} \
    --collector.systemd \
    --collector.processes

Restart=on-failure
RestartSec=5s

# 安全加固
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```

---

### 5.5 templates/prometheus.yml.j2——自动发现抓取目标

这个模板展示了 Jinja2 最强大的功能：**遍历 inventory 里的所有主机，自动生成 Prometheus 抓取配置**。新增服务器后重新执行 playbook，抓取目标自动更新，无需手动修改配置。

```jinja2
# roles/monitoring/templates/prometheus.yml.j2
global:
  scrape_interval:     {{ prometheus_scrape_interval }}
  evaluation_interval: {{ prometheus_evaluation_interval }}

scrape_configs:

  # Prometheus 自身监控
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:{{ prometheus_port }}']

  # 自动遍历 inventory 所有主机，生成 Node Exporter 抓取列表
  - job_name: 'node_exporter'
    static_configs:
{% for host in groups['all'] %}
{% if hostvars[host]['ansible_host'] is defined %}
      - targets: ['{{ hostvars[host]['ansible_host'] }}:{{ node_exporter_port }}']
        labels:
          instance: '{{ host }}'
          role: '{{ hostvars[host]['role'] | default('unknown') }}'
{% endif %}
{% endfor %}
```

**生成效果**（3台服务器自动填入）：

```yaml
- job_name: 'node_exporter'
  static_configs:
    - targets: ['10.0.0.1:9100']
      labels:
        instance: 'server-82'
        role: 'MySQL主库'
    - targets: ['10.0.0.2:9100']
      labels:
        instance: 'server-49'
        role: '应用服务器'
    - targets: ['10.0.0.3:9100']
      labels:
        instance: 'server-local'
        role: '监控服务器'
```

---

### 5.6 tasks/main.yml——主任务（关键片段）

```yaml
# roles/monitoring/tasks/main.yml（关键片段）
---

# ===== 第一部分：Node Exporter（所有服务器）=====

- name: 创建 node_exporter 系统用户
  user:
    name: "{{ node_exporter_user }}"
    shell: /sbin/nologin      # 不允许登录，安全
    system: yes
    create_home: no
    state: present

# 幂等保护：先检查是否已安装，已装则跳过下载和解压
- name: 检查 node_exporter 是否已安装
  stat:
    path: "{{ node_exporter_bin }}"
  register: node_exporter_binary

- name: 下载 Node Exporter {{ node_exporter_version }}
  get_url:
    url: "{{ node_exporter_download_url }}"
    dest: "/tmp/{{ node_exporter_filename }}.tar.gz"
    timeout: 60
  when: not node_exporter_binary.stat.exists   # 未安装才下载

- name: 解压 Node Exporter
  unarchive:
    src: "/tmp/{{ node_exporter_filename }}.tar.gz"
    dest: "{{ node_exporter_install_dir }}"
    remote_src: yes            # 文件在远程机器上
    owner: "{{ node_exporter_user }}"
    group: "{{ node_exporter_user }}"
  when: not node_exporter_binary.stat.exists

- name: 创建软链接（方便后续升级版本）
  file:
    src: "{{ node_exporter_install_dir }}/{{ node_exporter_filename }}/node_exporter"
    dest: "{{ node_exporter_bin }}"
    state: link
    force: yes

- name: 部署 systemd 服务配置
  template:
    src: node_exporter.service.j2
    dest: /etc/systemd/system/node_exporter.service
    mode: '0644'
  notify: 重载并重启 node_exporter

- name: 启动 node_exporter 并设置开机自启
  systemd:
    name: node_exporter
    state: started
    enabled: yes
    daemon_reload: yes

- name: 开放防火墙 {{ node_exporter_port }} 端口
  firewalld:
    port: "{{ node_exporter_port }}/tcp"
    permanent: yes
    state: enabled
    immediate: yes
  notify: 重载防火墙

- name: 验证 metrics 接口
  uri:
    url: "http://localhost:{{ node_exporter_port }}/metrics"
    status_code: 200

# ===== 第二部分：Prometheus（仅 monitoring 组）=====
# 用 when: '"monitoring" in group_names 控制只在监控服务器执行

- name: 创建 prometheus 用户
  user:
    name: "{{ prometheus_user }}"
    shell: /sbin/nologin
    system: yes
    create_home: no
    state: present
  when: '"monitoring" in group_names'

- name: 部署 Prometheus 配置文件
  template:
    src: prometheus.yml.j2           # 自动生成所有主机的抓取配置
    dest: "{{ prometheus_config_dir }}/prometheus.yml"
    backup: yes
  when: '"monitoring" in group_names'
  notify: 重载 Prometheus 配置

- name: 启动 Prometheus
  systemd:
    name: prometheus
    state: started
    enabled: yes
    daemon_reload: yes
  when: '"monitoring" in group_names'

# ===== 第三部分：Grafana（仅 monitoring 组）=====

- name: 添加 Grafana GPG 密钥
  shell: |
    wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | \
    tee /usr/share/keyrings/grafana.gpg > /dev/null
  args:
    creates: /usr/share/keyrings/grafana.gpg    # 文件存在就跳过
  when:
    - '"monitoring" in group_names'
    - ansible_os_family == "Debian"

- name: 安装 Grafana
  apt:
    name: grafana
    state: present
    update_cache: yes
  when:
    - '"monitoring" in group_names'
    - ansible_os_family == "Debian"

- name: 配置 Grafana admin 密码（来自 Vault）
  lineinfile:
    path: /etc/grafana/grafana.ini
    regexp: '^;?admin_password\s*='
    line: "admin_password = {{ grafana_admin_password }}"
  when: '"monitoring" in group_names'
  no_log: true
  notify: 重启 Grafana 服务

- name: 部署数据源配置（自动关联 Prometheus）
  template:
    src: grafana_datasource.yml.j2
    dest: /etc/grafana/provisioning/datasources/prometheus.yml
  when: '"monitoring" in group_names'
  notify: 重启 Grafana 服务

- name: 启动 Grafana
  systemd:
    name: grafana-server
    state: started
    enabled: yes
  when: '"monitoring" in group_names'

- name: 验证 Grafana 接口
  uri:
    url: "http://localhost:{{ grafana_port }}/api/health"
    status_code: 200
  when: '"monitoring" in group_names'
```

---

### 5.7 handlers/main.yml

```yaml
# roles/monitoring/handlers/main.yml
---
- name: 重载并重启 node_exporter
  systemd:
    name: node_exporter
    state: restarted
    daemon_reload: yes

- name: 重载 Prometheus 配置
  uri:
    url: "http://localhost:9090/-/reload"
    method: POST               # Prometheus 支持热重载，不用重启进程
    status_code: 200
  ignore_errors: yes

- name: 重启 Prometheus 服务
  systemd:
    name: prometheus
    state: restarted
    daemon_reload: yes

- name: 重启 Grafana 服务
  systemd:
    name: grafana-server
    state: restarted

- name: 重载防火墙
  systemd:
    name: firewalld
    state: reloaded
```

---

### 5.8 执行 monitoring Role

```bash
# playbooks/setup-monitoring.yml
---
- name: 部署监控组件
  hosts: all         # Node Exporter 全部服务器
  become: yes
  roles:
    - role: monitoring
  # Prometheus + Grafana 在 tasks 里用 when 控制，只在 monitoring 组执行
```

```bash
ansible-playbook playbooks/setup-monitoring.yml
```

**验证**：

```bash
# 验证 Node Exporter（任意服务器）
curl http://localhost:9100/metrics | head -5

# 验证 Prometheus（监控服务器）
curl http://localhost:9090/-/healthy

# 在浏览器访问 Grafana
http://10.0.0.3:3000
# 账号：admin
# 密码：Vault 里配置的 vault_grafana_admin_password
```

---

## 六、Vault——敏感信息加密

三个 Role 里都用到了密码变量（MySQL root 密码、复制密码、Grafana 密码），这些不能明文写在文件里。使用 Ansible Vault 加密后，**文件本身可以安全上传到 GitHub**。

### 6.1 创建并加密 vault.yml

```bash
mkdir -p group_vars/all

# 创建加密文件（会打开编辑器，输入内容后保存退出）
ansible-vault create group_vars/all/vault.yml
```

输入以下内容：

```yaml
---
vault_mysql_root_password: "你的MySQL_root密码"
vault_mysql_repl_password: "你的主从复制密码"
vault_grafana_admin_password: "你的Grafana管理员密码"
```

### 6.2 创建本地密码文件

```bash
# 创建 Vault 密码文件（此文件绝对不能上传 GitHub！）
echo "你的Vault主密码" > .vault_pass
chmod 600 .vault_pass
```

在 `ansible.cfg` 里配置自动读取：

```ini
[defaults]
vault_password_file = .vault_pass   # 执行时自动解密，不用每次手动输入
```

在 `.gitignore` 里屏蔽：

```gitignore
.vault_pass       # 绝对不能上传
*.vault_pass
```

### 6.3 常用命令

```bash
# 查看加密文件内容
ansible-vault view group_vars/all/vault.yml

# 编辑加密文件
ansible-vault edit group_vars/all/vault.yml

# 重新加密（更换密码）
ansible-vault rekey group_vars/all/vault.yml
```

### 6.4 变量引用方式

在 `defaults/main.yml` 里引用 Vault 变量，而不是直接写密码：

```yaml
# roles/mysql/defaults/main.yml
mysql_root_password: "{{ vault_mysql_root_password }}"  # 引用，不明文
mysql_repl_password: "{{ vault_mysql_repl_password }}"
```

Ansible 执行时自动解密 vault.yml → 填入变量 → 传递给任务，全程不暴露明文。

### 6.5 哪些文件能上传 GitHub

| 文件 | 能否上传 | 原因 |
|------|:-------:|------|
| `group_vars/all/vault.yml` | ✅ | 内容已 AES-256 加密 |
| `group_vars/all/vars.yml` | ✅ | 无敏感信息 |
| `host_vars/*.yml` | ✅ | 无敏感信息 |
| `.vault_pass` | ❌ | 这是解密的钥匙！ |

---

## 七、完整执行流程

```bash
cd ~/ansible-playbooks

# 第一步：测试连通性
ansible all -m ping

# 第二步：基础配置（所有服务器）
ansible-playbook playbooks/setup-base.yml

# 第三步：MySQL 部署（先主库后从库）
ansible-playbook playbooks/setup-mysql.yml --limit server-82   # 主库
ansible-playbook playbooks/setup-mysql.yml --limit db-slave    # 从库（有时）

# 第四步：监控部署
ansible-playbook playbooks/setup-monitoring.yml

# 验证全部服务
ansible all -m shell -a "systemctl is-active node_exporter"
ansible monitoring -m shell -a "systemctl is-active prometheus grafana-server"
```

---

## 八、知识点串联总结

本次实践把之前学过的所有知识点都用上了，下面梳理一下每个知识点在哪里用到：

| 知识点 | 在哪里用 | 具体体现 |
|--------|---------|---------|
| **变量（defaults）** | 三个 Role | `mysql_port`、`node_exporter_version` 等可覆盖变量 |
| **变量（host_vars）** | mysql Role | `server_role`、`mysql_server_id` 区分主从 |
| **Vault 加密变量** | mysql/monitoring Role | 密码通过 `{{ vault_* }}` 引用，不明文写 |
| **Jinja2 模板** | mysql/monitoring Role | `my.cnf.j2` 根据 `server_role` 生成不同配置 |
| **Jinja2 循环** | prometheus.yml.j2 | `for host in groups['all']` 自动生成抓取配置 |
| **条件判断（when）** | 三个 Role | 系统判断、组判断、register 结果判断 |
| **循环（loop）** | base Role | 批量写入 NTP 服务器、批量安装工具包 |
| **Handler** | 三个 Role | 配置变化时才重启服务，避免不必要的中断 |
| **register + set_fact** | mysql Role | 检查复制状态，用 `replication_running` 保护幂等 |
| **no_log** | mysql Role | 涉及密码的任务不打印日志 |
| **魔法变量** | 三个 Role | `inventory_hostname`、`group_names`、`ansible_os_family` |
| **幂等性** | 三个 Role | 重复执行不产生副作用，`changed=0` 是成功的标志 |

### 一句话总结

> Role 是 Ansible 的"乐高积木"，把变量、模板、Handler、循环、条件等所有零件按功能打包成一个可复用的模块。本次实践的三个 Role——`base`（环境初始化）、`mysql`（数据库主从）、`monitoring`（监控体系）——组合在一起，就实现了从零到完整运维环境的全自动化部署。
