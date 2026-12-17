# 例：拷问 nanoGPT

> 来源：karpathy/nanoGPT（README，2025-11 已标记 deprecated，建议看 nanochat）

## 输入

**目标**：用最少的代码复现 GPT-2 124M 的训练，代码要短、可读、可改。
**已走的步骤**：`train.py` 约 300 行训练循环 + `model.py` 约 300 行模型定义；支持 `torch.compile`；多卡用 DDP。
**当前节点**：多卡训练选的是 DDP（DistributedDataParallel），不是 FSDP。

## 拷问

**一、换个做法，后面哪几步会变？**
DDP → FSDP。每张卡不再放全量模型和优化器状态，显存分片。
往下走：第 1 步，`train.py` 里包模型的方式要改（`FSDP(model)`）；第 2 步，checkpoint 的保存/加载要改成分片格式；第 3 步，`sample.py` 加载时要先合并。

**二、这一步现在最优，会不会锁死后面的选项？**
DDP 的理由是"简单、改动最小"。但它把全量参数 + 优化器状态复制到每张卡。
锁死的是**大模型**：GPT-2 124M 没问题，到 774M / 1558M 就 OOM。README 里 baseline 表已经把 1558M 列出来了，但训练路径没铺。

**三、退一步看，有没有一条路能绕开现在这个代价？**
如果一开始就按"每卡一份"来设计，代价已经付了（checkpoint 格式、加载逻辑）。现在换 FSDP，前面那两步要重做。
绕不开，只能选现在付还是以后付。

## 输出

```
替代做法：多卡从 DDP 换成 FSDP
往下走：第 1 步 train.py 改包模型 → 第 2 步 checkpoint 改分片格式 → 第 3 步 sample.py 合并加载
分叉点：第 2 步，checkpoint 格式不一样了
分叉之后：FSDP 能跑 774M/1558M，DDP 不行；代价是 checkpoint 不再是单文件、调试麻烦
下游影响：checkpoint 读写、sample.py、所有 eval 脚本
可拆出来的子项目：FSDP 版 train.py 的独立分支
```

```
替代做法：把优化器状态从 checkpoint 里拆出来单独存
往下走：第 1 步 存两个文件 → 第 2 步 加载时按需读 → 第 3 步 支持只加载权重做 eval
分叉点：第 3 步，eval 路径可以不用读优化器状态
分叉之后：checkpoint 变小、eval 变快；代价是加载逻辑多一个分支
下游影响：train.py 的保存/加载、sample.py
可拆出来的子项目：无
```

```
替代做法：位置编码从 learned 换成 rotary
往下走：第 1 步 改 attention → 第 2 步 重训 → 第 3 步 对比同 step 的 val loss
分叉点：第 3 步，loss 曲线开始不一样
分叉之后：长上下文外推更好；代价是没法直接加载 GPT-2 原权重
下游影响：GPT-2 权重加载、所有 baseline 复现
可拆出来的子项目：rotary 分支的消融实验
```
