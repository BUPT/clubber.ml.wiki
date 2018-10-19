大家所做的论文笔记可以通过如下方式上传到博客（<https://bupt.github.io/awesome-chatbot/>）。

### 上传地址
#### 论文笔记正式无差版本上传地址
<https://github.com/BUPT/awesome-chatbot/tree/master/docs/posts>
#### 论文笔记草稿待修改版本上传地址
<https://github.com/BUPT/awesome-chatbot/tree/master/docs/drafts>

### 上传格式
1. 根据论文笔记所属领域将笔记存放在合理的文件夹内
2. 笔记markdown命名格式为： XXXX-XX-XX-paper-title-in-lower-case.md。"XXXX-XX-XX"为年月日；为了统一规范论文名建议一律小写。
3. markdown文件头命名规范： 注意categories字段需要首字母大写并且与所在文件夹名称相同。tags字段需要小写。
``` js
---
title: your_file_title
comments: true
mathjax: true
categories:
  - *
tags:
  - *
  - *
---
```
Example:
``` js
---
title: 胶囊（Capsule）网络
comments: true
mathjax: true
categories:
  - Classical_paper
tags:
  - capsule
  - dynamic_routing
---
```

### tricks
1. 如果有特殊原因需要给博客添加密码可见，请在文件头添加`password`字段并设置为`True`
Example:
``` js
---
title: 变分自编码器及其应用
comments: true
mathjax: true
categories:
  - VAE
tags:
  - note
  - code

password: true
---
```

2. 重点在最后：鉴于大家有上传笔记版论文pdf文件的需要，插入pdf方法如下：
    1. 在笔记中添加代码：`{% pdf https://url_to_your_pdf %}`。注意：建议添加pdf文件到谷歌云盘之上，稳定可靠。
    2. Example:
       {% pdf https://drive.google.com/file/d/1mA1dSM1q-12pfpr75842DWO0zcvsIFbt/preview %}


