# SPL searches used

Base: `source="ssh_logs_new.json" host="LinuxServer" sourcetype="_json"`

**Total SSH Events**
```spl
source="ssh_logs_new.json" host="LinuxServer" sourcetype="_json"
| stats count as "Total SSH Events"
```

**Successful Logins**
```spl
source="ssh_logs_new.json" host="LinuxServer" sourcetype="_json" event_type="Successful SSH Login"
| stats count as "Successful Logins"
```

**Failed Login**
```spl
source="ssh_logs_new.json" host="LinuxServer" sourcetype="_json" event_type="Failed SSH Login"
| stats count as "failed login"
```

**Connection without Authentication**
```spl
source="ssh_logs_new.json" host="LinuxServer" sourcetype="_json" event_type="Connection Without Authentication"
| stats count as "Connection without Authentication"
```

**Multiple Failed Authentication Attempts**
```spl
source="ssh_logs_new.json" host="LinuxServer" sourcetype="_json" event_type="Multiple Failed Authentication Attempts"
| stats count as "Multiple Failed Authentication Attempts"
```

**Failed Logins by Username**
```spl
source="ssh_logs_new.json" host="LinuxServer" sourcetype="_json" event_type="Failed SSH Login"
| top username
```

**Possible Brute Force Attack**
```spl
source="ssh_logs_new.json" host="LinuxServer" sourcetype="_json" event_type="Multiple Failed Authentication Attempts"
| top id.orig_h
```

**Brute Force Attack with Geolocation**
```spl
source="ssh_logs_new.json" host="LinuxServer" sourcetype="_json" event_type="Multiple Failed Authentication Attempts"
| table id.orig_h
| iplocation id.orig_h
| stats count by Country
| geom geo_countries featureIdField="Country"
```
