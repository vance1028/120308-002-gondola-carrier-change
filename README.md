# 索道吊厢雪具架的实装配置与搭乘兑现

## 现场口径

round 的 lap 和 order 是旧站的一圈位置，assign 将一圈位置和厢号关联；latch 是装架端确证，place 为雪板已放架。queue 的 withOwner 约束是否同厢。arrive 的 picked 是实收物件，撤下维修记 pull-out。

manifest 是起站实际同厢名单。final 只由终点实领确认。返程也有独立周回号。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 交班资料

handover-scenario.json 单独提供一次合成办理。先按数组顺序接收 before，之后每次只回放 branches 的一组现场来件。delivered-to-platform 证明原厢释放了特定板。manifest-confirmed 取真实同厢名单，尚不代表终点实领。两张预约同样遵守实物释放与同行前置。改为异程只在现场接受后生效。
