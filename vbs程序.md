
## 一、


11.vbs文件里的内容

````
do
msgbox("多重影分身")
loop
````
study.vbs文件里的内容

````
For i=1 to 10
createobject("wscript.shell").run "C:\Users\wt\Desktop\11.vbs"
Next
````

将study.vbs文件创建快捷方式

右击快捷方式，选择修改图标，将想要的图标位置放入进去
