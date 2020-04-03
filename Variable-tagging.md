Variable tagging allows developers to hint jbpm for extra behaviour to a specific process variable. Tags can be used by process or case instances. Tags are simple String values that are added as metadata to a specific variable. A process/case instance variable can have multiple tags associated with it.
By default, jbpm supports a few out-of-the-box tags, but you're not limited to those. You can also create your own.

## Out-of-the-box tags

### Possible values:
* **required** - A process variable tagged as _required_, instructs the Kogito engine that once starting a new instance, this variable must be supplied. Otherwise, a +VariableViolationException+ is thrown.
* **readonly** - A process variable tagged as _readonly_, can only be set once during the process instance execution. If at any time, there is an attempt to change its value, a +VariableViolationException+ is thrown.

## Custom tags
As a developer, you can add any String as a tag for a process instance variable. It allows that this information is then available via event listeners.    