Welcome to the redis-replay-aof wiki!

## 操作手册
### 编译产出
```
$ git clone --depth 1 https://github.com/meetbill/redis-replay-aof.git
$ cd redis-replay-aof/src
$ make MALLOC=libc

产出的  redis-replay-aof 就是最终想要的
```

## 常见问题

### 编译时提示没有 jemalloc_defs.h
```
分配器allocator， 如果有MALLOC  这个 环境变量， 会有用这个环境变量的 去建立Redis。

而且libc 并不是默认的 分配器， 默认的是 jemalloc, 因为 jemalloc 被证明 有更少的 fragmentation problems 比libc。

但是如果你又没有jemalloc 而只有 libc 当然 make 出错。 所以加这么一个参数,运行如下命令：

make MALLOC=libc
```