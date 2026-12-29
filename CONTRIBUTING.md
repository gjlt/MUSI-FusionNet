# 协作说明

## 角色分工（建议）
- `TRLIB_ISR/`：ISR 网关（Base 通信库 + App 网关程序）
- `Ship9001_SAP/`：SAP 船载采集终端
- 改自己负责的目录，跨目录改动先在群里说一声。

## 协作流程（直接推 master，靠纪律防冲突）
1. 开工前先同步：`git pull`，确保本地是最新。
2. 改自己负责的目录；要改别人的文件，先在群里说一声。
3. 改完本地编译通过再推：
   ```bash
   git add .
   git commit -m "改了什么"
   git pull --rebase   # 推之前再同步一次，避免冲突
   git push
   ```
4. push 被拒（说明有人刚推了）：先 `git pull --rebase`，解决冲突后重新编译，再 push。不要 force push。
5. 大改动或实验性改动，开自己的分支 `feat/你的名字-功能`，稳定了再合并回 master。

## 提交信息
一句话说清改了什么，例如：
- `修复 ISR 离线补发队列重复发送`
- `Ship9001: 注册失败换链路次数改为可配置`

## 编译验证（push 前必须本地编过）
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
