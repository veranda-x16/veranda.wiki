# The Veranda manual

Veranda is a graphical desktop for the Commander X16. It runs on a
stock X16 at 640 x 480. It has windows, menus, icons, a dock and many
programs: a word processor, a spreadsheet, a paint program, a text
editor, network programs, games and a BASIC.

This manual is for people who want to **use** Veranda. You should know
your X16 (the SD card, `LOAD`, `RUN`), but you do not need to know
Veranda.

![The Veranda desktop](https://raw.githubusercontent.com/wiki/veranda-x16/veranda/img/desktop-icons.png)

New in Veranda 1.1.1: a fix for programs set aside while data
arrives, and an experimental build for the K2's Wi-Fi chip. In 1.1.0:
Veranda File Share (the SD card on your home network), internet radio,
the FujiNet games and a Game Kit. See [What's new](Whats-new).

## Start here

1. [Installing Veranda](Installing): the package on the SD card, the
   first start. [Veranda Shop](Shop) adds the optional programs.
2. [The desktop](The-desktop): windows, menus, the dock, Alt+Tab.
3. [Your first letter](Your-first-letter): write, save and open a
   letter with Veranda Write.
   [Your first song](Your-first-song) makes a loop with Veranda
   Composer.
4. [Files and folders](Files-and-folders): long names, copy, move,
   the trash, find.
5. [Date, time and time zone](Date-and-time): set the clock.
6. [Preferences](Preferences): themes, desktop pictures, sounds,
   the pointer.
7. [BASIC and back](BASIC-and-back): leave Veranda for BASIC and
   come back.
8. [Help on the X16](Help-on-the-X16): read this manual on the
   machine.

## The programs

| Kind | Programs |
|---|---|
| Writing | [Veranda Write](Veranda-Write) (the word processor), [Veranda Edit](Veranda-Edit) (plain text), [Veranda PDF](PDF) (reading PDF files) |
| Numbers | [Veranda Calc](Veranda-Calc) (a spreadsheet), [Calculator](Calculator) |
| Pictures | [Veranda Pictures](Pictures), [Paint](Paint), [Colour Paint](Colour-Paint), [View](View) |
| Organising | [Calendar](Calendar), [Dex](Dex) (addresses), [Note Pad](Note-Pad), [Photo and Text Manager](Photo-and-Text-Manager) |
| System | [Preferences](Preferences), [Disk Tools](Disk-Tools), [About this X16](About-this-X16), [Veranda Update](Veranda-Update), [Veranda Shop](Shop) (the optional programs), [Veranda File Share](Veranda-File-Share) (the card on the network: copy files from a PC), [Archive](Archive) (C64 GEOS disk images), [FontEd](FontEd) |
| Music and video | [MOD Player](MOD-Player), [MIDI Player](MIDI-Player) (MIDI and ZSM), [Veranda Radio](Radio) (chip music, ZSM and MIDI from the web), [Veranda Composer](Veranda-Composer) (loops on the YM2151), [SID Player](SID-Player), [VIDKIT Player](VIDKIT-Player) (SPV video, WAV and ZCM audio) |
| Games | [Solitaire](Solitaire), [Lighthouse Pinball](Lighthouse-Pinball), [Harbour Walls](Harbour-Walls), [geoChess](geoChess), [FujiNet games](Games-Lobby) (beta: the Games Lobby, Five Card Stud, Fujitzee, Sea Battle, Texas Hold'em, Blackjack, Fujirkle and FujiBarrage with players on other 8-bit computers, and Syn-Ack Wire) |
| Programming | [VeraBASIC](VeraBASIC), [Veranda Console](Console) (BASIC at once, DOS commands), [Veranda Asm](Veranda-Asm) (65C02 assembly into Veranda programs) |

The programs of the last three rows (and Veranda Chat, Claude, Ask,
Gemini and Gopher) are **optional**: a release's main package leaves
them out, and [Veranda Shop](Shop) installs, updates and removes
them, one by one. Veranda Console stays in the main package.

Small programs that open over other programs are called **desk
accessories**: see [Desk accessories](Desk-accessories).

## The network

Veranda can go online through TexElec's Serial & ESP32 Network Card
(a Wi-Fi modem).

- [Network setup](Network-setup): the card, Wi-Fi, TLS, security.
- [Veranda Zimodem](Veranda-Zimodem): the optional modem firmware
  (File Share and internet radio need it), and [Flashing the
  modem](Flashing-the-modem), step by step.
- [Term](Term): a terminal for BBSes and Telnet.
- [Veranda Web](Web): web pages, search, forms and pictures.
- [Veranda Maps](Maps): OpenStreetMap's maps, search for places, places kept.
- [Veranda FTP](Veranda-FTP), [Veranda Gopher](Veranda-Gopher),
  [Veranda Chat](Veranda-Chat) (IRC), [Veranda Gemini](Veranda-Gemini)
  (Gemini, web pages, Wikipedia).
- [Veranda Claude](Veranda-Claude) and [Veranda Ask](Veranda-Ask):
  chat with AI models.
- [Veranda Update](Veranda-Update): bring the card up to date.
- [Veranda Shop](Shop): install the optional programs.

## Reference

- [What's new](Whats-new): what changed in each version.
- [Keyboard shortcuts](Keyboard-shortcuts): every key in one page.
- [Troubleshooting and FAQ](Troubleshooting): when something does
  not work.
- [For developers](For-developers): the SDK and the source.
- [Licences](Licences): Veranda's licence and the other programs'.

## About this manual

This manual describes **Veranda 1.1.1**, with the
**Sunroom** look (the default style).

Veranda is MIT-licensed. Copyright (c) 2026 Marcin Spoczynski.
