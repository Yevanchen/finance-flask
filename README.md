![](https://raw.githubusercontent.com/Yevanchen/images/main/myblog/20250820215302658.png)


这是一个 **CS50 Finance** 项目 - 一个模拟股票交易的 Web 应用。

## 核心功能
- **用户认证**: 注册/登录系统
- **股票查询**: 实时查看股票价格 (通过 CS50 API)
- **股票交易**: 买入/卖出股票
- **投资组合**: 查看持仓、现金余额、总资产
- **交易历史**: 查看所有买卖记录

## 技术栈
- **后端**: Flask + SQLite + CS50 SQL 库
- **前端**: Jinja2 模板 + Bootstrap
- **数据**: 实时股票数据来自 CS50 Finance API
- **会话**: 基于文件系统的 Flask Session

## 数据库结构
- `users`: 用户信息 (用户名、密码哈希、现金)
- `actions`: 交易记录 (买入/卖出、股票代码、股数、价格、时间)
- `assets`: 用户持仓 (股票代码、持有股数)

## 主要路由
- `/` - 投资组合首页
- `/buy` - 买股票 (两步确认)
- `/sell` - 卖股票
- `/quote` - 查股价
- `/history` - 交易历史
- `/register` `/login` `/logout` - 用户认证
