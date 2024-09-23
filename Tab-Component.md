# Tab Componentとは？

bootcampでは下記のようにタブが複数種類あります。

- page_tab  
![スクリーンショット 2024-09-23 17 02 01](https://github.com/user-attachments/assets/d2734aa4-a7b7-495e-be27-f405367880de)
- tab_nav  
![スクリーンショット 2024-09-23 17 08 40](https://github.com/user-attachments/assets/67e9775e-8175-4fd6-8e95-0fb0cf48e087)

※tab_navはまだコンポーネント化されてません。

## page_tabの使い方

page_tabはcomponent化されています。page_tabに関係するcomponentは二つあります。
実際に使う場合は後述するhelper経由で使ってください。

### page_tab_component

これ。

![スクリーンショット 2024-09-23 17 02 59](https://github.com/user-attachments/assets/80042da8-1bda-4ff7-831a-1fd53f267096)

使い方。

```ruby
= render PageTabComponent.new(name: '全て', link: '/reports', active: true, enable: true, count: 3, badge: 12)
```

- name: タブの文字  
![名称未設定](https://github.com/user-attachments/assets/9a60252c-71f6-40a4-bb82-617f345bdb11)
- link: リンク先URL
- active: そのタブがアクティブかどうか  
![スクリーンショット 2024-09-23 17 02 59](https://github.com/user-attachments/assets/25acc0e3-efde-43fc-8d2b-04b378aa1c97)  
![スクリーンショット 2024-09-23 17 02 54](https://github.com/user-attachments/assets/c81d3beb-4ec9-46a3-ae6b-88073fe77fa0)  
- enable: そのタブが有効かどうか（false時はリンクも無効になる）  
![スクリーンショット 2024-09-23 17 32 10](https://github.com/user-attachments/assets/cbd095a8-c476-4b5c-9627-4814cd5521fd)
- count: nameの横の数字  
![スクリーンショット 2024-09-23 17 02 41](https://github.com/user-attachments/assets/a48ff945-bb61-4b92-98d2-840a2ddf5152)  
- badge: バッジの数字  
![スクリーンショット 2024-09-23 17 02 35](https://github.com/user-attachments/assets/1bbcef2d-8156-4058-aa4e-803f579d7b3a)

### page_tabs_component

これ。

![スクリーンショット 2024-09-23 17 02 01](https://github.com/user-attachments/assets/8e597e1c-7fe3-4453-9854-f817f418cc45)

```ruby
active_tab = 'ダッシュボード'
tabs = [
  { name: 'ダッシュボード', link: '/' },
  { name: '自分の日報', link: '/current_user/reports', count: 10 },
  { name: '自分の提出物', link: '/current_user/products', count: 3 },
  { name: 'Watch中', link: '/current_user/watches' },
  { name: 'ブックマーク', link: current_user_bookmarks_path, count: 10 }
]
render PageTabsComponent.new(tabs:, active_tab:)
```

- tabs: page_tab_component向けの引数の配列
- active_tab: アクティブにするタブのname

## 使い方

タブはいろんなviewファイルに出てくるので上記のComopnentをそのまま使うと面倒臭いです。
使いやすいようにいくつかのプリセットを使えるhelperを用意したのでそれを使ってください。

```ruby
= dashboard_page_tabs(active_tab: '自分の日報')
```
![スクリーンショット 2024-09-23 17 57 53](https://github.com/user-attachments/assets/9a43e87d-54d5-4019-ae02-ea9bbd2d37c1)
```ruby
= company_page_tabs(@company, active_tab: '企業情報')
```
![スクリーンショット 2024-09-23 17 59 11](https://github.com/user-attachments/assets/ba810e0b-0e20-4f35-8308-3d95e70c16c8)

他にも色々ありますが、新しいタブのグループが増えた時のhelperを用意して使うようにしてください。




