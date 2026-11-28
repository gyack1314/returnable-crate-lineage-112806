# 周转箱流转语言的线性权益与离线交接

批次按半开实物序号记录权益。hold 保留尚未交付的权益，clean 不改变来源，refund 兑现押金。receive 表示对方已收凭证，sync 表示收到该设备的同步数据。每个场景独立。

资料目录 inputs 包含 rules.crate、input.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
