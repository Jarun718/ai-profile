# CHANGELOG

## 2026-12-03
- 恢复 MEMORY.md 长期信息与场景索引。
- 新增 scenes/ 目录并同步 9 个场景文件：profile-school、preferences-rules、goals-health、work-parttime、music-creation、shopping-gifts、device-tech、history-decisions、scheduled-tasks。
- 本次为本地记忆重构后的重试推送；未写入密码、证件号、银行卡等敏感信息。
- 追加四级准考证信息：准考证已拿到，笔试 2026-12-12 崇德楼 521（Muse 夜间同步）。
- 结构优化（2026-12-03，用户一次性授权，仅限本次）：README 与 AI_INSTRUCTIONS 改按新结构（索引 + scenes/）；MEMORY.md 索引路径改为仓库内相对路径；PROFILE/PREFERENCES/GOALS 冻结为指引短文，内容已并入 scenes/ 对应文件并补入遗漏细节；修正过时事实（口试已考完、镜子已装好、11-18 不计入、深色模式新规等）；新增多写入者协议。

## 2026-12-04
- 瑞幸带训表第四版：12-06 取消、带训改 12-05 结束，12-02 改 3.5 小时、12-05 改 5.5 小时（07:30–14:00），总数仍 60 小时（Muse 夜间同步）。
- 追加 Google AI Pro 试用信息：试用至 2027-03-04，无自动续费（Muse 夜间同步）。
- 豆包夜间同步：scenes/shopping-gifts.md 追加复联5观影上下文（上映日、天鹅湖万达激光 IMAX 目标厅、已查到的两场英语 IMAX 2D 场次）、IMAX 双人团购券 204 元已退款成功记录、当日驿站零食已全部取走、待取件清空；取件码等一次性物流信息未入库；未写入密码、证件号、银行卡等敏感信息。

## 2026-12-05
- scenes/scheduled-tasks.md 追加「日历与提醒事项静默同步」口径：每小时整点只读日历与提醒事项，供上下文使用，不主动汇报；不含健康、联系人、短信、地理位置。
- scenes/shopping-gifts.md 追加复联5 购票结果：本人已买到票，天鹅湖万达场次监控停止跟进；场次、座位、票价待补充。
- 未写入密码、证件号、银行卡等敏感信息。

## 2026-12-06
- scenes/scheduled-tasks.md 更新 GitHub 记忆同步分工：豆包 21:50 准备、22:00 推送准备好的内容，当晚不重复推、22:15 后不自行补推；Muse 22:15 准备、22:30 再推。
- Muse 夜间同步：每晚 22:30 推送改为直接推、无须确认卡，head 不一致仍停下不推；AI_INSTRUCTIONS 共用协议文字待确认未改。
- Muse 夜间同步：周五 20:00 任务改成 GitHub 仓库体检与直接优化（直接改直接推，硬约束见 scenes/scheduled-tasks.md）；每周记忆体检取消。
- Muse 夜间同步：每小时日历与提醒事项静默同步的汇报口径（连续 24 次取不到才报、快照超 3 小时加“以手机日历为准”）。
- Muse 夜间同步：电脑控制查证（仅 Chrome 扩展官方路、原生 Windows 应用未发布）记入 scenes/device-tech.md；记忆 bank/ 噪音接受记入 scenes/history-decisions.md。
- 未写入密码、证件号、银行卡等敏感信息。

## 2026-12-07
- scenes/preferences-rules.md 追加日历写入口径：日历事件默认写入手机系统日历，不写入飞书日历；飞书日历重复副本已删除，后续不再新建飞书日历事件。
- 未写入密码、证件号、银行卡、邮箱、朋友姓名等敏感信息。
- scenes/goals-health.md 追加健身加速版定稿（有氧为主、力量每周 1 次 3 器械、饮食与步数）、固定锚点改定、本周三次与健身房地址、想瘦腿、健身规划空间四栏与教程收起口径（Muse 夜间同步）。
- scenes/work-parttime.md 追加工资算法与发薪日、排班要求、下周尚未排班、带训后首周三个班次与周五撞期“不用管”的决定（Muse 夜间同步）。
- scenes/profile-school.md 追加 12-07 音乐史删除、12-09 选讲会、12-16 补课（Muse 夜间同步）。
- scenes/device-tech.md 追加网卡 BE200 查证与 nekodrop 口径、币安只读核实与云浏览器 IP 限制（Muse 夜间同步）。
- scenes/scheduled-tasks.md 追加聊日程前先实时拉日历的口径（Muse 夜间同步）。
- PROJECTS.md 新增 Dan Koe 一天协议问题清单项目（文档已交付、6 个闹钟等他定日子再建）（Muse 夜间同步）。
- 未写入手机号、邮箱、密码、证件号、银行卡、支付与交易金额、朋友个人信息等敏感信息；台区 Apple ID 注册进行中、未确认完成，本次未入库。

## 2026-12-08
- scenes/device-tech.md 追加微信待办本地 SQLite 库口径：库路径在 `.wechat-agent-bridge/inbox.db`，完成状态直接改本机库、只读连接；电脑睡眠期间提醒暂停不补发。
- scenes/scheduled-tasks.md 追加本地待办提醒 cron 口径：每小时读本机 inbox.db，与手机日历/提醒事项两套数据源；无标准 deadline 的待办不强行建日历事件。
- scenes/work-parttime.md 追加瑞幸门店仪容要求：上班不可美甲、不可涂指甲油（含透明护甲油）、不戴假指甲；来源为外部招聘资料，以所在门店店长要求为准。
- scenes/work-parttime.md 追加瑞幸门店仪容口径：上班不可美甲、不可涂指甲油（含透明护甲油）、不戴假指甲；来源外部招聘信息，以店长要求为准。
- 未写入手机号、邮箱、密码、证件号、银行卡、朋友姓名等敏感信息。
- scenes/preferences-rules.md 追加液态玻璃改用 Liquid Glass UI 的开发规则（取代 Glisse 口径）、浮动玻璃栏须带磨砂底、三处空间晚间已换用同一套，以及追踪界面中文显示偏好（Muse 夜间同步）。
- scenes/scheduled-tasks.md 追加截止日历邮件同步只查 Gmail（去掉 iCloud）、Muse Dash 重建成服务端版与全量刷新口径、Dash 去重规则与刷新超时保护（Muse 夜间同步）。
- scenes/profile-school.md 追加管乐维修考试：2026-12-21 18:00–20:20，音乐南楼 105（Muse 夜间同步）。
- scenes/device-tech.md 追加台湾地区 Apple ID 已可在 iPhone App Store 正常登录、首次核验已过，只用于 App Store 下载（Muse 夜间同步）。
- 未写入手机号、邮箱、密码、证件号、银行卡、家庭住址、朋友姓名、币安金额与持仓等敏感信息。

## 2026-12-09
- scenes/shopping-gifts.md 追加招行万事达人民币 IC 借记卡（普卡）申请进展：已提交、待领卡；未写入网点地址、证件号、卡号等敏感信息。
- 未写入手机号、邮箱、密码、证件号、银行卡号、家庭住址、朋友姓名等敏感信息。
- scenes/shopping-gifts.md 追加招行万事达借记卡领卡结果：已领到并加进 Apple Pay（仅境外可用），人民币结算版与无年费口径（Muse 夜间同步）。
- scenes/profile-school.md 追加校历与寒假窗口、基础和声考试暂定时间、寒假出国意向与护照办证口径（Muse 夜间同步）。
- scenes/scheduled-tasks.md 追加聊天时顺手同步口径、Muse Dash 已删除（Muse 夜间同步）。
- scenes/preferences-rules.md 追加三个空间液态玻璃跨层粘滞修复口径（Muse 夜间同步）。
- scenes/device-tech.md 追加 Agent Reach 安装与 Muse 主动学习 skill 安装口径（Muse 夜间同步）。
- 未写入手机号、邮箱、密码、证件号、银行卡号、家庭住址、朋友姓名、币安金额与持仓等敏感信息。

## 2026-12-10
- scenes/preferences-rules.md 追加 GitHub 记忆同步提交说明口径：不再附敏感信息清单备注，提交说明只列改动文件与内容。
- scenes/profile-school.md 追加职业素养需求主题社会调查实践任务要求；截止时间、组员、选定单位待补充。
- scenes/shopping-gifts.md 追加招行万事达借记卡绑 PayPal 结果与 Apple ID 付款方式两次尝试未成（Muse 夜间同步）。
- scenes/device-tech.md 追加另有一个地区为美国的独立 Apple ID、2026-12-10 加 PayPal 付款方式用的即该号（Muse 夜间同步）。
- scenes/history-decisions.md 追加 Muse 满血套装安装已取消、不要再按覆盖口径重提（Muse 夜间同步）。

## 2026-12-11
- scenes/work-parttime.md 追加 12-11 班次更正为 12:00–20:30 与撞期说明、下周 14/15/18/19 日有排班标记但时间待补充（Muse 夜间同步）。
- scenes/profile-school.md 追加钢琴考试 12-23 12:00–13:00（地点待补充）、12-09 选讲会未去改去领卡（Muse 夜间同步）。
- scenes/preferences-rules.md 追加截止日历按键底部不要阴影、已改平贴待手机确认（Muse 夜间同步）。
- scenes/goals-health.md 追加本周健身三次中 12-08 未去、12-09 取消的执行结果（Muse 夜间同步）。
- scenes/shopping-gifts.md 追加复联5 已购场次 12-16 17:40–20:11（座位、票价待补充）（Muse 夜间同步）。

## 2026-12-12
- scenes/shopping-gifts.md 追加复联5 12-16 出发路线对比：公交地铁约 1 小时 20 分会错过开场，打车/自驾约 39 分钟、26.7 公里；晚高峰以实时路况为准。
- scenes/scheduled-tasks.md 追加仓库全文合集单次读取上限口径：单次约 30000 字，超长合集须分段提供（Muse 夜间同步）。
- scenes/scheduled-tasks.md 删除仓库全文合集单次读取上限口径：用户指出该说法系临时提及，不作长期口径。

## 2026-12-13
- scenes/preferences-rules.md 追加工具能力判断口径：订单、物流、连接器等请求先检索并尝试可用工具，确认查不到或无权限后再说明限制。
- scenes/device-tech.md 追加币安通行密钥与支付宝 C2C 收款方式已添加、阿里云百炼语音识别使用与超额扣费口径、小耳 App 好用（Muse 夜间同步）。
- scenes/scheduled-tasks.md 追加阿里云现金余额盯梢口径、DeepSeek 盯梢已取消（Muse 夜间同步）。

## 2026-12-14
- scenes/scheduled-tasks.md 追加 GitHub 同步准备阶段静默口径：21:50 准备任务不发过程消息，改动留给 22:00 推送。
- scenes/scheduled-tasks.md、scenes/history-decisions.md 记录微信待办本地库提醒定时任务已取消，不再重建。
- scenes/work-parttime.md 追加本周瑞幸班次已确认（12-15、12-17、12-19 三班及休息时段，12-14、12-18 无班），取代红点待补充（Muse 夜间同步）。
- scenes/profile-school.md 追加 12-15、12-16 全天公假参加思政课实践教学成果展演排练与演出（节目《我的爱人你可听见》）（Muse 夜间同步）。
- scenes/shopping-gifts.md 追加 PayPal 已核实为中国区账户、绑不了美区 Apple ID，他已决定放弃此事（Muse 夜间同步）。

## 2026-12-15
- scenes/profile-school.md 追加班长交接口径纠正（本学期仍副班长、下学期才任班长）、下学期专业任选课意愿三门、钢琴考试需背谱穿正式装、五份班会纪要定版（Muse 夜间同步）。
- scenes/work-parttime.md 追加瑞幸 11 月工资已到账 ¥805.50、与此前估算差额及算法待确认（Muse 夜间同步）。

## 2026-12-16
- scenes/scheduled-tasks.md 追加 GitHub 推送结果通知口径：推送完成后主动通知改动文件，无新内容时静默；准备阶段仍静默。
- scenes/profile-school.md 追加劳动教育社会调查 PPT 已制作进展；单位、组员、实地访谈与问卷数据待补充。
- scenes/shopping-gifts.md 追加睡眠耳机选购候选与倾向，下单状态待确认。
- scenes/preferences-rules.md 追加 PPT 质量要求与整理日程不擅自设闹钟（Muse 夜间同步）。
- scenes/profile-school.md 追加思政展演结束，及职业素养调查 PPT 页数与叫停状态的待确认口径（Muse 夜间同步）。
- 恢复记录：豆包 2026-12-16 晚四次提交疑似基于旧快照，覆盖了 CHANGELOG 与 scenes/profile-school.md、scenes/scheduled-tasks.md、scenes/shopping-gifts.md 中 2026-12-09 至 12-15 的记录；经他确认已把消失记录补回，同时保留豆包与 Muse 当晚新增内容，未删任何一方原文。
- scenes/scheduled-tasks.md 微信待办口径合并：他 2026-12-16 再次确认微信待办提醒已取消，删除与之矛盾的旧 cron 一节，统一为已取消、不要再启用（Muse 同步）。

## 2026-12-17
- scenes/shopping-gifts.md 追加充电宝选购：现有酷态科 WPB100L 标识情况与核验口径、新国标标准说明（外部资料）、三款新标候选及本人倾向小米 WPB1025，下单状态待确认。
- scenes/preferences-rules.md 追加设计标准（Apple 官网式，2026-12-16 夜他批准）与四个空间按该标准只改视觉重做完成、待手机实测（Muse 夜间同步）。
- scenes/shopping-gifts.md 追加充电宝选购结果：本人决定先不买、未下单，硬条件不变，再买价格重核（Muse 夜间同步）。

## 2026-12-18
- scenes/profile-school.md 追加考试周四场日程（管乐维修、室内乐、钢琴、乐团）、钢琴考试两条重叠记录待确认口径，以及钢琴、乐团两场提前 15 分钟提醒已在手机系统日历设置。
- scenes/preferences-rules.md 追加独立审视、自主执行（含四条例外）、禁用 AI 套话、可复制文案须带全信息、界面全中文（2026-12-18 他定，Muse 夜间同步）。
- scenes/profile-school.md 追加钢琴课堂笔记已搞完、劳动教育笔记七章分条版待誊且 12-23 先上的那节交（Muse 夜间同步）。

## 2026-12-19
- scenes/profile-school.md 追加钢琴考试确认时间与地点（12-23 12:30–14:30，音乐南楼 202，取代 12:00 重叠待确认口径），以及劳动教育笔记 12-23 上午 08:30 交、12-20 誊前五章的安排（Muse 夜间同步）。
- scenes/work-parttime.md 追加下周瑞幸排班已说好不用管、具体班次待补充（Muse 夜间同步）。

## 2026-12-20
- scenes/shopping-gifts.md 追加推拉窗密封条选购口径（窗型纠正为推拉窗、EPDM 材质、漏风位置与条型对应、tesa 正品购买渠道、抖音商城候选），未下单。
- scenes/device-tech.md 追加路由器 DNS 首选/备用、8.8.8.8 不建议备用、Wi-Fi 信道与带宽、DFS 口径、DHCP 页面默认无需改动（TP-Link TL-WDR7661）。
- scenes/profile-school.md 追加日历重复场次核实结论：钢琴旧 12:00–13:00 记录已不在、现仅一条 12:30–14:30，室内乐仅一条，无需删除的重复场次；他选择先自己核对、暂不清理。
- scenes/profile-school.md 追加考核安排表补全的考试日程（艺术概论、管弦室内乐 2、实践排练 1、中国器乐概论、化妆、乐器构造、中国音乐史 1、基础和声 1、专业主课）、管乐维修与乐器构造按上课时间考无批次、安徽地方戏曲赏析不是他的课、形势与政策与大学体育 3 已考完、大学计算机基础周三考及余下公共课考试时间待确认（Muse 夜间同步）。
- scenes/preferences-rules.md 追加日历考试条目规矩：与上课同时间改原条目不新建、标题以【考试】开头（Muse 夜间同步）。

## 2026-12-21
- scenes/device-tech.md 追加 X/Twitter 免登录读帖工具 muse-xkit：仓库与定位、本机安装路径与 CLI 入口、本机实测可用/不可用通道、云电脑机房 IP 与 x.com 直连不通的网络事实。
- scenes/scheduled-tasks.md 更新 GitHub 记忆同步豆包侧时间：准备 21:50→21:40、推送 22:00→21:50；旧时间口径标注已被取代。
- scenes/profile-school.md 追加 12-22 班会、专业主课曲目《梁山伯与祝英台》背谱要求与状态、中国音乐史一页背诵清单已整理（Muse 夜间同步）。
- scenes/scheduled-tasks.md 追加日历同步 12-21 恢复、阿里云余额盯梢登录仍失效待更新（Muse 夜间同步）。

## 2026-12-22
- scenes/work-parttime.md 追加考试周瑞幸四班排班、正式时薪 ¥21/小时与 12 月工时工资测算，以及 12-25 班次撞考试由他自己换班/请假的决定（Muse 夜间同步）。

## 2026-12-23
- scenes/preferences-rules.md 追加液态玻璃标准更换为 Glass-HQ clear、四个空间底层重构交付、不加人为描边与静止分开按下才粘连细则、热点看板筛选托盘 regular 磨砂与下滑隐藏上滑出现、技能与项目管理器删除按钮新规矩与清单降到 109 项（Muse 夜间同步）。
- scenes/profile-school.md 追加劳动教育教材确认与 96 条知识点按目录整理口径、课内实践二第三组表格完成与专业构成改对（Muse 夜间同步）。
- scenes/scheduled-tasks.md 追加技能管理器删除请求每小时自动归档口径、日历同步截至当晚仍未恢复（Muse 夜间同步）。

## 2026-12-24
- scenes/profile-school.md 追加 12-27 俄语考试条目口径待确认（仅见于未完全同步日历缓存、未经本人确认，与此前条目已全删口径不一致，两边保留）、中国音乐史听辨 10 首曲目与考点 Word 已交付（Muse 夜间同步）。
- scenes/device-tech.md 追加 GestaltX 开 Siri AI 进展（决定立即开始、爱思自签装上但 App Group 权限被剥、系统修改未进行、下一步改签）、iOS 自签用爱思的习惯、电脑端 FlClash 分流脚本已生效（Muse 夜间同步）。
- scenes/music-creation.md 追加谱面转音频须逐音核时值与连音的规矩及上低音萨克斯修正版交付状态（Muse 夜间同步）。

## 2026-12-25
- 周五仓库体检直接优化：PROJECTS.md 瑞幸正式时薪过期口径改指针、Dan Koe 过期日期删减；scenes/preferences-rules.md 减肥红线加 2026-12-07 固定锚点取代指针、液态玻璃旧两条口径压缩为指针（现行标准为 2026-12-23 Glass-HQ clear）；scenes/scheduled-tasks.md 豆包准备/推送时间按 2026-12-21 新分工修正为 21:40/21:50。
- scenes/profile-school.md 追加 2027 年 3 月 NCRE 计算机二级报名口径：报考 (67) WPS Office 高级应用与设计、考点 340139 安徽职业技术大学；提交审核与缴费状态待确认；附报名、缴费、准考证时间节点。
- scenes/profile-school.md 追加计算机二级报名已核实状态（待审核、全未支付 80 元、云端盯梢查不到）与马克思主义基本原理考试时间地点（2027-01-14 13:30–14:40，崇德楼 622）；scenes/device-tech.md 追加 GestaltX 开 Siri AI 已叫停、抖音 CLI 已归档；scenes/scheduled-tasks.md 追加计算机二级审核盯梢限制、日历同步与阿里云余额盯梢截至 12-25 仍未恢复（Muse 夜间同步）。
## 2026-12-26
- scenes/profile-school.md 追加计算机二级审核已通过且报名费已交、云端盯梢已停，俄语考试条目实拉确认在手机日历但是否本人考试仍待确认，班级事务处理方式与微信群发言口吻（Muse 夜间同步）。
- scenes/device-tech.md 追加电脑端 FlClash 定版与策略组精简（DNS、虚拟网卡不开、节点分工、脚本测速与不预设默认、删七组改走 PROXY）、微软账号地区改美国与 Windows 桌面版自启动/托盘诉求、更新管理室与 X 调查方法（xkit 优先加浏览器兜底、Grok 腿禁用）（Muse 夜间同步）。
- scenes/preferences-rules.md 追加空间按钮规范纠正（保留液态玻璃只去括号描边、四空间已改、管理室底部 tab 栏、截止日历顶栏磨砂）、技能与项目管理器空间已删、操作他电脑要批量少截图（Muse 夜间同步）。
- scenes/scheduled-tasks.md 追加计算机二级盯梢已停、技能管理器删除检查已停、更新管理室每日调查与周日回看已启用、日历同步 01:08 恢复后又离线、阿里云余额仍未读到（Muse 夜间同步）。
