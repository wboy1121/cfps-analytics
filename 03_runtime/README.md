# SQLite 数据库看板

## 直接演示

1. 准备 Python 3.10–3.12 和浏览器。下载 [CFPS-SQLite-demo.zip](CFPS-SQLite-demo.zip)，完整解压至可写目录。
2. Windows 双击 `CFPS/启动看板.bat`。macOS 或 Linux 在解压后的 CFPS 目录执行 `python3 serve_dashboard.py --portable --open`。
3. 保持启动窗口打开。默认地址为 [本机看板](http://127.0.0.1:8765/#explore)。如果端口占用，使用启动窗口显示的实际地址。PPT 里的本地链接使用默认端口。
4. 从“数据查询”切换到“SQL 与执行计划”和“数据库表”，再到“慢病预测”调整阈值。详情见[演示截图](../02_demo/)。
5. 按 Ctrl+C 结束进程。保存查询会在解压目录下的 SQLite 文件中写入本地记录，请勿把使用过的数据库重新上传。

本包只依赖 Python 标准库，含 SQLite 汇总库、网页、Python 服务和图表，不含 Python 解释器。看板通过 HTTP 接口查询数据库。单独打开 index.html 无法完成查询。

## 重新生成模拟批次

另行下载[项目源码](../01_materials/4_项目源代码.zip)，解压到全新目录，进入源码的 CFPS 文件夹。在 Windows PowerShell 中运行以下命令。

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-algorithm.txt
.\.venv\Scripts\python.exe generate_demo.py
.\.venv\Scripts\python.exe run_algorithm.py --use-current-env
.\.venv\Scripts\python.exe serve_dashboard.py --open
```

首次安装依赖需要网络。检查 `outputs/validation.json` 中的 12 项结果，确认 `status` 为 `passed`。如需使用 Hadoop 与 Spark，在生成面板后运行 `docker compose run --build --rm pipeline`，环境与分区检查见源码包中的 `docs/Hadoop_Spark.md`。
