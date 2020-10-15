一、基础建设
node -v
npm -v
cnpm -v
npx -v
cnpm install --global gulp-cli

二、创建package
npx mkdirp my-project
cd my-project
cnpm init然后一路回车
一个空的package就创建好了，这个时候cnpm i不会安装任何package，因为package.json里面没有任何依赖。


三、局部安装gulp
cnpm i --save-dev gulp
安装之后在my-project目录运行gulp -v，可以看到gulp包的版本

四、编写最简答的gulpfile.js脚本
function defaultTask(cb) {
  // place code for your default task here
  cb();
}

exports.default = defaultTask

五、运行gulp
在my-project目录gulp
