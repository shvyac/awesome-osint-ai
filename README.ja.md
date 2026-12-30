# awesome-osint-ai [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md)

OSINT(オープンソースインテリジェンス)に使える **AI / LLM / MCP ツール** のキュレーションリストです。AIエージェント、MCPサーバー、状況把握ダッシュボード、GEOINT、ローカルLLM、日本の公的情報源を掲載しています。

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。プルリクエスト歓迎。

> **倫理と法令遵守**: 掲載ツールは、合法かつ正当な目的(セキュリティ研究、報道、デューデリジェンス、トラスト&セーフティ)にのみ使用してください。プライバシー、各サービスの利用規約、国内法(個人情報保護法など)を尊重し、ストーキング・嫌がらせ・個人情報の晒しには使わないでください。

## 目次

- [関連するawesomeリスト](#関連するawesomeリスト)
- [AIエージェント・フレームワーク](#aiエージェントフレームワーク)
- [MCPサーバー](#mcpサーバー)
- [状況把握・GEOINT](#状況把握geoint)
- [ローカルLLM(非公開データの分析用)](#ローカルllm非公開データの分析用)
- [日本の公的情報源](#日本の公的情報源)
- [定番OSINTツール(土台)](#定番osintツール土台)
- [コントリビュート](#コントリビュート)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

## 関連するawesomeリスト

- [jivoi/awesome-osint](https://github.com/jivoi/awesome-osint) ![](https://shvyac.github.io/b/jivoi/awesome-osint.svg) - 長年続く総合OSINTリスト。
- [cipher387/osint_stuff_tool_collection](https://github.com/cipher387/osint_stuff_tool_collection) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/cipher387/osint_stuff_tool_collection.svg) - OSINT向けオンラインツール数百点のコレクション。
- [Astrosp/Awesome-OSINT-List](https://github.com/Astrosp/Awesome-OSINT-List) ![](https://shvyac.github.io/b/Astrosp/Awesome-OSINT-List.svg) - 幅広いOSINTツール集。AIツールも含む。
- [ubikron/Awesome-AI-OSINT](https://github.com/ubikron/Awesome-AI-OSINT) ![](https://shvyac.github.io/b/ubikron/Awesome-AI-OSINT.svg) - AI×OSINTの記事・動画・ツール集。
- [soxoj/awesome-osint-mcp-servers](https://github.com/soxoj/awesome-osint-mcp-servers) ![](https://shvyac.github.io/b/soxoj/awesome-osint-mcp-servers.svg) - OSINT向けMCPサーバーのリスト。
- [shvyac/awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/shvyac/awesome-local-llm.svg) - ローカルLLMツール集(姉妹リスト)。
- [llm-jp/awesome-japanese-llm](https://github.com/llm-jp/awesome-japanese-llm) ![](https://shvyac.github.io/b/llm-jp/awesome-japanese-llm.svg) - 日本語LLMまとめ。
- [taishi-i/awesome-japanese-nlp-resources](https://github.com/taishi-i/awesome-japanese-nlp-resources) ![](https://shvyac.github.io/b/taishi-i/awesome-japanese-nlp-resources.svg) - 日本語NLPのライブラリ・LLM・辞書・コーパス・データセット集。
- [frangelbarrera/OSINT-BIBLE](https://github.com/frangelbarrera/OSINT-BIBLE) ![](https://shvyac.github.io/b/frangelbarrera/OSINT-BIBLE.svg) - ツール、AI活用、調査ワークフロー、検証、GEOINT、OPSEC、倫理をまとめたOSINTフィールドガイド。

## AIエージェント・フレームワーク

- [OpenOSINT/OpenOSINT](https://github.com/OpenOSINT/OpenOSINT) ![](https://shvyac.github.io/b/OpenOSINT/OpenOSINT.svg) - オープンソースのOSINTエージェント。21の公開情報ツールを自然言語チャット・MCPサーバー・Claude Codeプラグインで利用可能。デフォルトはパッシブ調査で、APIキーなしで開始可能。クラウド/ローカルモデル対応。許可された調査のみ。
- [7onez/cti-expert](https://github.com/7onez/cti-expert) ![](https://shvyac.github.io/b/7onez/cti-expert.svg) - Claude Code / Codex 用のサイバー脅威インテリジェンス・OSINT分析スキル。120以上のコマンド、79の型付きMCPツール、決定論的なケースパイプライン、ICD-203形式のレポート。コア機能はAPIキー不要。
- [ThreatRecall/zettelforge](https://github.com/ThreatRecall/zettelforge) ![](https://shvyac.github.io/b/ThreatRecall/zettelforge.svg) - CTI向けエージェント記憶。STIXナレッジグラフ、脅威アクターの別名解決、オフラインRAG、MCPサーバー。

## MCPサーバー

- [marc-shade/world-intel-mcp](https://github.com/marc-shade/world-intel-mcp) ![](https://shvyac.github.io/b/marc-shade/world-intel-mcp.svg) - 無料の公開APIを使う160ツールのMCPサーバー(有料APIキー不要)。出典付きの状況ブリーフ、日付付きの観測履歴、ジオフェンスに対応。
- [damionrashford/RivalSearchMCP](https://github.com/damionrashford/RivalSearchMCP) ![](https://shvyac.github.io/b/damionrashford/RivalSearchMCP.svg) - 決定論的なリサーチ用MCPサーバー(FastMCP 3)。5エンジンのWeb検索、9プラットフォームのSNS検索、6つの学術DB、ニュース集約、エンティティ調査。APIキー不要。
- [w0h1v/mcp-shodan](https://github.com/w0h1v/mcp-shodan) ![](https://shvyac.github.io/b/w0h1v/mcp-shodan.svg) - Shodan用MCPサーバー。インターネット接続機器の検索、IP調査、DNS検索、CVE/CPE脆弱性情報(Shodan APIキーが必要)。
- [w0h1v/mcp-maigret](https://github.com/w0h1v/mcp-maigret) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/w0h1v/mcp-maigret.svg) - AIエージェントからmaigret(多数のサイトを横断するユーザー名検索)をDocker経由で実行するMCPサーバー。Claude Codeなど各種MCPクライアントに対応。

## 状況把握・GEOINT

- [koala73/worldmonitor](https://github.com/koala73/worldmonitor) ![](https://shvyac.github.io/b/koala73/worldmonitor.svg) - リアルタイムのグローバル情報ダッシュボード。AIによるニュース集約、地政学・インフラ監視。
- [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) ![](https://shvyac.github.io/b/bilawalsidhu/gods-eye-view.svg) - 実データを使うブラウザ上の3D地球儀(衛星・航空機など)。
- [AndrewCTF/velocity](https://github.com/AndrewCTF/velocity) ![](https://shvyac.github.io/b/AndrewCTF/velocity.svg) - 独自の履歴を保持して巻き戻し再生できる、セルフホスト型の航空機・船舶トラッカー(ADS-B / AIS)。3D地球儀とMCPサーバー付き。APIキー不要。
- [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Oldcircle/geo-sleuth.svg) - 写真の撮影場所を、OpenStreetMapの地形・標高の稜線・衛星画像・ストリートビューから推定し、根拠も示すエージェントスキル(Claude Code、Codex、Cursor、Gemini CLIなど)。

## ローカルLLM(非公開データの分析用)

自分のマシンでモデルを動かせば、調査資料やメモ、案件ファイルなどの機微な情報を外部サーバーに送らずに済みます。上記のエージェントと組み合わせて使えます。

- [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) ![](https://shvyac.github.io/b/ggml-org/llama.cpp.svg) - C/C++によるLLM推論。多くのローカルツールの基盤。
- [ollama/ollama](https://github.com/ollama/ollama) ![](https://shvyac.github.io/b/ollama/ollama.svg) - オープンウェイトモデルをローカルで手軽に実行。
- [vllm-project/vllm](https://github.com/vllm-project/vllm) ![](https://shvyac.github.io/b/vllm-project/vllm.svg) - 高スループット・省メモリな推論/サービングエンジン(GPUサーバー向け)。
- [open-webui/open-webui](https://github.com/open-webui/open-webui) ![](https://shvyac.github.io/b/open-webui/open-webui.svg) - OllamaやOpenAI互換APIに対応するセルフホスト型AIインターフェース。RAG対応。
- [janhq/jan](https://github.com/janhq/jan) ![](https://shvyac.github.io/b/janhq/jan.svg) - 完全オフラインで動くオープンソースのChatGPT代替。
- [mozilla-ai/llamafile](https://github.com/mozilla-ai/llamafile) ![](https://shvyac.github.io/b/mozilla-ai/llamafile.svg) - LLMを単一ファイルで配布・実行。
- [zylon-ai/private-gpt](https://github.com/zylon-ai/private-gpt) ![](https://shvyac.github.io/b/zylon-ai/private-gpt.svg) - ローカルモデル上のプライベートAI用APIレイヤー。RAG・ツール・MCP対応。

## 日本の公的情報源

合法的な調査やデューデリジェンスに役立つ、日本の公的なオープンデータ・登録情報です。GitHubリポジトリではなくWebサービスですが、APIや一括ダウンロードを備えるものが多く、上記のローカルLLMやエージェントと組み合わせやすいものです。各サイトの利用規約と出典明示のルールを確認してください。

### 地理空間(GEOINT)

- [地理院地図](https://maps.gsi.go.jp/) - 国土地理院のウェブ地図。地形図、空中写真(年代別の比較や戦前の東京の写真を含む)、標高、地形分類、災害情報など1,800以上のレイヤーを重ねて閲覧可能。
- [国土地理院](https://www.gsi.go.jp/) - 地図・空中写真閲覧サービスや、基盤地図情報・標高(DEM)データのダウンロード(利用者登録が必要)への入口。

### 官報・法令

- [官報の公式案内(内閣府)](https://www.cao.go.jp/others/soumu/kanpo/) - 2025年4月1日から官報は電子化され、「官報発行サイト」(https://www.kanpo.go.jp/)への掲載をもって発行されます。同サイトの電子データが正本です。旧「インターネット版官報」は2025年3月31日に公開を終了しましたが、過去の官報は新サイトで引き続き提供されています。個人情報を含む公告があるため、個人の一覧として収集・再公開しないでください。
- [国立国会図書館デジタルコレクション](https://dl.ndl.go.jp/) - 過去の官報など、国立国会図書館のデジタル化資料。

### 企業・法人データ

- [国税庁 法人番号公表サイト](https://www.houjin-bangou.nta.go.jp/) - 日本の法人の法人番号・商号・本店所在地を検索・一括ダウンロード可能。Web-APIも提供。
- [gBizINFO](https://info.gbiz.go.jp/) - 経済産業省の法人情報サービス。法人番号をキーに、補助金・届出認定・特許・調達・財務・職場情報などを横断取得。REST API対応。
- [EDINET](https://disclosure2.edinet-fsa.go.jp/) - 金融庁の開示書類閲覧システム。上場企業・大企業の有価証券報告書など。
- [e-Stat(政府統計の総合窓口)](https://www.e-stat.go.jp/) - 政府統計のポータル。APIで取得可能。

## 定番OSINTツール(土台)

上記のAIエージェントの多くが内部で利用しています。

- [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) ![](https://shvyac.github.io/b/sherlock-project/sherlock.svg) - ユーザー名からSNSアカウントを検索。
- [soxoj/maigret](https://github.com/soxoj/maigret) ![](https://shvyac.github.io/b/soxoj/maigret.svg) - 約6,000のサイトからユーザー名ベースのプロファイルを収集。
- [smicallef/spiderfoot](https://github.com/smicallef/spiderfoot) ![](https://shvyac.github.io/b/smicallef/spiderfoot.svg) - 脅威インテリジェンス・攻撃対象領域把握のためのOSINT自動化。
- [laramies/theHarvester](https://github.com/laramies/theHarvester) ![](https://shvyac.github.io/b/laramies/theHarvester.svg) - メール・サブドメイン・氏名の収集。
- [lissy93/web-check](https://github.com/lissy93/web-check) ![](https://shvyac.github.io/b/lissy93/web-check.svg) - Webサイト解析のオールインワンツール。
- [gildas-lormeau/SingleFile](https://github.com/gildas-lormeau/SingleFile) ![](https://shvyac.github.io/b/gildas-lormeau/SingleFile.svg) - Webページを単一HTMLで保存(証拠保全向け)。

## コントリビュート

プルリクエストで追加してください。1ツール1行、セクション内はアルファベット順、事実に基づく短い説明を添えてください。攻撃目的のみのツールや、個人を標的にするプライバシー侵害型のツールは受け付けません。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
