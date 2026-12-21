---
title: AllowHardTerminate (settingsType) Element
description: Specifies that the task may be terminated using TerminateProcess.
ms.assetid: 093a3cc6-d3e1-48e3-bc9e-0b15df2a54de
keywords:
- AllowHardTerminate (settingsType) element Task Scheduler
- AllowHardTerminate element Task Scheduler
topic_type:
- apiref
api_name:
- AllowHardTerminate
api_type:
- Schema
ms.topic: reference
ms.date: 05/31/2018
api_location: 
---

# AllowHardTerminate (settingsType) Element

Specifies that the task may be terminated using [**TerminateProcess**](/windows/desktop/api/processthreadsapi/nf-processthreadsapi-terminateprocess). The Task Scheduler service will try to close the running task by sending the [**WM\_CLOSE**](../winmsg/wm-close.md) notification, and if the task does not respond, the task will be terminated only if this element is set to true.

``` syntax
<xs:element name="AllowHardTerminate"
    type="boolean"
    default="true"
    minOccurs="0"
 />
```

The **AllowHardTerminate** element is defined by the [**settingsType**](taskschedulerschema-settingstype-complextype.md) complex type.

## Parent element



| Element                                                           | Derived from                                                 | Description                                                                        |
|-------------------------------------------------------------------|--------------------------------------------------------------|------------------------------------------------------------------------------------|
| [**Settings**](taskschedulerschema-settings-tasktype-element.md) | [**taskType**](taskschedulerschema-tasktype-complextype.md) | Contains the settings that the Task Scheduler uses to perform the task.<br/> |



## Remarks

When `schtasks /end` stops a task that runs a program, the [**WM\_CLOSE**](../winmsg/wm-close.md) notification goes to the top-level windows of the program's process. If that process doesn't exit shortly afterward, the service terminates it, if this element is set to true. The service doesn't end other processes itself, so processes that the program started can keep running after the task ends. If the program's console window closes as a result, Windows sends [**CTRL\_CLOSE\_EVENT**](/windows/console/handlerroutine) to every process attached to that console.

For C++ development, see the [**AllowHardTerminate property of ITaskSettings**](/windows/desktop/api/taskschd/nf-taskschd-itasksettings-get_allowhardterminate).

For script development, see [**TaskSettings.AllowHardTerminate**](tasksettings-allowhardterminate.md).

## Examples

For a complete example of the XML for a task that allows hard termination, see [Time Trigger Example (XML)](time-trigger-example--xml-.md).

## Requirements



| Requirement | Value |
|-------------------------------------|------------------------------------------------------|
| Minimum supported client<br/> | Windows Vista \[desktop apps only\]<br/>       |
| Minimum supported server<br/> | Windows Server 2008 \[desktop apps only\]<br/> |



## See also

<dl> <dt>

[Task Scheduler Schema Elements](task-scheduler-schema-elements.md)
</dt> </dl>

 

 





