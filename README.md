MBTableGrid
===========

An NSControl subclass which provides a spreadsheet-style table grid, forked from mattball/mbtablegrid.

##Provenance:
This repository is the canonical line of a view-based descendant of [pixelspark/mbtablegrid](https://github.com/pixelspark/mbtablegrid), itself descended from Matt Ball's original [mattball/mbtablegrid](https://github.com/mattball/mbtablegrid). It diverged from pixelspark in 2016 (merge-base `65d8ea1`): cells here became views, while upstream stayed with NSCell drawing. Upstream fixes are ported by hand, and each such commit cites the upstream commit it ports.

##License:
MIT. Copyright (c) 2008 Matthew Ball; portions copyright the contributors. The full notice is at the top of each source file.

##Current abilities:
* Display very large numbers of rows/columns with good performance
* Custom background colour per cell
* Display grab handle in corner of selection
* Extend selection with shift key
* Autoscroll
* Drag to re-arrange rows or columns

##Working on:
* Resizable columns and rows
* Delegate events when drag handle is used
* Locking columns/rows/cells
* and more...

##Screenshots:
![alt tag](https://raw.github.com/mikecsh/mbtablegrid/master/MBTableGrid%20Screenshot.png)


Contributions very welcome.

