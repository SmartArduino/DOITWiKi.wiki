### 简介
ESP8266串口WiFi扩展板是深圳四博智联科技有限公司开发的一款基于乐鑫ESP8266的超低功耗的UART-WiFi模块，兼容Arduino UNO、Mega等标准主板，可以方便地进行二次开发，加速产品原型设计。
基于乐鑫ESP8266模块，实现串口转WiFi功能。模块具备以下特点：

* WiFi采用工业级芯片ESP8266，模块为ESP-12E带金属屏蔽罩，强抗干扰能力；
* 标准引脚兼容Arduino Uno、Mega2560等主控板，Arduino与UNO连接采用电压转换芯片，使得3.3V和5V兼容；
* 串口采用双路拨码开关进行控制，使得扩展板既可以单独作为Arduino Uno扩展板使用，也可以作为ESP8266控制板使用；
* 真正串口WiFi，Arduino程序无需任何配置；
* 基于WebServer配置WiFi参数和串口参数；
* 可作为独立的ESP8266开发板使用，下载官方AT指令固件、NodeMCU开源固件等;
* 可作为独立的Arduino Uno扩展板使用，引脚全部引出。

更多的Doit串口WiFi模块 扩展板、驱动板资料，可以参考：
[深圳四博智联科技有限公司官方网址](http://www.doit.am)

* 官方淘宝商城：[点击购买](https://item.taobao.com/item.htm?spm=a1z10.5-c.w4002-7420481794.33.kO4npE&id=520579538566)
* 使用规格书：[点击下载](https://pan.baidu.com/s/1jIr77RC)

### ESP8266串口透传固件
串口透传固件下载及使用：[点击下载](http://bbs.doit.am/forum.php?mod=viewthread&tid=183&extra=page%3D1)

### 常见问题
* ESP8266 WiFi扩展板上电后扫描不到wifi信号前提：扩展板上的红灯和蓝灯均正常亮

可能原因：供电问题。
    解决方法：单独给扩展板供电，用杜邦线接扩展板上的5V/G或者3V3/G，检查是否正常。

可能原因：固件损坏

   解决方法：重新烧写固件。烧写固件的方法：http://bbs.doit.am/forum.php?mod ... &extra=page%3D1

* 扩展板上的红灯或蓝灯不亮

可能原因：固件损坏，扩展板的固件正常启动后，红灯常亮，蓝灯在连接到sta或者仅作ap时常亮。具体参考说明书：[点击下载](https://pan.baidu.com/s/1jIr77RC)

   解决方法：重新烧写固件。
* 利用扩展板上传数据到网站
、、、
void setup()
{
//准备传数据
  Serial.begin(9600);
}

void loop()
{  
//开始传数据，可以GET或POST
      Serial.print("GET /abc.php?d=e”);
     Serial.println(" HTTP/1.1");
     Serial.println("Host: www.iopet.hk”);
     Serial.println("Connection: close");
     Serial.println();
//结束传数据
     Serial.flush();
}
、、、
