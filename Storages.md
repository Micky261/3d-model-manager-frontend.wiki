Currently two storage system are supported:
* Local file system
* WebDAV server (Nextcloud, ...)

# Configuration
In the *storage* section of the `app-config.json`, you can define multiple Storages to store all files of the software. Example configurations for all storage types are provided in `config/app-config.template.json`.

Explanation of the parametres:
* `name = string`
  * Unique name of the storage, should only contain letters and numbers
  * Used for referencing the storage
* `url = string`
  * Local file system: Path to a folder (must contain trailing slash), if a preceding slash is provided the path is relative to the root otherwise it's relative to the location of the server files
  * WebDAV server: Complete URL to the folder (must contain trailing slash)
* `capacity = string`
  * Capacity of the storage, given as number (without decimal point) and postfix (T, G, M, K for Tera-, Giga-, Mega-, or Kilobyte; B or no postifx for Byte)
  * Please note the information for the default storage provided below
* `type = string`
  * Either `"local"` or `"webdav"`, depending on the storage type
* `default = true|false`
  * `true` if the storage should be used as default, `false` otherwise
* `username = string`
  * *Only* for WebDAV; Username for Login
* `password = string`
  * *Only* for WebDAV; Password for Login

# Default Storage
Some files which have short timing constraints, for example: thumbnails, are stored in the Default Storage. Therefore, the Default should preferably be a local file system.
The capacity constraints for those files are ignored, therefore, the Default should have more space available than capacity assigned.
Currently, you should calculate about 5MB per model as extra space for the Default files (maximum) --- if you expect to store 1000 models, calculate 5GB of extra storage.

Each server deployment must have exactly one default storage assigned.

## Changing the default storage
If you want to change the default storage simply move the "default/" folder within the storage location provided in the configured `url` to the new URL.