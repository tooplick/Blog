---
title: AssocClean
date: 2026-12-06 17:50:00
keywords: AssocClean
tags: Tools
categories: Tools
top_img: img/default-top-bg.jpg
copyright_author: https://github.com/tooplick
copyright_author_href: https://github.com/tooplick
copyright_url: https://ygking.top/AssocClean/
---

# AssocClean

## 为什么需要它

卸载 Windows 软件时，不少安装器只删掉了自己的文件，注册表里跟它有关的文件关联和右键菜单却留了下来，指向一个已经不存在的程序。

残留积累多了以后，日常使用会遇到这些情况：

- 「打开方式」列表里堆着早就卸载掉的程序；
- 双击某个扩展名，提示找不到应用程序；
- 右键菜单里有几个点了没反应、甚至报错的项；
- 改过几次默认程序之后，同一个扩展名指向的旧路径越积越多。

手动清理要在注册表里逐个翻，删错一个键就可能把正常的关联弄坏。AssocClean 把这件事交给你点几下鼠标完成：扫描 → 看结果 → 确认清理。

## AssocClean 能做什么

- 扫描系统级和用户级（含 32 位程序视图）的文件关联，找出指向已不存在程序的项；
- 扫描「打开方式」和「默认应用」里残留的记录；
- 扫描文件和文件夹右键菜单里的失效命令；
- 清理前自动备份，出问题可以一键还原；
- 支持命令行只读扫描，先出一份报告看看自己机器上有多少残留。

为了让结果可信，它不会激进清理：目标明确不存在的项才进「可清理」；拿不准的（比如某些系统接口调用、未插入的磁盘上的程序）会标成「需确认」交给你判断；无法可靠判定的一律不动，宁可漏掉也不删错。

## 下载

<p class="ac-dl">最新版本：<code class="ac-tag">获取中…</code></p>

<ul class="ac-dl-list">
  <li>GitHub 直链：<a class="ac-gh" href="https://github.com/tooplick/AssocClean/releases/latest/download/AssocClean-v1.0.1-win-x64.zip">点击下载</a></li>
  <li>gh-proxy 加速：<a class="ac-cdn" href="https://gh-proxy.com/https://github.com/tooplick/AssocClean/releases/latest/download/AssocClean-v1.0.1-win-x64.zip">点击下载</a></li>
</ul>

全部历史版本见 [Releases](https://github.com/tooplick/AssocClean/releases)。


## 使用

1. 下载压缩包后解压，运行其中的 `AssocClean.exe`；
2. 点击扫描，等它列出结果；
3. 过一遍列表，勾选确认要清理的项；
4. 清理完成后重启资源管理器或重新登录，让改动完全生效。

几点建议：

- 第一次使用请保留默认的备份开关，备份存放在 `%LocalAppData%\AssocClean\Backups\`；
- 不要直接全选清理，尤其是标为「需确认」的项目；
- 需要扫描系统级项目时程序会请求管理员权限，这是正常现象；
- 移除某项后如果发现不对，可在「备份」页面按时间点还原。


## 已知限制

- 「需确认」类项目需要你自己判断，程序不替你决定；
- 部分「默认应用」记录受 Windows 保护，个别项目可能清理失败，失败原因记录在 `%LocalAppData%\AssocClean\Logs\assocclean.log`；
- UWP、MSI 和 COM 相关的关联不在处理范围内；
- 不能保证所有注册表项都被安全判定，请以列出的结果为准。

## 欢迎 PR

AssocClean 以 MIT 协议开源，代码、文档、界面都可以改。如果你遇到扫描漏项、误判，或者想加点功能：

- 提 [Issue](https://github.com/tooplick/AssocClean/issues) 说明现象和复现方式，附上扫描报告里对应的项最有用；
- 直接提 Pull Request 更欢迎，功能改动建议先开 Issue 聊一下方向；
- 开发环境、代码结构与提交规范都写在仓库的 `CONTRIBUTING.md` 里。

无论是一个错别字、一条新的判定规则，还是整套界面重构，都欢迎！

## 链接

<ul class="ac-dl-list">
  <li>仓库：<a href="https://github.com/tooplick/AssocClean">github.com/tooplick/AssocClean</a></li>
  <li>最新版直链：<a class="ac-gh ac-gh-name" href="https://github.com/tooplick/AssocClean/releases/latest/download/AssocClean-v1.0.1-win-x64.zip">AssocClean-v1.0.1-win-x64.zip</a></li>
  <li>最新版 CDN：<a class="ac-cdn" href="https://gh-proxy.com/https://github.com/tooplick/AssocClean/releases/latest/download/AssocClean-v1.0.1-win-x64.zip">gh-proxy 加速下载</a></li>
</ul>

<script>
(function () {
  var repo = 'tooplick/AssocClean';
  var assetName = function (v) { return 'AssocClean-v' + v + '-win-x64.zip'; };
  var dlUrl = function (v) {
    return 'https://github.com/' + repo + '/releases/download/v' + v + '/' + assetName(v);
  };

  // 依次尝试:GitHub API（含资产名）→ jsDelivr 版本接口（无速率限制，只给版本号）→ gh-proxy 反代的 GitHub API
  var sources = [
    {
      url: 'https://api.github.com/repos/' + repo + '/releases/latest',
      parse: function (d) {
        if (!d || !d.tag_name) return null;
        var assets = d.assets || [];
        var asset = assets.filter(function (a) { return /\.zip$/i.test(a.name); })[0] || assets[0];
        return {
          version: d.tag_name.replace(/^v/i, ''),
          name: asset ? asset.name : null,
          url: asset ? asset.browser_download_url : null
        };
      }
    },
    {
      url: 'https://data.jsdelivr.com/v1/packages/gh/' + repo,
      parse: function (d) {
        var list = (d && d.versions) || [];
        var best = null;
        list.forEach(function (v) {
          var parts = String(v.version).split('.').map(Number);
          if (!best || parts[0] > best.parts[0] ||
              (parts[0] === best.parts[0] && parts[1] > best.parts[1]) ||
              (parts[0] === best.parts[0] && parts[1] === best.parts[1] && parts[2] > best.parts[2])) {
            best = { version: String(v.version), parts: parts };
          }
        });
        return best ? { version: best.version, name: null, url: null } : null;
      }
    },
    {
      url: 'https://gh-proxy.com/https://api.github.com/repos/' + repo + '/releases/latest',
      parse: function (d) { return sources[0].parse(d); }
    }
  ];

  function fetchJSON(url) {
    return new Promise(function (resolve, reject) {
      var xhr = new XMLHttpRequest();
      xhr.open('GET', url, true);
      xhr.timeout = 6000;
      xhr.onload = function () {
        if (xhr.status < 200 || xhr.status >= 300) return reject(new Error('HTTP ' + xhr.status));
        try { resolve(JSON.parse(xhr.responseText)); } catch (e) { reject(e); }
      };
      xhr.onerror = xhr.ontimeout = function () { reject(new Error('network')); };
      xhr.send();
    });
  }

  function run() {
    var tags = document.querySelectorAll('.ac-tag');
    var ghLinks = document.querySelectorAll('a.ac-gh');
    var cdnLinks = document.querySelectorAll('a.ac-cdn');
    if (!tags.length && !ghLinks.length && !cdnLinks.length) return;

    function each(nodes, fn) { Array.prototype.forEach.call(nodes, fn); }

    function apply(info) {
      var tag = 'v' + info.version;
      var url = info.url || dlUrl(info.version);
      each(tags, function (el) { el.textContent = tag; });
      each(ghLinks, function (el) {
        // 只刷新 href;带 ac-gh-name 的链接才把文件名写进文字
        if ((' ' + el.className + ' ').indexOf(' ac-gh-name ') >= 0) {
          el.textContent = info.name || assetName(info.version);
        }
        el.href = url;
      });
      each(cdnLinks, function (el) { el.href = 'https://gh-proxy.com/' + url; });
    }

    function next(i) {
      if (i >= sources.length) {
        each(tags, function (el) { el.textContent = '未能获取（页面链接仍指向最新版）'; });
        return;
      }
      fetchJSON(sources[i].url)
        .then(sources[i].parse)
        .then(function (info) { if (info) apply(info); else next(i + 1); })
        .catch(function () { next(i + 1); });
    }

    next(0);
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', run);
  } else {
    run();
  }
})();
</script>
