# go_example

Go 语言练习与示例仓库。代码集中在 `src/`，覆盖 TCP 服务、负载均衡、RPC、etcd、性能剖析、设计模式和数据结构等主题。

GitHub 仓库描述为 “go example...”。Go 模块定义在 `src/go.mod`，模块名为 `go_example`，语言版本为 Go 1.18。

## 目录结构

```text
.
├── bin/                 运行配置与 HTTP 调试请求
├── src/                 Go 示例源码
│   ├── client/          TCP 客户端
│   ├── clientHttp/      通过 HTTP 获取节点后再连接 TCP 的客户端
│   ├── common/          一致性哈希、工作路径等公共方法
│   ├── conf/            配置文件读取
│   ├── dataStruct/      B 树、红黑树及哈希相关测试
│   ├── DesignModel/     设计模式示例
│   ├── etcd/            etcd 客户端示例与测试
│   ├── proto/           通信协议与状态码
│   ├── proxy/           基于一致性哈希的负载均衡代理
│   ├── rpc/             net/rpc 与 JSON-RPC 示例
│   ├── tcpServer/       TCP 服务端
│   ├── test/            语法与并发相关练习
│   ├── tpprof/          pprof / trace 性能剖析示例
│   ├── userCache/       TCP 连接信息缓存
│   ├── webHtml/         HTML 模板页面示例
│   ├── go.mod
│   ├── go.sum
│   └── README.md        练习题目与目录说明
└── .idea/               IDE 工程配置
```

## 主要示例

### TCP 服务与负载均衡

`src/README.md` 记录了 TCP 服务相关练习要求。当前仓库中实际存在的对应实现包括：

| 目录 | 说明 |
| --- | --- |
| `src/tcpServer/` | TCP 服务端，处理连接、注册、心跳，并提供 HTTP 查询接口；`memStat.go` 演示内存统计 |
| `src/client/` | 与 TCP 服务端通信的客户端 |
| `src/clientHttp/` | 先通过 HTTP 获取 TCP 节点，再发起 TCP 连接 |
| `src/proxy/` | 一致性哈希选择 TCP 节点，HTTP 查询节点，TCP 健康检查 |
| `src/userCache/` | 缓存客户端连接信息 |
| `src/proto/` | 心跳、注册、健康检查、退出等协议编解码 |
| `src/common/` | 一致性哈希与当前路径获取 |
| `src/conf/` | 读取 `bin/config.ini` 一类配置 |

`bin/config.ini` 中包含 TCP、代理、数据服务等端口配置。`src/README.md` 还提到 `cacheServer`、`dataServer`，这两个目录目前不在仓库中。

### RPC

`src/rpc/` 演示 Go 标准库 RPC：

- `example1/`、`example2/`、`example3/`：`net/rpc` 服务端与客户端
- `json_rpc/`：JSON-RPC 服务端与客户端
- `public.go`：公共的 `HelloService` 接口定义

### etcd

`src/etcd/` 包含：

- 官方风格的 etcd client 示例测试（KV、Lease、Watch、Auth、Cluster、Maintenance、Metrics）
- `my_test1.go`：基于租约的服务注册
- `my_test2.go`：服务发现

### 性能剖析

`src/tpprof/` 按 demo 组织 pprof / trace 示例：

- `demo1/`：通过 `net/http/pprof` 暴露剖析接口
- `demo2/`：内存持续增长的示例，附带 `readme.md` 中的 pprof 命令
- `demo3/`：`runtime/trace` 示例
- `demo4/`：CPU / 调度相关剖析
- `demo5/`、`demo6/`：阻塞或空转问题的剖析示例

### 设计模式

`src/DesignModel/` 按三类组织，并配有测试文件。更细的说明见 `src/DesignModel/README.md`。

- 创建型：简单工厂、工厂方法、抽象工厂、建造者、原型、单例
- 结构型：外观、适配器、代理、组合、享元、装饰、桥接
- 行为型：中介者、观察者、命令、迭代器、模板方法、策略、状态、备忘录、解释器、职责链、访问者

### 其他

- `src/dataStruct/`：B 树、红黑树实现，以及哈希相关测试
- `src/webHtml/`：基于 `html/template` 的查看 / 编辑页面示例
- `src/test/`：接口、定时器、并发等零散练习
- `bin/idle_http_client/`：`.http` 调试请求及环境变量文件

## 本地查看

```bash
git clone https://github.com/aaronxiao/go_example.git
cd go_example/src
go test ./DesignModel/...
go test ./dataStruct/...
```

各示例相互独立，可按目录阅读对应源码。部分程序依赖本机已启动的 TCP 服务、代理或 etcd，运行前请先查看 `bin/config.ini` 与相关源码中的地址配置。

## 说明

- 更细的练习背景见 `src/README.md`
- 设计模式索引见 `src/DesignModel/README.md`
- pprof 常用命令见 `src/tpprof/demo2/readme.md`
