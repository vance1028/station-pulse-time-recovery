# 联合脉冲校时、候选归并和实际复测

地面校时实验使用可预约的标准脉冲源和远端记录器。 所有设备标识、测量、时标和运行记录均为合成台架资料。

## 读取和验证来件

使用 Node.js 24.22.2 和随发行版提供的 npm。依赖只使用 Node.js 标准库，无需构建或访问外网。

```sh
npm ci --offline --no-audit --no-fund
npm test
npm start
```

`npm run --silent capture` 可逐行向标准输出重送原始来件。该入口只读取台架资料。

## 台架格式

`fixtures/frames.ndjson` 使用 UTF-8，每行一个 JSON 对象。外层 id 是采集来件的标识，source 表示原始报告方，kind 是来件类别，at 按台架接收顺序记录时间，data 是原始业务字段。没有另行注明单位时，at 使用毫秒。设备产生时间和送达时间分别记录。

catalog.json 的计时器计数模数为 modulus，tickUs 是标称计数周期，driftPpm 是失去参考时的速率误差上界。utcUs 是同一演示基准之后的微秒值，毫秒窗口也用该基准。

anchor 给定该计数的参考时间及 errorUs 不确定度。replaces 表示对旧锚点的现场更正，boot 区分计数世代。pulse 的 seq 是每个设备世代内的采样顺序，用于区分回绕和乱序到达。

相邻同类脉冲可有相同颜色及电平，channel 只能标识接收通道。requirements 的 propagationUs 是站间可能的信号传播差范围。公共源的 windowsMs 是可安排的发射时段，busy 是接收设备在这期间的独占任务。

reserve 给出复测申请的实际占用对象、最早和最晚可接受时刻及持续时间。模拟来件中包含设备竞争的预约和两个可能相互影响的锚点。台架另可生成与现场批准的发射时窗对应的脉冲。
