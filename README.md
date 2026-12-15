# LegadoQ-Next

LegadoQ 新版独立重构线。双线协同战略：旧版（legadoQ）持续演进保功能与兼容，新版独立重建新架构，共享规范与测试（LegadoQ-Compatibility），以验证结果决定切换。

- 桌面：Tauri 2 + React + TypeScript（Windows → Linux → Android 原生后续）
- 核心语言：Gate 0 双 PoC（Rust+Boa/QuickJS vs Kotlin/JVM+Rhino）实测后冻结，不预设
- 兼容目标：原版 Legado JSON 书源 + JS 书源，同一共享语料验收
- 版本：0.1.0-alpha 起独立管理

当前阶段：A 双线基础 / B 技术验证。未达切换硬门槛前不替代旧版。
