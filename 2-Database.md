# 2 Database

fastapi 依赖注入中，通常有两种数据库操作的方式：手动 commit 或者 依赖中自动处理事务

本框架采用的是自动处理事务的方式，它能够减少代码冗余，不容易出错，维护简单，也是 fastapi官方较为推荐的方式

主要位于 db/database.py 文件中

```python
async def get_async_session() -> AsyncSession:
    """获取异步数据库会话(查询)"""
    async with AsyncSessionLocal() as session:
        try:
            yield session
        finally:
            await session.close()


@asynccontextmanager
async def get_async_session_with_transaction() -> AsyncGenerator[AsyncSession, None]:
    """获取自动事务管理的异步数据库会话（增删改）"""
    async with AsyncSessionLocal() as session:
        try:
            yield session
            # 自动提交事务
            await session.commit()
        except Exception:
            # 自动回滚
            await session.rollback()
            raise
        finally:
            await session.close()
```

这里提供了两种方式针对不同的增删改查场景获取数据库会话，其中 get_async_session() 用于查询场景，get_async_session_with_transaction() 用于增删改场景。

get_async_session() 直接返回一个异步会话，可以直接使用，不需要手动关闭会话，适用于不需要手动 commit 的事务

get_async_session_with_transaction() 返回一个异步会话，并且在使用完毕后自动提交事务，如果出现异常，则自动回滚事务，并抛出异常

出现异常自动回滚事务有个好处，可以保证数据库的一致性，避免数据丢失，但是需要注意的是需要保持一个请求一个事务的原则

这里的一个请求一个事务并不是说一个请求只能操作数据库一次，意思是你一个请求的所有过程都在一个事务中，你当中涉及的所有数据库的操作都必须包裹在这一个事务当中

也可以理解为你完成了所有的数据库操作后，再 commit 事务，防止前半段 commit 后，如果后半段出现异常，回滚无法覆盖到前半段的 commit 操作

举个例子就是网上购物下单：

你点击“下单”按钮，后端服务器收到了一个创建订单的请求。这个请求需要做好几件事：

操作1：在 orders 表里创建一条新的订单记录。

操作2：从 products 表里减少对应商品的库存。

操作3：在 payments 表里记录一笔待支付的款项。

操作4：可能还会在 user_activity_log 表里记录用户的下单行为。

这 4 个数据库操作是一个整体。不会发生“订单创建了，但库存没减少”或者“库存减少了，但订单创建失败”的情况。

“一个请求一个事务”机制保证了：

如果一切顺利：当这 4 个操作都成功执行后，在请求的最后，事务被 commit（提交），所有更改永久生效。

如果中途出错：比如在第 2 步扣减库存时，发现库存不足，代码抛出异常。那么整个事务就会被 rollback（回滚），之前已经执行的第 1 步（创建订单）也会被自动撤销。数据库会回到接收这个请求之前的状态，就好像什么都没发生过一样，保证了数据的完整性和一致性。

如果用图来表示整个调用链路的流程的话：

```bash
API → Service → Repository.create()
├── session.add()         # 标记pending
├── session.flush()       # 获取ID，不提交
├── 创建关联对象          # 使用获取的ID
├── 查询完整数据          # 在同一事务内查询
└── 函数结束 → 自动commit() # 统一提交所有操作
```

## 规范约束

- db/models.py 里的所有表名用单数，与类名结构一致，类名首字母大写，表名全小写
- 如果类名是由多个单词拼接而成的，比如：MedicalRecord，其表名多个单词拼接用下划线并且全部小写：medical_record

## session.add()

- 一般用于创建功能
- 调用时机：创建新对象时调用

```python
@staticmethod
async def create(
    session: AsyncSession, bridge_data: Dict[Any, Any]
) -> Dict[str, Any]:

    bridge_instance_obj = BridgeInstance(**bridge_data)
    session.add(bridge_instance_obj)
```

首先进行对象的实例化，是为了转换成能够提交到 mysql 的操作，接下来使用 session.add方法

它的作用是将对象加入 session 的待操作队列，并且把对象标记为 "pending"，尚未写入数据库（函数运行完毕就是写入数据库的时候）

## session.flush()

- 作用：将 pending 操作发送到数据库，不提交事务，仍在事务边界内，数据库生成主键ID，对象可获取到 bridge_instance_obj.id
- 当你有中间表的时候这里非常关键，获取这个 id，就能够插入中间表数据
- 调用时机：需要获取ID建立关联

## session.refresh()

- 作用：从数据库重新加载对象的最新状态（构建响应数据上会有用，响应数据你需要的是更新后的数据）
- 时机：对象被更新后，需要获取数据库的最新值.需要获取数据库触发器更新的字段（如updated_at）
- 注意：如果你在更新的时候使用setattr()修改内存中的对象，要么 flush()和 refresh()一起写，要么就不要一起写
- 错误示例：
```python
for key, value in data.items():
    setattr(framing, key, value)  # 只修改了内存中的对象

await session.refresh(framing)  # 从数据库重新加载，覆盖了内存修改！
```
此时相当于没有更新
- 正确示例：
```python
for key, value in data.items():
    setattr(framing, key, value)
await session.flush()  # 先发送UPDATE到数据库
await session.refresh(framing)  # 再重新加载（获取updated_at等字段）

# 或者
for key, value in data.items():
    setattr(framing, key, value)
# 不需要refresh，SQLAlchemy会在commit时自动执行UPDATE
```

如果你只需要更新单个字段，也可以直接通过属性的方式
component_form = await BranchRepository.get_component_form(
    session,
    data.bridge_hole_id,
    data.component_type_id,
    data.component_form_id,
)
比如：component_form.quantity = data.quantity

## 使用总结（仅供参考）

| 操作 | add() | flush() | refresh() |
|:---:|---|---|---|
| 简单创建 | ✅ | ❌ | ❌ |
| 创建并关联 | ✅ | ✅ | ❌ |
| 简单更新 | ❌ | ❌ | ❌ |
| 更新并返回 | ❌ | ✅ | ✅ |
| 删除 | ❌ | ❌ | ❌ |