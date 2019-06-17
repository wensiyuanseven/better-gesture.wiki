npm install 时报错
```
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.9 (node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.9: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})
```
optional 可选择的
SKIPPING OPTIONAL DEPENDENCY 跳过可选依赖
原因：
fsevents@1.2.9不在package.json里，但是仍然安装了，是因为你的系统是Windows系统，fsevents是苹果系统的可选依赖,你的项目有可能是团队项目，别人在他的mac上安装了fsevents相关依赖库，所以到这边你也就安装到你的windows上边了。你可以检查你其他的(node_modules)package.json 文件中是不是有fsevents相关依赖，删除即好！
如果没有，其他的npm包也会有依赖fsevents的！！！
这是warning错误，是因为mac下需要 fsevents，这里是在windows环境，所以可以忽略这个警告，对你没什么影响的。
![npm install 时报错](https://github.com/wensiyuanseven/tech-idea/blob/master/img/npm-warning.png)
## 图片中的报错信息直接忽略吧 是因为package-lock.json文件造成的错误
package-lock.json文件说明

[https://www.jianshu.com/p/818833b2dd5a](https://www.jianshu.com/p/818833b2dd5a)