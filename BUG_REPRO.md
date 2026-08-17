# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

通知重试次数不对，请帮我修复。

go test ./... 里这两条一直是红的：

  --- FAIL: TestNotifyRetriesThenSucceeds (0.01s)
      notifier_test.go:46: notify: max retries exceeded, degraded to manual phone notification: network down
  --- FAIL: TestNotifyDegradesAfterMaxRetries (0.01s)
      notifier_test.go:81: expected 3 attempts, got 2

现场对应的问题是：短信网关抖动时配置的重试次数是 3，但实际只发了 2 次就把消息标成 degraded、写了人工电话台账并把值班员叫起来打电话；这类抖动第 3 次通常就能发出去，等于白白降级。消息的 attempts 字段也只停在 2。

期望：一条通知要按配置的重试次数完整尝试完（默认 3 次）才允许降级；中间任何一次成功就标记为 sent 并停止重试。修复后请保证 go test ./... 全绿，不要修改或跳过测试。

## 含 Bug 版本

- 仓库：11DingKing/go-eb409f-t010-03
- 仓库地址：https://github.com/11DingKing/go-eb409f-t010-03.git
- parent SHA：bbeecf1c8877d9ab2d9dc9150c1ba445c8547a83

## 复现步骤

```bash
git clone -- https://github.com/11DingKing/go-eb409f-t010-03.git bug-repro
cd bug-repro
git checkout --detach bbeecf1c8877d9ab2d9dc9150c1ba445c8547a83
go test ./... -run "^TestNotifyRetriesThenSucceeds$|^TestNotifyDegradesAfterMaxRetries$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./... -run "^TestNotifyRetriesThenSucceeds$|^TestNotifyDegradesAfterMaxRetries$" -count=1 -v
?   	github.com/ejina/esd/cmd/server	[no test files]
testing: warning: no tests to run
PASS
ok  	github.com/ejina/esd/internal/app	0.034s [no tests to run]
?   	github.com/ejina/esd/internal/config	[no test files]
testing: warning: no tests to run
PASS
ok  	github.com/ejina/esd/internal/domain	0.042s [no tests to run]
?   	github.com/ejina/esd/internal/httpapi	[no test files]
=== RUN   TestNotifyRetriesThenSucceeds
    notifier_test.go:46: notify: max retries exceeded, degraded to manual phone notification: network down
--- FAIL: TestNotifyRetriesThenSucceeds (0.01s)
=== RUN   TestNotifyDegradesAfterMaxRetries
    notifier_test.go:81: expected 3 attempts, got 2
--- FAIL: TestNotifyDegradesAfterMaxRetries (0.01s)
FAIL
FAIL	github.com/ejina/esd/internal/notify	0.059s
?   	github.com/ejina/esd/internal/store	[no test files]
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./... -run "^TestNotifyRetriesThenSucceeds$|^TestNotifyDegradesAfterMaxRetries$" -count=1 -v
?   	github.com/ejina/esd/cmd/server	[no test files]
testing: warning: no tests to run
PASS
ok  	github.com/ejina/esd/internal/app	0.002s [no tests to run]
?   	github.com/ejina/esd/internal/config	[no test files]
testing: warning: no tests to run
PASS
ok  	github.com/ejina/esd/internal/domain	0.002s [no tests to run]
?   	github.com/ejina/esd/internal/httpapi	[no test files]
=== RUN   TestNotifyRetriesThenSucceeds
    notifier_test.go:46: notify: max retries exceeded, degraded to manual phone notification: network down
--- FAIL: TestNotifyRetriesThenSucceeds (0.01s)
=== RUN   TestNotifyDegradesAfterMaxRetries
    notifier_test.go:81: expected 3 attempts, got 2
--- FAIL: TestNotifyDegradesAfterMaxRetries (0.00s)
FAIL
FAIL	github.com/ejina/esd/internal/notify	0.013s
?   	github.com/ejina/esd/internal/store	[no test files]
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向测试通过：go test ./... -run '^TestNotifyRetriesThenSucceeds$|^TestNotifyDegradesAfterMaxRetries$' -count=1 -v
全量回归 go test -timeout=120s -count=1 ./... 通过，go build ./... 与 go vet ./... 通过
第 3 次才成功的传输最终标记为 sent 且 attempts=3；始终失败时 attempts=3 后才降级为 degraded 并写人工电话台账、触发 onDegraded 回调、消息保留在 outbox；首次即成功仍只发 1 次；不得修改或跳过既有测试
