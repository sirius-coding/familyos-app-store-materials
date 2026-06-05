# FamilyOS App Store Connect 提交模板（可直接复制）

以下内容以 V1 为准（不接 Apple IAP），后续 V2/AI 再补充对应字段。  
请先按 [上架参数](metadata/launch-values.md) 设定值后再提交。

## 1) App 信息（App Information）

- Name（应用名称）: 家脉 FamilyOS  
- Subtitle（副标题）: 家庭记忆协作空间，安全留存每个家庭的故事  
- Keywords（关键字）: 家族树, 家庭相册, 纪念日, 家人协作, 关系记录  
- Category（分类）: Lifestyle（按账号审核结果可改为 Productivity）  
- Age Rating（分级）: 4+  
- App Privacy URL: `https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/privacy-policy.html`  
- Support URL: `https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/account-delete-support.html`  
- Marketing URL: 暂无  
- Copyright: © 2026 家脉 FamilyOS  
- Price Tier（V1）: 免费  

## 2) 版本信息（Version Information）

- Version: `1.0.x`  
- What’s New（版本说明）:
  - 新增：家庭成员建树、成员关系、家庭相册、故事与纪念日
  - 新增：家庭空间权限与隐私设置（未成年人保护、导出控制）
  - 新增：邀请协作与账号安全入口  

- Copyright: 与 App Information 保持一致  
- “What to Test” 给审核团队:
  - 账号注册（邮箱/手机号）后创建家庭空间  
  - 添加至少 1 名成员并建立父子/夫妻关系  
  - 上传 1 张照片并绑定成员  
  - 创建 1 个故事与 1 个纪念日  
  - 发送邀请并完成身份确认  
  - 在“我的”页访问用户协议、隐私政策、账号与安全  

## 3) App Privacy（隐私营养标签）建议填写（V1）

> 说明：以下为可复制结构，具体“Data Used to Track”请按你的实现逐项确认。  

| 数据类型 | 字段示例 | Linked? | Usage |
|---|---|---|---|
| Contact Info | 邮箱（必选）/手机号（如支持） | Yes | Account Creation, Account Management |
| User Content | 姓名、出生日期、去世日期、关系、地点、头像、家庭照片、家庭故事文本 | Yes | Personalization, Social Networking |
| Contact List | 不收集 | No | 不选 |
| Identifiers | 账号 ID、设备标识（如必要） | Yes | Account Security, Analytics |
| Photos and Videos | 成员照片 | Yes | User-Generated Content, Social Networking |
| Health Data | 不收集 | No | 不选 |
| Financial Info | 不收集 | No | 不选 |
| Diagnostics | 崩溃日志、性能日志 | Yes | App Functionality, Analytics |
| Location | 出生地/当前所在地字段（用户手填） | Yes | Personalization, Content Creation |

## 4) 可直接粘贴到 App Privacy（可选文本）

- 我们不用于广告投放或跨应用追踪。  
- 如后续启用分析服务，将更新 Privacy 分页并在版本说明中同步披露。  

## 5) App Review 信息（App Review）

- **Review Contact**: `$APP_REVIEW_CONTACT`  
- **Phone**: `$APP_SUPPORT_PHONE`（如有）  
- **Demo Account**: V1 无需演示账号（请在备注中说明可用本地测试账号）  
- **Review Notes**:
  - V1 不接真实支付；如看到权益说明入口，按钮为“升级意向”，不触发 IAP  
  - 邀请流程需要先完成登录后可复现  
  - V1 默认不启用 AI、麦克风与相机  

## 6) 权限文本（Info.plist 对应）

- `NSPhotoLibraryUsageDescription`  
  - 用途：在“家庭相册”选择家庭照片并上传到当前家族空间。  
- `NSUserNotificationUsageDescription`  
  - 用途：发送纪念日提醒与邀请状态提醒。  
- `NSCameraUsageDescription`（V2 后）：  
  - 用途：拍摄家庭照片/短视频并上传。  
- `NSMicrophoneUsageDescription`（V2/V3 后）：  
  - 用途：录制口述故事与语音内容。  

## 7) 在“我的”页建议文案（法务入口）

- “用户协议”：打开 `/legal/terms-of-service.html`  
- “隐私政策”：打开 `/legal/privacy-policy.html`  
- “账号与安全”：支持删除账号入口与注销说明  
- “帮助与反馈”：跳转 `/legal/account-delete-support.html` 的联系方式  

## 8) IAP 与 V2 说明占位（V1 先隐藏）

- V1：不展示 Apple IAP 购买按钮。  
- V2：填写产品时请同步填入：
  - `productId`（订阅 ID）  
  - 计费周期（月/年）  
  - 试用期与取消方式  
  - 续订说明与取消位置（App 设置页）

## 9) 提交前最终核对（Copy 到每次提交）

- 法律页可访问且 HTTPS  
- 隐私策略与 App Privacy 标签字段一致  
- 账号删除不是“静态说明”，可触发实际删除流程  
- 删除、导出、权限边界在页面内可见  
- 版本说明中无“未上线功能实装”误导内容  
