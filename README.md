# GlowStudy · ciências no navegador

Protótipo educacional em um arquivo HTML. A navegação entre telas e a janela de login usam JavaScript no próprio navegador.

## No terminal

Na raiz do repositório, execute os comandos abaixo.

```sh
# Python 3 · Ctrl+C encerra o servidor
python -m http.server 8000 --bind 127.0.0.1 --directory "."
```

## Notas de desenvolvimento

Abra [a página local](http://127.0.0.1:8000/index.html). Abra a janela de login e conclua o fluxo com dados fictícios. Recarregue a aba e observe o estado inicial. `performLogin()` altera `userLoggedIn` em memória. O exercício simula a interface de uma sessão e não valida credenciais.

Para investigar uma tela que desapareceu, coloque um ponto de parada em `showPage(pageId)` e compare o argumento com o ID do elemento esperado.
