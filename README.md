# xugu-dev-guide

**虚谷数据库 (XuguDB) 开发避坑指南** —— 一个 Claude Code Skill。

虚谷语法**接近 Oracle、不是 MySQL**,MySQL 习惯直接套用会大量报错。本 skill 是真实 JeecgBoot 项目把 133 张表迁移/适配到虚谷 v12.10.8 过程中**实测踩平的坑**——每一条可证伪的断言都经过真机(JDBC / xgconsole)验证,并标注 `[实测 v12.10.8]` 或 `[文档]`,不夸大、不想当然。

## 覆盖内容

| 模块 | 要点 |
|---|---|
| 连接 / 适配 | 驱动 `com.xugu.cloudjdbc.Driver`、端口 5138、JeecgBoot + MyBatis-Plus 适配补丁 |
| DDL 转换 | MySQL→虚谷 逐条规则、28 种数据类型(26 实测建表通过) |
| DML / 事务 | `@Transactional` 实测有效、隔离级别、行锁、复杂查询(递归 CTE → `CONNECT BY`) |
| 对象语法 | 序列 / 索引 / 约束 / 视图 / 存储过程 / 函数 / 触发器(PL/SQL `/` 结束符坑) / 用户权限 |
| 排错 | 10 个错误码速查、24 个实测函数对照表 |
| 诚实边界 | 第 0 节明确"实测了什么 / 还剩什么需专门环境",不假装无所不包 |

## 几个连主流大模型都会答错、本 skill 实测纠正的点

- **虚谷索引名不是全局唯一**:跨表同名索引不冲突,`E12008` 只在同表内重名 / 同列重复时触发(常被想当然为"全局唯一 + 加前缀")
- **空串 `''` 插 TIMESTAMP 不报错**:自动转 NULL,只有 `'0000-00-00'` / 非法时间串才报 `E19230`
- **虚谷有原生 JSON 类型**:不必硬转 CLOB
- **PL/SQL 块必须用单独一行 `/` 结束**:否则 xgconsole 静默失败(不报错也不建成)
- **JeecgBoot Online 动态建表 `doDbSynch` 不支持虚谷**:`jeecg-online` 组件 jar 级不认虚谷,需手动建表(根因与规避见 SKILL.md 第 2 节)

## 安装 (Claude Code)

把 `SKILL.md` 放到项目的 `.claude/skills/xugu-dev-guide/SKILL.md`,或直接安装打包好的 `xugu-dev-guide.skill`。

## 验证

`evals/evals.json` 含触发与内容测试用例(可配合 skill-creator 的评测脚本回归)。

---

实测环境:XuguDB v12.10.8(单机) · JeecgBoot v3.9.2 · JDK 17 · MyBatis-Plus 3.5.x · xugu-jdbc 12.3.4

> 注:文档中的 `SYSDBA/SYSDBA` 是虚谷公开默认账号,`Pwd123456` 等为语法示例,非真实凭据。
