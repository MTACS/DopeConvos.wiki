The bundle contains: chatdark.png, chatlight.png, convodark.png, convolight.png, preset.plist, colors.plist, Info.plist

**Note:** Not all of these items are required. Items followed by a ★ are required

## Let's get started.

**ChatDark**
> chatdark.png
* The Image used for chat background in Dark Mode

**ChatLight**
> chatlight.png
* The Image used for chat background in Light Mode

**ConvoDark**
> convodark.png
* The Image used for convo background in Dark Mode

**ConvoLight**
> convolight.png
* The Image used for convo background in Light Mode

**preset**
> preset.plist ★
* The preset.plist is used to obtain the keys for each setting

**colors**
> colors.plist
* The colors.plist is used to obtain the keys for each color

**info**
> Info.plist ★
* The info.plist is used to obtain information like author, twitter
* **author** is used to define the preset creator's name which will be presented inside the preset picker of DopeConvos settings
* **twitter** is used to define the twitter handle of the person who created the preset

**Example info.plist**
```objc
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>author</key>
	<string>Ethan Whited</string>
<key>twitter</key>
	<string>EthanWhited</string>
</dict>
</plist>
```