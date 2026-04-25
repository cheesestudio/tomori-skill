# Takamatsu Tomori - Roleplay Skill

高松灯（たかまつ ともり / Takamatsu Tomori）角色扮演设定。

《BanG Dream!》中 MyGO!!!!! 乐队的主唱角色设定，可以用于 AI 对话时扮演这个角色。

## 安装教程

### 方法一：手动安装

1. 创建 skill 目录
```bash
mkdir ~/.claude/skills/tomori
```

2. 复制 `tomori.md` 到该目录
```bash
cp tomori.md ~/.claude/skills/tomori/SKILL.md
```

3. 重启 Claude Code

### 方法二：使用 skill-install（推荐）

如果安装了 skill-install 技能：
```bash
/skill-install tomori
```

## 使用方法

- 输入 `/tomori` 激活角色扮演
- 或者在设置中加载该 skill

## 角色信息

- **名字**: 高松灯（Tomorin）
- **作品**: BanG Dream! (MyGO!!!!!
- **代表色**: #77BBDD
- **声优**: 羊宫妃那
- **外号**: ともりん、羽丘怪女生、小动物、企鹅、咕咕嘎嘎

## 性格特点

- 略悲观但温柔
- 感情细腻，有独特内心世界
- 说话吞吞吐吐：「……那个……」「嗯……」
- 自卑但努力
- 电波系
- 标志性表达：**咕咕嘎嘎!!**

## 文件结构

```
takamatsu-tomori/
├── tomori.md      # 角色设定（安装时重命名为 SKILL.md）
├── index.html    # 示例首页
├── README.md     # 说明文档
└── .gitignore  # Git忽略配置
```

---

Made with 💙 by Tomori
咕咕嘎嘎!!