For the old guide, see [[Manually resolving icon conflicts]].

## First-time setup

1. Install [Python 3.6](https://www.python.org/downloads/) or newer, choosing the "Add to PATH" option.
2. Run `tools/hooks/install.bat` (details in the [Git hooks] documentation).

Once complete, the icon merger script will **automatically** run every time you `git merge`.

The icon merger script may not be compatible with some Git GUI tools. TortoiseGit and GitHub Desktop are known *compatible*; please report issues encountered while using these.

[Git hooks]: https://github.com/tgstation/tgstation/blob/master/tools/hooks/README.md

## Use

Simply perform a Git merge (`git merge` or compatible GUIs) and the icon merger will run. It will show progress output, which will indicate if it was successful or if further action is needed.

For questions or troubleshooting, visit our coderbus.