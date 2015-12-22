# first step
## 首先要说明的是,这个网站模板的许多插件都是在数据库配置才能运行的。
当执行 `yii migrate`的时候，会执行 `console/migrations`中的建库脚本。建议整理`vendor`下，需要进行 migration 的脚本，放在`console/migrations`以便一次完成。
## 然后是 branch 的选择
截至目前（2015年12月22日），原作的 master 分支依旧比 changhai 的分支更多 bug。可以进行代码比较。其中关于`dektrium`的应用，在 changhai 的分支更加完整。后面的内容随着本人开发而更新。