## 1. Log Output Format

By default, **full log output** is enabled:  

```swift
DDLoggerSwift.isFullLogOut = true  // Default is true
```

With full log output enabled, logs include the **file name, line number, and function name**: 
 
```
✅ [2025-03-19T03:11:59Z] [INFO] File: TalkViewModel.swift | Line: 730 | Function: _bindRequest() |
---------------------------------
Log message
```

If set to `false`, logs will only include **the message and timestamp**:  

```
✅ [2025-03-19T03:11:59Z] [INFO]
---------------------------------
Log message
```