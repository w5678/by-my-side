# 角色 Stories 模板

为每个角色保存一份 YAML，用于整理人物设定、采集资料和生成剧情。下面用《末班列车的失踪行李》中的原创角色周砚示范。复制代码块即可作为新角色的起点。

- `events` 记录人物经历中的转折。写清楚发生前后的性格、目标、关系或生活处境变化，以及这段经历怎样影响主线里的选择。
- `sources` 存网页链接和采集时间，`evidence` 用来源 ID 和段落位置指向证据。区分原文明示、根据行为推断和来源冲突。
- `voice.references` 存语音资料和说话方式的观察，`voice.replies` 存原创回答。`emoji` 按情境记录表情包和备用表情符号。
- `stories` 存创作结果，用事件和性格条目的 ID 标出写作依据。

## YAML 示例

```yaml
# 每个角色一份文件。复制后替换样例内容，保留字段结构。
# 跨文件引用用稳定 ID。同一世界线内的同一事件沿用同一 ID。
schema_version: 1
character_id: char.last-train.zhou-yan
names:
  zh-CN: 周砚
  en: Zhou Yan
aliases:
  - name: 周列车长
    type: 称呼

world:
  id: world.last-train
  title: 末班列车的失踪行李
  continuity: original
  setting: 一列只有六站的末班列车。停电结束后，车尾多出一只贴着双层标签的箱子。
  evidence:
    - source_id: source.last-train.original
      locator: null

profile:
  role: 末班列车的列车长
  affiliations:
    - 夜班乘务组
  summary: 熟悉整条线路，遇到异常会先查验记录。这趟末班车是他离职前的最后一班。
  evidence:
    - source_id: source.last-train.original
      locator: null

voice:
  language: zh-CN
  style: 声音偏低，语速平稳。紧张时句子更短，先说结论。
  # 外部语音资料。source_id 指向下方 sources，网页 URL 和采集时间记在来源里。
  references: []
  # - source_id: source.example
  #   locator: 配音展示 > 初次见面
  #   language: zh-CN
  #   context: 首次见到玩家
  #   line_summary: 用一句反问开场，接着介绍自己的身份。
  #   writing_notes: 开场有登台感，适合参考对话节奏。
  #   delivery_notes: null  # 听过音频后再记语速、重音、停顿和情绪
  #   audio_url: null  # 有公开可引用的音频链接时填写
  # replies 保存供本角色使用的原创语音台词。
  replies:
    - context: 玩家想在查清之前搬走箱子
      text: 「箱子先留在原地。我去核对交接单。」
      audio_url: null  # 有录音或生成语音后填链接

emoji:
  - context: 发现记录有疑点
    label: 皱眉翻值班簿
    symbol: '🧐'
    sticker_url: null  # 有图片或动图后填链接，留空时可用 symbol
  - context: 查清误会后松一口气
    label: 合上值班簿，长舒一口气
    symbol: '😮‍💨'
    sticker_url: null

personality:
  - id: trait.last-train.zhou-yan.cautious
    trait: 谨慎
    description: 面对反常线索，他会先核对值班记录和交接签名。
    status: inferred  # stated 原文明示，inferred 据行为推断，disputed 来源冲突
    evidence_event_ids:
      - event.last-train.suspension
    evidence:
      - source_id: source.last-train.original
        locator: null

# events 收录改变人物性格、目标、关系或生活处境的经历。
# before / after 只填有依据的信息。某方面未知或没有明确变化，可以填 null。
events:
  - id: event.last-train.suspension
    title: 因一次行李交接失误被停职
    when: 主线开始前三年  # 故事内时间，可用相对时间，未知填 null
    order: 10  # 同一世界线内的排序，未知填 null
    summary: 周砚按同事的口头确认接收了一批行李。事后少了一件，因为交接单缺签名，他承担了责任。
    before:
      mindset: 觉得熟悉的同事口头确认过就行。
      life_state: 担任列车长，正在准备参与线路主管竞聘。
    after:
      mindset: 对未经记录的承诺格外谨慎，怕有人再次因为说不清楚而背责。
      life_state: 停职三个月，错过竞聘。复职后继续带夜班。
    plot_relevance: 双层标签的箱子也没有交接签名。周砚坚持先查清记录，以免值夜班的同事又被当成责任人。
    status: stated
    visibility: public  # public 玩家可见，dm_only 仅主持人可见
    evidence:
      - source_id: source.last-train.original
        locator: null
  - id: event.last-train.repair-van
    title: 终于攒够买二手面包车的钱
    when: 主线开始前一周
    order: 20
    participants:
      - character_id: char.last-train.lin-zhi
        role: 未来合伙人
    summary: 周砚凑齐车款付了定金，和林栀约好等他跑完最后一班，就用这辆车做上门维修。
    before:
      mindset: 想离开夜班，但一直担心换工作后收入不稳。
      life_state: 靠夜班工资攒钱，上门维修还停留在计划里。
    after:
      mindset: 有了一个愿意为之冒险的具体目标，也更看重自己对林栀的承诺。
      life_state: 已办好离职手续，和林栀从同事变成了准合伙人。
    plot_relevance: 他原本打算到终点就交班，第二天和林栀去提车。箱子的出现让他必须决定是否留下追查，推迟两人的开业安排。
    status: stated
    visibility: public
    evidence:
      - source_id: source.last-train.original
        locator: null

relationships:
  - id: relation.last-train.zhou-yan.lin-zhi
    target_character_id: char.last-train.lin-zhi
    target_name: 林栀
    type: 同事、准合伙人
    direction: mutual  # outgoing 从本角色指向对方，mutual 双向
    description: 林栀与周砚同在夜班乘务组。周砚凑齐车款后，两人约定合做上门维修。
    related_event_ids:
      - event.last-train.repair-van
    status: stated
    visibility: public
    evidence:
      - source_id: source.last-train.original
        locator: null

sources:
  - id: source.last-train.original
    type: original  # 网页来源可用 official、secondary 或 community
    title: 末班列车的失踪行李（本模板原创样例）
    publisher: null
    url: null  # 网页来源填原始页面 URL
    published_at: null  # 网页发布日期用带引号的 ISO 日期字符串
    retrieved_at: null  # 抓取时间用带引号的 ISO 时间字符串

# stories 保存创作结果。爬虫可以先留空为 []。
# 写作时引用已知事件和性格。生成文本不作为后续采集的事实来源。
stories:
  - id: story.last-train.zhou-yan.unsigned-label
    title: 没有签名的标签
    status: generated
    visibility: public
    basis_event_ids:
      - event.last-train.suspension
      - event.last-train.repair-van
    basis_trait_ids:
      - trait.last-train.zhou-yan.cautious
    text: |
      周砚看了一眼手机。明早九点，林栀约他在二手车行门口碰头。
      他本来只要再签最后一张交接单，就能下班。可箱子的签名栏空着，
      和三年前那张一模一样。他把手机递给林栀：「帮我问问，车能不能晚一天提？」
```
