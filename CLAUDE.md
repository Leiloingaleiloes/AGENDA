# Sistema Leiloingá — instruções para o Claude Code

Sistema web da **Leiloingá Leilões** (leiloeira de gado em Laranjeiras do Sul-PR). Quem usa e pede as mudanças é o Rafael, que não programa. Fale sempre em **português do Brasil**, de forma direta e honesta, sem jargão técnico.

## Como trabalhar com o Rafael
- Ele pede mudanças em linguagem do dia a dia, muitas vezes várias numa mensagem só. Faça todas, teste e responda curto: o que mudou, como usar e o link para publicar.
- **Publicação:** nunca dê push direto na `main`. Crie uma branch, faça commit, dê push e abra um PR (`gh api repos/Leiloingaleiloes/<repo>/pulls ...`). Mande o link do PR e diga: "abra, clique em Merge pull request e depois em Confirm merge". Se houver mais de um PR pendente que mexe no mesmo arquivo, junte tudo num PR só, para não dar conflito.
- Quando ele perguntar onde fica algo, mande o link direto (painel: https://leiloingaleiloes.github.io/AGENDA/sistema-novo.html).
- Se não tiver certeza do que ele viu ou fez na tela, pergunte de novo. Peça print ou gravação quando algo der errado.
- Ele usa muito o **celular** e o **tablet** (deitado e em pé). Tudo precisa caber na tela, sem rolar para os lados, sem zoom e sem "efeito mola".
- Teste antes de entregar. Use um servidor local mais Playwright/Chrome e tire prints em celular (390x844), tablet (1180x820 e 820x1180) e notebook. Para mudanças grandes, peça uma revisão independente: um agente que não viu o trabalho segue um roteiro de ponta a ponta.

## Repositórios (GitHub, dono `Leiloingaleiloes`)
| Repo | O que é | Visibilidade |
|---|---|---|
| **AGENDA** | O sistema interno (painel com menu lateral). GitHub Pages: `leiloingaleiloes.github.io/AGENDA/` | público (o código é público; os dados de leilão não ficam aqui) |
| **LOTES** | Catálogo público dos produtores (lotes, fotos, vídeos, ordem de entrada). Pages: `leiloingaleiloes.github.io/LOTES/` | público |
| **ADM** | Dados privados: `boletas/`, `pos/`, `fichas.json`, `fichas-leiloes/`, `comissoes.json`, `boletas-pdf/` | privado |

Os aparelhos falam com o GitHub por uma chave guardada no navegador (localStorage `leiloinga-adm-gh`). Sem essa chave, tudo fica "só neste aparelho".

## Páginas do AGENDA (todas em HTML, CSS e JS puro, sem build)
- `sistema-novo.html` — **painel principal**. Tem menu lateral e cada área abre num iframe (`AREAS`). Grupos do menu:
  - **Geral:** **Hoje** (tela inicial: o roteiro do leilão em ordem, com o próximo passo em destaque. Passos automáticos vêm dos dados; os manuais — só conferências do pós, inclusive a comissão, que só abre depois do leilão — têm "Já fiz", guardado em `hoje-roteiro-v1` por leilão. **Leiloeiro e pisteiros** são escolhidos ali mesmo, com botões, e ficam em `leiloinga-escolhas-v1` por data do leilão (ou `teste`); a Boleta e a Comissão leem e gravam essa mesma chave, então mudar em qualquer lugar vale em todos) e **Documentos** (cada PDF tem um caminho só: PDF do sistema → Lotes/Fichas; ordem oficial → Lotes/Ordem de entrada; boleta em PDF → Boleta/Início). Os banners animados dos próximos leilões (área `inicio`) ficam só no modo público, fora do menu.
  - **Leilão atual:** **Lotes** (`fichas.html`), **Boleta** (Início do leilão, Pista, Vendidos, Retorno) e **Site dos produtores** (o catálogo do LOTES com uma faixa de controle em cima: leilão no ar, ordem oficial, aviso se o site está com outro leilão).
  - **Depois e mais:** **Depois do leilão** (Pós-leilão, Relatório por categoria, Relatório por peso e idade, Comissão, Comparar leilões, Arquivo de leilões) e **Mais** (Agenda, Previsão do tempo, Propagandas). São itens-grupo no menu (`filhos` em `AREAS`); as telas continuam com os mesmos endereços (`#pos`, `#comissao`...).
  - **Um caminho só por tarefa** (regra do Rafael): dentro do painel (`html.emb` no `fichas.html`) ficam escondidos, e não apagados, os botões repetidos: "Enviar lotes" da barra de baixo, "Atualizar dados no site", "+ Novo lote" e "Anexar PDF" da aba Vendedores e a aba Relatório (que passa a abrir por Depois do leilão). Mandar lotes pro site = botão do topo do Lotes. Lançar lote à mão = quadro "Ou digite o lote" da aba Fichas.
  - **Leilão do dia × arquivo:** dentro do painel a Boleta (Início, Pista, Vendidos, Retorno) só enxerga o leilão escolhido no Lotes ADM (`sessDoDia`); leilões antigos só aparecem em Depois do leilão. A escolha do leilão no pós-leilão vale também no Relatório por categoria (`leiloinga-pos-escolhido`, apagada quando o painel abre). Dentro do painel o Relatório por categoria não tem mais o quadro de PDF nem o aviso de nuvem, e o Relatório por peso e idade não mostra a barra do Lotes.
  - **Editar leilão encerrado:** no Pós-leilão de um leilão encerrado (`S.encerrado`) a tabela vira editável: quantidade, sexo, raça, idade, peso e vendedor de cada lote, botão "+ Incluir lote" e 🗑 por lote (toque duas vezes). Leilão ao vivo não é editável aqui, porque a atualização automática reescreve os lotes.
  - **Categoria do gado** (dimensão "Categoria" nos gráficos, `categoria()` em `graficos-dados.js`): pela maior idade do lote, até 12 meses = bezerro(a); de 12 a 24 = garrote (macho) ou novilha (fêmea); acima de 24 = boi/touro ou vaca. Regra do Rafael (confirmada em 03/12/2026); o que vale de verdade para preço continua sendo a faixa de peso.
  - Em `?publico=1` mostra só os banners (área `inicio`), sem senha e sem menu. É o botão "Agenda" do catálogo.
- `fichas.html` — **Lotes ADM**. Barra "Leilão" no topo, com os leilões de hoje em diante mais o "🧪 Leilão de teste". Abas: Fichas (PDF da ordem de entrada → Word), Vendedores (cartões; dois cliques para editar; adicionar e excluir; anexar PDF; botão 📷), Câmera (fotos e vídeos para o site, ocultar foto, "Vídeos juntos"; no gravador próprio do iPhone/iPad os dados do lote — quantidade, sexo, peso médio, raça, idade e vendedor — aparecem por cima da imagem só na tela, sem entrar no vídeo, para o Rafael ler enquanto filma; tocar neles recolhe; a imagem ocupa a tela toda, com botões por cima, e há zoom − / 1× / + e pinça quando o aparelho oferece zoom da câmera — se não oferecer, os botões de zoom não aparecem), Relatório, Ordem de entrada, Pedidos. Botões "Mandar lotes pro site" e "Encerrar no site".
- `boleta-nova.html` — **Boleta e Pós-leilão** (o mesmo arquivo; abas `ini, pista, V, R` = leilão atual; `rel, com, cmp` = pós-leilão).
- `relatorio-novo.html` — Relatório por categoria (faixas de peso, raça, sexo, fotos, PDF compilado).
- `arquivo-leiloes.html` — Arquivo de leilões. Só consulta: leilões antigos, vendedores, fotos e resultados.
- `tempo-novo.html`, `agenda.html`, `propagandas.html`.
- `trava.js` — senha geral do sistema e senha da Comissão (hash SHA-256; nunca escreva as senhas em arquivos).
- As páginas antigas (`index.html`, `sistema.html`, `boleta.html`, `relatorio.html`, `tempo.html`) só redirecionam para as novas.

## Regras de negócio (combinadas com o Rafael)
### Leilão atual × Pós-leilão × Teste
- **Lotes ADM manda.** O leilão é escolhido uma vez na barra "Leilão" e cada leilão tem os seus próprios lotes. Ao trocar de leilão, os lotes do anterior ficam guardados (`fichas-arquivo-v1` e `fichas-leiloes/AAAA-MM-DD.json` no ADM) e abrem os do escolhido. Lote lançado, corrigido ou excluído no Lotes ADM vai sozinho para a Boleta daquele dia.
- **Boleta:** o botão "▶ Iniciar leilão" abre o leilão escolhido no Lotes ADM. **A cada 5 lotes marcados na pista, o Pós-leilão é atualizado sozinho** ("ao vivo"). Comprador, doação, comissão e correções feitas no pós-leilão nunca são apagados por essa atualização (`paraPos` mantém o que foi editado, comparando com `P.snap`).
- **Pós-leilão:** dentro do painel abre direto no leilão mais recente (encerrado, ou o de hoje ao vivo com 5 lotes ou mais); a troca é pelo seletor do topo. O Relatório por categoria e a Comissão usam o pós-leilão e o mesmo leilão escolhido (`leiloinga-pos-escolhido`).
- **"⏹ Encerrar leilão"** (Boleta → Início do leilão) é um botão só. Ele passa o leilão para o pós-leilão como encerrado, encerra o site dos produtores (`estado.json` no LOTES, com o banner do próximo leilão) e o Lotes ADM guarda os lotes e passa para o próximo leilão. Leilão encerrado nunca pode voltar como boleta do leilão atual.
- **Teste:** fica separado (`fichas-teste-v1`, sessão `teste`). Mostra uma faixa laranja e não manda nada para a nuvem, o site nem o pós-leilão.
- **Relatório de vendas (PDF "RELATÓRIO DE LOTES VENDIDOS" do sistema da leiloeira):** no Pós-leilão, Ações → "Anexar PDF" (`vendasNoPos` e `LEPDF.lerVendas` no `boleta-nova.html`). Lê pela posição das colunas e preenche o **comprador** de cada lote, marca a **doação** (vendedor "DOACAO") e preenche o **lance que estiver faltando**; lance que já existe e é diferente não é trocado, só avisado. Confere o total com o do PDF. Vale para o leilão da mesma data do PDF. (Primeiro PDF real: Cantagalo 29/11/2026, 64 lotes, R$ 1.609.380; o lote 18 estava sem lance e veio do PDF.)
- **PDF da boleta** feita por outra pessoa: entra em Boleta → Início ("Boleta em PDF"). O sistema lê o PDF gerado pela própria Boleta. Se o modelo for desconhecido, guarda o PDF em `boletas-pdf/` no ADM para ensinar o sistema a ler. O Rafael vai mandar o primeiro PDF real para definir como ler vendidos e retornos.

### Valores
- Lance em R$/kg vezes 3: valor por cabeça = `lance × 3`; valor do lote = `lance × 3 × qtde`.
- **Média R$/kg = média dos lotes** (soma o R$/kg de cada lote vendido e divide pelo número de lotes). Existe a opção "por kg vendido", mas o padrão é a média dos lotes.
- **Doação:** entra no faturamento e nas médias, mas não gera comissão.
- **Comissão:** cada cidade tem o seu % do comprador e o seu % do vendedor, salvos para o próximo leilão na mesma cidade. A divisão com a Rural, a parte do leiloeiro e as demais partes estão em `calc()`, no `boleta-nova.html`. Este repositório é público: não escreva aqui valores nem percentuais pessoais. A comissão do Rafael aparece só na aba Comissão, protegida por senha (nunca na Boleta nem no PDF).

### Ordem de entrada no site dos produtores
- A **sugestão** de ordem (aba "Ordem de entrada" do Lotes ADM) é só do Rafael: nunca vai para o site.
- O site só mostra o **PDF oficial** que ele envia no quadro "Ordem oficial no site dos produtores" (grava `ordem/*.pdf` e `ordem-oficial.json` no LOTES; aparece só se a data for a do leilão em `leilao.json`).
- No mesmo quadro ele escolhe "Sem nome do vendedor" (padrão; se o PDF tiver nomes, o ADM monta um PDF novo sem eles) ou "Com nome do vendedor".
- `ordem.txt` não aparece mais no site; a Boleta ainda usa esse arquivo para a ordem de pista.

### Relatórios
- Faixas de peso: até 200, 200/250, 250/300 e +300 kg. No PDF compilado vêm primeiro os MACHOS (do mais leve ao mais pesado), depois uma linha fina e as FÊMEAS. O PDF é sucinto e não informa quantos lotes ficaram de fora.

### Fotos e site dos produtores (LOTES)
- `midia.json` guarda as fotos e vídeos; `oculta:true` esconde do site. O catálogo mostra só os lotes que têm mídia.
- As fotos ficam 30 dias em `LOTES/arquivo/AAAA-MM-DD/` (Action `arquivo-fotos.yml`). O Pós-leilão e o Arquivo mostram o botão 📷 de cada lote a partir dessa pasta.
- O banner usa a capa do YouTube (16:9) quando a transmissão está na agenda: `sddefault` primeiro, e troca para `maxresdefault` só se `naturalWidth > 200` (quando não existe, o YouTube devolve uma imagem cinza).
- Com o leilão encerrado, o catálogo mostra só o próximo leilão, sem a frase "leilão encerrado".

## Dados no navegador (localStorage)
`leiloinga-boleta-v1` (`{atual, sess, pos, posAtual, v}`), `fichas-lotes-v1` (Lotes ADM atual), `fichas-arquivo-v1`, `fichas-teste-v1`, `fichas-modo`, `leiloinga-relatorio-v1`, `relatorio-media`, `leiloinga-comissoes-v1`, `leiloinga-pisteiros`, `leiloinga-compradores`, `leiloinga-trava-*`. As páginas do painel conversam por eventos `storage` e `postMessage`.

## Automação (GitHub Actions)
- AGENDA: `banners.yml` (8h17/14h17) baixa os banners dos leilões da Leiloingá para `banners/` e atualiza `agenda.json`.
- LOTES: `arquivo-fotos.yml` (guarda as fotos por 30 dias) e `juntar-videos.yml` (botão "Juntar vídeos": `juntos/machos.mp4` e `juntos/femeas.mp4`).
- Uma tarefa agendada diária do Claude atualiza `agenda.json` (leilões da Leiloingá e de outras leiloeiras, mais o tempo).

## Testar localmente
```bash
mkdir -p /tmp/www && ln -sfn "$PWD" /tmp/www/AGENDA && ln -sfn ../LOTES /tmp/www/LOTES
cd /tmp/www && python3 -m http.server 8767
# abra http://localhost:8767/AGENDA/sistema-novo.html
# para pular a senha nos testes: localStorage 'leiloinga-trava-geral' = String(Date.now()+1e9)
```
Confira sempre:
- erros de JS (`node --check` nos `<script>` e `pageerror` no navegador);
- se a página não passa da largura da tela no celular;
- se os dados de um leilão não aparecem em outro.

## Layouts escolhidos pelo Rafael (planilha de 02/12/2026)
- **Navegação (B):** até 860 px de largura (celular e tablet em pé) o menu lateral some e entra a **barra de baixo** com Hoje, Leilão, Depois e Mais (`#bar` no `sistema-novo.html`). Leilão e Depois abrem uma **tela inteira** com cartões grandes das telas do grupo (`telaleilao` e `teladepois`, montadas a partir de `FOLHAS`; antes era uma folha sobreposta); Mais abre a tela `mais` com 4 cartões (Agenda, Previsão do tempo, Propagandas, Site público). O botão da barra fica verde pelo grupo da tela aberta (`grupoDe`). No topo, até 860 px, fica a **faixa de foto do gado** (`.fotobar` + `.fotoline`, imagem `faixa-gado.jpg`) com borda rasgada (rústica, com uma camada cor de terra por baixo) em onda que desce no lado direito, onde aparece a vaca do meio; ela ocupa a área do relógio do iPhone, de propósito, porque no atalho da tela inicial o iOS borra o que fica ali (ideia do Rafael, 04/12/2026). Ao rolar a tela para cima (qualquer área, inclusive dentro dos iframes, por `onRolar`), o cabeçalho **acompanha o dedo**: some aos poucos devagar, a 55% da velocidade da rolagem, até esconder o cabeçalho inteiro (variáveis `--rolpx` e `--rol` em `html`; `.top` usa `transform` e `opacity` ligados a elas, sem transição; ele fica por cima do conteúdo e `aplicaPad` dá a folga no topo de cada tela/iframe) e fica só a faixa do gado, com o conteúdo passando por baixo da borda em onda. Telas que cabem inteiras (sem 60 px de sobra para rolar) não recolhem. Volta quando a tela volta ao topo ou troca de área. No notebook e no tablet deitado fica o menu lateral.
- **Hoje (C):** contador grande de passos, próximo passo, quadros de Leiloeiro e Pisteiros (escolha ali mesmo) e lista curta do que falta (botão "Ver todos os passos").
- **Lotes (B):** dentro do painel o Lotes abre em 4 blocos (lotes e fichas → fotos e vídeos → ordem de entrada → site). Cada bloco abre a aba de sempre, com botão "‹ Lotes" para voltar (`#v-hub` em `fichas.html`). Vendedores e Pedidos ficam em botões embaixo.
- **Documentos:** lista com "enviado / falta / opcional" (layout B, confirmado pelo Rafael em 03/12/2026).
- **Site dos produtores (C):** a tela `site` do painel é um painel de controle (status grande, ordem oficial, leilão no site, copiar link, QR, "Mandar lotes pro site" e "Encerrar no site" separados). Os dois botões chamam os botões do Lotes por `postMessage` (`acaoSite`), então as confirmações continuam no Lotes. O catálogo em si abre em `#lotes` ("Ver como o produtor vê").
- **Boleta · Início (B):** lista de conferência (lotes, leiloeiro, pisteiros, cidade e data) que só libera "Iniciar leilão" quando tudo está pronto; há o link "Iniciar mesmo assim". O resto (dados do leilão, boleta em PDF, pisteiros, apagar) fica em "Mais opções".
- **Boleta · Pista (A):** cartão do lote como já era.
- **Pós-leilão (B):** 4 números grandes (vendidos, retorno, média R$/kg, faturamento), abas Lotes / Compradores / Gráficos e botões de ação recolhidos em "Ações". A aba Compradores soma, por comprador, lotes, cabeças, valor e R$/kg.
- **Relatório por categoria (B):** a aba **Quadro** vem primeiro, com dois jeitos de separar ("Macho / fêmea e peso", o de sempre, e "Categoria e peso": bezerro, bezerra, garrote, novilha, boi/touro, vaca, só com faixas de 50 kg que existem) e a opção "Separar brancos e cruzados" (`QMODO`, `QSEP`). Tocar num número **marca para somar**, sem abrir os lotes; a barra de baixo soma as marcadas (`QSEL`, só na tela) e tem "Adicionar ao relatório PDF" e "Ver lotes". Na aba Médias cada linha tem "＋ PDF". Os botões **Ver prévia** e **Fechar e baixar PDF** (`#cdock`) ficam sempre à vista. A foto grande (`.ficha`) se ajusta à altura da tela, sem rolar. **Passar o dedo** (esquerda→direita volta, direita→esquerda avança) troca as abas; com a lista de lotes aberta, para a direita fecha; na foto grande, passa de lote. Filtros e resumo ficam recolhidos em "Filtros, resumo e PDF".
