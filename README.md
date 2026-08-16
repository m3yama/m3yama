# m3yama

2001年から25年以上、業務システムのSE/PGとして要件定義から保守まで一貫して携わってきました。
鉄道・官公庁・医療・自動車・生産管理など幅広い業種でVB6/VB.NET/C#/Java/PHP/ASP.NETによる
開発を経験し、直近(2021年以降)はAzure DevOpsやPower Platform(Power Apps/Automate/Copilot
Studio)を用いた開発・ローコード導入を担当。この流れでAzure/AIの基礎資格を取得し、現在は
AI関連の案件参画を目指してローカルLLM・ワークフロー自動化の実践的な開発に取り組んでいます。

## 制作物

### [検査結果解析AI](https://github.com/m3yama/kensa-kekka-ai)
検査報告書の写真をOCR+LLMで構造化データ化し、推移グラフと所見コメントを自動生成。
外部AIサービスを使わずローカル完結(Dify + Ollama + FastAPI)。
OCRの座標情報から表構造を復元する手法や、思考型LLMが定型抽出に向かないことの
実測比較など、精度検証に基づいた設計が特徴。

### [検査結果解析AI(n8n版)](https://github.com/m3yama/kensa-kekka-report)
上記の監視・通知版。n8nで定時実行し、新しい検査結果があればAIが所見を生成、
PDFレポートをDiscordへ自動通知。同じ土台でもワークフローエンジンが変われば
設計思想も変わることを、対話型/監視通知型という役割分担で示している。

## 使用技術

**言語**: VB6 / VB.NET / C# / Java / PHP / Python / JavaScript(jQuery)

**Web**: Classic ASP / ASP.NET(Web Forms, MVC)

**DB**: SQL Server / Oracle(PL/SQL) / PostgreSQL / MySQL / Access / DB2

**クラウド・ローコード**: Azure DevOps / Azure Data Factory / Power Platform(Power Apps, Power Automate, Copilot Studio) / SharePoint

**AI関連(下記ポートフォリオで使用)**: Dify / Ollama(ローカルLLM) / n8n / FastAPI / RapidOCR

## 資格

| 取得年月 | 資格 |
|---|---|
| 2024/11 | AI-900 Microsoft Azure AI の基礎 |
| 2023/04 | PL-900 Microsoft Power Platform の基礎 |
| 2022/11 | AZ-900 Microsoft Azure の基礎 |
| 2020/10 | データベーススペシャリスト |
| 2012/04 | 情報セキュリティスペシャリスト(現 情報処理安全確保支援士) |
| 2005/12 | Oracleシルバー(PL/SQL) |
| 2003/04 | ソフトウェア開発技術者(現 応用情報技術者) |
| 2001/04 | 基本情報技術者 |
| 1998/06 | 日商簿記2級 |
