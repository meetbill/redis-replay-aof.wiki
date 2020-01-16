Welcome to the redis-replay-aof wiki!

## 1 操作手册
### 1.1 编译产出
```
$ git clone --depth 1 https://github.com/meetbill/redis-replay-aof.git
$ cd redis-replay-aof/src
$ make MALLOC=libc

产出的  redis-replay-aof 就是最终想要的
```
### 1.2 使用
比如要将本地的 aof 输出到本地的 6381 端口 redis
> ./redis-replay-aof --file appendonly.aof --dest 127.0.0.1:6381
```
766] 16 Jan 14:43:58.705 # parsing arguments
[766] 16 Jan 14:43:58.705 * start to process aof file: appendonly.aof
[766] 16 Jan 14:43:58.705 * unsupported cmd found: SELECT 0
[766] 16 Jan 14:43:59.323 * progress: [scanned:10001] [processed:10000] [skipped:1] [unsupported:1] [filesize:149923043] [postion:17019648] [diff:132903395]
[766] 16 Jan 14:44:00.127 * progress: [scanned:20001] [processed:20000] [skipped:1] [unsupported:1] [filesize:149923043] [postion:36341941] [diff:113581102]
[766] 16 Jan 14:44:00.598 * progress: [scanned:30001] [processed:30000] [skipped:1] [unsupported:1] [filesize:149923043] [postion:49708359] [diff:100214684]
[766] 16 Jan 14:44:01.499 * progress: [scanned:40001] [processed:40000] [skipped:1] [unsupported:1] [filesize:149923043] [postion:71482544] [diff:78440499]
[766] 16 Jan 14:44:01.656 * progress: [scanned:50001] [processed:50000] [skipped:1] [unsupported:1] [filesize:149923043] [postion:75811905] [diff:74111138]
[766] 16 Jan 14:44:02.322 * progress: [scanned:60001] [processed:60000] [skipped:1] [unsupported:1] [filesize:149923043] [postion:93640103] [diff:56282940]
[766] 16 Jan 14:44:03.221 * progress: [scanned:70001] [processed:70000] [skipped:1] [unsupported:1] [filesize:149923043] [postion:112792351] [diff:37130692]
[766] 16 Jan 14:44:03.836 * progress: [scanned:80001] [processed:80000] [skipped:1] [unsupported:1] [filesize:149923043] [postion:129565734] [diff:20357309]
[766] 16 Jan 14:44:04.685 * progress: [scanned:90001] [processed:90000] [skipped:1] [unsupported:1] [filesize:149923043] [postion:149822401] [diff:100642]
[766] 16 Jan 14:44:04.686 * progress: [scanned:90101] [processed:90100] [skipped:1] [unsupported:1] [filesize:149923043] [postion:149847140] [diff:75903]
[766] 16 Jan 14:44:04.687 * progress: [scanned:90201] [processed:90200] [skipped:1] [unsupported:1] [filesize:149923043] [postion:149880115] [diff:42928]
[766] 16 Jan 14:44:04.688 * progress: [scanned:90301] [processed:90300] [skipped:1] [unsupported:1] [filesize:149923043] [postion:149909112] [diff:13931]
[766] 16 Jan 14:44:04.688 * unsupported cmd found: SELECT 0
[766] 16 Jan 14:44:04.688 * unsupported cmd found: EVAL local key = KEYS[1]
local unix_ts = ARGV[1]
local res = redis.call('zrangebyscore', key, '-inf', unix_ts)
if #res and redis.call('zremrangebyscore', key, '-inf', unix_ts) == #res then
    return res
end 1 huey.schedule.simpletest 1579128114.158144
[766] 16 Jan 14:44:04.688 * unsupported cmd found: SELECT 0
[766] 16 Jan 14:44:05.689 * progress: [scanned:90363] [processed:90359] [skipped:4] [unsupported:4] [filesize:149923043] [postion:149923043] [diff:0]
[766] 16 Jan 14:44:06.689 * progress: [scanned:90363] [processed:90359] [skipped:4] [unsupported:4] [filesize:149923043] [postion:149923043] [diff:0]
[766] 16 Jan 14:44:07.689 * progress: [scanned:90363] [processed:90359] [skipped:4] [unsupported:4] [filesize:149923043] [postion:149923043] [diff:0]
[766] 16 Jan 14:44:08.689 * progress: [scanned:90363] [processed:90359] [skipped:4] [unsupported:4] [filesize:149923043] [postion:149923043] [diff:0]
[766] 16 Jan 14:44:09.689 * progress: [scanned:90363] [processed:90359] [skipped:4] [unsupported:4] [filesize:149923043] [postion:149923043] [diff:0]
[766] 16 Jan 14:44:10.689 * progress: [scanned:90363] [processed:90359] [skipped:4] [unsupported:4] [filesize:149923043] [postion:149923043] [diff:0]
[766] 16 Jan 14:44:11.689 * progress: [scanned:90363] [processed:90359] [skipped:4] [unsupported:4] [filesize:149923043] [postion:149923043] [diff:0]
[766] 16 Jan 14:44:12.689 * progress: [scanned:90363] [processed:90359] [skipped:4] [unsupported:4] [filesize:149923043] [postion:149923043] [diff:0]
[766] 16 Jan 14:44:13.689 * progress: [scanned:90363] [processed:90359] [skipped:4] [unsupported:4] [filesize:149923043] [postion:149923043] [diff:0]
```
当 diff 为 0 时，表示同步完毕

## 2 常见问题

### 2.1 编译时提示没有 jemalloc_defs.h
```
分配器allocator， 如果有MALLOC  这个 环境变量， 会有用这个环境变量的 去建立Redis。

而且libc 并不是默认的 分配器， 默认的是 jemalloc, 因为 jemalloc 被证明 有更少的 fragmentation problems 比libc。

但是如果你又没有jemalloc 而只有 libc 当然 make 出错。 所以加这么一个参数,运行如下命令：

make MALLOC=libc
```