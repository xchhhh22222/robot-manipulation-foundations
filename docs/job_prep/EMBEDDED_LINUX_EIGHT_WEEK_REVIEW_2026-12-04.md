# 2026-12-04｜嵌入式Linux转向八周复盘（证据审计）
范围：10/11转向确认至12/04约八周；仅审阅GitHub记录及公开JD，无本次本机命令执行、学生新作答、投递或实验。决策为建议，不修改已批准教学路线、课时、项目启动权限或提醒。

## 真实进展与边界
- 十月Linux C++：10/16 [严格解析课堂](https://github.com/xchhhh22222/linux-career-knowledge/blob/main/records/sessions/2026-10-16_CPP_C01-01_RAW_PARSER.md)有用户g++17编译命令及合法/尾随字符/溢出三次运行输出；10/19位掩码、10/20数组安全访问、10/21位字段、10/22生命周期有历史课堂运行记录和不同程度提示。10/30 [日志模块](https://github.com/xchhhh22222/linux-career-knowledge/blob/main/records/sessions/2026-10-30_CPP_SAMPLE_LOG_MODULE_OWNERSHIP.md)有ofstream正常写入、cat读取及打开失败exit_code=1；恢复正常路径最终运行、flush/good最终源码未核。gdb单步概念有提示后答题记录，不等同独立调试。
- 十一月至12/03：技术权威为[现行交接](https://github.com/xchhhh22222/qiuzhi-guihua/blob/main/docs/maintenance/NEXT_CHAT_HANDOFF.md)（本次main文件blob 56dce22fd80339225b2256c47c8de7bb25362fd6）与[W49实际记录](https://github.com/xchhhh22222/qiuzhi-guihua/blob/main/weekly/2026-W49.md)（blob 4d8d2aebd8af5df076c474d60981444abdadb80c）。STM32 UART心跳、命令正常/超长/恢复、DMA→USART1、I2C EEPROM三字节读写恢复、ADC读数、PWM、Keil启动观察及FreeRTOS双任务/Queue均有相应课堂或板级证据，独立迁移和完整源码/下载收据依原记录保留限制。12/03 K1 ISR通知为代码初稿及0秒Build文本，完整Rebuild/RUN/TRANSFER未核；SPI真板擦写恢复未验。STM32 Cortex-M固件构建运行不等于ARM Linux交叉编译或Linux驱动。
- Linux POSIX文件IO/短读/PTY协议收发、pthread/IPC/Socket、超时重连、gdb独立故障定位、QEMU或ARM Linux用户态部署、完整网关及两个底层项目：本次未查到独立运行验收证据，保持NOT_VERIFIED；题库数量不是独立算法或面试成绩。完整算法及Voice轮数NOT_MEASURED，11/30语音目标为自愿参考，系统面经/手撕依现行三月节点，不新增任务。
- 公考以V2.3为准，[12/02日报](daily/2026-12-02_XINGCE.md)为此次核到的最新日报，12/03与12/04日期文件未读到。6/6言语首答正确但多数未附独立理由；申论A Day5无具体提示提取三类六项正确、独立成稿发生数据/程度失真，连续不同材料完整独立达标仍0。29讲有局部接触，不是完整覆盖率/整卷通过；事业单位独立综应/真实报考结果仍待验证。工作日09—11预算、BFS→DFS、12/18覆盖检查及1月整卷原节点不变；无周末补课。
- 科研仍有独立领域仓库的持续研究记录，本轮只阅归档，未重跑或核对本机原始数据，不复制私有研究实验内容到公开求职文档。旧ROS2交接仍历史快照，不推断最新本机状态或毕业已达标。

## 招聘核验（12/04）
- [11/29面经及JD第七批](https://github.com/xchhhh22222/mianjing/blob/983ea90f31992571905c8b0b1f2efcbdb5abf13e/weekly/2026-11-29_batch7.md)：样本累计72条JD、100篇面经/246题键，新增9条皆2027届；不是全国普查。仅完整明确2028样本JD044。
- 大漠大官方 https://www.dmduav.com/index.php/job/info170.html ：28届实习转正，深圳，计算机等相关本科及以上，Linux/RTOS平台及调试、BSP自动化、ROS2接口和HIL测试职责；不是纯应用研发，具体编码比例、学校筛选、085404认可、薪酬和部门工时未知；不改变用户现行不投日常实习约束。
- 联影医疗上海J19720 https://www.nowcoder.com/jobs/detail/459957 ：2027届硕士，明确计算机技术等，嵌入式应用/驱动及系统集成，薪资面议，工时未知；盛科通信 https://jy.slu.edu.cn/2026/0910/c556a58468/page.htm ：2027届苏州软件岗，芯片接口驱动、Linux C/C++及支持，工时/薪资/学校门槛未知。仅技能参照，不是2028可投。工业设备、通信、医疗平台继续筛全国，以岗位实质而非名称为准。本人投递、面试、offer、工资、部门工时NOT_MEASURED；常态20:00后下班/频繁周末加班/纯驻场交付默认不推荐。
- 2027国考公告 https://shanghai.chinatax.gov.cn/tax/xxgk/rsxx/202610/t481763.html 明确在读非应届不能报考。2028实际专业目录/资格由未来公告确定。

## 决策与工期风险
有持续动手证据，支持保留嵌入式主线；兴趣是持续投入的间接证据而非满意度量表；尚不足以证明Linux应用就业能力，不与未测Java方案做录用率比较。现行[路线](https://github.com/xchhhh22222/qiuzhi-guihua/blob/main/docs/野火F407学习路线.md)估计LoongArch64 FreeRTOS完整75–125h、AArch64 Bootloader 90–140h、附着Linux补充36–56h，合计201–321h，未含剩余基础及不确定性；不能承诺3/31或6/30完成。若3月起项目/课程上限8h/周、之前9–10h/周，12/04至6/30粗算约250有效小时的计划容量（非实测）；两大项目与Linux补充上限明显超过容量。两周用现有记录复核实际工时、范围及应用证据，建议优先就业所需的可复现小闭环，不新增第三个大项目；是否调整既定项目顺序需用户决定。

下阶段建议（只在工作日、现有时间内）：1. 依现行下一课先核ISR初始化/优先级/任务句柄与完整Rebuild，实测按键唤醒LED并记录；2. 在既有项目排期中核一次Linux应用能力缺口与预算，建议优先附着式串口日志解析→Linux短读/EOF/超时→有界队列/本地IPC，后续补Socket；实际启动仍需遵守既有授权；3. 公考继续BFS未覆盖子点和申论A独立保真成稿，在现有科研时间核对独立研究验收与毕业边界，不叠加任务。周末本次不派课。原2027-03-31、06-30和7月招聘检查点不改。无新学生实答，LEARNING_STATE/复习队列成绩不改。
