# Inbox 收件箱

> 零散知识点先随手记在这里，不纠结分类。积累够了再统一加工进正式笔记。
> 格式：`- [ ] #标签 一句话主句`，详情二选一——缩进 4 空格后用 `- ` 列子项，或用 `> ` 写段落。

---

## 2026-10-29

- [ ] #BLE BLE的发送链路
  
    > HOST处理上层数据**（GATT/ATT/GAP 等）**，连接态上层数据经L2CAP封装成L2CAP PDU(**L2CAP LEN + L2CAP CID + Information Payload**），L2CAP PDU一般通过HCI层的**HCI ACL Data Packet**传给controller层中的LL层，LL负责链路层成帧和空中包组装（把上层数据（通常是L2CAP PDU或其分段）作为LL的payload，加上LL Header组成LL PDU。完整空中包组成为  **Preamble + Access Address + LL PDU（LL Header + LL Payload） + CRC**），PHY负责射频发送。

- [ ] #BLE 不是“所有连接后的 LL Data Packet 都经过 L2CAP”，而是连接后承载 L2CAP 消息的那些 LL Data PDU 才会经过 L2CAP；LL Control PDU、Empty PDU、广播信道所有 PDU 都不经过 L2CAP。

- [ ] #BLE 