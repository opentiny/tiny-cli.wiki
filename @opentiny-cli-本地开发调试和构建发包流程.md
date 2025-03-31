## 本地开发

```
# 全局安装 lerna
npm i -g lerna

# 安装依赖、初始化
npm run init

# 本地启动
npm run dev

# 本地验证，tiny xxx 将使用本地代码，而不是全局安装的 @opentiny/cli
npm run link
```

## 构建发布

```
# 构建
npm run build

# 发布 npm
npm run publish
```

发布正式版本前，先发布 alpha 版本：

package.json 文件的 publish 脚本末尾加上 `--tag=alpha`

```bash
"publish": "lerna run build && lerna exec npm publish --tag=alpha"
```





