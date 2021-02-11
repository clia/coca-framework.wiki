Coca框架是一个全栈的App开发框架，快速开发、快速运行、快乐编码。

* 拟人化架构的首个实现；
* 极致的运行性能，带数据库查询的请求都能微秒级响应；
* 极致的开发体验，编写Rust函数、测试、发布，一气呵成；
* App全平台支持，实现数据驱动、数据同步，普通修改无需升级App；

### Rust函数开发

数据库里面有一张`sys.user_info`表：
```sql
CREATE TABLE sys.user_info (
    id varchar(32) PRIMARY KEY,
    name varchar(20) NOT NULL,
    mobile varchar(13),
    email varchar(30)
);
```

执行命令生成模型：
```shell
coca gen_model(sys.user_info) -> models::sys::UserInfo
```

生成如下Rust模型：
```rust
#[derive(Clone, Debug, CocaModel)]
pub Struct UserInfo {
    #[field(maxlen=32, type=uuid32)]
    pub id: String,
    #[field(maxlen=20, type=name)]
    pub name: String,
    #[field(maxlen=13, type=mobile)]
    pub mobile: String,
    #[field(maxlen=30, type=email)]
    pub email: String,
}
```

现在创建一个更改手机号的Rust函数：
```rust
use coca::context::Context;
use coca::error::Error;
use models::sys::UserInfo;

#[coca_fn]
pub fn modify_user_mobile(context: Context, user_id: String, new_mobile: String) -> Result<UserInfo, Error> {
}
```