# 配置热更新思考

文档负责人：惠安雷

日期|版本|说明|作者|
---|---|---|---|
2019-10-22|1.0|添加|惠安雷|

- [配置生成工具](#user-content-)
    - [工具集](#markdown-header-_2)
    - [配置生成](##markdown-header-_3)
    - [build_conf.sh](#markdown-header-build_confsh)
    - [xml2pb](#markdown-header-xml2pb)
- [热更新思路](#markdown-header-_4)
- [实现](#)

## 配置生成工具(conf_tool)

### 工具集

```
conf         # git submodule
tools\xml2pb # git submodule
scripts      # base shell
Makefile
```
### 配置生成

```
make conf
# 调用逻辑见Makefile文件的conf:部分，实际调用
# 如下：
conf:
	@sh -c "'$(CURDIR)/scripts/build_conf.sh'"	
```

### build_conf.sh

```
#!/bin/bash

source "$(dirname "${0}")/shlib.sh"
echo "==> ${term_yellow}Building Conf... ${term_reset}"

CUR_DIR=`pwd`

SOURCE="${BASH_SOURCE[0]}"
while [ -h "$SOURCE" ] ; do SOURCE="$(readlink "$SOURCE")"; done

DIR="$( cd -P "$( dirname "$SOURCE" )/../tools/xml2pb" && pwd )"
cd "$DIR"

pipenv run python cmd.py gen -w ../..

cd ${CUR_DIR}
```

### xml2pb

xml2pb使用Python实现，内部调用了各种库，比较复杂，就不多做介绍(主要是不懂)。

目录文件说明：

```
├── Pipfile
├── Pipfile.lock
├── README.md
├── TODO
├── __init__.py
├── bin
│   ├── linux
│   ├── osx
│   ├── protobufjs
│   └── win
├── cmd.py                 # 入口
├── excel.py
├── excel_sheet.py
├── gdrive.py
├── gen_golang_loader.py   # 划重点
├── pb.py                  # 划重点
├── proto_include
│   ├── google
│   └── netutils
├── sample
│   ├── build.sh
│   ├── excel
│   ├── protos
│   ├── protos_doc
│   └── protos_swagger
├── setting.py            # 各种目录变量配置
├── tpl
│   └── swagger
├── type_processor.py
└── utils.py
```

生成配置的流程


```
#节选自cmd.py
... ...
def gen_pb(args):
    ... ...
    # 创建临时目录$antia_server/tmp
    # 复制conf/data_proto/xml_proto/enum_define.proto,conf/pb_gen/xml_server_proto/*.proto 到 tmp 目录
    # 读取conf/data_server/下的xml数据，生成 xxx.json,xxx.pb，xxx为server_xml.json 中xml 标签定义的out结尾部分
    # 或 xxx_conf.json,xxx_conf.pb, xxx为server_xml.json 中xmlsheet标签定义的out结尾部分
    # 上述过程使用了tmp/gen/python/中间文件进行了处理（具体逻辑不太清楚）
    # .json 文件的作用，猜测是为了方便阅读和便于对比排查数据
    # .pb 是数据二进制文件，服务器启服时读取.pb数据，调用proto.Unmarshal(buff, msg)，完成配表pb数据初始化
    pb.gen()

    # 读取前后端通信协议，rpc service相关的proto文件，生成对应的go文件
    pb.protoc_proto_tmp()
    # 将tmp目录中的中间文件拷贝到antia_server/pkg 对应目录下 
    pb.cp_proto_to_server()
    # 删除tmp目录
    pb.remove_proto_tmp()
... ... ...
```

tmp 目录文件结构

```
AnleideMacBook-Pro:antia-server anlei$ tree tmp 
tmp
├── gen
│   ├── golang
│   │   └── server
│   │       └── pkg
│   │           └── gen
│   │               ├── common
│   │               │   └── enum_define.pb.go
│   │               ├── conf
│   │               │   ├── gen_consts.go
│   │               │   ├── gen_init.go
│   │               │   ├── gen_load.go        # 程序中调用调用conf读取配表数据的函数
│   │               │   ├── gen_options.go     # 程序中调用调用conf筛选函数
│   │               │   └── rawdata
│   │               │       ├── actiondata_conf.json
│   │               │       ├── actiondata_conf.pb
│   │               │       ├── ascend_cost.json
│   │               │       ├── ascend_cost.pb
... ... ...
│   │               │       ├── title_list.json
│   │               │       ├── title_list.pb
│   │               │       ├── world_maps.json
│   │               │       └── world_maps.pb
│   │               ├── msg
│   │               │   ├── msg_base.pb.go
... ... ...
│   │               │   ├── sc_msg_title.pb.go
│   │               │   └── sc_push_msg.pb.go
│   │               ├── rawdata
│   │               │   ├── action.pb.go
│   │               │   ├── actiondata_conf.pb.go
... ... ...
│   │               │   ├── item.pb.go
│   │               │   ├── itemdata_conf.pb.go
│   │               │   ├── lottery.pb.go
│   │               │   ├── playerlevel.pb.go
│   │               │   ├── playertitle.pb.go
│   │               │   ├── resourcebuilding_conf.pb.go
│   │               │   ├── shop.pb.go
│   │               │   ├── shopdaily_conf.pb.go
│   │               │   ├── shoplucky_conf.pb.go
│   │               │   ├── shopnormal_conf.pb.go
│   │               │   ├── shopproduct_conf.pb.go
│   │               │   ├── task.pb.go
│   │               │   └── taskdata_conf.pb.go
│   │               ├── service
│   │               │   ├── service_achievement.fun.go
│   │               │   ├── service_achievement.pb.go
│   │               │   ├── service_heroteam.fun.go
│   │               │   ├── service_heroteam.pb.go
... ... ...
│   │               │   ├── service_item.fun.go
│   │               │   ├── service_item.pb.go
│   │               │   ├── service_login.fun.go
│   │               │   ├── service_login.pb.go
│   │               └── svrpb
│   │                   ├── svr_bi_login.pb.go
│   │                   └── svr_db_task.pb.go
│   └── python
│       ├── common
│       │   └── enum_define_pb2.py
│       └── rawdata
│           ├── __init__.py
│           ├── action_pb2.py
│           ├── actiondata_conf_pb2.py
│           ├── building_pb2.py
│           ├── buildingdata_conf_pb2.py
│           ├── camp_building_conf_pb2.py
│           ├── camp_product_conf_pb2.py
... ... ...
│           ├── task_pb2.py
│           └── taskdata_conf_pb2.py
└── protos
    ├── common
    │   └── enum_define.proto
    └── rawdata
        ├── action.proto
        ├── actiondata_conf.proto
        ├── building.proto
        ├── buildingdata_conf.proto
        ├── camp_building_conf.proto
        ├── camp_product_conf.proto
        ├── cardgroup_conf.proto
        ├── character.proto
        ├── characterdata_conf.proto
        ├── common_config.proto
        ├── condition.proto
        ├── conditiondata_conf.proto
        ├── drop.proto
        ├── dropdata_conf.proto
        ├── dungeon.proto
        ├── dungeondata_conf.proto
        ├── herosystem.proto
        ├── item.proto
        ├── itemdata_conf.proto
        ├── lottery.proto
        ├── playerlevel.proto
        ├── playertitle.proto
        ├── resourcebuilding_conf.proto
        ├── shop.proto
        ├── shopdaily_conf.proto
        ├── shoplucky_conf.proto
        ├── shopnormal_conf.proto
        ├── shopproduct_conf.proto
        ├── task.proto
        └── taskdata_conf.proto
```

## 热更新思路

- 对配表数据创建一个结构体ConfContainer，持有全部配表数据，Server启动时生成一个实例

- 玩家业务处理的goroutine中，在BeforeHandleRequest时，读取ConfContainer实例（此处有R锁）并保存于gls中,在一次handleRequest处理过程中，始终使用这个实例，保证数据一致性。

当配表数据发生变化后，在独立goroutine中的重新初始化pb数据，生成新的ConfContainer实例，完成所有数据加载后，替换容器指针（此处有W锁），确保后续玩家业务goroutine中可以读取到新的配置数据，从而实现配置热更新

- 热更新触发时机，在定时器中扫描监听.pb文件是否变化，如变化则触发热更

## 实现

程序内部调用接口不变

先手动修改gen_load.go 文件，测试通过后，修改xml2pb工具中的 gen_golang_loader.py，这个python脚本就是用来生成gen_loader.go源码的

具体细节尚在实现中...