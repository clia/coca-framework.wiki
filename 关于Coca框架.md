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
    mobile varchar(13) NOT NULL DEFAULT '',
    email varchar(30) NOT NULL DEFAULT ''
);
COMMENT ON COLUMN sys.user_info IS 'desc=用户信息';
COMMENT ON COLUMN sys.user_info.id IS 'desc=用户ID; type=uuid32';
COMMENT ON COLUMN sys.user_info.name IS 'desc=用户名称; type=name';
COMMENT ON COLUMN sys.user_info.mobile IS 'desc=用户手机号; type=mobile';
COMMENT ON COLUMN sys.user_info.email IS 'desc=用户邮箱; type=email';
```

执行命令生成模型：
```shell
coca gen_model(sys.user_info) -> models::sys::UserInfo
```

生成如下Rust模型：
```rust
#[derive(Clone, Debug)]
#[model(desc=用户信息, table=sys.user_info)]
pub struct UserInfo {

    #[field(desc=用户ID, column=id, maxlen=32, type=uuid32, pk=true)]
    pub id: String,

    #[field(desc=用户名称, column=name, maxlen=20, type=name)]
    pub name: String,

    #[field(desc=用户手机号, column=mobile, maxlen=13, type=mobile)]
    pub mobile: String,

    #[field(desc=用户邮箱, column=email, maxlen=30, type=email)]
    pub email: String,
}
```

现在创建一个更改手机号的Rust函数：
```rust
use models::sys::UserInfo;

#[coca_fn(desc="修改用户的手机号，需要用户自己进行修改")]
#[param(name=user_id, desc="要修改的用户ID")]
#[param(name=new_mobile, desc="新手机号")]
pub async fn modify_user_mobile(ctx: coca::Context, user_id: String, new_mobile: String) -> Result<UserInfo, coca::Error> {
    // 第一批校验
    coca::assert![
        field(user_id, UserInfo::id) => (1001, "参数（用户ID）格式错误"),
        field(new_mobile, UserInfo::mobile) => (1001, "参数（新手机号）格式错误"),
    ];
    // 第二批校验
    coca::assert_eq!((ctx.user_id, user_id) => (1002, "无权限操作"));
    // 第三批校验
    coca::assert_data_exists!((UserInfo, user_id) => (1003, "用户不存在"));

    // 更新数据
    coca::update_data!((UserInfo, user_id, (new_mobile -> mobile)) => (1004, "更新数据出错"))

    // 返回结果
    Ok(coca::get_data!((UserInfo, user_id) => (1004, "查询数据出错")))
}
```

### 技术细节

* 后端：Rust + PostgreSQL + Redis + TensorFlow，前端：Flutter + Hive + Rust (2D) / Rust + sled + Bevy + 3D UI (3D)；
* 操作系统层级的跨语言通信；
* 后端用`Rust`实现`Coca`进程；
* Coca、Redis和TensorFlow全部作为子进程运行于PostgreSQL之内；
* 基于预写日志的前后端数据同步；