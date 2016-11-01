## DB設計

### Books (書籍マスタ)

|主キー|列名|型|NULL許可|デフォルト|説明|備考|
|:--:|:--|:--|:--:|:--|:--|:--|
|◯|id|INT(13)| |AUTO INCREMENT |ID| |
| |isbn|INT(13)| | |ISBNコード| |
| |title|VARCHAR(255)| | |書籍名| |
| |category|INT(3)| | |カテゴリ| |
| |author|VARCHAR(255)|◯|"" |著者名| |
| |editer|VARCHAR(255)|◯|"" |編者名| |
| |translator|VARCHAR(255)|◯|"" |訳者名| |
| |publisher|VARCHAR(255)|◯|"" |出版社| |
| |publishedDate|DATETIME|◯|NULL |出版日| |
| |edition|VARCHAR(255)|◯|"" |版|「第１刷」とか|
| |image|VARCHAR(255)|◯|NULL|表紙画像| |
| |description|VARCHAR(255)|◯|NULL|説明| |
| |registerTime|DATETIME|◯|NULL|登録日| |

### BookRentalStatus　(書籍貸出状況)

|主キー|列名|型|NULL許可|デフォルト|説明|備考|
|:--:|:--|:--|:--:|:--|:--|:--|
|◯|id|INT(10)| |AUTO INCREMENT|ID| |
| |bookId|INT(10)| |0|書籍ID|	|
| |userId|SMALLINT(5)| |0|ユーザーID| |
| |status|TINYINT(2)| |0|貸出状況 1: 予約中 2: 貸出中 3: 返却済|	|
| |lentFrom|DATETIME|◯|NULL|貸出日| |
| |scheduledLentTo|DATETIME|◯|NULL|返却予定日| |
| |lentTo|DATETIME|◯|NULL|返却日| |

### Users　(ユーザーマスタ)

|主キー|列名|型|NULL許可|デフォルト|説明|備考|
|:--:|:--|:--|:--:|:--|:--|:--|
|◯|id|INT(10)| |AUTO INCREMENT|ユーザーID| |
| |lastName|VARCHER(255)| | |姓| |
| |firstName|VARCHER(255)| | |名| |
| |lastNameKana|VARCHER(255)|◯|NULL|姓カナ| |
| |firstNameKana|VARCHER(255)|◯|NULL|名カナ| |
| |email|VARCHER(255)|◯|NULL|メールアドレス| |
| |password|VARCHER(255)| | |パスワード|ハッシュ？|
