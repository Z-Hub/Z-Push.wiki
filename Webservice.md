_**Work in progress**_
_This page is functionality complete, but the functionality could be described more extensively._

1. [General](#General)
    1. [How to use](https://kb.kopano.io/display/ZP/Webservice#Webservice-Howtouse)
2. [Commands](https://kb.kopano.io/display/ZP/Webservice#Webservice-Commands)
    1. [WebserviceDevice](https://kb.kopano.io/display/ZP/Webservice#Webservice-WebserviceDevice)
        1. [Method: ListDevicesDetails()](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:ListDevicesDetails())
        2. [Method: RemoveDevice($deviceId)](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:RemoveDevice($deviceId))
        3. [Method: WipeDevice($deviceId)](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:WipeDevice($deviceId))
        4. [Method: ResyncDevice($deviceId)](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:ResyncDevice($deviceId))
        5. [Method: ResyncFolder($deviceId, $folderId) (Z-Push 2.2.6 or higher)](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:ResyncFolder($deviceId,$folderId)(Z-Push2.2.6orhigher))
        6. [Method: GetDeviceDetails($deviceId, $withHierarchyCache) (Z-Push 2.3.6 or higher)](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:GetDeviceDetails($deviceId,$withHierarchyCache)(Z-Push2.3.6orhigher))
        7. [Method SetDeviceOptions($deviceId, $filtertype) (Z-Push 2.4.0 or higher)](https://kb.kopano.io/display/ZP/Webservice#Webservice-MethodSetDeviceOptions($deviceId,$filtertype)(Z-Push2.4.0orhigher))        
        8. [Additional Folder for Users (Z-Push 2.3.x or higher)](https://kb.kopano.io/display/ZP/Webservice#Webservice-AdditionalFolderforUsers(Z-Push2.3.xorhigher))
    2. [WebserviceUsers](https://kb.kopano.io/display/ZP/Webservice#Webservice-WebserviceUsers)
        1. [Method: ListDevices()](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:ListDevices())
        2. [Method: ListDevicesAndUsers()](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:ListDevicesAndUsers())
        3. [Method: ListDevicesDetails()](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:ListDevicesDetails().1)
    3. [WebserviceInfo (Z-Push 2.3.0 or higher)](https://kb.kopano.io/display/ZP/Webservice#Webservice-WebserviceInfo(Z-Push2.3.0orhigher))
        1. [Method: ListUserFolders()](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:ListUserFolders())
        2. [Method: About() (Z-Push 2.3.4 or higher)](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:About()(Z-Push2.3.4orhigher))
        3. [Method: GetSignatures() (Z-Push 2.3.5 or higher)](https://kb.kopano.io/display/ZP/Webservice#Webservice-Method:GetSignatures()(Z-Push2.3.5orhigher))
        4. [Planned - Method: GetUserInfo() (Z-Push 2.5.0 or higher)](https://kb.kopano.io/display/ZP/Webservice#Webservice-Planned-Method:GetUserInfo()(Z-Push2.5.0orhigher))
3. [Example](https://kb.kopano.io/display/ZP/Webservice#Webservice-Example)

# General

Certain administrative work can be triggered to Z-Push over a webservice functionality.

These are a few tasks that can also be done via the z-push-admin tool, but not exclusively.
## How to use

The call to Z-Push is analogue to the ActiveSync specification. To call a functionality, just build a soap request to the following URL:

https://<server>/Microsoft-Server-ActiveSync?Cmd=<command>&DeviceId=webservice&DeviceType=webservice&User=<username>

    The commands are structured into groups. See the available commands in the section below. 
    Actions that are executed on a username will be executed for the User specified in the URL (GET user).
    To authenticate, a username+password combination is required via [HTTP Basic Auth](https://en.wikipedia.org/wiki/Basic_access_authentication).
    The authentication username and URL (GET) user may differ, meaning that the authenticated user wishes to execute the action for the specified user in the URL.
        In this case, the authenticated username must be determined as an "admin user". This is done via a call to the backend->Setup() method, like
        ZPush::GetBackend()->Setup("SYSTEM", true);
        This command is documented to react as described in the interface description of the IBackend->Setup() method. For the above statement, this means if the authenticated user is considered "admin" or not.

# Commands

The functionality exposed via the webservice is devided into these commands. Each command has an own authentication requirement.

 
## WebserviceDevice

This is intended to allow a user to perform certain actions on his own devices, like listing, re-synchronizing and execute a remote wipe. Per default the authenticated user and GET user should be the same.

If this is not the case, the authenticated user needs to have "admin permissions" over the GET user, as described above.
### Method: ListDevicesDetails()

Returns a list of all known devices of the GET user.
### Method: RemoveDevice($deviceId)

Remove all state data for a device of the GET user. The next time the device will connect it will be treated as a never seen before device. It must run through Provisioning before it is able to proceed.
### Method: WipeDevice($deviceId)

Marks a device of the GET user to be remotely wiped. This is done via the Provisioning command and will require for the device to connect (once again) to the server to be executed.
### Method: ResyncDevice($deviceId)

Marks a device of the GET user for full re-synchronization. This is similar to RemoveDevice(), but e.g. Provisioning will not be required. Also the "first connection time" will be preserved in this case.
### Method: ResyncFolder($deviceId, $folderId) (Z-Push 2.2.6 or higher)

Marks a folder of a device of the GET user for re-synchronization. The folderids are available through the output of ListDeviceDetails().
### Method: GetDeviceDetails($deviceId, $withHierarchyCache) (Z-Push 2.3.6 or higher)

Returns the details of a given deviceid of the Request::GetGETUser().
### Method SetDeviceOptions($deviceId, $filtertype) (Z-Push 2.4.0 or higher)

Sets device options of the Request::GetGETUser().
### Additional Folder for Users (Z-Push 2.3.x or higher)
**Method: AdditionalFolderList($deviceId)**

Returns a list of all additional folders of the given device and the GET user. It consists of the Name, Store, FolderID, FolderType and the nature (source) of the folder.

Folders marked as "static" were configured in the "additional folders" section of the z-push configuration file, while "user" folders were created via this API and are available for edit/remove.

"static" folders can not be edited via the API. Being listed here does not mean that they are visible on the device, because the user could not have sufficient permissions to access them. In this case, they are not visible on the device.

**Method: AdditionalFolderAdd($deviceId, $add_store, $add_folderid, $add_name, $add_type, $add_flags)**

Adds an additional folder to the given device and the GET user.
The parameters are:

    string $deviceId - device id the folder should be added to.
    string $add_store - the store where this folder is located, e.g. "SYSTEM" (for public folder) or an username/email address.
    string $add_folderid - the folder id of the additional folder.
    string $add_name - the name of the addtional folder (has to be unique for all folders on the device).
    string $add_type - AS foldertype of SYNC_FOLDER_TYPE_USER_*
    int $add_flags - Additional flags, like DeviceManager::FLD_FLAGS_REPLYASUSER (1)

The methods returns true if the operation succeeded, or a SoapFault with an extensive error message in case of failure (e.g. folder name or id are already in the list).

**Method: AdditionalFolderEdit($deviceId, $add_folderid, $add_name, $add_flags)**

Updates the name of an additional folder to the given device and the GET user.

    string $deviceId - device id of where the folder should be updated.
    string $add_folderid - the folder id of the additional folder.
    string $add_name - the name of the additional folder (has to be unique for all folders on the device).
    int $add_flags - Additional flags, like DeviceManager::FLD_FLAGS_REPLYASUSER (1)

To update any value, both need to be provided and are saved. E.g. if you want to update the flags for an additional folder, the name has to be sent as well, because it will get overwritten. You should then get the list first and use the latest name from the list.

The methods returns true if the operation succeeded, or a SoapFault with an extensive error message in case of failure (e.g. new folder name is already in the list).

**Method: AdditionalFolderRemove($deviceId, $add_folderid)**

Removes an additional folder from the given device and the GET user.

    string $deviceId - device id of where the folder should be removed.
    string $add_folderid - the folder id of the additional folder.

The methods returns true if the operation succeeded, or a SoapFault with an extensive error message in case of failure (e.g. folder id can not be found in the list).

**Method: AdditionalFolderSetList($deviceId, $set_store, $set_folders)**

This method is available since Z-Push 2.3.4.

Sets a list of additional folders of one store to the given device and the Request::GetGETUser(). If there are additional folders for this store, that are not in the list they will be removed.

    string $deviceId - device id the folder should be added to.
    string $set_store - the store where this folder is located, e.g. "SYSTEM" (for public folder) or an username/email address.

    array $set_folders - a list of folders to be set for this user. Other existing additional folders (that are not in this list) will be removed. The list is an array containing folders, where each folder is an array with the following keys:

        'folderid' (string) the folder id of the additional folder.

        'parentid' (string) the folderid of the parent folder. If no parent folder is set or the parent folder is not defined, '0' (main folder) is used.

        'name' (string) the name of the additional folder (has to be unique for all folders on the device).

        'type' (string) AS foldertype of SYNC_FOLDER_TYPE_USER_*

        'flags' (int) Additional flags, like DeviceManager::FLD_FLAGS_SENDASOWNER

The methods returns true if the operation succeeded, or a SoapFault with an extensive error message in case of failure.

## WebserviceUsers

The access this functionality needs to be expressively granted via the z-push configuration, parameter ALLOW_WEBSERVICE_USERS_ACCESS. The default value is false.

If the access is granted, the authenticated user needs to have "admin rights" as described in the How-to section above.
### Method: ListDevices()

Returns a list of all known devices.
### Method: ListDevicesAndUsers()

Returns a list of all known devices of the users.
### Method: ListDevicesDetails()

Returns a list of all known devices with users and when they have been synchronized for the first time.
## WebserviceInfo (Z-Push 2.3.0 or higher)
### Method: ListUserFolders()

Returns a list of folders of the Request::GetGETUser(). If the user has not enough permissions an empty result is returned.
### Method: About() (Z-Push 2.3.4 or higher)

Returns the Z-Push version.
### Method: GetSignatures() (Z-Push 2.3.5 or higher)

Returns signatures saved for the Request::GetGETUser().
### Planned - Method: GetUserInfo() (Z-Push 2.5.0 or higher)

Returns information about the user's store: number of folders, store size, full name, email address.


# Example

The following small php script allows the listing, adding, editing and removing of an additional folder. The parameters (server, user, password, deviceid, foldername and folderid) need to be adjusted to match and be correct. Comment/Uncomment the command you want to execute.

[soap-folders.php](https://kb.kopano.io/download/attachments/55148663/soap-folders.php?version=4&modificationDate=1474651581694&api=v2) - [Internet Archive](http://web.archive.org/web/20230430010433/https://kb.kopano.io/download/attachments/55148663/soap-folders.php?version=4&modificationDate=1474651581694&api=v2)

[zpush-soap.php](https://kb.kopano.io/download/attachments/55148663/zpush-soap.php?version=1&modificationDate=1522930309226&api=v2) - [Internet Archive](http://web.archive.org/web/20230430010502/https://kb.kopano.io/download/attachments/55148663/zpush-soap.php?version=1&modificationDate=1522930309226&api=v2)