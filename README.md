> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

# earnings-card · Earnings Cards

### Enter a stock ticker, get a full set of earnings cards ready to post.

An Agent skill: it reads the latest (or a specific period you pick) SEC filing for a US-listed company and generates **7 magazine-quality cards**: one-line takeaway, where the money comes from, profit breakdown, margin trends, cash flow, management guidance — plus a landscape cover. There are also five more templates — big-number poster, tweet screenshot, full income statement, YoY comparison, scoreboard — across 12 styles.

**简体中文** · [English](./README.en.md) · [**Online generator: enter a ticker and get cards →**](https://earningscard.tech/) · [Magnificent Seven gallery](https://earningscard.tech/gallery/)

![Tests](https://github.com/TTNAN/earnings-card/actions/workflows/test.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-151515?style=flat-square)
![Data](https://img.shields.io/badge/数据-SEC%20EDGAR-151515?style=flat-square)
![API key](https://img.shields.io/badge/API%20key-不需要-1E7A4C?style=flat-square)
![Works with](https://img.shields.io/badge/适用-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20任意%20Agent-6F6A60?style=flat-square)

![NVIDIA earnings cards](examples/zh/preview.png)

</div>

```
> 给 NVDA 做一套财报卡
```

That's it. The Agent pulls the quarterly report straight from SEC EDGAR, writes the one-line takeaway using nothing but the numbers, and outputs PNG, SVG, and an HTML summary page.

## Don't want to install anything? Use the online generator

**[earningscard.tech](https://earningscard.tech/)**: cards in three steps.

1. **Pick a stock**: type a ticker or a Chinese company name ("英伟达" works too) and it autocompletes; "Just reported" jumps straight to companies with the freshest filings, and below that is an earnings calendar for the next 14 days. Choose quarterly or annual, plus the exact fiscal year and quarter (last 8 quarters, 5 fiscal years).
2. **Pick a look**: 12 styles (with thumbnails), 4 aspect ratios (4:5 / 1:1 / 9:16 / 16:9), Chinese or English.
3. **Fine-tune**: tick which cards you want, edit the headline (it offers a few suggestions based on the data), set the @handle and avatar watermark, and save your usual settings as a preset.

The cards are drawn one by one in your browser. You can copy an image, download PNGs individually, grab everything as a ZIP in one click, and it also drafts a caption you can post as-is.

![Online generator](assets/site-zh.png)

- Free, no sign-up, nothing to install — hosted on GitHub Pages with no server. It opens fine from mainland China too (the rendering engine automatically picks the fastest mirror).
- What runs in the browser is this repo's own `render.py` (via Pyodide), so the cards come out identical to the command-line ones.
- Data is pre-fetched from SEC EDGAR every night by GitHub Actions. It currently covers 103 US stocks ([supported list](https://earningscard.tech/tickers/); the roster lives in [`tools/tickers.txt`](tools/tickers.txt) and can grow all the way to the S&P 500).
- Want to see complete sets already made: [Magnificent Seven gallery](https://earningscard.tech/gallery/).

---

## Why this exists

Every earnings season, the feed fills up with spreadsheets, adjectives from press releases, and terminal screenshots. What actually gets shared is **one image that shows at a glance what happened**.

earnings-card builds that image for you straight from the filing itself:

- **Official data only.** Every number comes from the report the company filed with the SEC
![十二种内置风格](examples/zh/styles.png)

`杂志米白` `墨黑` `极简黑白` `终端` `财经报纸` `小红书色块` `彭博橙` `苹果发布会` `赛博霓虹` `复古报纸` `莫兰迪` `毛玻璃渐变`，一句话切换：「用莫兰迪风格给 NVDA 做一套」。

想要自己的配色、字体、@账号和头像水印？写一个小 JSON 就行（[说明](skills/earnings-card/styles/README.md)）：

![自定义风格](examples/zh/custom-style.png)

## 安装

```bash
npx skills add TTNAN/earnings-card
```

或者把 `skills/earnings-card` 复制到你的 Agent skills 目录（Claude Code：`~/.claude/skills/`，Codex：`~/.codex/skills/`）。

需要 Python 3.9+。导出 PNG 需要 `pip install cairosvg`，不装也能输出 SVG 和 HTML。

SEC 要求每个请求带上联系方式，设置一次即可：

```bash
export SEC_USER_AGENT="your-name you@example.com"
```

## 用法

直接对 Agent 说：

```
给 NVDA 做一套中文财报卡
苹果最新财报，做成深色的
只要特斯拉的封面和现金流两张
Make an earnings card for AAPL
```

也可以自己跑脚本：

```bash
cd skills/earnings-card/scripts
python3 fetch_sec.py NVDA --out nvda.json
python3 render.py nvda.json --out NVDA --headline "营收同比翻倍，毛利率稳在 75%" --lang zh --png

# 年报（10-K）：全年数据、同比上一财年、近 5 年趋势；再换个方图比例
python3 fetch_sec.py NVDA --period annual --out nvda-fy.json
python3 render.py nvda-fy.json --out NVDA-FY --ratio 1:1 --png

# 历史某一期：按公司自己的财年编号（或按截止日期）选；--list 列出有哪些期
python3 fetch_sec.py NVDA --list
python3 fetch_sec.py NVDA --fy 2026 --fq 2 --out nvda-26q2.json
python3 render.py nvda-26q2.json --out NVDA-26Q2 --style morandi --cards cover,poster,yoy,score --png
```

`fetch_sec.py --period quarter|annual`：默认季报；`annual` 读年报 10-K，卡片上的「季度」会自动换成「财年」，指引卡只有季报才有。`--fy 2026 --fq 2` 或 `--period-end 2025-07-27` 选历史上的某一期，趋势图截止到那一期。

| 参数 | 作用 |
|---|---|
| `--lang en\|zh` | 英文或中文 |
| `--ratio 4:5\|1:1\|9:16\|16:9` | 图片比例：竖版（默认，1080×1350）、方图、长图（Stories）、横版（1920×1080） |
| `--style light\|dark\|mono\|terminal\|salmon\|pop\|bloomberg\|keynote\|neon\|vintage\|morandi\|glass` 或 `my-style.json` | 十二种内置风格，或你自己的配色、字体、水印 |
| `--cards cover,mix,profit,trend,cash,guide,wide` | 选择要哪几张；另有 `poster,post,income,yoy,score` 五种模板可加 |
| `--period quarter\|annual`、`--fy`/`--fq`、`--period-end` | 用在线生成器的多期数据文件（`docs/data/NVDA.json`）时，选季报/年报和具体哪一期 |
| `--guidance guidance.json` | 加上指引卡（Agent 从财报新闻稿里整理） |
| `--labels labels.json` | 给分部改名，比如翻成中文 |
| `--png` | 同时导出 PNG |

## 原理

```
股票代码 ─▶ SEC EDGAR companyfacts ─▶ 近 8 季 GAAP 数据
        └▶ 10-Q/10-K 原始 XBRL     ─▶ 分业务、分地区营收
        └▶ 8-K 财报新闻稿          ─▶ 指引原文 ─▶ Agent 整理成数字
                                        │
                        Agent 只根据数据写一句结论
                                        │
                        render.py ─▶ 7 张卡 · SVG · PNG · HTML
```

- 第四季度和单季现金流按标准方法推算（全年减前三季、累计值差分），并标注为推算。
- 分部拆分会自动挑出加总等于总营收、颗粒度最细的一组，不会把小计重复算进去。

## 限制

- 仅支持在 SEC 申报的美股公司，A 股、港股在路线图上。
- GAAP 口径，可能和新闻稿里的调整后数字不同。
- 季报模式下，财年第四季度是推算值（全年减前三季），没有单季分部数据，这张卡会跳过；年报模式有全年分部数据。
- 在线生成器只覆盖预先拉好数据的股票（目前 103 只），每只保留最近 8 个季度和 5 个财年，银行等个别公司的季度数据标签特殊，可能只有年报。
- 只有公司在新闻稿里给出数字指引时才有指引卡。苹果、微软、特斯拉只在电话会上讲，这张卡会自动跳过。

## 开发

数字对不对是这个项目的命，所以每张卡上印出来的每个数字都有金标测试（`tests/golden`），分部拆分逻辑另有单测。不需要装任何依赖：

```bash
python3 -m unittest discover -s tests
```

`python3 tools/check_layout.py` 会把所有样例 × 4 种比例 × 12 种风格 × 12 种卡片 × 中英文都渲染一遍（`--data` 则跑 `docs/data` 里每只股票的每一期），检查有没有文字出界或互相重叠（需要装好字体才准）。`python3 tools/build_data.py NVDA` 生成在线生成器用的数据（`docs/data/`）。

有意改动卡片后，用 `UPDATE_GOLDEN=1` 重新生成快照，并在 PR 里说明变化。

## 路线图

- [ ] 对比市场一致预期，看超预期还是不及预期（自带预期值）
- [ ] 银行、保险公司专用版式
- [x] [七巨头财报在线画廊](https://earningscard.tech/gallery/)
- [x] [在线生成器](https://earningscard.tech/)：输入代码、选风格比例水印，浏览器里直接出图
- [x] 年报模式、四种图片比例
- [x] 选历史财年 / 季度，五种新模板，十二种风格
- [x] 中文名搜索、刚出财报快捷入口、财报日历、复制图片和配文
- [ ] A 股、港股

欢迎在 issue 里提想法和 bug。

## 请我喝杯咖啡

如果这个项目帮你省了点时间，欢迎请我喝杯咖啡。☕

| 微信赞赏码 |
| -------- |
| <img src="assets/wechat-pay.png" width="220"> |

## 协议

MIT，见 [LICENSE](LICENSE)。不构成投资建议。


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
