# 协作说明

## 角色分工（建议）
- `TRLIB_ISR/`：ISR 网关（Base 通信库 + App 网关程序）
- `Ship9001_SAP/`：SAP 船载采集终端
- 改自己负责的目录，跨目录改动先在群里说一声。

## 分支流程
1. 不要直接往 `master` 推代码。
2. 每人开自己的分支：`feat/你的名字-功能` 或 `fix/你的名字-问题`
   ```bash
   git checkout -b feat/zhangsan-lora-retry
   ```
3. 改完推到自己的分支，在 GitHub 上提 Pull Request 到 `master`。
4. 至少一人看过 PR 再合并；合并后删掉自己的分支。
5. 每天开工前先同步：`git checkout master && git pull`，再切回自己的分支 `git merge master`。

## 提交信息
一句话说清改了什么，例如：
- `修复 ISR 离线补发队列重复发送`
- `Ship9001: 注册失败换链路次数改为可配置`

## 编译验证（提 PR 前必须本地编过）
```bash
# ISR 网关
cmake -S TRLIB_ISR -B TRLIB_ISR/build
cmake --build TRLIB_ISR/build -j

# SAP 终端（需先装 libmodbus-dev；仓库自带库为 ARM 版）
cmake -S Ship9001_SAP -B Ship9001_SAP/build
cmake --build Ship9001_SAP/build -j
```

## 注意
- 不要提交构建产物（build/、*.o、*.out 已在 .gitignore 里）。
- 不要把服务器地址、账号、密钥写进代码提交。
- 注释统一用 UTF-8，旧文件乱码的顺手转一下。
