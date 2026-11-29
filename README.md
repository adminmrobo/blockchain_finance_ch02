**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 블록체인 편 2장 「블록체인 기술」

연구실 해설 대시보드 시리즈의 블록체인 편 둘째 장입니다. 박사·하루(조수)·초파리 연구원·주판봇이 진행하는 인터랙티브 해설 페이지 7편과 목차로 이루어져 있습니다. 1장 「장부의 진화」가 "모두가 장부를 나눠 든다"에서 끝났다면, 2장은 그 장부의 부품(블록, 해시, 해시 사슬, 이력, 채굴, 난이도와 확정)을 하나씩 엽니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 보는 법
- `index.html`을 브라우저로 열면 목차가 나옵니다. 설치나 서버가 필요 없습니다.
- GitHub Pages로 공개하려면 저장소 설정에서 Pages를 켜고 루트(`/`)를 고르면 됩니다.
- 외부 요청은 글꼴(Google Fonts) 하나뿐이고, 브라우저 저장소는 쓰지 않습니다.
- 페이지의 해시는 모두 브라우저에서 실제 SHA-256으로 계산합니다(외부 라이브러리 없음).

## 구성
| 파일 | 내용 | 대결 결과 |
|---|---|---|
| `index.html` | 2장 목차, 사다리 한 장 요약, 대결 결산 | — |
| `2-01_block-bundle.html` | 블록: 거래를 묶는 단위와 머리글 | R 주판봇 승 |
| `2-02_hash-fingerprint.html` | 해시: 데이터의 지문 (눈사태 효과, 단방향, 대입 공격) | F 초파리 승 |
| `2-03_hash-chain.html` | 해시 사슬: 고치면 뒤가 모두 어긋난다 | X 주판봇 실격 |
| `2-04_history-not-database.html` | 데이터베이스가 아닌 이력 | R 주판봇 승 |
| `2-05_provenance-cases.html` | 이력 관리 사례: 고등어·쇠고기·부동산 | F 초파리 승 |
| `2-06_mining-race.html` | 채굴: 직접 SHA-256 채굴, 계산력 경주와 보상 | R 주판봇 승 |
| `2-07_difficulty-and-confirmation.html` | 난이도 조정과 확정 깊이 (백서 11절 공격 확률) | F 초파리 승 |
| `assets/lab.css` · `assets/lab.js` | 공용 디자인·스크립트 (도우미, SHA-256, 캐릭터, 용어, 퀴즈, 대결, 지식 색인, 꾸러미) | |
| `assets/sprites.js` | 캐릭터 표정 그림 (공식 저장소 팩에서 이 장에 쓰는 것만, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | 편마다 이미지 제작 명세서 (외부 의뢰 프롬프트 포함) | |
| `docs/IMG_2-00_index.md` | 장 공용 이미지 명세서 | |
| `docs/KG_00_registry.json` | 블록체인 편 지식 그래프 ID 등록부 v0.2 (1장 + 2장, 3장이 이어 씀) | |
| `_build/` | 페이지를 만든 생성 스크립트 (참고용, 지워도 페이지는 동작) | |

대결 결산: 초파리 4승(실격승 1번 포함), 주판봇 3승, 무승부 0.

각 편 맨 끝의 "온톨로지·서지 꾸러미"에서 그 편의 지식 그래프(JSON·JSON-LD·Turtle·CSV)와 참고문헌(CSL-JSON·BibTeX·RIS)을 ZIP으로 내려받을 수 있습니다.

## 자료
- 강의 교안 「4차산업시대의 금융 — 블록체인의 원리 · 블록체인 서비스 사례 · 블록체인과 비트코인」 p.14–30 (저자·연도 표기 없음, PDF 생성일 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3·4·5·6·7·11절 (대학 강의 자료실 사본으로 본문 확인)
- 캐릭터 그림: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 채워 넣을 것
- 라이선스, 공개 주소 (각 편 `page-meta`와 꾸러미의 확인 필요 목록에 빈칸으로 표시됨)
- 대표 배경 그림 8장 (`docs/` 명세서의 외부 의뢰 묶음) — 없어도 페이지는 완성 상태
- 1장 저장소 주소를 정하면 각 편의 "이전 장" 표시에 링크를 걸 수 있습니다

저자: 안상선 · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain series Chapter 2 "Blockchain technology"

This is the second chapter of the Blockchain series in the lab commentary dashboard collection. It has seven interactive explainer pages and an index, led by the Doctor, Haru (assistant), the Fruit Fly Researcher, and AbaBot. Chapter 1 "Evolution of the ledger" ended with "everyone holds the ledger"; Chapter 2 opens its parts one by one (blocks, hashes, hash chains, history, mining, difficulty and confirmation).

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to a Korean page, if your browser language is a supported language, it moves to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (or the matching code) to the end of the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## How to use
- Open `index.html` in a browser to see the contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is Google Fonts; the browser's storage is not used.
- All hashes on the pages are computed in the browser with real SHA-256 (no external library).

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 2 contents, one-page ladder summary, showdown summary | — |
| `2-01_block-bundle.html` | Blocks: the unit that bundles transactions and its header | R AbaBot wins |
| `2-02_hash-fingerprint.html` | Hashes: fingerprints of data (avalanche effect, one-way, brute-force attacks) | F Fruit fly wins |
| `2-03_hash-chain.html` | Hash chains: change one and everything after breaks | X AbaBot disqualified |
| `2-04_history-not-database.html` | History, not database | R AbaBot wins |
| `2-05_provenance-cases.html` | History management cases: mackerel, beef, real estate | F Fruit fly wins |
| `2-06_mining-race.html` | Mining: direct SHA-256 mining, hashrate race and rewards | R AbaBot wins |
| `2-07_difficulty-and-confirmation.html` | Difficulty adjustment and confirmation depth (whitepaper section 11 attack probability) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts (helpers, SHA-256, characters, terms, quizzes, showdowns, knowledge index, package) | |
| `assets/sprites.js` | Character expression art (only what this chapter uses from the official repository pack, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Per-part image specifications (including external commission prompts) | |
| `docs/IMG_2-00_index.md` | Chapter shared image specifications | |
| `docs/KG_00_registry.json` | Blockchain series knowledge graph ID register v0.2 (Chapters 1 + 2, continued by Chapter 3) | |
| `_build/` | Generation scripts that built the pages (for reference; pages work even if deleted) | |

Showdown summary: fruit fly 4 wins (including 1 disqualification win), AbaBot 3 wins, 0 draws.

From the "Ontology & bibliography package" at the end of each part, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture material "Finance in the Fourth Industrial Age — Principles of blockchain · Blockchain service cases · Blockchain and Bitcoin" pp. 14–30 (no author or year listed, PDF generated 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 3, 4, 5, 6, 7, and 11 (text checked against a university course library copy)
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License, public address (shown as blanks in each page's `page-meta` and in the needs-checking list of the bundle)
- 8 representative background images (external commission set in the `docs/` specifications) — pages are complete without them
- Once the Chapter 1 repository address is set, each part's "previous chapter" link can point to it

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第2章「区块链技术」

这是研究室解读仪表板系列区块链篇的第二章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持，包含7篇交互式解读页面与目录。第1章「账本的演进」止于「大家各持一份账本」，第2章则拆开账本的零件（区块、哈希、哈希链、历史记录、挖矿、难度与确认）。

## 语言

本系列提供韩语原版与6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，将切换到对应语言版。直接以译本地址打开则保持不变。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 的形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 查看方法
- 用浏览器打开 `index.html` 即可看到目录。无需安装或服务器。
- 若要通过 GitHub Pages 公开，在仓库设置中开启 Pages 并选择根目录（`/`）即可。
- 外部请求仅有字体（Google Fonts）一项，不使用浏览器存储。
- 页面中的哈希全部在浏览器中用真正的 SHA-256 计算（不使用外部库）。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第2章目录、阶梯一图总结、对决总结 | — |
| `2-01_block-bundle.html` | 区块：打包交易的单位与表头 | R 算盘宝胜 |
| `2-02_hash-fingerprint.html` | 哈希：数据的指纹（雪崩效应、单向性、暴力尝试） | F 果蝇胜 |
| `2-03_hash-chain.html` | 哈希链：改一处，后面全部错位 | X 算盘宝失格 |
| `2-04_history-not-database.html` | 不是数据库而是历史记录 | R 算盘宝胜 |
| `2-05_provenance-cases.html` | 历史记录管理案例：青花鱼、牛肉、房产 | F 果蝇胜 |
| `2-06_mining-race.html` | 挖矿：直接用SHA-256挖矿，算力竞赛与奖励 | R 算盘宝胜 |
| `2-07_difficulty-and-confirmation.html` | 难度调整与确认深度（白皮书第11节攻击概率） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 共用设计与脚本（工具、SHA-256、角色、术语、测验、对决、知识索引、文献包） | |
| `assets/sprites.js` | 角色表情图（仅取本章所用，来自官方仓库图包，96px + 192px） | |
| `docs/IMG_2-0n_*.md` | 每篇的图像制作规格（含外部委托提示词） | |
| `docs/IMG_2-00_index.md` | 本章共用图像规格 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.2（第1章 + 第2章，第3章续写） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决总结：果蝇4胜（含1次失格胜），算盘宝3胜，平局0次。

每篇末尾的「本体·文献包」可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 课程讲义《4次产业时代的金融——区块链的原理 · 区块链服务案例 · 区块链与比特币》p.14–30（未标注作者与年份，PDF生成日期2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第3、4、5、6、7、11节（以大学课程资料库副本核对正文）
- 角色图像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充事项
- 许可证、公开地址（在各篇 `page-meta` 与文献包的待核实清单中以空白标示）
- 8张代表性背景图（`docs/` 规格中的外部委托组）——即使没有，页面也已完整
- 确定第1章仓库地址后，即可在各篇的「上一章」标记处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# ブロックチェーン編 第2章「ブロックチェーン技術」

研究室解説ダッシュボードシリーズのブロックチェーン編の第2章です。博士・ハル（助手）・ショウジョウバエ研究員・アバボットが進める対話型の解説ページ7編と目次で構成されています。第1章「台帳の進化」が「みんなが台帳を分けて持つ」で終わったとすれば、第2章はその台帳の部品（ブロック、ハッシュ、ハッシュチェーン、履歴、採掘、難易度と確定）を一つずつ開きます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ると、ブラウザの言語が対応言語のときその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 見方
- `index.html` をブラウザで開くと目次が出ます。インストールやサーバーは要りません。
- GitHub Pagesで公開するには、リポジトリの設定でPagesをオンにし、ルート（`/`）を選びます。
- 外部へのリクエストはフォント（Google Fonts）だけで、ブラウザのストレージは使いません。
- ページのハッシュはすべてブラウザで実際のSHA-256として計算します（外部ライブラリなし）。

## 構成
| ファイル | 内容 | 対決の結果 |
|---|---|---|
| `index.html` | 第2章の目次、ラダーの一枚要約、対決の集計 | — |
| `2-01_block-bundle.html` | ブロック：取引をまとめる単位とヘッダー | R アバボット勝ち |
| `2-02_hash-fingerprint.html` | ハッシュ：データの指紋（雪崩効果、一方向性、総当たり攻撃） | F ショウジョウバエの勝ち |
| `2-03_hash-chain.html` | ハッシュチェーン：直すと後ろがすべてずれる | X アバボット失格 |
| `2-04_history-not-database.html` | データベースではなく履歴 | R アバボット勝ち |
| `2-05_provenance-cases.html` | 履歴管理の事例：サバ・牛肉・不動産 | F ショウジョウバエの勝ち |
| `2-06_mining-race.html` | 採掘：実際にSHA-256で採掘、計算力の競争と報酬 | R アバボット勝ち |
| `2-07_difficulty-and-confirmation.html` | 難易度調整と確定の深さ（ホワイトペーパー11節の攻撃確率） | F ショウジョウバエの勝ち |
| `assets/lab.css` · `assets/lab.js` | 共通のデザイン・スクリプト（補助関数、SHA-256、キャラクター、用語、クイズ、対決、知識索引、パッケージ） | |
| `assets/sprites.js` | キャラクターの表情画像（公式リポジトリのパックから、この章で使うものだけ、96px＋192px） | |
| `docs/IMG_2-0n_*.md` | 編ごとの画像制作仕様書（外部依頼用のプロンプトを含む） | |
| `docs/IMG_2-00_index.md` | 章の共通画像仕様書 | |
| `docs/KG_00_registry.json` | ブロックチェーン編の知識グラフIDの登録簿 v0.2（第1章＋第2章、第3章が引き継ぐ） | |
| `_build/` | ページを作った生成スクリプト（参考用、消してもページは動く） | |

対決の集計：ショウジョウバエ4勝（失格勝ち1回を含む）、アバボット3勝、引き分け0。

各編の最後の「オントロジー・書誌パッケージ」から、その編の知識グラフ（JSON・JSON-LD・Turtle・CSV）と参考文献（CSL-JSON・BibTeX・RIS）をZIPでダウンロードできます。

## 資料
- 講義資料「4次産業時代の金融 — ブロックチェーンの原理・ブロックチェーンサービスの事例・ブロックチェーンとビットコイン」p.14–30（著者・年の表記なし、PDF作成日2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3・4・5・6・7・11節（大学の講義資料室の写しで本文を確認）
- キャラクター画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 埋めること
- ライセンス、公開アドレス（各編の `page-meta` とパッケージの要確認リストに空欄で表示）
- 代表の背景画像8枚（`docs/` 仕様書の外部依頼セット）— なくてもページは完成状態
- 第1章のリポジトリのアドレスを決めれば、各編の「前の章」表示にリンクを張れます

著者：安相善 · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 2-bob «Blokcheyn texnologiyasi»

Tadqiqot xonasi sharh paneli seriyasining blokcheyn boʻlimidagi ikkinchi bob. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradigan 7 ta interaktiv sharh sahifasi va mundarijadan iborat. 1-bob «Daftar rivoji» «Hamma daftarni birgalikda tutadi» bilan tugagan boʻlsa, 2-bob shu daftarning qismlarini (blok, xesh, xesh zanjiri, tarix, mayning, qiyinlik va tasdiqlash) birma-bir ochadi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash: yuqori menyudagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻriladi
- `index.html` ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborda Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- Sahifadagi barcha xeshlar brauzerda haqiqiy SHA-256 bilan hisoblanadi (tashqi kutubxonasiz).

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijalari |
|---|---|---|
| `index.html` | 2-bob mundarijasi, narvonning bir varaqli xulosasi, bellashuv natijasi | — |
| `2-01_block-bundle.html` | Blok: bitimlarni bogʻlash birligi va sarlavha | R AbaBot gʻolib |
| `2-02_hash-fingerprint.html` | Xesh: maʼlumotning barmoq izi (lavina effekti, bir yoʻnalishli, lugʻat hujumi) | F Pashsha gʻolib |
| `2-03_hash-chain.html` | Xesh zanjiri: oʻzgartirsangiz orqasi buziladi | X AbaBot diskvalifikatsiya |
| `2-04_history-not-database.html` | Maʼlumotlar bazasi emas, tarix | R AbaBot gʻolib |
| `2-05_provenance-cases.html` | Tarix boshqaruvi holatlari: skumbriya, mol goʻshti, uy-joy | F Pashsha gʻolib |
| `2-06_mining-race.html` | Mayning: SHA-256 ni oʻzingiz mayning qilish, hisoblash poygasi va mukofot | R AbaBot gʻolib |
| `2-07_difficulty-and-confirmation.html` | Qiyinlik sozlash va tasdiqlash chuqurligi (whitepaper 11-boʻlim hujum ehtimoli) | F Pashsha gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar (yordamchilar, SHA-256, personajlar, atamalar, testlar, bellashuv, bilimlar indeksi, toʻplam) | |
| `assets/sprites.js` | Personaj ifoda rasmlari (rasmiy ombor paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Har bir qism uchun tasvir texnik topshirigʻi (tashqi buyurtma promptlari bilan) | |
| `docs/IMG_2-00_index.md` | Bob uchun umumiy tasvir topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.2 (1-bob + 2-bob, 3-bob davom ettiradi) | |
| `_build/` | Sahifalarni yaratgan generatsiya skriptlari (maʼlumot uchun, oʻchirilsa ham sahifalar ishlaydi) | |

Bellashuv natijasi: pashsha tadqiqotchisi 4 gʻalaba (diskvalifikatsiya gʻalabasi 1 ta bilan), AbaBot 3 gʻalaba, durang 0.

Har bir qism oxiridagi «Ontologiya va bibliografiya toʻplami»dan oʻsha qismning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — blokcheyn tamoyillari · blokcheyn xizmati holatlari · blokcheyn va bitcoin» darsnomasi, p.14–30 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3, 4, 5, 6, 7, 11-boʻlimlar (universitet kutubxonasi nusxasi boʻyicha matn tekshirildi)
- Personaj rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirilishi kerak
- Litsenziya, ochiq manzil (har bir qismning `page-meta` va toʻplamdagi «tekshirish kerak» roʻyxatida boʻsh joy sifatida belgilangan)
- Asosiy fon rasmlari 8 ta (`docs/` topshirigʻi toʻplami) — boʻlmasa ham sahifalar tayyor
- 1-bob ombori manzili belgilangach, har bir qismdagi «oldingi bob» belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 2 «Технология блокчейна»

Вторая глава раздела о блокчейне в серии «Исследовательская панель разбора». Состоит из семи интерактивных разборов и оглавления, которые ведут Доктор, Хару (ассистент), Исследователь-дрозофила и АбаБот. Глава 1 «Эволюция книги» закончилась на «все держат книгу на руках», а глава 2 вскрывает детали этой книги: блок, хэш, цепочку хэшей, историю, майнинг, сложность и подтверждение.

## Язык

Серия доступна на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 «Язык» или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этот язык. Если вы зашли по адресу перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос — только шрифт (Google Fonts). Браузерное хранилище не используется.
- Все хэши на страницах считаются в браузере настоящим SHA-256 (без внешних библиотек).

## Состав
| Файлы | Содержание | Результаты поединков |
|---|---|---|
| `index.html` | Оглавление главы 2, краткая лестница, итоги поединков | — |
| `2-01_block-bundle.html` | Блок: единица группировки сделок и заголовок | R Победил АбаБот |
| `2-02_hash-fingerprint.html` | Хэш: отпечаток данных (лавинный эффект, односторонность, атака подбором) | F Победила дрозофила |
| `2-03_hash-chain.html` | Цепочка хэшей: исправишь — всё после разойдётся | X АбаБот дисквалифицирован |
| `2-04_history-not-database.html` | История, а не база данных | R Победил АбаБот |
| `2-05_provenance-cases.html` | Кейсы истории: скумбрия, говядина, недвижимость | F Победила дрозофила |
| `2-06_mining-race.html` | Майнинг: настоящий SHA-256 своими руками, гонка мощности и награда | R Победил АбаБот |
| `2-07_difficulty-and-confirmation.html` | Регулировка сложности и глубина подтверждения (расчёт атаки из раздела 11 white paper) | F Победила дрозофила |
| `assets/lab.css` · `assets/lab.js` | Общие дизайн и скрипты (помощники, SHA-256, персонажи, термины, викторина, поединки, индекс знаний, пакет) | |
| `assets/sprites.js` | Изображения выражений персонажей (только те, что нужны этой главе, из общего набора, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Спецификации изображений для каждого разбора (включая внешние промпты) | |
| `docs/IMG_2-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.2 (главы 1 и 2, продолжается в главе 3) | |
| `_build/` | Скрипт генерации страниц (для справки, удаление не ломает страницы) | |

Итоги поединков: дрозофила 4 победы (включая 1 по дисквалификации), АбаБот 3, ничьих 0.

В блоке «Пакет онтологии и библиографии» в конце каждого разбора можно скачать граф знаний этого разбора (JSON · JSON-LD · Turtle · CSV) и список литературы (CSL-JSON · BibTeX · RIS) в виде ZIP.

## Источники
- Учебные материалы «Финтех в 4-ю промышленную эпоху — принципы блокчейна, кейсы сервисов блокчейна, блокчейн и биткоин», стр. 14–30 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 3, 4, 5, 6, 7, 11 (текст сверен по копии из университетского электронного архива)
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно дописать
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждого разбора и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (внешний заказ по спецификации `docs/`) — без них страницы уже готовы
- Когда определим адрес репозитория главы 1, в блоке «предыдущая глава» каждого разбора можно поставить ссылку

Автор: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần Blockchain Chương 2 «Công nghệ blockchain»

Đây là chương thứ hai của phần Blockchain trong loạt Bảng điều khiển giải thích phòng thí nghiệm. Gồm 7 trang giải thích tương tác và mục lục do Tiến sĩ, Trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Chương 1 «Sự tiến hóa của sổ cái» kết thúc ở «mọi người cầm một bản sổ cái»; Chương 2 mở từng bộ phận của sổ cái (khối, băm, chuỗi băm, lịch sử, đào, độ khó và xác nhận).

## Ngôn ngữ

Loạt này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong ô 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Vào bằng địa chỉ bản dịch thì mở luôn.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công bố bằng GitHub Pages, bật Pages trong cài đặt kho và chọn gốc (`/`).
- Yêu cầu bên ngoài chỉ có phông chữ (Google Fonts); không dùng bộ nhớ lưu trữ của trình duyệt.
- Mọi băm trên trang đều được tính bằng SHA-256 thật trong trình duyệt (không dùng thư viện ngoài).

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 2, tóm tắt thang trên một trang, kết quả đối đầu | — |
| `2-01_block-bundle.html` | Khối: đơn vị gom giao dịch và phần đầu | R AbaBot thắng |
| `2-02_hash-fingerprint.html` | Băm: dấu vân tay dữ liệu (hiệu ứng tuyết lở, một chiều, tấn công đối chiếu) | F Ruồi giấm thắng |
| `2-03_hash-chain.html` | Chuỗi băm: sửa một khối là phần sau đều lệch | X AbaBot bị loại |
| `2-04_history-not-database.html` | Lịch sử chứ không phải cơ sở dữ liệu | R AbaBot thắng |
| `2-05_provenance-cases.html` | Ví dụ quản lý lịch sử: cá thu, thịt bò, bất động sản | F Ruồi giấm thắng |
| `2-06_mining-race.html` | Đào: đào SHA-256 trực tiếp, cuộc đua năng lực và phần thưởng | R AbaBot thắng |
| `2-07_difficulty-and-confirmation.html` | Điều chỉnh độ khó và độ sâu xác nhận (xác suất tấn công mục 11 sách trắng) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung (công cụ, SHA-256, nhân vật, thuật ngữ, câu đố, đối đầu, chỉ mục tri thức, gói) | |
| `assets/sprites.js` | Ảnh biểu cảm nhân vật (chỉ phần dùng trong chương này từ bộ tệp chính thức, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_2-00_index.md` | Đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần Blockchain v0.2 (Chương 1 + 2; Chương 3 tiếp nối) | |
| `_build/` | Script tạo trang (tham khảo, xóa đi trang vẫn chạy) | |

Kết quả đối đầu: Ruồi giấm 4 thắng (kể cả 1 thắng do bị loại), AbaBot 3 thắng, hòa 0.

Ở cuối mỗi phần, mục «Gói bản thể học · thư mục» cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý của blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin», tr.14–30 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Mục 3·4·5·6·7·11 (đối chiếu nội dung từ bản sao của thư viện học liệu)
- Ảnh nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần điền thêm
- Giấy phép, địa chỉ công bố (được đánh dấu trống trong `page-meta` của từng phần và danh sách «cần kiểm tra» của gói)
- 8 ảnh nền đại diện (gói thuê ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi có địa chỉ kho Chương 1, có thể gắn liên kết vào mục «chương trước» của mỗi phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Blockchain series Chapter 2 "Blockchain technology"

This is the second chapter of the Blockchain series in the lab commentary dashboard collection. It has seven interactive explainer pages and an index, led by the Doctor, Haru (assistant), the Fruit Fly Researcher, and AbaBot. Chapter 1 "Evolution of the ledger" ended with "everyone holds the ledger"; Chapter 2 opens its parts one by one (blocks, hashes, hash chains, history, mining, difficulty and confirmation).

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to a Korean page, if your browser language is a supported language, it moves to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (or the matching code) to the end of the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## How to use
- Open `index.html` in a browser to see the contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is Google Fonts; the browser's storage is not used.
- All hashes on the pages are computed in the browser with real SHA-256 (no external library).

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 2 contents, one-page ladder summary, showdown summary | — |
| `2-01_block-bundle.html` | Blocks: the unit that bundles transactions and its header | R AbaBot wins |
| `2-02_hash-fingerprint.html` | Hashes: fingerprints of data (avalanche effect, one-way, brute-force attacks) | F Fruit fly wins |
| `2-03_hash-chain.html` | Hash chains: change one and everything after breaks | X AbaBot disqualified |
| `2-04_history-not-database.html` | History, not database | R AbaBot wins |
| `2-05_provenance-cases.html` | History management cases: mackerel, beef, real estate | F Fruit fly wins |
| `2-06_mining-race.html` | Mining: direct SHA-256 mining, hashrate race and rewards | R AbaBot wins |
| `2-07_difficulty-and-confirmation.html` | Difficulty adjustment and confirmation depth (whitepaper section 11 attack probability) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts (helpers, SHA-256, characters, terms, quizzes, showdowns, knowledge index, package) | |
| `assets/sprites.js` | Character expression art (only what this chapter uses from the official repository pack, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Per-part image specifications (including external commission prompts) | |
| `docs/IMG_2-00_index.md` | Chapter shared image specifications | |
| `docs/KG_00_registry.json` | Blockchain series knowledge graph ID register v0.2 (Chapters 1 + 2, continued by Chapter 3) | |
| `_build/` | Generation scripts that built the pages (for reference; pages work even if deleted) | |

Showdown summary: fruit fly 4 wins (including 1 disqualification win), AbaBot 3 wins, 0 draws.

From the "Ontology & bibliography package" at the end of each part, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture material "Finance in the Fourth Industrial Age — Principles of blockchain · Blockchain service cases · Blockchain and Bitcoin" pp. 14–30 (no author or year listed, PDF generated 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 3, 4, 5, 6, 7, and 11 (text checked against a university course library copy)
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License, public address (shown as blanks in each page's `page-meta` and in the needs-checking list of the bundle)
- 8 representative background images (external commission set in the `docs/` specifications) — pages are complete without them
- Once the Chapter 1 repository address is set, each part's "previous chapter" link can point to it

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain series Chapter 2 "Blockchain technology"

This is the second chapter of the Blockchain series in the lab commentary dashboard collection. It has seven interactive explainer pages and an index, led by the Doctor, Haru (assistant), the Fruit Fly Researcher, and AbaBot. Chapter 1 "Evolution of the ledger" ended with "everyone holds the ledger"; Chapter 2 opens its parts one by one (blocks, hashes, hash chains, history, mining, difficulty and confirmation).

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to a Korean page, if your browser language is a supported language, it moves to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (or the matching code) to the end of the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## How to use
- Open `index.html` in a browser to see the contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is Google Fonts; the browser's storage is not used.
- All hashes on the pages are computed in the browser with real SHA-256 (no external library).

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 2 contents, one-page ladder summary, showdown summary | — |
| `2-01_block-bundle.html` | Blocks: the unit that bundles transactions and its header | R AbaBot wins |
| `2-02_hash-fingerprint.html` | Hashes: fingerprints of data (avalanche effect, one-way, brute-force attacks) | F Fruit fly wins |
| `2-03_hash-chain.html` | Hash chains: change one and everything after breaks | X AbaBot disqualified |
| `2-04_history-not-database.html` | History, not database | R AbaBot wins |
| `2-05_provenance-cases.html` | History management cases: mackerel, beef, real estate | F Fruit fly wins |
| `2-06_mining-race.html` | Mining: direct SHA-256 mining, hashrate race and rewards | R AbaBot wins |
| `2-07_difficulty-and-confirmation.html` | Difficulty adjustment and confirmation depth (whitepaper section 11 attack probability) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts (helpers, SHA-256, characters, terms, quizzes, showdowns, knowledge index, package) | |
| `assets/sprites.js` | Character expression art (only what this chapter uses from the official repository pack, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Per-part image specifications (including external commission prompts) | |
| `docs/IMG_2-00_index.md` | Chapter shared image specifications | |
| `docs/KG_00_registry.json` | Blockchain series knowledge graph ID register v0.2 (Chapters 1 + 2, continued by Chapter 3) | |
| `_build/` | Generation scripts that built the pages (for reference; pages work even if deleted) | |

Showdown summary: fruit fly 4 wins (including 1 disqualification win), AbaBot 3 wins, 0 draws.

From the "Ontology & bibliography package" at the end of each part, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture material "Finance in the Fourth Industrial Age — Principles of blockchain · Blockchain service cases · Blockchain and Bitcoin" pp. 14–30 (no author or year listed, PDF generated 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 3, 4, 5, 6, 7, and 11 (text checked against a university course library copy)
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License, public address (shown as blanks in each page's `page-meta` and in the needs-checking list of the bundle)
- 8 representative background images (external commission set in the `docs/` specifications) — pages are complete without them
- Once the Chapter 1 repository address is set, each part's "previous chapter" link can point to it

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第2章「区块链技术」

这是研究室解读仪表板系列区块链篇的第二章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持，包含7篇交互式解读页面与目录。第1章「账本的演进」止于「大家各持一份账本」，第2章则拆开账本的零件（区块、哈希、哈希链、历史记录、挖矿、难度与确认）。

## 语言

本系列提供韩语原版与6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，将切换到对应语言版。直接以译本地址打开则保持不变。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 的形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 查看方法
- 用浏览器打开 `index.html` 即可看到目录。无需安装或服务器。
- 若要通过 GitHub Pages 公开，在仓库设置中开启 Pages 并选择根目录（`/`）即可。
- 外部请求仅有字体（Google Fonts）一项，不使用浏览器存储。
- 页面中的哈希全部在浏览器中用真正的 SHA-256 计算（不使用外部库）。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第2章目录、阶梯一图总结、对决总结 | — |
| `2-01_block-bundle.html` | 区块：打包交易的单位与表头 | R 算盘宝胜 |
| `2-02_hash-fingerprint.html` | 哈希：数据的指纹（雪崩效应、单向性、暴力尝试） | F 果蝇胜 |
| `2-03_hash-chain.html` | 哈希链：改一处，后面全部错位 | X 算盘宝失格 |
| `2-04_history-not-database.html` | 不是数据库而是历史记录 | R 算盘宝胜 |
| `2-05_provenance-cases.html` | 历史记录管理案例：青花鱼、牛肉、房产 | F 果蝇胜 |
| `2-06_mining-race.html` | 挖矿：直接用SHA-256挖矿，算力竞赛与奖励 | R 算盘宝胜 |
| `2-07_difficulty-and-confirmation.html` | 难度调整与确认深度（白皮书第11节攻击概率） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 共用设计与脚本（工具、SHA-256、角色、术语、测验、对决、知识索引、文献包） | |
| `assets/sprites.js` | 角色表情图（仅取本章所用，来自官方仓库图包，96px + 192px） | |
| `docs/IMG_2-0n_*.md` | 每篇的图像制作规格（含外部委托提示词） | |
| `docs/IMG_2-00_index.md` | 本章共用图像规格 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.2（第1章 + 第2章，第3章续写） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决总结：果蝇4胜（含1次失格胜），算盘宝3胜，平局0次。

每篇末尾的「本体·文献包」可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 课程讲义《4次产业时代的金融——区块链的原理 · 区块链服务案例 · 区块链与比特币》p.14–30（未标注作者与年份，PDF生成日期2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第3、4、5、6、7、11节（以大学课程资料库副本核对正文）
- 角色图像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充事项
- 许可证、公开地址（在各篇 `page-meta` 与文献包的待核实清单中以空白标示）
- 8张代表性背景图（`docs/` 规格中的外部委托组）——即使没有，页面也已完整
- 确定第1章仓库地址后，即可在各篇的「上一章」标记处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# ブロックチェーン編 第2章「ブロックチェーン技術」

研究室解説ダッシュボードシリーズのブロックチェーン編の第2章です。博士・ハル（助手）・ショウジョウバエ研究員・アバボットが進める対話型の解説ページ7編と目次で構成されています。第1章「台帳の進化」が「みんなが台帳を分けて持つ」で終わったとすれば、第2章はその台帳の部品（ブロック、ハッシュ、ハッシュチェーン、履歴、採掘、難易度と確定）を一つずつ開きます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ると、ブラウザの言語が対応言語のときその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 見方
- `index.html` をブラウザで開くと目次が出ます。インストールやサーバーは要りません。
- GitHub Pagesで公開するには、リポジトリの設定でPagesをオンにし、ルート（`/`）を選びます。
- 外部へのリクエストはフォント（Google Fonts）だけで、ブラウザのストレージは使いません。
- ページのハッシュはすべてブラウザで実際のSHA-256として計算します（外部ライブラリなし）。

## 構成
| ファイル | 内容 | 対決の結果 |
|---|---|---|
| `index.html` | 第2章の目次、ラダーの一枚要約、対決の集計 | — |
| `2-01_block-bundle.html` | ブロック：取引をまとめる単位とヘッダー | R アバボット勝ち |
| `2-02_hash-fingerprint.html` | ハッシュ：データの指紋（雪崩効果、一方向性、総当たり攻撃） | F ショウジョウバエの勝ち |
| `2-03_hash-chain.html` | ハッシュチェーン：直すと後ろがすべてずれる | X アバボット失格 |
| `2-04_history-not-database.html` | データベースではなく履歴 | R アバボット勝ち |
| `2-05_provenance-cases.html` | 履歴管理の事例：サバ・牛肉・不動産 | F ショウジョウバエの勝ち |
| `2-06_mining-race.html` | 採掘：実際にSHA-256で採掘、計算力の競争と報酬 | R アバボット勝ち |
| `2-07_difficulty-and-confirmation.html` | 難易度調整と確定の深さ（ホワイトペーパー11節の攻撃確率） | F ショウジョウバエの勝ち |
| `assets/lab.css` · `assets/lab.js` | 共通のデザイン・スクリプト（補助関数、SHA-256、キャラクター、用語、クイズ、対決、知識索引、パッケージ） | |
| `assets/sprites.js` | キャラクターの表情画像（公式リポジトリのパックから、この章で使うものだけ、96px＋192px） | |
| `docs/IMG_2-0n_*.md` | 編ごとの画像制作仕様書（外部依頼用のプロンプトを含む） | |
| `docs/IMG_2-00_index.md` | 章の共通画像仕様書 | |
| `docs/KG_00_registry.json` | ブロックチェーン編の知識グラフIDの登録簿 v0.2（第1章＋第2章、第3章が引き継ぐ） | |
| `_build/` | ページを作った生成スクリプト（参考用、消してもページは動く） | |

対決の集計：ショウジョウバエ4勝（失格勝ち1回を含む）、アバボット3勝、引き分け0。

各編の最後の「オントロジー・書誌パッケージ」から、その編の知識グラフ（JSON・JSON-LD・Turtle・CSV）と参考文献（CSL-JSON・BibTeX・RIS）をZIPでダウンロードできます。

## 資料
- 講義資料「4次産業時代の金融 — ブロックチェーンの原理・ブロックチェーンサービスの事例・ブロックチェーンとビットコイン」p.14–30（著者・年の表記なし、PDF作成日2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3・4・5・6・7・11節（大学の講義資料室の写しで本文を確認）
- キャラクター画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 埋めること
- ライセンス、公開アドレス（各編の `page-meta` とパッケージの要確認リストに空欄で表示）
- 代表の背景画像8枚（`docs/` 仕様書の外部依頼セット）— なくてもページは完成状態
- 第1章のリポジトリのアドレスを決めれば、各編の「前の章」表示にリンクを張れます

著者：安相善 · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 2-bob «Blokcheyn texnologiyasi»

Tadqiqot xonasi sharh paneli seriyasining blokcheyn boʻlimidagi ikkinchi bob. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradigan 7 ta interaktiv sharh sahifasi va mundarijadan iborat. 1-bob «Daftar rivoji» «Hamma daftarni birgalikda tutadi» bilan tugagan boʻlsa, 2-bob shu daftarning qismlarini (blok, xesh, xesh zanjiri, tarix, mayning, qiyinlik va tasdiqlash) birma-bir ochadi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash: yuqori menyudagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻriladi
- `index.html` ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborda Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- Sahifadagi barcha xeshlar brauzerda haqiqiy SHA-256 bilan hisoblanadi (tashqi kutubxonasiz).

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijalari |
|---|---|---|
| `index.html` | 2-bob mundarijasi, narvonning bir varaqli xulosasi, bellashuv natijasi | — |
| `2-01_block-bundle.html` | Blok: bitimlarni bogʻlash birligi va sarlavha | R AbaBot gʻolib |
| `2-02_hash-fingerprint.html` | Xesh: maʼlumotning barmoq izi (lavina effekti, bir yoʻnalishli, lugʻat hujumi) | F Pashsha gʻolib |
| `2-03_hash-chain.html` | Xesh zanjiri: oʻzgartirsangiz orqasi buziladi | X AbaBot diskvalifikatsiya |
| `2-04_history-not-database.html` | Maʼlumotlar bazasi emas, tarix | R AbaBot gʻolib |
| `2-05_provenance-cases.html` | Tarix boshqaruvi holatlari: skumbriya, mol goʻshti, uy-joy | F Pashsha gʻolib |
| `2-06_mining-race.html` | Mayning: SHA-256 ni oʻzingiz mayning qilish, hisoblash poygasi va mukofot | R AbaBot gʻolib |
| `2-07_difficulty-and-confirmation.html` | Qiyinlik sozlash va tasdiqlash chuqurligi (whitepaper 11-boʻlim hujum ehtimoli) | F Pashsha gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar (yordamchilar, SHA-256, personajlar, atamalar, testlar, bellashuv, bilimlar indeksi, toʻplam) | |
| `assets/sprites.js` | Personaj ifoda rasmlari (rasmiy ombor paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Har bir qism uchun tasvir texnik topshirigʻi (tashqi buyurtma promptlari bilan) | |
| `docs/IMG_2-00_index.md` | Bob uchun umumiy tasvir topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.2 (1-bob + 2-bob, 3-bob davom ettiradi) | |
| `_build/` | Sahifalarni yaratgan generatsiya skriptlari (maʼlumot uchun, oʻchirilsa ham sahifalar ishlaydi) | |

Bellashuv natijasi: pashsha tadqiqotchisi 4 gʻalaba (diskvalifikatsiya gʻalabasi 1 ta bilan), AbaBot 3 gʻalaba, durang 0.

Har bir qism oxiridagi «Ontologiya va bibliografiya toʻplami»dan oʻsha qismning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — blokcheyn tamoyillari · blokcheyn xizmati holatlari · blokcheyn va bitcoin» darsnomasi, p.14–30 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3, 4, 5, 6, 7, 11-boʻlimlar (universitet kutubxonasi nusxasi boʻyicha matn tekshirildi)
- Personaj rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirilishi kerak
- Litsenziya, ochiq manzil (har bir qismning `page-meta` va toʻplamdagi «tekshirish kerak» roʻyxatida boʻsh joy sifatida belgilangan)
- Asosiy fon rasmlari 8 ta (`docs/` topshirigʻi toʻplami) — boʻlmasa ham sahifalar tayyor
- 1-bob ombori manzili belgilangach, har bir qismdagi «oldingi bob» belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 2 «Технология блокчейна»

Вторая глава раздела о блокчейне в серии «Исследовательская панель разбора». Состоит из семи интерактивных разборов и оглавления, которые ведут Доктор, Хару (ассистент), Исследователь-дрозофила и АбаБот. Глава 1 «Эволюция книги» закончилась на «все держат книгу на руках», а глава 2 вскрывает детали этой книги: блок, хэш, цепочку хэшей, историю, майнинг, сложность и подтверждение.

## Язык

Серия доступна на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 «Язык» или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этот язык. Если вы зашли по адресу перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос — только шрифт (Google Fonts). Браузерное хранилище не используется.
- Все хэши на страницах считаются в браузере настоящим SHA-256 (без внешних библиотек).

## Состав
| Файлы | Содержание | Результаты поединков |
|---|---|---|
| `index.html` | Оглавление главы 2, краткая лестница, итоги поединков | — |
| `2-01_block-bundle.html` | Блок: единица группировки сделок и заголовок | R Победил АбаБот |
| `2-02_hash-fingerprint.html` | Хэш: отпечаток данных (лавинный эффект, односторонность, атака подбором) | F Победила дрозофила |
| `2-03_hash-chain.html` | Цепочка хэшей: исправишь — всё после разойдётся | X АбаБот дисквалифицирован |
| `2-04_history-not-database.html` | История, а не база данных | R Победил АбаБот |
| `2-05_provenance-cases.html` | Кейсы истории: скумбрия, говядина, недвижимость | F Победила дрозофила |
| `2-06_mining-race.html` | Майнинг: настоящий SHA-256 своими руками, гонка мощности и награда | R Победил АбаБот |
| `2-07_difficulty-and-confirmation.html` | Регулировка сложности и глубина подтверждения (расчёт атаки из раздела 11 white paper) | F Победила дрозофила |
| `assets/lab.css` · `assets/lab.js` | Общие дизайн и скрипты (помощники, SHA-256, персонажи, термины, викторина, поединки, индекс знаний, пакет) | |
| `assets/sprites.js` | Изображения выражений персонажей (только те, что нужны этой главе, из общего набора, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Спецификации изображений для каждого разбора (включая внешние промпты) | |
| `docs/IMG_2-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.2 (главы 1 и 2, продолжается в главе 3) | |
| `_build/` | Скрипт генерации страниц (для справки, удаление не ломает страницы) | |

Итоги поединков: дрозофила 4 победы (включая 1 по дисквалификации), АбаБот 3, ничьих 0.

В блоке «Пакет онтологии и библиографии» в конце каждого разбора можно скачать граф знаний этого разбора (JSON · JSON-LD · Turtle · CSV) и список литературы (CSL-JSON · BibTeX · RIS) в виде ZIP.

## Источники
- Учебные материалы «Финтех в 4-ю промышленную эпоху — принципы блокчейна, кейсы сервисов блокчейна, блокчейн и биткоин», стр. 14–30 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 3, 4, 5, 6, 7, 11 (текст сверен по копии из университетского электронного архива)
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно дописать
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждого разбора и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (внешний заказ по спецификации `docs/`) — без них страницы уже готовы
- Когда определим адрес репозитория главы 1, в блоке «предыдущая глава» каждого разбора можно поставить ссылку

Автор: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần Blockchain Chương 2 «Công nghệ blockchain»

Đây là chương thứ hai của phần Blockchain trong loạt Bảng điều khiển giải thích phòng thí nghiệm. Gồm 7 trang giải thích tương tác và mục lục do Tiến sĩ, Trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Chương 1 «Sự tiến hóa của sổ cái» kết thúc ở «mọi người cầm một bản sổ cái»; Chương 2 mở từng bộ phận của sổ cái (khối, băm, chuỗi băm, lịch sử, đào, độ khó và xác nhận).

## Ngôn ngữ

Loạt này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong ô 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Vào bằng địa chỉ bản dịch thì mở luôn.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công bố bằng GitHub Pages, bật Pages trong cài đặt kho và chọn gốc (`/`).
- Yêu cầu bên ngoài chỉ có phông chữ (Google Fonts); không dùng bộ nhớ lưu trữ của trình duyệt.
- Mọi băm trên trang đều được tính bằng SHA-256 thật trong trình duyệt (không dùng thư viện ngoài).

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 2, tóm tắt thang trên một trang, kết quả đối đầu | — |
| `2-01_block-bundle.html` | Khối: đơn vị gom giao dịch và phần đầu | R AbaBot thắng |
| `2-02_hash-fingerprint.html` | Băm: dấu vân tay dữ liệu (hiệu ứng tuyết lở, một chiều, tấn công đối chiếu) | F Ruồi giấm thắng |
| `2-03_hash-chain.html` | Chuỗi băm: sửa một khối là phần sau đều lệch | X AbaBot bị loại |
| `2-04_history-not-database.html` | Lịch sử chứ không phải cơ sở dữ liệu | R AbaBot thắng |
| `2-05_provenance-cases.html` | Ví dụ quản lý lịch sử: cá thu, thịt bò, bất động sản | F Ruồi giấm thắng |
| `2-06_mining-race.html` | Đào: đào SHA-256 trực tiếp, cuộc đua năng lực và phần thưởng | R AbaBot thắng |
| `2-07_difficulty-and-confirmation.html` | Điều chỉnh độ khó và độ sâu xác nhận (xác suất tấn công mục 11 sách trắng) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung (công cụ, SHA-256, nhân vật, thuật ngữ, câu đố, đối đầu, chỉ mục tri thức, gói) | |
| `assets/sprites.js` | Ảnh biểu cảm nhân vật (chỉ phần dùng trong chương này từ bộ tệp chính thức, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_2-00_index.md` | Đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần Blockchain v0.2 (Chương 1 + 2; Chương 3 tiếp nối) | |
| `_build/` | Script tạo trang (tham khảo, xóa đi trang vẫn chạy) | |

Kết quả đối đầu: Ruồi giấm 4 thắng (kể cả 1 thắng do bị loại), AbaBot 3 thắng, hòa 0.

Ở cuối mỗi phần, mục «Gói bản thể học · thư mục» cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý của blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin», tr.14–30 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Mục 3·4·5·6·7·11 (đối chiếu nội dung từ bản sao của thư viện học liệu)
- Ảnh nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần điền thêm
- Giấy phép, địa chỉ công bố (được đánh dấu trống trong `page-meta` của từng phần và danh sách «cần kiểm tra» của gói)
- 8 ảnh nền đại diện (gói thuê ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi có địa chỉ kho Chương 1, có thể gắn liên kết vào mục «chương trước» của mỗi phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 区块链篇第2章「区块链技术」

这是研究室解读仪表板系列区块链篇的第二章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持，包含7篇交互式解读页面与目录。第1章「账本的演进」止于「大家各持一份账本」，第2章则拆开账本的零件（区块、哈希、哈希链、历史记录、挖矿、难度与确认）。

## 语言

本系列提供韩语原版与6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，将切换到对应语言版。直接以译本地址打开则保持不变。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 的形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 查看方法
- 用浏览器打开 `index.html` 即可看到目录。无需安装或服务器。
- 若要通过 GitHub Pages 公开，在仓库设置中开启 Pages 并选择根目录（`/`）即可。
- 外部请求仅有字体（Google Fonts）一项，不使用浏览器存储。
- 页面中的哈希全部在浏览器中用真正的 SHA-256 计算（不使用外部库）。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第2章目录、阶梯一图总结、对决总结 | — |
| `2-01_block-bundle.html` | 区块：打包交易的单位与表头 | R 算盘宝胜 |
| `2-02_hash-fingerprint.html` | 哈希：数据的指纹（雪崩效应、单向性、暴力尝试） | F 果蝇胜 |
| `2-03_hash-chain.html` | 哈希链：改一处，后面全部错位 | X 算盘宝失格 |
| `2-04_history-not-database.html` | 不是数据库而是历史记录 | R 算盘宝胜 |
| `2-05_provenance-cases.html` | 历史记录管理案例：青花鱼、牛肉、房产 | F 果蝇胜 |
| `2-06_mining-race.html` | 挖矿：直接用SHA-256挖矿，算力竞赛与奖励 | R 算盘宝胜 |
| `2-07_difficulty-and-confirmation.html` | 难度调整与确认深度（白皮书第11节攻击概率） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 共用设计与脚本（工具、SHA-256、角色、术语、测验、对决、知识索引、文献包） | |
| `assets/sprites.js` | 角色表情图（仅取本章所用，来自官方仓库图包，96px + 192px） | |
| `docs/IMG_2-0n_*.md` | 每篇的图像制作规格（含外部委托提示词） | |
| `docs/IMG_2-00_index.md` | 本章共用图像规格 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.2（第1章 + 第2章，第3章续写） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决总结：果蝇4胜（含1次失格胜），算盘宝3胜，平局0次。

每篇末尾的「本体·文献包」可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 课程讲义《4次产业时代的金融——区块链的原理 · 区块链服务案例 · 区块链与比特币》p.14–30（未标注作者与年份，PDF生成日期2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第3、4、5、6、7、11节（以大学课程资料库副本核对正文）
- 角色图像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充事项
- 许可证、公开地址（在各篇 `page-meta` 与文献包的待核实清单中以空白标示）
- 8张代表性背景图（`docs/` 规格中的外部委托组）——即使没有，页面也已完整
- 确定第1章仓库地址后，即可在各篇的「上一章」标记处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain series Chapter 2 "Blockchain technology"

This is the second chapter of the Blockchain series in the lab commentary dashboard collection. It has seven interactive explainer pages and an index, led by the Doctor, Haru (assistant), the Fruit Fly Researcher, and AbaBot. Chapter 1 "Evolution of the ledger" ended with "everyone holds the ledger"; Chapter 2 opens its parts one by one (blocks, hashes, hash chains, history, mining, difficulty and confirmation).

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to a Korean page, if your browser language is a supported language, it moves to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (or the matching code) to the end of the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## How to use
- Open `index.html` in a browser to see the contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is Google Fonts; the browser's storage is not used.
- All hashes on the pages are computed in the browser with real SHA-256 (no external library).

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 2 contents, one-page ladder summary, showdown summary | — |
| `2-01_block-bundle.html` | Blocks: the unit that bundles transactions and its header | R AbaBot wins |
| `2-02_hash-fingerprint.html` | Hashes: fingerprints of data (avalanche effect, one-way, brute-force attacks) | F Fruit fly wins |
| `2-03_hash-chain.html` | Hash chains: change one and everything after breaks | X AbaBot disqualified |
| `2-04_history-not-database.html` | History, not database | R AbaBot wins |
| `2-05_provenance-cases.html` | History management cases: mackerel, beef, real estate | F Fruit fly wins |
| `2-06_mining-race.html` | Mining: direct SHA-256 mining, hashrate race and rewards | R AbaBot wins |
| `2-07_difficulty-and-confirmation.html` | Difficulty adjustment and confirmation depth (whitepaper section 11 attack probability) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts (helpers, SHA-256, characters, terms, quizzes, showdowns, knowledge index, package) | |
| `assets/sprites.js` | Character expression art (only what this chapter uses from the official repository pack, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Per-part image specifications (including external commission prompts) | |
| `docs/IMG_2-00_index.md` | Chapter shared image specifications | |
| `docs/KG_00_registry.json` | Blockchain series knowledge graph ID register v0.2 (Chapters 1 + 2, continued by Chapter 3) | |
| `_build/` | Generation scripts that built the pages (for reference; pages work even if deleted) | |

Showdown summary: fruit fly 4 wins (including 1 disqualification win), AbaBot 3 wins, 0 draws.

From the "Ontology & bibliography package" at the end of each part, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture material "Finance in the Fourth Industrial Age — Principles of blockchain · Blockchain service cases · Blockchain and Bitcoin" pp. 14–30 (no author or year listed, PDF generated 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 3, 4, 5, 6, 7, and 11 (text checked against a university course library copy)
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License, public address (shown as blanks in each page's `page-meta` and in the needs-checking list of the bundle)
- 8 representative background images (external commission set in the `docs/` specifications) — pages are complete without them
- Once the Chapter 1 repository address is set, each part's "previous chapter" link can point to it

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第2章「区块链技术」

这是研究室解读仪表板系列区块链篇的第二章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持，包含7篇交互式解读页面与目录。第1章「账本的演进」止于「大家各持一份账本」，第2章则拆开账本的零件（区块、哈希、哈希链、历史记录、挖矿、难度与确认）。

## 语言

本系列提供韩语原版与6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，将切换到对应语言版。直接以译本地址打开则保持不变。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 的形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 查看方法
- 用浏览器打开 `index.html` 即可看到目录。无需安装或服务器。
- 若要通过 GitHub Pages 公开，在仓库设置中开启 Pages 并选择根目录（`/`）即可。
- 外部请求仅有字体（Google Fonts）一项，不使用浏览器存储。
- 页面中的哈希全部在浏览器中用真正的 SHA-256 计算（不使用外部库）。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第2章目录、阶梯一图总结、对决总结 | — |
| `2-01_block-bundle.html` | 区块：打包交易的单位与表头 | R 算盘宝胜 |
| `2-02_hash-fingerprint.html` | 哈希：数据的指纹（雪崩效应、单向性、暴力尝试） | F 果蝇胜 |
| `2-03_hash-chain.html` | 哈希链：改一处，后面全部错位 | X 算盘宝失格 |
| `2-04_history-not-database.html` | 不是数据库而是历史记录 | R 算盘宝胜 |
| `2-05_provenance-cases.html` | 历史记录管理案例：青花鱼、牛肉、房产 | F 果蝇胜 |
| `2-06_mining-race.html` | 挖矿：直接用SHA-256挖矿，算力竞赛与奖励 | R 算盘宝胜 |
| `2-07_difficulty-and-confirmation.html` | 难度调整与确认深度（白皮书第11节攻击概率） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 共用设计与脚本（工具、SHA-256、角色、术语、测验、对决、知识索引、文献包） | |
| `assets/sprites.js` | 角色表情图（仅取本章所用，来自官方仓库图包，96px + 192px） | |
| `docs/IMG_2-0n_*.md` | 每篇的图像制作规格（含外部委托提示词） | |
| `docs/IMG_2-00_index.md` | 本章共用图像规格 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.2（第1章 + 第2章，第3章续写） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决总结：果蝇4胜（含1次失格胜），算盘宝3胜，平局0次。

每篇末尾的「本体·文献包」可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 课程讲义《4次产业时代的金融——区块链的原理 · 区块链服务案例 · 区块链与比特币》p.14–30（未标注作者与年份，PDF生成日期2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第3、4、5、6、7、11节（以大学课程资料库副本核对正文）
- 角色图像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充事项
- 许可证、公开地址（在各篇 `page-meta` 与文献包的待核实清单中以空白标示）
- 8张代表性背景图（`docs/` 规格中的外部委托组）——即使没有，页面也已完整
- 确定第1章仓库地址后，即可在各篇的「上一章」标记处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# ブロックチェーン編 第2章「ブロックチェーン技術」

研究室解説ダッシュボードシリーズのブロックチェーン編の第2章です。博士・ハル（助手）・ショウジョウバエ研究員・アバボットが進める対話型の解説ページ7編と目次で構成されています。第1章「台帳の進化」が「みんなが台帳を分けて持つ」で終わったとすれば、第2章はその台帳の部品（ブロック、ハッシュ、ハッシュチェーン、履歴、採掘、難易度と確定）を一つずつ開きます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ると、ブラウザの言語が対応言語のときその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 見方
- `index.html` をブラウザで開くと目次が出ます。インストールやサーバーは要りません。
- GitHub Pagesで公開するには、リポジトリの設定でPagesをオンにし、ルート（`/`）を選びます。
- 外部へのリクエストはフォント（Google Fonts）だけで、ブラウザのストレージは使いません。
- ページのハッシュはすべてブラウザで実際のSHA-256として計算します（外部ライブラリなし）。

## 構成
| ファイル | 内容 | 対決の結果 |
|---|---|---|
| `index.html` | 第2章の目次、ラダーの一枚要約、対決の集計 | — |
| `2-01_block-bundle.html` | ブロック：取引をまとめる単位とヘッダー | R アバボット勝ち |
| `2-02_hash-fingerprint.html` | ハッシュ：データの指紋（雪崩効果、一方向性、総当たり攻撃） | F ショウジョウバエの勝ち |
| `2-03_hash-chain.html` | ハッシュチェーン：直すと後ろがすべてずれる | X アバボット失格 |
| `2-04_history-not-database.html` | データベースではなく履歴 | R アバボット勝ち |
| `2-05_provenance-cases.html` | 履歴管理の事例：サバ・牛肉・不動産 | F ショウジョウバエの勝ち |
| `2-06_mining-race.html` | 採掘：実際にSHA-256で採掘、計算力の競争と報酬 | R アバボット勝ち |
| `2-07_difficulty-and-confirmation.html` | 難易度調整と確定の深さ（ホワイトペーパー11節の攻撃確率） | F ショウジョウバエの勝ち |
| `assets/lab.css` · `assets/lab.js` | 共通のデザイン・スクリプト（補助関数、SHA-256、キャラクター、用語、クイズ、対決、知識索引、パッケージ） | |
| `assets/sprites.js` | キャラクターの表情画像（公式リポジトリのパックから、この章で使うものだけ、96px＋192px） | |
| `docs/IMG_2-0n_*.md` | 編ごとの画像制作仕様書（外部依頼用のプロンプトを含む） | |
| `docs/IMG_2-00_index.md` | 章の共通画像仕様書 | |
| `docs/KG_00_registry.json` | ブロックチェーン編の知識グラフIDの登録簿 v0.2（第1章＋第2章、第3章が引き継ぐ） | |
| `_build/` | ページを作った生成スクリプト（参考用、消してもページは動く） | |

対決の集計：ショウジョウバエ4勝（失格勝ち1回を含む）、アバボット3勝、引き分け0。

各編の最後の「オントロジー・書誌パッケージ」から、その編の知識グラフ（JSON・JSON-LD・Turtle・CSV）と参考文献（CSL-JSON・BibTeX・RIS）をZIPでダウンロードできます。

## 資料
- 講義資料「4次産業時代の金融 — ブロックチェーンの原理・ブロックチェーンサービスの事例・ブロックチェーンとビットコイン」p.14–30（著者・年の表記なし、PDF作成日2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3・4・5・6・7・11節（大学の講義資料室の写しで本文を確認）
- キャラクター画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 埋めること
- ライセンス、公開アドレス（各編の `page-meta` とパッケージの要確認リストに空欄で表示）
- 代表の背景画像8枚（`docs/` 仕様書の外部依頼セット）— なくてもページは完成状態
- 第1章のリポジトリのアドレスを決めれば、各編の「前の章」表示にリンクを張れます

著者：安相善 · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 2-bob «Blokcheyn texnologiyasi»

Tadqiqot xonasi sharh paneli seriyasining blokcheyn boʻlimidagi ikkinchi bob. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradigan 7 ta interaktiv sharh sahifasi va mundarijadan iborat. 1-bob «Daftar rivoji» «Hamma daftarni birgalikda tutadi» bilan tugagan boʻlsa, 2-bob shu daftarning qismlarini (blok, xesh, xesh zanjiri, tarix, mayning, qiyinlik va tasdiqlash) birma-bir ochadi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash: yuqori menyudagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻriladi
- `index.html` ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborda Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- Sahifadagi barcha xeshlar brauzerda haqiqiy SHA-256 bilan hisoblanadi (tashqi kutubxonasiz).

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijalari |
|---|---|---|
| `index.html` | 2-bob mundarijasi, narvonning bir varaqli xulosasi, bellashuv natijasi | — |
| `2-01_block-bundle.html` | Blok: bitimlarni bogʻlash birligi va sarlavha | R AbaBot gʻolib |
| `2-02_hash-fingerprint.html` | Xesh: maʼlumotning barmoq izi (lavina effekti, bir yoʻnalishli, lugʻat hujumi) | F Pashsha gʻolib |
| `2-03_hash-chain.html` | Xesh zanjiri: oʻzgartirsangiz orqasi buziladi | X AbaBot diskvalifikatsiya |
| `2-04_history-not-database.html` | Maʼlumotlar bazasi emas, tarix | R AbaBot gʻolib |
| `2-05_provenance-cases.html` | Tarix boshqaruvi holatlari: skumbriya, mol goʻshti, uy-joy | F Pashsha gʻolib |
| `2-06_mining-race.html` | Mayning: SHA-256 ni oʻzingiz mayning qilish, hisoblash poygasi va mukofot | R AbaBot gʻolib |
| `2-07_difficulty-and-confirmation.html` | Qiyinlik sozlash va tasdiqlash chuqurligi (whitepaper 11-boʻlim hujum ehtimoli) | F Pashsha gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar (yordamchilar, SHA-256, personajlar, atamalar, testlar, bellashuv, bilimlar indeksi, toʻplam) | |
| `assets/sprites.js` | Personaj ifoda rasmlari (rasmiy ombor paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Har bir qism uchun tasvir texnik topshirigʻi (tashqi buyurtma promptlari bilan) | |
| `docs/IMG_2-00_index.md` | Bob uchun umumiy tasvir topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.2 (1-bob + 2-bob, 3-bob davom ettiradi) | |
| `_build/` | Sahifalarni yaratgan generatsiya skriptlari (maʼlumot uchun, oʻchirilsa ham sahifalar ishlaydi) | |

Bellashuv natijasi: pashsha tadqiqotchisi 4 gʻalaba (diskvalifikatsiya gʻalabasi 1 ta bilan), AbaBot 3 gʻalaba, durang 0.

Har bir qism oxiridagi «Ontologiya va bibliografiya toʻplami»dan oʻsha qismning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — blokcheyn tamoyillari · blokcheyn xizmati holatlari · blokcheyn va bitcoin» darsnomasi, p.14–30 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3, 4, 5, 6, 7, 11-boʻlimlar (universitet kutubxonasi nusxasi boʻyicha matn tekshirildi)
- Personaj rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirilishi kerak
- Litsenziya, ochiq manzil (har bir qismning `page-meta` va toʻplamdagi «tekshirish kerak» roʻyxatida boʻsh joy sifatida belgilangan)
- Asosiy fon rasmlari 8 ta (`docs/` topshirigʻi toʻplami) — boʻlmasa ham sahifalar tayyor
- 1-bob ombori manzili belgilangach, har bir qismdagi «oldingi bob» belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 2 «Технология блокчейна»

Вторая глава раздела о блокчейне в серии «Исследовательская панель разбора». Состоит из семи интерактивных разборов и оглавления, которые ведут Доктор, Хару (ассистент), Исследователь-дрозофила и АбаБот. Глава 1 «Эволюция книги» закончилась на «все держат книгу на руках», а глава 2 вскрывает детали этой книги: блок, хэш, цепочку хэшей, историю, майнинг, сложность и подтверждение.

## Язык

Серия доступна на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 «Язык» или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этот язык. Если вы зашли по адресу перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос — только шрифт (Google Fonts). Браузерное хранилище не используется.
- Все хэши на страницах считаются в браузере настоящим SHA-256 (без внешних библиотек).

## Состав
| Файлы | Содержание | Результаты поединков |
|---|---|---|
| `index.html` | Оглавление главы 2, краткая лестница, итоги поединков | — |
| `2-01_block-bundle.html` | Блок: единица группировки сделок и заголовок | R Победил АбаБот |
| `2-02_hash-fingerprint.html` | Хэш: отпечаток данных (лавинный эффект, односторонность, атака подбором) | F Победила дрозофила |
| `2-03_hash-chain.html` | Цепочка хэшей: исправишь — всё после разойдётся | X АбаБот дисквалифицирован |
| `2-04_history-not-database.html` | История, а не база данных | R Победил АбаБот |
| `2-05_provenance-cases.html` | Кейсы истории: скумбрия, говядина, недвижимость | F Победила дрозофила |
| `2-06_mining-race.html` | Майнинг: настоящий SHA-256 своими руками, гонка мощности и награда | R Победил АбаБот |
| `2-07_difficulty-and-confirmation.html` | Регулировка сложности и глубина подтверждения (расчёт атаки из раздела 11 white paper) | F Победила дрозофила |
| `assets/lab.css` · `assets/lab.js` | Общие дизайн и скрипты (помощники, SHA-256, персонажи, термины, викторина, поединки, индекс знаний, пакет) | |
| `assets/sprites.js` | Изображения выражений персонажей (только те, что нужны этой главе, из общего набора, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Спецификации изображений для каждого разбора (включая внешние промпты) | |
| `docs/IMG_2-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.2 (главы 1 и 2, продолжается в главе 3) | |
| `_build/` | Скрипт генерации страниц (для справки, удаление не ломает страницы) | |

Итоги поединков: дрозофила 4 победы (включая 1 по дисквалификации), АбаБот 3, ничьих 0.

В блоке «Пакет онтологии и библиографии» в конце каждого разбора можно скачать граф знаний этого разбора (JSON · JSON-LD · Turtle · CSV) и список литературы (CSL-JSON · BibTeX · RIS) в виде ZIP.

## Источники
- Учебные материалы «Финтех в 4-ю промышленную эпоху — принципы блокчейна, кейсы сервисов блокчейна, блокчейн и биткоин», стр. 14–30 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 3, 4, 5, 6, 7, 11 (текст сверен по копии из университетского электронного архива)
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно дописать
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждого разбора и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (внешний заказ по спецификации `docs/`) — без них страницы уже готовы
- Когда определим адрес репозитория главы 1, в блоке «предыдущая глава» каждого разбора можно поставить ссылку

Автор: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần Blockchain Chương 2 «Công nghệ blockchain»

Đây là chương thứ hai của phần Blockchain trong loạt Bảng điều khiển giải thích phòng thí nghiệm. Gồm 7 trang giải thích tương tác và mục lục do Tiến sĩ, Trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Chương 1 «Sự tiến hóa của sổ cái» kết thúc ở «mọi người cầm một bản sổ cái»; Chương 2 mở từng bộ phận của sổ cái (khối, băm, chuỗi băm, lịch sử, đào, độ khó và xác nhận).

## Ngôn ngữ

Loạt này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong ô 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Vào bằng địa chỉ bản dịch thì mở luôn.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công bố bằng GitHub Pages, bật Pages trong cài đặt kho và chọn gốc (`/`).
- Yêu cầu bên ngoài chỉ có phông chữ (Google Fonts); không dùng bộ nhớ lưu trữ của trình duyệt.
- Mọi băm trên trang đều được tính bằng SHA-256 thật trong trình duyệt (không dùng thư viện ngoài).

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 2, tóm tắt thang trên một trang, kết quả đối đầu | — |
| `2-01_block-bundle.html` | Khối: đơn vị gom giao dịch và phần đầu | R AbaBot thắng |
| `2-02_hash-fingerprint.html` | Băm: dấu vân tay dữ liệu (hiệu ứng tuyết lở, một chiều, tấn công đối chiếu) | F Ruồi giấm thắng |
| `2-03_hash-chain.html` | Chuỗi băm: sửa một khối là phần sau đều lệch | X AbaBot bị loại |
| `2-04_history-not-database.html` | Lịch sử chứ không phải cơ sở dữ liệu | R AbaBot thắng |
| `2-05_provenance-cases.html` | Ví dụ quản lý lịch sử: cá thu, thịt bò, bất động sản | F Ruồi giấm thắng |
| `2-06_mining-race.html` | Đào: đào SHA-256 trực tiếp, cuộc đua năng lực và phần thưởng | R AbaBot thắng |
| `2-07_difficulty-and-confirmation.html` | Điều chỉnh độ khó và độ sâu xác nhận (xác suất tấn công mục 11 sách trắng) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung (công cụ, SHA-256, nhân vật, thuật ngữ, câu đố, đối đầu, chỉ mục tri thức, gói) | |
| `assets/sprites.js` | Ảnh biểu cảm nhân vật (chỉ phần dùng trong chương này từ bộ tệp chính thức, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_2-00_index.md` | Đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần Blockchain v0.2 (Chương 1 + 2; Chương 3 tiếp nối) | |
| `_build/` | Script tạo trang (tham khảo, xóa đi trang vẫn chạy) | |

Kết quả đối đầu: Ruồi giấm 4 thắng (kể cả 1 thắng do bị loại), AbaBot 3 thắng, hòa 0.

Ở cuối mỗi phần, mục «Gói bản thể học · thư mục» cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý của blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin», tr.14–30 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Mục 3·4·5·6·7·11 (đối chiếu nội dung từ bản sao của thư viện học liệu)
- Ảnh nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần điền thêm
- Giấy phép, địa chỉ công bố (được đánh dấu trống trong `page-meta` của từng phần và danh sách «cần kiểm tra» của gói)
- 8 ảnh nền đại diện (gói thuê ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi có địa chỉ kho Chương 1, có thể gắn liên kết vào mục «chương trước» của mỗi phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ブロックチェーン編 第2章「ブロックチェーン技術」

研究室解説ダッシュボードシリーズのブロックチェーン編の第2章です。博士・ハル（助手）・ショウジョウバエ研究員・アバボットが進める対話型の解説ページ7編と目次で構成されています。第1章「台帳の進化」が「みんなが台帳を分けて持つ」で終わったとすれば、第2章はその台帳の部品（ブロック、ハッシュ、ハッシュチェーン、履歴、採掘、難易度と確定）を一つずつ開きます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ると、ブラウザの言語が対応言語のときその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 見方
- `index.html` をブラウザで開くと目次が出ます。インストールやサーバーは要りません。
- GitHub Pagesで公開するには、リポジトリの設定でPagesをオンにし、ルート（`/`）を選びます。
- 外部へのリクエストはフォント（Google Fonts）だけで、ブラウザのストレージは使いません。
- ページのハッシュはすべてブラウザで実際のSHA-256として計算します（外部ライブラリなし）。

## 構成
| ファイル | 内容 | 対決の結果 |
|---|---|---|
| `index.html` | 第2章の目次、ラダーの一枚要約、対決の集計 | — |
| `2-01_block-bundle.html` | ブロック：取引をまとめる単位とヘッダー | R アバボット勝ち |
| `2-02_hash-fingerprint.html` | ハッシュ：データの指紋（雪崩効果、一方向性、総当たり攻撃） | F ショウジョウバエの勝ち |
| `2-03_hash-chain.html` | ハッシュチェーン：直すと後ろがすべてずれる | X アバボット失格 |
| `2-04_history-not-database.html` | データベースではなく履歴 | R アバボット勝ち |
| `2-05_provenance-cases.html` | 履歴管理の事例：サバ・牛肉・不動産 | F ショウジョウバエの勝ち |
| `2-06_mining-race.html` | 採掘：実際にSHA-256で採掘、計算力の競争と報酬 | R アバボット勝ち |
| `2-07_difficulty-and-confirmation.html` | 難易度調整と確定の深さ（ホワイトペーパー11節の攻撃確率） | F ショウジョウバエの勝ち |
| `assets/lab.css` · `assets/lab.js` | 共通のデザイン・スクリプト（補助関数、SHA-256、キャラクター、用語、クイズ、対決、知識索引、パッケージ） | |
| `assets/sprites.js` | キャラクターの表情画像（公式リポジトリのパックから、この章で使うものだけ、96px＋192px） | |
| `docs/IMG_2-0n_*.md` | 編ごとの画像制作仕様書（外部依頼用のプロンプトを含む） | |
| `docs/IMG_2-00_index.md` | 章の共通画像仕様書 | |
| `docs/KG_00_registry.json` | ブロックチェーン編の知識グラフIDの登録簿 v0.2（第1章＋第2章、第3章が引き継ぐ） | |
| `_build/` | ページを作った生成スクリプト（参考用、消してもページは動く） | |

対決の集計：ショウジョウバエ4勝（失格勝ち1回を含む）、アバボット3勝、引き分け0。

各編の最後の「オントロジー・書誌パッケージ」から、その編の知識グラフ（JSON・JSON-LD・Turtle・CSV）と参考文献（CSL-JSON・BibTeX・RIS）をZIPでダウンロードできます。

## 資料
- 講義資料「4次産業時代の金融 — ブロックチェーンの原理・ブロックチェーンサービスの事例・ブロックチェーンとビットコイン」p.14–30（著者・年の表記なし、PDF作成日2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3・4・5・6・7・11節（大学の講義資料室の写しで本文を確認）
- キャラクター画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 埋めること
- ライセンス、公開アドレス（各編の `page-meta` とパッケージの要確認リストに空欄で表示）
- 代表の背景画像8枚（`docs/` 仕様書の外部依頼セット）— なくてもページは完成状態
- 第1章のリポジトリのアドレスを決めれば、各編の「前の章」表示にリンクを張れます

著者：安相善 · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain series Chapter 2 "Blockchain technology"

This is the second chapter of the Blockchain series in the lab commentary dashboard collection. It has seven interactive explainer pages and an index, led by the Doctor, Haru (assistant), the Fruit Fly Researcher, and AbaBot. Chapter 1 "Evolution of the ledger" ended with "everyone holds the ledger"; Chapter 2 opens its parts one by one (blocks, hashes, hash chains, history, mining, difficulty and confirmation).

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to a Korean page, if your browser language is a supported language, it moves to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (or the matching code) to the end of the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## How to use
- Open `index.html` in a browser to see the contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is Google Fonts; the browser's storage is not used.
- All hashes on the pages are computed in the browser with real SHA-256 (no external library).

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 2 contents, one-page ladder summary, showdown summary | — |
| `2-01_block-bundle.html` | Blocks: the unit that bundles transactions and its header | R AbaBot wins |
| `2-02_hash-fingerprint.html` | Hashes: fingerprints of data (avalanche effect, one-way, brute-force attacks) | F Fruit fly wins |
| `2-03_hash-chain.html` | Hash chains: change one and everything after breaks | X AbaBot disqualified |
| `2-04_history-not-database.html` | History, not database | R AbaBot wins |
| `2-05_provenance-cases.html` | History management cases: mackerel, beef, real estate | F Fruit fly wins |
| `2-06_mining-race.html` | Mining: direct SHA-256 mining, hashrate race and rewards | R AbaBot wins |
| `2-07_difficulty-and-confirmation.html` | Difficulty adjustment and confirmation depth (whitepaper section 11 attack probability) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts (helpers, SHA-256, characters, terms, quizzes, showdowns, knowledge index, package) | |
| `assets/sprites.js` | Character expression art (only what this chapter uses from the official repository pack, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Per-part image specifications (including external commission prompts) | |
| `docs/IMG_2-00_index.md` | Chapter shared image specifications | |
| `docs/KG_00_registry.json` | Blockchain series knowledge graph ID register v0.2 (Chapters 1 + 2, continued by Chapter 3) | |
| `_build/` | Generation scripts that built the pages (for reference; pages work even if deleted) | |

Showdown summary: fruit fly 4 wins (including 1 disqualification win), AbaBot 3 wins, 0 draws.

From the "Ontology & bibliography package" at the end of each part, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture material "Finance in the Fourth Industrial Age — Principles of blockchain · Blockchain service cases · Blockchain and Bitcoin" pp. 14–30 (no author or year listed, PDF generated 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 3, 4, 5, 6, 7, and 11 (text checked against a university course library copy)
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License, public address (shown as blanks in each page's `page-meta` and in the needs-checking list of the bundle)
- 8 representative background images (external commission set in the `docs/` specifications) — pages are complete without them
- Once the Chapter 1 repository address is set, each part's "previous chapter" link can point to it

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第2章「区块链技术」

这是研究室解读仪表板系列区块链篇的第二章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持，包含7篇交互式解读页面与目录。第1章「账本的演进」止于「大家各持一份账本」，第2章则拆开账本的零件（区块、哈希、哈希链、历史记录、挖矿、难度与确认）。

## 语言

本系列提供韩语原版与6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，将切换到对应语言版。直接以译本地址打开则保持不变。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 的形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 查看方法
- 用浏览器打开 `index.html` 即可看到目录。无需安装或服务器。
- 若要通过 GitHub Pages 公开，在仓库设置中开启 Pages 并选择根目录（`/`）即可。
- 外部请求仅有字体（Google Fonts）一项，不使用浏览器存储。
- 页面中的哈希全部在浏览器中用真正的 SHA-256 计算（不使用外部库）。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第2章目录、阶梯一图总结、对决总结 | — |
| `2-01_block-bundle.html` | 区块：打包交易的单位与表头 | R 算盘宝胜 |
| `2-02_hash-fingerprint.html` | 哈希：数据的指纹（雪崩效应、单向性、暴力尝试） | F 果蝇胜 |
| `2-03_hash-chain.html` | 哈希链：改一处，后面全部错位 | X 算盘宝失格 |
| `2-04_history-not-database.html` | 不是数据库而是历史记录 | R 算盘宝胜 |
| `2-05_provenance-cases.html` | 历史记录管理案例：青花鱼、牛肉、房产 | F 果蝇胜 |
| `2-06_mining-race.html` | 挖矿：直接用SHA-256挖矿，算力竞赛与奖励 | R 算盘宝胜 |
| `2-07_difficulty-and-confirmation.html` | 难度调整与确认深度（白皮书第11节攻击概率） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 共用设计与脚本（工具、SHA-256、角色、术语、测验、对决、知识索引、文献包） | |
| `assets/sprites.js` | 角色表情图（仅取本章所用，来自官方仓库图包，96px + 192px） | |
| `docs/IMG_2-0n_*.md` | 每篇的图像制作规格（含外部委托提示词） | |
| `docs/IMG_2-00_index.md` | 本章共用图像规格 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.2（第1章 + 第2章，第3章续写） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决总结：果蝇4胜（含1次失格胜），算盘宝3胜，平局0次。

每篇末尾的「本体·文献包」可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 课程讲义《4次产业时代的金融——区块链的原理 · 区块链服务案例 · 区块链与比特币》p.14–30（未标注作者与年份，PDF生成日期2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第3、4、5、6、7、11节（以大学课程资料库副本核对正文）
- 角色图像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充事项
- 许可证、公开地址（在各篇 `page-meta` 与文献包的待核实清单中以空白标示）
- 8张代表性背景图（`docs/` 规格中的外部委托组）——即使没有，页面也已完整
- 确定第1章仓库地址后，即可在各篇的「上一章」标记处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# ブロックチェーン編 第2章「ブロックチェーン技術」

研究室解説ダッシュボードシリーズのブロックチェーン編の第2章です。博士・ハル（助手）・ショウジョウバエ研究員・アバボットが進める対話型の解説ページ7編と目次で構成されています。第1章「台帳の進化」が「みんなが台帳を分けて持つ」で終わったとすれば、第2章はその台帳の部品（ブロック、ハッシュ、ハッシュチェーン、履歴、採掘、難易度と確定）を一つずつ開きます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ると、ブラウザの言語が対応言語のときその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 見方
- `index.html` をブラウザで開くと目次が出ます。インストールやサーバーは要りません。
- GitHub Pagesで公開するには、リポジトリの設定でPagesをオンにし、ルート（`/`）を選びます。
- 外部へのリクエストはフォント（Google Fonts）だけで、ブラウザのストレージは使いません。
- ページのハッシュはすべてブラウザで実際のSHA-256として計算します（外部ライブラリなし）。

## 構成
| ファイル | 内容 | 対決の結果 |
|---|---|---|
| `index.html` | 第2章の目次、ラダーの一枚要約、対決の集計 | — |
| `2-01_block-bundle.html` | ブロック：取引をまとめる単位とヘッダー | R アバボット勝ち |
| `2-02_hash-fingerprint.html` | ハッシュ：データの指紋（雪崩効果、一方向性、総当たり攻撃） | F ショウジョウバエの勝ち |
| `2-03_hash-chain.html` | ハッシュチェーン：直すと後ろがすべてずれる | X アバボット失格 |
| `2-04_history-not-database.html` | データベースではなく履歴 | R アバボット勝ち |
| `2-05_provenance-cases.html` | 履歴管理の事例：サバ・牛肉・不動産 | F ショウジョウバエの勝ち |
| `2-06_mining-race.html` | 採掘：実際にSHA-256で採掘、計算力の競争と報酬 | R アバボット勝ち |
| `2-07_difficulty-and-confirmation.html` | 難易度調整と確定の深さ（ホワイトペーパー11節の攻撃確率） | F ショウジョウバエの勝ち |
| `assets/lab.css` · `assets/lab.js` | 共通のデザイン・スクリプト（補助関数、SHA-256、キャラクター、用語、クイズ、対決、知識索引、パッケージ） | |
| `assets/sprites.js` | キャラクターの表情画像（公式リポジトリのパックから、この章で使うものだけ、96px＋192px） | |
| `docs/IMG_2-0n_*.md` | 編ごとの画像制作仕様書（外部依頼用のプロンプトを含む） | |
| `docs/IMG_2-00_index.md` | 章の共通画像仕様書 | |
| `docs/KG_00_registry.json` | ブロックチェーン編の知識グラフIDの登録簿 v0.2（第1章＋第2章、第3章が引き継ぐ） | |
| `_build/` | ページを作った生成スクリプト（参考用、消してもページは動く） | |

対決の集計：ショウジョウバエ4勝（失格勝ち1回を含む）、アバボット3勝、引き分け0。

各編の最後の「オントロジー・書誌パッケージ」から、その編の知識グラフ（JSON・JSON-LD・Turtle・CSV）と参考文献（CSL-JSON・BibTeX・RIS）をZIPでダウンロードできます。

## 資料
- 講義資料「4次産業時代の金融 — ブロックチェーンの原理・ブロックチェーンサービスの事例・ブロックチェーンとビットコイン」p.14–30（著者・年の表記なし、PDF作成日2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3・4・5・6・7・11節（大学の講義資料室の写しで本文を確認）
- キャラクター画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 埋めること
- ライセンス、公開アドレス（各編の `page-meta` とパッケージの要確認リストに空欄で表示）
- 代表の背景画像8枚（`docs/` 仕様書の外部依頼セット）— なくてもページは完成状態
- 第1章のリポジトリのアドレスを決めれば、各編の「前の章」表示にリンクを張れます

著者：安相善 · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 2-bob «Blokcheyn texnologiyasi»

Tadqiqot xonasi sharh paneli seriyasining blokcheyn boʻlimidagi ikkinchi bob. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradigan 7 ta interaktiv sharh sahifasi va mundarijadan iborat. 1-bob «Daftar rivoji» «Hamma daftarni birgalikda tutadi» bilan tugagan boʻlsa, 2-bob shu daftarning qismlarini (blok, xesh, xesh zanjiri, tarix, mayning, qiyinlik va tasdiqlash) birma-bir ochadi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash: yuqori menyudagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻriladi
- `index.html` ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborda Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- Sahifadagi barcha xeshlar brauzerda haqiqiy SHA-256 bilan hisoblanadi (tashqi kutubxonasiz).

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijalari |
|---|---|---|
| `index.html` | 2-bob mundarijasi, narvonning bir varaqli xulosasi, bellashuv natijasi | — |
| `2-01_block-bundle.html` | Blok: bitimlarni bogʻlash birligi va sarlavha | R AbaBot gʻolib |
| `2-02_hash-fingerprint.html` | Xesh: maʼlumotning barmoq izi (lavina effekti, bir yoʻnalishli, lugʻat hujumi) | F Pashsha gʻolib |
| `2-03_hash-chain.html` | Xesh zanjiri: oʻzgartirsangiz orqasi buziladi | X AbaBot diskvalifikatsiya |
| `2-04_history-not-database.html` | Maʼlumotlar bazasi emas, tarix | R AbaBot gʻolib |
| `2-05_provenance-cases.html` | Tarix boshqaruvi holatlari: skumbriya, mol goʻshti, uy-joy | F Pashsha gʻolib |
| `2-06_mining-race.html` | Mayning: SHA-256 ni oʻzingiz mayning qilish, hisoblash poygasi va mukofot | R AbaBot gʻolib |
| `2-07_difficulty-and-confirmation.html` | Qiyinlik sozlash va tasdiqlash chuqurligi (whitepaper 11-boʻlim hujum ehtimoli) | F Pashsha gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar (yordamchilar, SHA-256, personajlar, atamalar, testlar, bellashuv, bilimlar indeksi, toʻplam) | |
| `assets/sprites.js` | Personaj ifoda rasmlari (rasmiy ombor paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Har bir qism uchun tasvir texnik topshirigʻi (tashqi buyurtma promptlari bilan) | |
| `docs/IMG_2-00_index.md` | Bob uchun umumiy tasvir topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.2 (1-bob + 2-bob, 3-bob davom ettiradi) | |
| `_build/` | Sahifalarni yaratgan generatsiya skriptlari (maʼlumot uchun, oʻchirilsa ham sahifalar ishlaydi) | |

Bellashuv natijasi: pashsha tadqiqotchisi 4 gʻalaba (diskvalifikatsiya gʻalabasi 1 ta bilan), AbaBot 3 gʻalaba, durang 0.

Har bir qism oxiridagi «Ontologiya va bibliografiya toʻplami»dan oʻsha qismning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — blokcheyn tamoyillari · blokcheyn xizmati holatlari · blokcheyn va bitcoin» darsnomasi, p.14–30 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3, 4, 5, 6, 7, 11-boʻlimlar (universitet kutubxonasi nusxasi boʻyicha matn tekshirildi)
- Personaj rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirilishi kerak
- Litsenziya, ochiq manzil (har bir qismning `page-meta` va toʻplamdagi «tekshirish kerak» roʻyxatida boʻsh joy sifatida belgilangan)
- Asosiy fon rasmlari 8 ta (`docs/` topshirigʻi toʻplami) — boʻlmasa ham sahifalar tayyor
- 1-bob ombori manzili belgilangach, har bir qismdagi «oldingi bob» belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 2 «Технология блокчейна»

Вторая глава раздела о блокчейне в серии «Исследовательская панель разбора». Состоит из семи интерактивных разборов и оглавления, которые ведут Доктор, Хару (ассистент), Исследователь-дрозофила и АбаБот. Глава 1 «Эволюция книги» закончилась на «все держат книгу на руках», а глава 2 вскрывает детали этой книги: блок, хэш, цепочку хэшей, историю, майнинг, сложность и подтверждение.

## Язык

Серия доступна на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 «Язык» или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этот язык. Если вы зашли по адресу перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос — только шрифт (Google Fonts). Браузерное хранилище не используется.
- Все хэши на страницах считаются в браузере настоящим SHA-256 (без внешних библиотек).

## Состав
| Файлы | Содержание | Результаты поединков |
|---|---|---|
| `index.html` | Оглавление главы 2, краткая лестница, итоги поединков | — |
| `2-01_block-bundle.html` | Блок: единица группировки сделок и заголовок | R Победил АбаБот |
| `2-02_hash-fingerprint.html` | Хэш: отпечаток данных (лавинный эффект, односторонность, атака подбором) | F Победила дрозофила |
| `2-03_hash-chain.html` | Цепочка хэшей: исправишь — всё после разойдётся | X АбаБот дисквалифицирован |
| `2-04_history-not-database.html` | История, а не база данных | R Победил АбаБот |
| `2-05_provenance-cases.html` | Кейсы истории: скумбрия, говядина, недвижимость | F Победила дрозофила |
| `2-06_mining-race.html` | Майнинг: настоящий SHA-256 своими руками, гонка мощности и награда | R Победил АбаБот |
| `2-07_difficulty-and-confirmation.html` | Регулировка сложности и глубина подтверждения (расчёт атаки из раздела 11 white paper) | F Победила дрозофила |
| `assets/lab.css` · `assets/lab.js` | Общие дизайн и скрипты (помощники, SHA-256, персонажи, термины, викторина, поединки, индекс знаний, пакет) | |
| `assets/sprites.js` | Изображения выражений персонажей (только те, что нужны этой главе, из общего набора, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Спецификации изображений для каждого разбора (включая внешние промпты) | |
| `docs/IMG_2-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.2 (главы 1 и 2, продолжается в главе 3) | |
| `_build/` | Скрипт генерации страниц (для справки, удаление не ломает страницы) | |

Итоги поединков: дрозофила 4 победы (включая 1 по дисквалификации), АбаБот 3, ничьих 0.

В блоке «Пакет онтологии и библиографии» в конце каждого разбора можно скачать граф знаний этого разбора (JSON · JSON-LD · Turtle · CSV) и список литературы (CSL-JSON · BibTeX · RIS) в виде ZIP.

## Источники
- Учебные материалы «Финтех в 4-ю промышленную эпоху — принципы блокчейна, кейсы сервисов блокчейна, блокчейн и биткоин», стр. 14–30 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 3, 4, 5, 6, 7, 11 (текст сверен по копии из университетского электронного архива)
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно дописать
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждого разбора и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (внешний заказ по спецификации `docs/`) — без них страницы уже готовы
- Когда определим адрес репозитория главы 1, в блоке «предыдущая глава» каждого разбора можно поставить ссылку

Автор: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần Blockchain Chương 2 «Công nghệ blockchain»

Đây là chương thứ hai của phần Blockchain trong loạt Bảng điều khiển giải thích phòng thí nghiệm. Gồm 7 trang giải thích tương tác và mục lục do Tiến sĩ, Trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Chương 1 «Sự tiến hóa của sổ cái» kết thúc ở «mọi người cầm một bản sổ cái»; Chương 2 mở từng bộ phận của sổ cái (khối, băm, chuỗi băm, lịch sử, đào, độ khó và xác nhận).

## Ngôn ngữ

Loạt này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong ô 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Vào bằng địa chỉ bản dịch thì mở luôn.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công bố bằng GitHub Pages, bật Pages trong cài đặt kho và chọn gốc (`/`).
- Yêu cầu bên ngoài chỉ có phông chữ (Google Fonts); không dùng bộ nhớ lưu trữ của trình duyệt.
- Mọi băm trên trang đều được tính bằng SHA-256 thật trong trình duyệt (không dùng thư viện ngoài).

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 2, tóm tắt thang trên một trang, kết quả đối đầu | — |
| `2-01_block-bundle.html` | Khối: đơn vị gom giao dịch và phần đầu | R AbaBot thắng |
| `2-02_hash-fingerprint.html` | Băm: dấu vân tay dữ liệu (hiệu ứng tuyết lở, một chiều, tấn công đối chiếu) | F Ruồi giấm thắng |
| `2-03_hash-chain.html` | Chuỗi băm: sửa một khối là phần sau đều lệch | X AbaBot bị loại |
| `2-04_history-not-database.html` | Lịch sử chứ không phải cơ sở dữ liệu | R AbaBot thắng |
| `2-05_provenance-cases.html` | Ví dụ quản lý lịch sử: cá thu, thịt bò, bất động sản | F Ruồi giấm thắng |
| `2-06_mining-race.html` | Đào: đào SHA-256 trực tiếp, cuộc đua năng lực và phần thưởng | R AbaBot thắng |
| `2-07_difficulty-and-confirmation.html` | Điều chỉnh độ khó và độ sâu xác nhận (xác suất tấn công mục 11 sách trắng) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung (công cụ, SHA-256, nhân vật, thuật ngữ, câu đố, đối đầu, chỉ mục tri thức, gói) | |
| `assets/sprites.js` | Ảnh biểu cảm nhân vật (chỉ phần dùng trong chương này từ bộ tệp chính thức, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_2-00_index.md` | Đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần Blockchain v0.2 (Chương 1 + 2; Chương 3 tiếp nối) | |
| `_build/` | Script tạo trang (tham khảo, xóa đi trang vẫn chạy) | |

Kết quả đối đầu: Ruồi giấm 4 thắng (kể cả 1 thắng do bị loại), AbaBot 3 thắng, hòa 0.

Ở cuối mỗi phần, mục «Gói bản thể học · thư mục» cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý của blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin», tr.14–30 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Mục 3·4·5·6·7·11 (đối chiếu nội dung từ bản sao của thư viện học liệu)
- Ảnh nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần điền thêm
- Giấy phép, địa chỉ công bố (được đánh dấu trống trong `page-meta` của từng phần và danh sách «cần kiểm tra» của gói)
- 8 ảnh nền đại diện (gói thuê ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi có địa chỉ kho Chương 1, có thể gắn liên kết vào mục «chương trước» của mỗi phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Blokcheyn boʻlimi 2-bob «Blokcheyn texnologiyasi»

Tadqiqot xonasi sharh paneli seriyasining blokcheyn boʻlimidagi ikkinchi bob. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradigan 7 ta interaktiv sharh sahifasi va mundarijadan iborat. 1-bob «Daftar rivoji» «Hamma daftarni birgalikda tutadi» bilan tugagan boʻlsa, 2-bob shu daftarning qismlarini (blok, xesh, xesh zanjiri, tarix, mayning, qiyinlik va tasdiqlash) birma-bir ochadi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash: yuqori menyudagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻriladi
- `index.html` ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborda Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- Sahifadagi barcha xeshlar brauzerda haqiqiy SHA-256 bilan hisoblanadi (tashqi kutubxonasiz).

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijalari |
|---|---|---|
| `index.html` | 2-bob mundarijasi, narvonning bir varaqli xulosasi, bellashuv natijasi | — |
| `2-01_block-bundle.html` | Blok: bitimlarni bogʻlash birligi va sarlavha | R AbaBot gʻolib |
| `2-02_hash-fingerprint.html` | Xesh: maʼlumotning barmoq izi (lavina effekti, bir yoʻnalishli, lugʻat hujumi) | F Pashsha gʻolib |
| `2-03_hash-chain.html` | Xesh zanjiri: oʻzgartirsangiz orqasi buziladi | X AbaBot diskvalifikatsiya |
| `2-04_history-not-database.html` | Maʼlumotlar bazasi emas, tarix | R AbaBot gʻolib |
| `2-05_provenance-cases.html` | Tarix boshqaruvi holatlari: skumbriya, mol goʻshti, uy-joy | F Pashsha gʻolib |
| `2-06_mining-race.html` | Mayning: SHA-256 ni oʻzingiz mayning qilish, hisoblash poygasi va mukofot | R AbaBot gʻolib |
| `2-07_difficulty-and-confirmation.html` | Qiyinlik sozlash va tasdiqlash chuqurligi (whitepaper 11-boʻlim hujum ehtimoli) | F Pashsha gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar (yordamchilar, SHA-256, personajlar, atamalar, testlar, bellashuv, bilimlar indeksi, toʻplam) | |
| `assets/sprites.js` | Personaj ifoda rasmlari (rasmiy ombor paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Har bir qism uchun tasvir texnik topshirigʻi (tashqi buyurtma promptlari bilan) | |
| `docs/IMG_2-00_index.md` | Bob uchun umumiy tasvir topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.2 (1-bob + 2-bob, 3-bob davom ettiradi) | |
| `_build/` | Sahifalarni yaratgan generatsiya skriptlari (maʼlumot uchun, oʻchirilsa ham sahifalar ishlaydi) | |

Bellashuv natijasi: pashsha tadqiqotchisi 4 gʻalaba (diskvalifikatsiya gʻalabasi 1 ta bilan), AbaBot 3 gʻalaba, durang 0.

Har bir qism oxiridagi «Ontologiya va bibliografiya toʻplami»dan oʻsha qismning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — blokcheyn tamoyillari · blokcheyn xizmati holatlari · blokcheyn va bitcoin» darsnomasi, p.14–30 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3, 4, 5, 6, 7, 11-boʻlimlar (universitet kutubxonasi nusxasi boʻyicha matn tekshirildi)
- Personaj rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirilishi kerak
- Litsenziya, ochiq manzil (har bir qismning `page-meta` va toʻplamdagi «tekshirish kerak» roʻyxatida boʻsh joy sifatida belgilangan)
- Asosiy fon rasmlari 8 ta (`docs/` topshirigʻi toʻplami) — boʻlmasa ham sahifalar tayyor
- 1-bob ombori manzili belgilangach, har bir qismdagi «oldingi bob» belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain series Chapter 2 "Blockchain technology"

This is the second chapter of the Blockchain series in the lab commentary dashboard collection. It has seven interactive explainer pages and an index, led by the Doctor, Haru (assistant), the Fruit Fly Researcher, and AbaBot. Chapter 1 "Evolution of the ledger" ended with "everyone holds the ledger"; Chapter 2 opens its parts one by one (blocks, hashes, hash chains, history, mining, difficulty and confirmation).

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to a Korean page, if your browser language is a supported language, it moves to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (or the matching code) to the end of the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## How to use
- Open `index.html` in a browser to see the contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is Google Fonts; the browser's storage is not used.
- All hashes on the pages are computed in the browser with real SHA-256 (no external library).

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 2 contents, one-page ladder summary, showdown summary | — |
| `2-01_block-bundle.html` | Blocks: the unit that bundles transactions and its header | R AbaBot wins |
| `2-02_hash-fingerprint.html` | Hashes: fingerprints of data (avalanche effect, one-way, brute-force attacks) | F Fruit fly wins |
| `2-03_hash-chain.html` | Hash chains: change one and everything after breaks | X AbaBot disqualified |
| `2-04_history-not-database.html` | History, not database | R AbaBot wins |
| `2-05_provenance-cases.html` | History management cases: mackerel, beef, real estate | F Fruit fly wins |
| `2-06_mining-race.html` | Mining: direct SHA-256 mining, hashrate race and rewards | R AbaBot wins |
| `2-07_difficulty-and-confirmation.html` | Difficulty adjustment and confirmation depth (whitepaper section 11 attack probability) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts (helpers, SHA-256, characters, terms, quizzes, showdowns, knowledge index, package) | |
| `assets/sprites.js` | Character expression art (only what this chapter uses from the official repository pack, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Per-part image specifications (including external commission prompts) | |
| `docs/IMG_2-00_index.md` | Chapter shared image specifications | |
| `docs/KG_00_registry.json` | Blockchain series knowledge graph ID register v0.2 (Chapters 1 + 2, continued by Chapter 3) | |
| `_build/` | Generation scripts that built the pages (for reference; pages work even if deleted) | |

Showdown summary: fruit fly 4 wins (including 1 disqualification win), AbaBot 3 wins, 0 draws.

From the "Ontology & bibliography package" at the end of each part, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture material "Finance in the Fourth Industrial Age — Principles of blockchain · Blockchain service cases · Blockchain and Bitcoin" pp. 14–30 (no author or year listed, PDF generated 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 3, 4, 5, 6, 7, and 11 (text checked against a university course library copy)
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License, public address (shown as blanks in each page's `page-meta` and in the needs-checking list of the bundle)
- 8 representative background images (external commission set in the `docs/` specifications) — pages are complete without them
- Once the Chapter 1 repository address is set, each part's "previous chapter" link can point to it

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第2章「区块链技术」

这是研究室解读仪表板系列区块链篇的第二章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持，包含7篇交互式解读页面与目录。第1章「账本的演进」止于「大家各持一份账本」，第2章则拆开账本的零件（区块、哈希、哈希链、历史记录、挖矿、难度与确认）。

## 语言

本系列提供韩语原版与6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，将切换到对应语言版。直接以译本地址打开则保持不变。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 的形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 查看方法
- 用浏览器打开 `index.html` 即可看到目录。无需安装或服务器。
- 若要通过 GitHub Pages 公开，在仓库设置中开启 Pages 并选择根目录（`/`）即可。
- 外部请求仅有字体（Google Fonts）一项，不使用浏览器存储。
- 页面中的哈希全部在浏览器中用真正的 SHA-256 计算（不使用外部库）。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第2章目录、阶梯一图总结、对决总结 | — |
| `2-01_block-bundle.html` | 区块：打包交易的单位与表头 | R 算盘宝胜 |
| `2-02_hash-fingerprint.html` | 哈希：数据的指纹（雪崩效应、单向性、暴力尝试） | F 果蝇胜 |
| `2-03_hash-chain.html` | 哈希链：改一处，后面全部错位 | X 算盘宝失格 |
| `2-04_history-not-database.html` | 不是数据库而是历史记录 | R 算盘宝胜 |
| `2-05_provenance-cases.html` | 历史记录管理案例：青花鱼、牛肉、房产 | F 果蝇胜 |
| `2-06_mining-race.html` | 挖矿：直接用SHA-256挖矿，算力竞赛与奖励 | R 算盘宝胜 |
| `2-07_difficulty-and-confirmation.html` | 难度调整与确认深度（白皮书第11节攻击概率） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 共用设计与脚本（工具、SHA-256、角色、术语、测验、对决、知识索引、文献包） | |
| `assets/sprites.js` | 角色表情图（仅取本章所用，来自官方仓库图包，96px + 192px） | |
| `docs/IMG_2-0n_*.md` | 每篇的图像制作规格（含外部委托提示词） | |
| `docs/IMG_2-00_index.md` | 本章共用图像规格 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.2（第1章 + 第2章，第3章续写） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决总结：果蝇4胜（含1次失格胜），算盘宝3胜，平局0次。

每篇末尾的「本体·文献包」可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 课程讲义《4次产业时代的金融——区块链的原理 · 区块链服务案例 · 区块链与比特币》p.14–30（未标注作者与年份，PDF生成日期2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第3、4、5、6、7、11节（以大学课程资料库副本核对正文）
- 角色图像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充事项
- 许可证、公开地址（在各篇 `page-meta` 与文献包的待核实清单中以空白标示）
- 8张代表性背景图（`docs/` 规格中的外部委托组）——即使没有，页面也已完整
- 确定第1章仓库地址后，即可在各篇的「上一章」标记处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# ブロックチェーン編 第2章「ブロックチェーン技術」

研究室解説ダッシュボードシリーズのブロックチェーン編の第2章です。博士・ハル（助手）・ショウジョウバエ研究員・アバボットが進める対話型の解説ページ7編と目次で構成されています。第1章「台帳の進化」が「みんなが台帳を分けて持つ」で終わったとすれば、第2章はその台帳の部品（ブロック、ハッシュ、ハッシュチェーン、履歴、採掘、難易度と確定）を一つずつ開きます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ると、ブラウザの言語が対応言語のときその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 見方
- `index.html` をブラウザで開くと目次が出ます。インストールやサーバーは要りません。
- GitHub Pagesで公開するには、リポジトリの設定でPagesをオンにし、ルート（`/`）を選びます。
- 外部へのリクエストはフォント（Google Fonts）だけで、ブラウザのストレージは使いません。
- ページのハッシュはすべてブラウザで実際のSHA-256として計算します（外部ライブラリなし）。

## 構成
| ファイル | 内容 | 対決の結果 |
|---|---|---|
| `index.html` | 第2章の目次、ラダーの一枚要約、対決の集計 | — |
| `2-01_block-bundle.html` | ブロック：取引をまとめる単位とヘッダー | R アバボット勝ち |
| `2-02_hash-fingerprint.html` | ハッシュ：データの指紋（雪崩効果、一方向性、総当たり攻撃） | F ショウジョウバエの勝ち |
| `2-03_hash-chain.html` | ハッシュチェーン：直すと後ろがすべてずれる | X アバボット失格 |
| `2-04_history-not-database.html` | データベースではなく履歴 | R アバボット勝ち |
| `2-05_provenance-cases.html` | 履歴管理の事例：サバ・牛肉・不動産 | F ショウジョウバエの勝ち |
| `2-06_mining-race.html` | 採掘：実際にSHA-256で採掘、計算力の競争と報酬 | R アバボット勝ち |
| `2-07_difficulty-and-confirmation.html` | 難易度調整と確定の深さ（ホワイトペーパー11節の攻撃確率） | F ショウジョウバエの勝ち |
| `assets/lab.css` · `assets/lab.js` | 共通のデザイン・スクリプト（補助関数、SHA-256、キャラクター、用語、クイズ、対決、知識索引、パッケージ） | |
| `assets/sprites.js` | キャラクターの表情画像（公式リポジトリのパックから、この章で使うものだけ、96px＋192px） | |
| `docs/IMG_2-0n_*.md` | 編ごとの画像制作仕様書（外部依頼用のプロンプトを含む） | |
| `docs/IMG_2-00_index.md` | 章の共通画像仕様書 | |
| `docs/KG_00_registry.json` | ブロックチェーン編の知識グラフIDの登録簿 v0.2（第1章＋第2章、第3章が引き継ぐ） | |
| `_build/` | ページを作った生成スクリプト（参考用、消してもページは動く） | |

対決の集計：ショウジョウバエ4勝（失格勝ち1回を含む）、アバボット3勝、引き分け0。

各編の最後の「オントロジー・書誌パッケージ」から、その編の知識グラフ（JSON・JSON-LD・Turtle・CSV）と参考文献（CSL-JSON・BibTeX・RIS）をZIPでダウンロードできます。

## 資料
- 講義資料「4次産業時代の金融 — ブロックチェーンの原理・ブロックチェーンサービスの事例・ブロックチェーンとビットコイン」p.14–30（著者・年の表記なし、PDF作成日2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3・4・5・6・7・11節（大学の講義資料室の写しで本文を確認）
- キャラクター画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 埋めること
- ライセンス、公開アドレス（各編の `page-meta` とパッケージの要確認リストに空欄で表示）
- 代表の背景画像8枚（`docs/` 仕様書の外部依頼セット）— なくてもページは完成状態
- 第1章のリポジトリのアドレスを決めれば、各編の「前の章」表示にリンクを張れます

著者：安相善 · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 2-bob «Blokcheyn texnologiyasi»

Tadqiqot xonasi sharh paneli seriyasining blokcheyn boʻlimidagi ikkinchi bob. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradigan 7 ta interaktiv sharh sahifasi va mundarijadan iborat. 1-bob «Daftar rivoji» «Hamma daftarni birgalikda tutadi» bilan tugagan boʻlsa, 2-bob shu daftarning qismlarini (blok, xesh, xesh zanjiri, tarix, mayning, qiyinlik va tasdiqlash) birma-bir ochadi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash: yuqori menyudagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻriladi
- `index.html` ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborda Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- Sahifadagi barcha xeshlar brauzerda haqiqiy SHA-256 bilan hisoblanadi (tashqi kutubxonasiz).

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijalari |
|---|---|---|
| `index.html` | 2-bob mundarijasi, narvonning bir varaqli xulosasi, bellashuv natijasi | — |
| `2-01_block-bundle.html` | Blok: bitimlarni bogʻlash birligi va sarlavha | R AbaBot gʻolib |
| `2-02_hash-fingerprint.html` | Xesh: maʼlumotning barmoq izi (lavina effekti, bir yoʻnalishli, lugʻat hujumi) | F Pashsha gʻolib |
| `2-03_hash-chain.html` | Xesh zanjiri: oʻzgartirsangiz orqasi buziladi | X AbaBot diskvalifikatsiya |
| `2-04_history-not-database.html` | Maʼlumotlar bazasi emas, tarix | R AbaBot gʻolib |
| `2-05_provenance-cases.html` | Tarix boshqaruvi holatlari: skumbriya, mol goʻshti, uy-joy | F Pashsha gʻolib |
| `2-06_mining-race.html` | Mayning: SHA-256 ni oʻzingiz mayning qilish, hisoblash poygasi va mukofot | R AbaBot gʻolib |
| `2-07_difficulty-and-confirmation.html` | Qiyinlik sozlash va tasdiqlash chuqurligi (whitepaper 11-boʻlim hujum ehtimoli) | F Pashsha gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar (yordamchilar, SHA-256, personajlar, atamalar, testlar, bellashuv, bilimlar indeksi, toʻplam) | |
| `assets/sprites.js` | Personaj ifoda rasmlari (rasmiy ombor paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Har bir qism uchun tasvir texnik topshirigʻi (tashqi buyurtma promptlari bilan) | |
| `docs/IMG_2-00_index.md` | Bob uchun umumiy tasvir topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.2 (1-bob + 2-bob, 3-bob davom ettiradi) | |
| `_build/` | Sahifalarni yaratgan generatsiya skriptlari (maʼlumot uchun, oʻchirilsa ham sahifalar ishlaydi) | |

Bellashuv natijasi: pashsha tadqiqotchisi 4 gʻalaba (diskvalifikatsiya gʻalabasi 1 ta bilan), AbaBot 3 gʻalaba, durang 0.

Har bir qism oxiridagi «Ontologiya va bibliografiya toʻplami»dan oʻsha qismning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — blokcheyn tamoyillari · blokcheyn xizmati holatlari · blokcheyn va bitcoin» darsnomasi, p.14–30 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3, 4, 5, 6, 7, 11-boʻlimlar (universitet kutubxonasi nusxasi boʻyicha matn tekshirildi)
- Personaj rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirilishi kerak
- Litsenziya, ochiq manzil (har bir qismning `page-meta` va toʻplamdagi «tekshirish kerak» roʻyxatida boʻsh joy sifatida belgilangan)
- Asosiy fon rasmlari 8 ta (`docs/` topshirigʻi toʻplami) — boʻlmasa ham sahifalar tayyor
- 1-bob ombori manzili belgilangach, har bir qismdagi «oldingi bob» belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 2 «Технология блокчейна»

Вторая глава раздела о блокчейне в серии «Исследовательская панель разбора». Состоит из семи интерактивных разборов и оглавления, которые ведут Доктор, Хару (ассистент), Исследователь-дрозофила и АбаБот. Глава 1 «Эволюция книги» закончилась на «все держат книгу на руках», а глава 2 вскрывает детали этой книги: блок, хэш, цепочку хэшей, историю, майнинг, сложность и подтверждение.

## Язык

Серия доступна на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 «Язык» или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этот язык. Если вы зашли по адресу перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос — только шрифт (Google Fonts). Браузерное хранилище не используется.
- Все хэши на страницах считаются в браузере настоящим SHA-256 (без внешних библиотек).

## Состав
| Файлы | Содержание | Результаты поединков |
|---|---|---|
| `index.html` | Оглавление главы 2, краткая лестница, итоги поединков | — |
| `2-01_block-bundle.html` | Блок: единица группировки сделок и заголовок | R Победил АбаБот |
| `2-02_hash-fingerprint.html` | Хэш: отпечаток данных (лавинный эффект, односторонность, атака подбором) | F Победила дрозофила |
| `2-03_hash-chain.html` | Цепочка хэшей: исправишь — всё после разойдётся | X АбаБот дисквалифицирован |
| `2-04_history-not-database.html` | История, а не база данных | R Победил АбаБот |
| `2-05_provenance-cases.html` | Кейсы истории: скумбрия, говядина, недвижимость | F Победила дрозофила |
| `2-06_mining-race.html` | Майнинг: настоящий SHA-256 своими руками, гонка мощности и награда | R Победил АбаБот |
| `2-07_difficulty-and-confirmation.html` | Регулировка сложности и глубина подтверждения (расчёт атаки из раздела 11 white paper) | F Победила дрозофила |
| `assets/lab.css` · `assets/lab.js` | Общие дизайн и скрипты (помощники, SHA-256, персонажи, термины, викторина, поединки, индекс знаний, пакет) | |
| `assets/sprites.js` | Изображения выражений персонажей (только те, что нужны этой главе, из общего набора, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Спецификации изображений для каждого разбора (включая внешние промпты) | |
| `docs/IMG_2-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.2 (главы 1 и 2, продолжается в главе 3) | |
| `_build/` | Скрипт генерации страниц (для справки, удаление не ломает страницы) | |

Итоги поединков: дрозофила 4 победы (включая 1 по дисквалификации), АбаБот 3, ничьих 0.

В блоке «Пакет онтологии и библиографии» в конце каждого разбора можно скачать граф знаний этого разбора (JSON · JSON-LD · Turtle · CSV) и список литературы (CSL-JSON · BibTeX · RIS) в виде ZIP.

## Источники
- Учебные материалы «Финтех в 4-ю промышленную эпоху — принципы блокчейна, кейсы сервисов блокчейна, блокчейн и биткоин», стр. 14–30 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 3, 4, 5, 6, 7, 11 (текст сверен по копии из университетского электронного архива)
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно дописать
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждого разбора и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (внешний заказ по спецификации `docs/`) — без них страницы уже готовы
- Когда определим адрес репозитория главы 1, в блоке «предыдущая глава» каждого разбора можно поставить ссылку

Автор: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần Blockchain Chương 2 «Công nghệ blockchain»

Đây là chương thứ hai của phần Blockchain trong loạt Bảng điều khiển giải thích phòng thí nghiệm. Gồm 7 trang giải thích tương tác và mục lục do Tiến sĩ, Trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Chương 1 «Sự tiến hóa của sổ cái» kết thúc ở «mọi người cầm một bản sổ cái»; Chương 2 mở từng bộ phận của sổ cái (khối, băm, chuỗi băm, lịch sử, đào, độ khó và xác nhận).

## Ngôn ngữ

Loạt này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong ô 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Vào bằng địa chỉ bản dịch thì mở luôn.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công bố bằng GitHub Pages, bật Pages trong cài đặt kho và chọn gốc (`/`).
- Yêu cầu bên ngoài chỉ có phông chữ (Google Fonts); không dùng bộ nhớ lưu trữ của trình duyệt.
- Mọi băm trên trang đều được tính bằng SHA-256 thật trong trình duyệt (không dùng thư viện ngoài).

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 2, tóm tắt thang trên một trang, kết quả đối đầu | — |
| `2-01_block-bundle.html` | Khối: đơn vị gom giao dịch và phần đầu | R AbaBot thắng |
| `2-02_hash-fingerprint.html` | Băm: dấu vân tay dữ liệu (hiệu ứng tuyết lở, một chiều, tấn công đối chiếu) | F Ruồi giấm thắng |
| `2-03_hash-chain.html` | Chuỗi băm: sửa một khối là phần sau đều lệch | X AbaBot bị loại |
| `2-04_history-not-database.html` | Lịch sử chứ không phải cơ sở dữ liệu | R AbaBot thắng |
| `2-05_provenance-cases.html` | Ví dụ quản lý lịch sử: cá thu, thịt bò, bất động sản | F Ruồi giấm thắng |
| `2-06_mining-race.html` | Đào: đào SHA-256 trực tiếp, cuộc đua năng lực và phần thưởng | R AbaBot thắng |
| `2-07_difficulty-and-confirmation.html` | Điều chỉnh độ khó và độ sâu xác nhận (xác suất tấn công mục 11 sách trắng) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung (công cụ, SHA-256, nhân vật, thuật ngữ, câu đố, đối đầu, chỉ mục tri thức, gói) | |
| `assets/sprites.js` | Ảnh biểu cảm nhân vật (chỉ phần dùng trong chương này từ bộ tệp chính thức, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_2-00_index.md` | Đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần Blockchain v0.2 (Chương 1 + 2; Chương 3 tiếp nối) | |
| `_build/` | Script tạo trang (tham khảo, xóa đi trang vẫn chạy) | |

Kết quả đối đầu: Ruồi giấm 4 thắng (kể cả 1 thắng do bị loại), AbaBot 3 thắng, hòa 0.

Ở cuối mỗi phần, mục «Gói bản thể học · thư mục» cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý của blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin», tr.14–30 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Mục 3·4·5·6·7·11 (đối chiếu nội dung từ bản sao của thư viện học liệu)
- Ảnh nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần điền thêm
- Giấy phép, địa chỉ công bố (được đánh dấu trống trong `page-meta` của từng phần và danh sách «cần kiểm tra» của gói)
- 8 ảnh nền đại diện (gói thuê ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi có địa chỉ kho Chương 1, có thể gắn liên kết vào mục «chương trước» của mỗi phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Раздел о блокчейне, глава 2 «Технология блокчейна»

Вторая глава раздела о блокчейне в серии «Исследовательская панель разбора». Состоит из семи интерактивных разборов и оглавления, которые ведут Доктор, Хару (ассистент), Исследователь-дрозофила и АбаБот. Глава 1 «Эволюция книги» закончилась на «все держат книгу на руках», а глава 2 вскрывает детали этой книги: блок, хэш, цепочку хэшей, историю, майнинг, сложность и подтверждение.

## Язык

Серия доступна на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 «Язык» или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этот язык. Если вы зашли по адресу перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос — только шрифт (Google Fonts). Браузерное хранилище не используется.
- Все хэши на страницах считаются в браузере настоящим SHA-256 (без внешних библиотек).

## Состав
| Файлы | Содержание | Результаты поединков |
|---|---|---|
| `index.html` | Оглавление главы 2, краткая лестница, итоги поединков | — |
| `2-01_block-bundle.html` | Блок: единица группировки сделок и заголовок | R Победил АбаБот |
| `2-02_hash-fingerprint.html` | Хэш: отпечаток данных (лавинный эффект, односторонность, атака подбором) | F Победила дрозофила |
| `2-03_hash-chain.html` | Цепочка хэшей: исправишь — всё после разойдётся | X АбаБот дисквалифицирован |
| `2-04_history-not-database.html` | История, а не база данных | R Победил АбаБот |
| `2-05_provenance-cases.html` | Кейсы истории: скумбрия, говядина, недвижимость | F Победила дрозофила |
| `2-06_mining-race.html` | Майнинг: настоящий SHA-256 своими руками, гонка мощности и награда | R Победил АбаБот |
| `2-07_difficulty-and-confirmation.html` | Регулировка сложности и глубина подтверждения (расчёт атаки из раздела 11 white paper) | F Победила дрозофила |
| `assets/lab.css` · `assets/lab.js` | Общие дизайн и скрипты (помощники, SHA-256, персонажи, термины, викторина, поединки, индекс знаний, пакет) | |
| `assets/sprites.js` | Изображения выражений персонажей (только те, что нужны этой главе, из общего набора, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Спецификации изображений для каждого разбора (включая внешние промпты) | |
| `docs/IMG_2-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.2 (главы 1 и 2, продолжается в главе 3) | |
| `_build/` | Скрипт генерации страниц (для справки, удаление не ломает страницы) | |

Итоги поединков: дрозофила 4 победы (включая 1 по дисквалификации), АбаБот 3, ничьих 0.

В блоке «Пакет онтологии и библиографии» в конце каждого разбора можно скачать граф знаний этого разбора (JSON · JSON-LD · Turtle · CSV) и список литературы (CSL-JSON · BibTeX · RIS) в виде ZIP.

## Источники
- Учебные материалы «Финтех в 4-ю промышленную эпоху — принципы блокчейна, кейсы сервисов блокчейна, блокчейн и биткоин», стр. 14–30 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 3, 4, 5, 6, 7, 11 (текст сверен по копии из университетского электронного архива)
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно дописать
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждого разбора и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (внешний заказ по спецификации `docs/`) — без них страницы уже готовы
- Когда определим адрес репозитория главы 1, в блоке «предыдущая глава» каждого разбора можно поставить ссылку

Автор: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain series Chapter 2 "Blockchain technology"

This is the second chapter of the Blockchain series in the lab commentary dashboard collection. It has seven interactive explainer pages and an index, led by the Doctor, Haru (assistant), the Fruit Fly Researcher, and AbaBot. Chapter 1 "Evolution of the ledger" ended with "everyone holds the ledger"; Chapter 2 opens its parts one by one (blocks, hashes, hash chains, history, mining, difficulty and confirmation).

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to a Korean page, if your browser language is a supported language, it moves to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (or the matching code) to the end of the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## How to use
- Open `index.html` in a browser to see the contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is Google Fonts; the browser's storage is not used.
- All hashes on the pages are computed in the browser with real SHA-256 (no external library).

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 2 contents, one-page ladder summary, showdown summary | — |
| `2-01_block-bundle.html` | Blocks: the unit that bundles transactions and its header | R AbaBot wins |
| `2-02_hash-fingerprint.html` | Hashes: fingerprints of data (avalanche effect, one-way, brute-force attacks) | F Fruit fly wins |
| `2-03_hash-chain.html` | Hash chains: change one and everything after breaks | X AbaBot disqualified |
| `2-04_history-not-database.html` | History, not database | R AbaBot wins |
| `2-05_provenance-cases.html` | History management cases: mackerel, beef, real estate | F Fruit fly wins |
| `2-06_mining-race.html` | Mining: direct SHA-256 mining, hashrate race and rewards | R AbaBot wins |
| `2-07_difficulty-and-confirmation.html` | Difficulty adjustment and confirmation depth (whitepaper section 11 attack probability) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts (helpers, SHA-256, characters, terms, quizzes, showdowns, knowledge index, package) | |
| `assets/sprites.js` | Character expression art (only what this chapter uses from the official repository pack, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Per-part image specifications (including external commission prompts) | |
| `docs/IMG_2-00_index.md` | Chapter shared image specifications | |
| `docs/KG_00_registry.json` | Blockchain series knowledge graph ID register v0.2 (Chapters 1 + 2, continued by Chapter 3) | |
| `_build/` | Generation scripts that built the pages (for reference; pages work even if deleted) | |

Showdown summary: fruit fly 4 wins (including 1 disqualification win), AbaBot 3 wins, 0 draws.

From the "Ontology & bibliography package" at the end of each part, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture material "Finance in the Fourth Industrial Age — Principles of blockchain · Blockchain service cases · Blockchain and Bitcoin" pp. 14–30 (no author or year listed, PDF generated 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 3, 4, 5, 6, 7, and 11 (text checked against a university course library copy)
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License, public address (shown as blanks in each page's `page-meta` and in the needs-checking list of the bundle)
- 8 representative background images (external commission set in the `docs/` specifications) — pages are complete without them
- Once the Chapter 1 repository address is set, each part's "previous chapter" link can point to it

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第2章「区块链技术」

这是研究室解读仪表板系列区块链篇的第二章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持，包含7篇交互式解读页面与目录。第1章「账本的演进」止于「大家各持一份账本」，第2章则拆开账本的零件（区块、哈希、哈希链、历史记录、挖矿、难度与确认）。

## 语言

本系列提供韩语原版与6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，将切换到对应语言版。直接以译本地址打开则保持不变。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 的形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 查看方法
- 用浏览器打开 `index.html` 即可看到目录。无需安装或服务器。
- 若要通过 GitHub Pages 公开，在仓库设置中开启 Pages 并选择根目录（`/`）即可。
- 外部请求仅有字体（Google Fonts）一项，不使用浏览器存储。
- 页面中的哈希全部在浏览器中用真正的 SHA-256 计算（不使用外部库）。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第2章目录、阶梯一图总结、对决总结 | — |
| `2-01_block-bundle.html` | 区块：打包交易的单位与表头 | R 算盘宝胜 |
| `2-02_hash-fingerprint.html` | 哈希：数据的指纹（雪崩效应、单向性、暴力尝试） | F 果蝇胜 |
| `2-03_hash-chain.html` | 哈希链：改一处，后面全部错位 | X 算盘宝失格 |
| `2-04_history-not-database.html` | 不是数据库而是历史记录 | R 算盘宝胜 |
| `2-05_provenance-cases.html` | 历史记录管理案例：青花鱼、牛肉、房产 | F 果蝇胜 |
| `2-06_mining-race.html` | 挖矿：直接用SHA-256挖矿，算力竞赛与奖励 | R 算盘宝胜 |
| `2-07_difficulty-and-confirmation.html` | 难度调整与确认深度（白皮书第11节攻击概率） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 共用设计与脚本（工具、SHA-256、角色、术语、测验、对决、知识索引、文献包） | |
| `assets/sprites.js` | 角色表情图（仅取本章所用，来自官方仓库图包，96px + 192px） | |
| `docs/IMG_2-0n_*.md` | 每篇的图像制作规格（含外部委托提示词） | |
| `docs/IMG_2-00_index.md` | 本章共用图像规格 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.2（第1章 + 第2章，第3章续写） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决总结：果蝇4胜（含1次失格胜），算盘宝3胜，平局0次。

每篇末尾的「本体·文献包」可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 课程讲义《4次产业时代的金融——区块链的原理 · 区块链服务案例 · 区块链与比特币》p.14–30（未标注作者与年份，PDF生成日期2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第3、4、5、6、7、11节（以大学课程资料库副本核对正文）
- 角色图像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充事项
- 许可证、公开地址（在各篇 `page-meta` 与文献包的待核实清单中以空白标示）
- 8张代表性背景图（`docs/` 规格中的外部委托组）——即使没有，页面也已完整
- 确定第1章仓库地址后，即可在各篇的「上一章」标记处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# ブロックチェーン編 第2章「ブロックチェーン技術」

研究室解説ダッシュボードシリーズのブロックチェーン編の第2章です。博士・ハル（助手）・ショウジョウバエ研究員・アバボットが進める対話型の解説ページ7編と目次で構成されています。第1章「台帳の進化」が「みんなが台帳を分けて持つ」で終わったとすれば、第2章はその台帳の部品（ブロック、ハッシュ、ハッシュチェーン、履歴、採掘、難易度と確定）を一つずつ開きます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ると、ブラウザの言語が対応言語のときその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 見方
- `index.html` をブラウザで開くと目次が出ます。インストールやサーバーは要りません。
- GitHub Pagesで公開するには、リポジトリの設定でPagesをオンにし、ルート（`/`）を選びます。
- 外部へのリクエストはフォント（Google Fonts）だけで、ブラウザのストレージは使いません。
- ページのハッシュはすべてブラウザで実際のSHA-256として計算します（外部ライブラリなし）。

## 構成
| ファイル | 内容 | 対決の結果 |
|---|---|---|
| `index.html` | 第2章の目次、ラダーの一枚要約、対決の集計 | — |
| `2-01_block-bundle.html` | ブロック：取引をまとめる単位とヘッダー | R アバボット勝ち |
| `2-02_hash-fingerprint.html` | ハッシュ：データの指紋（雪崩効果、一方向性、総当たり攻撃） | F ショウジョウバエの勝ち |
| `2-03_hash-chain.html` | ハッシュチェーン：直すと後ろがすべてずれる | X アバボット失格 |
| `2-04_history-not-database.html` | データベースではなく履歴 | R アバボット勝ち |
| `2-05_provenance-cases.html` | 履歴管理の事例：サバ・牛肉・不動産 | F ショウジョウバエの勝ち |
| `2-06_mining-race.html` | 採掘：実際にSHA-256で採掘、計算力の競争と報酬 | R アバボット勝ち |
| `2-07_difficulty-and-confirmation.html` | 難易度調整と確定の深さ（ホワイトペーパー11節の攻撃確率） | F ショウジョウバエの勝ち |
| `assets/lab.css` · `assets/lab.js` | 共通のデザイン・スクリプト（補助関数、SHA-256、キャラクター、用語、クイズ、対決、知識索引、パッケージ） | |
| `assets/sprites.js` | キャラクターの表情画像（公式リポジトリのパックから、この章で使うものだけ、96px＋192px） | |
| `docs/IMG_2-0n_*.md` | 編ごとの画像制作仕様書（外部依頼用のプロンプトを含む） | |
| `docs/IMG_2-00_index.md` | 章の共通画像仕様書 | |
| `docs/KG_00_registry.json` | ブロックチェーン編の知識グラフIDの登録簿 v0.2（第1章＋第2章、第3章が引き継ぐ） | |
| `_build/` | ページを作った生成スクリプト（参考用、消してもページは動く） | |

対決の集計：ショウジョウバエ4勝（失格勝ち1回を含む）、アバボット3勝、引き分け0。

各編の最後の「オントロジー・書誌パッケージ」から、その編の知識グラフ（JSON・JSON-LD・Turtle・CSV）と参考文献（CSL-JSON・BibTeX・RIS）をZIPでダウンロードできます。

## 資料
- 講義資料「4次産業時代の金融 — ブロックチェーンの原理・ブロックチェーンサービスの事例・ブロックチェーンとビットコイン」p.14–30（著者・年の表記なし、PDF作成日2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3・4・5・6・7・11節（大学の講義資料室の写しで本文を確認）
- キャラクター画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 埋めること
- ライセンス、公開アドレス（各編の `page-meta` とパッケージの要確認リストに空欄で表示）
- 代表の背景画像8枚（`docs/` 仕様書の外部依頼セット）— なくてもページは完成状態
- 第1章のリポジトリのアドレスを決めれば、各編の「前の章」表示にリンクを張れます

著者：安相善 · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 2-bob «Blokcheyn texnologiyasi»

Tadqiqot xonasi sharh paneli seriyasining blokcheyn boʻlimidagi ikkinchi bob. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradigan 7 ta interaktiv sharh sahifasi va mundarijadan iborat. 1-bob «Daftar rivoji» «Hamma daftarni birgalikda tutadi» bilan tugagan boʻlsa, 2-bob shu daftarning qismlarini (blok, xesh, xesh zanjiri, tarix, mayning, qiyinlik va tasdiqlash) birma-bir ochadi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash: yuqori menyudagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻriladi
- `index.html` ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborda Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- Sahifadagi barcha xeshlar brauzerda haqiqiy SHA-256 bilan hisoblanadi (tashqi kutubxonasiz).

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijalari |
|---|---|---|
| `index.html` | 2-bob mundarijasi, narvonning bir varaqli xulosasi, bellashuv natijasi | — |
| `2-01_block-bundle.html` | Blok: bitimlarni bogʻlash birligi va sarlavha | R AbaBot gʻolib |
| `2-02_hash-fingerprint.html` | Xesh: maʼlumotning barmoq izi (lavina effekti, bir yoʻnalishli, lugʻat hujumi) | F Pashsha gʻolib |
| `2-03_hash-chain.html` | Xesh zanjiri: oʻzgartirsangiz orqasi buziladi | X AbaBot diskvalifikatsiya |
| `2-04_history-not-database.html` | Maʼlumotlar bazasi emas, tarix | R AbaBot gʻolib |
| `2-05_provenance-cases.html` | Tarix boshqaruvi holatlari: skumbriya, mol goʻshti, uy-joy | F Pashsha gʻolib |
| `2-06_mining-race.html` | Mayning: SHA-256 ni oʻzingiz mayning qilish, hisoblash poygasi va mukofot | R AbaBot gʻolib |
| `2-07_difficulty-and-confirmation.html` | Qiyinlik sozlash va tasdiqlash chuqurligi (whitepaper 11-boʻlim hujum ehtimoli) | F Pashsha gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar (yordamchilar, SHA-256, personajlar, atamalar, testlar, bellashuv, bilimlar indeksi, toʻplam) | |
| `assets/sprites.js` | Personaj ifoda rasmlari (rasmiy ombor paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Har bir qism uchun tasvir texnik topshirigʻi (tashqi buyurtma promptlari bilan) | |
| `docs/IMG_2-00_index.md` | Bob uchun umumiy tasvir topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.2 (1-bob + 2-bob, 3-bob davom ettiradi) | |
| `_build/` | Sahifalarni yaratgan generatsiya skriptlari (maʼlumot uchun, oʻchirilsa ham sahifalar ishlaydi) | |

Bellashuv natijasi: pashsha tadqiqotchisi 4 gʻalaba (diskvalifikatsiya gʻalabasi 1 ta bilan), AbaBot 3 gʻalaba, durang 0.

Har bir qism oxiridagi «Ontologiya va bibliografiya toʻplami»dan oʻsha qismning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — blokcheyn tamoyillari · blokcheyn xizmati holatlari · blokcheyn va bitcoin» darsnomasi, p.14–30 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3, 4, 5, 6, 7, 11-boʻlimlar (universitet kutubxonasi nusxasi boʻyicha matn tekshirildi)
- Personaj rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirilishi kerak
- Litsenziya, ochiq manzil (har bir qismning `page-meta` va toʻplamdagi «tekshirish kerak» roʻyxatida boʻsh joy sifatida belgilangan)
- Asosiy fon rasmlari 8 ta (`docs/` topshirigʻi toʻplami) — boʻlmasa ham sahifalar tayyor
- 1-bob ombori manzili belgilangach, har bir qismdagi «oldingi bob» belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 2 «Технология блокчейна»

Вторая глава раздела о блокчейне в серии «Исследовательская панель разбора». Состоит из семи интерактивных разборов и оглавления, которые ведут Доктор, Хару (ассистент), Исследователь-дрозофила и АбаБот. Глава 1 «Эволюция книги» закончилась на «все держат книгу на руках», а глава 2 вскрывает детали этой книги: блок, хэш, цепочку хэшей, историю, майнинг, сложность и подтверждение.

## Язык

Серия доступна на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 «Язык» или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этот язык. Если вы зашли по адресу перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос — только шрифт (Google Fonts). Браузерное хранилище не используется.
- Все хэши на страницах считаются в браузере настоящим SHA-256 (без внешних библиотек).

## Состав
| Файлы | Содержание | Результаты поединков |
|---|---|---|
| `index.html` | Оглавление главы 2, краткая лестница, итоги поединков | — |
| `2-01_block-bundle.html` | Блок: единица группировки сделок и заголовок | R Победил АбаБот |
| `2-02_hash-fingerprint.html` | Хэш: отпечаток данных (лавинный эффект, односторонность, атака подбором) | F Победила дрозофила |
| `2-03_hash-chain.html` | Цепочка хэшей: исправишь — всё после разойдётся | X АбаБот дисквалифицирован |
| `2-04_history-not-database.html` | История, а не база данных | R Победил АбаБот |
| `2-05_provenance-cases.html` | Кейсы истории: скумбрия, говядина, недвижимость | F Победила дрозофила |
| `2-06_mining-race.html` | Майнинг: настоящий SHA-256 своими руками, гонка мощности и награда | R Победил АбаБот |
| `2-07_difficulty-and-confirmation.html` | Регулировка сложности и глубина подтверждения (расчёт атаки из раздела 11 white paper) | F Победила дрозофила |
| `assets/lab.css` · `assets/lab.js` | Общие дизайн и скрипты (помощники, SHA-256, персонажи, термины, викторина, поединки, индекс знаний, пакет) | |
| `assets/sprites.js` | Изображения выражений персонажей (только те, что нужны этой главе, из общего набора, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Спецификации изображений для каждого разбора (включая внешние промпты) | |
| `docs/IMG_2-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.2 (главы 1 и 2, продолжается в главе 3) | |
| `_build/` | Скрипт генерации страниц (для справки, удаление не ломает страницы) | |

Итоги поединков: дрозофила 4 победы (включая 1 по дисквалификации), АбаБот 3, ничьих 0.

В блоке «Пакет онтологии и библиографии» в конце каждого разбора можно скачать граф знаний этого разбора (JSON · JSON-LD · Turtle · CSV) и список литературы (CSL-JSON · BibTeX · RIS) в виде ZIP.

## Источники
- Учебные материалы «Финтех в 4-ю промышленную эпоху — принципы блокчейна, кейсы сервисов блокчейна, блокчейн и биткоин», стр. 14–30 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 3, 4, 5, 6, 7, 11 (текст сверен по копии из университетского электронного архива)
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно дописать
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждого разбора и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (внешний заказ по спецификации `docs/`) — без них страницы уже готовы
- Когда определим адрес репозитория главы 1, в блоке «предыдущая глава» каждого разбора можно поставить ссылку

Автор: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần Blockchain Chương 2 «Công nghệ blockchain»

Đây là chương thứ hai của phần Blockchain trong loạt Bảng điều khiển giải thích phòng thí nghiệm. Gồm 7 trang giải thích tương tác và mục lục do Tiến sĩ, Trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Chương 1 «Sự tiến hóa của sổ cái» kết thúc ở «mọi người cầm một bản sổ cái»; Chương 2 mở từng bộ phận của sổ cái (khối, băm, chuỗi băm, lịch sử, đào, độ khó và xác nhận).

## Ngôn ngữ

Loạt này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong ô 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Vào bằng địa chỉ bản dịch thì mở luôn.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công bố bằng GitHub Pages, bật Pages trong cài đặt kho và chọn gốc (`/`).
- Yêu cầu bên ngoài chỉ có phông chữ (Google Fonts); không dùng bộ nhớ lưu trữ của trình duyệt.
- Mọi băm trên trang đều được tính bằng SHA-256 thật trong trình duyệt (không dùng thư viện ngoài).

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 2, tóm tắt thang trên một trang, kết quả đối đầu | — |
| `2-01_block-bundle.html` | Khối: đơn vị gom giao dịch và phần đầu | R AbaBot thắng |
| `2-02_hash-fingerprint.html` | Băm: dấu vân tay dữ liệu (hiệu ứng tuyết lở, một chiều, tấn công đối chiếu) | F Ruồi giấm thắng |
| `2-03_hash-chain.html` | Chuỗi băm: sửa một khối là phần sau đều lệch | X AbaBot bị loại |
| `2-04_history-not-database.html` | Lịch sử chứ không phải cơ sở dữ liệu | R AbaBot thắng |
| `2-05_provenance-cases.html` | Ví dụ quản lý lịch sử: cá thu, thịt bò, bất động sản | F Ruồi giấm thắng |
| `2-06_mining-race.html` | Đào: đào SHA-256 trực tiếp, cuộc đua năng lực và phần thưởng | R AbaBot thắng |
| `2-07_difficulty-and-confirmation.html` | Điều chỉnh độ khó và độ sâu xác nhận (xác suất tấn công mục 11 sách trắng) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung (công cụ, SHA-256, nhân vật, thuật ngữ, câu đố, đối đầu, chỉ mục tri thức, gói) | |
| `assets/sprites.js` | Ảnh biểu cảm nhân vật (chỉ phần dùng trong chương này từ bộ tệp chính thức, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_2-00_index.md` | Đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần Blockchain v0.2 (Chương 1 + 2; Chương 3 tiếp nối) | |
| `_build/` | Script tạo trang (tham khảo, xóa đi trang vẫn chạy) | |

Kết quả đối đầu: Ruồi giấm 4 thắng (kể cả 1 thắng do bị loại), AbaBot 3 thắng, hòa 0.

Ở cuối mỗi phần, mục «Gói bản thể học · thư mục» cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý của blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin», tr.14–30 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Mục 3·4·5·6·7·11 (đối chiếu nội dung từ bản sao của thư viện học liệu)
- Ảnh nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần điền thêm
- Giấy phép, địa chỉ công bố (được đánh dấu trống trong `page-meta` của từng phần và danh sách «cần kiểm tra» của gói)
- 8 ảnh nền đại diện (gói thuê ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi có địa chỉ kho Chương 1, có thể gắn liên kết vào mục «chương trước» của mỗi phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phần Blockchain Chương 2 «Công nghệ blockchain»

Đây là chương thứ hai của phần Blockchain trong loạt Bảng điều khiển giải thích phòng thí nghiệm. Gồm 7 trang giải thích tương tác và mục lục do Tiến sĩ, Trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Chương 1 «Sự tiến hóa của sổ cái» kết thúc ở «mọi người cầm một bản sổ cái»; Chương 2 mở từng bộ phận của sổ cái (khối, băm, chuỗi băm, lịch sử, đào, độ khó và xác nhận).

## Ngôn ngữ

Loạt này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong ô 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Vào bằng địa chỉ bản dịch thì mở luôn.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công bố bằng GitHub Pages, bật Pages trong cài đặt kho và chọn gốc (`/`).
- Yêu cầu bên ngoài chỉ có phông chữ (Google Fonts); không dùng bộ nhớ lưu trữ của trình duyệt.
- Mọi băm trên trang đều được tính bằng SHA-256 thật trong trình duyệt (không dùng thư viện ngoài).

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 2, tóm tắt thang trên một trang, kết quả đối đầu | — |
| `2-01_block-bundle.html` | Khối: đơn vị gom giao dịch và phần đầu | R AbaBot thắng |
| `2-02_hash-fingerprint.html` | Băm: dấu vân tay dữ liệu (hiệu ứng tuyết lở, một chiều, tấn công đối chiếu) | F Ruồi giấm thắng |
| `2-03_hash-chain.html` | Chuỗi băm: sửa một khối là phần sau đều lệch | X AbaBot bị loại |
| `2-04_history-not-database.html` | Lịch sử chứ không phải cơ sở dữ liệu | R AbaBot thắng |
| `2-05_provenance-cases.html` | Ví dụ quản lý lịch sử: cá thu, thịt bò, bất động sản | F Ruồi giấm thắng |
| `2-06_mining-race.html` | Đào: đào SHA-256 trực tiếp, cuộc đua năng lực và phần thưởng | R AbaBot thắng |
| `2-07_difficulty-and-confirmation.html` | Điều chỉnh độ khó và độ sâu xác nhận (xác suất tấn công mục 11 sách trắng) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung (công cụ, SHA-256, nhân vật, thuật ngữ, câu đố, đối đầu, chỉ mục tri thức, gói) | |
| `assets/sprites.js` | Ảnh biểu cảm nhân vật (chỉ phần dùng trong chương này từ bộ tệp chính thức, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_2-00_index.md` | Đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần Blockchain v0.2 (Chương 1 + 2; Chương 3 tiếp nối) | |
| `_build/` | Script tạo trang (tham khảo, xóa đi trang vẫn chạy) | |

Kết quả đối đầu: Ruồi giấm 4 thắng (kể cả 1 thắng do bị loại), AbaBot 3 thắng, hòa 0.

Ở cuối mỗi phần, mục «Gói bản thể học · thư mục» cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý của blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin», tr.14–30 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Mục 3·4·5·6·7·11 (đối chiếu nội dung từ bản sao của thư viện học liệu)
- Ảnh nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần điền thêm
- Giấy phép, địa chỉ công bố (được đánh dấu trống trong `page-meta` của từng phần và danh sách «cần kiểm tra» của gói)
- 8 ảnh nền đại diện (gói thuê ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi có địa chỉ kho Chương 1, có thể gắn liên kết vào mục «chương trước» của mỗi phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain series Chapter 2 "Blockchain technology"

This is the second chapter of the Blockchain series in the lab commentary dashboard collection. It has seven interactive explainer pages and an index, led by the Doctor, Haru (assistant), the Fruit Fly Researcher, and AbaBot. Chapter 1 "Evolution of the ledger" ended with "everyone holds the ledger"; Chapter 2 opens its parts one by one (blocks, hashes, hash chains, history, mining, difficulty and confirmation).

## Language

This series is available in the original Korean and six translated versions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on your first visit to a Korean page, if your browser language is a supported language, it moves to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (or the matching code) to the end of the address to open directly in that language.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## How to use
- Open `index.html` in a browser to see the contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is Google Fonts; the browser's storage is not used.
- All hashes on the pages are computed in the browser with real SHA-256 (no external library).

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 2 contents, one-page ladder summary, showdown summary | — |
| `2-01_block-bundle.html` | Blocks: the unit that bundles transactions and its header | R AbaBot wins |
| `2-02_hash-fingerprint.html` | Hashes: fingerprints of data (avalanche effect, one-way, brute-force attacks) | F Fruit fly wins |
| `2-03_hash-chain.html` | Hash chains: change one and everything after breaks | X AbaBot disqualified |
| `2-04_history-not-database.html` | History, not database | R AbaBot wins |
| `2-05_provenance-cases.html` | History management cases: mackerel, beef, real estate | F Fruit fly wins |
| `2-06_mining-race.html` | Mining: direct SHA-256 mining, hashrate race and rewards | R AbaBot wins |
| `2-07_difficulty-and-confirmation.html` | Difficulty adjustment and confirmation depth (whitepaper section 11 attack probability) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts (helpers, SHA-256, characters, terms, quizzes, showdowns, knowledge index, package) | |
| `assets/sprites.js` | Character expression art (only what this chapter uses from the official repository pack, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Per-part image specifications (including external commission prompts) | |
| `docs/IMG_2-00_index.md` | Chapter shared image specifications | |
| `docs/KG_00_registry.json` | Blockchain series knowledge graph ID register v0.2 (Chapters 1 + 2, continued by Chapter 3) | |
| `_build/` | Generation scripts that built the pages (for reference; pages work even if deleted) | |

Showdown summary: fruit fly 4 wins (including 1 disqualification win), AbaBot 3 wins, 0 draws.

From the "Ontology & bibliography package" at the end of each part, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture material "Finance in the Fourth Industrial Age — Principles of blockchain · Blockchain service cases · Blockchain and Bitcoin" pp. 14–30 (no author or year listed, PDF generated 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 3, 4, 5, 6, 7, and 11 (text checked against a university course library copy)
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License, public address (shown as blanks in each page's `page-meta` and in the needs-checking list of the bundle)
- 8 representative background images (external commission set in the `docs/` specifications) — pages are complete without them
- Once the Chapter 1 repository address is set, each part's "previous chapter" link can point to it

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第2章「区块链技术」

这是研究室解读仪表板系列区块链篇的第二章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持，包含7篇交互式解读页面与目录。第1章「账本的演进」止于「大家各持一份账本」，第2章则拆开账本的零件（区块、哈希、哈希链、历史记录、挖矿、难度与确认）。

## 语言

本系列提供韩语原版与6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，将切换到对应语言版。直接以译本地址打开则保持不变。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html` 的形式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 查看方法
- 用浏览器打开 `index.html` 即可看到目录。无需安装或服务器。
- 若要通过 GitHub Pages 公开，在仓库设置中开启 Pages 并选择根目录（`/`）即可。
- 外部请求仅有字体（Google Fonts）一项，不使用浏览器存储。
- 页面中的哈希全部在浏览器中用真正的 SHA-256 计算（不使用外部库）。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第2章目录、阶梯一图总结、对决总结 | — |
| `2-01_block-bundle.html` | 区块：打包交易的单位与表头 | R 算盘宝胜 |
| `2-02_hash-fingerprint.html` | 哈希：数据的指纹（雪崩效应、单向性、暴力尝试） | F 果蝇胜 |
| `2-03_hash-chain.html` | 哈希链：改一处，后面全部错位 | X 算盘宝失格 |
| `2-04_history-not-database.html` | 不是数据库而是历史记录 | R 算盘宝胜 |
| `2-05_provenance-cases.html` | 历史记录管理案例：青花鱼、牛肉、房产 | F 果蝇胜 |
| `2-06_mining-race.html` | 挖矿：直接用SHA-256挖矿，算力竞赛与奖励 | R 算盘宝胜 |
| `2-07_difficulty-and-confirmation.html` | 难度调整与确认深度（白皮书第11节攻击概率） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 共用设计与脚本（工具、SHA-256、角色、术语、测验、对决、知识索引、文献包） | |
| `assets/sprites.js` | 角色表情图（仅取本章所用，来自官方仓库图包，96px + 192px） | |
| `docs/IMG_2-0n_*.md` | 每篇的图像制作规格（含外部委托提示词） | |
| `docs/IMG_2-00_index.md` | 本章共用图像规格 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.2（第1章 + 第2章，第3章续写） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决总结：果蝇4胜（含1次失格胜），算盘宝3胜，平局0次。

每篇末尾的「本体·文献包」可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 课程讲义《4次产业时代的金融——区块链的原理 · 区块链服务案例 · 区块链与比特币》p.14–30（未标注作者与年份，PDF生成日期2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第3、4、5、6、7、11节（以大学课程资料库副本核对正文）
- 角色图像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充事项
- 许可证、公开地址（在各篇 `page-meta` 与文献包的待核实清单中以空白标示）
- 8张代表性背景图（`docs/` 规格中的外部委托组）——即使没有，页面也已完整
- 确定第1章仓库地址后，即可在各篇的「上一章」标记处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# ブロックチェーン編 第2章「ブロックチェーン技術」

研究室解説ダッシュボードシリーズのブロックチェーン編の第2章です。博士・ハル（助手）・ショウジョウバエ研究員・アバボットが進める対話型の解説ページ7編と目次で構成されています。第1章「台帳の進化」が「みんなが台帳を分けて持つ」で終わったとすれば、第2章はその台帳の部品（ブロック、ハッシュ、ハッシュチェーン、履歴、採掘、難易度と確定）を一つずつ開きます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに最初に入ると、ブラウザの言語が対応言語のときその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## 見方
- `index.html` をブラウザで開くと目次が出ます。インストールやサーバーは要りません。
- GitHub Pagesで公開するには、リポジトリの設定でPagesをオンにし、ルート（`/`）を選びます。
- 外部へのリクエストはフォント（Google Fonts）だけで、ブラウザのストレージは使いません。
- ページのハッシュはすべてブラウザで実際のSHA-256として計算します（外部ライブラリなし）。

## 構成
| ファイル | 内容 | 対決の結果 |
|---|---|---|
| `index.html` | 第2章の目次、ラダーの一枚要約、対決の集計 | — |
| `2-01_block-bundle.html` | ブロック：取引をまとめる単位とヘッダー | R アバボット勝ち |
| `2-02_hash-fingerprint.html` | ハッシュ：データの指紋（雪崩効果、一方向性、総当たり攻撃） | F ショウジョウバエの勝ち |
| `2-03_hash-chain.html` | ハッシュチェーン：直すと後ろがすべてずれる | X アバボット失格 |
| `2-04_history-not-database.html` | データベースではなく履歴 | R アバボット勝ち |
| `2-05_provenance-cases.html` | 履歴管理の事例：サバ・牛肉・不動産 | F ショウジョウバエの勝ち |
| `2-06_mining-race.html` | 採掘：実際にSHA-256で採掘、計算力の競争と報酬 | R アバボット勝ち |
| `2-07_difficulty-and-confirmation.html` | 難易度調整と確定の深さ（ホワイトペーパー11節の攻撃確率） | F ショウジョウバエの勝ち |
| `assets/lab.css` · `assets/lab.js` | 共通のデザイン・スクリプト（補助関数、SHA-256、キャラクター、用語、クイズ、対決、知識索引、パッケージ） | |
| `assets/sprites.js` | キャラクターの表情画像（公式リポジトリのパックから、この章で使うものだけ、96px＋192px） | |
| `docs/IMG_2-0n_*.md` | 編ごとの画像制作仕様書（外部依頼用のプロンプトを含む） | |
| `docs/IMG_2-00_index.md` | 章の共通画像仕様書 | |
| `docs/KG_00_registry.json` | ブロックチェーン編の知識グラフIDの登録簿 v0.2（第1章＋第2章、第3章が引き継ぐ） | |
| `_build/` | ページを作った生成スクリプト（参考用、消してもページは動く） | |

対決の集計：ショウジョウバエ4勝（失格勝ち1回を含む）、アバボット3勝、引き分け0。

各編の最後の「オントロジー・書誌パッケージ」から、その編の知識グラフ（JSON・JSON-LD・Turtle・CSV）と参考文献（CSL-JSON・BibTeX・RIS）をZIPでダウンロードできます。

## 資料
- 講義資料「4次産業時代の金融 — ブロックチェーンの原理・ブロックチェーンサービスの事例・ブロックチェーンとビットコイン」p.14–30（著者・年の表記なし、PDF作成日2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3・4・5・6・7・11節（大学の講義資料室の写しで本文を確認）
- キャラクター画像：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 埋めること
- ライセンス、公開アドレス（各編の `page-meta` とパッケージの要確認リストに空欄で表示）
- 代表の背景画像8枚（`docs/` 仕様書の外部依頼セット）— なくてもページは完成状態
- 第1章のリポジトリのアドレスを決めれば、各編の「前の章」表示にリンクを張れます

著者：安相善 · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 2-bob «Blokcheyn texnologiyasi»

Tadqiqot xonasi sharh paneli seriyasining blokcheyn boʻlimidagi ikkinchi bob. Doktor, yordamchi Haru, meva pashshasi tadqiqotchisi va AbaBot olib boradigan 7 ta interaktiv sharh sahifasi va mundarijadan iborat. 1-bob «Daftar rivoji» «Hamma daftarni birgalikda tutadi» bilan tugagan boʻlsa, 2-bob shu daftarning qismlarini (blok, xesh, xesh zanjiri, tarix, mayning, qiyinlik va tasdiqlash) birma-bir ochadi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash: yuqori menyudagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻriladi
- `index.html` ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborda Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- Sahifadagi barcha xeshlar brauzerda haqiqiy SHA-256 bilan hisoblanadi (tashqi kutubxonasiz).

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijalari |
|---|---|---|
| `index.html` | 2-bob mundarijasi, narvonning bir varaqli xulosasi, bellashuv natijasi | — |
| `2-01_block-bundle.html` | Blok: bitimlarni bogʻlash birligi va sarlavha | R AbaBot gʻolib |
| `2-02_hash-fingerprint.html` | Xesh: maʼlumotning barmoq izi (lavina effekti, bir yoʻnalishli, lugʻat hujumi) | F Pashsha gʻolib |
| `2-03_hash-chain.html` | Xesh zanjiri: oʻzgartirsangiz orqasi buziladi | X AbaBot diskvalifikatsiya |
| `2-04_history-not-database.html` | Maʼlumotlar bazasi emas, tarix | R AbaBot gʻolib |
| `2-05_provenance-cases.html` | Tarix boshqaruvi holatlari: skumbriya, mol goʻshti, uy-joy | F Pashsha gʻolib |
| `2-06_mining-race.html` | Mayning: SHA-256 ni oʻzingiz mayning qilish, hisoblash poygasi va mukofot | R AbaBot gʻolib |
| `2-07_difficulty-and-confirmation.html` | Qiyinlik sozlash va tasdiqlash chuqurligi (whitepaper 11-boʻlim hujum ehtimoli) | F Pashsha gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar (yordamchilar, SHA-256, personajlar, atamalar, testlar, bellashuv, bilimlar indeksi, toʻplam) | |
| `assets/sprites.js` | Personaj ifoda rasmlari (rasmiy ombor paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Har bir qism uchun tasvir texnik topshirigʻi (tashqi buyurtma promptlari bilan) | |
| `docs/IMG_2-00_index.md` | Bob uchun umumiy tasvir topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.2 (1-bob + 2-bob, 3-bob davom ettiradi) | |
| `_build/` | Sahifalarni yaratgan generatsiya skriptlari (maʼlumot uchun, oʻchirilsa ham sahifalar ishlaydi) | |

Bellashuv natijasi: pashsha tadqiqotchisi 4 gʻalaba (diskvalifikatsiya gʻalabasi 1 ta bilan), AbaBot 3 gʻalaba, durang 0.

Har bir qism oxiridagi «Ontologiya va bibliografiya toʻplami»dan oʻsha qismning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — blokcheyn tamoyillari · blokcheyn xizmati holatlari · blokcheyn va bitcoin» darsnomasi, p.14–30 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 3, 4, 5, 6, 7, 11-boʻlimlar (universitet kutubxonasi nusxasi boʻyicha matn tekshirildi)
- Personaj rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirilishi kerak
- Litsenziya, ochiq manzil (har bir qismning `page-meta` va toʻplamdagi «tekshirish kerak» roʻyxatida boʻsh joy sifatida belgilangan)
- Asosiy fon rasmlari 8 ta (`docs/` topshirigʻi toʻplami) — boʻlmasa ham sahifalar tayyor
- 1-bob ombori manzili belgilangach, har bir qismdagi «oldingi bob» belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 2 «Технология блокчейна»

Вторая глава раздела о блокчейне в серии «Исследовательская панель разбора». Состоит из семи интерактивных разборов и оглавления, которые ведут Доктор, Хару (ассистент), Исследователь-дрозофила и АбаБот. Глава 1 «Эволюция книги» закончилась на «все держат книгу на руках», а глава 2 вскрывает детали этой книги: блок, хэш, цепочку хэшей, историю, майнинг, сложность и подтверждение.

## Язык

Серия доступна на корейском языке и в шести переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 «Язык» или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, откроется перевод на этот язык. Если вы зашли по адресу перевода, он откроется как есть.
- Добавьте к адресу `?lang=en` (или другой код), чтобы открыть нужный язык сразу.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос — только шрифт (Google Fonts). Браузерное хранилище не используется.
- Все хэши на страницах считаются в браузере настоящим SHA-256 (без внешних библиотек).

## Состав
| Файлы | Содержание | Результаты поединков |
|---|---|---|
| `index.html` | Оглавление главы 2, краткая лестница, итоги поединков | — |
| `2-01_block-bundle.html` | Блок: единица группировки сделок и заголовок | R Победил АбаБот |
| `2-02_hash-fingerprint.html` | Хэш: отпечаток данных (лавинный эффект, односторонность, атака подбором) | F Победила дрозофила |
| `2-03_hash-chain.html` | Цепочка хэшей: исправишь — всё после разойдётся | X АбаБот дисквалифицирован |
| `2-04_history-not-database.html` | История, а не база данных | R Победил АбаБот |
| `2-05_provenance-cases.html` | Кейсы истории: скумбрия, говядина, недвижимость | F Победила дрозофила |
| `2-06_mining-race.html` | Майнинг: настоящий SHA-256 своими руками, гонка мощности и награда | R Победил АбаБот |
| `2-07_difficulty-and-confirmation.html` | Регулировка сложности и глубина подтверждения (расчёт атаки из раздела 11 white paper) | F Победила дрозофила |
| `assets/lab.css` · `assets/lab.js` | Общие дизайн и скрипты (помощники, SHA-256, персонажи, термины, викторина, поединки, индекс знаний, пакет) | |
| `assets/sprites.js` | Изображения выражений персонажей (только те, что нужны этой главе, из общего набора, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Спецификации изображений для каждого разбора (включая внешние промпты) | |
| `docs/IMG_2-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.2 (главы 1 и 2, продолжается в главе 3) | |
| `_build/` | Скрипт генерации страниц (для справки, удаление не ломает страницы) | |

Итоги поединков: дрозофила 4 победы (включая 1 по дисквалификации), АбаБот 3, ничьих 0.

В блоке «Пакет онтологии и библиографии» в конце каждого разбора можно скачать граф знаний этого разбора (JSON · JSON-LD · Turtle · CSV) и список литературы (CSL-JSON · BibTeX · RIS) в виде ZIP.

## Источники
- Учебные материалы «Финтех в 4-ю промышленную эпоху — принципы блокчейна, кейсы сервисов блокчейна, блокчейн и биткоин», стр. 14–30 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 3, 4, 5, 6, 7, 11 (текст сверен по копии из университетского электронного архива)
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно дописать
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждого разбора и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (внешний заказ по спецификации `docs/`) — без них страницы уже готовы
- Когда определим адрес репозитория главы 1, в блоке «предыдущая глава» каждого разбора можно поставить ссылку

Автор: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần Blockchain Chương 2 «Công nghệ blockchain»

Đây là chương thứ hai của phần Blockchain trong loạt Bảng điều khiển giải thích phòng thí nghiệm. Gồm 7 trang giải thích tương tác và mục lục do Tiến sĩ, Trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Chương 1 «Sự tiến hóa của sổ cái» kết thúc ở «mọi người cầm một bản sổ cái»; Chương 2 mở từng bộ phận của sổ cái (khối, băm, chuỗi băm, lịch sử, đào, độ khó và xác nhận).

## Ngôn ngữ

Loạt này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong ô 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Vào bằng địa chỉ bản dịch thì mở luôn.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch02/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công bố bằng GitHub Pages, bật Pages trong cài đặt kho và chọn gốc (`/`).
- Yêu cầu bên ngoài chỉ có phông chữ (Google Fonts); không dùng bộ nhớ lưu trữ của trình duyệt.
- Mọi băm trên trang đều được tính bằng SHA-256 thật trong trình duyệt (không dùng thư viện ngoài).

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 2, tóm tắt thang trên một trang, kết quả đối đầu | — |
| `2-01_block-bundle.html` | Khối: đơn vị gom giao dịch và phần đầu | R AbaBot thắng |
| `2-02_hash-fingerprint.html` | Băm: dấu vân tay dữ liệu (hiệu ứng tuyết lở, một chiều, tấn công đối chiếu) | F Ruồi giấm thắng |
| `2-03_hash-chain.html` | Chuỗi băm: sửa một khối là phần sau đều lệch | X AbaBot bị loại |
| `2-04_history-not-database.html` | Lịch sử chứ không phải cơ sở dữ liệu | R AbaBot thắng |
| `2-05_provenance-cases.html` | Ví dụ quản lý lịch sử: cá thu, thịt bò, bất động sản | F Ruồi giấm thắng |
| `2-06_mining-race.html` | Đào: đào SHA-256 trực tiếp, cuộc đua năng lực và phần thưởng | R AbaBot thắng |
| `2-07_difficulty-and-confirmation.html` | Điều chỉnh độ khó và độ sâu xác nhận (xác suất tấn công mục 11 sách trắng) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung (công cụ, SHA-256, nhân vật, thuật ngữ, câu đố, đối đầu, chỉ mục tri thức, gói) | |
| `assets/sprites.js` | Ảnh biểu cảm nhân vật (chỉ phần dùng trong chương này từ bộ tệp chính thức, 96px + 192px) | |
| `docs/IMG_2-0n_*.md` | Đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_2-00_index.md` | Đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần Blockchain v0.2 (Chương 1 + 2; Chương 3 tiếp nối) | |
| `_build/` | Script tạo trang (tham khảo, xóa đi trang vẫn chạy) | |

Kết quả đối đầu: Ruồi giấm 4 thắng (kể cả 1 thắng do bị loại), AbaBot 3 thắng, hòa 0.

Ở cuối mỗi phần, mục «Gói bản thể học · thư mục» cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý của blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin», tr.14–30 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Mục 3·4·5·6·7·11 (đối chiếu nội dung từ bản sao của thư viện học liệu)
- Ảnh nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần điền thêm
- Giấy phép, địa chỉ công bố (được đánh dấu trống trong `page-meta` của từng phần và danh sách «cần kiểm tra» của gói)
- 8 ảnh nền đại diện (gói thuê ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi có địa chỉ kho Chương 1, có thể gắn liên kết vào mục «chương trước» của mỗi phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29
