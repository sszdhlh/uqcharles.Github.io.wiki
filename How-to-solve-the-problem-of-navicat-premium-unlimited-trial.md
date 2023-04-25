# Welcome to the uqcharles.Github.io wiki!
## navicat premium has just registered successfully, and it is still in the 14-day trial period, but I want to try it unlimited
1、下载 Navicat
Navicat 官网：www.navicat.com.cn/
在产品中可以看到很多的产品，点击免费试用 Navicat Premium 即可，是一套多连数据库开发工具，其他的只能连接单一类型数据库
二、安装 Navicat
三、激活 Navicat
网盘：[https://pan.baidu.com/s/1YrB06AZaDNSddtSevbwqzA](http://pan.baidu.com/s/1YrB06AZaDNSddtSevbwqzA)
提取码：wsnk
2. 使用注册机
注意：关闭网络，关闭所有杀毒软件，WIN10/11 系统需关闭 Windows Defender 的实时保护
下载成功之后使用管理员身份打开注册机

2.1、设置安装路径，点击 Patch

![image](https://user-images.githubusercontent.com/77661407/234190481-186e274e-ffda-41e2-a652-b926420332a5.png)
![image](https://user-images.githubusercontent.com/77661407/234190500-76e6a156-9aa1-4ed5-a155-37e714647a9b.png)
2.2、生成许可证
![image](https://user-images.githubusercontent.com/77661407/234190557-8b381267-80be-433c-a09b-5d6128068e51.png)
![image](https://user-images.githubusercontent.com/77661407/234190591-9661829c-421f-4d5a-b889-329544f0fedc.png)
![image](https://user-images.githubusercontent.com/77661407/234190608-5dedc310-02b5-49f3-9efa-6f686b7d4f51.png)
2.3、手动激活
![image](https://user-images.githubusercontent.com/77661407/234190651-f972333b-ed75-4e42-97bb-f7c1af846ad0.png)
1. 点击手动激活之后，只会出现激活码，将激活码复制到 Request Code 框中
2. 点击 Generate Activation Code，会在 Activation Code 框中生成激活码
3. 将 Activation Code 框中的激活码复制到左边的激活码框中，点击激活
![image](https://user-images.githubusercontent.com/77661407/234190777-1cdea3bc-39a9-42c2-a4ba-f160659be367.png)
点击激活之后成功会出现永久许可证标识
![image](https://user-images.githubusercontent.com/77661407/234190813-157035bd-8e32-4f7a-94bb-5ad5744c45fd.png)
![image](https://user-images.githubusercontent.com/77661407/234190836-eabdd51f-0ae3-40c5-ab3b-0fab41154b55.png)

————————————————
原文作者：nieKe
转自链接：https://learnku.com/articles/67706
版权声明：著作权归作者所有。商业转载请联系作者获得授权，非商业转载请保留以上作者信息和原文链接。


## The navicat premium registration has passed the free 14-day trial period, but if you want an unlimited trial, you need to delete the registry information. Here, the bat script is used to automatically execute the script at 9:10 every morning. The following are windows and mac different cracking methods
[原文网址](https://gitee.com/ProgHub/unlimited_trial_navicat_premium.git)

这是我个人云盘，大家可以自行提取：
[链接：https://pan.xunlei.com/s/VNTr4jtTTy95IkOjhuYp_uyHA1?pwd=t8a6# 复制这段内容后打开手机迅雷App，查看更方便](链接：https://pan.xunlei.com/s/VNTr4jtTTy95IkOjhuYp_uyHA1?pwd=t8a6# 复制这段内容后打开手机迅雷App，查看更方便)
Mac/Win定时自动重置NavicatPremium16试用期
重要提示
使用脚本重置试用期前请务必备份一下数据库连接，防止意外丢失连接！！！
使用脚本重置试用期前请务必备份一下数据库连接，防止意外丢失连接！！！
使用脚本重置试用期前请务必备份一下数据库连接，防止意外丢失连接！！！
免责声明
本脚本为网络收集而来，免费使用，只供个人学习使用，使用需严格遵守开源许可协议。严禁用于商业用途，禁止进行任何盈利活动。对一切非法使用所产生的后果，概不负责！如有侵权，立删！

脚本说明
脚本只对Navicat Premium 16有效，其他版本暂未测试
脚本不会破解程序，仅仅是删除了Navicat试用期相关的文件数据，以达到无限试用的目的，因此大家最好在[官网](https://gitee.com/link?target=http%3A%2F%2Fwww.navicat.com.cn%2Fdownload%2Fnavicat-premium)下载Navicat才最安全，且后续升级方便
Mac使用reset_navicat.sh或者 reset_navicat_by_52pojie.sh，Win使用reset_for_windows.bat(首选)或reset_navicat.exe
后面主要介绍的是如何在两个系统上设置定时任务自动执行各自的脚本
使用说明
我们假定让自己的电脑在每天上午9:10自动执行脚本重置Navicat Premium 16试用期，下面是操作步骤。

Mac
下载com.chaofan.reset.navicat.premium.trial.period.plist、reset_navicat.sh或reset_navicat_by_52pojie.sh

此时只要使用命令chmod u+x xxx.sh给reset_navicat.sh或reset_navicat_by_52pojie.sh文件赋予可执行权限，然后双击执行该脚本即可重置NP16的试用期。

按照注释修改com.chaofan.reset.navicat.premium.trial.period.plist文件

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <!-- 此处定义的是定时任务的名称，之后可用于搜索或停止该任务，建议与文件名一致即可 -->
    <string>com.chaofan.reset.navicat.premium.trial.period</string>
    <!-- 以下两个<string>标签填写reset_navicat.sh脚本的绝对路径，请以实际为准 -->
    <key>Program</key>
    <string>/Users/chaofan/Public/MyShell/reset_navicat.sh</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Users/chaofan/Public/MyShell/reset_navicat.sh</string>
    </array>
  	<!-- 在加载该文件时就执行任务，如果不需要可以删掉或改为false，调试阶段建议打开，以便查看脚本执行结果 -->
    <key>RunAtLoad</key>
    <true/>
    <!-- 在指定时间执行任务 -->
    <key>StartCalendarInterval</key>
    <dict>
        <!-- 下面表示每天9点10分执行任务 -->
        <key>Hour</key>
        <integer>9</integer>
        <key>Minute</key>
        <integer>10</integer>
    </dict>
    <!-- 运行日志，请以实际为准，调试阶段建议打开，以便查看脚本执行结果 -->
    <key>StandardOutPath</key>
    <string>/Users/chaofan/Public/MyShell/reset_navicat.log</string>
    <!-- 错误日志，请以实际为准，调试阶段建议打开，以便查看脚本执行结果 -->
    <key>StandardErrorPath</key>
    <string>/Users/chaofan/Public/MyShell/reset_navicat.log</string>
</dict>
</plist>
打开终端，切换到当前目录，依次执行下面的命令加载定时任务

# 为reset_navicat.sh文件授予可执行权限
chmod u+x reset_navicat.sh
# 将com.chaofan.reset.navicat.premium.trial.period.plist复制到~/Library/LaunchAgents文件夹中，当前用户登录后便会自动加载该定时任务
cp com.chaofan.reset.navicat.premium.trial.period.plist ~/Library/LaunchAgents/com.chaofan.reset.navicat.premium.trial.period.plist
# 加载定时任务，如果没有报错则任务就加载成功了，会按照计划执行重置脚本，如果上面开启了加载即执行任务和任务日志输出，此时可以去查看日志文件，获取脚本执行情况
launchctl load -w ~/Library/LaunchAgents/com.chaofan.reset.navicat.premium.trial.period.plist
# 如果要调整plist文件或是停止任务，请执行以下命令后再进行调整，更多launchctl使用技巧请看文末的参考链接
launchctl unload -w ~/Library/LaunchAgents/com.chaofan.reset.navicat.premium.trial.period.plist
Win
首先[下载](https://gitee.com/chaofan2685_admin/reset_navicat_premium_for_mac/releases)reset_for_windows.bat，双击执行即可即可重置NP16的试用期
Win+R打开运行窗口，输入taskschd.msc点确定打开任务计划程序
鼠标右击任务计划程序库，选择创建基本任务(B)...，打开创建基本任务向导窗口
在名称(A):处填写一个自己喜欢的名称，之后点击下一步(N) >
希望该任务何时开始?默认选每天(D)即可，之后点击下一步(N) >
将开始(S):处的时间调整到上午9:10，日期和其他选项保持不变即可，之后点击下一步(N) >
希望该任务执行什么操作?默认选启动程序(T)，之后点击下一步(N) >
点击浏览(R)...，找到并双击上面下载的reset_for_windows.bat，之后点击下一步(N) >
点击完成(F) 操作流程