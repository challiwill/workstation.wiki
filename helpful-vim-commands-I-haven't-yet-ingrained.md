``` sh
[LINE NUMBER] G // go to line number
Ctrl-G // display position in file

d e // delete to end of word
d w // versus delete to beginning of next word

U // undo all changes on a line

Ctrl-O // go back
Ctrl-I // go forward

% // find matcing (), [], {}

:! // execute cmd line command
:w NAME // save current file as NAME
:r NAME // read in file
:r !cmd // read in stdout from command line

0 // jump to beginning of line
$ // jump to end of line

:set hls/nohls // highlight search
:set ic/noic // ignore case
:set is/nois // partial match
/query\c // ignore case in only one search
```