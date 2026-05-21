# 小红书图片工具套件

两个工具配合使用：电脑端用书签脚本一键抓取帖子图片并拼合下载，手机端用网页 App 从相册选图拼合压缩。

---

## 文件说明

| 文件 | 用途 |
|------|------|
| `xhs_collage_tool.html` | 网页拼图 App，手机/电脑浏览器均可用 |
| `README.md` | 本说明文档 |

---

## 一、书签脚本（电脑端）

在小红书帖子详情页使用，共有两个书签，建议都添加。

### 书签 1：抓取图片链接

名称：`抓取小红书图片`

将以下代码粘贴为书签 URL：

```
javascript:(function(){var seen={};var imgs=[];document.querySelectorAll('.note-detail-mask .swiper-slide img').forEach(function(el){var src=el.src||'';if(src&&src.includes('xhscdn')&&!src.includes('avatar')){if(!seen[src]){seen[src]=1;imgs.push(src);}}});if(imgs.length===0){alert('未找到图片，请确认已打开帖子详情页');return;}var ta=document.createElement('textarea');ta.value=imgs.join('\n');document.body.appendChild(ta);ta.select();document.execCommand('copy');document.body.removeChild(ta);alert('已复制 '+imgs.length+' 张图片链接！\n\n现在打开 Eagle → 导入 → 从 URL 导入，粘贴即可');})()
```

**用途**：把当前帖子的所有图片 URL 复制到剪切板，可粘贴到 Eagle「从 URL 导入」批量保存。

---

### 书签 2：直接拼图下载

名称：`拼图下载`

将以下代码粘贴为书签 URL：

```
javascript:(function(){var urls=[];var seen={};document.querySelectorAll('.note-detail-mask .swiper-slide img').forEach(function(el){var src=el.src||'';if(src&&src.includes('xhscdn')&&!src.includes('avatar')){if(!seen[src]){seen[src]=1;urls.push(src);}}});if(urls.length===0){alert('未找到图片');return;}var cols=4;var cellW=600;var gap=6;var loaded=0;var imgEls=urls.map(function(){return new Image();});urls.forEach(function(url,i){imgEls[i].crossOrigin='anonymous';imgEls[i].onload=function(){loaded++;if(loaded===urls.length){draw();}};imgEls[i].onerror=function(){loaded++;if(loaded===urls.length){draw();}};imgEls[i].src=url+'?t='+Date.now();});function draw(){var heights=imgEls.map(function(img){if(!img.naturalWidth)return cellW;return Math.round(cellW*(img.naturalHeight/img.naturalWidth));});var rows=Math.ceil(urls.length/cols);var rowHeights=[];for(var r=0;r<rows;r++){var rh=0;for(var c=0;c<cols;c++){var idx=r*cols+c;if(idx<heights.length)rh=Math.max(rh,heights[idx]);}rowHeights.push(rh);}var totalH=rowHeights.reduce(function(a,b){return a+b;},0)+(rows-1)*gap;var totalW=cols*cellW+(cols-1)*gap;var canvas=document.createElement('canvas');canvas.width=totalW;canvas.height=totalH;var ctx=canvas.getContext('2d');ctx.fillStyle='#fff';ctx.fillRect(0,0,totalW,totalH);var rowY=0;for(var r=0;r<rows;r++){for(var c=0;c<cols;c++){var idx=r*cols+c;if(idx>=imgEls.length)break;var img=imgEls[idx];if(!img.naturalWidth)continue;var x=c*(cellW+gap);var h=Math.round(cellW*(img.naturalHeight/img.naturalWidth));var y=rowY+(rowHeights[r]-h)/2;ctx.drawImage(img,0,0,img.naturalWidth,img.naturalHeight,x,y,cellW,h);}rowY+=rowHeights[r]+gap;}var quality=0.92;var dataUrl=canvas.toDataURL('image/jpeg',quality);var sizeKB=Math.round(dataUrl.length*0.75/1024);while(sizeKB>1024&&quality>0.1){quality=Math.round((quality-0.05)*100)/100;dataUrl=canvas.toDataURL('image/jpeg',quality);sizeKB=Math.round(dataUrl.length*0.75/1024);}var a=document.createElement('a');a.download='xhs_collage.jpg';a.href=dataUrl;document.body.appendChild(a);a.click();document.body.removeChild(a);alert('下载完成！文件约 '+sizeKB+'KB，压缩质量 '+Math.round(quality*100)+'%');}})()
```

**用途**：在小红书帖子页面直接拼合所有图片，保留原始比例，压缩到 1MB 以内，自动下载为 `xhs_collage.jpg`。

---

### 如何添加书签（Chrome）

**方法 A（推荐）**：
1. 按 `Ctrl + Shift + O` 打开书签管理器
2. 右上角 `⋮` → 「添加新书签」
3. 填写名称，URL 栏粘贴上方脚本代码，保存

**方法 B**：
1. 右键书签栏空白处 → 「ページを追加」（添加页面）
2. 名称随意，URL 粘贴脚本代码，保存

---

### 使用流程（电脑端）

```
打开小红书帖子详情页
    ↓
把帖子图片从头翻到尾（确保全部加载）
    ↓
点击书签「拼图下载」
    ↓
等待 1-2 秒，自动下载 xhs_collage.jpg
```

> ⚠️ 注意：小红书图片 URL 有时效性（数小时），书签必须在小红书页面内点击才能绕过防盗链。

---

## 二、网页拼图 App（手机/电脑通用）

文件：`xhs_collage_tool.html`

直接用浏览器打开即可，无需安装任何依赖，无需联网。

### 功能

- 从相册/本地选择多张图片（支持 JPG / PNG / WEBP）
- 拖拽上传（电脑端）
- 调整每行张数（1-6 列）
- 切换保留原始比例 / 裁为正方形
- 设置最大文件大小（1-10 MB），自动压缩到目标大小以内
- 可单独删除某张图片重新排列
- 预览拼合结果，一键下载

### 使用流程（手机端）

```
小红书 App 内逐张保存图片到相册
    ↓
浏览器打开 xhs_collage_tool.html
    ↓
点击上传区域，从相册选择全部图片
    ↓
调整列数、比例、大小限制
    ↓
点击「生成并下载」
```

---

## 三、配合 Eagle 使用

若想把图片存入 Eagle 资源库：

1. 在小红书帖子页点击「抓取小红书图片」书签
2. 复制的 URL 列表会进入剪切板
3. Eagle → 顶部菜单「导入」→「从 URL 导入」→ 粘贴 → 导入
4. Eagle 批量下载全部图片到当前资源库

> 建议抓取后立即导入，避免 token 过期（通常数小时内有效）。

---

## 四、常见问题

**Q：点书签没有反应？**
先把帖子里的图片全部翻一遍，确保图片已加载，再点书签。

**Q：抓到的图片数量不对？**
进入全屏轮播模式，把所有图片从头滑到尾，退出后再点书签。

**Q：下载的图片打开报错 403？**
图片链接已过期，重新在帖子页点一次书签获取新链接。

**Q：小红书改版后书签失效？**
在帖子页 F12 → Console 运行 `document.querySelector('.note-detail-mask')?.className`，把结果发给 Claude 更新选择器。
