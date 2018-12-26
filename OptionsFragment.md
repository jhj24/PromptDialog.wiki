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
    <td rowspan="9">数据源</td>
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
</table>


setTopBarBackgroundResource(resource: Int)
setOptionsBackgroundResource(resource: Int)
setOptionsTextSize(size: Float)
setOnlyCenterLabel(centerLabel: Boolean)
setDividerColor(color: Int)
setTextColorOut(color: Int)
setTextColorCenter(color: Int)
setOptionsTextGravity(gravity: Int)
setDividerType(type: DividerType)
setShowItemNum(num: Int)
setLabels(label1: String?, label2: String?, label3: String?)
setCyclic(cyclic: Boolean)
setTextXOffset(offset: Int)
setItemsSpacingRatio(@FloatRange(from = 1.0, to = 2.0) spacingRatio: Float)
setExtraHeight(height: Int)




