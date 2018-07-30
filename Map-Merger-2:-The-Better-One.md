**Map Merger 2** is an improvement over previous map merging scripts, with
better merge-conflict prevention, multi-Z support, and automatic handling of
key overflow. For up-to-date tips and tricks, also visit the [Map Merger] wiki article.

If you have difficulty using these tools, ask for help in `#coderbus`.

## What Map Merging Is

The "map merge" operation describes the process of rewriting a map file written
by the DreamMaker map editor to A) use a format more amenable to Git's conflict
resolution and B) differ in the least amount textually from the previous
version of the map while maintaining all the actual changes. It requires an old
version of the map to use as a reference and a new version of the map which
contains the desired changes.

Implementation information is available alongside [the code].

## Installation

For up-to-date installation and detailed troubleshooting instructions, visit
the [Map Merger] wiki article. A summary follows.

1. Install [Python 3.6](https://www.python.org/downloads/) (not 3.7), choosing the "Add to PATH" option.
2. Run `tools/hooks/install.bat` (details in the [Git hooks] documentation).

Once complete, the map merger will **automatically** run every time you commit with Git, no manual steps needed.

[Map Merger]: https://tgstation13.org/wiki/Map_Merger
[the code]: https://github.com/tgstation/tgstation/blob/master/tools/mapmerge2/
[Git hooks]: https://github.com/tgstation/tgstation/blob/master/tools/hooks/README.md
