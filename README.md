# Bai Gamer Codex 宠物

一个自定义 Codex 宠物包：白发、眼镜、打电动的俏皮游戏少女风格。

![动作预览](qa/contact-sheet.png)

## 安装方式

把本仓库文件夹复制到：

```text
%USERPROFILE%\.codex\pets\bai-gamer
```

或者至少复制下面两个运行必需文件到同名目录：

- `pet.json`
- `spritesheet.webp`

## 文件说明

- `pet.json`：Codex 宠物配置文件
- `spritesheet.webp`：宠物动作精灵图
- `qa/contact-sheet.png`：全部动作行预览图
- `qa/validation.json`：精灵图结构校验结果
- `qa/review.json`：帧提取与动作行检查结果
- `source/`：生成过程中的请求与任务记录，方便后续复刻或调整

## 动作列表

已包含 9 组 Codex 宠物动作：

- `idle`：待机 / 呼吸 / 眨眼
- `running-right`：向右移动
- `running-left`：向左移动
- `waving`：招手
- `jumping`：跳跃
- `failed`：失败 / 输游戏后的沮丧
- `waiting`：等待
- `running`：忙碌执行任务 / 操作手柄
- `review`：专注检查 / 游戏中观察

## 校验状态

生成时已通过校验：

- `qa/validation.json`：`errors: []`，`warnings: []`
- `qa/review.json`：`errors: []`，`warnings: []`

> 说明：预览视频未纳入仓库；本仓库提供 Codex 运行所需的 `pet.json` 与 `spritesheet.webp`，以及接触表预览和 QA 结果。

---

## English Summary

Bai Gamer is a custom Codex pet package featuring a white-haired, glasses-wearing gamer character style.

To install, copy this folder to:

```text
%USERPROFILE%\.codex\pets\bai-gamer
```

Required runtime files are `pet.json` and `spritesheet.webp`.
