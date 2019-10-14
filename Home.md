Welcome to the scanmem wiki!

Some hints about using GameConqueror(Linux)<br>
**scanman** is a console program to search the memory of a process using cryptic commands<br>
**GameConqueror** is a graphical user interface(GUI) which makes the use of scanman much more easier
## DONT use cheating tools while playing multiplayer games!<br>
Steam will BAN your account if they detect such .. utilities running on your system!<br>
Various companies thread you with permanent bans:<br>
You may have paid for the game.. but you will never be able to play it again due to cheating.. <br>

It seems safe(at the moment) to use them while playing solo. But this may change in the future.

### Usage of GameConqueror<br>
All you have to do is to run a program(game) and also run GameConqueror.<br>
1. **First you have to tell GameConqueror which process you want to examine**<br>
Lets say you want to play a game like _The Forest_ (using steams proton whatever)<br>
_Its IMPORTANT to not just run the game(launcher), you have to be IN the game(after reloading a save game f.ex.)_<br>
Hit CTRL+F (or click the monitor icon in GC) to open the process window<br>
Sort the PID(process ids) so the highest PID number is on top _(not necessary but may be helpful)_<br>
Select the process field to enter the name of the game _(here: The Forest; typing forest will do)_<br>
You may find not only one process with this name as there may be more due to config or emulation<br>
Steam proton running games looks like **Z:\path\steamapps\common\The Forest\TheForest.exe** _(letter/path may vary)_<br>
2. **Decide which TYPE of data you are looking for**<br>
Most people are looking for stuff like gold(money!!) or stats like life points, stamina, strenght,..<br>
You can search for everything. But alas! It will take some time to figure out HOW it is stored..<br>
Older games(dos!) tried to spend as little memory as possible. Therefore they used UINT8 for most values.<br>
Obviously its impossible to store the value of 100000 pieces of gold in two bytes(max:65535).<br>
So they used a different type for the gold like INT32(if +/- were important) otherwise UINT32.<br>
To keep things EASY have a look at the following list, decide depending on game(dos/win/win32/whatever):<br>
1.) **DOS-games using dosbox**: INT8/UINT8/INT16/UINT16<br>
_Be warned: DOSgames tend to save values on ODD adresses sometimes, so search for INT16/UINT16 may fail_<br>
2.) **Windows games(older ones)**: INT16/UINT16/INT32/UINT32<br>
3.) **Windows games(recent ones)**: INT32/UINT32(mostly) INT64/UINT64(up today never seen)<br>
4.) **Unity driven games**: a pain in the .. try FLOAT32 -.-<br>
see https://en.wikipedia.org/wiki/List_of_Unity_games

3. **The first search..**<br>
Lets search for the adress which contains the value of stamina.<br>
To get a quick overview about possible search parameters hover the mousepointer over the quotation mark.<br>
You may enter one value like 100 OR a value range like 75..100 _(watch the two full stops between the numbers!)_<br>
I had already figured out that the value of stamina in this game(the forest) is stored as a FLOAT32 number.<br>
And it is _near_ 100.0 so if the stamina is already maxed(at the moment) it should be between 97..100!<br>
01.) **hit the reload button** (or press CTRL+R) located right of the search symbol<br>
02.) **change the value type**(from INT32) to FLOAT32<br>
03.) leave the search "depht" at normal<br>
04.) **enter 97..100** in the search field<br>
05.) **hit the search symbol** or press CTRL+ENTER to start the search _(DO NOT hit the reload button!)_<br>
The search takes between a couple of seconds up to some minutes. Be patient!<br>
Usually there will be hundreds of thousands(if not millions) possible adresses found<br>
Dont panic! We will see soon how to narrow the possibilities to a more "usable" size<br>
06.) **Change something in the game**<br>
In this case you should run around to drop your stamina<br>
Hit ESC to stop your game and switch back to GC<br>
07.) **Enter < in the search field**<br>
This will look for any changes of already "found" adresses which has their values been **decreased**<br>
08.) **hit the search symbol** once more to search for decreased values _(DO NOT hit the reload button!)_<br>
This search will take some more time due to comparison of plenty adresses<br>
09.) Get back to the game, "unpause" it and let the stamina increase until full(stand still)<br>
Hit ESC to stop your game and switch back to GC<br>
10.) **Enter > in the search field**<br>
This will look for any changes of already "found" adresses which has their values been **increased**<br>
11.) **hit the search symbol** again to search for increased values _(DO NOT hit the reload button!)_<br>
12.) **enter 97..100** in the search field again and perform the next search<br>
As the stamina should be near maximum this will cut any values below 97.0 and above 100.0<br>
If the possible entries are below 10000 you can finally VIEW all of them<br>
Set the sort order to values(not adresses) (hit the value colon once)<br>
Go back to entry 06 and repeat until you get <50 entries<br>
13.) **Finally narrowed down to some dozens of adresses..**<br>
In this game there are TWO adresses which store the same value!<br>
But only ONE of them is usable, it should be the one ending on xxxC.<br>
Double click this adress to add it into the right window(or use contextmenu)<br>
FREEZE the adress(hit the box left of the entry)<br>
Go back to the game and see if the value changes while you are running. If not then.. congrats!<br>

### Data value types
There are various ways of storing data on a computer. The following list covers the "easier" integer values:<br>
1.) **INT8(byte)**  1 Byte ; Integer signed value from -128 to 127; Very old(DOS-games?)<br>
2.) **UINT8(byte)** 1 Byte ; Integer UNsigned value from 0 to 256; Very old(DOS-games)<br>
3.) **INT16(word)** 2 Bytes; Integer signed value from -32768 to 32767; Old(DOS/Win3.11)<br>
4.) **UINT16(word)** 2 Bytes; Integer UNsinged value from 0 to 65535; Old(DOS/Win3.11)<br>
5.) **INT32(dword)** 4 Bytes; Integer signed value from -2147483648 to 2147483647<br>
6.) **UINT32(dword)** 4 Bytes; Integer UNsigned value from 0 to 4294967296<br>
7.) **INT64(dword)** 8 Bytes; Integer signed value from -9223372036854775808 to 9223372036854775807<br>
8.) **UINT64(dword)** 8 Bytes; Integer UNsigned value from 0 to some pretty large number, longer than this text..<br>

Unity-driven games stores data using floating point values (FLOAT32 should be tried first for them)<br>
### **BUGS:**
Depending on your linux distribution(Debian/Fedora/Ubuntu/..) and also your desktop environment(KDE/Mate/XFCE/..) it may be possible that switching from your game to GC(also known as "tabbing out" by windows users) makes your game hang(black screen, maybe the game music plays on.. but you cant see anything).

To make one thing clear: There ARE some games which don't like being switched from fullscreen and then "tabbed out".
You can try running problematic games in "windowed" mode to see if switching work.

While testing Linux Mint 19.2 I activated COMPIZ and from that moment on.. playing a game was working but "tabbing out" left me always with a black screen -.- Switching back to Marco/Komposit solved this :)<br>

### Workarounds
Games may crash due to wrong usage of GC. Few games do just because of being scanned.<br>
Adding a second virtual "desk" is very useful as you could switch to the "working desk" without problems.<br>
Depending on configuration CTRL+ALT+ arrow key(left or right, up or down) switches around to other desks.<br>
Then you may kill the hanging process of the game.<br>
<br>
If your mouse has also disappeared and keyboard seems non-working(blind typing), try CTRL+ALT+BACKSPACE.<br>
_WARNING! This will restart the X-Server! You get back to login screen and ALL other programs will have been terminated!_<br>
