---
title: RegisteredTask.LastTaskResult property
description: For scripting, gets the results that were returned the last time the registered task was run.
ms.assetid: '203cf320-6d97-48d6-a559-2419ed1e1fb9'
keywords:
- LastTaskResult property Task Scheduler
- LastTaskResult property Task Scheduler , RegisteredTask object
- RegisteredTask object Task Scheduler , LastTaskResult property
topic_type:
- apiref
api_name:
- RegisteredTask.LastTaskResult
api_location:
- taskschd.dll
api_type:
- COM
ms.topic: reference
ms.date: 12/30/2026
---

# RegisteredTask.LastTaskResult property

For scripting, gets the results that were returned the last time the registered task was run.

## Syntax


```VB
RegisteredTask.LastTaskResult As Long
```



## Property value

The results that were returned the last time the registered task was run.

## Remarks

For a task with one action that runs a program, this property is the exit code of that program's process, once the process exits on its own. Exit codes of the processes that it starts aren't recorded. The Task Scheduler also records its own values here, for example:

- **SCHED\_S\_TASK\_HAS\_NOT\_RUN** (0x00041303) before the task's first run.
- **SCHED\_S\_TASK\_RUNNING** (0x00041301) as a possible result while the task runs, not a value guaranteed to remain unchanged throughout the run.
- **SCHED\_S\_TASK\_TERMINATED** (0x00041306) after the task was ended while it ran, such as with `schtasks /end`.
- An HRESULT if the action couldn't be started, such as 0x80070002 when the program isn't found.

A program can also exit with one of these values, so use the [**State**](registeredtask-state.md) property to tell whether the task is running. For more about these values, see [Task Scheduler Error and Success Constants](task-scheduler-error-and-success-constants.md).

## Requirements



| Requirement | Value |
|-------------------------------------|-----------------------------------------------------------------------------------------|
| Minimum supported client<br/> | Windows Vista \[desktop apps only\]<br/>                                          |
| Minimum supported server<br/> | Windows Server 2008 \[desktop apps only\]<br/>                                    |
| Type library<br/>             | <dl> <dt>Taskschd.tlb</dt> </dl> |
| DLL<br/>                      | <dl> <dt>Taskschd.dll</dt> </dl> |



## See also

<dl> <dt>

[Task Scheduler](task-scheduler-start-page.md)
</dt> <dt>

[**RegisteredTask**](registeredtask.md)
</dt> </dl>

 

 





