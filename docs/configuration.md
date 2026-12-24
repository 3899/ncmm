# ⚙️ 配置文件说明 (`config.yaml`)

默认配置文件路径为 `~/config.yaml`（支持在运行时通过 `-c` 或 `--config` 指定）。配置字段说明如下：

```yaml
# 配置文件版本
version: 1.3.2

# 顶级多账号管理
accounts:
  # 音乐人主账号 Cookie 文件路径
  main: "./cookie.json"
  # 辅助账号 Cookie 列表
  secondary:
    - "./fan1.json"
    - "./fan2.json" # 不要的账号可以删除或者前面加#注释
  # 注：v1.2.12 起全项目已升级为动态实时获取易盾 checkToken，不再需要手工配置 antiCheatTokens（旧配置自动升级时会平滑清理）。

# ncmm task 批量任务执行配置总开关。
# 若命令行没有指定任何具体任务(例如运行 ncmm task)，则会执行 task 中所有配置为 true 的任务。
# 若命令行指定了任意具体任务(例如运行 ncmm task --sign --playids)，则仅会执行这些被命令行明确开启的任务，而忽略其他未指定的任务。
task:
  # 是否在批量执行中包含日常一键签到
  sign: true
  # 是否在批量执行中包含播放指定歌曲任务
  playids: true
  # 是否在批量执行中包含音乐人日常签到任务（每日）
  musician-sign: true
  # 是否在批量执行中包含音乐人VIP进阶任务（每月）
  musician-vip: false
  # 是否在批量执行中包含自动发布/删除图文笔记任务
  note: false
  # 是否开启每日分享歌曲并抽奖（自动动态获取 checkToken）
  daily-song-share: true
  # 是否开启赠送和领取VIP任务
  vip-member-gift: true
  # 是否在批量执行中包含乐迷团任务
  fansgroup: true

  # 任务调度与队列配置
  # 执行模式:
  #   - "by-task-group": 跨账号分群组串行。所有账号跑完快任务，再开始跑慢任务。
  #   - "by-account": 单账号自包容串行。每个账号执行完快任务和慢任务后，再轮到下一个账号。
  mode: "by-task-group"

  # 快任务列表。包含所有耗时秒级的常规打卡任务。正常不需要修改
  fast_tasks:
    - daily-song-share     # 每日推歌发布任务
    - VipTask              # 黑胶 VIP 任务
    - TreasureChest        # 云贝定时宝箱 (实验性)
    - Reserve              # 预约领云贝
    - RedPacket            # 云贝时段红包雨 (实验性)
    - ViewVipCenter        # 浏览会员中心
    - LikeComment          # 点赞评论和动态
    - FollowArtist         # 关注歌手
    - LikeSong             # 红心歌曲
    - CollectSong          # 收藏歌曲
    - PublishNote          # 发布图文动态
    - musician-sign        # 音乐人日常签到
    - note                 # 自动发布/删除图文笔记任务
    - vip-member-gift      # 黑胶会员赠送和领取任务（云端）
    - fansgroup            # 乐迷团任务

  # 慢任务列表。包含所有听歌、刷播放量及激励视频等耗时数分钟到数十分钟的任务。
  slow_tasks:
    - ListenIndie          # 探索小众歌曲 (约7分钟)
    - WatchVideoYunbei     # 看视频赚云贝 (实验性)
    - Lottery              # 三活动补次数与抽奖 (实验性)
    - PlayDailyRecommend   # 日推歌曲播放 (约30~45分钟)
    - playids              # 播放指定歌曲任务
    - musician-vip         # 音乐人VIP进阶任务 (含播放任务)


# 网络模块配置
network:
  # 是否开启 resty 调试日志输出
  debug: false
  # 全局请求超时时间
  timeout: 60s
  # 网络请求失败重试次数
  retry: 3
  # 全局自定义 User-Agent 配置
  user_agent:
    # 默认兜底 User-Agent。当下面 weapi 或 eapi 留空时会自动退回使用此值。
    default: "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) NeteaseMusicDesktop/2.3.17.1034"
    # MacOS/WEB 客户端 WEAPI 请求使用的 UA（CLI 命令行扫码登录等接口使用此 UA）
    weapi: "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) NeteaseMusicDesktop/2.3.17.1034"
    # Web 浏览器播放引擎（playMode=web）、Web 手机验证码登录与 WebUI Web 网页端扫码专用 UA；留空时使用内置 Chrome 浏览器 UA
    web_player: "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/153.0.0.0 Safari/537.36"
    # 移动手机APP客户端（eapi协议接口，如音乐人做任务、防风控套件相关API）所使用的 User-Agent
    eapi: "NeteaseMusic 9.4.95/6806 (iPhone; iOS 16.6.1; zh_CN)"
    # XEAPI/AEAPI Android 移动客户端 User-Agent。
    # 留空时云贝任务自动回退内置 Android 16 (9.6.05) UA 并解析版本与机型参数；Android 每日推歌 / vipMemberGift 可按需填写抓包 UA。
    xeapi: ""


# 听歌/播放类任务通用配置
play:
  # [已废弃] 播放类任务使用网页端会话（请求时剔除 os cookie），现已锁定为 false。
  webSession: false

# 独立 Web 播放引擎通用参数（仅当任务 playMode 设为 web 时生效）
webPlayback:
  # Cookie 隔离策略：web_clean=保留网页 Cookie 并剔除 os/appver/deviceId 等客户端字段（推荐），minimal=仅发送 MUSIC_U 与 __csrf
  cookieMode: "web_clean"
  # 音频拉流策略：chunked=边播边分片拉流（推荐），full=每轮拉全量，none=不拉流（仅计入周榜/总榜）
  audioMode: "chunked"
  # chunked 模式下单次 Range 分片大小，单位：KB
  chunkSizeKB: 256
  # chunked 模式下单首目标累计拉取量，单位：KB（实测 1800KB 可触发周榜/总榜/最近播放/listenSongs 计数；0 表示持续拉取至播完或文件末尾）
  chunkTargetKB: 1800
  # chunked 模式下基准分片间隔，单位：秒（短歌会自动缩短间隔以在播完前达到目标）
  chunkIntervalSec: 30
  # 是否开启全局 100 秒绝对网格心跳（pl/count + impress）
  heartbeat: true
  # 取流音质：exhigh=极高，standard=标准
  level: "standard"
  # 播完上报 end 字段：ui=真机网页常见切歌/循环值，playend=单曲自然播完值
  endMode: "ui"

# 独立 macOS 播放引擎通用参数（仅当任务 playMode 设为 macos 时生效）
macosPlayback:
  # 音频拉流策略：once=同会话单曲首次拉流后续命中缓存（默认推荐），none=不拉流（模拟缓存命中，省流量）
  audioMode: "once"
  # 取流音质：exhigh=极高（默认），standard=标准
  level: "exhigh"
  # 是否在播放期间定期发送 /eapi/pl/count 心跳（约 120 秒，默认 true）
  heartbeat: true

# playids 播放指定歌曲配置
playids:
  enableMain: false      # 默认不启用主账号刷歌
  enableSecondaries: true   # 启用所有辅助账号刷歌
  # 播放引擎模式：legacy=旧版逻辑（默认，保持原样），web=独立 Web 浏览器播放引擎，macos=独立 macOS 2.3.21 播放引擎
  playMode: "legacy"
  # 每日播放歌曲随机下限 (每天首次启动时在此范围内随机生成当日上限目标)
  daily_min: 40
  # 每日播放歌曲随机上限
  daily_max: 100
  # 单次运行播放歌曲随机下限 (为 0 表示不限制，直到跑完今日剩余目标)
  run_min: 20
  # 单次运行播放歌曲随机上限
  run_max: 40
  # 播放间隔范围最小值（秒）
  gap_min: 0
  # 播放间隔范围最大值（秒）
  gap_max: 5
  # 歌单订阅：支持填写网易云歌单 ID 或链接，程序将自动提取歌单内全部歌曲并并集去重
  playlistIds:
    - "18425795840"
  # 默认歌曲 ID 池（会与命令行参数指定的列表进行并集去重合并）
  ids: "3366663042"
  # 默认歌曲 ID 文件路径（支持本地路径与远程 http/https 链接，会与命令行参数指定的列表并集去重合并。支持单个字符串或数组列表形式的多源配置）
  # 示例 (多源配置):
  idsFile:
    - "https://d.801088.xyz/songids"

  # 播放账号控制（命令行参数未指定 --cookie-file 时生效）

# 签到任务配置
sign:
  # 是否在签到过程中自动领取/完成日常云贝、VIP等进阶任务奖励
  automatic: true
  # 是否启用主账号日常一键签到（云贝、黑胶 VIP 签到）
  enableMain: true
  # 是否启用所有辅助账号日常一键签到
  enableSecondaries: true
  # 是否开启黑胶 VIP 会员任务（自动乐签、红心VIP歌曲、调音大师、云贝中心浏览、站外分享、免费福利及成长值领取）
  enableVipTask: true
  # 云贝精细化做任务配置
  yunbeiTask:
    # 独立控制主/辅账号是否执行云贝任务（供 ncmm yunbei 与 task 使用；旧配置升级自动继承 sign.enableMain / enableSecondaries）
    enableMain: true
    enableSecondaries: true
    # 浏览会员中心任务开关
    enableViewVipCenter: true
    # 点赞评论和动态任务开关
    enableLikeComment: true
    # 探索小众歌曲任务开关
    enableListenIndie: true
    # 预约领云贝任务开关
    enableReserve: true
    # [实验性] 预约明日奖励升级（source=503 激励视频，默认关闭）
    enableReserveUpgrade: false
    # [实验性] 定时宝箱任务开关（默认关闭）
    enableTreasureChest: false
    # 关注歌手任务开关（先查原列表防误取关，完成后先领奖再自动撤销并核验恢复）
    enableFollowArtist: true
    # 红心歌曲任务开关（先查原列表防误取消，完成后先领奖再自动撤销并核验恢复）
    enableLikeSong: true
    # 收藏歌曲任务开关
    enableCollectSong: true
    # 发布图文动态任务开关
    enablePublishNote: true
    # 分享歌曲任务开关
    enableShareSong: true
    # 是否启用云贝签到中的日推歌曲播放任务（31~45随机分钟）开关
    enablePlayDailyRecommend: false
    # 播放日推歌曲使用的播放引擎："" 继承 playids.playMode，可选 legacy / web / macos
    playDailyRecommendMode: ""
    # [实验性] 红包雨自动领开关（每天5个时段：00:00-11:59/12:00-15:59/16:00-19:59/20:00-21:59/22:00-23:59，自动选最高云贝档，默认关闭）
    enableRedPacket: false
    # [实验性] 三活动（刮刮乐/好运翻卡/扭蛋）自动抽奖开关（默认关闭）
    enableLottery: false
    # [实验性] 每个抽奖活动单轮最大抽奖次数（1~30）
    lotteryMaxDraws: 30
    # [实验性] 三活动看激励视频循环补足次数开关（默认关闭）
    enableLotteryWatchVideo: false
    # [实验性] 三活动独立会话并发领次数开关（易触发 code=2002 广告频控，建议关闭，默认关闭）
    lotteryChanceParallel: false
    # [实验性] 看视频赚云贝开关（按服务端阶梯逐阶领取并核验流水，默认关闭）
    enableWatchVideoYunbei: false
    # [实验性] 看视频赚云贝单轮最大阶数（1~50）
    videoMaxStages: 50
    # [实验性] 基础奖励到账后自动续领广告翻倍链开关（默认关闭）
    enableAdDouble: false
    # [实验性] 单笔奖励广告翻倍最大续领层数（1~50）
    adMaxLayers: 50

# 模拟播放日推干扰配置
mixPlay:
  # 是否启用混听日推干扰风控策略
  enabled: true
  # 日推歌曲混听占比范围（例如 0.3 代表混听中含有 30% 比例 of 随机日推歌）
  dailyRecommendRatio: 0.3
  # 混听的日推歌曲是否计入播放目标（若为 false，则每日/单次目标仅统计主歌，日推只起风控干扰作用，不占任务额度；若为 true，则日推也算在目标数内）
  countTarget: false

# note 笔记发布公共配置
note:
  # 笔记标题列表。每次发布图文笔记时会从中随机选择一个作为标题（若有 titlesFile 则会进行并集合并）
  titles:
    - "今日音乐分享"
    - "音乐人的日常"
    - "分享好听的歌"
    - "每日歌单推荐"
  # 动态发布标题列表文件路径 (支持本地路径与远程 http/https 链接，会与 titles 并集合并。支持单个字符串或数组列表形式的多源配置)
  # 示例 (多源配置):
  titlesFile:
    - "https://d.801088.xyz/notetittle"
    # - "local/titles.txt"
  # 笔记文字内容。每次发布时会从中随机选择一条作为正文（若有 messagesFile 则会进行并集合并）
  messages:
    - "穿梭在拥挤的人潮里，耳机隔开外界的喧闹，一首喜欢的歌，就是奔波路上最安稳的小港湾。"
    - "生活难免有疲惫和委屈，好在总有动听的音乐相伴，一点点抚平心底积攒下来的负面情绪。"
    - "暂时抛开生活里的琐碎压力，寻一处角落静静听歌，让思绪跟着音符漫无目的地自由飘荡。"
    - "三餐四季，烟火寻常，闲时放一首爱听的曲子，再普通的日常也能品出温柔的滋味。"
    - "年少听歌只觉得旋律悦耳，长大之后再细品歌词，才慢慢读懂人生里的遗憾与和解。"
    - "夏夜晚风拂过肩头，耳机里的歌声缓缓流淌，把这个季节独有的浪漫与温柔尽数收藏。"
  # 动态发布文本列表文件路径 (支持本地路径与远程 http/https 链接，会与 messages 并集合并。支持单个字符串或数组列表形式的多源配置)
  # 示例 (多源配置):
  messagesFile:
    - "https://d.801088.xyz/note"
    # - "local/messages.txt"
  # 图片 URL 链接池。支持配置本地图片路径、直链，或本地及远程包含链接的文本列表（支持单个字符串或数组列表形式的多源配置。每次发布时会从中随机选择一个可用的图片并下载上传）
  # 示例 (多源配置):  
  imageUrls:
    - "https://d.801088.xyz/photos"
  # 动态类型: 35=普通动态, 39=图文笔记
  type: 39
  # 是否在笔记发布成功后自动删除（秒删），以保持个人主页整洁。默认开启
  autoDelete: true

# 每日推歌发布配置
# 说明：每日推歌与抽奖统一走内存隔离的 Android /eapi/ 协议通道（优先使用 network.user_agent.xeapi，留空自动回退内置 Android 9.6.05 UA）；
# Android / iOS / PC / 网页端 Cookie 均可直接使用且不会回写污染 cookie.json；checkToken 已自动动态生成，无需手工填写。
dailySongShare:
  enableMain: true
  enableSecondaries: false
  songId: ""   # 指定歌曲 ID。留空时继续从 playlistId 随机选歌；填写后固定分享该歌曲。
  playlistId: "13848930701" #音乐合伙人歌单
  # 指定 songId 时不会额外读取歌单封面，playlistCover 会降级到歌曲封面。
  imageMode: "songCover" # 可选：songCover / playlistCover / custom
  imageUrls: []     # songCover是自动歌单封面
  titleMode: "note" # 可选：note / song
  titles: []
#    - "今日推荐：{song}"
#    - "分享一首值得听的歌"
  titlesFile: []  #titles、titlesFile、messages、messagesFile留空沿用note任务配置
  messages: []
  messagesFile: []
  autoDelete: true # 是否自动删除
  # 发布时附带的话题对象；默认留空 []（避免未加入对应乐迷团或话题失效导致 code=250），按需取消注释填写
  topics: []
#    - name: "音乐合伙人的乐迷团"
#      id: "13827903"
#      type: 3
#      subType: 11
  ## 是否自动抽奖
  lottery:
    enabled: true
    activityId: ""
    autoRegister: true

# 黑胶会员免费送任务配置
# Android Cookie 会按 network.user_agent.xeapi 走 XEAPI；iPhone/iPad Cookie 会按 network.user_agent.eapi 走 EAPI。
# 没有 os Cookie 的网页版或 macOS 桌面端（os=osx）Cookie 会自动隔离设备头并按 UA 识别协议，均可直接领取；每账号每月限领一次。
# 赠送默认只让主账号执行：辅助账号需要显式把 enableGiftSecondaries 设为 true 才会一起赠送。
vipMemberGift:
  enableMain: true                # 主号是否启用任务
  enableSecondaries: false        # 辅助账号是否启用任务
  enableGift: true                # 主账号是否发布赠送会员 token 到云端
  enableGiftSecondaries: false    # 辅助账号是否也发布赠送（默认 false：只让主号赠送）
  enableClaim: true               # 是否从云端领取会员（主号与小号都可领，每账号每月一次）
  cloud:
    baseUrl: "" # 云端服务地址，留空使用作者云端共享库
    token: "" # 云端服务token，留空使用作者云端共享库

# 音乐人任务配置
musician:
  # 是否启用主账号执行音乐人任务（日常签到、领云豆、发笔记及接力刷播放量）
  enableMain: true
  # 是否启用所有辅助账号执行音乐人任务
  enableSecondaries: false
  # 音乐人身份状态的本地缓存时间（单位：天），默认永久有效。
  # 设置为 0 代表永久有效；设置为 -1 可关闭缓存。
  identityCacheDays: 0
  # 是否在VIP进阶任务中自动发布笔记（默认开启）
  enableVipNote: true
  # 是否在VIP进阶任务中自动接力刷播放量（默认开启）
  enableVipPlay: true
  # 播放任务配置 (专门用于进阶任务的接力刷歌)
  play:
    # 播放引擎模式：留空继承 playids.playMode，可选 legacy / web / macos
    playMode: ""
    # 进阶任务专属覆盖的歌曲 ID（留空继承 playids.ids，支持并集去重合并）
    ids: ""
    # 进阶任务专属覆盖的歌曲 ID 文件路径（留空继承 playids.idsFile，支持并集去重合并。支持单个字符串或数组列表形式的多源配置）
    idsFile: ""
    # 进阶任务单日播放歌曲随机目标下限 (为 0 则继承 playids.daily_min)
    daily_min: 0
    # 进阶任务单日播放歌曲随机目标上限 (为 0 则继承 playids.daily_max)
    daily_max: 0
    # 进阶任务单次运行的播放歌曲随机目标下限 (为 0 则继承 playids.run_min)
    run_min: 0
    # 进阶任务单次运行的播放歌曲随机目标上限 (为 0 则继承 playids.run_max)
    run_max: 0
    # 两首歌曲之间的最小随机等待间隔（秒，为 0 则继承 playids.gap_min）
    gap_min: 0
    # 两首歌曲之间的最大随机等待间隔（秒，为 0 则继承 playids.gap_max）
    gap_max: 0

# 乐迷团任务配置 (音乐合伙人的乐迷团)
fansgroup:
  # 是否启用主账号执行乐迷团任务
  enableMain: true
  # 是否启用辅助账号执行乐迷团任务
  enableSecondaries: true
  # Fans group IDs 自己抓包 可以多个，默认是音乐合伙人的乐迷团.
  groupIds:
    - "1872529203038486609"
  # 乐迷团发布笔记后是否自动删除（留空则继承 note.autoDelete 配置）
  # autoDeleteNote: true
  # 乐迷团点赞笔记任务完成后是否自动取消本次点赞（默认 true）
  autoUnlikeNote: true
  # 乐迷团播放任务引擎模式：legacy=跳过播放任务（默认），web=独立 Web 播放引擎，macos=独立 macOS 2.3.21 播放引擎
  playMode: "legacy"

# 共享歌曲池互刷（矿池模式：在云服务器网页注册/编歌/查被播统计，本地仅填网址与密钥挂机）
sharedPool:
  # 总开关（随 WebUI 自动启动），默认关闭（开启后随 ncmm web 自动后台运行，不阻塞 playids 与签到）
  enabled: false
  # 共享池云服务器地址，默认配置模板预填 https://ncmm-pool.801088.xyz/
  hubUrl: "https://ncmm-pool.801088.xyz/"
  # 从云服务器用户网页复制的挂机密钥（pool_token）
  token: ""
  # 访问共享池云服务器是否使用代理（总开关）；默认 false 直连，听歌仍走各自代理池
  hubUseProxy: false
  # 可选：开启 hubUseProxy 后仅用于连接共享池云服务器的独立代理（留空则复用账号代理；支持 http/https/socks5/socks5h，不影响听歌）
  hubProxy: ""
  # 允许主账号参与挂机赚时间（自动排除自己及绑定音乐人名下歌曲）
  enableMain: true
  # 允许辅助账号参与挂机赚时间
  enableSecondaries: true
  # 可选：显式指定哪 1~3 个本地账号 Cookie 路径参与（留空按上方开关自动选取）
  accounts: []
  # 多账号并发听歌数（1~3）
  maxConcurrentAccounts: 2
  # 拟人化作息时间窗（HH:MM-HH:MM，默认留空表示全天运行）
  activeHours: ""
  # 每个参与账号每日通过共享池贡献的最大分钟数
  dailyMaxMinutes: 60
  # 两首共享池歌曲之间的随机间隔下限/上限（秒，默认 1~5 秒）
  gapMin: 1
  gapMax: 5
  # 本地穿插官方日推混听防风控（默认关闭，日推不计入互换时长）
  enableMixPlay: false
  # 执行 musician 或后台运行时，自动用主号向云服务器主动上报官方 VIP 进度保活
  autoReportMusician: true

# 自动更新与版本检测配置
updater:
  # 是否启用新版本检测与日志提醒（默认开启。每天最多请求一次 GitHub API）
  # 关闭后同时跳过「强制升级」校验，发布方声明必须升级的版本也会被忽略。
  check: true
  # 是否在检测到新版本时自动下载并热替换二进制（默认开启。容器环境将自动忽略此项）
  auto_update: true
  # 空闲时自动热重启（仅在 auto_update=true 且有新版本就绪时生效，默认开启）
  auto_restart: true
  # 代理镜像列表，由上至下顺序尝试直到成功。留空或未配置则使用内置默认列表。
  # 系统会自动首先尝试直连，失败后才会按顺序尝试下方的代理镜像。
  proxy_mirrors:
    - "https://gh-proxy.org/"
    - "https://axisnow.gh-proxy.org/"
    - "https://gh-proxy.com/"
    - "https://ghproxy.net/"
    - "https://githubproxy.cc/"
  # 关于强制升级：只有发布方在某个 release 的正文里显式声明了 ncmm-force-upgrade 标记，
  # 该版本才会成为「必须升级」的门槛；普通更新不会写入任何策略，也就不会限制任何用户。
  # 命中并过了宽限期（默认 1 个月）后：
  #   - 业务命令（task / sign / playids / musician / note / 推歌 / 会员礼品 / 乐迷团 / plugin）会被拦截，进程以退出码 3 结束；
  #   - 升级与排障命令始终可用：update / version / web / login / auth / help；
  #   - WebUI 会整站替换为升级提示页，并拒绝启动任何任务（含定时任务）；
  #   - 宽限期内只打印一行提醒，功能不受影响；
  #   - 联网检测失败、状态文件缺失或损坏时一律放行（不会因为网络问题把用户锁死）。

# 运行失败通知（策略在此；通道凭证见独立文件 notify.yaml）
# 仅在有失败或（on_skip=true 时的）跳过时，于进程结束汇总推送一条消息；成功不推送。
notify:
  # 总开关，默认关闭
  enabled: false
  # 任务被跳过（如账号未启用或条件未达标）时是否纳入汇总推送，默认关闭
  on_skip: false
  # 推送标题前缀，便于多机区分
  title_prefix: "ncmm"
  # 单通道请求超时
  timeout: 10s
  # 通道配置文件路径（相对路径相对于 config.yaml 所在目录；无自定义 config 时相对 --home）
  file: "notify.yaml"

# log 日志模块配置
log:
  # 应用名称
  app: ncm
  # 日志输出格式: text / json
  format: text
  # 日志级别: debug < info < warn < error
  level: info
  # 日志是否输出到标准输出 (控制台)
  stdout: false
  # 滚动日志配置
  rotate:
    # 日志文件保存路径
    filename: "./log/ncm.log"
    # 单个日志文件最大大小 (单位: MB)
    maxsize: 100
    # 日志文件保留天数
    maxage: 7
    # 日志文件保留最大数量
    maxbackups: 3
    # 日志打印是否使用本地时间
    localtime: true
    # 日志文件是否启用 gzip 压缩
    compress: true

# 数据缓存配置 (主要记录播放状态进度)
database:
  # 缓存驱动，目前仅支持 badger
  driver: badger
  # 缓存目录路径
  path: "./database/badger/"
```

## 失败通知

运行失败汇总推送说明见 [notify.md](notify.md)。

`config.yaml` 中仅配置策略（通道凭证放独立文件 `notify.yaml`，示例见仓库 `config/notify.yaml`）：

```yaml
notify:
  enabled: false      # 总开关，默认关闭
  on_skip: false       # 跳过是否纳入汇总推送，默认 false
  title_prefix: "ncmm"
  timeout: 10s
  file: "notify.yaml" # 相对路径相对于 config.yaml 所在目录
```

## 配置写入与并发

从 `v1.2.0` 开始，程序通过 `config.yaml.lock` 协调 WebUI、任务子进程和独立 CLI 进程，并使用同目录临时文件原子替换 `config.yaml`。读取方只会看到完整旧配置或完整新配置；锁文件长期存在是正常现象，它不包含凭据，也不代表进程仍在运行。

WebUI 还会在规范化后的 home 中维护 `webui.instance.lock`。它使用 Linux `flock` 或 Windows `LockFileEx` 保证一个 home 同时只有一个 WebUI 控制实例，并保存 PID、启动时间、监听地址、版本和 instance ID 供启动冲突诊断。该文件退出后不会删除，但 OS 锁会在正常或异常退出时自动释放；不要根据文件是否存在判断 WebUI 是否运行，也不要在实例运行期间手工覆盖它。

管理员认证独立保存在 `webui-auth.json`，不使用业务 Badger 数据库。文件只包含 PBKDF2 密码 hash、SHA-256 Session Token hash、密码/会话策略和会话元数据，不包含明文密码或明文 Session Token；`webui-auth.json.lock` 用于跨进程事务协调。浏览器 Session Cookie 为 HttpOnly、SameSite=Strict，默认 7 天绝对有效期和 1 小时服务端空闲超时，可在 WebUI“系统”页调整；最多保留 128 个会话。认证文件损坏时 WebUI 会安全拒绝启动，不会退化为无密码模式；停止实例后可用 `ncmm auth reset-password` 直接替换，或用 `ncmm auth clear --yes` 清除并重新设置。

v1.2.0 将 WebUI 认证视为全新状态，不读取或迁移旧版管理令牌。没有 `webui-auth.json` 时进入首次设置；此过程以及 `auth reset-password` / `auth clear` 仅操作认证文件，不会修改 `config.yaml`、Cookie、业务数据库、`webui.yaml` 调度规则或 `log/runs` 运行记录。

WebUI 获取配置时会同时收到内容哈希 `revision`。保存配置必须提交该 revision：缺失时 API 返回 `428 Precondition Required`；配置已被其他页面、登录流程或 CLI 更新时返回 `409 Conflict`，此时应重新加载后再保存。每次 WebUI 保存仍会原子更新 `config.yaml.bak` 作为人工恢复副本。

Cookie 导入和二维码登录由子进程完成登录验证与 Cookie 落盘，但 `accounts` 更新由 WebUI 父进程统一提交。若登录期间配置发生变化，Cookie 文件会保留，页面会明确提示配置提交冲突，不会覆盖较新的配置。

---

## 听歌/播放类任务配置

> `play.webSession` 已于 v1.2.8 废弃并强制锁定为 `false`。如需启用独立播放计分引擎，请在 `playids.playMode`、`musician.play.playMode`、`fansgroup.playMode` 或 `sign.yunbeiTask.playDailyRecommendMode` 中切换为 `web` 或 `macos`，并按需调整顶层 `webPlayback` / `macosPlayback` 参数。
>
> - **注意**：黑胶任务「每日听3首VIP歌曲」实测其计数只走 App 端专有通道，`ncmm` 会跳过并提示需在手机 App 内手动完成。

