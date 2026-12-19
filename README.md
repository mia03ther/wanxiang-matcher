# 万象Matcher · 项目介绍页

`https://mia03ther.github.io/wanxiang-matcher/` 的源码。纯静态单页：一个 `index.html` + 截图 + 总管/专家形象图，无构建、无框架、无外部 CDN。

版式与动效参考 aim-read.top（首屏逐字浮现、3D 倾斜应用窗口、双行走马灯、编号功能区配可交互演示、筛选卡片墙、左列表右答案的常见问题、滚动渐显）；文字、演示与数据全部是万象Matcher 自己的。

## 本地看

```bash
python -m http.server 8123
# 打开 http://127.0.0.1:8123/
```

或直接双击 `index.html`。

## 内容口径

页内数字全部取自主仓 `D:\Github\dealtable` 当次真实输出，不美化：

- 测试：`npm run test:all` → tests 778 / pass 776 / fail 0 / skipped 2（5 个测试集：test / lenses / career / training / sdk）
- Lint：`npm run lint` → 10 项通过 / 0 失败 / 1 项跳过（`live_deploy` 可选）
- 专家 11 位、透镜 4 套（来自 `engine/expertRegistry.mjs`、`modules/lenses/registry.mjs`）
- 模型预设 7 家（`deepseek` / `zhipu` / `moonshot` / `qwen` / `openai` / `ollama` / `custom`，见 `modules/providers/store.mjs`）；key 存 `.data/providers.json`（600），接口只回掩码
- 入口：`npm start` → `http://127.0.0.1:43187/studio/home.html`（`GET /` 302 到此，见 `studio-server.mjs`）
- 截图：`scripts/capture-workbench-shots.mjs` 在真实服务 + 无头 Chrome 中生成，非设计稿
- `models-panel.webp`：无头 Chrome（CDP）开 `PORT=43999 node studio-server.mjs` 的 `studio/home.html` → 设置 → 模型，2x 抓取后缩到 960 宽，同样是真机截图

主仓：https://gitee.com/mia03ther/dealtable

## 文件

```
index.html              页面（内联 CSS，无依赖）
assets/work-home.webp   工作台首屏
assets/work-panel.webp  局势透视面板（底线区间 / 报价轨迹 / 最后一句）
assets/work-redline.webp 越线拦截弹窗
assets/models-panel.webp 设置面板「模型」区（自带模型那节）
assets/cover.webp       社交预览图
assets/qr.png           Gitee 仓库二维码
.nojekyll               关掉 Jekyll，按静态文件直出
```

## 部署

GitHub Pages，`main` 分支根目录。改完 `index.html` 直接 push，Pages 约 1 分钟内生效。
