## WECHATY PUPPET COMPATIBILITY

| Puppet API | wechat4u &<br />puppeteer | padchat | Ioscat
| --- | :---: | :---: | :---: |
| Permanent ContactPayload.id  | ~~No~~ | Yes | ~~No~~
| ContactPayload.friend | ~~No~~ | Yes | Yes
| messageSendContact() | ~~No~~ | Yes | ~~No~~
| messageFile() | Yes | Yes for Image/Audio/Video<br />No for other Attachments | ~~No~~
| messageSendFile() | Yes | Yes for Image/Audio/Video<br />No for other Attachments | ~~No~~ |
| messageSendUrl() | ~~No~~ | Yes | ~~No~~ |
| Permanent RoomPayload.id | ~~No~~ | Yes | ~~No~~
| roomQrcode() | ~~No~~ | Yes | Yes
| roomCreate() | ~~No~~ | Yes | Yes
| roomAdd() | ~~No~~ | Yes | Yes
| room.del(Contact) | ~~No~~ | Yes | Yes
| roomQuit() | ~~No~~ | Yes | Yes
| roomAnnounce() | ~~No~~ | Yes | Yes
| roomPayload.owner | ~~No~~ | Yes | ~~No~~
