---
name: xugu-dev-guide
description: 虚谷数据库(XuguDB)开发避坑指南。编写虚谷 SQL/DDL、把 MySQL 脚本迁移到虚谷、配置虚谷数据源/连接、用 JeecgBoot/MyBatis-Plus 操作虚谷、排查虚谷语法报错时使用。避免直接套用 MySQL 语法踩坑。标注 [实测]=本项目已验证 / [文档]=虚谷官方文档,未全部实测。
---

# 虚谷数据库(XuguDB)开发避坑指南

虚谷语法**接近 Oracle**,不是 MySQL。MySQL 习惯直接写会大量报错。本指南是本项目把 JeecgBoot(133 张表 + 7400+ 数据)适配到虚谷 v12.10.8 过程中**实测踩平的坑**。

## 何时用本指南
- 写任何要在虚谷上跑的 SQL / DDL / DML
- 把 MySQL 建表/数据脚本迁移到虚谷
- 配置虚谷 JDBC 数据源、MyBatis-Plus、JeecgBoot 数据库
- 虚谷报 `E19132 语法错误` / `E19260 期待符号` / `E5021 表或视图不存在` / `E19230 值错误` 时排查

---

## 0. 覆盖范围与未验证项(诚实边界)

本指南是**迁移/接入向**的实测避坑,非虚谷完整手册。标 [实测] 的为本机真机验证,标 [文档] 的为官方文档/设计建议(未逐一实测)。

**✅ 已本机实测(v12.10.8 单机 SYSDBA)**:连接/数据源 · MySQL→虚谷 DDL 转换 · 28 种数据类型(26 通过) · 10 个错误码 · 24 个常用函数 · 基础对象(表/索引/视图/序列/外键) · **存储过程/函数/触发器(PL/SQL 风格)** · **事务(`@Transactional`/隔离级别/行锁)** · **复杂查询(窗口/分析函数、CTE、`CONNECT BY`)** · **用户/角色/权限/schema 隔离** · JeecgBoot/MP 适配 · `getDatabaseProductName` 识别。

**⚠️ 未实测 / 未覆盖 / 已知限制(用前留意)**:
- 高并发死锁检测 / 长事务(隔离级别、行锁、回滚已实测;死锁场景未压测)
- 多表 JOIN 执行计划 / 大数据量分页性能
- **JeecgBoot Online 动态建表 `doDbSynch` 不支持虚谷**[已端到端实测,结论确定]:真根因是 `jeecg-online` 组件(jar 级、混淆)硬编码不认虚谷,`doDbSynch` 静默跳过建表;`DbTypeUtils` 补丁实测证明够不着。规避:手动建表+指向配置(见第 2 节)。已从"待验证盲区"转为"已确认限制+规避方案"
- JimuReport 复杂报表/图表/导出(仅验证过基础渲染)
- 其他虚谷版本(全部基于 v12.10.8;schema 隔离、非超管权限已实测)

> 遇上述场景以官方文档(第 15 节 URL)为准;实测后回填本指南,逐步收敛盲区。

---

## 1. 连接配置 [实测]

```yaml
# application.yml (单数据源 或 dynamic-datasource 的 master)
driver-class-name: com.xugu.cloudjdbc.Driver        # 注意是 cloudjdbc 不是 xugudb
url: jdbc:xugu://127.0.0.1:5138/SYSTEM?time_zone=Asia/Shanghai
username: SYSDBA
password: SYSDBA
```

| 项 | 值 | 坑 |
|---|---|---|
| 驱动类 | `com.xugu.cloudjdbc.Driver` | 不是 com.xugudb.* |
| 默认端口 | **5138** | 不是 MySQL 3306 / Oracle 1521 |
| 默认账号 | `SYSDBA / SYSDBA` | 与达梦一致 |
| 默认库 | `SYSTEM` | Oracle 风格内置库 |
| Maven 坐标 | `com.xugudb:xugu-jdbc:12.3.4` | Maven Central + 阿里云镜像可拉 |
| 产品名(getDatabaseProductName) | `XuguDB` →toUpperCase→ `XUGUDB`[实测] | 驱动名 `XuguDB JDBC Driver` v12.3.4;JeecgBoot 按产品名识别 DB 类型要匹配 "XUGU" |

---

## 2. MyBatis-Plus / JeecgBoot 适配 [实测]

- **MyBatis-Plus 原生支持**:`DbType.XU_GU`(MP 3.5.3.2+)。分页插件直接 `new PaginationInnerInterceptor(DbType.XU_GU)`,URL `jdbc:xugu://` 也能被 `JdbcUtils.getDbType` 自动识别。**分页/Wrapper/逻辑删除/自动填充零适配。**
- **主键策略**:用 `IdType.ASSIGN_ID`(雪花算法),**不要依赖数据库自增**(虚谷无 AUTO_INCREMENT,要序列)。这样同一套代码对 MySQL/虚谷/达梦/PG 通用。
- **补丁① — 识别 DB 类型(基础 CRUD/动态查询)**[实测]:`CommonUtils.getDatabaseTypeByDataSource` 按 `getDatabaseProductName().toUpperCase()` 判断,虚谷返回 `XuguDB`→`XUGUDB`(实测),不含已知关键词 → 落 else "不识别" → DB_TYPE 空 → 动态 SQL(QueryGenerator/SqlConcatUtil)全乱。**补丁**:ORACLE 分支加 `|| dbType.indexOf("XUGU")>=0`。这一行让**基础 CRUD / 动态查询 SQL** 全部正常(本项目 133 表 + 19 模块实测)。
- **Online 动态建表 `doDbSynch` 不支持虚谷**[已端到端实测 v3.9.2,结论确定]:实测——`doDbSynch` 返回"同步成功"但**物理表不建**,真相是**双层**:① 外层 `onl_cgform_head.is_db_synch='Y'` 会让同步直接跳过(需先改 `'N'` 才真建表);② 改 N 后建表器真动手,但报错 **`[xugudb]不支持`**(日志 `online.config.c.d`)。真根因在 **`jeecg-online-3.9.2-beta.jar`**(独立、混淆组件):其建表器用 `getDatabaseProductName()`="XuguDB"/"xugudb" 判断库类型,而**整个 jar 内无任何 "xugu" 支持**,识别失败 → 跳过建表、接口仍报成功。⚠️ **改 `DbTypeUtils` 加 `XU_GU` 对此无效**(实测验证)——建表器在调 `DbTypeUtils` 之前,自己那套产品名→库类型识别就先挂了。**规避**:① 在虚谷手动 `CREATE TABLE` 建好物理表,再让 Online 表单配置指向它(跳过 `doDbSynch` 自动建表)——本项目 133 表正是手动转换建的,可行;② 反编译 jeecg-online jar 补虚谷分支(重,不推荐);③ 等官方 online 组件支持虚谷。
- **顺带修正(非 doDbSynch 解法)**:`DbTypeUtils`(`org.jeecg.common.util.dynamic.db`)把 `xugu` 方言错配成 `HSQLDialect`、`dbTypeIsOracle()` 不含 `XU_GU`(致 `getDbTypeString` 返回 MySQL)。改成 `OracleDialect` + 加 `XU_GU` 让**动态查询/方言**对虚谷更正确,但**实测对 `doDbSynch` 无帮助**(根因在 online jar)。本项目已保留此修正。

---

## 3. 启动 / 客户端工具 [实测]

裸机起虚谷服务端:
```bash
# 关键:必须设 locale,否则 "Fatal error: could not adopt locale for LC_COLLATE"
LANG=C.UTF-8 LC_ALL=C.UTF-8 LC_COLLATE=C ./xugu_linux_x86_64_xxxxx --child
# 监听 5138,无需单独 init,默认账号 SYSDBA/SYSDBA,默认库 SYSTEM
```

xgconsole 命令行(参数与 MySQL 客户端不同):
```bash
# 注意:-s ssl模式  -P 端口  -h 主机  -d 库  -u 用户  -p 密码
./xgconsole -s nssl -P 5138 -h 127.0.0.1 -d SYSTEM -u SYSDBA -p SYSDBA
# 跑脚本: cat x.sql | ./xgconsole -s nssl -P 5138 ...
# 需 export LD_LIBRARY_PATH=$PWD:$LD_LIBRARY_PATH
```

---

## 4. DDL:MySQL → 虚谷 转换规则 [实测]

把 MySQL 建表语句改成虚谷,逐条处理(本项目 convert 脚本验证过 133 张表):

| MySQL 写法 | 虚谷 | 说明 |
|---|---|---|
| `` `col` `` 反引号 | 删除 | 虚谷不支持反引号标识符 |
| `CHARACTER SET utf8 COLLATE xxx` | 删除 | 列级/表级都删 |
| `ENGINE=InnoDB ... ROW_FORMAT=DYNAMIC` | 删除 | 表尾选项整段删,只留 `);` |
| 列级 `COMMENT '...'` | 删除 | 虚谷不支持列内联 COMMENT |
| 表级 `COMMENT='...'` | 删除 | |
| `int(11)` / `int(10)` | `INT` | **带长度会报语法错** |
| `tinyint(1)` / `tinyint(N)` | `TINYINT`(去长度) | 虚谷**原生支持 TINYINT**,删长度即可;转 SMALLINT 也兼容 |
| `bigint(20)` | `BIGINT` | |
| `datetime` | `TIMESTAMP` | |
| `text` / `longtext` / `mediumtext` | `CLOB` | |
| `blob` / `longblob` | `BLOB` | |
| `json` | `JSON`(原生) 或 `CLOB` | 虚谷**有原生 JSON 类型**(实测建表通过);迁移转 CLOB 存 json 串也可,实体映射 String 更通用 |
| `double(10,2)` / `float(10,2)` | `NUMERIC(10,2)` | **DOUBLE 不能带 (p,s)** |
| `double` / `float`(无精度) | `DOUBLE PRECISION` | |
| `AUTO_INCREMENT` | 删除 | 改用序列或雪花 ID |
| `UNSIGNED` / `ZEROFILL` | 删除 | MySQL 专有,虚谷不认 |
| `USING BTREE` / `USING HASH` | 删除 | |
| `ON UPDATE CURRENT_TIMESTAMP` | 删除 | 虚谷不支持该列修饰 |

### 4.1 内联索引必须拆出来 [实测]
MySQL 允许 `CREATE TABLE` 内写 `INDEX/KEY name(col)`,虚谷(Oracle 风格)**不允许**,必须独立建:
```sql
-- MySQL: 表内 INDEX idx_status(status)
-- 虚谷: 表定义里删掉,改成独立语句
CREATE INDEX tablename_idx_status ON tablename (status);
```
**E12008「已存在同名索引」的真相**[实测 v12.10.8,纠正旧说法]:索引名**不是全局唯一**——不同表可建同名索引(实测 `idx_status` 在两张表上都建成功)。E12008 只在**同一张表内**触发,两种情形:① 同表内索引名重复;② 同表内对同一列重复建索引(报"已存在同名或**相同定义**的索引")。所以**跨表同名无需改**;真正要避免的是同表内对同一列重复建索引。加表名前缀是利于识别归属的好习惯,但**不是为了避免跨表冲突**(那个冲突不存在)。

### 4.2 外键删掉 [实测]
`FOREIGN KEY ... REFERENCES` 在 CREATE TABLE 内,若被引用表排在后面(按字母序建表)会报"表不存在"。**JeecgBoot 官方转库文档也建议去外键**,迁移后按需手工补。quartz 等表靠应用层维护,不需 DB 外键。

---

## 5. 数据类型速查 [实测]

| 用途 | 虚谷类型 |
|---|---|
| 整数 | `INT` / `BIGINT` / `SMALLINT` |
| 小数/金额 | `NUMERIC(p,s)` |
| 浮点 | `DOUBLE PRECISION` |
| 字符串 | `VARCHAR(n)` |
| 大文本 | `CLOB` |
| 二进制 | `BLOB` |
| 时间 | `TIMESTAMP`(默认值可用 `DEFAULT CURRENT_TIMESTAMP`) |

---

## 6. 标识符大小写 & 保留字 [实测]

- **无引号标识符自动转大写**:`create table house` 实际存为 `HOUSE`;查询 `select * from house` 也转大写匹配。建表/查询保持一致即可,但**跨大小写敏感场景**(双引号包裹时保留原样)要小心。
- 系统视图用 Oracle 风格:`USER_TABLES`(当前用户表)、`ALL_TABLES`、`SELECT TABLE_NAME FROM USER_TABLES`。
- **保留字做列名要双引号**:已知 `comment` 是保留字(`select comment from t` 报 `unexpected COMMENT`)。建表 `"comment" CLOB`。其他保留字撞上同样处理。

---

## 7. DML / 查询差异 [实测]

- **INSERT**:删反引号;MySQL 的 `\'` 转义改成标准 SQL 的 `''`;datetime 字面量 `'2019-04-22 18:01:35'` 可直接插 TIMESTAMP 列(隐式转换);中文 UTF-8 正常。
- **时间值为空**[实测 v12.10.8]:`'0000-00-00'`、`'0000-00-00 00:00:00'`、非法时间串插 TIMESTAMP 列报 `E19230 时间值常数错误`,要改 `NULL`。**空串 `''` 例外**:虚谷自动把它转成 `NULL` 存入(不报错);但迁移时建议仍显式写 `NULL` 更清晰。
- **DUAL 表**:支持 `SELECT 1 FROM DUAL`(Oracle 风格)。
- **分页**:MyBatis-Plus `DbType.XU_GU` 自动处理,手写分页用虚谷方言(避免直接写 MySQL `LIMIT n,m`)。
- **函数**:虚谷 **MySQL+Oracle 双风格兼容**——`IFNULL`/`NVL`、`CONCAT`/`||`、`NOW`/`SYSDATE`、`DATE_FORMAT`/`TO_CHAR` 都能用,从 MySQL 迁移大多**不用转**(详见第 14 节实测对照)。[✅实测]
- **事务**[实测 v12.10.8]:JDBC 默认 `autoCommit=true`,但 **Spring `@Transactional` 正常工作**——JDBC 探针实测 `setAutoCommit(false)` 后 `rollback()` 有效回滚、`commit()` 正常。⚠️ 坑:**xgconsole 命令行默认 autocommit,手动 `ROLLBACK` 撤不掉**(每条 DML 已自动提交),命令行验事务要先关 autocommit。`SELECT ... FOR UPDATE` 行锁支持(实测:A 持锁未提交、B 抢同行被阻塞等待,写-写互斥)。**隔离级别**[实测]:默认 `READ_COMMITTED`,只支持 `READ_COMMITTED` 和 `SERIALIZABLE`,**不支持** `READ_UNCOMMITTED`/`REPEATABLE_READ`(与 Oracle 一致)。
- **复杂查询**[实测 v12.10.8]:✅ 窗口函数(`ROW_NUMBER`/`RANK`/`OVER PARTITION BY`)、分析函数(`LAG`/`LEAD`/`SUM OVER`)、普通 CTE(`WITH`) 都支持。❌ **递归 CTE 不支持**(`WITH RECURSIVE` 报 E19132、自引用 `WITH` 报 E5021)——递归/层次查询改用 Oracle 风格 **`CONNECT BY`**(`SELECT ... CONNECT BY LEVEL <= n` 实测可用)。

---

## 8. 虚谷特有 DDL(写新表时可用)[实测 v12.10.8:下列分区/副本语法本机建表通过]

虚谷支持分区/副本等扩展语法(非迁移必需,新建高级表时参考官方文档):
```sql
CREATE TABLE house (
  id INTEGER NOT NULL,
  name VARCHAR NOT NULL
)
PARTITION BY HASH(id) PARTITIONS 10   -- 内置分区
PCTFREE 99                            -- Oracle 风格
COPY NUMBER 1                         -- 虚谷特有:副本数
ZONE BY LOCAL;                        -- 虚谷特有:分区策略
```
序列(替代 AUTO_INCREMENT):`CREATE SEQUENCE seq_name; ... seq_name.NEXTVAL`。

---

## 9. 报错速查 [实测]

| 错误码 | 典型原因 | 解法 |
|---|---|---|
| `E19132 语法错误` + `unexpected CHARACTER` | 列上有 `CHARACTER SET` | 删字符集子句 |
| `E19260 unexpected INDEX` | CREATE TABLE 内联索引 | 拆成独立 CREATE INDEX |
| `E19260 unexpected '('` | `int(11)`/`double(10,2)` | int 去长度、double→NUMERIC |
| `E19260 unexpected COMMENT` | 列名是保留字 comment | 列名加双引号 |
| `E19260 unexpected IDENT` | `UNSIGNED ZEROFILL` 等残留 | 删 MySQL 专有修饰 |
| `E12008 已存在同名或相同定义的索引` | **同一表内**索引名重复,或同表对同一列重复建索引 | 查同表内是否重复(**跨表同名不冲突**,无需加前缀去躲) |
| `E5021 表或视图不存在` | 外键引用未建表 / 表名大小写 | 删外键 / 用大写表名 |
| `E19230 col值错误 时间值常数` | `'0000-00-00'`/非法时间串插 TIMESTAMP(注:空串`''`不报错,自动转 NULL) | 改 NULL |
| `E18012 权限不够` | 非超管用户访问无授权对象 | `GRANT` 对象/系统权限(见第 11 节) |
| `E10012 过程或函数不存在` | PL/SQL 块没用 `/` 结尾→静默没建成,调用才报 | 块末加单独一行 `/`(见第 11 节) |
| `E10049 字段/函数不存在` | 点式 `seq.CURRVAL`、错列名 | `CURRVAL('seq')` 函数式;核对列名 |

---

## 10. 数据类型完整映射(虚谷 ↔ 标准SQL ↔ Java)[文档·官方 + 实测 v12.10.8:26/28 类型本机建表通过]

JDBC/MyBatis 实体类型对应(官方权威表):

| 虚谷类型 | 标准SQL | Java |
|---|---|---|
| BOOLEAN | BOOLEAN | Boolean |
| TINYINT | TINYINT | Byte |
| SMALLINT | SMALLINT | Short |
| INTEGER | INTEGER | Integer |
| BIGINT | BIGINT | Long |
| FLOAT | FLOAT | Float |
| DOUBLE | DOUBLE | Double |
| NUMERIC | NUMERIC/DECIMAL | BigDecimal |
| CHAR / NCHAR | CHAR | String |
| VARCHAR / VARCHAR2 / NVARCHAR2 | VARCHAR | String |
| CLOB / NCLOB | CLOB | Clob/String |
| BLOB | BLOB | Blob |
| BINARY | BINARY(n)✓ (⚠️`VARBINARY` 报 E19132,不支持) | byte[] |
| DATE | DATE | Date |
| TIME | TIME | Time |
| TIMESTAMP | TIMESTAMP | Timestamp |
| JSON | JSON | String |
| XML | XML | String |
| BIT / VARBIT | BIT | Byte |
| ARRAY | 须带元素类型:`INT ARRAY`/`INT[]`(⚠️裸 `ARRAY` 报 E19132) | Array |

> 选型建议[文档]:整数按范围选 TINYINT/SMALLINT/INTEGER/BIGINT;小数/金额一律 `NUMERIC`(不用 FLOAT/DOUBLE,防精度丢失);字符串 `VARCHAR(n)`;时间 `TIMESTAMP`;能 `NOT NULL` 就别用 NULL(影响索引)。

---

## 11. 对象语法速查(写新对象时)[文档·官方,部分已实测]

### 序列(替代 MySQL AUTO_INCREMENT)
```sql
CREATE SEQUENCE seq_test MINVALUE 1 MAXVALUE 1000 START WITH 100 INCREMENT BY 1;
SELECT seq_test.NEXTVAL FROM DUAL;     -- 取下一值:NEXTVAL 用【点式】 seq.NEXTVAL
SELECT CURRVAL('seq_test') FROM DUAL;  -- 取当前会话值:CURRVAL 只能【函数式】 CURRVAL('名')
-- [实测 v12.10.8] 不对称:点式 seq.CURRVAL 报 E10049;未先 NEXTVAL 直接 CURRVAL 报 E7019
```

### 索引
```sql
CREATE UNIQUE INDEX idx_u ON tab (col);              -- 唯一索引
CREATE INDEX IF NOT EXISTS idx_x ON tab (col);       -- 存在不报错
ALTER INDEX tab.idx_x RENAME TO idx_y;               -- 改名要带 表名.索引名
DROP INDEX tab.idx_x;                                 -- [实测] DROP 也要带 表名.,否则 E5035
-- [实测 v12.10.8] 索引名【跨表可同名】;E12008 仅在同表内名字重复或同列重复建索引时触发
```

### 约束(5 类)
```sql
-- 主键 PRIMARY KEY / 唯一 UNIQUE / 检查 CHECK / 非空 NOT NULL / 外键 FOREIGN KEY
-- 列内联外键:
CREATE TABLE child (id INT FOREIGN KEY REFERENCES parent(id));
-- 复合外键 + 反向规则:
CREATE TABLE child (id INT, name VARCHAR,
  CONSTRAINT fk_1 FOREIGN KEY (id,name) REFERENCES parent(id,name) MATCH FULL ON UPDATE SET NULL);
-- [实测] 从 MySQL 迁移时外键建议先删,迁移后手工补(建表顺序/字母序会撞"表不存在")
```

### 视图
```sql
CREATE VIEW v_student (id, name) AS SELECT st_no, st_name FROM student_tab;
ALTER VIEW v_student RECOMPILE;   -- 基表变更后视图失效(VALID=F),重编译恢复
```

### 存储过程 / 函数 / 触发器(Oracle PL/SQL 风格)[实测 v12.10.8]
**⚠️ 最大的坑:PL/SQL 块必须用单独一行 `/` 结束**——块体内含分号(`...; END;`),xgconsole 及多数脚本工具默认拿分号断句,没有 `/` 收尾会【静默失败】(既不建成、也不报错,直到之后调用才报"过程不存在 E10012")。
```sql
-- 存储过程:AS [声明] BEGIN ... END; 再单独一行 /
CREATE OR REPLACE PROCEDURE sp_demo(p_id INT) AS
  v_r INT;                       -- 声明区在 AS 与 BEGIN 之间,变量带分号,实测无碍
BEGIN
  IF p_id > 0 THEN v_r := p_id * 2; ELSE v_r := 0; END IF;
  INSERT INTO t_log(id) VALUES (v_r);
END;
/                                -- ★ 不能省!必须单独一行
CALL sp_demo(5);                 -- 调用:CALL 或 EXEC 均可

-- 函数:RETURN <类型> AS BEGIN RETURN ...; END; + /
CREATE OR REPLACE FUNCTION fn_add(a INT, b INT) RETURN INT AS
BEGIN RETURN a + b; END;
/
SELECT fn_add(3,4) FROM DUAL;    -- 返回 7

-- 触发器:FOR EACH ROW + :NEW/:OLD 访问行;END; + /
CREATE OR REPLACE TRIGGER trg_demo BEFORE INSERT ON t_log FOR EACH ROW
BEGIN :NEW.msg := 'auto'; END;
/
```
实测全部成功:`CALL`/`EXEC` 调存过、`SELECT fn() FROM DUAL` 调函数、`:NEW.col := 值` 在 BEFORE 触发器里改写入值;声明区变量、`IF/END IF`、单行/多行块都 OK,**唯一铁律是 `/` 收尾**。

### 用户 / 角色 / 权限 [实测 v12.10.8]
```sql
CREATE USER app_user IDENTIFIED BY 'Pwd123456';   -- ★ Oracle 式 IDENTIFIED BY,不是 PASSWORD
GRANT CREATE TABLE TO app_user;                    -- 系统权限:CREATE TABLE / CREATE ANY TABLE / DBA 都可授
GRANT SELECT, INSERT ON owner.tab TO app_user;     -- 对象权限:GRANT 权限 ON 表 TO 用户
-- ❌ 不支持 Oracle 的 GRANT CONNECT / GRANT RESOURCE 角色(虚谷角色名不同)
```
- **schema 隔离/权限边界生效**[实测]:普通用户无授权访问他人 schema 的表 → `E18012 权限不够`;授权后可访问。访问他人对象带前缀 `SELECT ... FROM owner.tab`。

### 系统视图(查元数据,Oracle 风格)
`USER_TABLES` / `ALL_TABLES` / `SYS_TABLES` / `SYS_INDEXES` / `SYS_VIEWS` / `SYS_VIEW_COLUMNS` / `ALL_USERS`。查表名 `SELECT TABLE_NAME FROM USER_TABLES`。

---

## 12. 命名规范 [文档]

| 对象 | 格式 | 示例 |
|---|---|---|
| 主键约束 | `pk_<表>` | pk_customer |
| 外键约束 | `fk_<表>_<引用表>` | fk_orders_customer |
| 普通索引 | `idx_<表>_<列>` | idx_order_date |
| 唯一索引 | `uq_<表>_<列>` | uq_user_email |
| 视图 | `v_<名>` | v_active_users |
| 触发器 | `trg_<表>_<动作>` | trg_order_insert |
| 存储过程 | `sp_<动作>_<对象>` | sp_create_order |
| 自定义函数 | `fn_<动作>_<对象>` | fn_calc_discount |

通用:英文小写+下划线、字母开头、**禁用保留字**、不用下划线开头/结尾、不混拼音。

---

## 13. SQL 编写建议 [文档]

- 不用 `SELECT *`,显式列出字段(性能 + 可维护)。
- 访问表加**模式前缀**(`SCHEMA.TABLE`),避免模式切换访问到非预期对象。
- 判空用 `IS NULL` / `IS NOT NULL`,不用 `= NULL`。
- 多表关联**控制在 3 张表以内**;更多用中间临时表。
- DDL/DML 用**事务封装**,必要时回滚。
- 不在 SELECT 输出列里用子查询(改表关联);避免不必要排序;不用全连接(笛卡尔积)。
- 建表/加字段建议带 `COMMENT`;谨慎用强制删除(`DROP ... CASCADE` 会连带删依赖对象)。

---

## 14. 常用函数对照(MySQL/Oracle → 虚谷)[✅ 本机虚谷 v12.10.8 实测]

**核心:虚谷函数同时兼容 MySQL 和 Oracle 两种风格**——从 MySQL 迁移,判空/取时间/格式化函数大多**不用改**。下表全部本机实测(返回值真实):

| 需求 | 虚谷可用写法(实测全部成功) | 返回 |
|---|---|---|
| 判空取默认 | `IFNULL(NULL,'D')` / `NVL(NULL,'D')` / `COALESCE(NULL,'D')` | D(三种都行) |
| 判空带分支 | `NVL2(1,'a','b')` | a |
| 相等转 NULL | `NULLIF(1,1)` | NULL |
| 字符串拼接 | `CONCAT('a','b')` / `` `'a'||'b'` `` | ab(两种都行) |
| 子串 | `SUBSTR('hello',2,3)` | ell |
| 替换 | `REPLACE('axbxc','x','-')` | a-b-c |
| 查找位置 | `INSTR('hello','l')` | 3 |
| 左填充 | `LPAD('5',3,'0')` | 005 |
| 大写/长度/去空格 | `UPPER` / `LENGTH` / `TRIM` | ABC / 5 / x |
| 当前时间 | `NOW()` / `SYSDATE` / `CURRENT_TIMESTAMP` | 时间(三种都行) |
| 格式化·Oracle式 | `TO_CHAR(NOW(),'YYYY-MM-DD')` | 2026-06-04(占位大写 YYYY) |
| 格式化·MySQL式 | `DATE_FORMAT(NOW(),'%Y-%m-%d')` | 2026-06-04(占位 %Y) |
| 字符串转日期 | `TO_DATE('2026-06-04','YYYY-MM-DD')` | 2026-06-04 00:00:00 |
| 月份加减 | `ADD_MONTHS(NOW(),1)` | 下月同日 |
| 提取年 | `EXTRACT(YEAR FROM NOW())` | 2026 |
| 四舍五入 | `ROUND(3.567,1)` | 3.6 |
| 类型转换 | `CAST('123' AS INT)` | 123 |
| 条件分支 | `CASE WHEN 1=1 THEN 'Y' ELSE 'N' END` | Y |

**唯一要注意的差异**:`TO_CHAR` 用 Oracle 占位(`YYYY-MM-DD HH24:MI:SS`),`DATE_FORMAT` 用 MySQL 占位(`%Y-%m-%d %H:%i:%s`),两者别混。

**函数名清单**(官方文档提取——⚠️**仅上方对照表的 24 个为本机实测**;下列是官网列出的函数名,**未逐一实测行为/签名**,用前请查第 15 节 URL 核对,勿想当然):
- **string(80+)**:concat/concat_ws、substr/substring/mid、replace、instr/locate/position、lpad/rpad、ltrim/rtrim/trim/btrim、upper/lower/ucase/lcase、left/right、length/len/lengthb、reverse、initcap、translate、to_char、regexp_like/regexp_replace/regexp_substr/regexp_count/regexp_instr、split_part、starts_with、**pinyin(汉字转拼音!)**、nvl/nvl2
- **date(90+)**:now/sysdate/getdate/curdate/curtime、current_date/current_time/current_timestamp、date_add/date_sub/adddate/subdate、datediff/timediff、date_format/to_char、to_date、extract/date_part、year/month/day/hour/minute/second、last_day/next_day、add_months/months_between、week/quarter、dayofweek/dayofyear/weekday、unix_timestamp/from_unixtime、timestampadd/timestampdiff
- **flow-control(3)**:if、ifnull、nullif  | **comparison**:compare、interval、isnull、num_nonnulls、num_nulls
- **其它类**(aggregate 聚合 / analytic 分析 / mathematical 数学 / json / array / bit / uuid / xml / lob / net / encryption / encoding-decoding / geometric / sequence / system-infos / system-management)见第 15 节 URL 索引

---

## 15. 完整语法手册 URL 索引 [文档]

skill 只收高频避坑;**完整语法(每个语句/函数的 BNF 与全部参数)查官方在线手册**(v12.10.8):

**对象语法**(`https://docs.xugudb.com/content/reference/object/<名>`):
`table/create`、`table/alter`、`table/drop`、`table/partition`、`table/lock`、`table/truncate`、`indexes`、`constraints`、`sequence`、`view`、`procedure`、`trigger`、`function`、`package`、`role`、`user`、`schema`、`synonym`、`job`、`dblink`、`database`、`encryptor`

**函数库**(`https://docs.xugudb.com/content/reference/function/<类>-functions`):
`aggregate`、`analytic`、`array`、`bit`、`comparison`、`date-and-time`、`encoding-decoding`、`encryption`、`flow-control`、`geometric`、`json`、`lob`、`mathematical`、`net`、`sequence`、`string`、`system-infos`、`system-management`、`uncategorized`、`uuid`、`xml`

**错误码**:`https://docs.xugudb.com/content/reference/error-code/e1` … `e19`(按错误码前缀分页)
**数据类型映射**:`https://docs.xugudb.com/content/development/jdbc/data-type-mapping/basic-data-type`
**设计规范**:`https://docs.xugudb.com/content/reference/design-guide/`(命名/对象/SQL 三页)

---

## 权威资料 [文档]
- 官方文档:https://help.xugudb.com / https://docs.xugudb.com
- JDBC:https://help.xugudb.com/content/development/jdbc/install/install
- MyBatis-Plus 集成:https://docs.xugudb.com/content/ecosystem/orm/java/mybatis-plus
- 官方 MP demo:https://gitee.com/XuguDB/xugu-mysplus-demo
- 本项目实测记录:`docs/XUGU-FULL-ADAPTATION.md`、`docs/XUGU-BUSINESS-VERIFY.md`
- MySQL→虚谷 转换脚本:`poc/xugu-server/convert_mysql_to_xugu.py`、`convert_inserts.py`
