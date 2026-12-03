# 平行世界的完美自我 · 真人写真 System Prompt

给 **千问 Image 3.0** 用的图像生成 System Prompt：用户上传一张自拍，生成一张「仍然是本人，但处在最好状态」的真人写真，可直接用作头像或朋友圈照片。

本仓库记录这套提示词的版本迭代。每个版本都按同一套 **11 模块 System Prompt 骨架**（参考 Anthropic 官方提示词工程文档整理）重新梳理过，方便横向对比每一版改了什么、哪些模块还缺。

**当前版本：v3.4** —— 修复 V3.3：模型只出干净绿幕人像，描边移出提示词

## 快速使用

1. 打开 [`system-prompt.md`](system-prompt.md)，把全文填入千问 Image 3.0 的 System Prompt；
2. 文末「附：负向提示词」如果模型有单独的负向提示词入口，就填到那里；
3. 上传一张本人自拍即可，也可以附上对场景、穿搭、构图的文字要求。

历史版本：点下方「版本时间线」里的版本号，可查看每一版的完整提示词；改动说明见 [CHANGELOG](CHANGELOG.md)。

## 版本时间线

| 版本 | 主题 | 一句话 |
| --- | --- | --- |
| [v1.0](https://github.com/yezhu-aipm/perfect-self-portrait-prompt/blob/3b70266bef4dcd4235c8645700b4048c2a171420/system-prompt.md) | 主线首版：半身写真 + 场景氛围 | 确立「保留本人身份 + 明显变好看 + 真人摄影感」三条主线 |
| [v1.2](https://github.com/yezhu-aipm/perfect-self-portrait-prompt/blob/d75ec25f0a97493d3148f057981dc345351f5159/system-prompt.md) | 分支实验：全身动态 + 融入已有背景 | 引入姿势池 / 表情池随机抽取、搞怪表情矫正 |
| [v3.0](https://github.com/yezhu-aipm/perfect-self-portrait-prompt/blob/3be91dc0a3d44dc0a1963315946fb58d5090d977/system-prompt.md) | 回归主线：半身 + 随机池 + 灰底 | 合并 V1.0 美化体系与 V1.2 随机机制，默认浅灰棚拍背景 |
| [v3.1](https://github.com/yezhu-aipm/perfect-self-portrait-prompt/blob/962c9fb7bd83621213edcc94c4dc284c804f8b57/system-prompt.md) | 去油腻：正身正脸 + 胡须判断 + 穿搭色调 | 针对油腻观感：默认正身正脸、清理胡茬、避开深色紧身 |
| [v3.3](https://github.com/yezhu-aipm/perfect-self-portrait-prompt/blob/e885e5883e24e86ca23e58f9cb859efa19ee61e6/system-prompt.md) | 绿幕 + 人物外轮廓四色描边 | 背景改为 `#00B140` 绿幕，同一人像并行输出 4 张不同颜色描边 |
| [v3.4](https://github.com/yezhu-aipm/perfect-self-portrait-prompt/blob/73f80aa3f451d156b7420bfb8c06ecd61145cfed/system-prompt.md) | 修复 V3.3：模型只出干净绿幕人像，描边移出提示词 | 模型只出 1 张干净绿幕人像，4 色描边改为出图后单独处理 |

## 骨架覆盖矩阵

✅ 已覆盖 ◐ 部分覆盖 — 本场景不适用 ✗ 缺失

| 模块 | v1.0 | v1.2 | v3.0 | v3.1 | v3.3 | v3.4 |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| ① 角色与目标 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ② 背景上下文 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ③ 任务与流程 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ④ 规则与约束 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ⑤ 工具说明 | — | — | — | — | — | — |
| ⑥ 异常处理 | ◐ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ⑦ 输出格式 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ⑧ 示例 | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| ⑨ 自检 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ⑩ 输入资料区 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ⑪ 安全与防注入 | ◐ | ✗ | ◐ | ◐ | ◐ | ◐ |

骨架的完整说明（功能、要点、反例、记忆钩子、撰写流程）见 [docs/system-prompt-skeleton.md](docs/system-prompt-skeleton.md)。

## 梳理原则

- **内容忠实原版**：只做模块归位、合并重复条目、把散落各处的概念提炼成 ② 中的术语，不改变规则本身；
- **模块编号写进标题**：如 `## ④ 规则与约束`，与骨架一一对应；
- **用不到的模块直接删掉**：图像生成没有工具调用，⑤ 一律不写；
- **负向提示词单独附在文末**：它是图像模型的输入参数，不属于 11 个模块；
- **问题不在梳理时偷偷修**：原版里的冲突和缺口记在 CHANGELOG，留给下一版决定。

## 目录结构

```
.
├── system-prompt.md                # 当前版本的 System Prompt
├── CHANGELOG.md                    # 每版改动、梳理调整、已知问题
└── docs/
    ├── system-prompt-skeleton.md   # 11 模块骨架说明
    └── system-prompt-skeleton.png  # 骨架总表
```
