---
title: 【技术实践】自建 CRM 场景下的微信与支付宝商圈积分对接方案
date: 2026-12-04 16:40:52
updated: 2026-12-04 16:40:52
description: 商场自建 CRM 作为积分唯一归口，线上仅有微信小程序，线下各商户独立收款的场景下，微信智慧商圈与支付宝支付两条链路的完整对接方案。
keywords:
  - 商圈积分
  - 微信支付智慧商圈
  - openid
  - CRM
tags:
  - 商圈积分
  - 支付即积分
categories:
  - 技术实践
---

# 自建 CRM 场景下的微信与支付宝商圈积分对接方案

> 场景约束：商场自建 CRM 作为会员与积分唯一归口；线上仅有一个或多个微信小程序，无支付宝小程序；线下收款可能统一也可能各商户独立。
> 目标：两端支付都能触发积分，积分只有一套、存在自己的 CRM 里，微信小程序与 H5 都能查。

---

## 一、场景拆解与四条前提

| 前提 | 本场景取值 | 对方案的影响 |
| --- | --- | --- |
| 会员主数据 | 自建 CRM | 积分不落在微信或支付宝侧，平台侧只做通知与展示 |
| 线上入口 | 仅微信小程序，可能不止一个 | openid 会出现多值，必须建别名池 |
| 线下收款 | 统一收银 或 各商户独立 | 决定支付宝侧能否覆盖全量交易 |
| 平台定位 | 微信代持跨商户数据，支付宝不代持 | 微信必须走平台授权，支付宝可自建 |

第四条是整份方案的分水岭。微信商圈是「微信先知道交易，再告诉你」，所以你必须先获得用户对商圈积分的平台级授权；支付宝侧的交易数据本来就是你自己收的款，平台不代持，授权只解决身份识别。

---

## 二、总体架构

```
        ┌──────────────┐          ┌──────────────┐
        │  微信小程序   │          │   支付宝 H5  │
        │  (1..5 个)   │          │  (扫码进入)   │
        └──────┬───────┘          └──────┬───────┘
               │ 授权                      │ auth_base 授权
               ▼                           ▼
        ┌───────────────────────────────────────┐
        │            CRM 会员与积分中心            │
        │  member / member_alias / points_ledger │
        │           积分规则引擎 + 幂等            │
        └──────┬───────────────────┬────────────┘
               ▲                   ▲
    交易通知    │                   │  交易通知
        ┌──────┴───────┐    ┌──────┴───────┐
        │ 微信商圈回调  │    │ 支付宝异步通知 │
        └──────────────┘    └──────────────┘
```

三条铁律：

1. **member_id 是唯一主键**，openid、open_id、手机号、卡号全部降级为别名
2. **积分只有一份账**，存在 CRM，两端只做查询入口
3. **所有回调先落库再处理**，幂等键用平台交易号

---

## 三、统一数据模型

```sql
-- 会员主表（CRM 既有，此处只列关键字段）
-- member_id 为唯一主键

-- 平台标识别名池
CREATE TABLE member_alias (
  id         BIGINT PRIMARY KEY AUTO_INCREMENT,
  member_id  BIGINT       NOT NULL,
  channel    VARCHAR(16)  NOT NULL COMMENT 'wechat / alipay',
  app_id     VARCHAR(32)  NOT NULL COMMENT '微信小程序 appid / 支付宝开放平台应用的 APPID',
  user_key   VARCHAR(128) NOT NULL COMMENT 'openid / open_id / user_id',
  union_key  VARCHAR(128) NULL COMMENT 'unionid，有则存',
  card_code  VARCHAR(64)  NULL COMMENT '商圈卡 code，微信 card_id 维度唯一',
  phone      VARCHAR(20)  NULL,
  status     TINYINT      DEFAULT 1 COMMENT '1 正常 0 解绑',
  bind_time  DATETIME     DEFAULT CURRENT_TIMESTAMP,
  UNIQUE KEY uk_key (channel, app_id, user_key),
  KEY idx_member (member_id),
  KEY idx_union (union_key),
  KEY idx_card (card_code)
);

-- 交易流水（两端共用）
CREATE TABLE trade_record (
  id             BIGINT PRIMARY KEY AUTO_INCREMENT,
  channel        VARCHAR(16)  NOT NULL COMMENT 'wechat / alipay',
  trade_no       VARCHAR(64)  NOT NULL COMMENT '平台交易号，幂等键',
  out_trade_no   VARCHAR(64)  NULL COMMENT '商户侧单号',
  store_code     VARCHAR(32)  NULL,
  mch_id         VARCHAR(32)  NULL COMMENT '微信收款商户号 或 支付宝 pid',
  app_id         VARCHAR(32)  NULL,
  buyer_key      VARCHAR(128) NULL COMMENT '通知里的 openid / open_id',
  amount         DECIMAL(12,2) NOT NULL,
  trade_status   VARCHAR(32)  NOT NULL,
  pay_time       DATETIME     NULL,
  member_id      BIGINT       NULL,
  match_type     VARCHAR(16)  NULL COMMENT 'order / card / union / openid / phone / pending',
  points         INT          DEFAULT 0,
  raw_json       TEXT         NULL,
  created_at     DATETIME     DEFAULT CURRENT_TIMESTAMP,
  UNIQUE KEY uk_channel_trade (channel, trade_no),
  KEY idx_member (member_id),
  KEY idx_store (store_code)
);

-- 积分流水，只增不改
CREATE TABLE points_ledger (
  id          BIGINT PRIMARY KEY AUTO_INCREMENT,
  member_id   BIGINT      NOT NULL,
  biz_type    VARCHAR(16) NOT NULL COMMENT 'PAY / REFUND / ADJUST',
  trade_no    VARCHAR(64) NOT NULL,
  points      INT         NOT NULL COMMENT '正为加，负为扣',
  balance_after INT       NULL,
  rule_snapshot JSON      NULL COMMENT '当次计分规则快照，便于审计',
  created_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
  UNIQUE KEY uk_biz_trade (biz_type, trade_no),
  KEY idx_member (member_id)
);
```

设计意图：两端字段差异被收敛到 `channel` 一个维度上；重复推送靠 `(channel, trade_no)` 唯一索引直接挡掉；积分变动全部留痕，退款只是追加一条负数流水，不改历史。

---

## 四、微信侧对接

### 4.1 授权链路

商圈快速积分插件 appid `wxfab2bf944bfc4da6`，在小程序后台添加后按以下方式调起：

```javascript
wx.navigateTo({
  url: 'plugin://myPlugin/index?openid=' + openid +
       '&mch_id=' + mchId +
       '&member_status=' + memberStatus  // 1 已开通会员卡，0 未开通
})
```

授权结果通过「会员积分服务开通回调地址」回传，解密后只有四个字段：openid、code、mchid、auth_type。其中 auth_type 取值 `REGISTERED_MODE`（已注册模式）或 `REGISTERED_AND_AUTHORIZATION_MODE`（注册并授权模式）。

注意这里没有 unionid、没有手机号。所以会员绑定必须在插件调起之前完成，插件只能告诉你「这个 openid 授权了商圈积分」。

调用前的必要条件：支付前 2 小时内调 `myPlugin.getLocation(openid)`，定位必须命中商圈边界，否则交易不会自动推送积分。

### 4.2 交易通知

| 项目 | 要求 |
| --- | --- |
| 接收方式 | POST，JSON body，加密密文在 resource 里 |
| 验签 | HTTP 头 Wechatpay-Signature，按 APIv3 规范验签 |
| 应答 | HTTP 200 或 204，body 固定 `{"code":"SUCCESS","message":"成功"}` |
| 时限 | 2 秒内应答 |
| 重试 | 约 15 次，跨度约 24 小时，必须幂等 |
| 解密后字段 | mchid、merchant_name、shop_name、shop_number、appid、openid、time_end、amount（单位分）、transaction_id、commit_tag、code |

`transaction_id` 做幂等键，`shop_number` 对应你的 store_code，`amount` 是分，入库时统一转元。

### 4.3 积分同步与退款

回传积分用 `POST /v3/businesscircle/points/notify`，`transaction_id` 必填；默认 `point_type=WECHATPAY_POINTS` 时 appid 与 openid 也是必填。时效是**支付结果通知当天内**，超时直接作废，无法补。

退款要靠「商圈会员积分同步」接口，只有接了这个接口才会收到退款信息；退款窗口是已同步积分交易之后的 30 天内。

### 4.4 多小程序的坑（本场景必看）

一个商圈最多挂 5 个小程序appid，一个物理位置只能有一个商圈。用户的 openid 是 appid 维度的，所以同一个人在新旧两个小程序都授权，商圈下就会出现多条授权记录。

事故形态：交易通知回传的是旧 appid 加旧 openid，而 CRM 只绑了新 openid，当天积分作废。

处置要点：

1. 不要指望微信按你的新 appid 回填，选哪条不公开
2. 用 `card_code` 做跨 appid 归一键，官方 FAQ 明确 code 是 card_id 维度唯一，同一用户在同一 card_id 下 code 应一致（此点建议小样本实测）
3. 匹配失败一律落 pending，允许用户当天在 H5 或小程序内补领
4. 商户侧没有批量解绑能力，只能引导用户先取消再重授权，代价是覆盖下降，不建议作为方案地基

---

## 五、支付宝侧对接

### 5.1 方案定位

采用最小方案，不开商家会员卡、不做商圈 mall_id 报备、不调 `alipay.marketing.card.*` 任何接口。链路为：H5 授权拿 open_id → 绑会员 → 接收交易通知 → CRM 自算积分 → 在自己的 H5 与微信小程序展示。

### 5.2 支付宝 appid 是什么（重要前置）

表结构里的 `app_id` 字段，在支付宝这条链路下存的是**开放平台上创建的「网页/移动应用」这一应用的应用标识**，不是“H5 网页的 id”。支付宝并不存在“H5 专属 appid”这种概念，H5 只是承载在这个应用下的一个授权入口页面。

三者的层次关系：

```
开放平台应用（类型：网页/移动应用）        → 一个 APPID
      ├─ 产品能力：手机网站支付 / 当面付      → 挂在应用下，不产生新 APPID
      └─ 授权入口：你的 H5 页面与授权链接     → 用这个 APPID 发起授权
```

这个 APPID 会在两个地方出现，并且必须是同一个值：

| 出现位置 | 作用 |
| --- | --- |
| 授权链接里的 `app_id` 参数 | 决定换出来的 open_id 归属于哪个应用 |
| 交易通知里的 `buyer_open_id` | 同样归属于发起该笔交易的应用 |

由此得到本方案最重要的一条约束：**授权应用 APPID 与产生交易的应用 APPID 必须同源**。如果授权走的是你的应用 A，交易却由商户的应用 B 发起，那么通知里的 open_id 属于 B，与 H5 授权拿到的 A 下的 open_id 不是同一个值，匹配必然失败。

与微信侧的对照：

| 维度 | 微信 appid | 支付宝 APPID |
| --- | --- | --- |
| 实体 | 微信小程序 | 开放平台的网页/移动应用 |
| 标识归属 | 该小程序下的 openid | 该应用下的 open_id |
| 一个主体能有多少个 | 多个小程序多个 appid | 多个应用多个 APPID |
| 跨应用归并手段 | unionid | unionid（应用分组维度） |
| 在表里的存储 | 同列，靠 channel 区分 | 同列，靠 channel 区分 |

落地建议两条：

1. 一个应用贯穿到底。授权、收款、通知全部使用同一个 APPID，不要为了“网页一个、收款一个”去开两个应用，那会自己制造出多应用 open_id 的问题。
2. 一旦真的开了第二个应用（例如后续上支付宝小程序），跨应用只能靠 `unionid` 归并，open_id 一定不通。此时 `member_alias` 的 `union_key` 才真正发挥作用。

### 5.3 入口设计

用户必须用**支付宝扫码**打开 H5。因为在支付宝 App 内可以用 `auth_base` 静默授权，用户无感；微信内无法唤起支付宝，这条不要设计。

授权链接：

```
https://openauth.alipay.com/oauth2/publicAppAuthorize.htm?
app_id=APPID&scope=auth_base&redirect_uri=ENCODED_URL&state=RANDOM
```

### 5.4 授权与绑定是两个动作

这一点必须分清，否则合规会出问题：

| 层次 | 动作 | 谁负责 |
| --- | --- | --- |
| 平台身份 | `auth_base` 换 open_id | 支付宝托管授权页，你只做链接拼接与换 token |
| 业务同意 | 勾选积分规则与隐私政策 | 你自己的 H5 页面，必须留痕 |

正确顺序是：识别会员（登录或手机号）→ 用户单独勾选同意 → 触发 OAuth → 落别名 → 记录协议版本、时间、IP、渠道。

`auth_code` 一次性、24 小时内未用失效；`redirect_uri` 必须与后台配置完全一致；重复授权要幂等。

### 5.5 交易通知

| 项目 | 要求 |
| --- | --- |
| 接收方式 | POST 表单参数 |
| 验签 | 剔除 sign 与 sign_type，其余字典序拼接后 RSA2 验签 |
| 业务校验 | app_id、seller_id 是否为自己 |
| 应答 | **纯文本 `success`**，与微信的 JSON 完全不同 |
| 重试 | 约 25 小时多次重试，必须幂等 |
| 幂等键 | `trade_no` |

退款是独立通知，带 refund_fee、gmt_refund，按比例或全额扣减。

### 5.6 覆盖范围的硬约束

支付宝通知只覆盖你自己商户号的交易。各商户独立收款时会遇到两道坎：

1. 服务商模式需要逐个商户授权，拿到 `app_auth_token` 才能代调用
2. **拿到 token 不等于拿到通知**：商户用自己收银系统发起的交易，notify_url 由商户代码指定，默认指向商户自己，不会自动推给服务商

所以支付宝侧实际只有三条路：商户改 notify_url 指向你；商户接入你的收银 SDK；商场做统一收银台。长期看统一收银最干净。

---

## 六、交易与会员的匹配逻辑

这是整份方案的收敛点，两端共用一套优先级：

| 顺序 | 匹配键 | 适用渠道 | 可靠性 | 前提 |
| --- | --- | --- | --- | --- |
| 1 | `out_trade_no` 反查订单 | 两端 | 最高 | 下单时把 member_id 写进订单 |
| 2 | `card_code` | 微信 | 高 | 同一 card_id 下 code 唯一 |
| 3 | `union_key` | 两端 | 中 | 有 unionid 或多应用分组 |
| 4 | `(channel, app_id, user_key)` | 两端 | 中 | 通知里的标识与授权时同源 |
| 5 | 手机号 | 两端 | 中 | 通知一般不返回，靠业务库补 |
| 6 | 全失败 | 两端 | - | 落 pending，用户在 H5 当天补领 |

关键认知：**通知里的 openid 不是微信现场生成的，是你授权时提交、平台原样回显的**。所以匹配能不能成，取决于「回显的那个标识是否在你的别名池里」。

能控订单的场景一定优先用第一条。下单时 `out_trade_no` 里嵌会员号，或维护一张订单表把 member_id 存好，回调时反查，openid 同源问题就彻底消失。

---

## 七、一致性与运维

| 事项 | 做法 |
| --- | --- |
| 幂等 | `(channel, trade_no)` 唯一索引，重复推送直接返回成功 |
| 落库先行 | 验签通过即落原始报文，处理异步化，避免 2 秒应答超时 |
| 漏单兜底 | 超 10 分钟未收到通知的订单，主动查单补录 |
| 日对账 | trade_record 与两端账单逐笔比对，重点查「平台有、库里无」 |
| pending 清理 | 每日出未匹配报表，超期作废并留原因 |
| 监控 | 验签失败率、匹配成功率、重试堆积量、token 过期预警 |
| 退款 | 两端都接退款通知，按金额比例扣减，允许负余额或冲正流水 |

---

## 八、落地节奏

| 阶段 | 内容 | 参考工期 |
| --- | --- | --- |
| 0 | 盘收款通道与门店商户号映射，确认支付宝侧覆盖边界 | 3–5 天 |
| 1 | 会员别名池与交易流水表改造 | 2 天 |
| 2 | 微信侧：插件、授权回调、交易通知、积分同步 | 5–7 天 |
| 3 | 微信侧：圈店与多小程序归并 | 3–5 天 |
| 4 | 支付宝侧：H5 授权、绑定、交易通知 | 3–5 天 |
| 5 | 积分规则引擎与两端展示 | 4–6 天 |
| 6 | 对账、补单、监控 | 3 天 |
| 7 | 联调与实测验收 | 3–5 天 |

---

## 九、上线前必须实测的五件事

1. 微信：同一门店挂两个不同商户号，各付一笔，确认通知都到且 shop_number 可区分
2. 微信：同一用户在新旧两个小程序都授权，观察交易通知回填哪个 appid，验证 card_code 是否能归并
3. 微信：边界外支付不产生通知
4. 支付宝：抓一笔真实通知原文，确认返回的是 buyer_open_id（074a）还是 buyer_id（2088），以及是否与 H5 授权同源
5. 两端：退款通知能否正确扣减，且同一笔退款重复推送不重复扣

---

## 十、风险与待确认

| 风险 | 影响 | 应对 |
| --- | --- | --- |
| 微信多 appid 回填不可控 | 交易无法匹配，积分作废 | 别名池加 card_code 归并，匹配失败落 pending 允许补领 |
| 积分同步超当天 | 该笔积分永久作废 | 回调处理链路控制在秒级，配超时告警 |
| 单店收款商户号超 10 个 | 部分交易不进通知 | 拆店或收敛通道 |
| 支付宝 token 未续期 | 代调用中断 | 过期预警加自动续期 |
| 支付宝商户自发起交易拿不到通知 | 覆盖不全 | 推动统一收银或商户改 notify_url |
| 积分成本归属不清 | 结算争议 | 立项时定商户承担比例 |

待向官方确认的书面问题：微信如何决定回填哪条 appid 授权；移除旧 appid 后原授权是否失效；支付宝商户自助交易的通知能否合法指向服务商地址及验签公钥归属。

---

## 参考

- 微信支付智慧商圈开发接入准备：https://pay.weixin.qq.com/doc/v3/partner/4012075231
- 商圈会员场内支付结果通知：https://pay.weixin.qq.com/doc/v3/merchant/4012285856
- 智慧商圈常见问题：https://pay.wechatpay.cn/doc/v3/merchant/4016111728
- 智慧商圈更新日志：https://pay.weixin.qq.com/doc/v3/merchant/4012079771
- 支付宝授权说明：https://opendocs.alipay.com/support/04z2xx
- 支付宝 openid 简介：https://opendocs.alipay.com/common/0ai2i6
- 支付宝服务商代开发：https://opendocs.alipay.com/open/llms-full.txt