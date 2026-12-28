# 两个底部 Popup 的点击复现

关联 [AntmJS/vantui#729](https://github.com/AntmJS/vantui/issues/729)。这个目录只存在于验证分支。

| 主干 a5818d3 | 修复 4cbabd4 |
| --- | --- |
| ![底层仍亮着](./before.png) | ![上层遮罩盖住底层](./after.png) |

## 复现步骤

在相同的层叠上下文中，先显示高度 310px 的底部弹窗 A，再打开紧随其后的底部弹窗 B，高度 140px。两者都保留默认遮罩，不传 `zIndex`。下面是简化示例。

```tsx
import { useState } from 'react'
import { View } from '@tarojs/components'
import { Popup } from '@antmjs/vantui'

export default function PopupPair() {
  const [show, setShow] = useState(false)
  return (
    <>
      <Popup show position="bottom" style={{ height: '310px' }}>
        <View style={{ height: '100%' }} onClick={() => {
          console.log('A')
          setShow(true)
        }}>
          打开第二层
        </View>
      </Popup>
      <Popup
        show={show}
        position="bottom"
        style={{ height: '140px' }}
        onClickOverlay={() => console.log('B overlay')}
        onClose={() => setShow(false)}
      >
        <View onClick={() => console.log('B')}>第二层</View>
      </Popup>
    </>
  )
}
```

点 A 打开 B。待过渡结束，点击距离视口底部 230px、横向居中的位置。

* 修改前会再次打印 A，B 还留在原处。
* 修改后会打印 B overlay 并关闭 B。再点击同一点才会触发 A。

## 实测

使用仓库源码和编译后的 Less，React 18.2、Taro 3.5.7 H5 的 View 和 Stencil 自定义元素。轻量测试页固定路由、模拟 pxTransform，Portal 使用 ReactDOM。Playwright 驱动 Chromium 153，以 390 × 844 触控和 1280 × 800 鼠标操作。截图来自测试页，底层和顶层分别标成 FIRST PANEL 和 SECOND PANEL。未运行完整 Taro 应用和小程序。

| 条件 | 实测结果 |
| --- | --- |
| 默认 | 点击命中对象从 A 的内容变成 B 的遮罩。B 的内容仍可点，B 关闭后 A 可操作 |
| 只改 `--popup-z-index` | 弹窗和自带遮罩同步使用 1345 |
| 同时传两个主题变量 | 遮罩 1350，内容 1360，继续尊重指定的大小关系 |
| B 指定 `zIndex` 为 1250 或 0 | B 的内容与遮罩都沿用传入值 |
| `overlayStyle` 指定 1150，B 的 `zIndex` 为 1250 | B 的遮罩为 1150，内容为 1250 |
| `overlay={false}` | B 无遮罩，仍可直接操作 A |
| `closeOnClickOverlay={false}` | 点击遮罩触发 B 的遮罩回调，保持显示 |
| `lockScroll={false}` 或两个弹窗均启用 `rootPortal` | 由 B 的遮罩接收点击并关闭 B |
| 独立 Overlay | 默认层级仍为 1000 |

本次修复按 DOM 顺序排列同层元素。若要指定与 DOM 顺序不同的优先级，仍可给弹窗设置不同的 `zIndex`。不同祖先创建的独立层叠上下文不在本次验证范围内。
