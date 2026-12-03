# 反向代理子路径部署补丁（--servePath）

> 适用版本：**SiYuan v3.8.6**（fork: YH-Wang000/siyuan，分支 `feat/serve-path`）
> 上游自 2.x 起移除了 `--servePath`，且前端改为绝对路径（`/api/`、`/stage/`），
> 因此挂载在 `https://host/siyuan/` 这类子路径下会完全不可用。本补丁恢复该能力。

## 它做了什么

内核新增启动参数 `--servePath=/siyuan`（或环境变量 `SIYUAN_SERVE_PATH`）。
当该值非空时，内核在**服务 `/stage` 下的文本产物时**做前缀注入：

| 场景 | 改写内容 |
|---|---|
| 双引号字符串 | `"/api/` → `"/siyuan/api/` |
| 单引号字符串 | `'/api/` → `'/siyuan/api/` |
| **反引号模板字符串** | `` `/appearance/` `` → `` `/siyuan/appearance/` `` |
| WebSocket | `host}/ws` → `host}/siyuan/ws` |
| 根路径跳转 | `/` → `/siyuan/stage/build/desktop/` |

涉及前缀：`/api/`、`/stage/`、`/assets/`、`/widgets/`、`/emojis/`、`/templates/`、
`/storage/`、`/content/`、`/appearance/`、`/plugins/`、`/export/`、`/ws/`、`/manifest.webmanifest`。

**二进制资源不受影响**（字体、图片、wasm、pdf.js 等原样输出），保持 Range 请求与缓存语义。

## 使用

```bash
docker run -d --name siyuan \
  -v /opt/siyuan/workspace:/siyuan/workspace \
  --memory 384m \
  -e TZ=Asia/Shanghai \
  -e SIYUAN_SERVE_PATH=/siyuan \
  -e SIYUAN_ACCESS_AUTH_CODE_BYPASS=true \
  siyuan-servepath:3.8.6-servepath.1 serve
```

> ⚠️ **必须显式写 `serve`**。官方镜像的默认 `CMD ["/opt/siyuan/kernel","serve"]` 会被 entrypoint 拼成
> `kernel --workspace=X /opt/siyuan/kernel serve`，直接报 `unknown command`。

等价写法：`serve --servePath=/siyuan`（flag 与 env 二选一）。

## nginx

```nginx
location /siyuan/ {
    proxy_pass http://siyuan:6806/;      # 末尾斜杠 = 剥掉 /siyuan/ 前缀
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_buffering off;
    proxy_read_timeout 3600s;
    client_max_body_size 512m;
}
location = /siyuan { return 301 /siyuan/; }
```

## ⚠️ 从 1.x / 2.x 升级的三个坑

### 1. `uiLayout` 不兼容 —— **不处理会卡在 loading**

旧版 `conf/conf.json` 里的 `uiLayout` 结构与 3.8.6 不兼容，前端抛 
`Invalid dock configuration`，界面永远停在加载遮罩。

**这与补丁无关**——官方原版 v3.8.6 在根路径下同样报错。升级前必须清掉：

```bash
python3 - <<'EOF'
import json
p = '/opt/siyuan/workspace/conf/conf.json'
d = json.load(open(p))
d.pop('uiLayout', None)
json.dump(d, open(p,'w'), ensure_ascii=False, indent=1)
EOF
```

### 2. Docker 部署强制要求认证

3.8.6 起，容器部署若未配置任何认证方式会**拒绝启动**：

```
E conf.go:870: Docker access authentication configuration is invalid:
               remote access requires at least one authentication method
```

三种解法：

| 方式 | 环境变量 | 说明 |
|---|---|---|
| 访问授权码 | `SIYUAN_ACCESS_AUTH_CODE=xxx` | 用户体验需输码 |
| OIDC | `SIYUAN_OIDC_ENABLED=true` 等 | 可对接 Casdoor / Keycloak |
| 显式绕过 | `SIYUAN_ACCESS_AUTH_CODE_BYPASS=true` | 由前置反向代理负责认证 |

放在 nginx + 统一鉴权之后时，用第三种。

### 3. 内存需求翻倍

| 版本 | 实测内存 |
|---|---|
| 1.6.3 | 33 MiB |
| 3.8.6 | **92 MiB** |

原 `mem_limit: 96m` 会直接 OOM，建议提到 **256~384MB**。

## 验证方法

```bash
# 1) flag 存在
docker run --rm --entrypoint /opt/siyuan/kernel IMAGE serve --help | grep servePath

# 2) 资源被改写
curl -s http://127.0.0.1:18114/siyuan/stage/build/desktop/ | grep -o '/siyuan/stage/[^"]*'
curl -s http://127.0.0.1:18114/siyuan/stage/build/desktop/main.*.js | grep -c '"/siyuan/api/'

# 3) API 通
curl -s http://127.0.0.1:18114/siyuan/api/system/version
```

实测（3.8.6）：857 处 `"/api/` 全部改写为 `"/siyuan/api/`，0 处遗漏；WebSocket 连接正常；
3 个笔记本正常加载，控制台无错误。

## 构建与发布

推送 `kernel/**`、`Dockerfile.servepath` 或 workflow 变更到 `feat/serve-path` 分支即自动构建，
产物：GHCR 镜像 + Release 附件（`siyuan-servepath-<ver>.tar.gz` 与 `sha256.txt`）。

```bash
docker load -i siyuan-servepath-3.8.6-servepath.1.tar.gz
```

## 上游同步

补丁仅落在三个文件：

```
kernel/cli/cmd/serve.go    +6   新增 --servePath flag
kernel/util/working.go    +33   ServePath 全局 + NormalizeServePath
kernel/server/serve.go   +116   serveStage 处理器 + applyServePath 重写
```

上游发新版时：`git rebase upstream/master` 到 `feat/serve-path`，冲突通常只在这三处。

## 许可

与上游一致：AGPL-3.0。前端产物复用官方镜像，未做改动。

