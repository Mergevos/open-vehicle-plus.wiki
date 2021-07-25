## Description

Gets engine state.

## Syntax

```c
Vehicle_GetEngineState(vehicleid)
```

|Param|Definition|
|---|----|
|vehicleid|Vehicle we are getting state from.|

## Returns

**_NOTICE_**: It doesn't return a value on failure. So it can actually return `E_ENGINE_STATE_OFF` on failure. 

Returns either E_ENGINE_STATE_ON or E_ENGINE_STATE_OFF.