### MFXDatePickers

* Styleclass: mfx-date-picker
* Stylesheets: mfx-datepicker.css

### Properties
| Property           | Description                                                     | Type    | CSS Declaration            | Values (specified only for CSS)          |
|--------------------|-----------------------------------------------------------------|---------|----------------------------|------------------------------------------|
| pickerColor        | Specifies the main color of the date picker and its content     | Paint   | -mfx-main-color            | Any CSS color except gradients           |
| lineColor          | Specifies the line color of the date picker                     | Paint   | -mfx-line-color            | Any CSS color, gradients should work too |
| colorText          | Specifies if the date picker text should be colored too         | Boolean | -mfx-color-text            | true or false                            |
| closeOnDaySelected | Specifies if the date picker popup should close on day selected | Boolean | -mfx-close-on-day-selected | true or false                            |
| animateCalendar    | Specifies if the month change should be animated                | Boolean | -mfx-animate-calendar      | true or false                            |

&nbsp;

To customize the calendar you can take a look at these classes: MFXDatePickerContent, MFXDateCell
