# FamilyOS App Store 上架素材包（可直接填充）

## A. 公开页面清单（GitHub Pages）

请将以下链接按 [上架参数](metadata/launch-values.md) 替换：

- 用户协议（Terms of Service）  
  `https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/terms-of-service.html`
- 隐私政策（Privacy Policy）  
  `https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/privacy-policy.html`
- 账号删除与支持说明（Account & Support）  
  `https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/account-delete-support.html`

## B. App Store Connect 建议填写（V1）

### 1）App 基本信息
- App 名称：家脉 FamilyOS（按你提交版为准）
- 副标题：安全的家庭记忆协作空间
- 分类：Lifestyle（按账号实际审核结论可调整为 Productivity）
- 年龄分级：4+（如仅有内容共享与纪念提醒，且无成人内容）

### 2）隐私说明入口
- **App 隐私政策 URL**：上方隐私政策链接  
- **支持 URL**：`https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/account-delete-support.html`
- **营销 URL**：可留空  

### 3）App Privacy（Apple）
建议上报字段（可先按 V1）：
- 联系人信息：邮箱/手机号（如登录和账号恢复场景使用）
- 健康与财务：默认“不收集”
- 用户内容：姓名、家庭照片、文本故事（共享于家族空间）
- 识别码：设备标识/账号 ID（内部账号治理与安全风控）
- 使用数据：仅产品可用性与崩溃统计（非广告用途）

### 4）订阅与内购
- V1 标注：不开放真实支付，不展示购买按钮  
- V2 提示：待功能开放后再补充 productId、自动续订与取消入口  

### 5）权限用途（Info.plist / 审核话术）
- 相册（Photo）
  - 用途：选择家庭照片并上传到当前家族空间
- 通知（Notification）
  - 用途：发送纪念日/邀请提醒
- 相机、麦克风
  - V1 不申请；若后续启用，需新增用途说明文本

## C. 页面内文案需同步的关键点
1. 隐私政策与用户协议在「我的」页显著可达  
2. 账号删除入口位于设置/安全区域，含两次确认  
3. V1 功能说明中不得出现“可购买但不可支付”文案  
4. 导出说明明确边界（默认仅树图、带水印）

## D. 审核前 Checklist（提交前复核）
- [ ] 法律页链接可访问（HTTP 200）  
- [ ] 跳转前已提示用户并可返回应用  
- [ ] 未成年人默认保护规则已可说明  
- [ ] 账号删除流程可触发，不只是“隐藏按钮”  
- [ ] 已确认隐私字段与实际采集行为一致（避免隐瞒采集）  
