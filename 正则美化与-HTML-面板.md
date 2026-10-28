# 正则美化与 HTML 面板

人物卡中的受支持正则可以处理内容，并将 HTML 展示为正文面板。

[![左侧游玩历史，中间玩家行动与本地模拟正文，右侧酒馆状态中的灯塔镇 MVU 状态栏](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/play.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/play.jpg)

**游玩界面** · 左侧继续游戏，中间阅读正文和输入行动，右侧查看状态。正文由本地模拟服务提供，状态栏是人物卡自带的只读面板，不代表模型质量。

原创公开样例 · 灯塔小镇（CC0） · 2026-10-10 · DSH 0.1.5-rc.2 / DSH Tavern 2.5.0 · 49ff11b

[![查看正则与扩展资源：展开“扩展内容”中的正则可以阅读查找正则和替换内容，并列出 MVU 相关资源；这里是只读检查，不执行卡内脚本。](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/card-extensions.jpg)](https://raw.githubusercontent.com/wiki/flizzywine/dsh-tavern/images/card-extensions.jpg)

**查看正则与扩展资源** · 展开“扩展内容”中的正则可以阅读查找正则和替换内容，并列出 MVU 相关资源；这里是只读检查，不执行卡内脚本。

原创公开样例 · 灯塔小镇（CC0） · 2026-10-10 · DSH 0.1.5-rc.2 / DSH Tavern 2.5.0 · 49ff11b

<a id="d08--section-1"></a>

## 在哪里

自动：人物卡消息展示

<a id="d08--section-2"></a>

## 怎样参与游玩

1. 导入带有正则或前端美化资源的人物卡。
2. 游玩时查看正文的实际展示结果。
3. 需要检查规则时，在人物卡扩展中查看；需要修改时交给 Agent。

<a id="d08--section-3"></a>

## 结果与生效范围

同一段文本可以按卡片规则转换为更适合阅读的展示。

<a id="d08--section-4"></a>

## 注意事项

HTML 展示不等于所有浏览器脚本或酒馆宿主接口都可运行；应按具体卡片依赖判断。

<a id="d08--section-5"></a>

## 相关说明

- [查看正则、脚本和扩展数据](https://github.com/flizzywine/dsh-tavern/wiki/%E6%9F%A5%E7%9C%8B%E6%AD%A3%E5%88%99%E3%80%81%E8%84%9A%E6%9C%AC%E5%92%8C%E6%89%A9%E5%B1%95%E6%95%B0%E6%8D%AE)
- [Tavern Helper 与卡内脚本支持范围](https://github.com/flizzywine/dsh-tavern/wiki/Tavern-Helper-%E4%B8%8E%E5%8D%A1%E5%86%85%E8%84%9A%E6%9C%AC%E6%94%AF%E6%8C%81%E8%8C%83%E5%9B%B4)
- [把游玩问题交给 Agent 调试](https://github.com/flizzywine/dsh-tavern/wiki/%E6%8A%8A%E6%B8%B8%E7%8E%A9%E9%97%AE%E9%A2%98%E4%BA%A4%E7%BB%99-Agent-%E8%B0%83%E8%AF%95)
