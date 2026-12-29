# Guia do projeto: opennpsi.com

Site da Openn Psi, assessoria financeira e contábil para psicólogas. HTML estático, sem etapa de build.
A responsável não é da área técnica: explique em português simples e direto.

## Regras de trabalho
- **Push na `main` publica no site na hora** (GitHub Actions faz `git pull` na Hostinger). Só faça push na `main` quando a responsável pedir o deploy.
- Mostre uma prévia antes de publicar mudanças visuais ou de texto.
- Este repositório é a pasta pública do site: não guarde senhas, contratos, dados de clientes ou anotações internas aqui.
- Nunca invente depoimentos, números, registros no CRP ou preços. Na dúvida, pergunte.
- Se o deploy falhar por tempo esgotado no SSH, rode a ação de novo.

## Organização
```
index.html                      Home, com a trilha "Onde você está na jornada?"
jornada/
  1-clininiciante/              Está começando a atender
  2-clinestrutura/              Já faz o carnê-leão e quer fazer certo
  3-abrircnpj/                  Quer abrir o CNPJ
  4-tenhocnpj/                  Já tem CNPJ
ferramentas/
  simulacao/                    Simulador pessoa física x CNPJ
  diagnostico/                  Check-up da clínica
institucional/
  termo-de-servico/             Contrato, em imagens
  politica-de-privacidade/
images/                         Logo (usado por todos)
  home/                         Fotos do topo da home (originais/ guarda os PNG grandes)
  termo/                        Páginas do contrato
  arquivo/                      Fotos que não estão em uso
fonts/                          Montserrat (usada por todos)
.htaccess                       Liga cada endereço à sua pasta
```
Cada subsite é um único `index.html`, com estilo e código dentro dele.

**Os endereços não mostram as pastas.** `/clininiciante` abre `jornada/1-clininiciante/index.html`, e a versão com `.html` também funciona, porque é usada em anúncios e mensagens já enviadas. Não quebre esses endereços.

- Imagens, fontes e links internos começam com `/` (ex.: `/images/openn-logo.webp`, `/simulacao`).
- Para criar um subsite: crie a pasta, coloque o `index.html` e acrescente uma linha em "Endereço oficial" no `.htaccess`.
- Para testar, use um servidor local que leia `.htaccess` (Apache). Abrir o arquivo direto não carrega imagens nem fonte.
- As páginas da jornada e o termo têm `noindex`: são enviados por link.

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
- Pixel da Meta 2222682934934968 na home, no simulador e no check-up. Não remova. As páginas da jornada ainda não têm.

## Regras de imposto usadas nos exemplos (2026)
- IRPF mensal com o redutor da Lei 15.270/2025: zero até R$ 5.000, redução até R$ 7.350.
- CNPJ no Simples, Anexo III, a partir de 6%, com pró-labore de 28% do faturamento (Fator R).
- INSS do sócio: 11% sobre o pró-labore, com teto de R$ 8.475,55.
- CBS de 4,2% sobre a receita bruta na pessoa física (LC 214/2025), usada no simulador.
- Confira a legislação antes de atualizar qualquer número.

### Pendência conhecida
O simulador ainda calcula o INSS do sócio pela tabela de empregado e não aplica o pró-labore mínimo de um salário mínimo.
