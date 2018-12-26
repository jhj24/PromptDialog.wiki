### Builder构建

<table>
  <tr>
    <td>方法</td>
    <td>属性</td>
  </tr>
  <tr>
    <td>setLayoutRes(res: Int)</td>
    <td>布局</td>
  </tr>
  <tr>
    <td>setLayoutRes(res: Int, listener: OnCustomListener)</td>
    <td>布局</td>
  </tr>
  <tr>
    <td>setCanceledOnTouchOutSide(cancel: Boolean)</td>
    <td>点击其他位置PopWindow是否消失</td>
  </tr>
  <tr>
    <td>setAnimation(anim: Int)</td>
    <td>设置动画</td>
  </tr>
  <tr>
    <td>setBackgroundAlpha(alpha: Float)</td>
    <td>透明度</td>
  </tr>
  <tr>
    <td>setClippingEnable(isClipEnable: Boolean)</td>
    <td>默认情况下，窗口被剪切到屏幕边界,当设置为false时，弹出的popupWindow可以超出屏幕</td>
  </tr>
  <tr>
    <td>setOnDismissListener(dismissListener: PopupWindow.OnDismissListener)</td>
    <td>PopWindow消失监听</td>
  </tr>
  <tr>
    <td>build()</td>
    <td>构建PopWindow</td>
  </tr>
</table>

### PopWindow
<table>
  <tr>
    <td>getHeight()</td>
    <td>PopWindow高度</td>
  </tr>
  <tr>
    <td>getWidth()</td>
    <td>PopWindow宽度</td>
  </tr>
  <tr>
    <td>showAsDropDown(view: View)</td>
    <td>显示View的左下位置</td>
  </tr>
  <tr>
    <td>showAsDropDown(view: View, xOff: Int, yOff: Int)</td>
    <td>根据偏移量设置显示位置</td>
  </tr>
  <tr>
    <td>setAtLocation(view: View, gravity: Int, x: Int, y: Int)</td>
    <td>设置弹出位置</td>
  </tr>
</table>








