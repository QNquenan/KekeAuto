![KekeAuto](https://socialify.git.ci/QNquenan/KekeAuto/image?custom_description=%E5%8F%AF%E5%8F%AF%E8%8B%B1%E8%AF%AD%E8%87%AA%E5%8A%A8%E7%AD%94%E9%A2%98+%7C+%E6%90%BA%E6%82%AC%E6%B5%AE%E9%9D%A2%E6%9D%BF%E3%80%81%E8%87%AA%E5%8A%A8%E8%BF%9E%E5%85%B3%E7%9A%84+Tampermonkey+%E8%84%9A%E6%9C%AC&description=1&font=JetBrains+Mono&forks=1&issues=1&language=1&name=1&owner=1&pattern=Brick+Wall&pulls=1&stargazers=1&theme=Light)

# 🎧 可可英语自动答题

Tampermonkey 用户脚本，为[可可英语背单词](https://bdc.kekenet.com/)提供自动答题功能。

## 功能

- **自动标熟** — 进入单词列表后自动将前 10 个标为已熟，缓存其余单词用于答题
- **自动答题** — 选择题自动匹配选项，填空题自动敲键盘拼写 + 提交
- **自动连关** — 答完当前关卡后自动点击"下一关"继续
- **暂停/继续** — 同关卡内可随时暂停和恢复
- **悬浮控制面板** — 白底圆角面板，可拖拽，显示答题进度、题目和匹配结果
- **字体大小可调** — 面板支持 11/13/15 三档字号
- **响应式** — 适配手机和桌面，触摸/鼠标拖拽均支持

## 安装

1. 安装 [Tampermonkey](https://www.tampermonkey.net/) 浏览器扩展
2. 打开 `KekeAuto.user.js`，Tampermonkey 会自动识别并提示安装
3. 或手动创建新脚本，复制全部代码粘贴

## 使用

1. 访问 [可可英语背单词](https://bdc.kekenet.com/) 的任意关卡页面
2. 页面右上角会出现 **🎧 可可答题** 悬浮面板
3. 点击 **开始答题**：
   - 脚本自动将前 10 个单词标熟
   - 缓存剩余单词（word + 中文释义）
   - 自动点击"开始答题"进入答题界面
   - 逐题匹配并作答
4. 点击 **暂停** 可临时停止答题（填空会被中断），再次点击 **继续** 恢复
5. 点击 **停止** 结束本次答题

## 技术说明

- `@match`：`https://bdc.kekenet.com/*`
- 运行时机：`document-idle`
- 使用 `MutationObserver` 监听 DOM 动态变化
- 填空题通过解析 `fill-space` childNodes 定位缺失字母
- 中文匹配先双向 includes 去空格，失败后回退到英文模板匹配
- 连关通过检测考试页面消失 + 轮询 `.res-btn-next` 实现，含 Vue 水合等待

## License

MIT
