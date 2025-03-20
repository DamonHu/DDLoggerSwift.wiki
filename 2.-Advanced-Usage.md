### **1. Log Output Format**  

By default, full log output is enabled:  
```swift
DDLoggerSwift.isFullLogOut = true  // Default is true
```
With full log output, logs include the **file name, line number, and function name**:  
```
✅ [2025-03-19T03:11:59Z] [INFO] File: TalkViewModel.swift | Line: 730 | Function: _bindRequest() |
---------------------------------
Log message
```
If set to `false`, logs will only include the **message and timestamp**:  
```swift
DDLoggerSwift.isFullLogOut = false
```
```
✅ [2025-03-19T03:11:59Z] [INFO]
---------------------------------
Log message
```

---

### **2. Display Logs in Xcode Console**  
```swift
DDLoggerSwift.isSyncConsole = true
```
- Default is `true`.  
- When set to `false`, logs will only be written to the database and **will not appear** in Xcode’s debug console.

---

### **3. Separate Log Folders for Different Users**  
```swift
DDLoggerSwift.userID = "0"
```
- Assigning different `userID`s allows logs to be stored in separate folders.  
- The default `userID` is `0`.

---

### **4. Clear Logs Displayed in Floating Window**  
```swift
DDLoggerSwift.cleanLog()
```
- Clears only the displayed logs **without deleting log files** in the database.

---

### **5. Hide Log Floating Window**  
```swift
DDLoggerSwift.hide()
```

---

### **6. Completely Close the Log Window**  
```swift
DDLoggerSwift.close()
```

---

### **7. Set Log File Retention Period**  
```swift
DDLoggerSwift.logExpiryDay = 30
```
- Default is `30` days.  
- Set to `0` for unlimited retention.  
- Log database files are saved **per day**, and expired logs are automatically deleted.

---

### **8. Delete Log Database Files**  
```swift
DDLoggerSwift.deleteLogFile()
```
- Can delete logs **for a specific date**.  
- If no date is specified, **all logs** for the current user will be deleted.

---

### **9. Configure Log Levels for Storage**  
Only logs of the selected levels will be saved in the database.  
By default, **debug logs are not stored**.  
```swift
DDLoggerSwift.storageLevels = [.info, .warn, .error, .privacy]
```

---

### **10. Change Log File Storage Directory**  
```swift
DDLoggerSwift.DBParentFolder = DDUtils.shared.getFileDirectory(type: .documents)
```
- By default, logs are stored in the `Documents` folder.  
- To change the storage location (e.g., `Caches` folder):  
```swift
DDLoggerSwift.DBParentFolder = DDUtils.shared.getFileDirectory(type: .caches)
```

---

### **11. Retrieve Stored Log Data**  
```swift
DDLoggerSwift.getAllLog()
```
- Can fetch logs based on **date, keywords, log type, pagination**, etc.

---

### **12. Share Log Files**  
```swift
DDLoggerSwift.showShare()
```
- Generates a `DDLoggerSwift.log` file containing the selected date’s logs.  
- Opens the system share menu to easily share logs via Twitter, WeChat, etc.

---

### **13. Upload Log Database Files**  

#### **1. Let Users Upload Logs Manually**  
Similar to the sharing function:  
```swift
DDLoggerSwift.showUpload()
```
- When users confirm the upload, the callback `uploadComplete` is triggered:  
```swift
DDLoggerSwift.uploadComplete = { file in
     print(file)
     // Handle file upload
}
```

#### **2. Custom File Retrieval**  

##### **1) Retrieve a Log File for a Specific Date**  
```swift
DDLoggerSwift.getDBFile(date: Date)
```
This allows retrieving a log file for a specific date, which can then be uploaded manually.

##### **2) Retrieve All Log Files**  
To access all logs, get the folder containing log database files:  
```swift
DDLoggerSwift.getDBFolder()
```
Sorting log files:  
```swift
let dbFolder = DDLoggerSwift.getDBFolder()
        
if let enumer = FileManager.default.enumerator(atPath: dbFolder.path) {
    while let file = enumer.nextObject() {
         if let file: String = file as? String {
            if file.hasSuffix(".db") {
                // Retrieve the specific log file path
                let logFilePath = dbFolder.appendingPathComponent(file, isDirectory: false)
             }
         }
    }
}
```

---

### **14. Throttling Log Writes**  
`SQLite` supports high-concurrency read/write operations without additional configuration.  
However, if logs are generated **at a very high frequency** (e.g., **millions per second**), throttling can improve efficiency.  
```swift
DDLoggerSwift.throttleTime = 2
```
- Default is `0` (no throttling).  
- A **higher value** (e.g., `2` seconds) allows batch writing, which improves performance **but introduces a slight delay**.

---

### **15. Paginate Logs in Floating Window**  
```swift
DDLoggerSwift.maxPageSize = 10000
```
- Default: `10,000` logs per page.  
- Set to `0` to **disable pagination**.  
- If logs exceed **millions per day**, loading all logs at once can **cause delays**.  
- Enabling pagination improves performance by fetching more logs **as the user scrolls**.

---

### **16. Limit Text Display in Log Window Cells**  
```swift
DDLoggerSwift.cellDisplayCount = 600
```
- The log viewer automatically adjusts cell height.  
- However, **very large JSON logs** may cause UI lag.  
- This setting **truncates long logs** and provides a "View More" button.