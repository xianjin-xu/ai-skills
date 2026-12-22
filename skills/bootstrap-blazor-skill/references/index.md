## 跨组件提示
- **标签参数**: Input/Select/DateTimePicker/Textarea 等表单组件用 `DisplayText`（无 `Label` 参数），详见组件目录下的 Label.md
- **本地化**: 项目有 `Locales/*.json` → `DisplayText="@null"` 自动解析，详见 `references/localization.md`

## Bootstrap Blazor 组件的快速索引。
1. 根据用户需求，从下方找到需要使用的组件。
2. 使用 `read_file` 工具读取详细文档: `C:\Users\{Username}\.bootstrap-blazor-docs\components\{ComponentName}.md` (Windows) 或 `/Users/{username}/.bootstrap-blazor-docs/components/{ComponentName}.md` (Mac)
3. **只读取用户明确需要的组件，不要一次性读取所有组件**

组件名 | 用途
------|------
Affix | 固钉
Alert | 警告提示
Anchor | 锚点
AnchorLink | 锚点链接
AutoComplete | 自动完成
AutoFill | 自动填充
Avatar | 头像
AvatarUpload | 头像上传
Badge | 徽章
Breadcrumb | 面包屑
Button | 按钮
ButtonUpload | 按钮上传
Calendar | 日历
Camera | 摄像头
Captcha | 验证码
Card | 卡片
CardUpload | 卡片上传
Carousel | 轮播
Cascader | 级联选择
Checkbox | 复选框
CheckboxList | 复选框列表
Circle | 进度环
ClockPicker | 时钟选择器
Collapse | 折叠面板
ColorPicker | 颜色选择器
Console | 控制台
ContextMenu | 右键菜单
CountUp | 数字动画
DateTimePicker | 日期时间选择器
DateTimeRange | 日期时间范围
Dialog | 对话框
Display | 数据展示
Divider | 分割线
DragDrop | 拖放
Drawer | 抽屉
Dropdown | 下拉菜单
DropdownWidget | 下拉组件
Editor | 富文本编辑器
EditorForm | 编辑表单
Empty | 空状态
ExportPdfButton | 导出PDF
FileIcon | 文件图标
Filters | 筛选器
FlipClock | 翻牌时钟
FloatingLabel | 浮动标签
Footer | 页脚
FullScreen | 全屏
Gantt | 甘特图
GoTop | 回到顶部
GroupBox | 分组框
Handwritten | 手写签名
HtmlTag | HTML标签
Icon | 图标
IFrame | 内嵌框架
ImageCropper | 图片裁剪
ImageViewer | 图片查看器
Input | 输入框
InputGroup | 输入组
InputUpload | 输入上传
IntersectionObserver | 交叉观察器:滚动使元素可见使触发组件回调,用于数据懒加载
IpAddress | IP地址
JitViewer | JIT文件预览器
Label | 标签
Layout | 布局
Light | 灯光效果
ListGroup | 列表组
ListView | 列表视图
Logout | 登出
Marquee | 跑马灯
Mask | 遮罩
Menu | 菜单
Mermaid | Mermaid图表
Message | 消息提示
MindMap | 思维导图
Modal | 模态框
ModalDialog | 模态对话框
MultiSelect | 多选
Nav | 导航
Navbar | 导航栏
NetworkMonitor | 网络监控
OfficeViewer | Office查看器
Pagination | 分页
PdfReader | PDF阅读器
PdfViewer | PDF查看器
Player | 播放器
PopConfirm | 气泡确认
Popover | 气泡卡片
Print | 打印
Progress | 进度条
PulseButton | 脉冲按钮
QRCode | 二维码
QueryBuilder | 查询构建器
Radio | 单选框
Rate | 评分
Reconnector | 重连器
Repeater | 重复器
RibbonTab | 功能区选项卡
Row | 行布局
Scroll | 滚动
Search | 搜索
SearchDialog | 搜索对话框
Segmented | 分段器
Select | 下拉选择
SelectObject | 对象选择
SelectTable | 表格选择
SelectTree | 树形选择
SignaturePad | 签名板
Skeleton | 骨架屏
Slider | 滑块
Speech | 语音
Spinner | 加载指示器
Split | 分割布局
Stack | 弹性布局
Step | 步骤条
SweetAlert | 甜美弹窗
Switch | 开关
SwitchButton | 切换按钮
Tab | 选项卡
Table | 表格
Tag | 标签
Textarea | 多行文本
ThemeProvider | 主题提供者
Timeline | 时间线
TimePicker | 时间选择器
Timer | 计时器
Toast | 吐司通知
Toggle | 切换按钮
Toolbar | 工具栏
Tooltip | 工具提示
Transcription | 转录
Transfer | 穿梭框
Transition | 过渡动画
Tree | 树形控件
TreeView | 树形视图
Typed | 打字效果
UniverSheet | 表格编辑器
Upload | 上传
ValidateForm | 验证表单
Waterfall | 瀑布流
Watermark | 水印

---

## 深入参考
- **全局配置** → `references/global-option.md`（调整组件默认行为：弹窗大小、Table 列宽、Toast 时长等）
- **样式与工具类** → `references/css-cheatsheet.md`（Bootstrap 5.3 工具类、断点、间距、Flex、颜色主题、`--bb-*` / `--bs-*` 变量覆盖、组件参数与 class 映射）