Welcome to the TRWorkflow wiki!

This page is for ToSQLite3 branch. I'm making a revision of the full code.

**Histories already coded:**

* Torrents are tracked in a SQLite3 Database.
* You can have a hot-folder in order to retrieve files .torrent and launch Transmission Service if it doesn't already have been launched.
* You can have a hot-folder for image files and they will be moved to a tmp place. They will be used as image repository covers.
* You can add manually torrents to transmission, they will also be tracked for processing once completed. Those torrents will be stored as new entries in Database.
* If a torrent is manually deleted from Transmission before it has been delivered, it will be marked as 'Deleted' in the database.
* Notifications: * An e-mail should be sent if a torrent is added into the database.
* A torrent has to be processed when it is finished. An e-mail has to be sent with de hole process afterwards.

**Next histories**  
* Autostart Transmission Service when the machine starts and there are some torrent file incomplete, or one .torrent is dropped from hot-folder.  
* Cover assignment Service: assign covers to videos  
