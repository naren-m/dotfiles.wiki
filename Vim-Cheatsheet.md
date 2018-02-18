# Vi

leader -> ,

## Tagbar
- ,t - Tagbar toggle
- ,tf - Tagbar open and focus

## panes
- silent leader hs :split
- silent leader vs :vsplit
- silent leader sc :close
- ctrl+h - select left pane
- ctrl+l - select right pane

## Nerd tree
- leader nn :NERDTreeToggle
- \ :NERDTreeToggle
- leader nf :NERDTreeFind

## FZF
- Ctrl+p     :Files
- leader + f :Files
- leader + h :History
- leader + bt :BTags
- leader + tt :Tags
- leader + l :BLines
- leader + b :Buffers
- leader + c :Colors

## Ag
- leader + k search for word under cursor 
- o    to open (same as enter)
- go   to preview file (open but maintain focus on ag.vim results)
- t    to open in new tab
- T    to open in new tab silently
- v    to open in vertical split
- gv   to open in vertical split silently
- q    to close the quickfix window

## Easy align
- gaip 'option' 'delimiter'
  `Left`	stick_to_left	{ 'stick_to_left': 1, 'left_margin': 0 }
  `Right`	stick_to_left	{ 'stick_to_left': 0, 'left_margin': 1 }
  `Down`	*_margin	{ 'left_margin': 0, 'right_margin': 0 }
- [vim easy align reference](https://github.com/junegunn/vim-easy-align)