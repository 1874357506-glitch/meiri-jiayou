每日加油 v2.0

更新内容：
- 手机优先布局，最大宽度 480px，底部固定导航并适配安全区域。
- 每日习惯、成长任务、猫咪喂食/换水/清理猫砂及自定义任务统一为可勾选清单。
- 勾选时有缩放/弹跳动画、完成状态变化和轻提示。
- 可添加自定义任务、成长任务和猫咪。
- 保留旧版 localStorage 键名 meiri-jiayou-data，并兼容原有 habits/tasks/cats/checks/catNotes/schedule 数据。
- 升级 Service Worker 缓存版本，自动清理旧缓存。

部署更新：
1. 解压本压缩包。
2. 打开 GitHub 仓库 meiri-jiayou。
3. 上传并覆盖根目录中的全部 6 个文件（index.html、sw.js、manifest.webmanifest、icon-192.png、icon-512.png、README.txt）。
4. 提交更改后，等待 GitHub Pages 自动部署。
5. 手机打开原应用网页，刷新一次；如仍显示旧版，完全关闭浏览器标签页后重新打开，或稍等片刻再刷新。

数据说明：应用数据仍保存在当前浏览器本地。升级前建议先在旧版导出备份。新版本保留旧数据结构，首次加载会继续读取原有记录。

注意：作息通知仍受浏览器后台运行和 Android 系统省电影响，不能保证应用完全关闭后准时提醒。
