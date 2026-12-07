---
title: 【技术实践】自建 CRM 场景下的微信与支付宝商圈积分对接方案
date: 2026-12-04 16:40:52
description: 商场自建 CRM 作为积分唯一归口，线上仅有微信小程序，线下各商户独立收款的场景下，微信智慧商圈与支付宝商圈积分（圈店 + 交易消息订阅 + H5 授权无卡模式）两条链路的完整对接方案。
keywords:
  - 商圈积分
  - 微信支付智慧商圈
  - 支付宝圈店
  - 商圈交易消息订阅
  - openid
  - unionid
  - CRM
categories:
  - 技术实践
---

# 自建 CRM 场景下的微信与支付宝商圈积分对接方案

> 场景约束：商场自建 CRM 作为会员与积分唯一归口；线上仅有一个或多个微信小程序，无支付宝小程序；线下各商户各自持有收款商户号、独立入账。
> 目标：两端支付都能触发积分，积分只有一套、存在自己的 CRM 里，微信小程序作为唯一展示端。

---

## 一、场景拆解与四条前提

| 前提 | 本场景取值 | 对方案的影响 |
| --- | --- | --- |
| 会员主数据 | 自建 CRM | 积分不落在微信或支付宝侧，平台侧只做通知与展示 |
| 线上入口 | 仅微信小程序，可能不止一个 | openid 会出现多值，必须建别名池 |
| 线下收款 | 各商户独立入账（各自 PID / 商户号） | 支付宝侧必须圈店，否则交易通知进不来 |
| 平台定位 | 微信代持跨商户数据，支付宝不代持 | 微信必须走平台授权，支付宝可自建 |

第四条是整份方案的分水岭。微信商圈是「微信先知道交易，再告诉你」，所以你必须先获得用户对商圈积分的平台级授权；支付宝侧的交易数据本来就是商户自己收的款，平台不代持，授权只解决身份识别。

---

## 二、总体架构

```
        ┌──────────────┐          ┌──────────────┐
        │  微信小程序   │          │   支付宝 H5  │
        │  (1..5 个)   │          │ (支付宝扫码)  │
        └──────┬───────┘          └──────┬───────┘
               │ 授权                      │ auth_base 授权
               ▼                           ▼
        ┌───────────────────────────────────────┐
        │            CRM 会员与积分中心            │
        │  member / member_alias / shop_mapping  │
        │  trade_record / points_ledger          │
        │           积分规则引擎 + 幂等            │
        └──────┬───────────────────┬────────────┘
               ▲                   ▲
    交易通知    │                   │  商圈交易消息
        ┌──────┴───────┐    ┌──────┴────────┐
        │ 微信商圈回调  │    │ 支付宝应用网关 │
        └──────┬───────┘    └───────┬───────┘
               │                    │
          微信商圈体系       支付宝圈店体系（大B=商圈 / 小B=各商户）
                              小B 各自 PID 收单，资金不过商圈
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
  app_id     VARCHAR(32)  NOT NULL COMMENT '微信小程序 appid / 支付宝开放平台网页应用 APPID',
  user_key   VARCHAR(128) NOT NULL COMMENT '应用内用户标识：openid / buyer_open_id / user_id(2088)',
  union_key  VARCHAR(128) NULL COMMENT '跨应用统一分组标识，详见下方说明',
  card_code  VARCHAR(64)  NULL COMMENT '商圈卡 code，微信 card_id 维度唯一',
  phone      VARCHAR(20)  NULL,
  status     TINYINT      DEFAULT 1 COMMENT '1 正常 0 解绑',
  bind_time  DATETIME     DEFAULT CURRENT_TIMESTAMP,
  bind_ip    VARCHAR(64)  NULL COMMENT '绑定操作 IP，合规留痕',
  agree_ver  VARCHAR(32)  NULL COMMENT '用户同意的积分规则/隐私协议版本',
  UNIQUE KEY uk_key (channel, app_id, user_key),
  KEY idx_member (member_id),
  KEY idx_union (union_key),
  KEY idx_card (card_code)
);

-- 门店与收单主体映射
CREATE TABLE shop_mapping (
  shop_id       BIGINT PRIMARY KEY AUTO_INCREMENT,
  shop_name     VARCHAR(128) NOT NULL,
  store_code    VARCHAR(32)  NOT NULL COMMENT '内部门店编码，与 trade_record.store_code 对齐',
  mall_store_id VARCHAR(64)  NULL COMMENT '支付宝圈店宝门店编号，优先使用',
  mall_cell_id  VARCHAR(64)  NULL COMMENT '支付宝老圈店单元 ID，兜底使用',
  alipay_pid    VARCHAR(32)  NULL COMMENT '商户支付宝 PID（小B 自收单）',
  wx_mch_id     VARCHAR(32)  NULL COMMENT '微信收款商户号',
  point_rate    DECIMAL(10,4) DEFAULT 1 COMMENT '积分倍率',
  circle_status TINYINT      DEFAULT 0 COMMENT '0 未圈店 1 已圈店 2 已验证通知可达',
  status        TINYINT      DEFAULT 1,
  UNIQUE KEY uk_store (store_code),
  KEY idx_mall_store (mall_store_id),
  KEY idx_mall_cell (mall_cell_id)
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
  buyer_key      VARCHAR(128) NULL COMMENT '通知里的 openid / buyer_id',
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
  KEY idx_store (store_code),
  KEY idx_buyer (buyer_key),
  KEY idx_pending (match_type, buyer_key, pay_time)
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

### 关于 union_key：本质、生成时机与使用场景

研发在看 `member_alias` 时最容易困惑的就是这个字段，这里单独说清。

**1）它是什么**

`union_key` 是平台提供的**跨应用统一分组标识**，不是用户的全局主 ID。

- `user_key`（openid / buyer_open_id）→ 相当于**工号**，换一个 app_id 就变
- `union_key`（unionid）→ 相当于**身份证号**，同一开放平台主体下不变
- `member_id` → 相当于**商场自己的会员卡号**，由 CRM 自管

注意它不是「用户的微信/支付宝 ID」：支付宝用户的全局主 ID 是 2088 开头的 `user_id`（本方案存 `user_key`）；`union_key` 是同一主体下跨应用归并用的辅助锚点，且**只在同一个开放平台主体内有效**，换主体则值不同。

**2）什么时候生成、什么时候有值**

- CRM **无法自行生成**该字段，它是平台内部维护的映射关系
- 获取时机：用户在**同一开放平台主体下的多个应用之间产生关联行为并完成授权**后，平台才在授权接口里返回该值
- 微信侧：`code2Session` / `sns_oauth2` 在满足「用户关注过同主体公众号、或绑定过同主体其他小程序、或主体已在开放平台完成绑定」时才返回 unionid；用户只在一个小程序登录过且无任何关联行为时，**不返回**，`union_key` 为 NULL
- 支付宝侧：H5 `auth_base` 换 token 恒返回 `user_id`；应用分组维度的 unionid 需要应用加入同一「应用分组」后才返回
- 结论：**单应用阶段接口不会返回有效值，字段允许为 NULL，这是正常状态，不是数据缺失**

**3）它起什么作用**

当同一用户切换 app_id 时，`user_key` 变了、`union_key` 不变。匹配时先用 `(channel, app_id, user_key)` 精确命中；命中失败再用 `union_key` 横向反查 `member_alias`，把不同 app_id 下的多条别名归到同一个 `member_id`。这就是多小程序场景下的跨 appid 兜底手段。

**4）本场景的取舍**

支付宝侧采用**单 APPID 贯穿**（授权、收款、消息订阅同源），`user_key = user_id(2088)` 已能直接完成匹配，`union_key` 现阶段**留空、字段保留、索引已建**；后续新增第二个应用（如支付宝小程序）时再补写该字段即可，SQL 与索引无需改动。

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

一个商圈最多挂 5 个小程序 appid，一个物理位置只能有一个商圈。用户的 openid 是 appid 维度的，所以同一个人在新旧两个小程序都授权，商圈下就会出现多条授权记录。

事故形态：交易通知回传的是旧 appid 加旧 openid，而 CRM 只绑了新 openid，当天积分作废。

处置要点：

1. 不要指望微信按你的新 appid 回填，选哪条不公开
2. 用 `card_code` 做跨 appid 归一键，官方 FAQ 明确 code 是 card_id 维度唯一，同一用户在同一 card_id 下 code 应一致（此点建议小样本实测）
3. `(channel, app_id, user_key)` 未命中时，用 `union_key` 横向反查兜底
4. 匹配失败一律落 pending，允许用户当天在 H5 或小程序内补领
5. 商户侧没有批量解绑能力，只能引导用户先取消再重授权，代价是覆盖下降，不建议作为方案地基

---

## 五、支付宝侧对接

### 5.1 方案定位（无卡模式）

本场景**不开支付宝商家会员卡、不部署卡管套件、不调 `alipay.marketing.card.*`、不回写卡包**。支付宝侧只借用一个能力：**综合体「商圈交易消息订阅」**。

链路：

```
支付宝扫码 H5(auth_base) → 拿 user_id/open_id → 绑 CRM 别名
小B 用自己 PID 当面付收款（钱不过商圈）
支付宝按圈店关系推 alipay.business.mall.trade.success / refunded
→ 大B 应用网关 → CRM 验签落 trade_record → buyer_id 匹配 member → 算积分
→ 积分只在微信小程序「我的积分」展示
```

> 官方标准方案默认带卡管会员卡；本方案属于「仅订阅商圈交易消息 + 自研积分」的轻量用法，实施前让支付宝 BD 在工单里确认一句：**“本项目不开卡管会员卡，仅开通圈店 + 商圈交易成功/退款消息订阅”**，避免验收时被要求补领卡链路。

### 5.2 前置开通（大B 商圈主体）

1. 商圈企业支付宝账号 → 开放平台创建**「网页/移动应用」**（非小程序），拿到 `APPID`
2. 该 APPID 开通「综合体支付即积分」相关功能包
3. 订阅两个消息：
   - `alipay.business.mall.trade.success`
   - `alipay.business.mall.trade.refunded`
4. 配置**应用网关**（HTTPS，收消息用），不是普通 `notify_url`
5. 配置 RSA2 应用密钥（验签用支付宝公钥）
6. 申请创建商圈 → 用**圈店宝**把每个小B支付宝门店圈进来

> 表结构里的 `app_id` 在支付宝行存的就是上面这个网页应用 APPID；**H5 授权用的 APPID 必须和商圈消息订阅用的 APPID 同源**，否则 H5 拿到的 `open_id/user_id` 和交易通知里的 `buyer_id` 不在同一应用域，匹配会断。

### 5.3 圈店（小B 独立入账的前提）

- 各商户继续用**自己的支付宝商户号（PID）**收单，资金流不变，无二清风险
- 圈店宝把小B门店圈进大B商圈后，支付宝回传：
  - `mall_store_id`（圈店宝门店编号，优先用）
  - `mall_cell_id`（老圈店单元号，兜底用）
- CRM 建映射：`mall_store_id / mall_cell_id ↔ store_code ↔ 小B_PID`，并维护 `circle_status`
- 每店做 1 笔真实支付宝交易验证通知可达，验证后置为 `circle_status=2`
- 未圈店门店：交易通知不会来，走小票补录或暂不计分，并进日报告警

> 若某商户是**统一收银（大B 当收单方再结算给小B）**，则无需圈店也能从支付结果拿到买家标识；本场景商户各自入账，属于独立收银，**必须圈店**。

### 5.4 H5 授权拿 user_id（不领卡）

入口：门店物料二维码 / 微信小程序 webview 跳支付宝浏览器，用支付宝 App 扫码打开 H5。微信内无法唤起支付宝，这条不要设计。

授权链接（静默，无弹窗）：

```
https://openauth.alipay.com/oauth2/publicAppAuthorize.htm
  ?app_id=大B网页应用APPID
  &scope=auth_base
  &redirect_uri=URLENCODE(你的回调)
  &state=随机串
```

回调拿 `auth_code` → 服务端调 `alipay.system.oauth.token`：

- 返回 **`user_id`（2088…）** 和/或 **`open_id`（074a…）**
- **不调 `alipay.user.info.share`**（不拿昵称头像，不需要 `auth_user`）
- 写 `member_alias(channel='alipay', app_id=大BAPPID, user_key=user_id, union_key=NULL)`

> 交易通知中的 `buyer_id` 与 H5 换回的 `user_id` 是同一标识体系；`open_id` 作为辅索引一并落库。上线前抓一笔真实通知校准实际返回的是 `buyer_id`(2088) 还是 `buyer_open_id`(074a)。

授权与绑定是两个动作，必须分开，否则合规出问题：

| 层次 | 动作 | 谁负责 |
| --- | --- | --- |
| 平台身份 | `auth_base` 换 user_id/open_id | 支付宝托管授权页，你只做链接拼接与换 token |
| 业务同意 | 勾选积分规则与隐私政策 | 你自己的 H5 页面，必须留痕 |

正确顺序：识别会员（登录或手机号）→ 用户单独勾选同意 → 触发 OAuth → 落别名 → 记录协议版本、时间、IP、渠道。

`auth_code` 一次性、24 小时内未用失效；`redirect_uri` 必须与后台配置完全一致；重复授权要幂等。

### 5.5 交易通知（商圈消息，不是普通支付 notify_url）

大B 应用网关收 POST，消息体关键字段：

| 字段 | 含义 |
|---|---|
| `msg_method` | `alipay.business.mall.trade.success` / `alipay.business.mall.trade.refunded` |
| `trade_no` | 支付宝交易号（**幂等键**） |
| `out_trade_no` | 小B商户单号 |
| `buyer_id` | 买家支付宝 user_id（2088…），**主匹配键** |
| `mall_store_id` | 圈店宝门店ID（优先） |
| `mall_cell_id` | 老圈店单元ID（兜底） |
| `total_amount` / `refund_fee` | 金额（元） |
| `gmt_payment` / `gmt_refund` | 时间 |

处理规则：

1. 验签（RSA2，剔除 `sign` 与 `sign_type`，其余字典序拼接后验签）
2. 业务校验 `app_id`、`seller_id` 是否为自己
3. 先落 `trade_record(channel='alipay', trade_no, buyer_key=buyer_id, store_code=映射后门店, raw_json)`，唯一键 `(channel,trade_no)` 挡重推
4. 门店判定：`mall_store_id` 非空用它映射；为空用 `mall_cell_id` 映射
5. 会员匹配：
   - `buyer_id` 查 `member_alias(user_key=buyer_id)` → 命中 `member_id` → 算分
   - 未命中 → `match_type='pending'`，等该 `buyer_id` 以后 H5 授权绑定时反查补分（建议 7 天窗口）
6. 退款通知：按 `trade_no` 找原交易 → 写 `points_ledger(biz_type='REFUND', points=-原分或按比例)`，唯一键 `(REFUND, trade_no)` 防重
7. 应答：应用网关按支付宝消息订阅规范返回 **`success`**（纯文本，与微信的 JSON 完全不同）

> 同一 `trade_no` 可能重推（网关抖动、多端授权），必须靠 `(channel,trade_no)` 唯一索引去重，不要在业务层 `if not exists` 裸查。

### 5.6 覆盖范围与边界

- ✅ 覆盖：小B 用**支付宝当面付/商家收钱码**且**已圈店**的交易
- ❌ 不覆盖：
  - 未圈店门店的支付宝交易
  - 微信支付、现金、小B自研 APP 收银（走微信通道或小票补录）
  - 个人收款码（需升级商家收钱码才能圈）
- 算法聚集店铺：用户付款时需开 LBS，否则可能归不到商圈
- 不采用「商户改 notify_url 指向商圈」的路子——那是普通收单异步通知，与商圈消息订阅是两回事；本方案统一走**圈店 + 消息订阅**，商户收银代码零改造

### 5.7 与微信侧的差异对照

| 维度 | 微信智慧商圈 | 支付宝（本方案） |
|---|---|---|
| 前端授权 | 小程序插件 | H5 `auth_base` |
| 用户标识回传 | `openid`(+`code`) | `buyer_id`(2088)/`open_id`(074a) |
| 会员卡 | 可开商圈卡 | **不开卡** |
| 交易通知通道 | 微信商圈回调（APIv3 加密） | 应用网关消息订阅（RSA2 表单） |
| 应答体 | `{"code":"SUCCESS"}` | `success` |
| 门店标识 | `shop_number` | `mall_store_id` / `mall_cell_id` |
| 积分展示 | 微信小程序 | 微信小程序（同库） |
| 资金 | 小B自收 | 小B自收（PID 不变） |

### 5.8 支付宝侧排期

- D0：企业支付宝、网页应用 APPID、功能包、消息订阅、应用网关、圈店申请
- D1：圈店宝圈店 + `shop_mapping` 导入与验证
- D3–D5：H5 授权页 + `alipay.system.oauth.token` 换 user_id + 别名落库
- D4–D6：应用网关验签 + `trade_record` 落库 + pending 补分任务
- D7：1 家试点店真机（支付/退款/H5绑定/补分）联调

---

## 六、交易与会员的匹配逻辑

这是整份方案的收敛点，两端共用一套优先级：

| 顺序 | 匹配键 | 适用渠道 | 可靠性 | 前提 |
| --- | --- | --- | --- | --- |
| 1 | `out_trade_no` 反查订单 | 两端 | 最高 | 下单时把 member_id 写进订单 |
| 2 | `card_code` | 微信 | 高 | 同一 card_id 下 code 唯一 |
| 3 | `(channel, app_id, user_key)` | 两端 | 高 | 通知里的标识与授权时同源 |
| 4 | `union_key` 横向反查 | 两端 | 中 | 第 3 步未命中，且别名池里有 unionid |
| 5 | 手机号 | 两端 | 中 | 通知一般不返回，靠业务库补 |
| 6 | 全失败 | 两端 | - | 落 pending，用户在 H5 当天补领 |

> 实现顺序说明：`user_key` 精确命中成本更低，所以先查第 3 步、再用第 4 步兜底，与表内序号的差异只是书写习惯，逻辑等价。

关键认知：**通知里的 openid 不是平台现场生成的，是你授权时提交、平台原样回显的**。所以匹配能不能成，取决于「回显的那个标识是否在你的别名池里」。

能控订单的场景一定优先用第 1 条。下单时 `out_trade_no` 里嵌会员号，或维护一张订单表把 member_id 存好，回调时反查，标识同源问题就彻底消失。

### 支付宝侧细化

| 顺序 | 匹配键 | 支付宝侧说明 |
|---|---|---|
| 3 | `(alipay, 大BAPPID, buyer_id)` | 通知 `buyer_id` 直查 `member_alias.user_key`；H5 授权时把 `user_id` 与 `open_id` 都存，`buyer_id` 为主、`open_id` 为辅索引 |
| 4 | `union_key` | 当前单 APPID 场景恒为空，不参与；后续多应用启用 |
| 6 | pending 补领 | 未绑定用户先消费 → `buyer_key=buyer_id` 挂 pending → 后续同 `buyer_id` 走 H5 授权时反查补分 |

### 待认领补分

```sql
-- 用户完成 H5 授权绑定后，触发待认领交易补分
UPDATE trade_record
SET member_id = :member_id, match_type = 'openid'
WHERE channel = 'alipay'
  AND buyer_key = :buyer_id
  AND match_type = 'pending'
  AND pay_time >= NOW() - INTERVAL 7 DAY;

-- 补分后按 trade_record 回写 points_ledger（走同一积分引擎，保证幂等）
```

---

## 七、一致性与运维

| 事项 | 做法 |
| --- | --- |
| 幂等 | `(channel, trade_no)` 唯一索引，重复推送直接返回成功 |
| 落库先行 | 验签通过即落原始报文，处理异步化，避免 2 秒应答超时 |
| 漏单兜底 | 超 10 分钟未收到通知的订单，主动查单补录 |
| 日对账 | trade_record 与两端账单逐笔比对，重点查「平台有、库里无」 |
| 圈店覆盖率 | 每日核对 `shop_mapping.circle_status`，未圈店门店出告警 |
| pending 清理 | 每日出未匹配报表，超期作废并留原因 |
| 监控 | 验签失败率、匹配成功率、重试堆积量、token 过期预警 |
| 退款 | 两端都接退款通知，按金额比例扣减，允许负余额或冲正流水 |

---

## 八、落地节奏

| 阶段 | 内容 | 参考工期 |
| --- | --- | --- |
| 0 | 盘收款通道与门店商户号映射，确认支付宝侧圈店覆盖边界 | 3–5 天 |
| 1 | 会员别名池、门店映射与交易流水表改造 | 2 天 |
| 2 | 微信侧：插件、授权回调、交易通知、积分同步 | 5–7 天 |
| 3 | 微信侧：多小程序归并（card_code / union_key） | 3–5 天 |
| 4 | 支付宝侧：圈店、H5 授权、绑定、交易通知 | 3–5 天 |
| 5 | 积分规则引擎与微信小程序展示 | 4–6 天 |
| 6 | 对账、补单、监控、圈店覆盖率校验 | 3 天 |
| 7 | 联调与实测验收 | 3–5 天 |

---

## 九、上线前必须实测的七件事

1. 微信：同一门店挂两个不同商户号，各付一笔，确认通知都到且 shop_number 可区分
2. 微信：同一用户在新旧两个小程序都授权，观察交易通知回填哪个 appid，验证 card_code 与 union_key 是否能归并
3. 微信：边界外支付不产生通知
4. 支付宝：抓一笔真实通知原文，确认返回的是 `buyer_open_id`(074a) 还是 `buyer_id`(2088)，以及是否与 H5 授权同源
5. 支付宝：确认 `mall_store_id` 与 `mall_cell_id` 的返回优先级，锁定门店映射主键
6. 支付宝：模拟用户未绑定先消费，后续 H5 授权绑定，验证 pending 交易自动补分
7. 两端：退款通知能否正确扣减，且同一笔退款重复推送不重复扣

---

## 十、风险与待确认

| 风险 | 影响 | 应对 |
| --- | --- | --- |
| 微信多 appid 回填不可控 | 交易无法匹配，积分作废 | card_code + union_key 两级归并，匹配失败落 pending 允许补领 |
| 积分同步超当天 | 该笔积分永久作废 | 回调处理链路控制在秒级，配超时告警 |
| 单店收款商户号超 10 个 | 部分交易不进通知 | 拆店或收敛通道 |
| 圈店遗漏门店 | 该门店支付宝交易无通知 | 每日圈店覆盖率校验，未圈店门店标记不计分 |
| 支付宝 APPID 不同源 | 授权标识与通知标识不匹配 | 授权、收款、消息订阅强制同一 APPID |
| 无卡模式验收卡点 | 官方要求必须开通会员卡 | BD 工单书面确认无卡模式可行性 |
| 积分成本归属不清 | 结算争议 | 立项时定商户承担比例 |

**待向官方确认的书面问题：**

- 微信如何决定回填哪条 appid 授权；移除旧 appid 后原授权是否失效。
- 无卡模式下（不开卡管会员卡、仅 H5 `auth_base` + 商圈消息订阅），`alipay.business.mall.trade.success` 是否仍按圈店关系正常推送 `buyer_id`——需 BD 工单书面确认，避免验收时被卡「必须领卡才有通知」。
- 交易通知中 `mall_store_id` 与 `mall_cell_id` 的返回优先级，以哪个作为门店映射主键。

---

## 参考

- 微信支付智慧商圈开发接入准备：https://pay.weixin.qq.com/doc/v3/partner/4012075231
- 商圈会员场内支付结果通知：https://pay.weixin.qq.com/doc/v3/merchant/4012285856
- 智慧商圈常见问题：https://pay.wechatpay.cn/doc/v3/merchant/4016111728
- 智慧商圈更新日志：https://pay.weixin.qq.com/doc/v3/merchant/4012079771
- 支付宝综合体技术接入手册：https://opendocs.alipay.com/open/014ns7?scene=SC00001004
- 支付宝商圈支付即积分方案：https://opendocs.alipay.com/open/01f651
- 支付宝授权说明：https://opendocs.alipay.com/support/04z2xx
- 支付宝 openid 简介：https://opendocs.alipay.com/common/0ai2i6
