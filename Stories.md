This is a list of histories that are being coded. There is not roadmap or goal to seek. I just code this stories as they are needed.


## Histories already coded:

* Torrents are tracked in an SQLite3 Database.
* You can have a hot-folder in order to retrieve files .torrent and launch Transmission Service if it doesn't have been launched yet.
* You can have a hot-folder for image files and they will be moved to a tmp place. They will be used as image repository covers.
* You can add manually torrents to transmission, they will also be tracked for processing.
* If a torrent is manually deleted from Transmission before it has been delivered, it will be marked as 'Deleted' in the database.
* Notifications: An e-mail is sent on each new added torrent.  
* A pre-delivered state is sent to the user when a torrent is added.  
* Torrents with a valid Case are processed when they are finished. Torrents with no Case remains at Default Download folder.  
* An e-mail is sent with de hole process after a torrent is delivered to its destination.  
* Auto-start Transmission Service when the machine starts and there are some incomplete torrent, and e-mail a pending list of torrents.  
* Cover assignment Service: auto check and assign covers to videos with no covers.  
* Torrent delete policy, due to finished status (downloaded and seed limit), or time since it was completely downloaded (days).  
** Notes: out of this policy: Torrents that have been manually completed; Torrents that have been set to seed forever (regardless of ratio).
* Configure users and notifications, each user can receive its own set of event e-mails.
* Avoid process downloaded files (copy or move files) while playing videos with Mplayer or vlc. So the system does not freezes.  
* Track cover assignments in database, match them with a previous downloaded torrent id.  
* Generate a torrent report by torrent DB_id based on events at message board. Date oriented.  
* Added a file-storage retention policy, if HD is going low in space, send an e-mail and delete older torrents.  
* Uncompress rar files stored at hot-folder. and uncompress them to be processed as another set of files.  

## Next stories:  
* Process identified series as a new default destination.  