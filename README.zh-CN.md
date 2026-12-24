# 智能获客与销售外联系统

自托管的 B2B 线索开发与跟进 CRM，默认不群发。

<p>
  <a href="https://zhirai.cloud/#work/ai-lead-generation-crm"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <a href="https://github.com/zhirai-tech/ai-lead-generation-crm/releases"><img src="https://img.shields.io/badge/version-v1.1.0-2f9e44" alt="version"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> 项目主页：https://zhirai.cloud/#work/ai-lead-generation-crm · [更新记录](https://github.com/zhirai-tech/ai-lead-generation-crm/releases) · [English](README.md)

把 ToB 开发流程串成一条线：产品资料 → 定 ICP → 找公司 → 规则打分 → 生成个性化邮件 → 人工审核 → 发送 → 回复分类 → 进销售漏斗。

打分用的是 rules-v1 规则，每一分都能看到来自哪条规则、为什么被排除，不是黑盒评分。数据全放在本地 SQLite（WAL 模式），带备份和审计日志。

![智能获客与销售外联系统](docs/screenshots/desktop-first-run.png)

## 功能特性

- 公司与联系人、来源与验证记录，邮箱按置信度分级
- ICP：国家地区、公司类型、规模、关键词、排除项、最低分
- 发现任务：网页 / CSV 来源、邮箱推断、MX 校验
- 发信：模板、AI 草稿、合规提示、人工审批、发送管线
- 收件箱：回复分类、建议回复、人工接管、销售漏斗

## 环境要求

| 项 | 要求 |
| --- | --- |
| 支持平台 | Windows / Node.js 22.5+ |
| 技术栈 | Node.js / SQLite / Electron |
| Node.js | >= 22.5（用内置 node:sqlite） |
| 数据库 | SQLite（WAL 模式），无需单独布库 |
| 可选依赖 | Playwright（跑网页线索发现） |
| 桌面打包 | Windows Basic 版打包用 Electron 45，需要 Node 22.5+ |

## 安装

1. **从源码跑** — 装依赖、拷环境变量、初始化数据库、启动。

   ```bash
   npm install
   cp .env.example .env
   npm run init-db
   npm start
   ```

2. **打开后台** — 默认地址 http://127.0.0.1:4173

3. **或者直接用 Windows 包** — 下载 ZHIRAI-1.1.0-1025-Windows-Basic.zip，解压后运行 START-WINDOWS-BASIC.bat。

4. **跑测试**

   ```bash
   npm test
   ```

## 使用

- 不想自己编译：直接下 [发布包](https://github.com/zhirai-tech/ai-lead-generation-crm/releases/download/v1.1.0-1025-basic/ZHIRAI-1.1.0-1025-Windows-Basic.zip)
- 运行环境：Windows / Node.js 22.5+

## 常见问题

**Q：会自动群发邮件吗？**

不会。桌面测试包默认 GLOBAL_SEND_PAUSED=1，全局发送是暂停的，必须人工审批放行。真发信之前还要配好 SPF/DKIM/DMARC、退订和抑制名单。

**Q：启动时提示迁移门禁失败？**

数据库迁移要求显式指定 MIGRATION_EXPECTED_DB_PATH 和 MIGRATION_ALLOWLIST 两个变量，没配就会被拦下来。

**Q：测试跑得怎么样？**

最近一次实际结果：428 个测试，427 通过、1 跳过、0 失败。

**Q：哪些功能还没验证？**

真实公司发现、外部搜索、站点抓取、真实 SMTP/IMAP 投递都还没完全跑通；客户合格率没有人工标注的基准，所以不对外承诺 60%、70% 这类准确率。

## 更新记录

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| `v1.1.0` | 2026-12-20 | 桌面打包换成 Electron 45 |
| `v1.0.3` | 2026-12-06 | 收件箱回复分类重新标定 |

完整记录见 [Releases](https://github.com/zhirai-tech/ai-lead-generation-crm/releases)。

## 已知问题

- 真实公司发现、外部搜索、站点抓取、真实 SMTP/IMAP 投递尚未跑通
- 线索合格率没有人工标注基准，不对外承诺准确率

## 许可

MIT — see [LICENSE](LICENSE).

## 作者与联系

智睿工作室（ZHIRAI Studio）· <https://zhirai.cloud> · [全部作品](https://zhirai.cloud/#works)

## 更多文档

- [STANDARD.md](STANDARD.md)
- [DEPLOY.md](DEPLOY.md)
- [FEATURE_STATUS.md](FEATURE_STATUS.md)
- [PROJECT-STATUS-v1.1.md](PROJECT-STATUS-v1.1.md)
- [REQUIREMENTS.md](REQUIREMENTS.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
