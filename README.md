简单的Emos上传小工具。（前置需要部署一个moviepilot）
```bash
Eup - Emos 视频上传工具 v2.0.0

用法:
  eup --config-file               配置向导（推荐首次使用）
  eup -f <文件>                   上传单个文件（自动识别）
  eup -d <目录>                   上传目录（批量）

参数:
  -h, --help                      显示此帮助
  -v, --version                   显示版本
  -c, --config <token>            快速配置 Token
  --config-file                   配置向导（完整配置）
  --config <文件>                 指定配置文件路径
  --config-show                   显示当前配置
  -f, --file <文件>               指定文件
  -d, --dir <目录>                指定目录
  --tmdbid <ID>                   手动指定 TMDB ID
  -t, --type <vl|ve>              手动指定类型（跳过识别，需同时指定 -i）
  -i, --id <ID>                   手动指定资源 ID
  -s, --storage <global|internal> 存储位置
  --chunk-size <MB>               分片大小（默认: 200MB）
  -p, --parallel <数量>           并发数
  --log                           记录日志
  --dry-run                       模拟运行
  -y, --yes                       跳过确认
  --no-rename                     跳过媒体识别
  --rename-only                   仅重命名文件，不上传
  --debug                         显示调试信息
  --season <季号>                  手动指定季号（当文件名中没有季号时）
  --episode <集号>                 手动指定集号（当文件名中集号不明确时）
  --episode-offset <偏移量>        集号偏移（正数=增加，负数=减小）
                                  例如: --episode-offset 12  表示 E01→E13
                                        --episode-offset -12 表示 E13→E01
  --carrot                        显示用户信息和萝卜数量

工作模式:
  1. 自动模式（默认）
     - 自动识别媒体信息
     - 自动获取 Emos 资源 ID
     eup -f video.mp4

  2. 手动模式（指定类型时跳过识别）
     - 直接使用指定的类型和 ID
     eup -f video.mp4 -t vl -i 12345

媒体识别:
  程序支持以下媒体识别方式（按优先级）：
  1. MoviePilot - 自动识别媒体信息，获取 TMDB ID
  2. TMDB API - 使用 TMDB API 搜索媒体

  配置 MoviePilot:
  eup --config-file
  然后选择启用 MoviePilot，输入访问地址和账号

示例:
  # 首次使用 - 运行配置向导
  eup --config-file

  # 自动识别并上传
  eup -f video.mp4

  # 手动指定类型和 ID（跳过识别）
  eup -f video.mp4 -t vl -i 12345

  # 批量上传目录
  eup -d /videos

  # 模拟运行（不实际上传）
  eup -f video.mp4 --dry-run

配置文件 (~/.eup/config.ini):
  [emos]
  auth_token = your_token
  base_url = https://emos.best
  file_storage = internal
  chunk_size_mb = 200

  [moviepilot]
  enabled = true
  base_url = http://your-moviepilot-address
  username = your_username
  password = your_password

  [tmdb]
  api_key = your_tmdb_api_key
  language = zh-CN
  region = CN
  ```
