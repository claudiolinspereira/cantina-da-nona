# Plano de redesenho — Cantina da Nona

Plano aprovado em 22/12/2026. Segue o [briefing](briefing.md) e as regras do [CLAUDE.md](CLAUDE.md).

## Por que mudar

Antes do redesenho, a página tinha só título, frase, horário e botão. Faltavam seis das sete partes do briefing e a foto do topo. Havia também dois problemas visuais, já corrigidos na etapa 1:

- O título era azul, fora das cores de cantina.
- O botão tinha texto branco sobre verde, com contraste de 1,98:1 (o mínimo é 4,5:1).

**Resultado esperado:** uma página completa, rápida no celular, que leve o cliente a pedir pelo WhatsApp.

**Arquivos alterados:** `index.html` e, na última etapa, `README.md`. Só HTML e CSS, sem JavaScript.

## 1. Estrutura, na ordem do briefing

| # | Seção | Conteúdo |
|---|---|---|
| 1 | Topo | Espaço da foto, nome (único `h1`), frase "Massas artesanais feitas todos os dias." e botão "Peça pelo WhatsApp" |
| 2 | Sobre | A história da Nona em 2 ou 3 linhas |
| 3 | Destaques do cardápio | 6 pratos com foto reservada, nome e preço |
| 4 | O que dizem os nossos clientes | Nota 4,8, três depoimentos e "Mais de 1.000 pedidos entregues", com etiqueta **"Exemplo"** em cada item |
| 5 | Entrega | Bairros, taxa de R$ 5,00, 40 a 60 minutos, formas de pagamento |
| 6 | Horário e endereço | Terça a domingo, 11h às 23h; Rua das Oliveiras, 123 – Centro; botão "Como chegar" |
| 7 | Rodapé | Redes sociais, crédito a Cláudio Lins Pereira e aviso de que o site é uma demonstração com dados fictícios |

Cuidados com os dados fictícios:

- **WhatsApp:** o link atual fica, mas o número é fictício e precisa ser trocado antes de uso real.
- **Redes sociais:** só texto com "(exemplo)", sem link, para não levar ao perfil de outra pessoa.
- **Como chegar:** abre uma busca do endereço no Google Maps. Como o endereço é fictício, o mapa pode mostrar outro lugar.

## 2. Cores e contraste

| Cor | Código | Uso |
|---|---|---|
| Creme | `#FFF8EC` | Fundo da página |
| Creme escuro | `#F6E7CC` | Seções alternadas e espaços de foto |
| Branco | `#FFFFFF` | Cartões |
| Marrom escuro | `#3B2A20` | Textos, rodapé e barra do botão |
| Marrom médio | `#6B5344` | Textos secundários |
| Vermelho-tomate | `#B3261E` | Títulos, preços e botão "Como chegar" |
| Verde WhatsApp | `#25D366` | **Somente** o botão de pedido |
| Verde bem escuro | `#0B2E1A` | Texto do botão de pedido |

Contraste calculado pela fórmula da WCAG (mínimo 4,5:1):

| Texto | Fundo | Contraste |
|---|---|---|
| Marrom escuro | Creme / creme escuro / branco | 12,93 / 11,20 / 13,65 |
| Marrom médio | Creme / creme escuro / branco | 6,75 / 5,85 / 7,13 |
| Vermelho | Creme / creme escuro / branco | 6,19 / 5,36 / 6,54 |
| Branco | Vermelho | 6,54 |
| Creme | Marrom escuro | 12,93 |
| Verde bem escuro | Verde WhatsApp | 7,46 |

Todas passam.

## 3. Fontes

| Opção | Prós | Contras |
|---|---|---|
| **Fontes do sistema (escolhida)** | Nada para baixar; o texto aparece na hora | O visual varia um pouco entre aparelhos |
| Google Fonts | Mais personalidade; igual em todos os aparelhos | Baixa arquivos de outro servidor; com internet fraca, o texto pode demorar ou trocar de fonte na tela |
| Fonte guardada no projeto | Visual próprio sem depender de outro servidor | Ainda é um download; exige conferir a licença |

**Escolha:** Georgia nos títulos (`Georgia, serif`) e a fonte padrão do aparelho nos textos (`system-ui, sans-serif`). Muitos Android não têm Georgia e usarão outra fonte com serifa. Texto comum com 18px; nenhum texto abaixo de 16px.

## 4. Celular e computador

Primeiro o CSS do celular; depois, uma regra `@media` adapta para telas maiores.

| Parte | Celular | Computador (a partir de 768px) |
|---|---|---|
| Topo | Foto em cima, texto embaixo | Texto à esquerda, foto à direita |
| Cardápio | 1 prato por linha: foto pequena à esquerda, nome e preço à direita | Cartões em 3 colunas |
| Depoimentos | Um embaixo do outro | 3 colunas |
| Entrega, horário e endereço | Uma coluna | Uma coluna centralizada |
| Largura | Tela toda, com margem de 16px | Conteúdo com até 1100px |

## 5. Botão do WhatsApp sempre à vista

- **No topo:** botão grande, visível sem rolar a página.
- **Depois do topo:** uma barra marrom com o botão verde fica presa na parte de baixo da tela, perto do polegar.
- **Como, sem JavaScript:** `position: sticky; bottom: 0`, com a barra no fim do bloco das seções 2 a 6. Ela gruda enquanto esse bloco está na tela e para acima do rodapé, sem cobrir texto.
- **Tamanho:** pelo menos 48px de altura e largura quase total no celular. No computador, a barra continua, com botão de largura normal.

## 6. Espaços reservados para fotos

- Caixas em creme escuro, borda tracejada e texto como "foto da lasanha". São feitas só com CSS: nenhuma imagem para baixar e nenhum risco de licença.
- Proporção fixa com `aspect-ratio`: 4:3 no topo e quadrada nos pratos. Assim, a página não "pula" quando as fotos reais entrarem.
- No futuro, cada caixa vira um `<img>` com licença, texto alternativo (`alt`) e arquivo leve.

## 7. CSS: manter no `index.html`

É uma página só, com pouco CSS, e o navegador recebe tudo em um único pedido, o que ajuda na internet fraca. O lado ruim é o arquivo ficar mais comprido; comentários por seção resolvem. Vale separar em `estilo.css` quando existir uma segunda página, para não repetir o CSS.

## Etapas de construção

Cada etapa é conferida no navegador antes do commit, que só é feito a pedido.

| Etapa | O que fazer | O que conferir | Mensagem de commit | Situação |
|---|---|---|---|---|
| 1 | Cores, fontes e botão legível | Título vermelho; texto escuro no botão | "Troquei as cores e as fontes da página" | ✅ Concluída |
| 2 | Topo com espaço da foto | Botão visível sem rolar no celular | "Montei o topo com o espaço da foto" | ✅ Concluída |
| 3 | Seção Sobre | História em 2 ou 3 linhas | "Adicionei a história da Nona" | Pendente |
| 4 | Cardápio | 6 pratos e preços iguais aos do briefing | "Adicionei os destaques do cardápio" | Pendente |
| 5 | Depoimentos | Etiqueta "Exemplo" em todos os itens | "Adicionei os depoimentos de exemplo" | Pendente |
| 6 | Entrega | Bairros, taxa, tempo e pagamento | "Adicionei as informações de entrega" | Pendente |
| 7 | Horário e endereço | "Como chegar" abre o mapa | "Adicionei o horário e o endereço" | Pendente |
| 8 | Rodapé | Crédito e aviso de demonstração | "Adicionei o rodapé" | Pendente |
| 9 | Barra fixa do WhatsApp | Aparece ao rolar; não cobre o rodapé | "Deixei o botão do WhatsApp sempre visível" | Pendente |
| 10 | Versão para computador | Colunas a partir de 768px | "Adaptei a página para o computador" | Pendente |
| 11 | Revisão final e README atualizado | Lista de verificação completa | "Revisei a página e atualizei o README" | Pendente |

## Como testar

1. Abra a página com `Start-Process index.html` (ou aperte F5, se já estiver aberta).
2. Aperte F12 e depois Ctrl+Shift+M para simular um celular. Teste as larguras de 360px, 768px e 1280px.
3. Na etapa 11, na aba Rede (Network) do F12, escolha a simulação de 3G e recarregue.

## Lista de verificação final

Para marcar na etapa 11, com a página completa.

**Conteúdo**

- [ ] As 7 seções estão na ordem do briefing
- [ ] Topo com foto reservada, nome, frase curta e botão
- [ ] História da Nona em 2 ou 3 linhas
- [ ] Lasanha 38, Nhoque 34, Espaguete 29, Parmegiana 39, Fettuccine 36, Tiramisù 16
- [ ] Nota 4,8, três depoimentos e contador, todos marcados como exemplo
- [ ] Entrega: 3 bairros, R$ 5,00, 40 a 60 minutos, Pix, cartão na entrega ou dinheiro
- [ ] Terça a domingo, 11h às 23h, endereço e "Como chegar" funcionando
- [ ] Redes sociais e crédito a Cláudio Lins Pereira no rodapé

**Visual e tom**

- [ ] Vermelho-tomate e creme predominam
- [ ] Verde do WhatsApp só no botão de pedido
- [ ] Todos os textos com contraste de 4,5:1 ou mais
- [ ] No máximo duas fontes
- [ ] Textos simples e acolhedores
- [ ] Fotos reservadas com o nome do que vai ali; nenhuma imagem sem licença

**Celular e segurança**

- [ ] Letras legíveis sem zoom e nenhuma rolagem para os lados em 360px
- [ ] Botão de pedido à vista do topo até o fim da seção 6
- [ ] Página abre rápido na simulação de 3G
- [ ] Nenhum JavaScript, senha ou dado sigiloso no código
