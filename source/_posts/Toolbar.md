---
title: 工具栏
date: 2026-06-14 20:39:51
tags: Toolbar
categories: Tools
keywords: Toolbar
top_img: img/default-top-bg.jpg
copyright_author: https://github.com/tooplick
copyright_author_href: https://github.com/tooplick
copyright_url: https://ygking.top/Toolbar
---

# 工具栏

## Tools

- [Geek.zip](https://geekuninstaller.com/geek.zip)

- <a class="gh-latest" data-repo="ip7z/7zip" data-asset="-x64\.exe$" href="https://github.com/ip7z/7zip/releases/latest/download/7z2606-x64.exe">7-zip.exe</a>

- <a class="gh-latest" data-repo="Chuyu-Team/Dism-Multi-language" data-asset="\.zip$" href="https://github.com/Chuyu-Team/Dism-Multi-language/releases/latest/download/Dism++10.1.1002.1B.zip">Dism++.zip</a>

- <a class="gh-latest gh-latest-name" data-repo="pbatard/rufus" data-asset="^rufus-[\d.]+\.exe$" href="https://github.com/pbatard/rufus/releases/latest/download/rufus-4.16.exe">Rufus-4.14.exe</a>

- <a class="gh-latest" data-repo="farion1231/cc-switch" data-asset="Windows\.msi$" href="https://github.com/farion1231/cc-switch/releases/latest/download/CC-Switch-v4.0.48-Windows.msi">CC-Switch.msi</a>

## Study

- [VMware-Workstation.exe](https://github.com/tooplick/tooplick.github.io/releases/download/v1/VMware-workstation-full-17.6.4.exe)

- [Navicat.zip](https://github.com/shuhongfan/NavicatCracker/archive/refs/heads/main.zip)

## Clash

- <a class="gh-latest" data-repo="clash-verge-rev/clash-verge-rev" data-asset="_x64-setup\.exe$" href="https://github.com/clash-verge-rev/clash-verge-rev/releases/latest/download/Clash.Verge_2.5.10_x64-setup.exe">Clash Verge.exe</a>

## Other

- <a class="gh-latest" data-repo="AyuGram/AyuGramDesktop" data-asset="^AyuGram\.zip$" href="https://github.com/AyuGram/AyuGramDesktop/releases/latest/download/AyuGram.zip">AyuGram.zip</a>

- [Recoverit.zip](https://github.com/tooplick/tooplick.github.io/releases/download/v1/Recoverit.zip)

<script>
(function () {
  // 每个带 data-repo 的链接取该仓库最新 Release 里匹配 data-asset 的资产，替换 href
  // 拉取失败时保留 HTML 里写死的 /releases/latest/download/ 链接
  var cache = {};

  function fetchJSON(url) {
    return new Promise(function (resolve, reject) {
      var xhr = new XMLHttpRequest();
      xhr.open('GET', url, true);
      xhr.timeout = 8000;
      xhr.onload = function () {
        if (xhr.status < 200 || xhr.status >= 300) return reject(new Error('HTTP ' + xhr.status));
        try { resolve(JSON.parse(xhr.responseText)); } catch (e) { reject(e); }
      };
      xhr.onerror = xhr.ontimeout = function () { reject(new Error('network')); };
      xhr.send();
    });
  }

  function latest(repo) {
    if (!cache[repo]) {
      cache[repo] = fetchJSON('https://api.github.com/repos/' + repo + '/releases/latest')
        .catch(function () {
          return fetchJSON('https://gh-proxy.com/https://api.github.com/repos/' + repo + '/releases/latest');
        });
    }
    return cache[repo];
  }

  function run() {
    var links = document.querySelectorAll('a.gh-latest');
    Array.prototype.forEach.call(links, function (el) {
      var repo = el.getAttribute('data-repo');
      var pattern = el.getAttribute('data-asset');
      if (!repo) return;
      latest(repo).then(function (data) {
        var assets = (data && data.assets) || [];
        var asset = null;
        for (var i = 0; i < assets.length; i++) {
          if (!pattern || new RegExp(pattern, 'i').test(assets[i].name)) { asset = assets[i]; break; }
        }
        if (!asset) return;
        el.href = asset.browser_download_url;
        if (el.className.indexOf('gh-latest-name') >= 0) el.textContent = asset.name;
      }).catch(function () {});
    });
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', run);
  } else {
    run();
  }
})();
</script>
