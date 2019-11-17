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
`version` print current version<br>
`lregions` list all known regions<br>
`dregion` delete a known region by region-id<br>
`snapshot` take a snapshot of the current process state<br>
`pid` print current pid, or attach to a new process<br>
`reset` forget all matches, and reinitialise regions<br>
`delete` delete known matches by match-id<br>
`list` list currently known matches<br>
`set` change known matches to specified value<br>

The option commands..<br>
* `option scan_data_type int` data type set to integer of any width **default**
* `option scan_data_type number` data type set to integer or float
* `option scan_data_type float` data type set to float of any width
* `option scan_data_type int8` data type set to int8
* `option scan_data_type int16` data type set to int16
* `option scan_data_type int32` data type set to int32
* `option scan_data_type int64` data type set to int64
* `option scan_data_type float32` data type set to float32
* `option scan_data_type float64` data type set to float64
* `option scan_data_type bytearray` data type set to bytearray
* `option scan_data_type string` data type set to string

MOST OF TIME YOU MUST EXECUTE `reset' IMMEDIATELY AFTER CHANGING scan_data_type

* `option region_scan_level 1` scans heap, stack and executable only
* `option region_scan_level 2` heap, stack executable and bss only **default**
* `option region_scan_level 3` scans everything(e.g. other libs) (increases chances of crashing)

* `option dump_with_ascii 1` whether to print ascii characters with a memory dump (1=y/0=n)

* `option endianness 0` endianness of data(host endian) **default**
* `option endianness 1` endianness of data(little endian)
* `option endianness 2` endianness of data(big endian)


Obviously this was taken from the interactive help command but it is perhaps better to read this way.

