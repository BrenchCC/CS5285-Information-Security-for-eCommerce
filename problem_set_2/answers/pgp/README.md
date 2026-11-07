# 第 7 题：邮件发送记录

已于 2026 年 11 月 7 日确认通过 Gmail 网页版发送。Thunderbird 在本机网络代理环境下无法建立可用的 Gmail SMTP 会话，因此最终使用 GnuPG 签名加密正文，再通过 Gmail 网页版发送。

- 发件邮箱：`brenchchen.77@gmail.com`
- 收件邮箱：`tsgexercise@gmail.com`
- 主题：`CS5285 PS2 EncryptedMail 72510800`
- 实际发送的 inline OpenPGP 正文：`gmail_signed_encrypted.asc`
- 签名加密前的原始正文：`gmail_plaintext.txt`
- 个人公钥附件：`chen_baizheng_public.asc`

GnuPG 使用个人 RSA 密钥及 SHA-256 签名，然后加密给课程公钥和个人加密子密钥。完整 ASCII armor 密文通过 Gmail 纯文本模式作为邮件正文发送，个人公钥另行附加。签名保护原始正文，另附公钥不在该正文签名的覆盖范围内。

个人主密钥指纹：

```text
D23F 35DC 5F43 B5CF 3013 5D30 8D14 743B 5DAE C04B
```

课程主密钥指纹：

```text
BA96 EA4D 6A98 834F 2F39 0407 537A F708 04CC 7A2A
```

发送前的本地验证确认明文逐字节还原、个人签名有效，并包含课程加密子密钥 `D976ABFD68D65913`。验证日志中 “Unsent” 表示当时尚处于发送前验证阶段；发送后的用户确认及密文 SHA-256 另存于提交记录。尚无助教接收、解密或验签回执。

课程公钥在 Thunderbird 中通过复制完整公钥块并从剪贴板导入成功。个人私钥及口令保留在仓库外的本机受限目录，未包含在本目录或邮件附件中。
