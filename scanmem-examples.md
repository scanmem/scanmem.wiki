# Description of scanmem
`man scanmem` should be tried first to get a brief overview of what(and how) scanmem works.
## Scanmems interactive mode
**scanmem** was intended to be used interactive therefore it behaves different than other programs.<br>
Which means you normally stay within scanmem to look for values or changing data types until you exit the program.<br>
There is a way to call scanmem using scripting but this will be explained further down.

You have to keep in mind that due to its access to various memory regions it is necessary to run scanmem using root privileges. Without this privileges scanmem can not access the memory.<br>
Usually you would use `sudo scanmem` to run it with root privileges.<br>
But scanmem does not know which process you want to examine at this moment!<br>
Type `pid 1234`(within scanmem) to tell the correct process id(1234 is just an example pid!).<br>

You could also run scanmem right from the start with `sudo scanmem 1234` (1234 is an example pid!).<br>

If you dont know a pid yet you can search using `ps aux` in the console.<br>
There will be plenty pids shown, but you can narrow your search using grep:<br>
`ps aux | grep firefox` would narrow the search down to all firefox processes.<br>
>username      2759  6.1  4.3 9638284 715996 ?      Sl   13:45  12:51 /usr/lib/firefox-esr/firefox-esr

In this case the process id would be 2759 for firefox.<br>
`sudo scanmem 2759` would now run scanmem attached to process id 2759(firefox).

## Commands in interactive mode of scanmem
`option` set runtime options of scanmem, see `help option`<br>
`write` change the value of a specific memory location<br>
`dump` dump a memory region to screen or a file<br>
`show` display information about scanmem.<br>
`watch` monitor the value of a memory location as it changes<br>
`shell` execute a shell command without leaving scanmem<br>
`help` access online documentation, use `help command` for specific help<br>
`exit` exit the program immediately<br>
`update` update match values without culling list<br>
`" ` match a given string(watch the space after the quotation mark!!)<br>
`-` match values that have decreased at all or by some number<br>
`+` match values that have increased at all or by some number<br>
`>` match values that have increased or greater than some number<br>
`<` match values that have decreased or less than some number<br>
`!=` match values that have changed or different from some number<br>
`=` match values that have not changed or equal to some number<br>
`version`    print current version<br>
`lregions`   list all known regions<br>
