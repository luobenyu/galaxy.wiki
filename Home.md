# 不完整教程
## 这个网站模板的许多插件在数据库配置才能运行
当执行 `yii migrate`的时候，会执行 `console/migrations`中的建库脚本。该迁移命令的参数，如 `yii migrate/up system_v0_1_0 --migrationPath=@star/system/migrations`，其中的 `@star`默认为`star-modules`目录。各功能的代码、建库脚本在`star-modules`下。插件的建库脚本，一般放置在`vendor`下，各模块的`migrations`目录。
## 然后是 branch 的选择
截至目前（2015年12月22日），原作的 master 分支依旧比 changhai 的分支更多 bug。可以进行代码比较。其中关于`dektrium`的应用，在 changhai 的分支更加完整。后面的内容随着本人开发而更新。
## 隐藏的坑
各个模块可能被编写为使用同一个表，可能带来字段的冲突。