# SmileX-Python-Database

一个专注于提供高效、灵活且可维护数据库解决方案的独立 Python 模块。本项目旨在通过封装强大的 SQLAlchemy ORM（对象关系映射）与 Alembic 数据库迁移工具，为各类应用提供开箱即用的数据库访问与版本管理能力。

## 特性

- **SQLAlchemy 2.0 完整支持** - 使用最新的 SQLAlchemy 2.0 特性
- **双数据库支持** - 支持 MySQL 和 PostgreSQL
- **同步/异步双模式** - 同时支持同步和异步数据库操作
- **连接池管理** - 内置连接池配置和管理
- **Alembic 迁移** - 自动化的数据库版本管理
- **Pydantic 配置** - 基于 Pydantic 的类型安全配置
- **雪花 ID 生成** - 内置分布式 ID 生成器

## 环境要求

- Python >= 3.13
- MySQL >= 5.7 或 PostgreSQL >= 12

## 环境依赖安装

### 使用 uv 安装（推荐）

```bash
# 安装 uv（如果尚未安装）
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# 安装项目依赖
uv sync
```

## 配置说明

### 环境变量配置

项目支持通过环境变量配置数据库连接，支持以下环境变量：

```bash
# 数据库类型（mysql 或 postgresql）
DATABASE_TYPE=postgresql

# 数据库连接信息
DATABASE_HOST=127.0.0.1
DATABASE_PORT=5432
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=123456
DATABASE_DATABASE=smilex_cloud

# 连接池配置
DATABASE_POOL_SIZE=10
DATABASE_MAX_OVERFLOW=20
DATABASE_POOL_RECYCLE=3600
DATABASE_POOL_TIMEOUT=30
```

### 代码配置

也可以在代码中直接配置：

```python
from database import DatabaseModel

settings = DatabaseModel(
    type="postgresql",
    host="127.0.0.1",
    port=5432,
    username="postgres",
    password="123456",
    database="smilex_cloud",
    pool_size=10,
    max_overflow=20,
)
```

## 如何启动

### 异步模式示例

```python
import asyncio
from sqlalchemy import select
from database import init_async_pool, get_session
from business.sys.user import SysUser

async def async_example():
    settings = DatabaseModel(
        type="postgresql",
        host="127.0.0.1",
        port=5432,
        username="postgres",
        password="123456",
        database="smilex_cloud",
        pool_size=10,
        max_overflow=20,
    )

    await init_async_pool(settings)

    async for session in get_session():
        result = await session.execute(select(SysUser).where(SysUser.id == 1))
        user = result.scalar_one_or_none()
        print(f"User name: {user.username}")

if __name__ == "__main__":
    asyncio.run(async_example())
```

### 同步模式示例

```python
from sqlalchemy import select
from database import SyncDatabaseManager, DatabaseModel
from business.sys.user import SysUser

def sync_example():
    settings = DatabaseModel(
        type="postgresql",
        host="127.0.0.1",
        port=5432,
        username="postgres",
        password="123456",
        database="smilex_cloud",
        mode="sync",
    )

    manager = SyncDatabaseManager()
    manager.init_pool(settings)

    with manager.get_session() as session:
        result = session.execute(select(SysUser).where(SysUser.id == 1))
        user = result.scalar_one_or_none()
        print(f"User name: {user.username}")

if __name__ == "__main__":
    sync_example()
```

## 数据库迁移操作

本项目使用 Alembic 进行数据库迁移管理。

### 配置 Alembic

首先需要配置 `alembic.ini` 文件中的数据库连接 URL。修改 `alembic.ini` 文件中的 `sqlalchemy.url` 行：

```ini
# 将默认的 URL 替换为实际的数据库连接
sqlalchemy.url = postgresql+psycopg2://postgres:123456@127.0.0.1:5432/smilex_cloud
```

或者在 `alembic/env.py` 中动态设置：

```python
from database import DatabaseModel

# 在 env.py 中添加
settings = DatabaseModel(
    type="postgresql",
    host="127.0.0.1",
    port=5432,
    username="postgres",
    password="123456",
    database="smilex_cloud",
)
config.set_main_option("sqlalchemy.url", settings.build_url(async_mode=False))
```

### 初始化迁移（首次使用）

如果项目尚未初始化 Alembic，运行：

```bash
alembic init alembic
```

### 创建迁移文件

自动生成迁移文件：

```bash
# 自动检测模型变化并生成迁移脚本
alembic revision --autogenerate -m "描述迁移内容"
```

### 执行迁移

应用迁移到数据库：

```bash
# 升级到最新版本
alembic upgrade head

# 升级到指定版本
alembic upgrade +1
alembic upgrade <revision_id>

# 查看当前版本
alembic current

# 查看迁移历史
alembic history
```

### 回滚迁移

```bash
# 回滚一个版本
alembic downgrade -1

# 回滚到指定版本
alembic downgrade <revision_id>

# 回滚到初始状态
alembic downgrade base
```

### 手动创建迁移

如果需要手动创建迁移脚本：

```bash
alembic revision -m "手动创建的迁移"
```

这将在 `alembic/versions/` 目录下创建一个新的迁移文件，您可以手动编辑 `upgrade()` 和 `downgrade()` 函数。

## 项目结构

```
SmileX-Python-Database/
├── alembic/              # Alembic 迁移配置
│   ├── versions/         # 迁移脚本目录
│   ├── env.py            # Alembic 环境配置
│   └── script.py.mako    # 迁移脚本模板
├── business/             # 业务模型
│   └── sys/              # 系统业务模型
│       ├── user.py       # 用户模型
│       ├── role.py       # 角色模型
│       └── ...
├── database/             # 数据库核心模块
│   ├── manager/          # 数据库管理器
│   │   ├── async_manager.py   # 异步管理器
│   │   └── sync_manager.py    # 同步管理器
│   ├── models/           # 基础模型
│   ├── utils/            # 工具函数
│   └── config.py         # 配置模块
├── alembic.ini           # Alembic 配置文件
├── pyproject.toml        # 项目配置
└── main.py               # 示例入口文件
```

## 快速开始

1. **安装依赖**

```bash
uv sync
```

2. **配置数据库连接**

修改环境变量或代码中的数据库配置

3. **执行数据库迁移**

```bash
alembic upgrade head
```

4. **运行示例**

```bash
python main.py
```

## 常见问题

### 连接池配置建议

- **小型应用**：pool_size=5, max_overflow=10
- **中型应用**：pool_size=10, max_overflow=20
- **大型应用**：pool_size=20, max_overflow=40

### 数据库驱动选择

- **MySQL 同步**：使用 `pymysql`
- **MySQL 异步**：使用 `aiomysql`
- **PostgreSQL 同步**：使用 `psycopg2`
- **PostgreSQL 异步**：使用 `asyncpg`

### 性能优化建议

1. 启用连接池预检查：`pool_pre_ping=True`
2. 合理设置连接回收时间：`pool_recycle=3600`
3. 使用 LIFO 策略：`pool_use_lifo=True`
4. 异步场景优先使用异步驱动

## 许可证

请查看 LICENSE 文件了解详细信息。
