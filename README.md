# 薄片堆栈的夹持变形与出夹复核

全部是合成薄片数值。force=[0,0] 且 settleSeen 后才是明确卸载，forceCmd 仅请求。curve 分 face 与安装代次，压头及承托端均使用可见编号。freeLimit 为自由态容差；supportLimit 只适用有指定支架的实际姿态。 freeLoad 为零载荷下对边缘的观测，此时机械支点仍未必已实际拆离。cradleSupported 只用于 cradle 支架实姿。 旧夹台和新支架可同时接触同一薄片。settleSeen 证明力释放，detach 则证明旧夹已物理解开。

资料目录 inputs 包含 case.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。
