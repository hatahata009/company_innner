# 問い合わせ対応自動化AIエージェント (Customer Connect App)

社内ドキュメント（PDF, Word, Text）をナレッジベースとして活用し、顧客からの問い合わせに対して自動で回答を作成するRAG（検索拡張生成）アプリケーションです。
AIエージェント機能により、質問の内容に応じて適切な社内データの参照やWeb検索を自律的に行い、精度の高い回答を提供します。

## ✨ 特徴

* **高度なRAG検索**: 社内規定、サービス資料、過去の問い合わせ履歴など、異なる種類のドキュメントを横断的に検索し、回答の根拠として提示します。
* **AIエージェント機能**: LangChainのAgent機能を利用し、AIが「どの情報を参照すべきか」を自律的に判断。必要に応じてWeb検索（SerpAPI）も行います。
* **対話型インターフェース**: Streamlitを採用したチャットUIで、直感的な操作が可能です。
* **フィードバック機能**: 生成された回答に対してユーザーが「はい/いいえ」で評価でき、改善のためのログを蓄積します。
* **コンテキスト認識**: 過去の会話履歴を踏まえた回答生成が可能です。

## 🛠 使用技術

* **Frontend**: [Streamlit](https://streamlit.io/)
* **LLM**: OpenAI (GPT-4o-mini)
* **Framework**: [LangChain](https://python.langchain.com/)
* **Vector Store**: ChromaDB
* **Search API**: SerpAPI (Google Search Results)
* **Language**: Python 3.10+

## 🚀 セットアップ手順

このプロジェクトをローカル環境で実行するための手順です。

### 1. 前提条件
* Python 3.10以上がインストールされていること
* OpenAI APIキー および SerpAPIキー（Web検索用）を取得していること

### 2. リポジトリのクローン
```bash
git clone [https://github.com/あなたのユーザー名/customer_connect_app.git](https://github.com/あなたのユーザー名/customer_connect_app.git)
cd customer_connect_app

```

### 3. 依存関係のインストール

```bash
pip install -r requirements.txt

```

※ Windows環境の場合は `requirements_windows.txt`、Mac環境の場合は `requirements_mac.txt` の使用も検討してください。

### 4. 環境変数の設定

ルートディレクトリに `.env` ファイルを作成し、以下のAPIキーを設定してください。

```env
OPENAI_API_KEY=your_openai_api_key_here
SERPAPI_API_KEY=your_serpapi_api_key_here

```

### 5. データソースの準備

`data` フォルダ内に、検索対象となるドキュメントを配置してください。
アプリケーションは以下のフォルダ構成を想定しています。

* `data/company/`: 会社概要や規定などのPDF/Wordファイル
* `data/service/`: 製品・サービスに関する資料
* `data/customer/`: 過去の問い合わせ履歴などのテキスト/ドキュメント

### 6. アプリケーションの起動

以下のコマンドを実行して、Streamlitサーバーを起動します。

```bash
streamlit run main.py

```

ブラウザが自動的に開き、アプリ（通常は `http://localhost:8501`）にアクセスできます。

## 📂 ディレクトリ構成

```text
customer_connect_app/
├── data/                # RAG用のドキュメント格納フォルダ
├── images/              # UI用画像素材（ユーザー/AIアイコン等）
├── logs/                # アプリケーションログおよびフィードバックログ
├── .db/                 # ChromaDBの永続化データ（自動生成）
├── components.py        # Streamlit UIコンポーネント定義
├── constants.py         # 定数・設定値管理
├── initialize.py        # アプリ起動時の初期化処理
├── main.py              # アプリケーションのエントリーポイント
├── utils.py             # ロジック・RAG/Agent関連のユーティリティ関数
├── requirements.txt     # Python依存ライブラリ一覧
└── README.md            # ドキュメント

```

## 💡 使い方

1. **AIエージェントの選択**: サイドバーで「AIエージェント機能」の利用有無を選択できます。
* **利用する**: AIが質問意図を解析し、適切なツール（社内文書検索 or Web検索）を使い分けます（精度重視）。
* **利用しない**: シンプルなRAG検索を行います（速度重視）。


2. **質問の入力**: 画面下部のチャット入力欄に質問を入力して送信します。
3. **回答の確認**: AIがドキュメントを参照して回答を生成します。
4. **フィードバック**: 回答がお役に立ったかどうか、「はい/いいえ」ボタンでフィードバックを送信してください。

## 👤 著者

Satoshi Hatanaka

```

```
