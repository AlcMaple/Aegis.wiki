# Home

- 这是一个基于 FastAPI 的大型架构项目，适用于中大型项目的开发，如果你是分布式系统还需再考虑一下
- 这个项目对于普通公司、个人开发者以及普通团队开发是足够的，但是不限于跨省跨地区级分布式系统开发的情况，也就是如果你想把它分成各个子模块到各个区域单独开发，那就需要考虑一下如何划分子模块、如何进行服务化、如何进行数据库设计、如何进行缓存设计、如何进行消息队列设计、如何进行微服务架构设计等等，这些都是需要考虑的事情

- 本框架架构：fastapi + mysql + sqlmodel

## mysql

- 如果你采用 mysql 的方案，那么要如何使用呢？
- 首先本框架默认你已经有了基础的环境：mysql 环境、python 环境等，如果你没有，请先安装好相关环境
- 虽然推荐的环境要求如下：

  - Python 3.9+
  - MySQL 8.0+

- 但是使用的时候我推荐你与我有相同的环境配置

### python 安装

如果是 Windows 用户
直接下载安装包：[Python 3.9.13 Windows 安装包](https://www.python.org/ftp/python/3.9.13/python-3.9.13-amd64.exe)
或访问官网：https://www.python.org/downloads/release/python-3913/
安装注意事项：

- 勾选 "Add Python to PATH"
- 选择 "Install for all users"

---

如果是 macOS 用户
下载安装包：[Python 3.9.13 macOS 安装包](https://www.python.org/ftp/python/3.9.13/python-3.9.13-macosx10.9.pkg)

---

如果是 Linux 用户

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install python3.9 python3.9-pip python3.9-venv

# CentOS/RHEL
sudo yum install python39 python39-pip
```

安装完成后，验证安装环境

```bash
python --version
# 输出：Python 3.9.x
```

---

对于 Windows 和 macos 用户，更加推荐使用 conda 来进行管理 python

```bash
conda create -n arch python==3.9.19 -y
conda activate arch
python --version
```

### mysql 安装

如果是 Windows 用户
下载[MySQL Installer：MySQL 8.0.34 Windows](https://dev.mysql.com/downloads/installer/)
注意：版本的重要性不大，下载最新的就行，macOS 和 Linux 同理

---

如果是 macOS 用户
下载 DMG 文件：[MySQL 9.0.1 macOS](https://dev.mysql.com/downloads/mysql/)

---

如果是 Linux 用户

```bash
# Ubuntu/Debian
wget https://dev.mysql.com/get/mysql-apt-config_0.8.29-1_all.deb
sudo dpkg -i mysql-apt-config_0.8.29-1_all.deb
sudo apt update
sudo apt install mysql-server

# CentOS/RHEL
sudo yum install mysql-server
```

mysql 安装完成后，进行 mysql 的登录验证

```bash
# 登录MySQL
mysql -u root -p

# 退出
EXIT;
```

自此项目环境搭建完成，接下来开始安装依赖和运行项目

### 安装依赖

首先你需要克隆项目并进入到项目目录（这里提供的是 conda 环境的启动方式，其他大差不差

```bash
git clone https://github.com/AlcMaple/FastAPIBigArchitecture.git
cd FastAPIBigArchitecture
conda activate arch
pip install -r requirements.txt
```

> 注意：如果你没有 git 环境，你可以通过压缩包下载的方式

### 数据库配置

1. 创建 MySQL 数据库：

```sql
CREATE DATABASE arch_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. 复制环境配置文件：

```bash
cp .env.example .env
```

3. 修改 `.env` 文件中的数据库连接信息：

```bash
DATABASE_URL=mysql+aiomysql://用户名:密码@localhost:3306/arch_db
```

### 启动应用

```bash
python main.py
```

应用启动后访问：

- API 文档：[http://localhost:8000/docs](http://localhost:8000/docs)

* 启动成功后，访问 API 文档进行部分接口的测试
* 然后退出应用，尝试运行：pytest
* 如果也能看到测试的正常运行，那么你的项目就算成功搭建了

## 框架使用

### 更新启动端口

- 可以通过 main.py 来自定义你的端口号，port=8000 是默认值，可以修改为其他端口号，它将会运行到你设置的端口号（注意不要端口冲突

### API 文档

- fastapi 有自带的 api 文档，你可以修改它的标题描述等信息，通过 app.py

```python
# 创建FastAPI应用实例
app = FastAPI(
    title=settings.app_name,
    description=" FastAPI 管理系统API",
    version="1.0.0",
    lifespan=lifespan,
)
```

你可以修改它的描述已经版本号为自己的版本，标题则需要通过 config/settings.py 来修改

控制台的日志的使用方式可以参照[logger](https://github.com/AlcMaple/FastAPIBigArchitecture/wiki/1.1-Logger)来了解如何使用

### utils

- 这里存放一些工具类，比如时间处理的 datetime.py

### db

- 这里你需要了解 database.py 的两个方法：depends_get_db_session 和 depends_get_db_session_with_transaction
  - > 也就是如果你是查询操作使用前者作为 session 会话，如果是增删改操作使用后者作为 session 会话
  - > 具体使用的模板 apis/doctor/api/doctor.py 中的 create_doctor 和 update_doctor 就是使用了后者，而 get_doctor_list 和 get_all_doctors 则使用了前者
- 然后就是 models.py，这个是你需要编写的，里面需要定义你的数据表结构，比如 doctor 表， appointment 表，你只需要参照已有的模型来定义即可，你会学会怎么定义的

- 当你定义好后，启动项目会自动创建你所定义的所有数据表，前提是你已经创建好了数据库

### config

- 这里存放的是你项目的配置项，你无需修改，它是通过.env 来读取配置进行重写的，你只需要参照.env.example 来创建自己的配置文件即可

### apis

项目采用**四层架构模式**，每个功能模块都遵循相同的目录结构：

```
apis/your_module/
├── api/          # API 层 - 路由和请求处理
├── services/     # 业务逻辑层 - 核心业务规则
├── repository/   # 数据访问层 - 数据库操作
└── schemas/      # 数据模型层 - 请求/响应模型
```

#### 数据流向

**请求流程**：`API 层 → Service 层 → Repository 层 → 数据库`

1. **API 层** (`api/`)：处理 HTTP 请求和响应

   - 定义路由和端点
   - 调用业务逻辑层
   - 返回统一格式的响应

2. **Service 层** (`services/`)：核心业务逻辑

   - 实现业务规则
   - 数据处理和验证
   - 调用数据访问层
   - 处理业务异常

3. **Repository 层** (`repository/`)：数据库操作

   - 执行数据库查询
   - 数据持久化
   - 事务管理
   - 数据映射

4. **Schema 层** (`schemas/`)：数据传输对象
   - 定义请求/响应模型
   - 数据验证规则
   - 序列化/反序列化

#### 创建新模块步骤

**定义数据模型** (`schemas/`)

```python
# apis/your_module/schemas/item.py
from pydantic import BaseModel, Field, ConfigDict
from typing import Optional
from datetime import datetime

class ItemCreateRequest(BaseModel):
    """创建物品请求模型"""
    name: str = Field(..., description="物品名称")
    price: float = Field(..., gt=0, description="价格")

class ItemUpdateRequest(BaseModel):
    """更新物品请求模型"""
    name: Optional[str] = Field(None, description="物品名称")
    price: Optional[float] = Field(None, gt=0, description="价格")

class ItemResponse(BaseModel):
    """物品响应模型"""
    id: int = Field(..., description="物品ID")
    name: str = Field(..., description="物品名称")
    price: float = Field(..., description="价格")
    created_at: Optional[datetime] = Field(None, description="创建时间")
    updated_at: Optional[datetime] = Field(None, description="更新时间")

    model_config = ConfigDict(from_attributes=True)
```

**定义数据访问层** (`repository/`)

```python
# apis/your_module/repository/item.py
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from typing import List, Optional, Dict, Any
from db.models import Item

class ItemRepository:
    @staticmethod
    async def create_item(
        db_session: AsyncSession,
        item_data: Dict[str, Any]
    ) -> Item:
        """创建物品"""
        item = Item(**item_data)
        db_session.add(item)
        await db_session.flush()
        await db_session.refresh(item)
        return item

    @staticmethod
    async def get_item_by_id(
        db_session: AsyncSession,
        item_id: int
    ) -> Optional[Item]:
        """根据ID获取物品"""
        result = await db_session.execute(
            select(Item).where(Item.id == item_id)
        )
        return result.scalars().first()

    @staticmethod
    async def get_items(
        db_session: AsyncSession,
        page: int,
        size: int
    ) -> List[Item]:
        """分页获取物品列表"""
        result = await db_session.execute(
            select(Item).limit(size).offset(size * (page - 1))
        )
        return result.scalars().all()

    @staticmethod
    async def update_item(
        db_session: AsyncSession,
        item_id: int,
        item_data: Dict[str, Any]
    ) -> Optional[Item]:
        """更新物品"""
        item = await ItemRepository.get_item_by_id(db_session, item_id)
        if item is None:
            return None
        # 使用 setattr 更新字段
        for key, value in item_data.items():
            if hasattr(item, key):
                setattr(item, key, value)
        await db_session.flush()
        await db_session.refresh(item)
        return item

    @staticmethod
    async def delete_item(db_session: AsyncSession, item_id: int) -> bool:
        """删除物品"""
        item = await ItemRepository.get_item_by_id(db_session, item_id)
        if item is None:
            return False
        await db_session.delete(item)
        await db_session.flush()
        return True
```

**定义业务逻辑层** (`services/`)

```python
# apis/your_module/services/item.py
from sqlalchemy.ext.asyncio import AsyncSession
from typing import List
from exts.exceptions.api_exception import ApiException
from exts.exceptions.error_code import ErrorCode
from ..repository.item import ItemRepository
from ..schemas.item import ItemCreateRequest, ItemUpdateRequest, ItemResponse

class ItemService:
    @staticmethod
    async def create_item(
        db_session: AsyncSession,
        request: ItemCreateRequest
    ) -> ItemResponse:
        """创建物品"""
        item_orm = await ItemRepository.create_item(
            db_session, request.model_dump()
        )
        return ItemResponse.model_validate(item_orm)

    @staticmethod
    async def get_item_by_id(
        db_session: AsyncSession,
        item_id: int
    ) -> ItemResponse:
        """获取物品详情"""
        item_orm = await ItemRepository.get_item_by_id(db_session, item_id)
        if not item_orm:
            raise ApiException(ErrorCode.NOT_FOUND, "物品不存在")
        return ItemResponse.model_validate(item_orm)

    @staticmethod
    async def get_items(
        db_session: AsyncSession,
        page: int,
        size: int
    ) -> List[ItemResponse]:
        """获取物品列表"""
        items_orm = await ItemRepository.get_items(db_session, page, size)
        return [ItemResponse.model_validate(item) for item in items_orm]

    @staticmethod
    async def update_item(
        db_session: AsyncSession,
        item_id: int,
        request: ItemUpdateRequest
    ) -> ItemResponse:
        """更新物品"""
        item_orm = await ItemRepository.update_item(
            db_session, item_id, request.model_dump(exclude_unset=True)
        )
        if not item_orm:
            raise ApiException(ErrorCode.NOT_FOUND, "物品不存在")
        return ItemResponse.model_validate(item_orm)

    @staticmethod
    async def delete_item(db_session: AsyncSession, item_id: int) -> bool:
        """删除物品"""
        result = await ItemRepository.delete_item(db_session, item_id)
        if not result:
            raise ApiException(ErrorCode.NOT_FOUND, "物品不存在")
        return True
```

**定义 API 层** (`api/`)

```python
# apis/your_module/api/item.py
from fastapi import APIRouter, Depends, Path
from sqlalchemy.ext.asyncio import AsyncSession
from db.database import depends_get_db_session, depends_get_db_session_with_transaction
from exts.responses.api_response import Success
from ..schemas.item import ItemCreateRequest
from ..services.item import ItemService

router_item = APIRouter()

@router_item.post("/item", summary="创建物品")
async def create_item(
    request: ItemCreateRequest,
    db_session: AsyncSession = Depends(depends_get_db_session_with_transaction),
):
    result = await ItemService.create_item(db_session, request)
    return Success(result, message="创建成功")

@router_item.get("/item/{item_id}", summary="获取物品详情")
async def get_item(
    item_id: int = Path(..., description="物品ID"),
    db_session: AsyncSession = Depends(depends_get_db_session),
):
    result = await ItemService.get_item_by_id(db_session, item_id)
    return Success(result, message="获取成功")
```

**在模块 `__init__.py` 中导出路由**

```python
# apis/your_module/__init__.py
from fastapi import APIRouter
from .api.item import router_item

router_your_module = APIRouter()
router_your_module.include_router(router_item, tags=["物品管理"])
```

**在 `apis/__init__.py` 中导入模块**

```python
# apis/__init__.py
from .your_module import router_your_module

# 创建模块路由实例
router_your_module_module = APIRouter()
router_your_module_module.include_router(router_your_module)
```

**步骤 8：在 `app.py` 中注册模块**

```python
# app.py
from apis import router_your_module_module

def setup_applications():
    factory = get_app_factory()

    # 注册模块
    factory.register_module("your_module", router_your_module_module, "物品管理模块")

    # ... 其余代码
```

**数据库会话选择**

- **查询操作（GET）**：使用 `depends_get_db_session`
- **增删改操作（POST/PUT/DELETE）**：使用 `depends_get_db_session_with_transaction`

**统一响应格式**

- 成功：`return Success(data, message="操作成功")`
- 失败：`raise ApiException(ErrorCode.XXX, "错误信息")`

**API 文档**

- 每个模块有独立的文档：`http://localhost:8000/{module_name}/docs`
- 主应用汇总文档：`http://localhost:8000/docs`

#### 参考示例

查看 `apis/base/` 目录下的完整示例：

- `api/simple.py` - API 层完整示例
- `services/simple.py` - Service 层完整示例
- `repository/simple.py` - Repository 层完整示例
- `schemas/simple.py` - Schema 层完整示例

### tests

项目使用 **pytest** 进行测试，测试分为两类：**集成测试**和**单元测试**。

#### 测试目录结构

```
tests/
├── conftest.py              # 全局测试配置（已配置好，无需修改）
├── factories.py             # 测试数据工厂（使用 Polyfactory）
├── integration/             # 集成测试
│   ├── conftest.py         # 集成测试配置（已配置好）
│   ├── api/                # API 端点测试
│   └── repositories/       # Repository 层测试
└── unit/                    # 单元测试
    ├── conftest.py         # 单元测试配置
    ├── services/           # Service 层测试
    └── utils/              # 工具函数测试
```

#### 运行测试

```bash
# 运行所有测试
pytest

# 运行指定文件的测试
pytest tests/integration/api/test_design_unit.py

# 运行指定测试函数
pytest tests/integration/api/test_design_unit.py::test_create_design_unit_success

# 详细输出模式
pytest -v

# 匹配模式运行（运行所有包含 "create" 的测试）
pytest -k "create"

# 显示打印输出
pytest -s
```

#### 编写集成测试

集成测试用于测试 API 端点是否正常工作，包括路由、依赖注入、数据库交互等完整流程。

**测试创建接口**

```python
import pytest
from httpx import AsyncClient
from tests.factories import ItemFactory
from tests.integration.api.utils import assert_api_success

@pytest.mark.asyncio
async def test_create_item_success(client: AsyncClient):
    """测试成功创建物品"""
    # 使用工厂生成请求体数据（自动排除 id、时间戳等字段）
    payload = ItemFactory.build_payload()

    # 发送请求
    response = await client.post("/your_module/item", json=payload)

    # 验证响应
    result = assert_api_success(response)
    assert result["name"] == payload["name"]
    assert result["price"] == payload["price"]
    assert result["id"] is not None
    assert result["created_at"] is not None
```

**测试查询接口（需要预先创建数据）**

```python
import pytest
from httpx import AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession
from tests.factories import ItemFactory
from tests.integration.api.utils import assert_api_success

@pytest.mark.asyncio
async def test_get_item_success(client: AsyncClient, db_session: AsyncSession):
    """测试获取物品详情"""
    # 使用工厂在数据库中创建测试数据
    item = await ItemFactory.create_async(
        session=db_session,
        name="测试物品",
        price=99.99
    )

    # 发送请求
    response = await client.get(f"/your_module/item/{item.id}")

    # 验证响应
    result = assert_api_success(response)
    assert result["id"] == item.id
    assert result["name"] == "测试物品"
    assert result["price"] == 99.99
```

**测试更新接口**

```python
@pytest.mark.asyncio
async def test_update_item_success(client: AsyncClient, db_session: AsyncSession):
    """测试更新物品"""
    # 创建原始数据
    item = await ItemFactory.create_async(session=db_session, name="原始名称")

    # 生成更新数据
    update_payload = ItemFactory.build_payload(name="新名称", price=199.99)

    # 发送更新请求
    response = await client.put(f"/your_module/item/{item.id}", json=update_payload)

    # 验证响应
    result = assert_api_success(response)
    assert result["name"] == "新名称"
    assert result["price"] == 199.99
```

**测试重复创建（业务逻辑验证）**

```python
from exts.exceptions.error_code import ErrorCode

@pytest.mark.asyncio
async def test_create_item_duplicate_name(
    client: AsyncClient, db_session: AsyncSession
):
    """测试名称重复"""
    # 先创建一个物品
    conflict_name = "重复的名称"
    await ItemFactory.create_async(session=db_session, name=conflict_name)

    # 尝试创建同名物品
    payload = ItemFactory.build_payload(name=conflict_name)
    response = await client.post("/your_module/item", json=payload)

    # 验证返回错误
    assert_api_failure(
        response,
        expected_error=ErrorCode.RESOURCE_ALREADY_EXISTS,
        match_msg="已存在"
    )
```

**参数化测试（验证字段格式）**

```python
@pytest.mark.parametrize(
    "field, bad_value, expected_msg",
    [
        ("name", "", "名称不能为空"),
        ("price", 0, "价格必须大于0"),
        ("price", -10, "价格必须大于0"),
    ],
)
@pytest.mark.asyncio
async def test_create_item_validation(client, field, bad_value, expected_msg):
    """测试字段验证"""
    # 使用工厂生成基础数据
    payload = ItemFactory.build_payload()
    # 修改特定字段为错误值
    payload[field] = bad_value

    response = await client.post("/your_module/item", json=payload)

    # 验证错误响应
    assert_api_failure(
        response,
        expected_error=ErrorCode.PARAMETER_ERROR,
        match_msg=expected_msg
    )
```

#### 创建测试数据工厂

为新模块创建 Factory，需要在 `tests/factories.py` 中添加：

```python
# tests/factories.py
from polyfactory import Use
from faker import Faker
from db.models import Item

fake = Faker("zh_CN")

class ItemFactory(BaseFactory[Item]):
    """物品测试数据工厂"""
    __model__ = Item

    # 使用 Faker 生成随机数据
    name = Use(lambda: fake.bothify(text="物品####"))
    price = Use(lambda: round(fake.pyfloat(min_value=1, max_value=1000), 2))

    # 特定接口定制 payload
    @classmethod
    def build_create_payload(cls, **kwargs) -> dict[str, Any]:
        """专门为创建接口定制的 payload"""
        return cls.build_payload(**kwargs)
```

**Factory 方法说明**：

- `build_payload(**kwargs)` - 生成请求体字典（自动排除 id、时间戳）
- `create_async(session, **kwargs)` - 创建并持久化到数据库
- `build(**kwargs)` - 只在内存中构建对象，不保存数据库

**使用技巧**：

```python
# 生成随机数据
payload = ItemFactory.build_payload()

# 覆盖特定字段
payload = ItemFactory.build_payload(name="指定名称", price=99.99)

# 创建数据库记录
item = await ItemFactory.create_async(session=db_session)

# 创建数据库记录并指定字段
item = await ItemFactory.create_async(session=db_session, name="测试", price=50.0)
```

#### 测试工具函数说明

项目提供的测试辅助函数（`tests/integration/api/utils.py`）：

```python
from tests.integration.api.utils import assert_api_success, assert_api_failure

# 验证成功响应
result = assert_api_success(response)  # 返回 data 字段内容

# 验证失败响应（完整参数）
assert_api_failure(
    response,
    expected_error=ErrorCode.NOT_FOUND,  # 期望的错误码
    match_msg="不存在",                   # 错误消息包含的文本
    status_code=404                       # HTTP 状态码（可选）
)

# 只验证包含某个错误消息
assert_api_failure(response, match_msg="格式错误")
```

#### 注意事项

1. **文件命名**：测试文件必须以 `test_` 开头或 `_test` 结尾
2. **测试函数命名**：测试函数必须以 `test_` 开头
3. **异步标记**：异步测试需要添加 `@pytest.mark.asyncio` 装饰器
4. **使用 Factory**：永远使用 Factory 生成数据，不要手写字典
5. **conftest.py**：已配置好，通常无需修改
6. **测试隔离**：每个测试函数都有独立的数据库实例，互不影响

#### 参考示例

- `tests/integration/api/test_design_unit.py` - 完整的集成测试示例
- `tests/factories.py` - 测试数据工厂配置和用法
