# ImgNest 响应式图片（halo-plugin-responsive-images）— AI 协作说明

Halo 2.x 插件（Java 21，Gradle，用 Halo 2.20.20 API 编译）：渲染时给正文和主题模板里的图片补 `srcset`，另提供「ImgNest 图床」附件存储策略。插件标识 `responsive-images`，显示名「ImgNest 响应式图片」。

## 命令

```bash
./gradlew build          # 测试 + 打包到 build/libs（CI 同此命令）
./gradlew test --tests '*ImgRewriterTest'   # 只跑一个测试类
./gradlew haloServer     # 带插件的 Halo 开发环境（需要 Docker）
```

## 全局约定

- 最低支持 Halo 2.20（`plugin.yaml` 的 `requires`），编译用 `run.halo.tools.platform:plugin:2.20.20`；不要用更新版本才有的 API，也不要为新 API 擅自提高最低版本。
- 只新增属性、不改 `src`；已有有效 `srcset` 一律跳过。查询失败或超时保持原图，渲染不能因外部服务变慢或报错。
- 插件标识、`settingName`、`configMapName`、扩展点资源名不改名（已有安装的配置依赖它们）。
- 与 ImgNest 的协议：查询走 `POST /api/variants`，上传与删除走 `/api/v2`（契约只增不减，见 imgnest 的 `docs/api-v2.md`）。改协议先改 imgnest。
- Token 等凭据不进日志和异常信息。
- 发版：`gradle.properties` 的 `version`、`docs/releases/vX.Y.Z.md`（首行 `# X.Y.Z`）、`docs/release-checklist.md` 人工复核；推 `vX.Y.Z` 标签或手动运行 CD。已发布的 Release 和制品不覆盖，整改走新补丁版本。AI 生成的验证记录不能写成人工复核结果。
- 用户可见行为变化同步 README 对应小节。

## Module Map

| Module Path | Responsibility & Keywords | Primary Entry Point |
| :--- | :--- | :--- |
| `src/main/java/io/github/biliblihuorong/responsiveimages/render/` | 正文处理（`reactive-post-content-handler`、`reactive-singlepage-content-handler`）与模板 `img` 标签处理（`ElementTagPostProcessor`）、HTML 改写 | `src/main/java/io/github/biliblihuorong/responsiveimages/render/ImgRewriter.java` |
| `src/main/java/io/github/biliblihuorong/responsiveimages/source/` | 图片来源：按域名匹配、批量查询接口（`LookupApiSource`）、CDN URL 模板（`UrlTemplateSource`）、失败缓存 | `src/main/java/io/github/biliblihuorong/responsiveimages/source/VariantResolver.java` |
| `src/main/java/io/github/biliblihuorong/responsiveimages/upload/` | 「ImgNest 图床」存储策略（`attachment-handler`）、缩略图（`thumbnail-provider`）、`/api/v2` 客户端 | `src/main/java/io/github/biliblihuorong/responsiveimages/upload/ImgNestAttachmentHandler.java` |
| `src/main/java/io/github/biliblihuorong/responsiveimages/` 根目录 | 插件入口与设置模型（`BasicSetting`、`SourcesSetting`） | `src/main/java/io/github/biliblihuorong/responsiveimages/ResponsiveImagesPlugin.java` |
| `src/main/resources/` | `plugin.yaml`、扩展点登记 `extensions/extension-definitions.yaml`、设置表单 `extensions/settings.yaml`、存储策略模板、图标 | `src/main/resources/plugin.yaml` |
| `src/test/java/` | 与 main 同包的 JUnit 测试（含 MockWebServer） | `src/test/java/io/github/biliblihuorong/responsiveimages/ResourcesTest.java` |
| `docs/` | 版本说明与发布前人工复核清单 | `docs/release-checklist.md` |
| `.github/workflows/` | `ci.yaml`（build）与 `cd.yaml`（校验版本与说明、打包、建 Release） | `.github/workflows/cd.yaml` |

新增扩展点实现时，同时在 `extensions/extension-definitions.yaml` 登记；新增设置项同时改 `extensions/settings.yaml` 和对应的 `*Setting.java`。
