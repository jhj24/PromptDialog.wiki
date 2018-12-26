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
    <td rowspan="4">标题</td>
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

</table>


|方法|属性
|---|--- 
setDialogBottomSeparate(isSeparate: Boolean)|按钮是否与内容分离
setBackgroundResource(resource: Int)|dialog背景

setDataList(items: ArrayList<String>)|单选DataList
setDataList(items: ArrayList<String>, textColor: Int)|单选DataList，可设置颜色
setSelectedDataList(items: ArrayList<String>)|多选DataList
setSelectedItem(list: ArrayList<Int>)|设置多选选中的Item
setSelectedItemMax(@IntRange(from = 0) maxNum: Int)|多选最多选择个数
setSelectedItemMin(@IntRange(from = 0) minNum: Int)|多选最少选中个数
setItemImageSelected(@DrawableRes imageRes: Int)|多选选中的背景
setItemImageUnSelected(@DrawableRes imageRes: Int)|多选未选中的背景
setListSelectedListener(listener: OnItemSelectedListener)|多选确定回调
setListSelectedListener(text: String?, listener: OnItemSelectedListener)|多选确定回调
setListSelectedListener(text: String?, textColor: Int, listener: OnItemSelectedListener) |多选确定回调
setItemClickedListener(listener: OnItemClickListener)|单选点击事件
setCustomLayoutRes(@LayoutRes resource: Int)|自定义View
setCustomLayoutRes(@LayoutRes resource: Int, listener: OnCustomListener)|自定义View
setButtonTextSize(size: Float)|确认取消字体大小
setSubmitListener(listener: OnButtonClickedListener)|确定回调
setSubmitListener(text: String?, listener: OnButtonClickedListener)|确定回调
setSubmitListener(text: String?, textColor: Int, listener: OnButtonClickedListener)|确定回调
setCancelListener(listener: OnButtonClickedListener)|取消回调
setCancelListener(text: String?, listener: OnButtonClickedListener)|取消回调
setCancelListener(text: String?, textColor: Int, listener: OnButtonClickedListener)|取消回调