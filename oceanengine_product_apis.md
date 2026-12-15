## 商品管理（DPA通用版商品库）接口归纳

以下三个接口归属于巨量引擎升级版工作台（EBP）的「商品管理 → 升级版组织」能力，均基于 v3.0 API (`https://api.oceanengine.com`)，权限点统一为"工具-查询DPA信息-获取商品库信息"，支持巨量 PC 接入。

---

### 1. 获取商品库列表

- **接口路径**: `/open_api/v3.0/dpa/ebp/library/list/`
- **方法**: `GET`
- **文档地址**: https://open.oceanengine.com/labels/7/docs/1846200555058186
- **适用场景**: 查询升级版巨量引擎工作台下组织层级的通用版商品库列表
- **支持的账户类型**: 升级版巨量引擎工作台账户

**请求参数（关键字段）**:

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| account_id（必填） | number | 升级版组织ID |
| account_type（必填） | string | 账户类型，可选值: EBP（升级版组织） |
| store_type | number | 商品库类型，枚举参见附录-商品库枚举说明 |
| name_or_id | string | 商品库名称模糊搜索或商品库ID精确搜索 |
| asset_query_scope.permission_scope | string | 权限范围: All / Authed / Managed（默认） |
| asset_query_scope.hierarchy | string | 资产归属层级: Direct（默认）/ Traverse（含下级） |

**应答字段（关键字段）**:

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| product_library_list | object[] | 商品库列表 |
| product_library_list[].platform_id | number | 商品库ID |
| product_library_list[].name | string | 商品库名称 |
| product_library_list[].store_type | number | 商品库类型 |
| page_info | object | 分页信息（total_number / total_page / page / page_size） |

---

### 2. 获取通用版商品列表

- **接口路径**: `/open_api/v3.0/dpa/ebp/product/list/`
- **方法**: `GET`
- **文档地址**: https://open.oceanengine.com/labels/7/docs/1846200485909513
- **适用场景**: 根据商品库ID + 过滤条件查询商品库中的商品列表（归属升级版工作台通用版商品）
- **支持的账户类型**: 升级版巨量引擎工作台账户

**请求参数（关键字段）**:

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| account_id（必填） | number | 升级版组织ID |
| account_type（必填） | string | 账户类型 |
| product_platform_id（必填） | number | 商品库ID（通过商品库列表接口获得） |
| filtering.dpa_categories | number[] | 商品行业分类（三级行业ID，长度限制 50） |
| filtering.is_recommend | number | 是否系统推荐：1-只看推荐，0-不限（默认） |
| filtering.product_id | number | 商品ID，精准匹配 |
| filtering.product_name | string | 商品名称，模糊匹配（最长50字） |
| filtering.status | number | 投放状态：0-不可投放，1-可投放 |
| filtering.audit_status | number | 审核状态：1-通过，2-拒绝，-1-审核中 |
| filtering.spu_id | string | 外部商品ID |
| page / page_size | number | 分页参数（page*page_size < 30000） |

**应答字段（商品列表项关键字段）**:

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| list[].product_id | number | 商品ID |
| list[].platform_id | number | 商品库ID |
| list[].name / title / titles | string / string[] | 商品名称 / 标题 / 标题组（最多9条） |
| list[].status | number | 投放状态：0-不可投，1-可投 |
| list[].audit_status | number | 审核状态：1-通过，2-拒绝，-1-审核中 |
| list[].image_url / image_urls | string / object[] | 商品主图 / 扩展商品图 |
| list[].brand_info | object | 品牌信息（含 brand_id/name/url 等） |
| list[].shop_keeper_info | object | 商户信息（含地址、落地页等） |
| list[].landing_info | object | 落地页信息（target_url 及各平台直达链接） |
| list[].price_info | object | 价格信息（value/price/price_unit/discount 等） |
| list[].spu_source / spu_id | string | SPU来源（YUNTU_SPU / OUTER_PLATFORM_SPU / WITHOUT_SPU） |
| page_info | object | 分页信息 |

---

### 3. 升级版组织-新建通用版商品

- **接口路径**: `/open_api/v3.0/dpa/ebp/product/create/`
- **方法**: `POST`
- **文档地址**: https://open.oceanengine.com/labels/7/docs/1846200859217482
- **适用场景**: 创建通用版商品，由媒体侧自动生成商品ID；商品归属于升级版巨量引擎工作台组织，默认下级组织账户可用
- **支持的账户类型**: 升级版巨量引擎工作台账户

**请求参数（关键字段 —— 均在 product_info 结构体下）**:

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| account_id（必填） | number | 商品库归属的升级版组织ID |
| account_type（必填） | string | 账户类型，枚举: EBP |
| platform_id（必填） | number | 商品库ID |
| product_info.name（必填） | string | 商品名称（长度 < 150） |
| product_info.image_url（必填） | string | 商品主图URL |
| product_info.description | string | 商品描述（长度 < 500，小说库必填） |
| product_info.first/second/third_category | string | 一/二/三级分类（多数库类型必填） |
| product_info.landing_info | object | 落地页信息（target_url 及各平台直达链接） |
| product_info.brand_info | object | 品牌信息（brand_id/brand_name 等） |
| product_info.shop_keeper_info | object | 商户信息 |
| product_info.price_info | object | 价格信息 |
| product_info.profession | object | 额外信息（按库类型不同，含 brand_type_choose 等必填新字段） |

**支持的商品库类型及其特有字段**:

- **通用库/电商库/其他库**: outer_id, title, titles, tags, spu_id, video, videos, age, target_condition 等
- **引流电商库**: platform_v2（平台信息，数组JSON字符串）、brand_type_choose（标准品牌/自定义品牌/无品牌）、detail_images（商详图）
- **小说库**: novel_gender（男频/女频/其他）、novel_author（作者）、char_count（全篇字数）、monetization_mode（付费/变现/混合）、pay_start_chapter（起始付费章节）、chapter_price 等
- **短剧漫剧库**: ad_carrier（投放载体：字节小程序/微信小程序/端原生组件/安卓iOS应用）、album_id（剧目ID）、playlet_id（专辑ID）、copyright_owner（版权方）、playlet_gender（男女频）、playlet_num（集数）、has_paid_content（变现模式）、price（全集价格）等

**应答字段（关键字段）**:

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| data.product_id | number | 创建成功后媒体侧自动生成的商品ID |
| code / message / request_id | number / string / string | 标准返回 |

---

### 接口调用关系总结

```
获取商品库列表 (GET /library/list/)
    → 获取 platform_id（商品库ID）
        → 获取通用版商品列表 (GET /product/list/)
             查询库内商品
        → 升级版组织-新建通用版商品 (POST /product/create/)
             向库中新增商品
```

三个接口均需要 `Access-Token`（通过 OAuth 2.0 获取），Header 中须携带 `Content-Type: application/json`（POST 接口）。
