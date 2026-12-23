---
tags: []
created: 2026-12-23
updated: 2026-12-23
---

# Transformer

> 本笔记由 XMind 导图自动转换，图片已提取至 `99-附件/Transformer/`。
> 原导图见 `xmind导图/卷积神经网络/transformer.xmind`。

## 主要工作
- **Transformer 主要做的工作如下：**
  结构：利用编码器与解码器的结构
  三种注意力：编码器多头自注意力、交叉注意力、解码器多头自注意力（含因果掩码）
  位置信息：用位置编码赋予词向量序列信息
  残差连接 + 层归一化 + 前馈网络 (FFN)：形成标准层块，稳定深层训练。
## 词嵌入
![[99-附件/Transformer/343jgjt64a37grkdkjn32kjkte.png]]
## 层归一化
![[99-附件/Transformer/1q7c262s374qdmck4t47u4atu5.png]]
## 前馈神经网络
![[99-附件/Transformer/6knhi0cv00u4bi0ud882p4l1eo.png]]
## 结构
![[99-附件/Transformer/06h3a4ov16km21i6fltheq49uj.png]]
## 推理过程
![[99-附件/Transformer/7ps00or50ah58sfjaqrkprrh4m.png]]
## 训练过程
![[99-附件/Transformer/700uis2i3hjvmm5qsp3vd66q5p.png]]
## 位置编码
![[99-附件/Transformer/1kkigr849frkj0fie8uk5n51m2.png]]
## 输入数据处理
![[99-附件/Transformer/7sk99sba4vk9i2ghveeqengpel.png]]
## 注意力机制
- **自注意力机制**
  ![[99-附件/Transformer/2bf174gndansnlh2pnrd5hgcje.png]]
  - **自注意力机制（矩阵形式理解）**
    ![[99-附件/Transformer/3dfdlgqim84riakc94b5398k1k.png]]
- **多头注意力机制**
  ![[99-附件/Transformer/165qa2dhrg1kqmj5vhk68ek36n.png]]
- **掩码注意力机制**
  - **填充掩码（Padding Mask）**
    同一批次中的序列可填充至相同长度，便于 GPU 并行计算。填充掩码让注意力忽略填充位置。
    ![[99-附件/Transformer/4ao7ogjsg864puapfk2v2tt3cn.png]]
  - **因果掩码（Causal Mask）**
    解码器自注意力只能访问当前位置及之前的位置，防止训练时看到未来的标签。
    ![[99-附件/Transformer/675ncslm49sjh8stq6d704jjgo.png]]
- **交叉注意力机制**
  - **交叉注意力示意图**
    ![[99-附件/Transformer/5bf34hee4g750hib05ojeq23gk.png]]
  - **交叉注意力的输入**
    Q 来自解码器当前子层的输入，K 和 V 来自编码器输出。
    ![[99-附件/Transformer/2lihnbfnu0cu9qfcfk95qoucah.png]]
  - **矩阵形式理解**
    ![[99-附件/Transformer/7upo21m3ev79os86v9fmpmkdo8.png]]
