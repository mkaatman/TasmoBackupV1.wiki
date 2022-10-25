* GET /devices - fetch all device information
* GET /devices/{id} - fetch a single device information
* POST /devices - Add new (one or many) devices
* POST /devices/{id}/backup - Create a backup request for a single device
* POST /devices/backup - Create a backup request for many devices
* PUT /devices/{id} - update a device
* DELETE /devices/{id} - Delete a device
* DELETE /devices - Delete many devices
* DELETE /devices/{id}/backups/{backupId} - Delete a backup
* DELETE /devices/{id}/backups - Delete many backups
* POST /devices/{id}/restores/{backupId} - Restore from a backup
* GET /devices/{id}/downloads/{backupId} - Download a backup
* GET /devices/{id}/decodes/{backupId} - Decode a backup
* POST /devices/discover/mqtt?rangeStart={rangeStart}&rangeEnd={rangeEnd} - Discover by MQTT
* POST /devices/discover/ip?rangeStart={rangeStart}&rangeEnd={rangeEnd} - Discover by IP