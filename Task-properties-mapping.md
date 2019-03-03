You can map task properties from your server to gantt-elastic required properties by specifying `taskMapping` option.
For example you wish to change progress property to percent you can do it like this:
```javascript
taskMapping: {
      //id: 'id',
      //start: 'start',
      //label: 'label',
      //duration: 'duration',
      progress: 'percent',
      //type: 'type',
      //style: 'style',
      //collapsed: 'collapsed'
    },
```
Above example will map input task and convert it to gantt-elastic compatible task.

But inside gantt, progress property will be used (mapped from percent) and inside columns options, progress property should be used too.