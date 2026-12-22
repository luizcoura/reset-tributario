# Changelog

Todas as mudanças relevantes do projeto. Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). O site tem versão, mostrada no rodapé das duas páginas. Regra: a primeira parte muda numa reestruturação grande; a segunda, em recurso novo ou revisão de conteúdo; a terceira, em correção pontual. A 1.0.0 reúne tudo o que foi feito antes de a numeração existir.

## 1.11.0 · 2026-12-22 · CBS de 10,5%, adiamento para março e Resolução CGSN 196

### Alterado
- CBS de 2027: o Senado fixou a alíquota de referência em 10,5% (Resolução do Senado 61/2026, publicada em 11/12/2026, art. 1º), abaixo dos 11,3% do TCU. Texto, lista de componentes e campo do simulador passam de 11,3% para 10,5%; a soma com o IBS (projeção de 18,7%) vai de cerca de 30% para cerca de 29%, o que ainda equivale a cerca de 23% do preço na etiqueta. A alíquota-padrão de 10,4% citada na imprensa não está no texto da resolução e não foi afirmada.
- Adiamento: acordo homologado de forma provisória pelo STF em 21/12/2026 (Agência Brasil; nota da Fazenda de 19/12) leva a cobrança efetiva de CBS, IBS e Imposto Seletivo para 1º/03/2027; janeiro e fevereiro viram teste e PIS, Cofins e IPI valem até 28/02. O site diz que a decisão é provisória e que o plenário ainda vai julgar. A data de 2 de fevereiro da MP deixou de ser afirmada como data de cobrança; a condição de a MP virar lei até 31/12/2026 continua. Não foi possível ler a tramitação da MP no Congresso (página fora do ar): o texto diz só que a conferência de 22/12 não achou notícia de conversão em lei.
- Simples: janela de desistência marcada como encerrada em 20/12/2026 (a data inicial de 3/11 saiu por não constar nas fontes lidas).

### Adicionado
- Resumo da Resolução CGSN 196/2026 (de 16/11, DOU de 24/11) na aba do Simples: valores não recebidos até 31/12/2026 entram na apuração de dezembro para quem usava regime de caixa; crédito do cliente limitado ao valor devido pelo fornecedor do Simples; Defis de 2026 até 31/03/2027. Só os arts. 1º a 3º e os Anexos I a III foram lidos no texto; o site diz isso.
- Seis fontes novas no rodapé (Agência Brasil, nota da Fazenda, Câmara, Secom, Receita).
- `AGENTS.md`: regras da alíquota de CBS e do adiamento atualizadas.

## 1.10.2 · 2026-11-06 · data de conferência no topo

### Adicionado
- Linha "Conteúdo conferido em 6 de novembro de 2026" (com `<time>`) logo abaixo do título das duas páginas, com o link "Ver fontes" para a lista de fontes do rodapé (`index.html#fontes`, id nova). O número da versão continua só no rodapé.

### Alterado
- `AGENTS.md`: a regra "Data de conferência" lista todos os lugares que mudam juntos.

## 1.10.1 · 2026-11-06 · og:description

### Adicionado
- Dados estruturados `FAQPage` (JSON-LD) em `perguntas.html`, com as 19 perguntas e respostas em texto simples, espelhando o texto visível (inclusive a do Imposto Seletivo com a condição da data e as loterias e "bets"). O bloco `WebPage` com `dateModified` foi mantido, e o `FAQPage` é um script `ld+json` separado.

### Alterado
- A `og:description` do `index.html` cita o Imposto Seletivo "previsto para 2027", sem afirmar mais do que o corpo da página (a data depende de a MP virar lei). A `twitter:description` não menciona o assunto e segue coerente. `og-image.png` sem mudança.

## 1.10.0 · 2026-11-06 · Imposto Seletivo de 2027

### Adicionado
- Tabela do Imposto Seletivo de 2027 no calendário do `index.html` e pergunta nova na FAQ, conforme a Medida Provisória 1.399/2026 (Planalto, publicada em 04/11/2026). Valores finais do Anexo IV: bebida açucarada 2,6%, cerveja 4,2%, vinho comum e demais das posições 22.04 e 22.06 8%, vermute 12%, vinhos licorosos, 2206.00.90 e refrescantes (2208.90.00, menos de 8% de álcool) 16%, aguardente de cana 20%, demais da posição 22.08 e melaço 24%, cigarro R$ 3,50 por vintena (maço de 20) mais 66,7% sobre 15% do preço tabelado de varejo (cerca de 10%). Anexo V: aeronave 6,8% (6,5% × 1,04), lancha 12% (10% × 1,20), outro barco de recreio a motor 7,8% (6,5% × 1,20). Carro de passeio: (6,3% + ajustes dos Anexos I e II) × 1,21, ou seja, cerca de 7,6% sem os ajustes; pode chegar a zero (art. 4º). Apostas 0,5% (art. 7º): remete aos concursos de prognósticos do art. 244 da LC 214, que incluem loterias, apostas de quota fixa (bets), sweepstakes, turfe e demais apostas; base: receita própria da entidade, menos prêmios e destinações legais (LC 214, arts. 245 e 414, V). Minério com alíquota zero até 31/12/2027.
- Exceções (arts. 4º e 5º): caminhão (veículo de carga com peso bruto total, veículo mais carga, de 3.500 kg ou mais; picape não é caminhão) fora da incidência; pessoa com deficiência, com autismo e taxista com alíquota zero após reconhecimento da Receita; veículo sustentável pode ter alíquota zero (veículo: registro de versão sustentável no Ministério do Desenvolvimento, Indústria, Comércio e Serviços, Lei 14.902, art. 11, e critérios do Decreto 12.549; barco: propulsão exclusivamente elétrica ou sem emissão direta de CO₂; aeronave: meio principal de propulsão elétrico ou sem emissão direta). Pequenos produtores (cervejarias, vinícolas, produtores de licores e destilarias): desconto de 40% até 50 mil litros de álcool, 20% acima de 50 mil até 125 mil e 10% acima de 125 mil até 250 mil (Anexo VI), somando estabelecimentos e partes relacionadas do ano anterior. Em exatos 250 mil há conflito literal (art. 6º, IV e Anexo VI "até 250 mil" contra art. 6º, § 1º, III "inferior a 250 mil"); o site não promete o desconto nesse ponto.
- Condição de início: o art. 19 prevê efeitos desde 02/02/2027, mas a Constituição (art. 62, § 2º) só deixa imposto criado por MP valer no ano seguinte se ela virar lei até 31/12/2026. O texto agora diz isso. Projeto de lei com as alíquotas de 2028 até 31/05/2027 (art. 15); validade da MP de 60 + 60 dias sem contar o recesso, e mantida até sanção ou veto só quando o Congresso aprova projeto de conversão que altera o texto original (art. 62, §§ 3º, 4º e 12). A frase da data diz "este imposto novo" por causa das exceções do § 2º.
- Base de cálculo (LC 214, arts. 414 e 434; MP, arts. 6º e 8º): valor de venda sem ICMS, CBS e IBS; cigarro com valor de referência de 15% do preço tabelado; apostas pela receita própria da entidade; importação pelo valor aduaneiro mais Imposto de Importação, com a alíquota multiplicada pelo fator de ajuste do art. 8º (1,17 para veículos, aeronaves e embarcações; 1,45 para bebidas) aplicado cumulativamente ao fator do art. 3º. O texto do site diz que a MP multiplica a alíquota por um fator adicional. Cigarros importados têm regra própria: base igual ao maior valor entre a referência e o valor aduaneiro mais Imposto de Importação, com fator 1,00 (art. 8º, § 4º, IV; LC 214, art. 434, § 2º-A).
- Art. 16: a arrecadação estimada do Imposto Seletivo entra no cálculo da alíquota de referência da CBS de 2027, para reduzi-la; a proposta de 11,3% do TCU segue sendo só proposta; o site não afirma se ela já considera esse abatimento.
- Verbetes "Medida provisória (MP)", "Projeto de lei" e "Recesso" no glossário; notas sobre vermute, vinho do porto e destilados; três fontes novas e a Constituição no rodapé.

### Alterado
- Calendário (2027 e 2028), resumo, glossário e linha do tempo dos simuladores falam da data como previsão que depende de a MP virar lei a tempo. Simuladores sem mudança de cálculo.
- Meta description do `index.html`; datas de conferência e `lastmod` do sitemap. O `AGENTS.md` ganhou a nota do art. 16 na regra da alíquota.

## 1.9.9 · 2026-10-31 · décima quinta revisão independente

### Corrigido
- Regra de reserva do TCU: a frase sobre prazo de espera e anterioridade tinha 29 palavras com a referência legal. Foi dividida em duas frases curtas, com a base legal (art. 349, § 2º) à parte. O conteúdo não mudou.

## 1.9.8 · 2026-10-31 · décima quarta revisão independente

### Corrigido
- Regra de reserva do TCU: a 1.9.7 dizia que a alíquota do Senado "vale a partir do segundo mês depois da decisão", omitindo a anterioridade anual (art. 349, § 2º, II). O texto agora diz que ela passa por um prazo de espera e pela regra de que mudanças só valem no ano seguinte à publicação, sem prometer data exata.
- FAQ: "a decisão dele sai até 15 de dezembro" virou "ele tem até 15 de dezembro para decidir", porque a fonte fala em prazo, não em garantia de decisão.

## 1.9.7 · 2026-10-31 · décima terceira revisão independente

### Corrigido
- Regra de reserva do TCU: a 1.9.6 dizia "valem os cálculos do TCU até o Senado decidir", como se a decisão valesse na hora. Pelo art. 349, § 2º da LC 214, a alíquota do Senado começa a valer no segundo mês depois da fixação, respeitada a anterioridade anual. O texto agora diz "até a alíquota definida pelo Senado começar a valer". O prazo de 15/12 foi conferido: 31/10 (art. 349, § 1º, II) mais 45 dias de prorrogação (art. 353, § 2º; Decreto 12.955/2026, art. 590, § 2º).
- Parágrafo dos prazos dividido em três (prazo do Senado, regra de reserva, projeção do IBS) e frase da FAQ encurtada.
- Fontes: a notícia do Senado (27/10) passou para depois do TCU (28/10), respeitando a ordem por data.

## 1.9.6 · 2026-10-31 · décima segunda revisão independente

### Corrigido
- Prazo do Senado para a CBS de 2027: o texto deixou de atribuir "à imprensa" e passou a citar a notícia do Senado de 27/10/2026 (até 15 de dezembro). A regra de fallback agora segue a lei: se a decisão passar de 22 de dezembro, valem os cálculos do TCU até o Senado decidir (LC 214, art. 349, § 2º). Antes o site dizia só "se não decidir, vale o cálculo do TCU".
- Exemplo da camiseta: "LC" explicada na primeira ocorrência, e o art. 353 tem link para o texto oficial.
- Fontes: a notícia da Agência Senado entrou no rodapé.

## 1.9.5 · 2026-10-31 · décima primeira revisão independente

### Corrigido
- Exemplo da camiseta: o texto dizia que "o governo recebe a mesma quantia no total", o que podia ser lido como garantia de que o imposto de cada produto fica igual. Agora separa as duas ideias: o crédito evita o acúmulo escondido, e a meta de arrecadar o mesmo valor vale para o conjunto da economia e orienta as alíquotas, sem garantir a mesma carga em cada produto (LC 214, art. 353).
- Frase de abertura de "Como vai ficar" dividida (tinha 27 palavras).

## 1.9.4 · 2026-10-31 · décima revisão independente

### Corrigido
- Caso Maria: a versão 1.9.3 sugeria que virar microempresa no Simples obriga a pagar CBS e IBS pelo regime regular. Agora o texto diz que, dentro do Simples, ela poderia escolher esse regime (LC 214, art. 41, § 3º).
- Frases longas na FAQ: a exceção do cashback virou lista (a 1.9.3 dizia tê-la dividido, mas só tinha acrescentado "Há uma exceção"); a condição orçamentária do limite do MEI e a regra da nota fiscal foram separadas em frases curtas, com a base legal à parte.

## 1.9.3 · 2026-10-31 · nona revisão independente

### Corrigido
- Nota fiscal do MEI: para consumidor, é obrigatória se ele pedir ou se o MEI enviar o produto a ele (venda pela internet ou por telefone). A 1.9.2 dizia "só se ele pedir", o que a fonte (Portal do Empreendedor) não sustenta.
- Limite do MEI: a referência à LC 238 cita os arts. 1º, 2º e 10 (o limite de 2028 não vem do art. 2º). A condição do art. 3º foi reescrita sem "renúncia de receita": o aumento só vale se o orçamento de 2027 a 2029 já considerar o dinheiro que o governo deixa de arrecadar. Na FAQ, o limite proporcional virou lista (2026 e 2027).
- Guia do MEI (FAQ): ICMS e ISS explicados na primeira frase, e o parágrafo foi dividido para ter menos números.
- Remédios (FAQ): os arts. 133 e 146 têm link para a LC 214 consolidada.
- Frases longas: caso Maria e cashback (FAQ) divididos.

## 1.9.2 · 2026-10-31 · oitava revisão independente

### Corrigido
- MEI, limite de faturamento: o site agora cita a Lei Complementar 238/2026 (lida na Câmara dos Deputados) e diz que o aumento (R$ 110 mil em 2027, R$ 140 mil em 2028) depende de a renúncia de receita estar prevista nas leis orçamentárias de 2027 a 2029 (art. 3º). O limite proporcional de R$ 6.750 por mês passou a dizer "em 2026" (em 2027 serão R$ 9.166,67).
- MEI, tabela de 2027 a 2033: confirmado que a LC 238 não altera o Anexo XXIII da LC 214. A explicação virou lista e tem link para o anexo.
- Caso Maria: não diz mais que "a guia não muda".
- Nota fiscal do MEI: para consumidor, só se ele pedir (antes dizia "dispensada" sem exceção).
- Simuladores: a ressalva "o cálculo supõe que as compras dão direito a crédito" vale também quando o MEI passou de 20% do limite e no saldo credor do Simples.
- Remédios (FAQ): a farmácia de manipulação entra no desconto de 60% (art. 133); alíquota zero é outra hipótese (art. 146). A versão 1.9.1 dizia "regra própria", o que induzia ao erro.
- Siglas e frases: LC explicada na primeira vez nas perguntas; frase longa da e-Financeira dividida.
- Fontes: LC 238, Portal do Empreendedor (nota fiscal) e o PDF consolidado da LC 214 entraram no rodapé na ordem de data.

## 1.9.1 · 2026-10-31 · sétima revisão independente

### Corrigido
- MEI: a guia não troca ICMS e ISS por CBS e IBS de uma vez. Pelo Anexo XXIII da LC 214 (texto consolidado até a LC 227, lido no PDF da Fazenda de MG), em 2027 e 2028 a guia soma R$ 1 de CBS e IBS ao ICMS (R$ 1) e ao ISS (R$ 5); o ICMS e o ISS diminuem até 2032 e em 2033 restam R$ 3 de CBS e IBS. Não conferimos se a LC 238/2026 mudou essa tabela.
- Simulador do MEI: o resultado diz "se a compra der direito a ele" e a mensagem avisa que o cálculo supõe que as compras informadas dão direito a crédito.
- Simulador do consumidor: o rótulo agora é "Preço sem CBS e IBS" e a nota diz que o Imposto Seletivo já está no preço da etiqueta (antes sugeria somá-lo).
- Remédios (FAQ): "em regra" 60% de desconto; alíquota zero para alguns itens e regra própria para farmácia de manipulação (arts. 133 e 146).
- Siglas e frases: IVA explicada na primeira vez, IN escrita por extenso, frase de abertura mais curta, parágrafo do Pix na FAQ dividido em dois.
- Fontes: IN 2.247/2025 e o PDF consolidado da LC 214 entraram na lista do rodapé.

## 1.9.0 · 2026-10-31 · sexta revisão independente, com fontes primárias

### Corrigido
- e-Financeira: o site não afirma mais os limites de R$ 5 mil e R$ 15 mil como regra em vigor. A nota da Fazenda os cita, mas o ato referido (IN 2.219/2024) consta como revogado no sistema de normas da Receita (IN 2.247/2025), que repristina a IN 1.571/2015. Não achamos ato posterior que restabeleça esses valores; o texto manda conferir na Receita. A mensagem "monitoramento não é imposto" continua, com a nota como fonte.
- Dividendos (Lei 15.270/2025, art. 6º-A): a retenção de 10% vale quando uma mesma empresa paga mais de R$ 50 mil no mês a uma mesma pessoa física, e incide sobre o total pago (antes o texto sugeria o conjunto de todas as empresas).
- Imposto mínimo (arts. 16-A e 16-B): o texto dizia "passa a pagar"; agora diz que a taxa sobe de 0% a 10% entre R$ 600 mil e R$ 1,2 milhão e que o imposto já pago é descontado. Link para a lei no Planalto, conferida diretamente.
- Cashback (LC 214, art. 118): a regra geral é devolver 20% da CBS e do IBS; para botijão de até 13 kg, energia elétrica, água, esgoto, gás canalizado e telecomunicações, 100% da CBS e 20% do IBS.
- Profissional liberal (art. 127): a lista de profissões está no próprio artigo (profissões enumeradas, fiscalizadas por conselho profissional); sociedades têm requisitos próprios. Antes a nota mandava procurar nos anexos.
- Mensalidade do clube (art. 6º, XII): deixou de ser "ponto em aberto". A lei já prevê que a contribuição só para manter a associação civil sem fins econômicos pode ficar fora; o que exige análise é cada cobrança.
- FAQ: o prazo do Senado agora se refere à CBS de 2027 (e o IBS é projeção), como no texto principal.
- Tabela da transição ICMS/ISS para IBS: cabeçalhos "quanto ainda vale" e "quanto já vale", e aviso de que não são taxas cobradas na compra.
- Simples: "se a compra der direito a ele" nas três mensagens de crédito (maior, menor e igual).

### Adicionado
- Fonte no rodapé: Lei 15.270/2025 no Planalto.

## 1.8.0 · 2026-10-31 · quinta revisão independente

### Corrigido
- Simples: a mensagem agora mostra primeiro a conta (opção 2 custa menos, mais ou o mesmo; crédito maior, menor ou igual, "se a compra der direito a ele") e só depois comenta quem vende para pessoas. Saiu "a opção 1 costuma bastar", que ignorava a conta (por exemplo, com compras maiores que vendas).
- Crédito igual nas duas opções e custo igual deixaram de aparecer como "menor" e "R$ 0,00 a mais".
- MEI com CBS e IBS zerados avisa que não há crédito para comparar, em vez de sugerir que o cliente prefira quem dê "mais crédito".
- `abbr` de ICMS, ISS, PIS e Cofins voltaram à primeira aparição na FAQ (a passada anterior os tinha desfeito); PLP expandido no `index.html`; CNPJ explicado na mensagem do MEI.
- Alimentos fora da cesta: a FAQ agora diz "que estejam na lista da lei". Profissional liberal: a nota dos simuladores informa que o desconto de 30% exige também habilitação e, para sociedades, requisitos próprios (art. 127).
- Sair do MEI: "um caminho possível é virar microempresa do Simples", sem dizer que é o único.
- Prazo de 30/10 do regime regular aparece como "já encerrado"; rodapé diz fontes conferidas em 31/10; CNN com a atualização de 29/10.
- A frase do Senado agora diz que ele decide a CBS de 2027, e não os 30% juntos; o texto sobre a e-Financeira avisa que o ato que fixa os limites não foi conferido.

### Alterado
- Legibilidade: transição ICMS/ISS para IBS (2029 a 2032) em tabela; limite do MEI por ano em lista; e-Financeira em dois blocos ("quem informa", "o que informam"); rótulo do MEI curto com a ressalva em nota abaixo; mensalidade do clube e calendário das notas fiscais na FAQ em listas.

## 1.7.0 · 2026-10-31 · quarta revisão independente

### Corrigido
- Simples: a mensagem agora compara o crédito dos dois lados. Com CBS 0,1% e IBS zero, ela diz que a opção 2 dá crédito menor (R$ 15,98 contra R$ 384,00), em vez de "crédito maior".
- Aviso dos meses de atividade: valores fora de 1 a 12 (0,6 e 12,4 inclusive) dizem "fora do limite"; só fração dentro do intervalo diz "meses inteiros".
- CBS: a expansão passou a ser "Contribuição *Social* sobre Bens e Serviços", como na LC 214 (abbr e glossário).
- "Crédito cheio" e "guia maior" saíram dos textos do MEI e da FAQ: o contador compara custos e créditos. "O preço não muda" virou "o preço depende da loja e dos impostos do produto".
- "Ficar no Simples: até 15/10" virou "pedir entrada ou retorno ao Simples", para quem já está no Simples não achar que precisa renovar.
- Mensagens do MEI e do Simples para quem vende pouco para empresas não recomendam mais "ficar na guia fixa" só pelo corte de 30%.
- Categorias dos simuladores dizem "se estiver na lista da lei" (alimento), "serviços previstos em lei" (educação) e "profissões previstas em lei"; a nota avisa que o desconto vale só para o que a lei prevê.
- FAQ: "para as empresas comuns" na frase do calendário de 2026.
- Fontes do rodapé: a notícia da Fenacon sobre o DAS (que usava R$ 1.627 antes do decreto) saiu, e entrou a notícia da Receita de 02/01/2026 (salário mínimo de R$ 1.621, Decreto 12.797/2025, que sustenta o DAS de R$ 82,05, R$ 86,05 e R$ 87,05). Mattos Filho com as datas visíveis (01/12/2025 e 17/01/2025), lista reordenada, e avisos nas fontes Contábeis (prazos superados) e Simtax (chama o 26,5% de teto).

### Alterado
- Siglas explicadas na primeira aparição: MEI no lead, IPI na nota do gráfico, CGSN, e na FAQ MEI, CBS, IBS, INSS, DAS-MEI, PLP, LC e CNPJ.
- Legibilidade: nota dos simuladores em três notas curtas; abertura do Simples em duas opções; mensalidade do clube em quatro condições com a base legal em nota pequena; mensagens de excesso do MEI mais curtas; FAQ do limite e da guia do MEI em listas.

## 1.6.0 · 2026-10-30 · terceira revisão independente

### Corrigido
- MEI que abriu no ano: a mensagem de excesso de faturamento agora mostra o valor do excesso e só o cenário calculado; acima de 20%, a saída vale desde a abertura do CNPJ (se abriu neste ano) ou desde janeiro. Mesma correção na pergunta da FAQ.
- "Na média, a taxa fica perto de 30%" virou "para uma compra sem desconto, o cenário é perto de 30%, ainda sem definição final": é um cenário, não uma média dos consumidores.
- Nota dos simuladores: não diz mais que os resultados são "como seria em 2033"; diz que são um cenário hipotético e que o quadro do MEI usa os valores de 2026.
- Simples com CBS e IBS zerados: os resultados da comparação aparecem como "indisponível", e a mensagem pede "pelo menos uma taxa maior que zero".
- Crédito: "crédito cheio" virou "pode dar crédito maior à empresa cliente que tenha direito a aproveitá-lo"; o verbete diz "quando a compra dá direito a crédito".
- Glossário: "não cumulatividade" e "por fora/por dentro" reescritos com exemplo; saiu "mais de 170 países", sem fonte.
- Split payment: o texto não diz mais que o vendedor "não precisa mais pagar a guia"; a empresa ainda apura seus tributos.
- Cashback: Cadastro Único não é mais apresentado como condição suficiente; "nada muda no bolso" da Maria virou "a guia de Maria não muda".
- Gráfico do calendário: aviso de que ele mostra o IPI zerado e não inclui o Imposto Seletivo nem o IPI residual.
- Aviso de mês fracionado diz que os meses são inteiros (antes dizia "fora do limite").
- Rodapé: a ordem das fontes é pela data de publicação visível; a Fazenda (CGSN 194) mostra a atualização de 26/10/2026 e o IBET cita os metadados.

### Alterado
- Siglas explicadas na primeira aparição em cada página (PIS, Cofins, ICMS, ISS, IPI, INSS, DAS, DAS-MEI, CSLL; na FAQ também CBS, IBS, Anvisa e PLP), com `abbr`.
- Legibilidade: parágrafo da alíquota em duas estimativas em lista; mensalidade do clube em três condições; FAQ de preços sem repetir o bloco técnico; Imposto de Renda em lista de três itens; rótulos do MEI e do Simples mais curtos ("Quanto da sua guia corresponde a CBS e IBS?").

## 1.5.0 · 2026-10-30 · linguagem para leigo

### Alterado
- Revisão de linguagem clara feita por um agente independente (nota 5/10 para leigo) e aplicada: a conclusão vem antes da lei, da data e da fonte; frases mais curtas; menos números por parágrafo.
- Parágrafo "Vai ficar mais caro?" refeito: resposta primeiro (taxa perto de 30% sobre o preço sem imposto, cerca de 23% do que se paga), depois de onde vem o número. O prazo de 15/12 do Senado agora diz "segundo a imprensa".
- Aba Simples: abertura explica as duas opções com palavras simples; prazos separados em um bloco "Até quando dá para escolher"; rótulos dos campos viraram perguntas com exemplo.
- Simulador do consumidor: o resultado abre com o imposto dentro do preço, e a conta com a fórmula fica num bloco "Ver a conta".
- Rótulos e mensagens do simulador do MEI mais curtos; mensagem de passar do limite explica "desenquadrar".
- Um nome por conceito: "regime regular" no lugar de "regime normal", "empresa cliente" no lugar de "PJ", "taxa" ao lado de "alíquota".
- Mensalidade do clube e imunidade explicadas sem artigo de lei no meio (a base legal fica no fim).
- Respostas da FAQ sobre alíquota, limite do MEI, clubes, nota fiscal e Imposto de Renda reescritas na mesma linha.
- Siglas CBS, IBS e TCU explicadas na primeira aparição (`abbr`) e aviso para o glossário no resumo.

### Corrigido
- IPI: o texto dizia "exceto para a Zona Franca", o que sugeria cobrança só lá. Agora diz que o IPI continua em alguns produtos que concorrem com os da Zona Franca de Manaus (fontes secundárias; a regulamentação não abriu).
- Pix: os limites de R$ 5 mil e R$ 15 mil agora dizem "quando passa de" e linkam a nota da Fazenda (publicada em 07/01/2025, atualizada em 27/10/2026). Saiu a frase sobre lavagem de dinheiro, que a nota não traz.
- Entrada do `CHANGELOG` da 1.2.0 sobre o art. 47, § 9º corrigida: ele trata do crédito de quem compra de empresa do Simples Nacional.

### Adicionado
- Glossário de 8 para 20 verbetes: CBS e IBS, Imposto Seletivo, PIS/Cofins/ICMS/ISS/IPI, crédito, regime regular, imposto "por fora", desenquadramento, imunidade/isenção/alíquota zero, contrapartida, CadÚnico, janela de opção e siglas de órgãos.
- Regra "Escrita para leigo" no `AGENTS.md`.

## 1.4.0 · 2026-10-30 · fontes datadas, simuladores e correções da segunda revisão

### Adicionado
- Fontes do rodapé com a data de publicação (ou de atualização) que consta em cada página, separadas em oficiais e imprensa/entidades, da mais recente para a mais antiga. Páginas sem data dizem isso; as que não abriram dizem "data não verificada".

### Removido
- Simulador do clube: aplicava alíquota cheia a bar, aluguel, eventos e aulas e rateava o crédito sem fundamento legal (a segunda revisão independente apontou o problema). A seção "E os clubes e associações?" continua explicando o assunto em texto.

### Alterado (simuladores)
- MEI: novo campo "Meses de atividade neste ano" (1 a 12); o limite passa a ser proporcional (R$ 6.750 por mês) e o faturamento anual é a média mensal vezes os meses. O rótulo do "custo extra" agora diz exatamente o que o número é: CBS e IBS líquidos estimados, sem contar o DAS que deixaria de pagar nem outros tributos.
- Pergunta sobre o limite do MEI informa o limite proporcional no ano de abertura (R$ 6.750 por mês de atividade).
- MEI e Simples: o saldo credor (compras maiores que vendas) aparece na mensagem, em vez de sumir.
- Simples: com CBS e IBS de referência zerados, a mensagem avisa que a comparação não faz sentido (antes falava em "crédito cheio" de R$ 0,00 contra R$ 384,00).
- Campos numéricos: um aviso junto do campo diz qual valor foi realmente usado quando o digitado está vazio, negativo ou acima do limite (por exemplo, "Valor fora do limite permitido. O cálculo usou 100%").

### Corrigido
- Aba Pix estourava a largura em telas de 390px (427px, e 513px com valores enormes); o rodapé também. Agora a página e as quatro abas ficam em 390px.
- Prazos do Simples híbrido: cancelamento da opção de 03/11 a 20/12/2026 e opção até 15/10 (Simples) e 30/10 (regime regular), conforme a Resolução CGSN nº 194 (Fazenda, 29/09/2026). A 1.2.0 trouxe 30/11, de uma página de abril desatualizada.
- Imunidade: "sindicatos" virou "entidades sindicais dos trabalhadores" (LC 214, art. 9º, III).
- Resumo e calendário (2033) não dizem mais que só restam CBS e IBS: citam o Imposto Seletivo e a exceção do IPI.
- Calendário de 2026: o campo novo da nota é obrigatório para o regime normal; o Simples tem calendário próprio.
- Crédito do cliente do MEI no simulador: "pouco ou nenhum" (antes "bem menor").
- Transporte público urbano: citada também a hipótese de autorização, além de permissão e concessão.
- Alíquotas dos simuladores descritas como cenário hipotético de regime completo, não "como será em 2033".

## 1.3.0 · 2026-10-30

### Adicionado
- Versão do site no rodapé do `index.html` e do `perguntas.html`, com link para este histórico de mudanças.

## 1.2.0 · 2026-10-30 · conteúdo tributário

### Corrigido (revisão independente, com fontes oficiais)
- MEI: o PLP 186/2026 foi sancionado em 21/10/2026 (R$ 110 mil em 2027 e R$ 140 mil em 2028); o texto dizia que nenhum projeto estava aprovado. Removida a menção ao PLP 108/2021, sem fonte. Fonte: Ministério do Empreendedorismo e Portal do Empreendedor.
- MEI: o crédito do cliente não cita mais o art. 47, § 9º da LC 214 como regra do MEI (esse parágrafo trata do crédito de quem compra de empresa do Simples Nacional, como confirmam fontes secundárias; esta entrada dizia, por engano, que tratava de combustíveis). Agora segue a Receita: o MEI não sofre incidência de IBS e CBS sobre as vendas, então o cliente tende a ter pouco ou nenhum crédito.
- Simples híbrido: prazos trocados por fontes oficiais. ATENÇÃO: o cancelamento até 30/11/2026 estava errado e foi corrigido na 1.4.0.
- 26,5% deixou de ser tratado como teto: é referência da LC 214 (art. 475); se a estimativa passar disso, o governo deve enviar ao Congresso projeto para reduzir a carga. Texto do site e do `AGENTS.md` ajustados.
- Associações: Imposto de Renda e CSLL "em regra" não incidem se cumprirem os requisitos da isenção; rendimentos financeiros costumam ser tributados.
- Transporte público urbano (ônibus e metrô, com permissão ou concessão) agora é isento no simulador do consumidor, conforme art. 157 da LC 214 (antes tinha 60% de desconto).
- Simulador do clube ganhou aviso sobre a redução de 40% para bares e restaurantes (arts. 273 a 276) e aluguel de salão ganhou ressalva; o simulador foi removido na 1.4.0.
- Notas fiscais: explicado que o Simples tem calendário próprio (emissor nacional em 01/11/2026; CBS e IBS na nota a partir de 01/01/2027).
- Novas fontes oficiais no rodapé.

## 1.1.0 · 2026-10-30 · revisão técnica

### Corrigido
- Simuladores: CBS e IBS exibidos agora somam exatamente o imposto total (o centavo que sobra vai para o IBS); no Simples, o total da opção 2 também fecha com as parcelas.
- Simuladores: campos numéricos respeitam o `max` do HTML mesmo quando o valor é digitado (percentual de vendas para empresas e alíquotas) e limitam valores absurdos, que antes viravam infinito ou NaN.
- Modo escuro: texto em destaque do bloco de exemplo e etiqueta "estamos aqui" com contraste adequado (antes cerca de 1,2:1 e 3,1:1).
- Estilos inline movidos para `style.css`, como manda o `AGENTS.md`.
- Recibo (calendário): 2027 e 2033 não dizem mais que "acabam" todos os tributos antigos; citam a exceção do IPI na Zona Franca e a permanência do Imposto Seletivo.
- Simulador do MEI: a mensagem de excesso de faturamento agora diz que o MEI deixa de ser MEI em janeiro do ano seguinte.
- `AGENTS.md`: rótulos do DAS do MEI corrigidos (R$ 86,05 é serviços; R$ 87,05 é comércio e serviços).

## 1.0.0 · 2026-10-30 · lançamento

### Adicionado
- Aba "Simples Nacional" nos simuladores: compara deixar CBS e IBS dentro da guia (crédito do cliente limitado ao que foi pago no DAS) com recolhê-los por fora (Simples híbrido, crédito cheio). Fontes: Fenacon e Contábeis.
- Página principal (`index.html`) explicando a reforma tributária (CBS, IBS, Imposto Seletivo): como é hoje, o que muda, calendário 2026–2033, MEI, Pix, clubes e associações, Imposto de Renda e glossário.
- Simuladores em abas: consumidor, MEI, clube e Pix (a aba do Simples Nacional veio depois).
- Página de perguntas frequentes (`perguntas.html`) com 18 perguntas em 5 grupos, cada uma com endereço próprio (`#pix-taxado`, `#mei-acaba` etc.).
- Licença MIT, com aviso de autoria no rodapé do site.
- Tag de verificação do Google Search Console no `<head>` do `index.html`. Não remover, ou o Google perde a verificação do site.
- SEO: meta tags, URL canônica, Open Graph, Twitter Card, JSON-LD, `robots.txt` e `sitemap.xml`.
- Imagem de pré-visualização `og-image.png` (1200×630).
- Favicon em SVG, PNG 48 e `apple-touch-icon.png`.
- Publicação no GitHub Pages: https://luizcoura.github.io/reset-tributario/

### Alterado
- Simulador do MEI: o custo se saísse da guia fixa e o crédito do cliente empresa agora aparecem divididos entre CBS e IBS, seguindo os dois campos de alíquota. Zerar a CBS mostra só o IBS.
- Simulador do consumidor: a linha "Alíquota efetiva" virou "Alíquota sobre o preço sem imposto", ganhou a linha "Imposto como parte do que você paga" e uma explicação da conta com a fórmula `preço × alíquota ÷ (1 + alíquota)`, para não parecer que 30% de R$ 100 deveria dar R$ 30.
- Alíquotas atualizadas com a proposta do TCU de 28/10/2026: CBS de 11,3% para 2027 (depende do Senado, prazo de 15/12) e IBS projetado em 18,7%, soma próxima de 30%. Padrões dos simuladores mudaram de 8,8% / 17,7% para 11,3% / 18,7%. Textos da página principal e da pergunta "Tudo vai ficar mais caro?" reescritos; fontes adicionadas.
- Simuladores: a alíquota de referência foi separada em dois campos, CBS e IBS (padrões iniciais 8,8% e 17,7%, trocados depois pela proposta do TCU), com a soma exibida. Zerar um deles testa o outro sozinho. Os resultados do consumidor e do Pix mostram quanto do imposto é CBS e quanto é IBS.
- Projeto renomeado de `taxbras` para **RESET tributário** (Reforma Explicada Sem Enrolação Tributária); repositório `reset-tributario`.
- CSS extraído do `index.html` para `style.css`, compartilhado pelas duas páginas.

### Corrigido
- Conteúdo revisado contra fontes oficiais: alíquota de referência (teto legal de 26,5%, afirmação posteriormente superada na 1.2.0; estimativas entre 26,5% e 28%), regras do MEI, motivo do monitoramento do Pix, clubes e Imposto de Renda.
- Tabelas do MEI e do clube escondiam a coluna "Com a reforma" no celular; agora viram cartões empilhados.
- Texto cortado nas opções do seletor do simulador de clube.
