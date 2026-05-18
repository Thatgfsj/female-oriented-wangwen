# 女频叙事 DSL — 场景描述语言

> 一种结构化的场景描述格式，先定义「情绪+关系+冲突」再生成文本。

## 为什么要用 DSL？

Prompt 会过时。但「叙事结构语言」不会。DSL 将创作意图与文字生成解耦，让你可以：

1. 先定义**这个故事要产生什么情绪效果**
2. 再交由 AI 渲染为具体文字
3. 随时替换渲染方式而不丢失叙事结构

## 核心 DSL 语法

### 基本场景单元

```yaml
scene:
  id: "ch03_scene02"
  type: 对质                       # 场景类型：对质/甜宠/修罗场/日常/危机/表白
  
  emotional_target:               # 期望达成的情绪效果
    reader: "紧张+期待"            # 读者情绪
    protagonist: "愤怒但克制"      # 女主情绪
    male_lead: "意外+软化"         # 男主情绪

  participants:                   # 参与角色
    - role: "protagonist"
      state_before: "防御(55)"     # 入场情绪状态
      state_after: "动摇了(40)"    # 期望离场状态
    - role: "male_lead"
      state_before: "冷淡(60)"
      state_after: "在意(70，隐藏)"

  beats:                          # 场景节拍序列
    - beat: 对峙开始
      action: "男主拦住去路"
      dialogue: true
      tension_effect: "+20"
    
    - beat: 对话交锋
      action: "互相试探底线"
      subtext: true               # 潜台词模式: 说的≠想的
      reveal: "男主知道她的秘密但没说破"

    - beat: 意外转折
      action: "第三方闯入/意外发现"
      hook: "一个没来得及解释的画面"

  relationship_effect:            # 关系值变化
    trust: +5                     # 信任略微上升
    tension: +15                  # 张力大幅上升（因为未解的话）
    intimacy: +3
    new_unspoken: "男主刚刚差点说出口的话"
```

### 场景类型表

| 类型 | 核心情绪效果 | 典型时长 | 推荐使用频率 |
|------|-------------|---------|------------|
| 对质 | 紧张+张力 | 1-2章 | 每10章1-2次 |
| 甜宠 | 温暖+心动 | 1-3章 | 每5章1次 |
| 修罗场 | 刺激+上头 | 0.5-1章 | 每15章1次 |
| 日常 | 放松+积累 | 0.5-2章 | 贯穿全文作为喘息 |
| 危机 | 揪心+悬念 | 1-3章 | 每10章1次 |
| 表白 | 高潮+满足 | 0.5-1章 | 全书1-2次 |
| 分离 | 虐+不舍 | 1-2章 | 关键转折点 |
| 和解 | 治愈+释然 | 0.5-1章 | 危机后必要 |

### 场景组合模板

#### 经典4-1节奏 
```yaml
cycle:
  - type: "日常"      # 缓冲，积蓄
  - type: "甜宠"      # 升温
  - type: "冲突前兆"  # 信息差积累
  - type: "危机/对质" # 冲突爆发
  - type: "和解/甜蜜" # 释放+亲密升温
```
重复循环，每次危机比上一次更严重，和解后关系更进一步。

#### 情绪过山车 
```yaml
cycle:
  - type: "甜蜜"
  - type: "日常"
  - type: "突然危机"    # hook: 突发事件
  - type: "紧张对质"    # 真相对峙
  - type: "反转揭露"    # 真相≠想象
  - type: "情绪释放"    # 大哭/大吵/大笑
  - type: "余波和解"    # 更深层的连接
```
适用于大型剧情转折点。

### DSL 渲染指令

当 DSL 定义完成后，按以下步骤执行：

```
1. 读取 scene 定义中的所有 beats
2. 按 beat 顺序逐段生成
3. 每个 beat 开始前，检查角色入场情绪
4. 有 subtext: true 的 beat，确保对话≠真实想法
5. 每个 beat 结束后，更新角色情绪状态
6. 完成所有 beats 后，应用 relationship_effect
7. 检查离场情绪是否达到 state_after 目标
8. 如果未达到，增加过渡 beat
```

### 进阶：多线并行

```yaml
parallel_scenes:
  - perspective: "protagonist"    # 女主线：发现秘密
    beats: [...]
  - perspective: "male_lead"     # 男主线：暗中布局
    beats: [...]
  merge_point: "ch05"           # 两线在第5章交汇
  merge_effect: "信任-30，张力+40"
```

> DSL 的核心价值：让创意先于文字存在，让情绪路径先于措辞设计。
