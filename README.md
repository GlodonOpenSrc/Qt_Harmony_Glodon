## 子模块说明
本项目是在鸿蒙系统上，为Qt库开发的适配补丁。全部代码在子模块 **qt-openharmony**中，如果在github网页中无法看到子模块的内容，请直接访问原始托管网站：
[https://gitcode.com/openharmony-sig/qt.git](https://gitcode.com/openharmony-sig/qt.git)
## 拉取代码的方法
虽然网页上无法看到子模块内容，但拉取代码不受影响

方式一：克隆主仓库时递归克隆子模块
git clone --recursive https://github.com/GlodonOpenSrc/Qt_Harmony_Glodon.git

方式二：如果已经克隆了主仓库，可以进入目录后初始化并更新子模块

cd Qt_Harmony_Glodon

git submodule update --init --recursive
