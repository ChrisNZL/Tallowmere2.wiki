Here be some methods and notes for managing Steam Cloud files, UGC (User Generated Content), and Steam Workshop subscribing/unsubscribing.

_Tallowmere_ used Steam's Auto-Cloud without needing to code cloud sync in-game, but with Steam Workshop support planned for _Tallowmere 2_, in-game cloud savefile management should exist.

---

## Links
Steamworks Documentation:
 - [Steam Cloud overview](https://partner.steamgames.com/doc/features/cloud)
 - [ISteamRemoteStorage API reference](https://partner.steamgames.com/doc/api/ISteamRemoteStorage)

Steamworks.NET-Test:
 - [SteamRemoteStorageTest.cs](https://github.com/rlabrecque/Steamworks.NET-Test/blob/master/Assets/Scripts/SteamRemoteStorageTest.cs)

---

## Relevant methods from SteamRemoteStorageTest.cs

### Basic file management

```csharp
SteamRemoteStorage.FileWriteAsync
SteamRemoteStorage.FileReadAsync
SteamRemoteStorage.FileForget // Deletes the file from remote storage, but leaves it on the local disk and remains accessible from the API.
SteamRemoteStorage.FileDelete // Deletes a file from the local disk, and propagates that delete to the cloud.
SteamRemoteStorage.FileExists
SteamRemoteStorage.FilePersisted // Returns `true` if the file exists and the file is persisted in the Steam Cloud; returns `false` if FileForget was called on it and is only available locally.
SteamRemoteStorage.GetFileSize // WARNING: Can return a positive value even if the file has been deleted. Use `FileExists` to properly determine if a file exists first.
SteamRemoteStorage.GetFileTimestamp
SteamRemoteStorage.GetFileCount
SteamRemoteStorage.GetFileNameAndSize
SteamRemoteStorage.GetQuota
SteamRemoteStorage.IsCloudEnabledForAccount
SteamRemoteStorage.IsCloudEnabledForApp
SteamRemoteStorage.SetCloudEnabledForApp

OnRemoteStorageFileWriteAsyncComplete
OnRemoteStorageFileReadAsyncComplete
```

### User Generated Content

```csharp
SteamRemoteStorage.FileShare
SteamRemoteStorage.UGCDownload
SteamRemoteStorage.GetUGCDownloadProgress
SteamRemoteStorage.GetUGCDetails
SteamRemoteStorage.UGCRead
SteamRemoteStorage.GetCachedUGCCount
SteamRemoteStorage.GetCachedUGCHandle
SteamRemoteStorage.FileWriteStreamOpen
SteamRemoteStorage.FileWriteStreamWriteChunk
SteamRemoteStorage.FileWriteStreamClose
SteamRemoteStorage.FileWriteStreamCancel

OnRemoteStorageFileShareResult
OnRemoteStorageDownloadUGCResult
OnRemoteStoragePublishedFileSubscribed
OnRemoteStoragePublishedFileUnsubscribed
```

### Available but not needed

```csharp
// FileWrite and FileRead are not recommended, are synchronous, can block I/O
SteamRemoteStorage.FileWrite
SteamRemoteStorage.FileRead

// SyncPlatforms are for platform-specific file syncing, not needed
SteamRemoteStorage.SetSyncPlatforms
SteamRemoteStorage.GetSyncPlatforms
```

## Local file locations

Steam Cloud file locations are managed by Steam.

However, files that should not be synced to the cloud (eg _Tallowmere 2_'s `LocalSettings.ini` file) have their directory constructed via:

```csharp
Application.persistentDataPath + "/SteamAccounts/" + steamAccountID
```
...which equates to:

**Windows:**
```
C:\Users\%USERPROFILE%\AppData\LocalLow\Chris McFarland\Tallowmere 2\SteamAccounts\%STEAMID%\LocalSettings.ini
```

`%STEAMID%` will look like a bunch of numbers, which is unique to every Steam account, and cannot be changed by Valve nor the customer.