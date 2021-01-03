Install issue 版本坑

Known anaconda + Pycharm issue

it was different between the local machine Python version with anaconda

本地可以关联 Anaconda Base 环境
但是 pycharm默认需要关联本地环境或者用anaconda虚拟出的环境。没法直接用anaconda自带的base环境。

Refer doc  https://www.jianshu.com/p/ce99bf9d9008
经过测试，不需要 conda activate code(code 为anaconda虚拟的环境名称)
