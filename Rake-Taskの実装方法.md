bootcampではrake taskはcloudbuildで実行するようにしているので下記の名前のrake taskを実装してください。デプロイした後で管理者（@komagata)が実行します。

`bootcamp:oneshot:cloudbuild`

https://github.com/fjordllc/bootcamp/blob/d11de011bb476123c2a3051c5a4e7933778c4c2c/lib/tasks/bootcamp.rake#L38

## 注意

DBのデータを変更する場合は下記のやり方を使ってください。（DBのデータを操作する以外のrake taskはあまりないのでほとんどが下記を使うことになります）

[DBのデータをmigrateする方法 · fjordllc/bootcamp Wiki](https://github.com/fjordllc/bootcamp/wiki/DB%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92migrate%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)



