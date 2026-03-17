# Design Doctor

**AI Design Director for Mobile Apps** — Diagnose, restructure, and inject soul into UI pages from first principles.

**AI 设计总监** — 从底层原理诊断、重构 UI 页面，并注入灵魂。

---

## What is this? / 这是什么？

Design Doctor is an AI skill that turns your coding assistant into a **proactive design director**. Instead of passively following specs, it:

- **Diagnoses** why a page looks bad (from content structure down to visual details)
- **Challenges requirements** when they're the root cause of bad design
- **Proposes creative solutions** with illustration concepts, motion design, and brand characters
- **Generates text-to-image prompts** for illustrations and mascots
- **Guides you through decisions** with simple A/B choices — no design expertise needed

Design Doctor 是一个 AI 技能，将你的编码助手变成一个 **主动的设计总监**。它不是被动地遵循规范，而是：

- **诊断** 页面为什么不好看（从内容结构到视觉细节，逐层向下）
- **挑战需求** 当需求本身才是视觉问题的根源时
- **提出创意方案** 包括插图概念、动效设计、品牌角色
- **生成文生图提示词** 用于插图和 mascot 素材制作
- **引导你做决策** 用简单的 A/B 选项，不需要设计专业知识

---

## How it works / 工作流程

```mermaid
flowchart TD
    Start([User sends screenshot<br/>or vague feedback])

    Start --> Absorb

    subgraph Absorb["Step 1: ABSORB — 理解"]
        A1[Read screenshot]
        A2[Load brand constitution]
        A3[Load product docs]
        A1 --> A4[Build page intent model]
        A2 --> A4
        A3 --> A4
    end

    Absorb --> Diagnose

    subgraph Diagnose["Step 2: DIAGNOSE — 分层诊断"]
        direction TB
        L0["Layer 0: Content<br/>Should this content exist here?"]
        L1["Layer 1: Structure<br/>Is the layout/grouping right?"]
        L2["Layer 2: Visual<br/>7 dimensions: gravity, rhythm,<br/>color, type, depth, motion, graphics"]
        L3["Layer 3: Soul<br/>Visual narrative, emotion,<br/>brand identity, surprise"]
        L0 --> L1 --> L2 --> L3
    end

    Diagnose --> Check{Layer 0<br/>has issues?}

    Check -->|Yes| Propose
    Check -->|No| SkipToConfirm[Skip to Step 4]

    subgraph Propose["Step 3: PROPOSE — 需求层提案"]
        P1["AI presents diagnosis<br/>in plain language"]
        P2["2-3 options with tradeoffs<br/>AI marks recommendation"]
        P3["User picks A or B"]
        P1 --> P2 --> P3
    end

    Propose --> Confirm
    SkipToConfirm --> Confirm

    subgraph Confirm["Step 4: CONFIRM — 结构确认"]
        C1["AI lists 3-5 specific arrangements"]
        C2["User says OK or adjusts"]
        C1 --> C2
    end

    Confirm --> Inspire

    subgraph Inspire["Step 5: INSPIRE — 灵魂注入"]
        I1["Identify visual narrative points<br/>找到需要用图说话的位置"]
        I2["Propose 2-3 creative directions<br/>per narrative point"]
        I3["User picks direction"]
        I4["Generate text-to-image prompts<br/>生成文生图提示词"]
        I5["Lock visual language<br/>锁定视觉语言"]
        I1 --> I2 --> I3 --> I4 --> I5
    end

    Inspire --> Craft

    subgraph Craft["Step 6: CRAFT — 执行"]
        CR1[Write code]
        CR2[Take screenshot]
        CR1 --> CR2
    end

    Craft --> Audit

    subgraph Audit["Step 7: AUDIT — 审计"]
        AU1["Check all diagnostic dimensions"]
        AU2["Before/after comparison"]
        AU1 --> AU2
    end

    Audit --> Done([Complete])

    style Start fill:#f3e8ff,stroke:#a855f7
    style Done fill:#ecfccb,stroke:#84cc16
    style Propose fill:#fef3c7,stroke:#f59e0b
    style Inspire fill:#fce7f3,stroke:#ec4899
```

---

## Proactive activation / 主动激活

Design Doctor doesn't wait for magic keywords. It proactively detects signals:

Design Doctor 不等你说出精确的触发词。它主动识别信号：

```mermaid
flowchart LR
    subgraph Signals["Activation Signals / 激活信号"]
        S1["Screenshot appears<br/>截图出现"]
        S2["Vague dissatisfaction<br/>模糊不满<br/>'feels off' / '差点意思'"]
        S3["Empty states during coding<br/>写代码时遇到空白地带"]
        S4["Illustration/mascot discussion<br/>讨论插图/角色"]
        S5["Color/motion discussion<br/>讨论配色/动效"]
    end

    subgraph Response["AI Response / AI 回应"]
        R1["Light probe first<br/>先轻量试探<br/>'I noticed X — want to discuss?'"]
        R2["User says yes → full workflow<br/>用户说好 → 展开完整流程"]
        R3["User says no → respect & continue<br/>用户说不用 → 尊重并继续"]
    end

    S1 & S2 & S3 & S4 & S5 --> R1
    R1 --> R2
    R1 --> R3

    style Signals fill:#f3e8ff,stroke:#a855f7
    style Response fill:#ecfccb,stroke:#84cc16
```

---

## 4-Layer Diagnostic Model / 四层诊断模型

The core of Design Doctor. Problems at higher layers make lower-layer fixes pointless.

Design Doctor 的核心。上层有问题时，修下层没有意义。

```mermaid
graph TD
    subgraph Layer0["Layer 0: CONTENT / 内容层"]
        L0A["Too much info on one screen?"]
        L0B["Priority confusion?"]
        L0C["Too much text where visuals would work?"]
    end

    subgraph Layer1["Layer 1: STRUCTURE / 结构层"]
        L1A["Wrong grouping logic?"]
        L1B["Eye flow unclear?"]
        L1C["No narrative rhythm?"]
    end

    subgraph Layer2["Layer 2: VISUAL / 视觉层"]
        L2A["Visual gravity — clear focal point?"]
        L2B["Spatial rhythm — breathing room?"]
        L2C["Color — logical relationships?"]
        L2D["Typography — enough tension?"]
        L2E["Depth — layers of space?"]
        L2F["Motion — purposeful?"]
        L2G["Graphics — unified language?"]
    end

    subgraph Layer3["Layer 3: SOUL / 灵魂层"]
        L3A["Visual narrative — telling stories with images?"]
        L3B["Emotional touch — moments that warm the user?"]
        L3C["Brand recognition — identifiable without logo?"]
        L3D["Restrained surprise — worth screenshotting?"]
    end

    Layer0 -->|"Fix here first<br/>先修这里"| Layer1
    Layer1 -->|"Then here<br/>然后这里"| Layer2
    Layer2 -->|"Then here<br/>再这里"| Layer3

    style Layer0 fill:#fef2f2,stroke:#ef4444
    style Layer1 fill:#fff7ed,stroke:#f97316
    style Layer2 fill:#fefce8,stroke:#eab308
    style Layer3 fill:#f0fdf4,stroke:#22c55e
```

---

## Aesthetic Principles / 审美原则

### Red Lines / 红线

| Forbidden | Why |
|-----------|-----|
| High-saturation neon color stacking | Cheap look |
| Mechanical / cyberpunk / metallic textures | Doesn't match brand tone |
| Exaggerated 3D renders | Heavy, slow, conflicts with flat UI |
| More than 2 accent colors in one area | Visual noise |
| Decorations that overpower content | Content is king |
| Loud, over-excited character expressions | Characters aren't emoji |

### Always pursue / 永远追求

```
Whitespace > Clutter              留白 > 填满
Imply > Explain                   暗示 > 直说
One focal point > Everything loud 一个焦点 > 处处精彩
Material feel > Flat color blocks 材质感 > 纯色块
Emotional resonance > Visual shock 情绪共鸣 > 视觉冲击
```

### Character / Mascot design / 角色设计

Inspired by: **Duolingo's personality** x **Apple Memoji's restraint**

| Is | Is Not |
|----|--------|
| Quiet companion | Emoji replacement |
| Subtle micro-expressions | Exaggerated reactions |
| Appears at key emotional moments | Appears on every page |
| Part of the environment | Sticker pasted on top |
| Consistent personality | Different every time |

---

## Text-to-Image Prompts / 文生图提示词

Design Doctor provides 3 prompt templates:

| Template | Use Case | Example Scene |
|----------|----------|---------------|
| **A: Abstract** | Data visualization, backgrounds, icons | Calorie progress glow ring |
| **B: Character** | Empty states, achievements, errors | Mascot with gentle satisfied look |
| **C: Character + Scene** | Onboarding, special achievements | Character in a soft gradient landscape |

Each prompt includes:
- Style base (locked to brand)
- Specific content description
- Emotion keywords
- Negative prompt (to prevent cheap/mechanical output)
- 2 variants: restrained vs. slightly expressive

---

## Installation / 安装

### For Verdent users / Verdent 用户

Copy the `design-doctor/` folder into your `.verdent/skills/` directory:

```bash
# Clone or download this repo
git clone https://github.com/anthropics/design-doctor.git

# Copy to your project's skills directory
cp -r design-doctor/.verdent/skills/design-doctor /path/to/your/project/.verdent/skills/
```

### For Claude Code users / Claude Code 用户

Add the skill content to your project's `.claude/` configuration, or reference it in your `CLAUDE.md`:

```markdown
# In your CLAUDE.md
@.verdent/skills/design-doctor/SKILL.md
```

### For other AI coding tools / 其他 AI 编码工具

The `SKILL.md` file is a standalone prompt document. You can:

1. Include it as a system prompt
2. Reference it in your project's AI configuration
3. Paste relevant sections when working on UI tasks

---

## Configuration / 配置

### Brand Constitution / 品牌设计宪法

Design Doctor loads a brand constitution file to ensure all proposals stay within your brand system. Create `docs/design/brand-constitution.md` in your project with:

```yaml
visual_gravity:
  principle: "One hero per page"

spatial_rhythm:
  base_unit: 8
  density: "medium-loose"

color_relationship:
  temperature: "warm"
  saturation_band: "S: 40-70%"

typographic_tension:
  levels: 3  # title / body / caption

depth_layering:
  target_layers: 3  # bg + card + floating

motion_intent:
  metaphor: "your physical metaphor here"

graphic_language:
  icon_style: "describe your icon approach"
  illustration: "describe your illustration approach"

character:  # optional
  name: "your mascot name"
  personality: "3 keywords"
  appearance_rules: "when and where it shows up"
```

### Conflict Resolution / 冲突解决

If you use `frontend-qa-lead` alongside `design-doctor`:

- `frontend-qa-lead` = code correctness (SafeArea, touch targets, performance, i18n)
- `design-doctor` = visual quality (aesthetics, layout, illustration, emotion)

They don't overlap. One checks if the code is **correct**, the other checks if the result is **beautiful**.

---

## Example interaction / 使用示例

```
User: [sends screenshot of home page]

AI:   I looked at this page. The main issue is that all 5 sections
      are competing for attention equally — there's no visual hero.
      Also, the empty state for meal tracking is just grey text,
      which feels cold.

      Want me to walk through some options?

User: Sure

AI:   First, a content question. You have 5 data sections on one screen.

      **A. Focus mode (recommended)**
      → Calories as the only hero. Nutrients fold into a one-line summary.
        Weight and training move below the fold.
      → You get: visual impact, breathing room
      → Tradeoff: user scrolls more

      **B. Keep density**
      → All sections stay, but with stronger size hierarchy.
      → You get: all data visible
      → Tradeoff: limited visual ceiling

      A or B?

User: A

AI:   Good. For the meal tracking empty state, I have two ideas:

      **A. "Waiting plate" (recommended)**
        Minimal line-art plate with cutlery, purple brand tint,
        small + in center. Caption: "What did you eat today?"

      **B. "Breathing light"**
        Abstract pulsing glow in the card center. Most restrained,
        most on-brand, but most abstract.

      I'd go A — it has immediate recognition (plate = food)
      and the copy is warmer than "No data."

      Which one?

User: A

AI:   Here's the text-to-image prompt for the plate illustration:

      [generates prompt with brand style base + negative prompt]

      Two variants:
      - Restrained: just the plate outline, monochrome purple
      - Expressive: plate with a tiny sparkle on the + sign

      Pick one, or I'll go with restrained.
```

---

## Philosophy / 设计哲学

> **Not "does this follow the spec?" but "is this beautiful — why — and how to make it more beautiful."**
>
> **不是"这符合规范吗"，而是"这好看吗——为什么好看——怎么让它更好看。"**

Design is not spec compliance. Specs prevent mistakes; they don't create beauty. Beauty comes from:

1. **Knowing what to remove** (subtraction over addition)
2. **Making the invisible visible** (emotion through visuals, not words)
3. **Restraint as luxury** (Apple's "just enough")
4. **A quiet companion, not a loud mascot** (Duolingo's warmth without noise)

设计不是规范合规。规范防止犯错，但不创造美。美来自于：

1. **知道去掉什么**（减法优于加法）
2. **让看不见的变得看得见**（用视觉传达情绪，而非文字）
3. **克制即奢侈**（Apple 的"刚好够"）
4. **安静的陪伴者，不是聒噪的吉祥物**（Duolingo 的温暖感，去掉噪音）

---

## License

MIT
