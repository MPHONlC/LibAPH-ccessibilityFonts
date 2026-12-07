[SIZE="5"][COLOR="SeaGreen"]LibAPH-ccessibilityFonts[/COLOR][/SIZE]
[COLOR="Gray"][i]Free fonts any add-on can use, and a whole-UI font switch.[/i][/COLOR]

[SIZE="3"][COLOR="DarkOrchid"]Dependencies:[/COLOR][/SIZE]

Optionals for additional features:
[LIST]
[*] [url="https://www.esoui.com/downloads/info4917-LibAPH.html"][COLOR="#FF69B4"]LibAPH[/COLOR][/url] [COLOR="Gray"][i](Lists this add-on's build hash in /libaphhash)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info7-LibAddonMenu-2.0.html"][COLOR="#FF69B4"]LibAddonMenu-2.0[/COLOR][/url] [COLOR="Gray"][i](Required for the PC Settings Menu)[/i][/COLOR]
[/LIST]

Without them, other add-ons still get the fonts. Only the settings panel and the build hash are missing.

[SIZE="4"][COLOR="#4CAF50"]Fonts[/COLOR][/SIZE]

Shared fonts, so add-ons can use the same typefaces instead of each bundling a copy and making people download the same files twice.

[b]Readable[/b]
[LIST]
[*] [b]Atkinson Hyperlegible Next[/b]: made for low vision. [COLOR="Gray"][i]Latin only[/i][/COLOR]
[*] [b]Clean Sans 3[/b]: plain humanist sans. [COLOR="Gray"][i]+Cyrillic, based on Source Sans 3[/i][/COLOR]
[*] [b]Comic Neue[/b]: casual, rounded letters. [COLOR="Gray"][i]Latin only[/i][/COLOR]
[*] [b]Dyslexia Reader[/b]: weighted bottoms for dyslexic readers. [COLOR="Gray"][i]+Cyrillic, based on OpenDyslexic[/i][/COLOR]
[*] [b]Lexend[/b]: wide spacing for easier reading. [COLOR="Gray"][i]Latin only[/i][/COLOR]
[*] [b]Literacy Sans[/b]: made for people learning to read. [COLOR="Gray"][i]+Cyrillic, based on Andika[/i][/COLOR]
[*] [b]Luciole[/b]: made for visually impaired readers. [COLOR="Gray"][i]Latin only[/i][/COLOR]
[*] [b]Noto Sans[/b]: neutral sans. [COLOR="Gray"][i]+Cyrillic[/i][/COLOR]
[/LIST]

[b]Book and carved[/b]
[LIST]
[*] [b]Cinzel[/b]: Roman inscription capitals. [COLOR="Gray"][i]Latin only[/i][/COLOR]
[*] [b]EB Garamond[/b]: old book serif. [COLOR="Gray"][i]+Cyrillic[/i][/COLOR]
[*] [b]Roboto Slab[/b]: heavy slab serif. [COLOR="Gray"][i]+Cyrillic[/i][/COLOR]
[/LIST]

[b]Handwritten[/b]
[LIST]
[*] [b]Caveat[/b]: quick pen handwriting. [COLOR="Gray"][i]+Cyrillic[/i][/COLOR]
[*] [b]Scribe Calligraphy[/b]: broad-nib calligraphy. [COLOR="Gray"][i]Latin only, based on Almendra[/i][/COLOR]
[/LIST]

[b]Machine[/b]
[LIST]
[*] [b]JetBrains Mono[/b]: code monospace. [COLOR="Gray"][i]+Cyrillic[/i][/COLOR]
[*] [b]Special Elite[/b]: worn typewriter. [COLOR="Gray"][i]Latin only[/i][/COLOR]
[/LIST]

[b]Loud[/b]
[LIST]
[*] [b]Arcade Pixel[/b]: 8-bit arcade. [COLOR="Gray"][i]+Cyrillic, based on Press Start 2P[/i][/COLOR]
[*] [b]Old Blackletter[/b]: German blackletter. [COLOR="Gray"][i]Latin only, based on UnifrakturCook[/i][/COLOR]
[*] [b]Old Slavic[/b]: Slavic display capitals. [COLOR="Gray"][i]+Cyrillic, based on Ruslan Display[/i][/COLOR]
[*] [b]Oswald[/b]: tall and condensed. [COLOR="Gray"][i]+Cyrillic[/i][/COLOR]
[*] [b]Nunito[/b]: fully rounded ends. [COLOR="Gray"][i]+Cyrillic[/i][/COLOR]
[*] [b]Rubik[/b]: rounded square corners. [COLOR="Gray"][i]+Cyrillic[/i][/COLOR]
[/LIST]

[b]Japanese, Korean and Chinese[/b]
[LIST]
[*] [b]Galmuri11[/b]: pixel. [COLOR="Gray"][i]+CJK: Cyrillic, Japanese, Korean, part of Chinese[/i][/COLOR]
[*] [b]Noto Sans CJK[/b]: plain sans. [COLOR="Gray"][i]All: Cyrillic, Japanese, Korean, Chinese[/i][/COLOR]
[*] [b]Noto Serif CJK[/b]: book serif. [COLOR="Gray"][i]+CJK: Cyrillic, Japanese, the 2,350 common hangul syllables, part of Chinese[/i][/COLOR]
[*] [b]Pencil Script[/b]: soft pencil handwriting. [COLOR="Gray"][i]+CJK: Cyrillic, Japanese, the 2,350 common hangul syllables, part of Chinese, based on LXGW WenKai[/i][/COLOR]
[/LIST]

Each typeface name ends in a language tag. Pick one that covers your client's language, or that text shows up empty:
[LIST]
[*] [b]Latin only:[/b] English, French, German, Spanish
[*] [b]+Cyrillic:[/b] adds Russian
[*] [b]+CJK:[/b] adds Cyrillic, Japanese, Korean and part of Chinese
[*] [b]All:[/b] every language the game has, plus Korean. Noto Sans CJK is the only one, with all 6,763 GB 2312 hanzi and the extra Latin letters (Ł, Š, Ÿ) from Source Sans 3.
[/LIST]
Atkinson Hyperlegible Next and Dyslexia Reader also have a bold file. The eight game faces [COLOR="Gray"][i](Antique, Bold, Chat, Gamepad Bold, Gamepad Light, Gamepad Medium, Handwritten, Stone Tablet)[/i][/COLOR] have no tag, since their coverage follows the client's language. The whole library is about 88 MB on disk, mostly the three CJK faces.

[SIZE="4"][COLOR="#4CAF50"]Adding your own fonts[/COLOR][/SIZE]

ESO add-ons can't scan a folder, so fonts aren't detected on their own. A dropped file works as soon as it's named once.

[LIST=1]
[*] Convert it. The game only loads .slug fonts, so an .otf or .ttf won't work as it is. The steps are in Converting a font to .slug below.
[*] Drop the .slug file into the LibAPH-ccessibilityFonts folder.
[*] Open the settings panel, type filename.slug = Display Name in [b]Add a font[/b] under [b]Your own fonts[/b] and press Enter. The name is optional. Add as many as you like, one at a time.
[*] The list under [b]Your own fonts[/b] shows each font as loaded in green, or in red when its file isn't in the folder, so it can't load. [b]Remove a font[/b] takes one off the list; its file stays in the folder.
[/LIST]

It then shows up wherever these fonts are offered, including other add-ons that read the library.

[SIZE="4"][COLOR="#4CAF50"]Converting a font to .slug[/COLOR][/SIZE]

slugfont.exe is the converter ZeniMax ships with the game, next to eso64.exe. It turns one .ttf or .otf into one .slug. It's a Windows program, so Linux runs it through Wine or Proton.

[b]Where to find it[/b]

Install Folder The Elder Scrolls Online/game/client. These are the default folders:

[b]Steam on Linux:[/b]
[CODE]~/.local/share/Steam/steamapps/common/Zenimax Online/The Elder Scrolls Online/game/client[/CODE]

[b]Steam on Windows:[/b]
[CODE]C:\Program Files (x86)\Steam\steamapps\common\Zenimax Online\The Elder Scrolls Online\game\client[/CODE]

[b]ZeniMax launcher on Windows:[/b]
[CODE]C:\Program Files (x86)\Zenimax Online\The Elder Scrolls Online\game\client[/CODE]

A Steam library on another drive has the same folders from steamapps on. On Windows, search File Explorer for slugfont.exe. On Linux, this finds it:

[CODE]find ~ /mnt -name slugfont.exe 2>/dev/null[/CODE]

[b]On Windows[/b]

[LIST=1]
[*] Put the font in a folder of its own, such as C:\Fonts.
[*] Open that folder in File Explorer, type cmd in the address bar and press Enter.
[*] Run the converter, with your install's folder and your font's file name:
[/LIST]

[CODE]"C:\Program Files (x86)\Zenimax Online\The Elder Scrolls Online\game\client\slugfont.exe" "MyFont-Regular.ttf" -o "MyFont-Regular.slug"[/CODE]

MyFont-Regular.slug shows up next to the font. To convert every font in the folder:

[CODE]for %f in (*.ttf *.otf) do "C:\Program Files (x86)\Zenimax Online\The Elder Scrolls Online\game\client\slugfont.exe" "%f" -o "%~nf.slug"[/CODE]

PowerShell needs & in front of the quoted path:

[CODE]& "C:\Program Files (x86)\Zenimax Online\The Elder Scrolls Online\game\client\slugfont.exe" "MyFont-Regular.ttf" -o "MyFont-Regular.slug"[/CODE]

[b]On Linux[/b]

[LIST=1]
[*] Install Wine from your distro's packages, or use Proton below.
[*] Open a terminal in the font's folder. These are bash commands, so type bash first if you use another shell.
[*] Save the converter's path, with your own library's folder, then run the converter and check the file. The last line prints guls for a good one:
[/LIST]

[CODE]SLUG="$HOME/.local/share/Steam/steamapps/common/Zenimax Online/The Elder Scrolls Online/game/client/slugfont.exe"
wine "$SLUG" MyFont-Regular.ttf -o MyFont-Regular.slug
head -c 4 MyFont-Regular.slug[/CODE]

To convert every font in the folder:

[CODE]for f in *.ttf *.otf; do wine "$SLUG" "$f" -o "${f%.*}.slug"; done[/CODE]

With no Wine installed, Steam's Proton runs it too. Use a Proton version you have and a new empty folder for STEAM_COMPAT_DATA_PATH, which keeps the game's own Proton files out of it. The first run takes longer while it sets that folder up.

[CODE]mkdir -p "$HOME/slug-prefix"
STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
STEAM_COMPAT_DATA_PATH="$HOME/slug-prefix" \
"$HOME/.local/share/Steam/steamapps/common/Proton 10.0/proton" run "$SLUG" MyFont-Regular.ttf -o MyFont-Regular.slug[/CODE]

[b]If it doesn't work[/b]

[LIST]
[*] Error: Cannot open input file. The font's name or path is wrong.
[*] Error: No input file name specified. The command has no font in it.
[*] The game shows a different font and no error. The path still ends in .ttf or .otf instead of .slug.
[/LIST]

slugfont_readme.txt sits next to the converter, and the Font Conversion section of the [URL="https://sluglibrary.com/SlugManual.pdf"]Slug manual[/URL] lists every option.

[SIZE="4"][COLOR="#4CAF50"]Typeface for the whole UI[/COLOR][/SIZE]
[LIST]
[*] Points the game's fonts at one typeface: most UI text, other add-ons, names above characters, prompts and combat numbers. Off by default.
[*] The Preview shows each language in your typeface; blanks or boxes mean it lacks that language.
[*] Changes apply with no reload. A few things, such as ability-bar numbers, need a game restart, and tight layouts may overflow.
[*] [b]Fit text to its boxes[/b] (on by default) sizes the typeface to take the game font's room, so menu entries stay on one line.
[*] Dyslexia Reader also sets font size 18, indent 2 and line spacing 0.
[*] Text unreadable? Type [b][color=#00FFFF]/aphfontsoff[/color][/b] in chat to turn every setting off.
[/LIST]

[SIZE="4"][COLOR="#4CAF50"]Font size[/COLOR][/SIZE]
[LIST]
[*] [b]Use one font size for the whole UI:[/b] 1 to 100 on the slider, any size in the box. Names above characters and combat numbers keep theirs.
[*] [b]Thicker Text:[/b] the game's heavier shadow or outline.
[*] [b]Bold:[/b] swaps in the bold file (Atkinson Hyperlegible Next and Dyslexia Reader only).
[/LIST]

[SIZE="4"][COLOR="#4CAF50"]Text format[/COLOR][/SIZE]
[LIST]
[*] [b]Align text:[/b] left, center or right.
[*] [b]Line spacing[/b] and [b]Indent:[/b] -100 to 100, 0 is the game's own. Indent moves wrapped lines; [b]Move the first line too[/b] (experimental) moves the whole label.
[*] [b]Move left or right[/b] and [b]Move up or down:[/b] -50 to 50.
[*] [b]Change case:[/b] Sentence case, lowercase, UPPERCASE, Capitalize Each Word or tOGGLE cASE.
[*] [b]Underline[/b], [b]Strikethrough[/b] and one font color. Item quality and other in-line colors stay.
[*] Labels only: buttons, edit boxes and chat keep their look. [b]Reset Text Format[/b] undoes it.
[/LIST]

[SIZE="4"][COLOR="#4CAF50"]Each kind of text[/COLOR][/SIZE]
[LIST]
[*] Size (25 to 300%), line spacing, indent and moves for one kind: body text, headings, announcements, conversations, books, key hints, gamepad menus, Tales of Tribute, or other add-ons' text.
[*] Values add to the whole-UI ones. [b]Reset This Kind[/b] and [b]Reset Every Kind[/b] put them back.
[*] A preview under the sliders shows the kind with text the game already has; with a controller it shows beside the menu.
[/LIST]

[SIZE="4"][COLOR="#4CAF50"]For other add-on authors[/COLOR][/SIZE]

Depend on it so you never bundle the files yourself:

[CODE]## OptionalDependsOn: LibAPH-ccessibilityFonts[/CODE]

Then read the global LibAPHccessibilityFonts, and fall back to a built-in font when it's missing:

[CODE]if LibAPHccessibilityFonts then
    for _, font in ipairs(LibAPHccessibilityFonts.GetFonts()) do
        d(font.name, font.file)
    end
    local fontString = LibAPHccessibilityFonts.BuildFont("dyslexiareader", 24, "soft-shadow-thick")
    if fontString then myLabel:SetFont(fontString) end
end[/CODE]

[LIST]
[*] [b]LibAPHccessibilityFonts.GetFonts()[/b]: lists every face as { id, name, file, bold }. bold is nil for a face with no bold file.
[*] [b]LibAPHccessibilityFonts.GetFontFile(id)[/b]: gives the file path of a face, or nil.
[*] [b]LibAPHccessibilityFonts.GetBoldFile(id)[/b]: gives the bold file path of a face, or nil when it has none.
[*] [b]LibAPHccessibilityFonts.HasBold(id)[/b]: says whether a face has a bold file.
[*] [b]LibAPHccessibilityFonts.BuildFont(id, size, style, bold)[/b]: gives a ready font string, file|size|style, or nil. With bold set to true it uses the bold file, or the regular one when the face has none.
[*] [b]LibAPHccessibilityFonts.Register(id, name, file, bold)[/b]: adds a face from your own add-on to the list, for everyone. bold is the path of its bold file and can be left out.
[*] [b]LibAPHccessibilityFonts.FormatLabel(label, options)[/b]: sets a label's typeface, size, alignment, line spacing, indent, case, underline, strikethrough and color in one call.
[*] [b]LibAPHccessibilityFonts.ConvertCase(text, mode)[/b]: gives the text in another case. Color codes stay, and text with a link comes back unchanged.
[*] [b]LibAPHccessibilityFonts.ChosenSize()[/b]: gives the size the player set for the whole UI, or nil when that's off.
[/LIST]

IDs are the font's name in lower case with no spaces, such as caveat, ebgaramond, notosanscjk and dyslexiareader. gameantique, gamebold, gamechat, gamepadbold, gamepadlight, gamepadmedium, gamehandwritten and gamestonetablet are the game's own faces, and user:<filename> is a font a player listed.

[b]Styling your own labels[/b]

FormatLabel takes a label and the options you want changed. Anything you leave out stays as it is:

[CODE]local fonts = LibAPHccessibilityFonts
if fonts then
    fonts.FormatLabel(myLabel, {
        font = "dyslexiareader",
        size = 24,
        style = "soft-shadow-thick",
        align = TEXT_ALIGN_CENTER,
        line_spacing = 4,
        indent = -8,
        case = fonts.CASE_SENTENCE,
        underline = true,
        strikethrough = false,
        color = { 1, 0.8, 0.2, 1 },
    })
end[/CODE]

[LIST]
[*] [b]font[/b]: a font ID. Game call: SetFont.
[*] [b]size[/b]: the font size, 18 if you leave it out. Needs font. Game call: SetFont.
[*] [b]style[/b]: a font effect, soft-shadow-thin if you leave it out. Needs font. Game call: SetFont.
[*] [b]bold[/b]: true uses the face's bold file, or its regular one when it has none. Needs font. Game call: SetFont.
[*] [b]align[/b]: TEXT_ALIGN_LEFT, TEXT_ALIGN_CENTER or TEXT_ALIGN_RIGHT. Game call: SetHorizontalAlignment.
[*] [b]line_spacing[/b]: above 0 adds room between lines, below 0 pulls them closer, 0 is the game's own. Game call: SetLineSpacing.
[*] [b]indent[/b]: above 0 moves wrapped lines to the right, below 0 to the left, 0 is the game's own. Game call: SetNewLineX.
[*] [b]case[/b]: CASE_NONE, CASE_UPPER, CASE_LOWER, CASE_SENTENCE, CASE_CAPITALIZE or CASE_TOGGLE, read from the library. Game calls: SetModifyTextType, SetText.
[*] [b]underline[/b]: true or false. Game call: SetUnderline.
[*] [b]strikethrough[/b]: true or false. Game call: SetStrikethrough.
[*] [b]color[/b]: { r, g, b, a }, each from 0 to 1. Game call: SetColor.
[/LIST]

CASE_UPPER stays on the label through later SetText calls. The other modes rewrite the text once, so new text needs its own call:

[CODE]myLabel:SetText(fonts.ConvertCase(newText, fonts.CASE_SENTENCE))[/CODE]

FormatLabel is for labels. For a button or an edit box, pass the BuildFont string to its own SetFont.

A player's Text format settings reach your labels too and win while they're on. They belong to the player, so add-ons have no call to change them.

To ship a font with your add-on, convert it, put it in your folder and name it once:

[CODE]LibAPHccessibilityFonts.Register("myfont", "My Font", "MyAddOn/fonts/MyFont.slug")[/CODE]

[center]
[SIZE="5"][COLOR="Red"]LICENSE & USAGE[/COLOR][/SIZE]

Copyright © 2026 [COLOR="#FF69B4"]@APHONlC[/COLOR]. All rights reserved. See LICENSE.md

The fonts keep their own licenses, reproduced in full in LICENSE.md: the SIL Open Font License 1.1, the Apache License 2.0 [COLOR="Gray"][i](Roboto Slab, Special Elite)[/i][/COLOR] and CC BY 4.0 [COLOR="Gray"][i](Luciole)[/i][/COLOR]. All of them were converted to .slug, some were set to fixed weights or cut to a subset, and LICENSE.md lists the changes for each one. Fonts whose license reserves their name carry a new name here, with the original named in the Based on column. The Lua loader is the only part under my terms.

[COLOR="Gray"][i](For permissions or inquiries, contact [COLOR="#FF69B4"]@APHONlC[/COLOR] on ESOUI.)[/i][/COLOR]

[SIZE="5"][COLOR="Red"]Credits[/COLOR][/SIZE]
[b][COLOR="Orange"]I would like to thank the following:[/COLOR][/b]
[COLOR="Gray"][i](For providing resources and their awesome projects)[/i][/COLOR]
[url="https://wiki.esoui.com/Main_Page"][color=#fa9c1b]ESOUI Wiki[/color][/url]
[url="https://github.com/esoui/esoui"][color=#fa9c1b]@sirinsidiator[/color][/url]
[url="https://www.esoui.com/downloads/info4074-ESOluaAPIintellisenseforVisualStudioCode.html"][color=#fa9c1b]@Flat-Badger-1971[/color][/url]
[url="https://www.esoui.com/downloads/info2601.html"][color=#fa9c1b]@Baertram[/color][/url][COLOR="Gray"][i](Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")[/i][/COLOR]
[url="https://www.esoui.com/downloads/info7.html"][color=#fa9c1b]@sirinsidiator & @Seerah[/color][/url][COLOR="Gray"][i](LibAddonMenu-2.0)[/i][/COLOR]
[url="https://abbiecod.es"][color=#fa9c1b]Abbie Gonzalez[/color][/url][COLOR="Gray"][i](Dyslexia Reader, from OpenDyslexic)[/i][/COLOR]
[url="https://github.com/adobe-fonts/source-sans"][color=#fa9c1b]Adobe[/color][/url][COLOR="Gray"][i](Clean Sans 3 from Source Sans 3, and the added Latin letters in Noto Sans CJK)[/i][/COLOR]
[url="https://github.com/notofonts/noto-cjk"][color=#fa9c1b]Adobe[/color][/url][COLOR="Gray"][i](Noto Sans CJK, Noto Serif CJK)[/i][/COLOR]
[url="https://fonts.google.com/specimen/Almendra"][color=#fa9c1b]Ana Sanfelippo[/color][/url][COLOR="Gray"][i](Scribe Calligraphy, from Almendra)[/i][/COLOR]
[url="https://fonts.google.com/specimen/Special+Elite"][color=#fa9c1b]Brian J. Bonislawsky, Astigmatic[/color][/url][COLOR="Gray"][i](Special Elite)[/i][/COLOR]
[url="https://fonts.google.com/specimen/UnifrakturCook"][color=#fa9c1b]j. 'mach' wust[/color][/url][COLOR="Gray"][i](Old Blackletter, from UnifrakturCook)[/i][/COLOR]
[url="https://ctan.org/pkg/luciole"][color=#fa9c1b]Laurent Bourcellier & Jonathan Fabreguettes[/color][/url][COLOR="Gray"][i](Luciole)[/i][/COLOR]
[url="https://github.com/quiple/galmuri"][color=#fa9c1b]Lee Minseo[/color][/url][COLOR="Gray"][i](Galmuri11)[/i][/COLOR]
[url="https://github.com/lxgw/LxgwWenKai"][color=#fa9c1b]LXGW[/color][/url][COLOR="Gray"][i](Pencil Script, from LXGW WenKai)[/i][/COLOR]
[url="https://github.com/fontworks-fonts/Klee"][color=#fa9c1b]The Klee Project Authors[/color][/url][COLOR="Gray"][i](Pencil Script, from Klee One through LXGW WenKai)[/i][/COLOR]
[url="https://fonts.google.com/specimen/Ruslan+Display"][color=#fa9c1b]Oleg Snarsky, Denis Masharov, Vladimir Rabdu[/color][/url][COLOR="Gray"][i](Old Slavic, from Ruslan Display)[/i][/COLOR]
[url="https://software.sil.org/andika"][color=#fa9c1b]SIL International[/color][/url][COLOR="Gray"][i](Literacy Sans, from Andika)[/i][/COLOR]
[url="https://github.com/googlefonts/atkinson-hyperlegible-next"][color=#fa9c1b]The Atkinson Hyperlegible Next Project Authors[/color][/url][COLOR="Gray"][i](Atkinson Hyperlegible Next)[/i][/COLOR]
[url="https://github.com/googlefonts/caveat"][color=#fa9c1b]The Caveat Project Authors[/color][/url][COLOR="Gray"][i](Caveat)[/i][/COLOR]
[url="https://github.com/NDISCOVER/Cinzel"][color=#fa9c1b]The Cinzel Project Authors[/color][/url][COLOR="Gray"][i](Cinzel)[/i][/COLOR]
[url="https://github.com/crozynski/comicneue"][color=#fa9c1b]The Comic Neue Project Authors[/color][/url][COLOR="Gray"][i](Comic Neue)[/i][/COLOR]
[url="https://github.com/octaviopardo/EBGaramond12"][color=#fa9c1b]The EB Garamond Project Authors[/color][/url][COLOR="Gray"][i](EB Garamond)[/i][/COLOR]
[url="https://github.com/JetBrains/JetBrainsMono"][color=#fa9c1b]The JetBrains Mono Project Authors[/color][/url][COLOR="Gray"][i](JetBrains Mono)[/i][/COLOR]
[url="https://github.com/googlefonts/lexend"][color=#fa9c1b]The Lexend Project Authors[/color][/url][COLOR="Gray"][i](Lexend)[/i][/COLOR]
[url="https://github.com/notofonts/latin-greek-cyrillic"][color=#fa9c1b]The Noto Project Authors[/color][/url][COLOR="Gray"][i](Noto Sans)[/i][/COLOR]
[url="https://github.com/googlefonts/nunito"][color=#fa9c1b]The Nunito Project Authors[/color][/url][COLOR="Gray"][i](Nunito)[/i][/COLOR]
[url="https://github.com/googlefonts/OswaldFont"][color=#fa9c1b]The Oswald Project Authors[/color][/url][COLOR="Gray"][i](Oswald)[/i][/COLOR]
[url="https://fonts.google.com/specimen/Press+Start+2P"][color=#fa9c1b]The Press Start 2P Project Authors[/color][/url][COLOR="Gray"][i](Arcade Pixel, from Press Start 2P)[/i][/COLOR]
[url="https://github.com/googlefonts/robotoslab"][color=#fa9c1b]The Roboto Slab Project Authors[/color][/url][COLOR="Gray"][i](Roboto Slab)[/i][/COLOR]
[url="https://github.com/googlefonts/rubik"][color=#fa9c1b]The Rubik Project Authors[/color][/url][COLOR="Gray"][i](Rubik)[/i][/COLOR]

[b][COLOR="Orange"]Requested By:[/COLOR][/b]
[color="#FF69B4"]@AHB182[/color]
[color="#FF69B4"]@HeyIt'sAmber[/color]

[b][COLOR="Orange"]Testers & Suggestions:[/COLOR][/b]
[color="#FF69B4"]@Drakius192[/color]
[color="#FF69B4"]@AHB182[/color]
[color="#FF69B4"]@HeyIt'sAmber[/color]

[b][color=#9CD04C]Check out my other addons/projects:[/color][/b]

[url="https://www.esoui.com/downloads/fileinfo.php?id=4388#info"][color=#fa9c1b]Auto Lua Memory Cleaner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4116#info"][color=#fa9c1b]Permanent Memento[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=3249#info"][color=#fa9c1b]Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater[/color][/url] [COLOR="Gray"][i](Linux, macOS, SteamDeck, & Windows)[/i][/COLOR]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4965#info"][color=#fa9c1b]APH Search[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4964#info"][color=#fa9c1b]APH-On Manager[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4963#info"][color=#fa9c1b]APH Profiler[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4962#info"][color=#fa9c1b]APH FPS Graph[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4961#info"][color=#fa9c1b]APH CodeRunner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4922#info"][color=#fa9c1b]Character Bound Item Hider[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4923#info"][color=#fa9c1b]One APH a Time[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4960#info"][color=#fa9c1b]ALC Benchmark[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4917#info"][color=#fa9c1b]LibAPH[/color][/url]

[b][color=#ff3300][SIZE="4"]BUG REPORTS[/SIZE][/color][/b]
If you encounter any issues, please submit a report [url="https://www.esoui.com/portal.php?id=360&a=listbugs"]here[/url]
For feature requests, please submit them [url="https://www.esoui.com/portal.php?id=360&a=listfeatures"]here[/url]
[/center]
