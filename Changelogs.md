You can add changelog entries by using the following template in the body of your pull request:

```
:cl: name
prefix: text
prefix: text
prefix: text
/:cl:
```

If you omit `name`, your Github username will be used instead.

Multiple blocks can be entered, to logically split changes up or to credit multiple authors.
Once your PR is merged, a bot will automatically generate the changelog for you.

Valid prefixes are:
- ![add](https://github.com/tgstation/-tg-station/blob/master/html/tick-circle.png) `add` (or `adds` or `rscadd`)
- ![del](https://github.com/tgstation/-tg-station/blob/master/html/cross-circle.png) `del` (or `dels` or `rscdel`)
- ![fix](https://github.com/tgstation/-tg-station/blob/master/html/bug-minus.png) `fix` (or `fixes` or `bugfix`)
- ![wip](https://github.com/tgstation/-tg-station/blob/master/html/hard-hat-exclamation.png) `wip`
- ![tweak](https://github.com/tgstation/-tg-station/blob/master/html/wrench-screwdriver.png) `tweak` (or `tweaks` or `rsctweak`)
- ![experiment](https://github.com/tgstation/-tg-station/blob/master/html/burn-exclamation.png) `experiment`
- ![spellcheck](https://github.com/tgstation/-tg-station/blob/master/html/spell-check.png) `spellcheck` (or `typo`)
- ![soundadd](https://github.com/tgstation/-tg-station/blob/master/html/music-plus.png) `soundadd`
- ![sounddel](https://github.com/tgstation/-tg-station/blob/master/html/music-minus.png) `sounddel`
- ![imageadd](https://github.com/tgstation/-tg-station/blob/master/html/image-plus.png) `imageadd`
- ![imagedel](https://github.com/tgstation/-tg-station/blob/master/html/image-minus.png) `imagedel`
- ![balance](https://github.com/tgstation/tgstation/blob/master/html/scales.png) `balance` (or `rebalance`)
- ![code](https://github.com/tgstation/tgstation/blob/master/html/coding.png) `code` (or `code_imp`)
- ![refactor](https://github.com/tgstation/tgstation/blob/master/html/burn-exclamation.png) `refactor`
- ![config](https://github.com/tgstation/tgstation/blob/master/html/chrome-wrench.png) `config`
- ![admin](https://github.com/tgstation/tgstation/blob/master/html/ban.png) `admin`
- ![server](https://github.com/tgstation/tgstation/blob/master/html/hard-hat-exclamation.png) `server`
