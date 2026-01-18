# 抖音评论爬虫工具

一个基于 Python 异步编程的抖音视频评论爬虫工具，支持关键词过滤和批量数据导出。

## 功能特点

- ✅ **异步爬取**：使用 `asyncio` 和 `httpx` 实现高效的异步数据抓取
- ✅ **关键词过滤**：支持按关键词筛选评论，提高数据获取效率
- ✅ **数据导出**：自动将结果导出为 CSV 格式，便于后续分析
- ✅ **反爬虫处理**：集成了抖音的签名算法（a_bogus），绕过部分反爬虫机制
- ✅ **进度显示**：使用 `tqdm` 显示实时爬取进度

## 项目结构

```
Douyin-master/
├── main.py          # 主程序文件，包含异步爬取逻辑
├── common.py        # 公共函数模块，处理请求参数和签名
├── douyin.js        # 抖音签名算法实现（JavaScript）
├── cookie.txt       # Cookie 配置文件
└── data/            # 数据存储目录
    └── v1/
        └── {aweme_id}/
            └── comments.csv
```

## 环境要求

- Python 3.7+
- Node.js（用于执行 JavaScript 签名算法）

## 安装依赖

```bash
pip install httpx pandas tqdm requests execjs cookiesparser
```

## 配置说明

### 1. Cookie 配置

在 `cookie.txt` 文件中填入你的抖音 Cookie。获取方式：

1. 打开浏览器，访问 [抖音官网](https://www.douyin.com)
2. 登录你的账号
3. 按 F12 打开开发者工具
4. 在 Network 标签页中找到任意请求
5. 复制请求头中的 Cookie 值，粘贴到 `cookie.txt` 文件中

### 2. 获取视频 aweme_id

视频的 `aweme_id` 可以从视频 URL 中获取：

```
https://www.douyin.com/video/{aweme_id}
```

## 使用方法

1. **配置 Cookie**：将你的 Cookie 填入 `cookie.txt` 文件

2. **运行程序**：
   ```bash
   python main.py
   ```

3. **输入参数**：
   - 程序会提示输入 `aweme_id`（视频ID）
   - 然后输入需要过滤的**关键词**

4. **查看结果**：
   - 爬取完成后，数据会保存在 `data/v1/{aweme_id}/comments.csv`
   - CSV 文件包含以下字段：
     - 评论ID
     - 评论内容
     - 点赞数
     - 评论时间
     - 用户昵称
     - 用户抖音号
     - IP归属

## 代码说明

### main.py

主程序文件，包含以下核心功能：

- `get_comments_async()`: 异步获取评论列表
- `fetch_all_comments_async()`: 递归获取所有评论（分页处理）
- `get_replies_async()`: 异步获取评论的回复
- `fetch_all_replies_async()`: 批量获取所有回复
- `process_comments()`: 根据关键词过滤评论
- `save()`: 将数据保存为 CSV 格式

### common.py

公共函数模块，负责：

- 构建请求参数（`COMMON_PARAMS`）
- 设置请求头（`COMMON_HEADERS`）
- 从 Cookie 中提取必要参数（如 `webid`、`msToken` 等）
- 调用 JavaScript 签名算法生成 `a_bogus` 参数

### douyin.js

包含抖音的反爬虫签名算法实现：

- `rc4_encrypt()`: RC4 加密算法
- `SM3()`: SM3 哈希算法
- `sign_datail()`: 生成评论列表请求的签名
- `sign_reply()`: 生成评论回复请求的签名

## 注意事项

⚠️ **重要提示**：

1. **合规使用**：本工具仅用于学习和研究目的，请遵守抖音平台的使用条款
2. **请求频率**：代码中已添加延迟（`asyncio.sleep()`），避免请求过快被封禁
3. **Cookie 有效期**：Cookie 可能会过期，如遇到 401 或 403 错误，请更新 Cookie
4. **法律风险**：严禁用于商业用途或非法用途，使用者需自行承担相关法律责任

## 技术要点

1. **异步编程**：使用 `asyncio` 和 `httpx.AsyncClient` 实现高并发请求
2. **信号量控制**：使用 `asyncio.Semaphore` 限制并发数量，避免过载
3. **JavaScript 执行**：使用 `execjs` 执行 JavaScript 签名算法
4. **Cookie 解析**：使用 `cookiesparser` 解析 Cookie 字符串

## 常见问题

### Q: 运行时报错 "execjs._exceptions.RuntimeError"

**A**: 确保已安装 Node.js，`execjs` 需要 Node.js 环境来执行 JavaScript 代码。

### Q: 获取评论失败，返回空数据

**A**: 
- 检查 Cookie 是否有效
- 确认 `aweme_id` 是否正确
- 检查网络连接是否正常

### Q: 如何提高爬取速度？

**A**: 
- 可以调整 `asyncio.Semaphore` 的值（目前为 10）
- 调整 `asyncio.sleep()` 的延迟时间（但不建议设置过小，可能导致封禁）

## 许可证

本项目仅用于学习和交流使用，严禁商业用途和非法使用。

## 作者

如有问题或建议，欢迎提交 Issue。
