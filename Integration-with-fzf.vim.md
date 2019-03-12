Here's a quick way to switch between `prosession`s using [fzf.vim](https://github.com/junegunn/fzf.vim). I map `<leader>s`:

```
nnoremap <leader>s :call fzf#run({'source': prosession#ListSessions(), 'sink': 'Prosession', 'down': '30%'})<cr>
```