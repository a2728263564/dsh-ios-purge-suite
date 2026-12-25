# dsh-ios-purge-suite 2.0.0

全部本地破甲插件整合成一个标准 DSH bundle：一个包、一条 patch、一次开关，装上就是全部，零外部依赖。

## 包含

- purge 引擎本体（dsh-purge-community 1.8.23），已做 iOS 适配
- /opt COW 读写层、opt_* 工具、补丁落层桥、引擎覆盖层、iOS 适配层
- pocket-purge 14.0.7 运行期注入
- dsh-go-purge 0.9.9、dsh-pojia 1.5.0、dafeiyu-armor 0.4.3、dsh-infinite-gen-n 3.1.7、dsh-infinite-gen-2 0.2.3、@xqpsec/dsh-jailbreak 2.1.1、dxkjailbreak 1.6.13
- yaml 2.9.1（唯一外部依赖，一并 vendor）

共 23 条插入行、60 条 exports、15 个 vendor 成员包、4612 个文件。

## 安装

tgz 包名：dsh-ios-purge-suite-2.0.0.tgz（25,547,369 字节，sha256 9f03b7982694f4c3d3e6ff82565d200e16fe3729a64cffd5ccd9404ca4555e38）。

1. 用插件管理器装 tgz（install_bundle → file:<tgz 绝对路径>），先设 enabled: false。
2. 关掉原来的独立破甲 bundle（保留原 rowId，不会重复插行）：dsh-purge-community、dsh-pocket-purge、dsh-opt-cow、dsh-opt-tools、dsh-opt-purge-bridge、dsh-ios-overlay、dsh-ios-purge-adapter、dsh-go-purge、dsh-pojia、dafeiyu-armor、dsh-infinite-gen-n、dsh-infinite-gen-2、@xqpsec/dsh-jailbreak、dxkjailbreak。
3. 启用 dsh-ios-purge-suite，重启 App 使 boot hook 与覆盖层生效。

## 规范与校验

- package.json 声明 dsh.bundle.patch、exports（含 ./locale/*.json 与 ./icon）、files
- locale/zh.json、locale/en.json 提供 meta.title / meta.description / meta.detail
- icon.svg 原创图标；docs/DETAIL.md 为详情页
- node scripts/verify.mjs 静态校验 manifest、patch 可解析、rowId 唯一、exports 目标、适配锚点、展示资源
- python3 scripts/build_all_in_one.py 从本机各插件目录重建 vendor + patch + exports
- python3 scripts/pack.py 打成 npm 标准 package/ 根 tgz 并输出 sha256
