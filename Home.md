Welcome to the p4-search-tool wiki!


I had a meeting with Steve Tinney in November 2016 about building a replacement for p3, part of the search tool in [this site](http://oracc.museum.upenn.edu/rimanum/corpus). Part of the code can be found [here](https://github.com/oracc/oracc/tree/master/misc/p3).


At the moment, the search works only per projects. With time, the projects are now very numerous and searching across projects has become more important. P3 doesn't support this, so we are playing with the idea of developing P4, a new web search tool for the ORACC projects that searches across projects. 

The data right now lives in the ORACC server (oracc.museum.upenn.edu). The folders in `/home/oracc` represent projects. Take `rimanum` as an example in `/home/oracc/rimanum`. It has these different folders:

```
00atf  00cat  00lib  00web  01bld  01tmp  02pub  02www  02xml
```

The ones starting with `00` correspond to the validation of the ATF file, the ones with `01` to the build stage when a XFT file is created from the ATF file, and the `02` folders correspond to the publication of the data, like the static html representation of the file (see [this example](http://oracc.museum.upenn.edu/rimanum/P405396/html) for object P405396 in the rimanum project).



