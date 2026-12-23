# CLAUDE.md

Este arquivo orienta o Claude Code (claude.ai/code) ao trabalhar com o código deste repositório.

## Visão geral

Site estático de uma única página para um restaurante, a "Cantina da Nona". Tudo fica em `index.html`: o conteúdo e o CSS, em um bloco `<style>` no próprio arquivo. Não há JavaScript, dependências nem ferramentas de build, lint ou testes.

Para ver a página, abra o arquivo no navegador (PowerShell):

```powershell
Start-Process index.html
```

## Briefing do cliente

Antes de mudar o site, siga o briefing: @briefing.md

## Como trabalhar comigo

- Sou iniciante e estou aprendendo: responda sempre em português do Brasil e explique o porquê de cada mudança, de forma simples.
- Antes de qualquer mudança com mais de um passo, apresente um plano curto e espere a minha aprovação.
- Nunca faça commit nem git push sem eu pedir explicitamente.
- Depois de alterar a página, diga como eu posso conferir o resultado no navegador.
- Nomes de arquivos e pastas: minúsculos, sem acento e com hífen no lugar de espaço (ex.: `cardapio-do-dia.html`).
- O público são clientes de restaurante, quase sempre no celular: pense primeiro na versão para celular (mobile-first).
- Nunca coloque senhas, chaves de acesso ou dados sigilosos (CPF, telefone pessoal, endereço residencial) no código. O nome do desenvolvedor nos créditos é permitido.

## Convenções

- O conteúdo da página e as mensagens de commit são em português do Brasil (`lang="pt-BR"`). Até agora, as mensagens de commit são frases curtas no passado, ex.: "Troquei a cor do título para azul".

## Observações

- O número no link do WhatsApp (`https://wa.me/5511999999999`) parece ser fictício; não o trate como o contato confirmado do restaurante.
