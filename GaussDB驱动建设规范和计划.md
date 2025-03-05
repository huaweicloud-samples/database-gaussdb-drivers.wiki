# 总体计划

|语言|驱动名称|对应PostgreSQL驱动|ORM框架|备注|
|----|----|----|----|----|
|JAVA|gaussdb-r2dbc|r2dbc-postgresql|Spring Data R2DBC||
|GO|gaussdb-go|pgx|GORM||
|Python|gaussdb-python|psycopg|Dijango ORM||
|Python|gaussdb-python-async|asyncpg|SqlAlchemy||
|NodeJS|gaussdb-node|node-postgres|TypeORM||
|.NET|gaussdb-donet|npgsql|Entity Framework||

## 第一阶段目标
* 驱动可以连接gaussdb，基本功能正常
* 能够至少支撑一个ORM框架使用该驱动适配

# 命名空间

## JAVA

* 驱动名称: gaussdb-r2dbc
* group-id: com.huaweicloud.gaussdb
* artifactid: gaussdb-r2dbc
* package: com.huaweicloud.gaussdb

## GO

# 重构步骤

## JAVA

* 下载项目，针对PostgreSQL编译和测试通过。
* 重构group-id, artifactid, 重构package
* 针对PostgreSQL编译和测试通过
* 修改认证逻辑
* 针对GaussDB编译和测试通过

# 详细开发任务

## JAVA

## GO

