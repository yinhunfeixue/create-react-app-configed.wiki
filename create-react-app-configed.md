基于create-react-app添加了配置
支持：less、Map/Set、支持打包后的文件放在非根目录下
添加了：Url配置，Route配置,添加了常用的依赖配置

通过git获取后，请按如下步骤使用

1. 修改 src/App.js 搭建页面框架
2. 修改 src/config/UrlConfig.js 修改开发和生产模式（也允许更多模式）中使用到的链接
3. 在src/views中创建子页面，并在 src/config/RouteConfig.js 中配置页面的路由
4. npm i 安装依赖包
5. npm start 运行，npm run build打包
6. 删除默认页面——SubPage.js、SubPage.less