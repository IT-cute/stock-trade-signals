# stock-trade-signals

基于个人《股市-买卖信号（建仓-洗盘-拉升-出货）》手册编码而成的 WorkBuddy 技能（Skill），把一份实战交易手册变成可执行的交易系统。

> 适用市场：A 股 / 港股。仅供学习、复盘与辅助研判，不构成投资建议。

---

## 功能概览

- **大势 / 板块判断**：市场强弱、板块轮动、量能验证
- **三周期选股**：月线 → 周线 → 日线 → 分时 的逐级共振
- **技术工具**：均线系统、布林线、波浪、量能、主力控盘
- **洗盘上车**：有序缩量、极阴次阳、刹车 / 换挡
- **卖出信号**：高位高量阴 / 阳、放量滞涨、背驰、压力位、破 60 日线
- **买入信号**：小阳建仓、缠论三类买点、MACD 背驰 / 回抽 0 轴
- **妖股筛选**与离场纪律
- **仓位管理与止损规则**

---

## 目录结构

```
stock-trade-signals/
├── SKILL.md                       # 技能主文件（规则与执行流程）
├── references/
│   └── handbook_patterns.md      # 手册图表形态速查表
├── LICENSE                        # MIT
└── README.md                      # 本文件
```

---

## 安装

### 方式一：克隆到技能目录（推荐，便于更新）

```bash
# 用户级（所有项目通用，推荐）
git clone https://github.com/IT-cute/stock-trade-signals.git \
  ~/.workbuddy/skills/stock-trade-signals

# 或项目级（仅当前项目生效）
git clone https://github.com/IT-cute/stock-trade-signals.git \
  <你的项目>/.workbuddy/skills/stock-trade-signals
```

克隆后重启 / 刷新 WorkBuddy 会话即可加载。

### 方式二：手动拷贝目录

1. 下载仓库 ZIP（GitHub 页面 → Code → Download ZIP）并解压
2. 把 `stock-trade-signals/` 整个目录复制到：
   - 用户级：`~/.workbuddy/skills/stock-trade-signals/`
   - 项目级：`<你的项目>/.workbuddy/skills/stock-trade-signals/`
3. 重启 / 刷新会话

### 方式三：安装 .skill 包（分享 / 备份用）

仓库根目录也可打包为 `stock-trade-signals.skill`：

```bash
cd ~/.workbuddy/skills
zip -r stock-trade-signals.skill stock-trade-signals -x '*.DS_Store'
```

通过 WorkBuddy 的技能安装入口导入该 `.skill` 文件即可。

---

## 验证安装

重启会话后，在可用技能列表中应能看到 `stock-trade-signals`。也可直接对它说话测试，例如：

> 帮我按买卖手册看看 XX 股票现在处于建仓、洗盘还是拉升阶段。

---

## 触发词

股市买卖、买卖信号、建仓、洗盘、拉升、出货、背驰、背离、三周期选股、小阳建仓、高位放量、高位高量阴 / 阳、选妖股、抛股原则、主力控盘、MACD、极阴次阳、刹车、三元联动、520 买入法、缠通套利。

---

## 使用方式

1. 提到上述触发词，或直接要求「按买卖手册分析某只股票 / 板块」。
2. 技能会按 SKILL.md 中的流程：先判大势与板块，再做三周期选股，最后给买卖点与仓位建议。
3. 配合已连接的行情数据源（如腾讯自选股 westock-mcp）可拉取真实 K 线 / 指标做判断。

---

## 更新

```bash
cd ~/.workbuddy/skills/stock-trade-signals
git pull
```

---

## 卸载

删除对应目录即可：

```bash
rm -rf ~/.workbuddy/skills/stock-trade-signals
```

---

## 与其他股票技能的说明

用户已安装有多个股票类技能（trend-trading、chan-theory、dow-theory、gann-stock-selection、candlestick-charting、mi-stock-selection、integrated-stock-analysis 等）。本技能侧重**个人手册的建仓-洗盘-拉升-出货实战纪律**，与其余技能在部分概念上有重叠。如需明确各技能职责边界，可让助手做一次梳理。

---

## 免责声明

本技能为个人交易手册的数字化，仅供学习与复盘使用，**不构成任何投资建议**。据此操作风险自负。
