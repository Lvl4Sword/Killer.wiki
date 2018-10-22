Windows Power Status Codes

The following was pulled from https://docs.microsoft.com/en-us/windows/desktop/api/winbase/ns-winbase-_system_power_status
```
1	High—the battery capacity is at more than 66 percent
2	Low—the battery capacity is at less than 33 percent
4	Critical—the battery capacity is at less than five percent
8	Charging
128	No system battery
255	Unknown status—unable to read the battery flag information
```