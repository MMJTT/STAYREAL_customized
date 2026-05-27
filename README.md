# STAYREAL 自定义车牌生成 Skill

这是一个给 Codex 使用的可安装 Skill，用来生成 **STAYREAL 风格横向纪念车牌** 的设计方案、提示词和局部修改指令。

安装后，你可以直接对 Codex 说类似：

```text
帮我生成一张关于复旦大学的 STAYREAL 车牌
```

```text
帮我生成一张西安主题的 STAYREAL 横向车牌
```

```text
帮我做一张成都 STAYREAL 风格车牌，加入大熊猫、竹子和宽窄巷子元素
```

```text
把这张图改成同一套 STAYREAL 车牌风格，只替换右上角地区和主体地标
```

## 这个 Skill 能做什么

- 固定 STAYREAL 横向车牌的基础版式。
- 根据城市、学校、城区、活动、品牌或自定义关键词整理地标和代表元素。
- 生成可直接用于 image generation 的英文提示词。
- 支持在已有车牌图上做局部修改提示，例如只改角色、只改建筑、只改徽章。
- 保持同一套视觉规则，适合连续生成一组城市/学校/地区主题车牌。
- 内置两张视觉参考图：官方城市车牌合集和复旦大学定制完成稿，方便 Codex 更准确地复刻整体风格。

## 核心设计规则

- 画面比例固定为 `20:9`。
- 整体是横向圆角矩形车牌。
- 顶部中间固定为 `STAYREAL`。
- 左上角固定为 `ALWAYS TOGETHER`。
- 左侧大字固定为 `SR`。
- 右侧大字默认是 `2007`，也可以由用户自定义为其他年份或编号。
- `SR` 和右侧编号必须保持视觉等高、等重、同样有车牌编号感。
- 右上角是个性化标签，例如 `FUDAN`、`XI'AN`、`CHENGDU`、`PUDONG`。
- 主视觉优先使用一个核心地标，再搭配一个辅助地标和少量代表元素。
- 装饰要克制，不要满屏花草树。
- 风格是复古、可爱、扁平插画、粗描边、纪念车牌感。

## 示例方向

### 复旦大学

可以使用：

- 复旦校门
- 光华楼
- 相辉堂
- 复旦校徽
- 百廿校庆 logo
- 白玉兰
- 复旦蓝、奶油白、红砖色、金红色点缀

### 西安

可以使用：

- 大雁塔
- 钟楼
- 西安城墙
- 兵马俑元素
- 唐风屋檐
- 石榴花
- 暖红、金色、城墙灰

### 成都

可以使用：

- 大熊猫
- 竹子
- 宽窄巷子
- 锦里
- 茶馆
- 火锅元素
- 青绿色、红色点缀

## 安装方式

在 Codex 中让它安装这个 GitHub 仓库里的 Skill：

```text
Install the skill from https://github.com/MMJTT/STAYREAL_customized/tree/main/skills/stayreal-plate-generator
```

或者使用 Codex skill installer 的脚本：

```bash
install-skill-from-github.py --repo MMJTT/STAYREAL_customized --path skills/stayreal-plate-generator
```

安装后请重启 Codex，让新的 Skill 被发现。

## 安装后测试

重启 Codex 后，可以用下面的中文请求测试是否触发：

```text
帮我生成一张关于西安的 STAYREAL 横向车牌，右上角写 XI'AN，保留 SR 和 2007。
```

理想行为是：Codex 会调用 `stayreal-plate-generator`，先根据西安整理大雁塔、钟楼、城墙等元素，再生成带参考图约束的生图提示词。

成功触发时，输出里通常会包含英文生图 prompt，并明确使用 `assets/official-city-plates-reference.jpeg` 作为风格参考；如果是学校/校园主题，还应同时引用 `assets/fudan-plate-example.png`。

## 仓库结构

```text
.
├── README.md
└── skills/
    └── stayreal-plate-generator/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        ├── assets/
        │   ├── NOTICE.md
        │   ├── fudan-plate-example.png
        │   └── official-city-plates-reference.jpeg
        └── references/
            ├── layout-rules.md
            ├── prompt-templates.md
            ├── quality-checklist.md
            ├── style-reference.md
            └── theme-research.md
```

## Skill 路径

真正可安装的 Skill 位于：

```text
skills/stayreal-plate-generator
```

## 使用建议

如果你想让生成结果更稳定，可以同时提供：

- 城市/学校/地区名称
- 想保留的右侧编号，例如 `2007`、`2025`、`2077`
- 右上角标签，例如 `FUDAN`、`XI'AN`
- 必须出现的地标
- 必须复刻的 logo、角色或建筑参考图
- 哪些地方不要改

如果是修改已有图，最好明确说：

```text
只改左下角角色，其他所有元素不要动。
```

或者：

```text
光华楼保持不变，只把 2007 调整到和 SR 一样大。
```

## 版权与商标说明

本仓库中的 Skill 文本、提示词模板和说明文档按 MIT License 发布。

`assets/` 里的参考图用于风格学习和提示词构造，可能包含 STAYREAL 或其他第三方品牌、标识、城市/学校元素。MIT License 不授予这些第三方素材、商标、logo 或角色的使用权。

本项目不是 STAYREAL 官方项目。公开传播、商用或二次分发生成图时，请自行确认相关授权与合规性。
