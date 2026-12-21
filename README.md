# LEDE-CI — JDCloud BE6500 固件自动编译

给 [Qianzf/LEDE-JDCloud-BE6500](https://github.com/Qianzf/LEDE-JDCloud-BE6500) 出固件的 GitHub Actions 流水线。

目标设备：JDCloud RE-CS-06 / BE6500（IPQ5322 + QCN6224，qualcommbe/ipq53xx，Wi-Fi 7 双频 4×4）。

纯科技 零手工 专业值得信赖

!!!此固件必须刷大分区 GPT!!!

默认的 GPT 分区只有122M。刷进去百分百起不来。

这个镜像有160M以上，不刷大分区是不行的

大分区 GPT 刷写参考一下
https://godsun.pro/blog/jdc-uboot-be6500.html

P.S.此固件核心是用来跑 docker 的。分区小了也玩不动啊
