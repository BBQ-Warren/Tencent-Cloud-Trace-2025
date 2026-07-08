# Tencent Cloud Trace 2025

腾讯云生产环境集群负载追踪数据（2025年）。

## 数据下载

📦 **Download:** [production_data.tar.gz (10.6 GB)](http://8.220.197.68:8888/production_data.tar.gz)

## 数据说明

该数据集来自腾讯云生产环境，包含以下三个子目录：

### 目录结构

```
production_data.tar.gz
├── datas-2025-6/        (1.4 GB, 86 files)  — 2025年6月15~17日集群指标
│   └── teg/
│       ├── metrics/    — 各节点(cls-xxx)按日期的指标数据
│       └── output/
│
├── datas-2024-8/        (73 GB, 2118 files) — 2024年8月1~7日节点与Pod数据
│   ├── nodes_data/
│   │   ├── cpu/            — 节点CPU指标（按天分）
│   │   └── cpu_capacity/   — 节点CPU容量（按天分）
│   ├── pods_data/
│   │   └── cpu/            — Pod CPU请求/使用量（按天分）
│   └── workload_data/
│       ├── cpu/            — 负载CPU数据
│       └── cpu_req/        — 负载CPU请求（按cls节点+日期，.pkl格式）
│
└── datas-2025-4/        (3.8 GB, 113 files) — 2025年4月17~21日TEG集群追踪数据
    ├── cls-*/              — 各集群节点(如cls-59bftw82,...)
    │   └── 2025-04-17~21/  — 按天分的详细追踪记录
    └── pods_*.csv          — Pod列表汇总
```

### 数据格式

- **.pkl** — Python Pickle 序列化文件
- **.csv** — 逗号分隔的表格数据
- 数据按 `集群节点(cls-xxx) → 日期` 组织

## 引用

如使用该数据集，请引用：

```bibtex
@misc{tencent-cloud-trace-2025,
  author = {Tencent Cloud},
  title = {Tencent Cloud Trace 2025},
  year = {2025},
  url = {https://github.com/BBQ-Warren/Tencent-Cloud-Trace-2025}
}
```
