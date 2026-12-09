<!-- markdownlint-disable -->

安全管理平台--wyh
W76a83201@
20260407更新：
账号：18984107807
密码：Kwe124888@
安全管理平台-yl
账号：18785013105
密码：Aqglb123.
-----------------------

运维时间：一年
2025年12月26日  至  2026年12月26日
123调度平台：
1.贵燃123调度平台年度运维总结报告
2.10月、11月、12月、季度；

-----------------------
--重大作业平台[安全管理部]  上报接口数据表  

select  *  from  T_TB_STATION_OPERATION_RECORDS T    
  WHERE DATE_FORMAT(T.creatorTime, '%Y%m') = DATE_FORMAT(CURDATE(), '%Y%m')  -- 查询本月所有数据
--  WHERE YEAR(T.creatorTime) = YEAR(CURDATE())  -- 查询本年所有数据
and   T.Station_Sid = 'HXYJTFCBZ'
-- and  T.workApplicationUnit_name like '%花溪%'    
-- WHERE T.Company_Name is not null 
-- where  T.id in ('837300514759647685','837305559492338117','837305982328512965')
ORDER BY   T.creatorTime  DESC;    -- workApplicationTime  计划开始时间   创建时间    creatorTime  


-- 贵州燃气集团贵阳市燃气有限公司   1101    花溪应急储配站   HXYJTFCBZ               花溪LNG应急调峰站
-- 贵州燃气（集团）习水县金桥燃气有限公司   1126   习水金桥两河口综合储配站   XSZHZ
-- 创建时间    creatorTime   1
   公司名称    Company_Name  2
   公司标识    Company_Sid   3
   场站名称    Station_Name  4
   场站标识    Station_Sid


贵州燃气集团智慧场站安全管理平台-对外(特殊作业管理系统)提供上报数据地址：
鉴权地址：http://172.18.41.41:18081/esb/security/token/authorize_token
鉴权样例：http://172.18.41.41:18081/esb/security/token/authorize_token?username=zdzy01&password=70B0E257F463C1A54E1A090C364740AB&ts=2026-03-12 09:51:30
上报数据接口地址；http://172.18.41.41:18081/api/data/submission/uploadOperationRecords
数据删除地址：http://172.18.41.41:18081/api/data/deleteOperationRecord

如下：重大作业网络原因情况 排查情况：
源服务器：172.18.35.190
目标服务器：172.18.41.41
ping 172.18.41.41，100%丢包
ping 默认网关172.18.35.1，0丢包
telnet 172.18.41.41 18081，连接超时
昨天源端抓包只有SYN重传，没有收到回包

2026-11-24： 重大作业网络问题处理完后，验证数据 花溪去掉测试数据22条，习水金桥去掉测试数据2条；
网络故障原因：
排查情况：
1.智慧场站(172.18.41.41)，服务器和IP及端口都是正常的，自测，在贵燃一楼大厅的内网测试都是正常访问IP和端口，接口也是正常访问；
2.⚠️问题原因：源服务器：172.18.35.190，到 目标服务器：172.18.41.41 的网络不通，是由于 重大作业系统(172.18.35.190)网络环境，到  智慧场站(172.18.41.41) 会被网关跳转到 鸿源的另外的网络环境IP上面；——暂时处理办法：这边停掉会调整到鸿源的网络开关，然后重大作业暂时可还通过直接正常访问 172.18.41.41 及推送数据； 
3.如上问题原因，有2种方案处理
1）待重大作业系统，把之前的历史作业单都推送过来完，持续使用检查完后，智慧场站提供新的IP给“重大作业系统”更换即可；优选这个方案(改动小,已和小白小金确认)   -处理方  小白、小金
2）这边重新做网络集成环境，让源服务器：172.18.35.190，到 目标服务器：172.18.41.41 正常使用。-处理方  小白、小金

外网地址：http://1.95.127.197/api/file/Image/document/6a1010b40fb62a8ea3f3fb4f.pdf
内网地址：http://172.18.35.190/api/file/Image/document/6a1010b40fb62a8ea3f3fb4f.pdf    我们平台里面要用内网地址，内网地址之前能打开，现在优化后打不开
跨域， https://proxyapi.gz-gas.com:18084/api/file/Image/document/   换成这个地址试一下
采用代理地址：https://proxyapi.gz-gas.com:18084/api/file/Image/document/6a1010b40fb62a8ea3f3fb4f.pdf




select  *  from  T_TB_STATION_OPERATION_RECORDS T  -- where  --  T.workApplicationUnit_name like '%花溪%'    
WHERE T.Company_Name is not null
-- where  T.currentNode  like '%结束%'
ORDER BY T.workApplicationTime  DESC;    -- workApplicationTime  计划开始时间
  
-- 贵州燃气集团贵阳市燃气有限公司   1101    花溪应急储配站   HXYJTFCBZ
-- 贵州燃气（集团）习水县金桥燃气有限公司   1126   习水金桥两河口综合储配站   XSZHZ