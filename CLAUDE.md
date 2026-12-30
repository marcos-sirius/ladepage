# ConcursoPro: landing de vendas

Landing de vendas da ConcursoPro, plataforma que vende simulados de concurso público montados pelo edital, no padrão da banca. As questões são geradas com IA (DeepSeek) e o acesso é vendido pela Hotmart. Responda e comente sempre em português do Brasil.

## Estrutura

- `index.html`: página única, sem build e sem framework. CSS e JS ficam inline no próprio arquivo. As fontes vêm do Google Fonts (Fraunces e Inter).
  - Seções: hero (`.hero`, com o mostrador animado `#dialStage`), mini-simulado interativo (`#teste`), pacote e preço (`#pacote`), concursos disponíveis e como pedir um novo (`#disponiveis`), prova social (`#prova`), FAQ (`#faq`).
  - Os botões de compra (`data-checkout`) abrem a janela de escolha (`<dialog id="checkout">`). O `href` deles continua sendo o checkout da Hotmart (`pay.hotmart.com/Q106592239T?off=rkiofuef`), que vale sem JS, com Ctrl+clique e como link de reserva da janela.
- `termos.html` e `privacidade.html`: páginas de leitura com o mesmo visual (CSS repetido inline nas páginas de leitura, inclusive `sobre.html`, `metodologia.html` e `contato.html`; ao mudar uma, mude as outras). Ligadas no rodapé e no aviso da janela de escolha. O responsável pelos dados aparece só como "ConcursoPro", com o e-mail de contato. Se o produto mudar (dados coletados, fornecedores, prazo de guarda, garantia, acesso), atualize o texto e a data "Última atualização".
- `assets/`: imagens (prints do app, depoimentos, `og-image.png` 1200x630). Os prints do app na seção `#disponiveis` (`app-painel`, `app-priorizador`, `app-recurso`, `app-flashcards`) saem automáticos do `concursoelite`: `python manage.py dados_demo` e `scripts/prints_landing.py` (dados de demonstração genéricos, sem ano, escritos à mão, para não envelhecer). Rodar de novo quando o visual do app mudar e conferir os `width`/`height` das `<img>`.
- O app e a API ficam no repositório `concursoelite` (Django + React). Para entender a loja e o webhook, consulte o `CLAUDE.md` de lá.

## Infraestrutura

- Hospedagem: Static Site no Render, no mesmo projeto do backend. Deploy a cada push na `main`.
- Domínio: `concursoproelite.com.br`. A landing fica no domínio puro e no `www`, o app em `app.` e o backend continua no `concursoelite.onrender.com`.
- E-mail de contato com o aluno: `contato@concursoproelite.com.br`. Recebimento: o ImprovMX redireciona para o Gmail. Resposta: sai pelo SMTP do Brevo. Use este endereço em textos que pedem para o aluno escrever.
- As metatags `og:url`, `og:image` e `twitter:image` usam `https://www.concursoproelite.com.br/`. Não volte a usar endereços antigos (`concursopro-simulados.onrender.com` ou Netlify).
- Se a landing chamar a API, a origem dela precisa estar em `CORS_ALLOWED_ORIGINS` no backend (variável do Render).
- Git guardrails: o hook `.claude/hooks/block-dangerous-git.sh` bloqueia `git push`, `reset --hard`, `clean -f`, `branch -D`, `checkout .` e `restore .`. O push é sempre feito pelo usuário.

## Modelo de negócio

- Pacote de 12 simulados por concurso/cargo. Pagamento único (não é mensalidade): R$ 98,90, preço de lançamento R$ 67,90 (R$ 5,66 por simulado), 40% de desconto para quem já é aluno. Garantia de 7 dias.
- Concursos disponíveis: a lista vem da API da loja (`GET /api/loja/concursos/`, os marcados "à venda" no admin), tanto na janela de escolha quanto no "Já disponíveis" do hero e da seção `#disponiveis`. Sem API, a página mostra um texto genérico, sem citar concursos. Nomes e formatos são corrigidos no admin, nunca no código da landing. Cargos do mesmo edital (campos `edital_id`, `edital` e `cargo` da loja) aparecem agrupados: na janela, TODO edital vem FECHADO (`<details class="ck-edital">`, resumo "ÓRGÃO ANO · N cargos, BANCA") e abre com só o cargo em cada opção, mais "Outro cargo deste edital" (valor `novo:<edital_id>`): pede só o cargo e envia um pedido de concurso novo com `novo_concurso` = nome do edital e `novo_banca` = banca dele, sem mudança no backend. Com "Outro cargo" marcado, a opção "Meu concurso não está aqui" some (para não trocar sem querer para o formulário longo) e volta quando outra opção é marcada. Fica aberto o que a pessoa abriu e o que tem a opção marcada, mesmo quando a lista é recriada. Concurso sem edital aparece como opção direta. No "Já disponíveis" (hero) e na lista da seção `#disponiveis`, só o edital ("ÓRGÃO ANO", com a banca na lista), sem os cargos; os cargos aparecem só na janela. Concurso sem edital (cadastrado antes dos editais) aparece como antes, pelo nome.
- Concurso ainda não cadastrado pode ser comprado: o primeiro simulado sai em até 24h.
- Formatos: múltipla escolha e Certo/Errado (Cebraspe).
- Marca: ConcursoPro (@concursopro.app no Instagram, @concursopro no TikTok).

Preços e prazos aparecem em vários pontos da página (hero, pacote, FAQ e metatags). Ao mudar um deles, atualize todos. Não citar concurso específico em texto fixo da página (fica obsoleto); exemplos são genéricos.

## Fluxo de compra (decidido)

Um único produto na Hotmart para todos os concursos. O Django decide o concurso; a Hotmart só recebe o pagamento.

1. Na landing, o aluno escolhe um concurso (`GET /api/loja/concursos/`, só os marcados `a_venda`) ou pede um concurso novo.
2. `POST /api/loja/pedidos/` cria o pedido e devolve o link do checkout com `email`, `name` e `sck=<código do pedido>`. A landing redireciona para esse link.
3. O webhook da Hotmart libera o acesso no backend. A landing nunca libera acesso.

A janela de escolha faz esse fluxo. Se a API demorar mais de 10 s, ela oferece o link direto da Hotmart com nome e e-mail preenchidos, e desiste da requisição aos 40 s. Só redireciona para `checkout_url` em `https://` de `hotmart.com`.

Para testar localmente: o CORS de produção não aceita localhost, e testar contra a API real cria pedidos reais. Sirva uma cópia com a URL da API trocada por uma API simulada.

## Comunicação com o aluno

- Transparência sobre a IA: as questões são "geradas com IA, calibradas no padrão da banca". Nunca descrever o produto como feito por especialistas ou sem IA.
- Evitar promessas exageradas ("idêntico à prova", "garante a vaga").
- Prova social só com depoimentos reais (prints de conversas). Nunca fotos ou nomes fictícios.
- Respostas da loja não podem revelar se um e-mail já é cliente.

## SEO

Plano em `SEO_GEO_PLANO_CONCURSOPRO.md` (uma etapa por vez, com confirmação do usuário antes da próxima). Etapa 1 (fundação técnica) no ar desde 29/12/2026. Etapa 2 (`sobre.html`, `metodologia.html`, `contato.html`) e os três primeiros artigos da Etapa 3 (`blog/`: desempenho, priorização e flashcards) no ar desde 29/12/2026. O arquivo do plano fica fora do Git de propósito: o Render publica tudo o que está no repositório (este `CLAUDE.md` também abre no site; nunca escrever segredos aqui).

- O JSON-LD do `index.html` repete 5 perguntas do FAQ: o texto precisa ser idêntico ao visível. Sem `Product`, `Review` nem `aggregateRating`.
- Página nova: `title`, `description`, H1 único, `canonical` próprio (com `https://www.`), favicon, link no rodapé e entrada no `sitemap.xml`. Mudou o conteúdo de uma página: atualize o `<lastmod>` dela.
- Fatos da Sobre e da Metodologia informados pelo usuário em 29/12/2026: começou em 2024, estrutura atual em 2026; criador é engenheiro de produção (o nome não é publicado); revisão contínua feita por ele e validação por usuários beta; edital retificado = simulado retificado, com aproveitamento das questões que continuam valendo; suporte só por e-mail. A Metodologia também descreve a geração, a checagem e o recurso do `concursoelite`: se isso mudar, atualize a página.
- Google Search Console: propriedade do domínio verificada por registro TXT no Registro.br (não apagar) e `sitemap.xml` enviado em 29/12/2026. O Google relê o sitemap sozinho; página nova só precisa do pedido em "Inspeção de URL".
- Depois do push, conferir se o Render publicou. O serviço da landing é o `concursopro-simulados.onrender.com` (não confundir com o do app).
- O redirecionamento para `https://www.` já é feito pelo Render.
- Blog (`blog/`, links a partir da raiz, com `/`): artigo novo entra em `blog/index.html` e no `sitemap.xml`. Exemplos com números são fictícios e avisam isso no texto. O artigo de desempenho descreve os números do `dados_demo` que aparecem no `app-painel.png` e no `app-priorizador.png`: se os prints mudarem, confira o texto. O de flashcards cita os intervalos do app (1, 3, 7, 15 e 30 dias): se mudarem, atualize. Autoria: "ConcursoPro".
- Os ícones (`favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `assets/logo.png`) são cópias dos do app.

## Pendências

1. Revisão jurídica de `termos.html` e `privacidade.html` (escritas em 06/11/2026, sem revisão de advogado).
2. SEO, resto da Etapa 3 (adiado pelo usuário em 29/12/2026, fica como melhoria):
   - **Artigo de bancas:** "Como estudar para concursos da FGV, FCC e Cebraspe: diferenças entre as bancas", em `blog/como-estudar-para-cada-banca.html`. Palavras-chave: simulado FGV, simulado FCC, simulado Cebraspe, questões de concurso por banca.
     - Pesquisar editais e provas oficiais recentes nos sites das bancas. Se bloquearem o acesso automático, pedir os PDFs ao usuário.
     - Comparar só o que dá para comprovar: formato, número de alternativas, desconto por erro, tamanho dos enunciados e tipo de cobrança. Cada afirmação com a fonte e o link.
     - Exemplos próprios no estilo de cada banca, sem copiar questões inteiras.
     - Estrutura dos outros artigos: resposta direta no 1º parágrafo, exemplo prático, erros comuns, como aplicar, FAQ curto e chamada para a home.
   - **Páginas de venda por banca**, só depois do artigo: `simulado-fgv`, `simulado-fcc` e `simulado-cebraspe`, cada uma com conteúdo próprio (nada de trocar só o nome da banca). Cesgranrio e Vunesp só se houver conteúdo original.
3. SEO, Etapa 4: relatórios com dados reais e anonimizados dos alunos, só quando houver volume suficiente.

Já feito (06/11/2026): janela de escolha publicada; compra e reembolso reais pela janela funcionando (o `sck` chega no webhook); site antigo do Netlify desativado; página gerada pela Hotmart despublicada.

## Como trabalhar neste projeto

- Explicar as mudanças em passos curtos, dizendo o porquê de cada decisão.
- Nunca alterar dados de produção (admin, banco Neon, painel do Render ou da Hotmart). Testes só no ambiente local com SQLite. Se precisar de uma mudança em produção, descreva o passo a passo para o usuário fazer.
- Testar no navegador, inclusive em largura de celular, antes de sugerir commit.
- Manter a acessibilidade que já existe (`aria-*`, `prefers-reduced-motion`, textos para leitor de tela).
- Não fazer commit sem aprovação do usuário.
