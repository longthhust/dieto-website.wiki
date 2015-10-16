User：

| カラム名  | 物理名   | 型     | NULL  | 初期値 | インデックス |
|:----------|:---------|:-------|:------|:------|:-----|
| ID        | id       | int    | Not null | | PK |
| 名前|name|varchar(256)|Not null|||
| Eメール|email|varchar(256)|Not null|||
| パスワード|password|text|Not null|||
| 年齢|age|int|Not null|23||


User Log

| カラム名  | 物理名   | 型     | NULL  | ABC | インデックス |
|:----------|:-----------|:-------|:------|:------|:-----|
| ID        | id       | int    | Not null | | PK |
| USER ID | user_id |int|Not null|||
| LOG ON |logon| datetime|Not null|||
| LOG OFF|logoff|datetime|Not null|||

[Home](https://github.com/longthhust/dieto-website/wiki/)






