
小毅旅拍｜预约与支付 Demo（本地版 v4）
==================================

这是一个纯静态的本地演示，支持：
- 人数 1–20（1/2 人固定价；3+ 按人头计）；
- 价格在页面与支付页均展示“单价 × 人数 = 总价”；
- 支付演示：TNG eWallet / Alipay（二维码仅为演示，不会扣款）；
- 带时区提示（客户侧北京，后台马来西亚）。

如何本地打开
-----------
1. 直接双击 index.html；
2. 按流程操作即可。

一键上线（用 Vercel，免服务器）
-------------------------------
A. **最简单（拖拽）**
1) 打开 https://vercel.com/new  
2) 点击「Import...」旁边的「Upload」；把本文件夹里的所有文件拖进去；
3) Project Name 随便取（如 `xiaoyi-booking-demo`），Framework 选「Other」；
4) 点击「Deploy」，几分钟后得到一个 `*.vercel.app` 链接。

B. **通过 GitHub（便于后续更新）**
1) 新建一个 GitHub 仓库（空仓库即可）；
2) 把本文件夹里的内容提交到仓库根目录；
3) 在 https://vercel.com/new 选择「Continue with GitHub」→ 选择该仓库 → Deploy。

上线后要改成真支付
-----------------
- 先接 Stripe/PayPal（MYR，全额）；
- 等 TNG eWallet 商户开通后，把“演示二维码”切为 TNG 真下单接口（可选启用 Alipay 通道）。

如需回滚或个性化：Logo、文案、时段、加价项等，都可在 index.html 里直接改。
