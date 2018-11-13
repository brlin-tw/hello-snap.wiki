## Maintainence Links ##
* [x] [Snapcraft Forums](https://forum.snapcraft.io/t/gnu-hello-again-for-snapcrafters/8450)
* [x] [PTT #Linux](https://www.ptt.cc/bbs/Linux/M.1542124494.A.120.html)
* [ ] [Ubuntu Forums](https://ubuntuforums.org)
* [x] [Ubuntu 正體中文社團](https://www.facebook.com/groups/ubuntu.zh.hant/permalink/2327597397295569/)
* [ ] [Ubuntu 正體中文站](https://www.ubuntu-tw.org)

## English ##
After weeks of development and testing, I am thrilled to announce that the unofficial packaging work of the GNU Hello has finally reached its end.

<https://snapcraft.io/hello-snapcrafters>  
![Screenshot](https://snapforum.s3.amazonaws.com/original/2X/e/ea50f2037d9426c8248a715860d495f9c70a1784.png)

GNU Hello is a program that produces a familiar, friendly greeting developed by Mike Haertel et. al., it is served as a model for [GNU coding standards](https://www.gnu.org/prep/standards) and [GNU maintainer practices](https://www.gnu.org/prep/maintain/).

The main motivation of snapping GNU Hello regardless of the existence of the `hello` snap is that it [has broken I18N support(no localized message in other locales), and the corresponding source isn't open for contribution AFAICT](https://forum.snapcraft.io/t/gnu-hello-no-localization-wheres-the-source/7221).  It is based on the [create your first snap](https://tutorials.ubuntu.com/tutorial/create-your-first-snap) Ubuntu tutorial, with the following additional contents:

* A fix for the broken I18N, implemented by tweaking the resource data path during the software configure phase and a launcher for generating the required data at runtime when it isn't available in the snap
* An example of customizing software via the `configflags` key
* An example of changing the snapcraft step behavior using [Scriptlets](https://forum.snapcraft.io/t/scriptlets/4892)
* An example of `build-packages` and `stage-packages` key

The intended upstream of the snap is the Snapcrafters organization, to be served as a minimal example of snapping an application.

### How to Use ###
```
# Install the snap package #
sudo snap install hello-snapcrafters

# Run the application #
hello-snapcrafters

```

### Related Links ###
* Packaging recipe source code  
  <https://github.com/Lin-Buo-Ren/hello-snap>
* Upstream project  
  <https://www.gnu.org/software/hello>

### Support ###
Please refer to the issue tracker  
<https://github.com/Lin-Buo-Ren/hello-snap/issues>

or create a new topic under `snap` category in the Snapcraft Forums  
<https://forum.snapcraft.io>

### Join Snapcrafters ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>

## Taiwanese Chinese ##
經過數週的開發與測試，我很高興地宣佈GNU Hello的非官方Snap軟體包的打包工作已經告一段落。

<https://snapcraft.io/hello-snapcrafters>  
![Screenshot](https://snapforum.s3.amazonaws.com/original/2X/e/ea50f2037d9426c8248a715860d495f9c70a1784.png)

GNU Hello是一個由Mike Haertel等人所開發的，產生一個友善、常見的歡迎語的程式，它被用來當作[GNU程式設計規範](https://www.gnu.org/prep/standards)與[GNU軟體維護人員實務作法](https://www.gnu.org/prep/maintain)的一個典範。

無視既有 `hello` Snap軟體包的存在而再次打包GNU Hello最主要的動機是 `hello` Snap軟體包的國際化(I18N)支援是壞掉的（在其他語言系統下無法顯示經在地化的訊息），而且其對應的來源碼就個人目前所了解到的部份並沒有公開存取與貢獻。這個Snap軟體打包基於《Create your first snap》Ubuntu教材並包含了下列的額外內容：

* 國際化的修正，透過在軟體建構設定階段調整資源的存放路徑與在執行時期產生不在Snap軟體包中的語系資料的起動器程式來實現
* 藉由 `configflags` 鍵來客製化軟體的範例
* 藉由[小腳本(Scriptlets)](https://forum.snapcraft.io/t/scriptlets/4892)來變更Snapcraft建構步驟行為的範例
* 使用 `build-packages` 跟 `stage-packages` 鍵的範例

本Snap軟體預期的上游為Snapcrafters組織，以作為一個Snap軟體打包的最精簡範例。

### 如何使用 ###
```
# 安裝Snap軟體包 #
sudo snap install hello-snapcrafters

# 執行軟體 #
hello-snapcrafters
```

### 相關連結 ###
* 打包食譜來源碼  
  <https://github.com/Lin-Buo-Ren/hello-snap>
* 上游專案  
  <https://www.gnu.org/software/hello>

### 支援 ###
請參閱本專案的議題追蹤系統  
<https://github.com/Lin-Buo-Ren/hello-snap/issues>

或是到 Snapcraft 論壇的 snap 主題類別中建檔新主題  
<https://forum.snapcraft.io>

### 成為 Snapcrafters 的一份子 ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>
