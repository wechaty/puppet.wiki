### 1. 'puppet' are incompatible.(version mismatch)

> Types of property 'puppet' are incompatible.
> error TS2345: Argument of type '{ profile: string; puppet: PuppetXXX; }' is not assignable to parameter of type 'WechatyOptions'.

```
error TS2345: Argument of type '{ profile: string; puppet: PuppetPuppeteer; }' is not assignable to parameter of type 'WechatyOptions'.
  Types of property 'puppet' are incompatible.
    Type 'PuppetPuppeteer' is not assignable to type '"default" | "wechaty-puppet-puppeteer" | "padchat" | "wechaty-puppet-ioscat" | "wechaty-puppet-mock" | "wechaty-puppet-padchat" | "wechaty-puppet-wechat4u" | Puppet | undefined'.
      Type 'PuppetPuppeteer' is not assignable to type 'Puppet'.
        Property 'options' is protected but type 'PuppetPuppeteer' is not a class derived from 'Puppet'.
```

The above error message identified that there's more than one `wechaty-puppet` module was installed.

To list all the `wechaty-puppet` modules that installed, use a `npm ls wechaty-puppet` command to list:

```
$ npm ls wechaty-puppet
wechaty-puppet-xxx@0.14.0 wechaty-puppet-xxx
├─┬ wechaty@0.19.148
│ └── wechaty-puppet@0.13.18 
└── wechaty-puppet@0.14.1 
```

According to the above output, we can know that the two version is `0.13.18` and `0.14.1`, which is conflicted and should be fix.

To fix it, we have two options:

1. upgrade wechaty that requires the wechaty-puppet@0.14, or 
1. downgrade to wechaty-puppet@0.13 in our local package.json.