gulp搭建一个最基本的网站框架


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


三、局部安装gulp和相关gulp插件
cnpm i --save-dev gulp
安装之后在my-project目录运行gulp -v，可以看到gulp包的版本
安装下列glup插件，分别处理html,"js、css的合并",图片，less,css,js
cnpm i --save-dev gulp-htmlmin
cnpm i --save-dev gulp-concat
cnpm i --save-dev gulp-imagemin
cnpm i --save-dev gulp-less
cnpm i --save-dev gulp-minify-css
cnpm i --save-dev gulp-uglify
cnpm i --save-dev gulp-rename
cnpm i --save-dev browser-sync


四、确定目录结构，编写gulpfile.js脚本

五、运行gulp
gulp
