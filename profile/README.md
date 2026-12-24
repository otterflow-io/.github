# <img src="assets/otterflow-mark.png" alt="OtterFlow" width="40" height="40" align="absmiddle" /> OtterFlow

> Reliable, multi-tenant distributed batch scheduling, DAG orchestration, and offline data tooling.  
> 高可靠、多租户的分布式批处理调度、DAG 编排与离线大文件工具生态。

## Projects · 生态组件

| Project | Role | Stack |
| --- | --- | --- |
| **[batch-platform](https://github.com/pinpols/batch-platform)** | Control plane, DAG orchestrator, triggers, built-in file pipeline workers & 5-language tenant SDKs<br/>分布式批处理控制面、DAG 编排、调度触发、内建文件流水线与五语言租户自托管 SDK | Java 21 · PostgreSQL · Kafka · Go / Python / TS / Rust SDK |
| **[batch-console](https://github.com/pinpols/batch-console)** | Self-hosted operations console for configuration, execution control, observability & AI diagnosis<br/>多租户批处理自托管运维控制台（桌面端与移动端统一体验） | Vue 3 · TypeScript · Element Plus · Pinia |
| **[batch-toolkit](https://github.com/pinpols/batch-toolkit)** | Zero-dependency offline desktop & CLI toolkit for large-file streaming inspection and `.chk` verification<br/>纯离线、零后端依赖的大文件流式预检与 `.chk` 验签桌面/CLI 工具箱 | Rust · Tauri 2 · Vue 3 |

## License

All OtterFlow open-source projects are licensed under the **Apache-2.0** license.
