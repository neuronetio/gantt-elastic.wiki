## Task

Tasks are array of simple objects with some properties.

Every task object should contain this properties:
* `id {string|int}` - gantt-elastic will track changes in task array by this value
* `label {string}` - label which will be displayed inside chart or task list
* `start {string|int|Date}` - start property could be date string (ISO 8601) `'2018-10-04T21:00:00'`, milisecond timestamp (int) or Date
* `duration {int}` - how long will take to finish task in second - for one day = 24x60x60
* `progress {float|int}` - value from 0 to 100 (percent)
* `type {string}` - `project`, `milestone` or `task`
* `style {object}` - optional, you can look at CSS page of this wiki and grab some styles

## Change detection

You can modify task just by changing your input `tasks` object - gantt-elastic will watch this object and update accordingly.
But be careful what you are doing with tasks in other parts of your application because you might accidentally make a mess.

If you need add task after initialization - just use `tasks.push({/* your task data */})` - gantt-elastic will watch this array and update everything for you.

If you need remove task during execution use `tasks = tasks.filter(...)` method.

For full array change detection documentation go to [change detection](https://vuejs.org/v2/guide/list.html#Array-Change-Detection)

#### Example
working example of the code below can be found in examples folder [right here](https://github.com/neuronetio/gantt-elastic/blob/master/examples/vue.edit.html)

```javascript
// create instance
    const app = new Vue({
      components: {
        'gantt-elastic': GanttElastic
      },
      data: {
        tasks,
        options
      }
    });

    // gantt state which will be updated in realtime
    let ganttState;

    // listen to 'gantt-elastic-ready' or 'gantt-elastic.mounted' event
    // to get the gantt state for realtime modification
    app.$on('gantt-elastic-ready', (ganttElasticInstance) => {
      console.log('gantt-elastic ready!', ganttState);
    });

    // mount gantt to DOM
    app.$mount('#app');

    function update() {
      const row = document.getElementById('row').value;
      const name = document.getElementById('name').value;
      const value = document.getElementById('value').value;
      app.tasks[row][name] = value;
    }

    function deleteRow() {
      const row = Number(document.getElementById('delrow').value);
      app.tasks = ganttState.tasks.filter((task, index) => {
        if (index === row) {
          console.log('removing task', task, index)
        }
        return index !== row;
      });
    }
```