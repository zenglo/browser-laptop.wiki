1. 在dos/power shell窗口中执行`yarn run watch`；
2. 新打开一个dos/power shell窗口，执行`yarn start --inspect=5858`，如果遇到错误`error Command failed with exit code 2147483651.`停止了，就再来一次，这个错误时偶发的。
3. 开始调试，以下两种方式任一种都可行，
   * VS Code 调试方式：打开`调试选项卡`——>选择`Attach`配置项——>点击`开始调试`；
   * Chrome debug tool 调试方式：执行第2步命令后会输出如下格式内容，将其中的`chrome-devtools:...`部分复制，打开一个chrome浏览器，粘贴到地址栏后回车，即打开了调试器。
```
To start debugging, open the following URL in Chrome:
    chrome-devtools://devtools/bundled/inspector.html?experiments=true&v8only=true&ws=127.0.0.1:5858/02b6b317-47d4-4a6a-80c7-b2c6de83182c-4a6a-80c7-b2c6de83182c
```
**扫码，打钱！**
<div>
<img src="https://zenglo.github.io/share/donate/weixin.jpg" width="300" />
<img src="https://zenglo.github.io/share/donate/zhifubao.jpg" width="300" />
</div>
