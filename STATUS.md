# Status — Clip Guard

## Milestone 1: Correção de bugs atuais
- [ ] Notion: Ctrl+C não é detectado
- [ ] Google Docs: aviso mostra "{0}" no lugar dos valores
- [ ] Google Docs: erro de TrustedHTML em hook-main.js (DOMParser)

## Milestone 2: Validação
- [ ] Retestar com o comando real de ClickFix no Google Docs
- [ ] Retestar no Notion
- [ ] Testar em outros sites (páginas comuns, outros editores)

## Milestone 3: Qualidade
- [x] Revisar falsos positivos (comandos legítimos sendo bloqueados)
- [ ] Revisar mensagens do aviso ao usuário

## Milestone 4: Publicação
- [x] README e instruções de instalação
- [x] Decidir onde distribuir (uso pessoal, GitHub ou loja do navegador)

## Não verificado
- Não foram feitos testes autenticados no Google Docs ou Notion, nem reteste manual do comando real de ClickFix.
- A suíte automatizada aprovou 40 testes e encontrou 0 falsos positivos em 175 amostras benignas; esse corpus não substitui validação em sites reais.
- O build Chromium/Firefox passou. Testes E2E em sites externos, revisão humana das mensagens e publicação em lojas não foram executados.
