yt-dlp --cookies-from-browser chrome "https://www.youtube.com/watch?v=ABDIq-CVU9Y"

# my-ytb-dl
## youtube视频下载

1、使用浏览器的cookies
yt-dlp --cookies-from-browser chrome "https://www.youtube.com/watch?v=ABDIq-CVU9Y"

2、指定文件格式为mp4
yt-dlp -f "bestvideo*[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]" --js-runtimes deno --cookies-from-browser chrome "https://www.youtube.com/watch?v=ABDIq-CVU9Y"


## 安装
brew install yt-dlp

yt-dlp --version

查看安装位置
which yt-dlp

## 卸载
/opt/anaconda3/bin/pip uninstall yt-dlp
