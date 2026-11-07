# PS2 答案与实验材料

- `ps2_2026_answer.en.pdf`：英文提交答案。
- `ps2_2026_answer.zh-CN.pdf`：中文对应答案。
- 同名 `.tex`：可编辑的 LaTeX 源文件。
- `evidence/`：编译所需的三张实验截图，以及真实实验日志、计时、证书查询、口令复算和最终邮件验签记录。
- `pgp/`：实际发送的加密签名正文、原始明文、个人公钥及发送说明。

第 7 题已于 2026 年 11 月 7 日确认发送：因网络代理环境下 SMTP TLS 连接失败，最终使用 GnuPG 对正文签名并加密，再通过 Gmail 网页版发送。本地密码验证通过；尚无助教接收或解密回执。

两版 PDF 均可独立提交。截图展示 TextEdit 中的真实 hashcat 日志节选，并非实时终端界面；计时范围与实验限制已在答案中说明。

## 编译

在本目录执行，需要 XeLaTeX、latexmk 和 TeX Live 字体。网络拓扑图位于上一级 `docs/`，三张实验截图位于 `evidence/`，编译时应保留它们。

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error ps2_2026_answer.en.tex
latexmk -xelatex -interaction=nonstopmode -halt-on-error ps2_2026_answer.zh-CN.tex
```
