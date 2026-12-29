# Guia do projeto: opennpsi.com

Site da Openn Psi, assessoria financeira e contábil para psicólogas. HTML estático, sem etapa de build.
A responsável não é da área técnica: explique em português simples e direto.

## Regras de trabalho
- **Push na `main` publica no site na hora** (GitHub Actions faz `git pull` na Hostinger). Só faça push na `main` quando a responsável pedir o deploy.
- Mostre uma prévia antes de publicar mudanças visuais ou de texto.
- Este repositório é a pasta pública do site: não guarde senhas, contratos, dados de clientes ou anotações internas aqui.
- Nunca invente depoimentos, números, registros no CRP ou preços. Na dúvida, pergunte.
- Se o deploy falhar por tempo esgotado no SSH, rode a ação de novo.

## Páginas
| Endereço | Arquivo | Para quem |
|---|---|---|
| / | index.html | Todos. Tem a trilha "Onde você está na jornada?" |
| /clininiciante | clininiciante.html | Está começando a atender |
| /clinestrutura | clinestrutura.html | Já faz o carnê-leão e quer fazer certo |
| /abrircnpj | abrircnpj.html | Quer abrir o CNPJ |
| /tenhocnpj | tenhocnpj.html | Já tem CNPJ |
| /simulacao | simulacao.html | Simulador pessoa física x CNPJ |
| /diagnostico | diagnostico.html | Check-up da clínica |
| /termo-de-servico | termo-de-servico.html | Contrato, em imagens (images/termo) |
| /politica-de-privacidade | politica-de-privacidade.html | |

O `.htaccess` tira o `.html` dos endereços, redireciona variações e define cache.
As páginas da jornada e o termo têm `noindex`: são enviados por link.

## Visual
- Fonte Montserrat, em `fonts/montserrat.woff2` (não usar Google Fonts).
- Dourado `rgb(213,171,57)`, petróleo `rgb(1,91,127)`, escuro `#06151d`.
- Prioridade para o celular. Teste em 390 px e 1280 px, sem rolagem lateral e sem erros de JavaScript.
- Imagens em WebP, no tamanho em que aparecem.

## Vídeo das páginas da jornada
- O código do vídeo fica em `data-youtube-id`, no elemento `#video`; troque também a capa no `background-image`.
- A página tenta abrir com som. Se o navegador bloquear, começa mudo e mostra "Toque para ativar o som".
- Mantenha a regra `[hidden] { display: none }` do botão e a variável `viuMudo`: sem elas o botão não some ou some antes da hora.
- O comportamento é o mesmo nas quatro páginas. Ao corrigir uma, corrija as outras.

## Contatos e medição
- WhatsApp 62 99655-0808. Cada página envia uma mensagem própria, para saber de onde a pessoa veio.
- Pixel da Meta 2222682934934968 na home. Não remova.

## Regras de imposto usadas nos exemplos (2026)
- IRPF mensal com o redutor da Lei 15.270/2025: zero até R$ 5.000, redução até R$ 7.350.
- CNPJ no Simples, Anexo III, a partir de 6%, com pró-labore de 28% do faturamento (Fator R).
- INSS do sócio: 11% sobre o pró-labore, com teto de R$ 8.475,55.
- CBS de 4,2% sobre a receita bruta na pessoa física (LC 214/2025), usada no simulador.
- Confira a legislação antes de atualizar qualquer número.

### Pendência conhecida
O simulador ainda calcula o INSS do sócio pela tabela de empregado e não aplica o pró-labore mínimo de um salário mínimo.
