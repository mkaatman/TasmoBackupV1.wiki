https://app.swaggerhub.com/apis/mkaatman7/tasmobackup/1.0.0

* GET /devices - fetch all devices
* POST /devices - Add new (one or many) devices
* DELETE /devices - Delete many devices
* POST /devices/backup - Create a backup request for many devices
* POST /devices/upgrade - upgrade firmware for many device
* GET /devices/discover/mqtt?grouptopic={grouptopic}&password={secret} - Discover by MQTT
* GET /devices/discover/ip?rangeStart={rangeStart}&rangeEnd={rangeEnd}?password=secret - Discover by IP
* GET /devices/{id} - fetch a single device
* PUT /devices/{id} - update settings for a device
* DELETE /devices/{id} - Delete a device
* POST /devices/{id}/backup - Create a backup request for a single device
* POST /devices/{id}/upgrade - upgrade firmware for a device
* DELETE /devices/{id}/backups/{backupId} - Delete a backup
* DELETE /devices/{id}/backups - Delete many backups
* POST /devices/{id}/restore - Restore from a backup (backup id in body)
* POST /devices/{id}/download - Download a backup (backup id in body)
* POST /devices/{id}/decode - Decode a backup (backup id in body)



Device representation:
```json
{
    "devices": [{
        "id": 1,
        "name": "Device 1",
        "type": "tasmota",
        "ip": "192.168.2.100",
        "mac": "7C:DF:A1:A0:15:94",
        "version": "12.1.1.4 (tasmota)",
        "password": "secret",
        "created_at": "2022-09-14T09:31:55.253Z",
        "backups": [{
            "id": 1,
            "created_at": "2022-10-25T02:41:54.628Z",
            "version": "12.1.1.3 (tasmota)",
            "note": "",
            "filename": "data/backups/vont5/7CDFA1A01594-2022-10-18_18_41_31.dmp"
        }]
    }]
}
```