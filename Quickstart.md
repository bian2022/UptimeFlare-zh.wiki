#### 前置条件  
- 你需要拥有一个 Cloudflare 账户（免费套餐即可，无需信用卡）。  
- 你需要一个 GitHub 账户，用于运行 Actions 进行部署。  

---

#### 设置步骤  

要在 Cloudflare 上设置你自己的 Uptimeflare，请按照以下步骤操作：  

1. **在 [[Cloudflare API Token 页面](https://dash.cloudflare.com/profile/api-tokens)](https://dash.cloudflare.com/profile/api-tokens) 创建一个 API Token**  
   使用 `Edit Cloudflare Workers` 模板。  

   ![创建 Cloudflare API Token](https://github.com/lyc8503/UptimeFlare/assets/36782264/a4e2ba57-6cae-49c0-a82a-e6dd0a141505)  

2. **通过点击 `Use this template` 来在你的账户下创建该仓库的副本**  
   可选步骤：如果你不希望其他人看到你的监控定义，可以将仓库设置为私有。（你也可以直接将 Token 写入仓库配置文件中）。  

   ![创建你自己的仓库](https://github.com/lyc8503/UptimeFlare/assets/36782264/424d7be4-fec9-4c62-8efe-2ba486084111)  

3. **在 GitHub 的 `Settings - Secrets and variables - Actions` 中设置你的 Cloudflare API Token**  
   - 设置一个密钥，密钥名称为 `CLOUDFLARE_API_TOKEN`，值为你在步骤 1 中获取的 Token。  
   - GitHub 会安全地存储你的 Token。  

   ![设置 Token](https://github.com/lyc8503/UptimeFlare/assets/36782264/3e5e23a9-8163-49fb-9acf-530174cdd107)  

4. **编辑 `uptime.config.ts` 文件（位于你自己仓库的根目录）以定义你的监控和自定义状态页面**  
   - 详细配置参考 [[文档说明](https://github.com/lyc8503/UptimeFlare/wiki/Configuration)](https://github.com/lyc8503/UptimeFlare/wiki/Configuration)。  
   - 编辑完成后，进入 `Actions` 页面查看部署进度。  
   - 当流水线成功运行后，你应该能在 Cloudflare 的 `Workers & Pages` 中看到成功部署的状态页面。  

   ![Cloudflare 仪表盘](https://github.com/lyc8503/UptimeFlare/assets/36782264/3ef1b03b-1238-4be7-9438-bd6f95f25162)  

5. **如果之后需要更新或修改配置，只需再次编辑 `uptime.config.ts` 文件**  
   - 如果你的配置正确，流水线会自动检测到更改并将其应用到你的 Cloudflare Pages。