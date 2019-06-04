<p>
    美国VPS <a href="https://www.hostwinds.com/3704.html" rel="nofollow" target="_blank">Hostwinds</a> 是一款非常不错的VPS，Hostwinds搭建SSR是不错的选择，今天就讲解下Hostwinds搭建SSR教程。
</p>
<p>
    首先确定你已经购买Hostwinds VPS，如果没有购买可以参考：<a href="https://www.vps234.com/hostwinds-purchase-tutorial/" target="_blank">Hostwinds 购买流程新手教程</a>进行购买。
</p>
<h2>
    1、SSH连接Hostwinds
</h2>
<p>
    首先你需要通过SSH连接Hostwinds的Linux VPS，连接Linux VPS需要使用<span class="red-text">SSH工具</span>，这里推荐使用<span class="red-text">Xshell</span>可以复制粘贴命令，Xshell本身是需要付款的，作为中国人当然是使用破解版了，这里提供下载包：<a href="https://vps234.oss-cn-shanghai.aliyuncs.com/download/Xshell-6.0.0086p.zip" target="_blank" rel="nofollow">https://vps234.oss-cn-shanghai.aliyuncs.com/download/Xshell-6.0.0086p.zip</a>。
</p>
<p>
    SSH连接Linux VPS方法参考教程<a href="https://www.vps234.com/xshell-connect-linux-vps-guide/" target="_blank">https://www.vps234.com/xshell-connect-linux-vps-guide/</a>。
</p>
<p>
    <b>注意：</b>如果出现Hostwinds无法登录的情况，请参考解决办法：<a href="https://www.vps234.com/usa-vps-hostwinds-ssh-connect-error/" target="_blank">https://www.vps234.com/usa-vps-hostwinds-ssh-connect-error/</a>。
</p>
<p>
    连接成功后如下所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-ssh-connect.jpg" alt="通过Xshell进行Linux SSH连接成功的示例图" title="图片所示为使用SSH方式连接Linux VPS成功的成功示意图"/>
</p>
<h2>
    Hostwinds安装SSR开始
</h2>
<p>
    在上图的待输入内容处，粘贴下面的命令（复制下面的命令，然后在Xshell待输入内容处“鼠标右键”/“粘贴”即可）：
</p>
<p style="background:#000;color:green;padding: 10px;font-size: 14px;">
    yum -y install wget<br/>wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/ssr.sh &amp;&amp; chmod +x ssr.sh &amp;&amp; bash ssr.sh
</p>
<p>
    粘贴后会下载相关安装包，等待屏幕不动的时候按“回车键”，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-input.jpg" alt="通过Xshell进行Linux VPS连接，输入SSR部署命令" title="在Xshell客户端中输入SSR一键部署的命令。"/>
</p>
<p>
    然后等待一会儿，出现SSR安装的引导界面，输入数字<span class="red-text">1</span>，按回车键进行SSR安装，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step1.jpg" alt="Linux VPS SSR部署步骤1 - 选择安装" title="选择1进行SSR安装。"/>
</p>
<p>
    然后输入端口，尽量选择一个比较大的数字，避免端口冲突，建议选择<span class="red-text">8099</span>，经验证8080、8090端口是被封了的，千万不要用这个（如果后面遇到可以登录VPS，但是ssr上不了网，可能就是端口封了，修改一下ssr端口就可以了）， 然后回车，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step2.jpg" alt="Linux VPS SSR部署步骤2 - 输入端口" title="输入SRR的端口"/>
</p>
<p>
    然后输入SSR账号的密码，随便输入一个密码，这里输入<span class="red-text">123qweasd</span>，然后回车，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step3.jpg" alt="Linux VPS SSR部署步骤3 - 输入密码" title="输入SRR账号的密码"/>
</p>
<p>
    然后输入SSR账号的加密方式，随便输入<span class="red-text">10</span>，选择aes-256-cfb的加密方式，然后回车，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step4.jpg" alt="Linux VPS SSR部署步骤4 - 选择加密方式" title="选择SSR加密方式"/>
</p>
<p>
    然后输入SSR账号的协议插件，随便输入<span class="red-text">2</span>，选择auth_sha1_v4的协议插件，然后回车，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step5.jpg" alt="Linux VPS SSR部署步骤5 - 协议插件" title="选择协议插件"/>
</p>
<p>
    然后选择是否设置协议插件兼容原版，随便输入<span class="red-text">y</span>，表示要设置，然后回车，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step6.jpg" alt="Linux VPS SSR部署步骤6- 设置协议插件兼容原版" title="设置协议插件兼容原版"/>
</p>
<p>
    然后选择混淆插件，这里选择<span class="red-text">1</span>，然后回车，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step7.jpg" alt="Linux VPS SSR部署步骤7- 混淆插件选择" title="混淆插件选择"/>
</p>
<p>
    然后设置限制的设备数，如果要限制就输入对于的数字，如果不限制就直接回车，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step8.jpg" alt="Linux VPS SSR部署步骤8- 设置设备数" title="设置设备数"/>
</p>
<p>
    然后设置每个端口的速度，如果要限制就输入对于的数字，单位是KB/S，如果不限制就直接回车，建议不限制速度，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step9.jpg" alt="Linux VPS SSR部署步骤9- 速度设置" title="设置限制速度，不限制直接回车"/>
</p>
<p>
    然后设置总的速度，如果要限制就输入对于的数字，单位是KB/S，如果不限制就直接回车，建议不限制速度，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step10.jpg" alt="Linux VPS SSR部署步骤10- 总速度设置" title="设置总速度，不限制直接回车"/>
</p>
<p>
    然后会开始部署，到下图所示的位置，提示你下载文件，输入：<span class="red-text">y</span>
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step10-1.jpg" alt="Linux VPS SSR部署安装确认命令" title="SSR部署安装确认命令"/>
</p>
<p>
    然后就耐心等待一会儿安装，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-commend-step11.jpg" alt="Linux VPS SSR部署安装成功的结果图" title="SSR部署完成后的结果图"/>
</p>
<p>
    等安装完成之后就可以看到 SSR账号 配置信息，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/linux-vps-ssr-success-result.jpg" alt="Linux VPS SSR部署安装成功的结果图" title="SSR部署完成后的结果图"/>
</p>
<p>
    按照上面的图片就可以看到设置的SSR账号信息，包括IP、端口、密码、加密方式、协议插件、混淆插件，这些信息都需要填入对应的SSR客户端。
</p>

<h2>
**注意要装加速才能最快！！！**
</h2>
<h2>
**注意要装加速才能最快！！！**
</h2>
<h2>
**注意要装加速才能最快！！！**
</h2>


<h2>
    3、Hostwinds 搭建BBR加速
</h2>
<p>
    虽然SSR搭建好了，但是速度还不是很快，要搭建BBR才快，下面我们就说说怎么搭建BBR。
</p>
<p>
    BBR是Google的一款SSR加速产品，使用下面的命令就可以实现BBR加速，只有Hostwinds等少数KVM VPS才支持BBR加速，这也是我们推荐选择Hostwinds的原因。
</p>
<p>
    在xShell连接端输入，如下命令，然后回车：
</p>
<p style="background:#000;color:green;padding: 10px;font-size: 14px;">
    yum -y install wget<br/>wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh<br/>chmod +x bbr.sh<br/>./bbr.sh
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/ssr-bbr-setup-excute.jpg" title="SRR 搭建并使用BBR加速 - 命令输入" alt="SRR 搭建并使用BBR加速 - 命令输入"/>
</p>
<p>
    然后按任意键进行部署
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/ssr-bbr-setup-excute-confirm.jpg" title="SRR 搭建并使用BBR加速 - 命令输入确认" alt="SRR 搭建并使用BBR加速 - 命令输入确认"/>
</p>
<p>
    然后需要等待命令执行，大约5分钟，如下图所示：
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/ssr-bbr-setup-excute-confirmed.jpg" title="SRR 搭建并使用BBR加速 - 命令输入确认执行中" alt="SRR 搭建并使用BBR加速 - 命令输入确认执行中"/>
</p>
<p>
    会在下面的图片过程中等待一会儿
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/ssr-bbr-setup-excute-confirmed1.jpg" title="SRR 搭建并使用BBR加速 - 命令输入确认执行中等待图" alt="SRR 搭建并使用BBR加速 - 命令输入确认执行中等待图"/>
</p>
<p>
    最后完成后需要重启，根据提示输入：y，重启服务器即可生效
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/ssr-bbr-setup-reboot.jpg" title="SRR 搭建并使用BBR加速 - 重启生效" alt="SRR 搭建并使用BBR加速 - 重启生效"/>
</p>
<p>
    如果错过了重启步骤，直接输入重启命令命令：
</p>
<p style="background:#000;color:green;padding: 10px;font-size: 14px;">
    reboot
</p>
<p>
    <img src="https://vps234.oss-cn-shanghai.aliyuncs.com/Content/1-2019/2019-1-6/ssr-bbr-setup-reboot-manual.jpg" title="SRR 搭建并使用BBR加速 - 重启生效" alt="SRR 搭建并使用BBR加速 - 重启生效"/>
</p>
<p>
    然后耐心等待，待服务器重启后即可自动开启SSR加速。(这里注意如果是centos 7系统重启后可能防火墙阻止了SSR，需要关闭防火墙，如果是centos 6就不会有这个问题，所以我们建议使用的是Hostwinds的centos 6操作系统。)
</p>
<h2>
    Hostwinds搭建SSR总结
</h2>
<p>
    怎样使用SSR各种平台客户端这里就不详细介绍了，不明白的可以参考<a href="https://github.com/zhuifenging726/newer-tutorials/wiki/%E4%BD%BF%E7%94%A8Linux-VPS%E6%90%AD%E5%BB%BASSR%E7%A4%BA%E4%BE%8B%E6%95%99%E7%A8%8B" target="_blank">SSR的对应的SSR客户端</a>。
</p>
<p>
    以上就是美国VPS Hostwinds搭建SSR的教程，通过教可以轻松实现Hostwinds搭建SSR，希望可以帮助需要使用Hostwinds搭建SSR的朋友。
</p>