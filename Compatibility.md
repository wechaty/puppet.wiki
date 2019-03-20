## WECHATY PUPPET COMPATIBILITY

### Puppet Contact API

| Contact API | wechat4u &<br />puppeteer | padchat | Ioscat
| --- | :---: | :---: | :---: |
| Permanent ContactPayload.id  | ~~No~~ | Yes | ~~No~~
| ContactPayload.friend | ~~No~~ | Yes | Yes

### Puppet Message API

| Message API | wechat4u &<br />puppeteer | padchat | Ioscat
| --- | :---: | :---: | :---: |
| messageSendContact() | ~~No~~ | Yes | ~~No~~
| messageFile() | Yes | Yes for Image/Audio/Video<br />No for other Attachments | ~~No~~
| messageSendFile() | Yes | Yes for Image/Audio/Video<br />No for other Attachments | ~~No~~ |
| messageSendUrl() | ~~No~~ | Yes | ~~No~~ |

### Puppet Room API

| Room API | wechat4u &<br />puppeteer | padchat | Ioscat
| --- | :---: | :---: | :---: |
| Permanent RoomPayload.id | ~~No~~ | Yes | ~~No~~
| roomQrcode() | ~~No~~ | Yes | Yes
| roomCreate() | ~~No~~ | Yes | Yes
| roomAdd() | ~~No~~ | Yes | Yes
| roomDel() | ~~No~~ | Yes | Yes
| roomQuit() | ~~No~~ | Yes | Yes
| roomAnnounce() | ~~No~~ | Partial(Can not get room announce at this monent) | Partial(Can not get room announce at this monent)
| roomPayload.owner | ~~No~~ | Yes | ~~No~~
