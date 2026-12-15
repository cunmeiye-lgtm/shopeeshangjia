## 印尼上架报价

生成全部发货规格后、写入价格前，使用本技能的 `scripts/pricing_api.py` 直接请求 `POST https://192.168.10.22:8765/v1/quotes`。只查旧表或改无关字段时跳过。

服务主机的授权账户会自动读取受保护的凭据。其他电脑须由管理员提供公开证书和令牌，环境变量 `PRICING_CERT` 指向证书，`PRICING_TOKEN` 存放令牌。不要在聊天、命令行参数、批次或代码中记录令牌。保持 TLS 证书校验，不复制服务器私钥。

把本批确认的店铺名、各款 A–P 尺寸编码、实际发货组成和总张数整理为 UTF-8 JSON。逐店分组，多个店铺用一个数组，保持表格顺序。SKU 用发货表达式，如 `K1`、`K1*2`、`K1+K2`、`K1*2+K2*2`。发货总张数 `quantity` 只用于本地复核。不要使用库存、款号首字母或卖家自定义后缀推断发货内容。单批示例如下，所有示例值只用于演示。

```json
[
  {"platform":"tiktok_id","store":"演示店","sizes":{"K1":"O"},"discount_percent":70,"items":[{"sku":"K1","quantity":1},{"sku":"K1*2","quantity":2}]},
  {"platform":"tiktok_id","store":"演示店","sizes":{"K1":"O","K2":"O"},"discount_percent":70,"quantity_table":true,"items":[{"sku":"K1","quantity":1},{"sku":"K2","quantity":1},{"sku":"K1+K2","quantity":2}]}
]
```

在技能根目录执行，使用 Python 3.11 以上，无需安装报价依赖。

```powershell
python -X utf8 scripts/pricing_api.py "本批输入.json"
```

只有退出码 0、`ready=true` 才可取 `batches` 中各店 `items` 的整数 `price`。禁止写入活动价、预览价或利润。核对店铺、SKU、张数和行序，保留 `version` 和报价结果作为批次记录。脚本每 1000 行拆分并锁定版本，单次请求最多 1 MiB。若需分次运行，后续输入带首次 `version`。版本冲突整批重算。缺档、尺寸不明、服务异常或响应不符时暂停整批写价，列出原因及相关 SKU，不能用历史价格或 0 补齐。写完按 SKU 逐行读回核对。

每批 `discount_percent` 必须由用户指定。70 表示优惠 70%，实付 30%，可以明确填 0。改优惠后重新报价。

- 单款按店铺、商品编码和卖家 SKU 对照，将 `price` 写入「SKU」表「售价（整数 IDR）」。保留原卖家 SKU 和库存。
- 组合装把共用同一个「数量价格表.xlsx」的所有店铺和组合一次传入，各组都设 `quantity_table=true`，必须包含各子款 1 张及全套。将返回的 `quantity_prices` 按张数写入「数量价格表」A3:B 起的数量和总价。核对 A2:B2 表头。缺档或同张数异价时停止，不能自行选价，也不能用单款的价格填全套。组合库存仍填「商品」表。
