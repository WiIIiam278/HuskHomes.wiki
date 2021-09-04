# Messages File
HuskHomes allows you to customize the message contents and format through the `messages_xx-xx.yml` file, which can be found in the `/plugins/HuskHomes` folder generated after the plugin has been started once. The messages file is formatted using the [MineDown syntax](https://github.com/Phoenix616/MineDown)

## Localisation
HuskHomes currently supports the languages listed below, which you can set in config.yml to populate the file.
[Learn how to help localize HuskHomes to your language](https://github.com/WiIIiam278/HuskHomes2/wiki/Translating-HuskHomes).
### Supported Languages
#### Supported in the latest version
* en-gb (English) by William278
* it-it (Italian) by Vi11ag3r
* zh-cn (Simplified Chinese) by SnivyJ
* pl (Polish) by ReferTV

#### Supported in versions 2.0 - 2.4.1
> ℹ️ Why were languages removed in v2.5? Because version 2.5 overhauled the language file quite significantly in terms of formatting, style and changing around a bunch of strings, such that the old language files became outdated. Please get in touch or submit a pull request if you'd like to update them or want to translate the plugin in your language.
* de-de (German) by RohFrenzy
* zh-tw (Chinese, Taiwanese Mandarin) by 咖波
* ru (Russian) by imDaniX

## Placeholders
Most of the messages have placeholders that the plugin will automatically populate. They follow an order in terms of %1% gets populated with the correct text, followed by %2%; so when updating the messages take care to ensure that the order of the placeholders remains.

To use an apostrophe or quotation mark in your message, prefix it with an additional one so that the config file doesn't think it's the end of the message. (e.g `'William's'` should be `'William''s'`)

## MineDown
> ℹ️ Please see the [MineDown README](https://github.com/Phoenix616/MineDown) for full syntax and formatting options!

HuskHomes is formatted with MineDown. The table below outlines the basic formatting options available for messages, although advanced MineDown syntax options are supported. Note that not all of the customization strings are formatted using MineDown; chat buttons, chat button hover tool-tips & item list dividers are not formatted.

### Classic Syntax
 Description   | Syntax             | More Info
 --------------|--------------------|---------------------------------------------------------------------
 Color legacy  |` &6Text           `| [Formatting codes](https://minecraft.gamepedia.com/Formatting_codes)
 Color         |` &gold&Text       `| [Color names](https://minecraft.gamepedia.com/Formatting_codes)
 RGB Hex Color |` &#ff00ff&Text    `| Full hexadecimal format 
 RGB Hex Color |` &#f0f&Text       `| Short format (equivalent to long one)
 Gradient      |` &#f0f-#000&Text  `| Inline gradients
 Rainbow       |` &rainbow&Text    `| Inline Rainbow
 Rainbow Phase |` &rainbow:20&Text `| Inline Rainbow with a phase
 Bold          |` **Text**         `| 
 Italic        |` ##Text##         `| 
 Underlined    |` __Text__         `| 
 Strikethrough |` ~~Text~~         `| 
 Obfuscated    |` ??Text??         `| 

### Simple Syntax
 Description                    | Syntax
 -------------------------------|---------------------------------------------------------
 General syntax                 |` [Text](text-color text-formatting... link hover text) `
 Simple Link                    |` [Text](https://example.com)                           `
 Simple Command                 |` [Text](/command to run)                               `
 Link + Hover                   |` [Text](https://example.com Hover Text)                `
 Text formatting                |` [Text](blue underline)                                `
 Gradient                       |` [Text](#fff-#000)                                     `
 Rainbow                        |` [Text](rainbow)                                       `
 Phased Rainbow                 |` [Text](rainbow:20)                                       `
 Text formatting + Link + Hover |` [Text](#0000ff underline https://example.com Hover Text) `
 
### Advanced Syntax
 Description        | Syntax                                 | More Info
 -------------------|----------------------------------------|----
 General syntax     |` [Text](action=value)                 `| [ClickEvent.Action](https://ci.md-5.net/job/BungeeCord/ws/chat/target/apidocs/net/md_5/bungee/api/chat/ClickEvent.Action.html), [HoverEvent.Action](https://ci.md-5.net/job/BungeeCord/ws/chat/target/apidocs/net/md_5/bungee/api/chat/HoverEvent.Action.html)
 Link               |` [Text](open_url=https://example.com) `|
 Color              |` [Text](color=red)                    `| [Color names](https://minecraft.gamepedia.com/Formatting_codes)
 RGB Hex Color      |` [Text](color=#ff00ff)                `| Full hexadecimal format
 RGB Hex Color      |` [Text](color=#f0f)                   `| Short format (equivalent to long one)
 RGB Color Gradient |` [Text](color=#fff-#000)              `| Gradient of two colors. (Supports all color forms)
 RGB Color Gradient |` [Text](color=#fff-#333-#222)         `| Gradient of three colors.
 RGB Rainbow        |` [Text](color=rainbow)                `| An RGB rainbow.
 Phased RGB Rainbow |` [Text](color=rainbow:50)             `| An RGB rainbow with a specific phase.
 Formatting         |` [Text](format=underline,bold)        `|
 Font               |` [Text](font=custom_font)             `| Set a custom font from a resource pack
 Run Command        |` [Text](run_command=/command string)  `| Run command on click
 Suggest Command    |` [Text](suggest_command=/command)     `| Suggest a command on click
 Simple Hover       |` [Text](hover=Hover Text)             `| Show hover text
 Hover Text         |` [Text](show_text=Hover Text)         `| Show hover text
 Hover Entity Info  |` [Text](show_entity=uuid:pig Name)    `| Show entity information.
 Hover Item Info    |` [Text](show_item=stone*2 nbt...)     `| Show item information, additional information needs to be provided as a string of the nbt in json
 Insertion          |` [Text](insert=insert into input)     `| Insert into input on shift click, can be combined with other events


## Example (English) Messages.yml
[Project Presentation](https://github.com/WiIIiam278/HuskHomes2/blob/master/src/main/resources/languages/en-gb.yml "Example (English) Messages.yml")