# FamilyOS V1 提交前最终清单（最终版）

## A. 字段快填（替换后直接粘贴）

### A1. App Store Connect → App Information
- **Privacy Policy URL**: `https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/privacy-policy.html`
- **Support URL**: `https://$GITHUB_USERNAME.github.io/$REPO_NAME/legal/account-delete-support.html`
- **Review Contact**: `$APP_REVIEW_CONTACT`
- **Support Email（可选）**: `$APP_SUPPORT_EMAIL`
- **电话（可选）**: `$APP_SUPPORT_PHONE`

### A2. App Privacy（V1 最小字段）
在 “Data Used to Track” 标记为 **No**（除非你独立接了可追踪统计链路）：  

1. **Contact Info**  
   - Collected: **Yes**（若只支持邮箱可不收手机号，可细分）  
   - Data Types: Email Address / Phone Number  
   - Purposes: Account Creation, Account Management  

2. **User Content**  
   - Collected: **Yes**  
   - Data Types: Name, Photos, Date of Birth, Relationships, Notes/Story text  
   - Purposes: User-Generated Content, Social Networking, Personalization  

3. **Photos and Videos**  
   - Collected: **Yes**  
   - Purposes: User-Generated Content, Social Networking  

4. **Identifiers**  
   - Collected: **Yes**（若有账号 ID / 设备 ID）  
   - Data Types: User ID（App scoped）、Device ID（可选）  
   - Purposes: Account Security, Product Analytics  

5. **Diagnostics**  
   - Collected: **Yes**（仅非用户追踪崩溃/错误统计）  
   - Purposes: App Functionality, Developer Analytics  

6. **Location**  
   - Collected: **可选**  
   - 仅当你允许用户填写出生地/居住地；若后续移除，则可填 No  

7. **Contact List / Health & Financial / Precise Location / Sensitive Info**  
   - 全部填 **No**  

## B. 法务页与入口（必须可达）
- [ ] `我的` 页面有“用户协议”入口，跳转到 `terms-of-service`  
- [ ] `我的` 页面有“隐私政策”入口，跳转到 `privacy-policy`  
- [ ] `我的` 页面有“账号与安全”入口，能触发账号删除流程  
- [ ] 账号删除流程有两次确认  
- [ ] 删除影响说明与处理时效可见  

## C. 风险项冻结（V1）
- [ ] 无 IAP 真实入口（V1）  
- [ ] 无 AI 内容自动写入事实字段入口（V1）  
- [ ] 导出为基础树图且边界文本已写（含“暂不支持 PDF/媒体导出/音视频导出”）  
- [ ] 未成年人保护默认开启并在隐私设置可见  
- [ ] 邀请与认领流程展示身份确认步骤  

## D. App Review Notes（提交文本）
直接粘贴：

```text
FamilyOS V1 不接真实支付、不接 AI 分析能力，不申请相机/麦克风权限。核心流程包括：创建家庭空间、成员关系构建、照片/故事记录、纪念日提醒、邀请认领与账号删除。  
```

```text
账号删除入口位于「我的 > 账号与安全」，删除前含二次确认；隐私与用户协议页在 App 内均可访问。  
```
