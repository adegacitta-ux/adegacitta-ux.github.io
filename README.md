# adegacitta-ux.github.io

Página de retorno do login Google (Firebase Authentication) do RH Città.

A pasta `__/auth/` é uma cópia dos arquivos públicos de `https://rh-citta.firebaseapp.com/__/auth/`
(handler, handler.js, experiments.js, iframe, iframe.js; `handler` e `iframe` viram `.html` para o GitHub Pages servir como página em `/__/auth/handler`). Com eles no mesmo domínio do app
(`adegacitta-ux.github.io/rh-citta`), o login funciona no iPhone com o app instalado na tela inicial,
que bloqueia o retorno do login vindo de outro domínio.

`.nojekyll` é obrigatório: sem ele o GitHub Pages ignora pastas que começam com `_`.

Para atualizar os arquivos, baixe-os de novo do endereço acima e substitua.
Referência: https://firebase.google.com/docs/auth/web/redirect-best-practices (opção 2).
