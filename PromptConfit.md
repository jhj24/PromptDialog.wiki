<table>
  <tr>
    <td></td>
    <td>方法</td>
    <td>属性</td>
    <td>默认值</td>
  </tr>
  <tr>
    <td rowspan="16">AlertFragment</td>
    <td>alertTextSizeTitle</td>
    <td>title大小</td>
    <td>22f</td>
  </tr>
  <tr>
    <td>alertTextSizeItemTitle</td>
    <td>item的title大小</td>
    <td>15f</td>
  </tr>
  <tr>
    <td>alertTextSizeMessage</td>
    <td>Message字体大小</td>
    <td>15f</td>
  </tr>
  <tr>
    <td>alertTextSizeButton</td>
    <td>Button字体大小</td>
    <td>18f</td>
  </tr>
  <tr>
    <td>alertTextSizeItem</td>
    <td>Item字体大小</td>
    <td>15f</td>
  </tr>
  <tr>
    <td>alertTextColorTitle</td>
    <td>普通Title颜色</td>
    <td>Color.BLACK</td>
  </tr>
  <tr>
    <td> alertTextColorItemTitle</td>
    <td>Item的Title颜色</td>
    <td>Color.GRAY</td>
  </tr>
  <tr>
    <td>alertTextColorMessage</td>
    <td>Message颜色</td>
    <td>Color.BLACK</td>
  </tr>
  <tr>
    <td>alertTextColorSubmit</td>
    <td>确定按钮字体颜色</td>
    <td>Color.RED</td>
  </tr>
  <tr>
    <td>alertTextColorCancel</td>
    <td>取消按钮字体颜色</td>
    <td>Color.RED</td>
  </tr>
  <tr>
    <td>alertTextColorItem</td>
    <td>item字体默认颜色</td>
    <td>Color.RED</td>
  </tr>
  <tr>
    <td>alertItemImageSelected</td>
    <td>多选item选中Image</td>
    <td>R.drawable.icon_choice;</td>
  </tr>
  <tr>
    <td>alertItemImageUnselected</td>
    <td>多选item未选中Image</td>
    <td>R.drawable.icon_choice_no;</td>
  </tr>
  <tr>
    <td>alertTextGravityTitle</td>
    <td>Title的Gravity</td>
    <td>Gravity.CENTER</td>
  </tr>
  <tr>
    <td>alertTextGravityMessage</td>
    <td>Message的Gravity</td>
    <td>Gravity.CENTER</td>
  </tr>
  <tr>
    <td>alertBackgroundResource</td>
    <td>Dialog背景</td>
    <td>R.drawable.bg_dialog_corner</td>
  </tr>
</table>




    //LoadingFragment 和 PercentFragment 共同属性
    private float textSizeMessage = MESSAGE_TEXT_SIZE;
    private float circleWidth = CIRCLE_WIDTH;
    private int circleRadius = CIRCLE_RADIUS;
    private int blackStyleTextColor = BLACK_STYLE_TEXT_COLOR;
    private int blackStyleCircleColor = BLACK_STYLE_CIRCLE_COLOR;
    private int blackStyleCircleBottomColor = BLACK_STYLE_CIRCLE_BOTTOM_COLOR;
    private int blackStyleBackground = BLACK_STYLE_BACKGROUND;
    private int whiteStyleTextColor = WHITE_STYLE_TEXT_COLOR;
    private int whiteStyleCircleColor = WHITE_STYLE_CIRCLE_COLOR;
    private int whiteStyleCircleBottomColor = WHITE_STYLE_CIRCLE_BOTTOM_COLOR;
    private int whiteStyleBackground = WHITE_STYLE_BACKGROUND;

    //LoadingFragment
    private LoadingFragment.LoadingStyle loadingStyle = LOADING_STYLE;

    //PercentFragment
    private float scaleSize = SCALE_SIZE;
    private int maxProgress = MAX_PROGRESS;
    private int blackStyleScaleColor = BLACK_STYLE_SCALE_COLOR;
    private int whiteStyleScaleColor = WHITE_STYLE_SCALE_COLOR;


    //OptionsFragment 和 TimeFragment 共同属性
    private float pickerTextSizeTitle = PICKER_TEXT_SIZE_TITLE;
    private float pickerTextSizeButton = PICKER_TEXT_SIZE_BOTTON;
    private float pickerTextSizeCenter = PICKER_TEXT_SIZE_CENTER;
    private int pickerTextColorTitle = PICKER_TEXT_COLOR_TITLE;
    private int pickerTextColorButton = PICKER_TEXT_COLOR_BUTTON;
    private int pickerTextColorCenter = PICKER_TEXT_COLOR_CENTER;
    private int pickerTextColorOUT = PICKER_TEXT_COLOR_OUT;
    private int pickerTopBarBackground = PICKER_TOP_BAR_BACKGROUND;
    private int pickerOptionsBackground = PICKER_OPTIONS_BACKGROUND;
    private DividerType pickerDividerType = PICKER_DIVIDER_TYPE;
    private int pickerDividerColor = PICKER_DIVIDER_COLOR;
    private int pickerItemNum = PICKER_SHOW_ITEM_NUM;
    private float pickerLineSpacingRatio = PICKER_LINE_SPACEING_RATIO;
    private int pickerExtraHeight = PICKER_EXTRA_HEIGHT;
    private int pickerXOffset = PICKER_X_OFFSET;
    private int pickerOptionsTextGravity = PICKER_OPTIONS_TEXT_GRAVITY;

    private Calendar timeStartCalendar;
    private Calendar timeEndCalendar;