#O/Rマッパー

##クラスのアノテーション

| アノテーション	| 説明					| 型			|
| ----------	| ----------			| ------	|
| database		| 接続するデータベース名		| string	|
| table         | リンクするテーブル名		| string	|
| create		| 新規追加を実行可能である	| boolean	|
| update		| 更新を実行可能である		| boolean	|
| delete		| 削除を実行可能である		| boolean	|


##プロパティのアノテーション

| アノテーション		| 説明											| 型			|
| ----------		| ----------									| ------	|
| extra				| テーブルのカラムとリンクしないプロパティとする			| boolean	|
| cond				| テーブルのカラムとリンクする際の追加の条件				| string	|
| primary			| 主キーとする										| boolean	|
| label				| ラベル											| string	|
| require			| 必須とする										| boolean	|
| unique			| ユニークとする									| boolean	|
| unique_together	| 指定のプロパティとあわせてユニークとする				| string[]	|
| master			| 指定のDaoの主キーにプロパティの値が存在することを確認する	| string	|
| min				| 最低値											| integer	|
| max				| 最大値											| integer	|
| auto_now_add		| 新規登録時のみ現在日時をセットする					| boolean	|
| auto_now			| 更新時に現在日時をセットする						| boolean	|
| auto_future_add	| 新規登録時のみ未来日時をセットする					| boolean	|
| auto_code_add		| 新規登録時のみユニークなコードをセットする				| boolean	|
