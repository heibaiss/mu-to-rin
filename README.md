[README.md](https://github.com/user-attachments/files/35474377/README.md)
# MuNET → RinNET 存档转换工具 (CHUNITHM)

> [!CAUTION]
> ⚠️ <u>**转换前必须先备份 RinNET 和 MuNET 的存档，切勿删除旧存档！**</u> ⚠️  
> ⚠️ <u>**转换前必须先备份 RinNET 和 MuNET 的存档，切勿删除旧存档！**</u> ⚠️  
> ⚠️ <u>**转换前必须先备份 RinNET 和 MuNET 的存档，切勿删除旧存档！**</u> ⚠️

把 MuNET 导出的中二节奏（SDHD）`.json` 存档转成 RinNET 能直接导入的格式。所有操作都在浏览器本地完成，不会上传任何文件或卡号。

补回 20 位 Aime 卡号、清掉 MuNET 导出里多余的数据库字段，并把不兼容的键名和时间格式修好。

## 使用

打开 GitHub Pages 网页，或者把 `index.html` 下载到本地双击打开就行：

1. 先从 RinNET 和 MuNET 分别导出备份好原存档
2. 把 MuNET 导出的 `.json` 拖进页面
3. 填入目标 RinNET 存档内账号的 20 位卡号（其他选项保持默认即可）
4. 点「转换并下载 RinNET 存档」，拿生成的 `*_rinnet.json` 去导入 RinNET
