# Taxonomy

一个使用新路由、服务端组件以及 Next.js 13 中所有新特性构建的开源应用。

> 请参阅下方的路线图。

## 关于本项目

此项目是一个实验，旨在了解现代应用（具有身份验证、订阅、API 路由、文档静态页面等功能）在 Next.js 13 和服务端组件中如何运作。

**这不是一个启动模板。**

有一些人要求我将其转换为启动模板。我认为一旦新功能脱离测试版，我们可以这样做。

## 性能说明

> **警告**
> 此应用使用的是 Next.js 13 和 React 18 的不稳定版本。新的路由器和 app 目录仍处于测试阶段，尚未准备好用于生产环境。
> **测试仪表板时预计会有一些性能下降**。
> 如果你发现有问题，可以在 [@shadcn](https://twitter.com/shadcn) 上联系我。

## 功能特性

- 新的 `/app` 目录
- 路由、布局、嵌套布局和布局组
- 数据获取、缓存和变更
- 加载 UI
- 路由处理器
- 元数据文件
- 服务端和客户端组件
- API 路由和中间件
- 使用 **NextAuth.js** 进行身份验证
- 使用 **Prisma** 作为 ORM
- 数据库使用 **PlanetScale**
- 使用 **Radix UI** 构建 UI 组件
- 使用 **MDX** 和 **Contentlayer** 编写文档和博客
- 使用 **Stripe** 处理订阅
- 使用 **Tailwind CSS** 进行样式设计
- 使用 **Zod** 进行验证
- 使用 **TypeScript** 编写

## 路线图

- [x] ~为基础页面添加 MDX 支持~
- [x] ~构建营销页面~
- [x] ~使用 Stripe 实现订阅~
- [x] ~响应式样式~
- [x] ~使用 @vercel/og 为博客添加 OG 图片~
- [x] 深色模式

## 已知问题

当前无法正常工作的列表：

1. ~GitHub 身份验证（请使用邮箱）~
2. ~[Prisma: Error: ENOENT: no such file or directory, open '/var/task/.next/server/chunks/schema.prisma'](https://github.com/prisma/prisma/issues/16117)~
3. ~[Next.js 13: Client side navigation does not update head](https://github.com/vercel/next.js/issues/42414)~
4. [Cannot use opengraph-image.tsx inside catch-all routes](https://github.com/vercel/next.js/issues/48162)

## 为什么不使用 tRPC、Turborepo 或其他技术？

我可能会在以后添加这些。目前，我想看看仅使用 Next.js 能做到什么程度。

如果你有一些建议，欢迎创建 issue。

## 本地运行

1. 使用 pnpm 安装依赖：

```sh
pnpm install
```

2. 复制 `.env.example` 到 `.env.local` 并更新变量：

```sh
cp .env.example .env.local
```

3. 启动开发服务器：

```sh
pnpm dev
```

## 许可证

根据 [MIT 许可证](https://github.com/shadcn/taxonomy/blob/main/LICENSE.md)授权。
