## 用法：
打包之前替换本地项目中的strings文件可以按一下方式执行脚本。这里的脚本是基于python3的，因此在执行之前请确保本地有python3的环境
1. 首先执行**python_requests.py**脚本，这个脚本主要负责拉取多语言后台的多语言文件，并保存到本地指定的路径下 <br>
    具体执行方法：`python3 ./python_requests.py ~/Desktop/waka_language alpha` <br>
    这里的`~/Desktop/waka_language`是指定的存放下载文件的路径，alpha表示下载的环境
1. 然后执行**waka_replace.py**脚本，这个脚本是负责替换本地的各个语言环境中的strings文件，在替换的过程中会过滤掉一些
包含非法的key <br>
    具体执行方法：`python3 ./waka_replace.py /Documents/workspace/wakaandroidstudio/wakaAndroid/src/ ain/res /Desktop/waka_language` <br>
    其中`~/Documents/workspace/wakaandroidstudio/wakaAndroid/src/main/res`表示本地项目的res文件夹路径，
    `~/Desktop/waka_language`是之前定义的存放下载文件的路径
