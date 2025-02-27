Summary of database


Table "Users":


Created_at -> the timestamp with time zone of the user's creation

email -> the user's email

username -> user's username

password -> user's password

user_id -> user's Id



Table "GalleryMembers":


GalleryID-> server ID

GalleryRole -> if true Admin

ChannelAccess ->Array of channels the user has access to

UserID -> User ID


Table "Galleries":

GalleryID-> server ID

GalleryName -> Name of the Gallery/server

Created_at -> Date of creation


Table "DMs":

Message-> Message sent amongst users as strings

Timestamp -> timestamp with time zone

DmID -> Unique message ID

PopperID -> Receiver

BubblerID -> Sender


Table "Channels":

ChannelID-> Channel ID

ChannelName -> Channel name

GalleryID -> server ID

Created_at -> Date of creation with timestamp with time zone

Messages -> timestamp with time zone
