In **Ultimate Edition**, the localization task was divided into two parts. The first part is *Major Translation*, and the second is *Minor Translation*.

Besides this, you also need to do some preparation.

## Preparation

### Language

Choose a language, better not a language that already exists.

### Fonts

Blitz3D TSS (an engine that UE mod is using) will render a non-exist character in font with space. In order to make your translation can display normally, you need to choose some fonts for your translation.

The fonts **must** contain the characters that your translation uses, and making every file's size below 2MB is recommended.

### Work Directory

Create a directory for your localization. This will be helpful for management, and easier for packing.

When you make the localization, you should keep the localized file in the same directory path as the game.

For example, if the game directory is `C:\GameDirectory\Data\local.ini`, the localized file should save in `C:\WorkDirectory\Data\local.ini`.

## Major Translation

**Major Translation** means contents in the `Data\local.ini`. This part is required for all languages.

You can get the latest version from Github: https://raw.githubusercontent.com/Jabka666/scpcb-ue-my/no_opt/Data/local.ini

This part can be finished in the Weblate project, see [Weblate Project](#weblate-project).

### Weblate Project

Ultimate Edition has a localization project on ZiYue Weblate: https://weblate.ziyuesinicization.site/engage/scpcb-ue/

#### Current Progress

[![](https://weblate.ziyuesinicization.site/widgets/scpcb-ue/-/multi-auto.svg)](https://weblate.ziyuesinicization.site/engage/scpcb-ue/)

#### Why not Crowdin?

Crowdin requires pay-to-use, we don't have money.

## Fonts Configuration

`Data\fonts.ini` is the fonts configuration file.

If your localization uses the same font for different font files, then you can edit the configuration to let the game load the same font file for the different fonts.

This configuration can help you to reduce the size of the localization.

This is a sample of the configuration:

```ini
[Default]
File=Courier New.ttf
Size=16
Offset=0
```

* `File` is the font's file name.
* `Size` is the size of the texts.
* `Offset` is the offset when rendering.

     For example, if the text position is `100`, and the Offset is `3`, then the text will render at `103`.

## Minor Translation

**Minor Translation** is the contents except [Major Translation](#major_translation) in [Files List](#files-list).

Although this part of localization is also important, the localization can publish without minor translation.

## Publish

The localization will publish "automatically" when the `local.ini` is 100% proved, but only contains `local.ini`.

When you finish your localization, you should pack your work directory.

You can join [ZiYue Weblate Discord server](https://discord.gg/YHwu9SvvUw) or [Ultimate Edition Discord server](https://discord.gg/7H3GcGrbhH) to contact with ZiYueCommentary.

The localizations of Ultimate Edition are all manually published by ZiYueCommentary. After publishing, you can find your localization in the language selector of the game.

You should ensure every image file size is below 1MB, and remove all unnecessary files. 

Players need to download the localization which they need, and the server is in Hong Kong, so this step may take a lot of time. If your localization is removed all redundancy things, players will spend less time on this.

## Perfect translation

**Perfect translation** means the localization contains all files in [Files List](#files-list).

We suggest all localization should be a perfect translation.

## Files List

This table will list files that localization should contain.

| Path | File or Directory | Description | Require |
| ---- | ---- | ---- | ---- |
| `Data\local.ini` | File | See [Major Translation](#major-translation). | √ |
| `Data\fonts.ini` | File | See [Fonts Configuration](#fonts-configuration>). | × |
| `Data\achievements.ini` | File | Achievement of the game. | × |
| `Data\SCP-294.ini` | File | Drinks of SCP-294. | × |
| `Data\subtitles.ini` | File | Subtitles. It can be instead with `SFX`. | × |
| `Data\loading_screens.ini` | File | Loading screens. | × |
| `GFX` | Directory | Textures of the game. | × |
| `SFX` | Directory | Sounds. It can be instead with `Data\subtitles.ini`. | × |

## Language List

This is the list of languages that the game currently has.

See [Language List of Ultimate Edition](https://wiki.ziyuesinicization.site/index.php?title=Language_List_of_Ultimate_Edition).