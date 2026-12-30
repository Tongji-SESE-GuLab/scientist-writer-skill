# scientist-writer-skill

面向化学、材料科学、晶体学与分子模拟的英文论文写作 Skill。可以从研究笔记起草摘要和引言，也可以拿现有稿件逐段修改论证、信息顺序和英文表达。

[英文写作指南](SKILL.md) · [30 组句子改写](references/sentence-edits.md) · [6 组段落示例](references/argument-examples.md)

## 一段论文怎样改

下面是一组教学数据。两种材料在不同湿度下的表现发生了反转。

> At 30% relative humidity, the functionalized solid retained 92% of its dry working capacity and the parent retained 74%. At 80% relative humidity, retention fell to 49% for the functionalized solid and 61% for the parent. The ranking reversed as humidity increased.

第一句把条件放在比较之前，第二句保持相同的材料顺序。最后一句点出会改变材料选择的发现。每个百分数都对应各自材料的干态工作容量。

## 安装与调用

在 macOS 或 Linux 上安装到 Codex 的个人技能目录。

```sh
git clone https://github.com/Tongji-SESE-GuLab/scientist-writer-skill.git "$HOME/.codex/skills/scientist-writer-skill"
```

也可[下载 ZIP](https://github.com/Tongji-SESE-GuLab/scientist-writer-skill/archive/refs/heads/main.zip)，解压后将包含 `SKILL.md` 和 `references/` 的目录命名为 `scientist-writer-skill`，放入客户端的技能目录。重新加载技能后，在对话中输入下面任一请求，并附上材料。

```text
用 $scientist-writer-skill 根据这组实验和对照起草英文 Abstract 和 Introduction。
摘要突出改变判断的发现，引言解释现有方法为什么难以作出这个判断。
```

```text
用 $scientist-writer-skill 深入修改这段 Results and Discussion。
保留作者的核心解释、全部实验条件、数值和引文归属，直接交付英文正文。
```

## 写作取向

* **把科学问题写具体。** 例如，晶体结构精修中的残差下降，可能伴随配位原子身份改变。把这个化学后果写清楚，读者就知道为什么还需要独立判据。
* **让证据次序对应机制。** 当低负载和高负载下的物理过程不同，分别交代两个区间的关键步骤，再按同一顺序给出各自的比较和指标。
* **严禁防御性写作。** 正文不写自辩、回退和划界式声明。保留真实反例、测量条件和不确定度，直接说清它们如何改变结论。
* **论文正文不用长破折号。** 用从句、括号或独立句组织信息，保留 single-crystal、host–guest、10–40% 和 −5 °C 的规范符号。

## English

An Agent Skill for drafting and revising research manuscripts in chemistry, materials science, crystallography and molecular simulation. The [writing guide](SKILL.md) covers scientific framing, the order of evidence, sentence craft and revision. The two example collections use hypothetical data to illustrate editorial choices.

```text
Use $scientist-writer-skill to rewrite the attached abstract.
Keep the measured quantities, baselines and uncertainty intact.
Make the scientific decision behind the comparison clear.
```
