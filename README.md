# msime-seed-dicts（水杉种子词库）

水杉输入法 Windows 版（MSIME-Windows）本地词库构建所需的全部源数据，从 [metasequoiaime/msime-dictionary](https://github.com/metasequoiaime/msime-dictionary) 提交 `3e20ff0`（#156）逐字节迁出。拼音部分只用 `sources/pinyin-next/`，不再带 rime-ice、万象原表等旧拼音源。

目录与 msime-dictionary 保持相同的相对路径。把本仓克隆到 MSIME-Windows 的同级目录，MSIME-Windows 的 `scripts/build-dictionary.py`（以及调用它的 `installer/Invoke-LocalTest.ps1`、`installer/package-simplysign.ps1`、`scripts/prepare-package-inputs.ps1`）默认就读这里：

```sh
git clone https://github.com/metasequoiaime/msime-seed-dicts.git ../msime-seed-dicts
python scripts/build-dictionary.py                                 # 在 MSIME-Windows 里运行
python scripts/build-dictionary.py --dictionary D:/msime-seed-dicts  # 或显式指定，也可设环境变量 MSIME_DICTIONARY
```

MSIME-Windows 的 `scripts/generate-english-extras.py`（英文音标与短语）和 `scripts/check-symbol-rendering.py`（符号剔除表）也默认写回本仓。

## 内容

| 路径 | 用途 | 产物 |
| --- | --- | --- |
| `sources/pinyin-next/base/` | 拼音基础词库：`1-chars.txt` … `8plus-chars.txt` 按字数拆分，`letters.txt` 是含字母的词 | `msime.db` 全拼表、字母词表 |
| `sources/pinyin-next/packs/` | 按领域划分的拼音种子词库（专业、学校、作品、地名、人名、品牌等），按需导入，不进基础构建 | — |
| `custom/words.txt` | 人工拼音词条，`词<TAB>全拼<TAB>权重` | `msime.db` |
| `sources/wubi/` | 86（极点 + 补充）、98（原表 + fcitx + 补充）、新世纪（原表 + 补充）五笔表 | `msime.db` 五笔表 |
| `sources/english/`、`custom/english.txt` | 英文候选（rime-ice 英文、补充、SCOWL、Google 词频）、音标、ECDICT 短语 | `english.db` |
| `sources/cn-en/`、`custom/translations.txt` | 中译英释义与人工翻译覆盖 | `english.db` |
| `sources/symbols/` | 万象符号表、codex 符号名、Windows 无法显示的符号剔除表、符号拼音名称表 | `others.db` |
| `sources/japanese/` | Mozc OSS 日文词库与连接矩阵 | `dict_japanese.dat` |
| `sources/zhuyin/` | libchewing-data 与 McBopomofo 注音词库 | 注音词库 |
| `upstream.lock.json` | 上述上游原样文件与生成补充表的大小、SHA-256 和上游提交 | 构建时校验 |

emoji、颜文字、读音纠错、ECDICT、SCOWL Aspell 包和 jp_sela 不在本仓，由 MSIME-Windows 的 `scripts/dictionary_build/inputs.lock.json` 固定并在构建时下载。

## 约定

- 文件逐字节保存：`.gitattributes` 的 `* -text` 让 Git 不转换换行符；部分文件是 CRLF，`sources/wubi/wubi98.txt` 是 UTF-16LE。不要全量格式化、转换编码或换行符。
- 上游原样文件和生成的补充表由 `upstream.lock.json` 按 SHA-256 固定，不手工编辑；更新时整份替换并刷新锁记录。
- 来源与许可见 `NOTICE.md`（从 msime-dictionary 原样复制，其中也描述了本仓未迁出的文件）。
