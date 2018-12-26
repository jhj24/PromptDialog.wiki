<table>
  <tr>
    <td></td>
    <td>方法</td>
    <td>属性</td>
  </tr>
  <tr>
    <td rowspan="4">标题</td>
    <td>setTitle(title: String)</td>
    <td>文字</td>
  </tr>
  <tr>
    <td>setTitleColor(titleColor: Int)</td>
    <td>颜色</td>
  </tr>
  <tr>
    <td>setTitleSize(titleSize: Float)</td>
    <td>大小</td>
  </tr>
  <tr>
    <td>setTitleGravity(titleGravity: Int)</td>
    <td>Gravity</td>
  </tr>
  <tr>
    <td rowspan="4">Message</td>
    <td>setMessage(message: String)</td>
    <td>文字</td>
  </tr>
  <tr>
    <td>setMessageColor(messageColor: Int)</td>
    <td>颜色</td>
  </tr>
  <tr>
    <td>setMessageSize(messageSize: Float)</td>
    <td>大小</td>
  </tr>
  <tr>
    <td>setMessageGravity(messageGravity: Int)</td>
    <td>Gravity</td>
  </tr>
  <tr>
    <td rowspan="3">单选List</td>
    <td>setDataList(items: ArrayList<String>)</td>
    <td>普通单选</td>
  </tr>
  <tr>
    <td>setDataList(items: ArrayList<String>, textColor: Int)</td>
    <td>设置颜色单选</td>
  </tr>
  <tr>
    <td>setItemClickedListener(listener: OnItemClickListener)</td>
    <td>点击事件回调</td>
  </tr>
  
  <tr>
    <td rowspan="9">多选List</td>
    <td>setSelectedDataList(items: ArrayList<String>)</td>
    <td>多选数据源</td>
  </tr>
  <tr>
    <td>setSelectedItem(list: ArrayList<Int>)</td>
    <td>设置选中的Item</td>
  </tr>
  <tr>
    <td>setSelectedItemMax(maxNum: Int)</td>
    <td>最多选中个数</td>
  </tr>
 <tr>
    <td>setSelectedItemMin(minNum: Int)</td>
    <td>最少选中个数</td>
  </tr>
 <tr>
    <td>setItemImageSelected(@DrawableRes imageRes: Int)</td>
    <td>选中时的Image</td>
  </tr>
 <tr>
    <td>setItemImageUnSelected(@DrawableRes imageRes: Int)</td>
    <td>未选中时的Image</td>
  </tr>
 <tr>
    <td>setListSelectedListener(listener: OnItemSelectedListener)</td>
    <td rowspan="3">多选事件确定回调</td>
  </tr>
  <tr>
    <td>setListSelectedListener(text: String?, listener: OnItemSelectedListener)</td>
  </tr>
  <tr>
    <td>setListSelectedListener(text: String?, textColor: Int, listener: OnItemSelectedListener)</td>
  </tr>
  <tr>
    <td rowspan="2">自定义View</td>
    <td>setCustomLayoutRes(@LayoutRes resource: Int)</td>
    <td rowspan="2">自定义View</td>
  </tr>
  <tr>
    <td>setCustomLayoutRes(@LayoutRes resource: Int, listener: OnCustomListener)</td>
  </tr>
  <tr>
    <td rowspan="8">按钮</td>
    <td>setSubmitListener(listener: OnButtonClickedListener)</td>
    <td rowspan="3">确定回调</td>
  </tr>
  <tr>
    <td>setSubmitListener(text: String?, listener: OnButtonClickedListener)</td>
  </tr>
  <tr>
    <td>setSubmitListener(text: String?, textColor: Int, listener: OnButtonClickedListener)</td>
  </tr>
  <tr>
    <td>setCancelListener(listener: OnButtonClickedListener)</td>
    <td rowspan="3">取消回调</td>
  </tr>
  <tr>
    <td>setCancelListener(text: String?, listener: OnButtonClickedListener)</td>
  </tr>
  <tr>
    <td>setCancelListener(text: String?, textColor: Int, listener: OnButtonClickedListener)</td>
  </tr>
  <tr>
    <td>setButtonTextSize(size: Float)</td>
    <td>字体大小</td>
  </tr>
  <tr>
    <td>setDialogBottomSeparate(isSeparate: Boolean)</td>
    <td>按钮是否与内容分离</td>
  </tr>
  <tr>
    <td>背景</td>
    <td>setBackgroundResource(resource: Int)</td>
    <td>dialog背景</td>
  </tr>
  <tr>
    <td>Item</td>
    <td>setAlertTextSizeItem(float alertTextSizeItem)</td>
    <td>设置Item字体大小</td>
  </tr>
</table>