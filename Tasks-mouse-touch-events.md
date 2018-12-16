Each task will emit most of mouse and touch events to gantt-elastic instance.

#### Available events
- click
- mouseenter
- mouseover
- mouseout
- mousedown
- mouseup
- mousewheel
- touchstart
- touchmove
- touchend

Events are fired separately for each of task type (task, milestone, project).

To react on those events you need to listen `gantt-elastic-chart-(task type)-(event name)` where `(task type)` is `task`,`milestone` or `project` and `(event name)` is `click`, `touchstart`, `mouseup` and so on...

When event is fired, you will get original `event` and task `data` as one function argument (one object).
`event` is original event and `data` is task which is clicked or hovered etc.

You can show some popup or modal when some event occurs.

For example

```javascript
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
    let ganttState, ganttInstance;

    // listen to 'gantt-elastic.ready' or 'gantt-elastic.mounted' event
    // to get the gantt state for realtime modification
    app.$on('gantt-elastic-ready', (ganttElasticInstance) => {
      ganttInstance = ganttElasticInstance;
      ganttState = ganttElasticInstance.state;

      // listen to task click event
      ganttInstance.$on('gantt-elastic-chart-task-click', ({ event, data }) => {
        console.log('task clicked!', { event, data })
      });
      // listen to milestone click event
      ganttInstance.$on('gantt-elastic-chart-milestone-click', ({ event, data }) => {
        console.log('milestone clicked!', { event, data })
      });
      // listen to project click event
      ganttInstance.$on('gantt-elastic-chart-project-click', ({ event, data }) => {
        console.log('project clicked!', { event, data })
      });

      console.log('gantt-elastic ready!', ganttState);
    });
```

If you are running vue app just listen those events on gantt-elastic component.

`<gantt-elastic @gantt-elastic-chart-task-click="onTaskClick"></gantt-elastic>`

If you are using bundled version

```javascript
let ganttElastic;
const app = GanttElastic.mount({
    el: '#gantt', // <- your container id
    tasks: tasks,
    options: options
});
app.$on('gantt-elastic-ready', (instance)=>{
     ganttElastic = instance;
     ganttElastic.$on('gantt-elastic-chart-task-click',({event, data})=>{
      console.log("task clicked! let's do some crazy shit!", {event, data});
    });
});
```