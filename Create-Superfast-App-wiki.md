Welcome to the Create Superfast App wiki!

## 起動方法

~~~sh
clone project
cd superfast/

npm run db schema:sync
npm run dev
~~~

## 構成

TBA

## npm

- [Superfast](https://www.npmjs.com/package/superfast-cms)
- [Create Superfast App](https://www.npmjs.com/package/create-superfast-app)

## npmへのアップロード方法

1. `npm run compile` /dist が更新されていることを確認
1. `npm run postcompile` /dist にLICENSE, README.md 等のドキュメントがコピーされていることを確認
1. `cd dist/`
1. `npm publish`