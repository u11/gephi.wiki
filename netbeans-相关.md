不用中文。用英文来搞。


http://blog.csdn.net/pfanaya/article/details/6680395

NetBeans不论是中文版还是英文版都是根据用户本地的操作系统来自动设置界面语言的，并且在工具->选项中没有提供更改的功能。若想在中文操作系统上让NetBeans的界面显示英文，最简单的方法在桌面的快捷方式上，点鼠标右键，选“属性”，改成如下：
 "C:\Program Files\NetBeans 7.01\bin\netbeans.exe" --locale en:US
重新启动NetBeans界面就变成英文的了。