# PowerPlatform-DataverseAPI-PowerAutomate-GetTableMetadata-ERDiagram

Dataverse Web API を Power Automate クラウドフローから呼び出して、ER図を生成する

キャンバスアプリでテーブルを選択すると、クラウドフローがテーブル、列、関連の定義を取得し、Mermaid または PlantUML の形式で ER 図の文字を作成します。

![アプリの画面](Images/App06.jpg)

この画像では、確認用に名前を変えたテーブル (`ya_erdmyitem`、`ya_erdtag`) を使用しています。

---

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/ERD_1_1_0_0.zip](Solutions/ERD_1_1_0_0.zip) | アプリとフローのソリューション (アンマネージド) |
| [Solutions/Relation_1_1_0_0.zip](Solutions/Relation_1_1_0_0.zip) | 図の見本に使用するテーブルのソリューション (アンマネージド)。ERD の動作には不要 |
| [Solutions/src](Solutions/src) | 2 つのソリューションを展開したソース |
| [Solutions/ERD_1_0_0_0.zip](Solutions/ERD_1_0_0_0.zip)、[Solutions/Relation_1_0_0_0.zip](Solutions/Relation_1_0_0_0.zip) | 以前のバージョン |
| [CustomConnectors/HexConverter](CustomConnectors/HexConverter) | ERD 1.0.0.0 で使用するカスタムコネクタ。1.1.0.0 では不要 |
| [ERD](ERD) | Relation のテーブルから作成した図の例 |
| [Images](Images) | 画面の画像。`App01.png` から `App05.png` は 1.0.0.0 のもの |

ソリューション `ERD` の内容は次のとおりです。

| 種類 | 名前 | 用途 |
| --- | --- | --- |
| キャンバスアプリ | ERD | テーブルの選択、図の文字の作成 |
| クラウドフロー | GetTables | テーブルの一覧の取得 |
| クラウドフロー | GetAttributes | 列の取得 |
| クラウドフロー | GetOneToManyRelationships、GetManyToOneRelationships、GetManyToManyRelationships | 関連の取得 |
| テーブル | ERDSelection (`ya_erdselection`) | 保存したテーブルの選択 |
| 環境変数 | `ya_erd_plantumlurl` | 図を表示する PlantUML サーバーの URL |
| 接続参照 | `ya_erd_dataverse` | フローで使用する Dataverse の接続 |

## 導入

1. [Solutions/ERD_1_1_0_0.zip](Solutions/ERD_1_1_0_0.zip) をインポートし、Dataverse の接続を選択します。環境の URL を設定する必要はありません。
2. 環境変数「PlantUML サーバーの URL」は、既定値の「なし」のままにします。アプリの中に図を表示する場合だけ、[図を表示する](#図を表示する)を参照して変更します。
3. すべてのカスタマイズを公開し、5 つのフローがオンになっていることを確認します。
4. ほかの利用者が使用する場合は、アプリを共有し、テーブル ERDSelection に対する作成、読み取り、書き込み、削除の権限を含むセキュリティロールを割り当てます。このソリューションには、セキュリティロールは含まれません。

フローは、アプリを実行した利用者の Dataverse の接続を使用します。

見本のテーブルが必要な場合は、[Solutions/Relation_1_1_0_0.zip](Solutions/Relation_1_1_0_0.zip) もインポートします。

## 使い方

1. 左の一覧で、図にするテーブルを選択します。40 個まで選択できます。名前での検索と、[カスタムだけ]、[選択中だけ] での絞り込みもできます。
2. [図の文字を作る] を選択します。右側に、選択したテーブルの間の関連が表示されます。
3. 必要に応じて、図の形式と、表示する列の範囲を変更します。定義を取得し直さずに切り替わります。
4. [コピー] を選択し、Mermaid または PlantUML に対応したエディターなどに貼り付けます。

| 表示する列 | 内容 |
| --- | --- |
| 主キー・参照だけ | 主キーと検索列。作成者、所有者などの管理用の検索列は除く |
| 主な列 | 主キー、プライマリ列、カスタム列、選択したテーブルの間の関連に使用する列 |
| すべての列 | 取得したすべての列 |

テーブルの選択は、名前を付けて保存できます。保存した選択を読み込むと、テーブルと表示する列の範囲が元に戻ります。

取得に失敗した場合は、画面の下部に理由が表示されます。処理中は、ボタンを選択できません。

## 図を表示する

既定では、アプリは図の文字を外部に送りません。

アプリの中に図を表示する場合は、環境変数「PlantUML サーバーの URL」に、`https://` で始まる URL を設定します。形式を PlantUML にすると、[図を表示] と [新しいタブで開く] を使用できます。送り先と内容を確認する画面で承諾した場合だけ、図の文字を送ります。

> [!IMPORTANT]
> 図の文字には、テーブルと列の名前、列の型、関連が含まれます。社外のサーバーを設定する前に、送ってよい情報かどうかを確認してください。自社で管理するサーバーの使用をお勧めします。

図の文字は URL に含めて送るため、図が大きいと表示できません。その場合は、表示する列の範囲かテーブルを減らすか、[コピー] を使用してください。

## 1.0.0.0 からの変更

ERD:

- 図の文字を外部のサーバーに自動で送らないようにしました。
- カスタムコネクタ HexConverter を使用しないようにしました。
- フローの接続を、環境の URL の設定が必要な HTTP with Microsoft Entra ID から、Dataverse に変更しました。
- テーブルの検索と絞り込み、選択の保存、図の形式と列の範囲の切り替えを追加しました。
- 選択したテーブルの定義を、まとめて取得するようにしました。
- 失敗の表示と、処理中の二重実行の防止を追加しました。

Relation:

- MyItem の一覧に、Category、ApprovalStatus、Amount、所有者、修正日の列を追加しました。
- MyItem に、「申請中」、「下書き・差し戻し」、「カテゴリが未設定」のビューを追加しました。
- MyItem のフォームに、Category、ApprovalStatus、Amount、Description を追加しました。

ERD 1.0.0.0 を導入済みの環境に 1.1.0.0 をインポートしても、HexConverter は環境に残ります。ほかで使用していない場合は、手動で削除してください。

---

Copyright (c) 2023 YA-androidapp(https://github.com/yzkn) All rights reserved.
