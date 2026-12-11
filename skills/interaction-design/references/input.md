# 输入与人体工学

## 手势识别与提交

- **触摸容差**。按下后先保留候选状态。超过适合设备和任务的移动阈值再进入拖动。分别校准手指、鼠标和笔。
- **滞回机制**。进入和退出同一状态使用不同阈值，防止阈值附近来回抖动。适合拖放目标和吸附档位。
- **输入缓冲**。只在有明确延迟窗口时缓存仍有意义的输入。界定过期、替换和取消规则，离开对象或模式时清理。
- **手势消歧**。把位移、时间、指针数和输入类型纳入同一手势判定。长按、拖动或滚动一旦成立，清掉互斥动作的候选状态。
- **指针捕获**。需要连续追踪的自定义拖拽按 `pointerId` 捕获。处理 `pointerup`、`pointercancel` 和 `lostpointercapture`，清理预览与临时状态。
- **指针取消**。普通按钮遵循原生激活语义，保留按下后移出再松手的反悔路径。自定义拖拽只在有效放置时提交，并按任务提供取消或撤销。
- **触觉反馈**。使用平台已有的档位或确认提示并遵循系统设置。无振动时仍能从视觉或声音判断结果。
- **轴向锁定**。位移和主轴方向都明确后再锁定。在页面内横滑时保留纵向滚动与缩放，按需声明 `touch-action`。
- **悬停意图**。只有支持悬停的设备使用停留或轨迹判断。关键操作另有点击、触摸和键盘入口。
- **安全三角**。父项移向子菜单时，用有限的容错区维持当前子菜单。离开容错区或停止接近后及时切换。

## 滚动与选择

- **惯性滚动**。优先让系统或浏览器处理速度、减速与反向接管。确需自定义画布时保持手势可打断。
- **滚动吸附**。优先使用平台吸附能力。内容可能长于视口时测试是否能访问中间区域。必要时选择宽松吸附。
- **橡皮筋效应**。优先保留平台原生边界反馈。自定义回弹时保持边界清晰，并检查减弱动态效果。
- **磁吸档位**。让档位可预测且可越过。与滞回配合，提供微调或精确数值输入。
- **滚动穿透遏制**。对需要隔离的内层滚动区域测试 `overscroll-behavior`。弹窗还要单独验证背景交互与焦点限制。

## 命中与可达

- **热区扩展**。将图标周边留白计入点击区，用相邻控件边界和实际命中位置验证。
- **菲茨定律**。通过增大常用目标、缩短操作起点到目标的距离，降低精细指向负担。
- **导引定律**。增加拖放通道、子菜单过渡区域或调整锚点，减轻狭长轨迹中的误触成本。
- **无限边缘**。只在系统指针确实受边缘约束时利用边缘。多屏、浮窗、触摸与系统手势边缘要单独验证。
- **拇指热区**。单手频繁操作放在容易触达的位置，检查两种握持手和底部系统区域。
- **最小触控目标**。Apple HIG 将 iOS/iPadOS 的 44 × 44 pt 列为默认尺寸，28 × 28 pt 列为最小尺寸。优先让高频、难触达或高代价操作获得更宽裕的热区。Web 按项目适用的 WCAG 水平检查。WCAG 2.2 AA 的 2.5.8 使用 24 × 24 CSS px 并有间距等例外，AAA 的 2.5.5 使用 44 × 44 CSS px 并有其适用例外。
- **双手非对称分工**。在绘图和编辑场景让一手移动或设基准，另一手微调。核心任务保留单手或非手势路径。
- **非拖动操作**。提供可点击的移动、重排或目的地选择，并单独验证键盘操作。适用时按 WCAG 2.5.7 检查单指针、非拖动路径及例外。

## 验证

从手势起点测试点按、临界抖动、往返跨阈值、斜滑、按下拖出再松手、滚动接管后取消和拖到容器外。用触屏实际点相邻目标，用键盘或单次点击复核核心任务，并测试弹窗滚到底时外层是否移动。

## 来源

- [Apple HIG 手势](https://developer.apple.com/design/human-interface-guidelines/gestures) · [触觉](https://developer.apple.com/design/human-interface-guidelines/playing-haptics) · [无障碍控件尺寸](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- [W3C WCAG 2.2 输入方式](https://www.w3.org/TR/WCAG22/#input-modalities) · [目标尺寸 AA](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) · [目标尺寸 AAA](https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html) · [Pointer Events](https://www.w3.org/TR/pointerevents3/)
- [CSS Scroll Snap](https://www.w3.org/TR/css-scroll-snap-1/) · [CSS Overscroll Behavior](https://www.w3.org/TR/css-overscroll-1/)
- [Fitts 的指向研究](https://lab.brainonfire.net/drop/Paul%20Fitts%201954.pdf#page=1) · [Accot 与 Zhai 的导引研究](https://chi1997.acm.org/proceedings/paper/ja.html)
