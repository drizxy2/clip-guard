# Status — Clip Guard

## Milestone 1: Correção de bugs atuais
- [x] Corrigir `postMessage` em frames de origem opaca e páginas `about:blank`
- [x] Restaurar o foco do editor antes de "Colar mesmo assim" em destinos sem `contenteditable`
- [x] Cobrir Ctrl+C/Ctrl+V e reinserção após bloqueio nos testes E2E
- [ ] Google Docs: aviso mostra "{0}" no lugar dos valores
- [ ] Google Docs: erro de TrustedHTML em hook-main.js (DOMParser)

## Milestone 2: Validação
- [ ] Retestar com o comando real de ClickFix no Google Docs
- [ ] Retestar manualmente em sessão autenticada no Notion e Google Docs
- [ ] Testar em outros sites (páginas comuns, outros editores)

## Milestone 3: Qualidade
- [x] Revisar falsos positivos (comandos legítimos sendo bloqueados)
- [ ] Revisar mensagens do aviso ao usuário

## Milestone 4: Publicação
- [x] README e instruções de instalação
- [x] Decidir onde distribuir (uso pessoal, GitHub ou loja do navegador)

## Não verificado
- Os testes E2E locais cobrem atalhos Ctrl+C/Ctrl+V, frames opacos e restauração de foco, mas ainda não substituem testes autenticados no Google Docs ou Notion nem o reteste manual do comando real de ClickFix.
- `npm test`: 42/42; E2E Chromium: 62/62; Firefox: 18 passaram e 6 cenários espanhóis não rodaram porque `FIREFOX_ES_LANGPACK` não está configurado.
- A avaliação registrada encontrou 0 falsos positivos em 175 amostras benignas; esse corpus não substitui validação em sites reais.
- O build Chromium/Firefox passou. Testes E2E em sites externos, revisão humana das mensagens e publicação em lojas não foram executados.
