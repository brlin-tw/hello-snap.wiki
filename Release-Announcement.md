## Maintainence Links ##
* [x] [Snapcraft Forums](https://forum.snapcraft.io/t/gnu-hello-again-for-snapcrafters/8450)
* [ ] [PTT #Linux](http://term.ptt.cc)
* [ ] [Ubuntu Forums](https://ubuntuforums.org)
* [ ] [Ubuntu 正體中文社團](https://www.facebook.com/groups/ubuntu.zh.hant)
* [ ] [Ubuntu 正體中文站](https://www.ubuntu-tw.org)

## English ##
After weeks of development and testing, I am thrilled to announce that the unofficial packaging work of the GNU Hello has finally reached its end.

<https://snapcraft.io/hello-snapcrafters>

GNU Hello is a program that produces a familiar, friendly greeting developed by Mike Haertel, David MacKenzie, Jan Brittenson, Charles Hannum, Roland McGrath, Noah Friedman, Karl Eichwalder, Karl Berry, and The King et. al., it is served as a model for [GNU coding standards](https://www.gnu.org/prep/standards/) and [GNU maintainer practices](https://www.gnu.org/prep/maintain/).

The main motivation of snapping GNU Hello regardless of the existence of the `hello` snap is that it [has broken I18N support(no localized message in other locales), and the corresponding source isn't open for contribution AFAICT](https://forum.snapcraft.io/t/gnu-hello-no-localization-wheres-the-source/7221).  It is based on the [create your first snap](https://tutorials.ubuntu.com/tutorial/create-your-first-snap) Ubuntu tutorial, with the following additional contents:

* A fix for the broken I18N, implemented by tweaking the resource data path during the software configure phase and a launcher for generating the required data at runtime when it isn't available in the snap.
* An example of customizing software via the `configflags` key
* An example of changing the snapcraft step behavior using [Scriptlets](https://forum.snapcraft.io/t/scriptlets/4892)
* An example of `build-packages` and `stage-packages` key

The intended upstream of the snap is the Snapcrafters organization, to be served as a minimal example of snapping an application.

### How to Use ###
```
# Install the snap package #
sudo snap install hello-snapcrafters

# Run the application
hello-snapcrafters

```

### Related Links ###
* Packaging recipe source code  
  <https://github.com/Lin-Buo-Ren/hello-snap>
* Upstream project  
  <https://www.gnu.org/software/hello/>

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

[Project]是一個由[Lead Developer]等人所開發的[Project Summary]，[insert introduction here]。

[Motivation of snapping the application]。[Additional information about the snap]。

我們目前正在讓這份成果貢獻至[Project]上游，應在近期內就會有結果，敬請[一同關注]()！

### 如何安裝 ###
```
# 安裝Snap軟體
sudo snap install _snap_name_

# 將Snap軟體連接到選用界面
## removable-media：用於存取位於 `/media/*` 與 `/run/media/*` 中的Git版控庫
sudo snap connect _snap_name_:removable-media
```

### 相關連結 ###
* 打包食譜來源碼  
  <https://github.com/_repo__owner_id__/_repo__id__>
* 上游專案  
  <https://example.com/upstream-project-url>

### 支援 ###
請參閱本專案的議題追蹤系統  
<https://github.com/_repo__owner_id__/_repo__id__/issues>

或是到 Snapcraft 論壇的 snap 主題類別中建檔新主題  
<https://forum.snapcraft.io>

### 成為 Snapcrafters 的一份子 ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>
