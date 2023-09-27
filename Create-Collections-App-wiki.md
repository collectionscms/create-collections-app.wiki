Welcome to the Create Superfast App wiki!

## アプリの位置づけ

Collections をクイックスタートさせるためのアプリです。

## ローカル起動方法

~~~sh
clone project
cd create-collections-app/

npm run dev
~~~

## 構成

TBA

## npm

- [Superfast](https://www.npmjs.com/package/superfastcms)
- [Create Superfast App](https://www.npmjs.com/package/create-superfast-app)

## npmへのアップロード方法

1. `npm run precompile` /dist ディレクトリが生成されていることを確認
1. `npm run compile` /dist が更新されていることを確認
1. `npm run postcompile` /dist にLICENSE, README.md 等のドキュメントがコピーされていることを確認
1. `cd dist/`
1. `npm publish`