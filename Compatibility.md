## WECHATY PUPPET COMPATIBILITY

| API Support | wechat4u &<br />puppeteer | padchat | Ioscat
| --- | :---: | :---: | :---: |
| Permanent Contact.id  | No | Yes | No
| Permanent Room.id | No | Yes | No
| Wechaty.say(Contact) | No | Yes | No 
| Contact.friend() | No | Yes | Yes
| Contact.say(Contact) | No | Yes | No
| Room.qrcode() | No | Yes | Yes
| Room.create(contactList, [topic]) | No | Yes | Yes
| Room.say(Contact) | No | Yes | No
| Room.add(Contact) | No | Yes | Yes
| Room.del(Contact) | No | Yes | Yes
| Room.quit() | No | Yes | Yes
| Room.announce([text]) | No | Yes | Yes
| Room.qrcode() | No | Yes | Yes
| Room.owner() | No | Yes | No
| Message.say(Contact) | No | Yes | No
| Message.toFileBox() | Yes | Yes for Image/Audio/Video<br />No for other Attachments | No
| Message.toContact() | No | No for Image/Audio/Video<br />No for other Attachments | No
