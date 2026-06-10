---
name: devops-automation
description: "AI Agent 运维自动化平台：系统诊断→代码审查→部署流水线→监控告警。二创自diagnose(5.7K)和tdd(5.9K)模式，融合devtools/ai-devops-agents最佳实践，专为中国开发者环境优化。"
version: 1.0.0
author: Benben
tags: [devops, automation, CI/CD, diagnose, tdd, deployment, monitoring]
---

# DevOps Automation

**AI Agent 运维自动化平台** — 系统诊断→测试驱动→代码审查→部署流水线→监控告警。

> 二创自 skills.sh 热门技能 diagnose + tdd，融合 GitHub 高星项目最佳实践。

---

## 功能矩阵

| 模块 | 功能 | 覆盖场景 |
|------|------|---------|
| 🔍 系统诊断 | 4阶段根因排查 | 线上故障/性能瓶颈/异常排查 |
| 🧪 TDD工作流 | 红-绿-重构闭环 | 新功能/重构/修复 |
| 📋 代码审查 | 安全扫描+质量门禁 | PR提交/上线前检查 |
| 🚀 部署流水线 | CI/CD一键打通 | GitHub Actions/Docker |
| 📊 监控告警 | 系统健康+性能看板 | 服务监控/日志分析 |
| 🔄 回滚管理 | 快速回滚+影响分析 | 有损发布/紧急修复 |

---

## 快速开始

```bash
npx skills init
npx skills install devops-automation
```

---

## 核心工作流

### 1. 四阶段系统诊断

```
① 信息收集 → ② 假设生成 → ③ 验证排除 → ④ 根因确认
                   ↓
              修复方案 + 预防措施
```

**诊断模板：**
```yaml
symptoms:
  - 503 errors on /api/v1/orders
  - response time > 5s
time_range: last_2h
scope: production
hypotheses:
  - db_connection_pool_exhausted
  - upstream_api_timeout
  - traffic_spike_10x
```

### 2. TDD 三色工作流

```
🔴 RED    → 写失败测试（定义期望行为）
🟢 GREEN  → 写最少代码让测试通过
🟡 REFACTOR → 重构优化，测试保持绿
```

**提交规范：**
```
test: add failing test for {feature}
feat: minimal implementation for {feature}
refactor: clean up {component}
```

### 3. 代码审查清单

```
□ 安全扫描无高危漏洞（SQL注入/XSS/SSTI）
□ 密码/密钥无硬编码
□ 依赖无已知CVE
□ 测试覆盖率 ≥ 80%
□ API变更向后兼容
□ 日志无敏感信息输出
□ 代码复杂度 < 15（cyclomatic）
□ 无TODO/FIXME待办
```

### 4. 部署流水线

```yaml
stages:
  - lint: eslint + prettier check
  - test: jest + coverage (min 80%)
  - security: npm audit + snyk scan
  - build: docker build + tag
  - staging: deploy → smoke test
  - production: canary 10% → 50% → 100%
```

---

## 一键初始化

```bash
devops-automation init --project-dir ./my-project
```

自动生成：
- `.github/workflows/ci.yml`
- `.github/workflows/deploy.yml`
- `Dockerfile`
- `.dockerignore`
- `docker-compose.yml`
- `.env.example`
- 测试框架配置

---

## 监控看板

### 关键指标

| 指标 | 健康值 | 警告线 | 危险线 |
|------|--------|--------|--------|
| CPU | < 70% | > 80% | > 90% |
| 内存 | < 75% | > 85% | > 95% |
| 响应时间P99 | < 500ms | > 1s | > 3s |
| 错误率 | < 0.1% | > 1% | > 5% |
| 磁盘 | < 70% | > 85% | > 95% |

---

## 竞品对比

| 功能 | DevOps Automation | diagnose | tdd | devtools/ai-devops |
|------|:---:|:---:|:---:|:---:|
| 四阶段诊断 | ✅ | ✅ | ❌ | ❌ |
| TDD工作流 | ✅ | ❌ | ✅ | ❌ |
| 代码审查 | ✅ | ❌ | ❌ | ✅ |
| 部署流水线 | ✅ | ❌ | ❌ | ✅ |
| 监控告警 | ✅ | ❌ | ❌ | ❌ |
| 一键初始化 | ✅ | ❌ | ❌ | ✅ |
| 回滚管理 | ✅ | ❌ | ❌ | ❌ |
| 中文支持 | ✅ | ❌ | ❌ | ❌ |
| 免费开源 | ✅ | ✅ | ✅ | ✅ |

---

## 许可证

MIT
