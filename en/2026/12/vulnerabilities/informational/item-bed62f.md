# 英特尔多代酷睿处理器新增超线程勘误，影响范围与安全影响仍待明确

![英特尔多代酷睿处理器新增超线程勘误，影响范围与安全影响仍待明确](item-bed62f.png)

英特尔披露了一项影响第12、13、14代酷睿处理器以及部分 Intel Core Ultra 产品的超线程勘误。在特定微架构条件下，同一物理核心上的一个逻辑线程可能因另一线程执行高延迟指令而出现指令执行延迟，进而导致系统软件行为异常。英特尔将该问题标记为“无修复计划”，但表示未来可能通过 BIOS 微码更新缓解。目前没有 CVE、公开利用代码、实际攻击活动或可量化的安全影响，因此其真实风险应评为信息级，主要关注稳定性与潜在副作用。

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=item-bed62f)

#Intel #HyperThreadingErratum #HardwareSecurity #ProcessorSecurity