Here be some methods and notes for managing Steam Cloud files, UGC (User Generated Content), and Steam Workshop subscribing/unsubscribing.

_Tallowmere_ used Steam's Auto-Cloud without needing to code cloud sync in-game, but with Steam Workshop support planned for _Tallowmere 2_, I figure in-game cloud savefile management should be a thing.

---

### Links
- Steamworks Documentation:
  - [Steam Cloud overview](https://partner.steamgames.com/doc/features/cloud)
  - [ISteamRemoteStorage API reference](https://partner.steamgames.com/doc/api/ISteamRemoteStorage)

- Steamworks.NET-Test:
  - [SteamRemoteStorageTest.cs](https://github.com/rlabrecque/Steamworks.NET-Test/blob/master/Assets/Scripts/SteamRemoteStorageTest.cs)

---

### Relevant methods from SteamRemoteStorageTest.cs

```csharp
SteamRemoteStorage.FileWriteAsync
SteamRemoteStorage.FileReadAsync
SteamRemoteStorage.FileForget
SteamRemoteStorage.FileDelete
SteamRemoteStorage.FileShare
SteamRemoteStorage.SetSyncPlatforms
SteamRemoteStorage.FileWriteStreamOpen
SteamRemoteStorage.FileWriteStreamWriteChunk
SteamRemoteStorage.FileWriteStreamClose
SteamRemoteStorage.FileWriteStreamCancel
SteamRemoteStorage.FileExists
SteamRemoteStorage.FilePersisted
SteamRemoteStorage.GetFileSize
SteamRemoteStorage.GetFileTimestamp
SteamRemoteStorage.GetSyncPlatforms
SteamRemoteStorage.GetFileCount
SteamRemoteStorage.GetFileNameAndSize
SteamRemoteStorage.GetQuota
SteamRemoteStorage.IsCloudEnabledForAccount
SteamRemoteStorage.IsCloudEnabledForApp
SteamRemoteStorage.SetCloudEnabledForApp

SteamRemoteStorage.UGCDownload
SteamRemoteStorage.GetUGCDownloadProgress
SteamRemoteStorage.GetUGCDetails
SteamRemoteStorage.UGCRead
SteamRemoteStorage.GetCachedUGCCount
SteamRemoteStorage.GetCachedUGCHandle
SteamRemoteStorage.DeletePublishedFile

OnRemoteStorageFileWriteAsyncComplete
OnRemoteStorageFileReadAsyncComplete
OnRemoteStorageFileShareResult
OnRemoteStorageDownloadUGCResult
OnRemoteStoragePublishedFileSubscribed
OnRemoteStoragePublishedFileUnsubscribed

SteamRemoteStorage.FileWrite // not recommended, is synchronous, can block I/O
SteamRemoteStorage.FileRead // not recommended, is synchronous, can block I/O
```