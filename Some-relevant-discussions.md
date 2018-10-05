Here are some relevant discussions:

https://www.appinn.com/android-sms-forward/
The author of this article is attempting to utilize a spare Android phone to forward calls and text messages. He proposed using Telegram as the receiver while using [Remote Bot for Telegram](https://remote-bot.com/) as the forwarder. Clearly, he is unaware the existence of this RemoteSMS, and the Dingtalk's webhook mechanism is essentially the same as Telegram API. But still, we can learn much from the post

First, we can take into consideration the UX/UI design of Remote Bot for Telegram. 
There are plenty of alternatives:
* [柠檬短信转发](https://play.google.com/store/apps/details?id=com.gyaoshi.smsforwarderl&hl=zh) developed by an individual coder, but it's forwarding by text messages only, which incurs additional fees.
* [妖妖短信辅助器](https://play.google.com/store/apps/details?id=com.lazymc.smstoemail&hl=zh)  forwarding by email
* [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm)  A comprehensive productivity tool. [Here](https://tasker.joaoapps.com/userguide/zh/index.html) is a user's guide in Chinese.
* Some readers even went as far as recommending IFTTT.....
* Some readers also suggested using Google's native Android Messenger to sync between the device and its webpage. However, the network connection to neither Telegram or Google is stable in mainland China..





