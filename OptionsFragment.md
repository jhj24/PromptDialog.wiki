<table>
  <tr>
    <td></td>
    <td>方法</td>
    <td>属性</td>
  </tr>
  <tr>
    <td rowspan="3">标题</td>
    <td>setTitle(title: String)</td>
    <td>标题</td>
  </tr>
  <tr>
    <td>setTitleSize(size: Float)</td>
    <td>大小</td>
  </tr>
  <tr>
    <td>setTitleColor(color: Int)</td>
    <td>颜色</td>
  </tr>
 <tr>
    <td rowspan="7">按钮</td>
    <td>setCancel(cancel: String)</td>
    <td>取消</td>
  </tr>
  <tr>
    <td>setCancelColor(@DrawableRes color: Int)</td>
    <td>取消背景色</td>
  </tr>
  <tr>
    <td>setSubmit(submit: String)(textSize: Float)</td>
    <td>确定</td>
  </tr>
  <tr>
    <td>setSubmitColor(@DrawableRes color: Int)</td>
    <td>确定背景色</td>
  </tr>
  <tr>
    <td>setButtonSize(size: Float)</td>
    <td>按钮字体大小</td>
  </tr>
  <tr>
    <td>setSubmitListener(listener: OnOptionsSelectedListener)</td>
    <td>确定回调</td>
  </tr>
  <tr>
    <td>setCancelListener(listener: OnOptionsSelectedListener)</td>
    <td>取消回调</td>
  </tr>
  <tr>
    <td rowspan="9">数据</td>
    <td>setPicker(optionsItems: ArrayList<T>)</td>
    <td rowspan="3">非关联数据源</td>
  </tr>
  <tr>
    <td>setPicker(options1Items: ArrayList<T>, options2Items: ArrayList<T>?)</td>
  </tr>
  <tr>
    <td>setPicker(options1Items: ArrayList<T>, options2Items: ArrayList<T>?, options3Items: ArrayList<T>?)</td>
  </tr>
  <tr>
    <td>setLinkedPicker(optionsItems: ArrayList<T>)</td>
    <td rowspan="3">关联数据源</td>
  </tr>
  <tr>
    <td>setLinkedPicker(options1Items: ArrayList<T>, options2Items: ArrayList<ArrayList<T>>?)</td>
  </tr>
  <tr>
    <td>setLinkedPicker(options1Items: ArrayList<T>, options2Items: ArrayList<ArrayList<T>>?, options3Items: ArrayList<ArrayList<ArrayList<T>>>?)</td>
  </tr>
  <tr>
    <td>setSelectOptions(option1: Int)</td>
    <td rowspan="3">设置选中的Position</td>
  </tr>
  <tr>
    <td>setSelectOptions(option1: Int, option2: Int)</td>
  </tr>
  <tr>
    <td>setSelectOptions(option1: Int, option2: Int, option3: Int)</td>
  </tr>
  <tr>
    <td rowspan="14">滚轮</td>
    <td>setTextColorCenter(color: Int)</td>
    <td>分割线之间的文字的颜色</td>
  </tr>
  <tr>
    <td>setTextColorOut(color: Int)</td>
    <td>分割线之外的文字的颜色</td>
  </tr>
  <tr>
    <td>setOptionsTextGravity(gravity: Int)</td>
    <td>选项文字Gravity</td>
  </tr>
  <tr>
    <td>setOptionsTextSize(size: Float)</td>
    <td>选项文字大小</td>
  </tr>
  <tr>
    <td>setLabels(label1: String?, label2: String?, label3: String?)</td>
    <td>选项单位</td>
  </tr>
  <tr>
    <td>setOnlyCenterLabel(centerLabel: Boolean)</td>
    <td>是否只显示分割线之间的选项的单位</td>
  </tr>
  <tr>
    <td>setCyclic(cyclic: Boolean)</td>
    <td>滚轮是否循环滚动</td>
  </tr>
  <tr>
    <td>setShowItemNum(num: Int)</td>
    <td>设置滚轮显示Item个数</td>
  </tr>
  <tr>
    <td>setDividerType(type: DividerType)</td>
    <td>分割线类型</td>
  </tr>
  <tr>
    <td>setDividerColor(color: Int)</td>
    <td>分割线颜色</td>
  </tr>
  <tr>
    <td>setTextXOffset(offset: Int)</td>
    <td>分割线颜色</td>
  </tr>
  <tr>
    <td>setTextXOffset(offset: Int)</td>
    <td>设置x轴偏移量</td>
  </tr>
  <tr>
    <td>setItemsSpacingRatio(@FloatRange(from = 1.0, to = 2.0) spacingRatio: Float)</td>
    <td>设置间距倍数</td>
  </tr>
  <tr>
    <td>setExtraHeight(height: Int)</td>
    <td>设置条目额外高度</td>
  </tr>
  <tr>
    <td rowspan="2">背景色</td>
    <td>setTopBarBackgroundResource(resource: Int)</td>
    <td>设置TopBar的背景色</td>
  </tr>
  <tr>
    <td>setOptionsBackgroundResource(resource: Int)</td>
    <td>设置滚轮的背景色</td>
  </tr>
</table>









