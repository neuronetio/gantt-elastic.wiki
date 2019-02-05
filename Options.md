Almost everything in gantt-elastic is based on configuration.
Gantt-elastic will take this options and basing on them it will render all views.
You can change this options during execution too - gantt-elastic will watch them.

Gantt-elastic is not yet released so some options may change or dissapear (some will be added for sure).

```javascript
{
    style,
    title: {
      label: "gantt-elastic",
      html: false
    },
    width: 0,
    height: 0,
    maxRows: 20,
    scope: {
      before: 1,
      after: 1
    },
    row: {
      height: 24,
      showText: true
    },
    treeText: {
      offset: 0,
      xPadding: 10
    },
    progress: {
      width: 20,
      height: 6,
      pattern: true,
      bar: false,
    },
    taskList: {
      display: true,
      columns: [{
        id: 0,
        label: "ID",
        value: "id",
        width: 40,
      }],
      resizerWidth: 0,
      percent: 100,
    },
    calendar: {
      showWorkingDays: true,
      workingDays: [1, 2, 3, 4, 5],
      gap: 6,
      height: 0,
      hour: {
        height: 20,
        display: true,
        format: {
          long (date) {
            return dayjs(date)
              .locale(userOptions.locale.code)
              .format("HH:mm");
          },
          medium (date) {
            return dayjs(date)
              .locale(userOptions.locale.code)
              .format("HH:mm");
          },
          short (date) {
            return dayjs(date)
              .locale(userOptions.locale.code)
              .format("HH");
          }
        }
      },
      day: {
        height: 20,
        display: true,
        format: {
          long (date) {
            return dayjs(date)
              .locale(userOptions.locale.code)
              .format("DD dddd");
          },
          medium (date) {
            return dayjs(date)
              .locale(userOptions.locale.code)
              .format("DD ddd");
          },
          short (date) {
            return dayjs(date)
              .locale(userOptions.locale.code)
              .format("DD");
          }
        }
      },
      month: {
        height: 20,
        display: true,
        format: {
          short (date) {
            return dayjs(date)
              .locale(userOptions.locale.code)
              .format("MM");
          },
          medium (date) {
            return dayjs(date)
              .locale(userOptions.locale.code)
              .format("'YY MMM");
          },
          long (date) {
            return dayjs(date)
              .locale(userOptions.locale.code)
              .format("YYYY MMMM (MM)");
          }
        }
      }
    },
    locale: {
      code: "en",
      Now: "Now",
      "X-Scale": "Zoom-X",
      "Y-Scale": "Zoom-Y",
      "Task list width": "Task list",
      "Before/After": "Expand",
      "Display task list": "Show task list"
    }
  }
```