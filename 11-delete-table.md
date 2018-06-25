# テーブルの削除方法

## 下準備

1. 画面右端にTool Buttonsが表示されていない場合
    ![エビフライトライアングル](./img/11/01.png)
1. View → Tool Buttons にチェックを入れます
    ![画像](./img/11/02.png)

## 削除方法

1. Tool ButtonsのDatabaseのボタンをクリックし、Data Source → MariaDBと進みます。
    ![画像](./img/11/03.png)
2. 以下の情報を入力し、Test Connectionをクリックし、Successfulとなったことを確認し、OKを推します。
    ![画像](./img/11/04.png)

    | 項目 | 値 |
    |:-----------|:------------|
    | DataBase       | restapi_spa |
    | User       | restapi_spa_06 |
    | Password       | password |
3. Tool ButtonsのDatabase内に追加されたデータベースのアイコンをクリックしていき、restapi_spaの下にあるuserというテーブルを右クリックし、Dropを選択します。
    ![画像](./img/11/05.png)

4. 確認ダイアログが出るので、OKを押してテーブルを削除します。