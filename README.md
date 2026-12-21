# 商品定價共編

## 結構
```
index.html
products.json   # 商品清單（id 不可重複、上線後不要改，資料靠 id 對應）
images/         # 商品圖片
```

## Firebase 設定
1. https://console.firebase.google.com 建專案 → 新增「網頁應用程式」→ 複製 config 貼到 index.html 最上方
2. 建立 Firestore Database（正式模式）
3. Firestore → 規則，貼上：

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /products/{id} {
      allow read: if true;
      allow write: if request.resource.data.keys().hasOnly(['name','draft','price','updatedAt'])
                   && id.matches('p[0-9]{3,}');
    }
  }
}
```

## 部署
Repo → Settings → Pages → Branch: main / root
