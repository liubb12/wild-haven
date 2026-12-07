Hostrix 部署包（脱敏，供学习）
================================
文件：
  main.py          启动脚本（所有密钥走环境变量，无个人值）
  www/index.html   伪装首页（野生动物保护站）

用法：
  1. 面板导入环境变量（见随附文档的变量表，占位符自己填）
  2. Main file = main.py，启动命令 python3 main.py
  3. 打成 zip 上传，或用 GitHub 部署
  4. 首次启动自动下载 sing-box/nezha/cloudflared 到 .run/

注意：SUB_PATH 改成随机串；节点走 Argo 隧道（RUN_EDGE=1）。
平台 ToS 禁代理/VPN，自己权衡。
