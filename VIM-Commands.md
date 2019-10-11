
# Visual Mode

Save view settings
```sh
# ~/.vimrc
autocmd BufWinLeave *.* mkview
autocmd BufWinEnter *.* silent loadview
```

## Fold Methods
Collapse `:{range}fo`
Expand   `