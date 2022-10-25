* GET /devices - fetch all device information
* GET /devices/{id} - fetch a single device information
* POST /devices - Add new devices
* POST /devices/{id}/backup - Create a backup request
* PUT /devices/{id} - update a device
* DELETE /devices/{id} - Delete a device
* DELETE /devices/{id}/backups/{backupId} - Delete a backup
* POST /devices/{id}/restores/{backupId} - Restore from a backup
* GET /devices/{id}/downloads/{backupId} - Download a backup
* GET /devices/{id}/decodes/{backupId} - Decode a backup
* POST /devices/discover/mqtt?rangeStart={rangeStart}&rangeEnd={rangeEnd} - Discover by MQTT
* POST /devices/discover/ip?rangeStart={rangeStart}&rangeEnd={rangeEnd} - Discover by IP