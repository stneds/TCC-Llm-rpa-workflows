# Plano de verificação e ampliação das referências do TCC

Verificação feita em 05/11/2026. Nenhum arquivo do artigo foi alterado. `main.tex:NNN` indica a linha na versão atual.

## 1. Resumo executivo

1. A meta é alcançável: as 9 citadas atuais mais 6 fontes planejadas dão **15**; com Ye et al. (2023) citado diretamente, **16**, com uma de folga. Todas as 7 têm uso real, e Arshad é a mais periférica.
2. As três fontes novas têm metadados confirmados no PDF e no Crossref, mas **ainda não existem no `.bib`**: não há divergência a comparar, só entradas a criar.
3. Das 5 suspeitas sobre citações, 4 se confirmam. A de POWL procede só em parte, porque o próprio ProMoAI chama POWL de subclasse de redes de Petri.
4. O problema mais grave em citação é `tam2024`: "Gemini menos sensível" só vale para instrução de formato no GSM8K, e "decodificação por schema" está errado (o principal experimento usa JSON-mode).
5. `chen2026` tem versão publicada (ICML 2026, PMLR 306). `bettencourt2026` segue só como preprint, e sustenta 11 citações.
6. Há erros fora da sua lista. O mais sério: "os mesmos 16 ensaios" (`main.tex:783`) é impossível pelas Tabelas 5 e 6.
7. Também: intervenção humana e esforço são prometidos, mas sem resultado; o cenário "excluído" entra nos 82 ensaios; modo e dia de coleta estão confundidos.
8. O `abntex2-alf.bst` não imprime `doi` nem `howpublished` em `@inproceedings`: DOIs e URLs somem da lista final sem aviso.
9. Duas correções ao que você levantou: Průcha tem **duas** buscas (11/08/2023 e 23/09/2025), e a comparação de Skolik com o robô RPA é **qualitativa**, fora das 2.280 execuções.
10. Não compilei nada: não há LaTeX nesta máquina. As entradas `.bib` abaixo precisam de teste no Overleaf.

## 2. Verificação das 3 fontes novas

**Como verifiquei.** `pdftoppm` e `tesseract` não estão instalados, então usei PyMuPDF e RapidOCR. Os números citados foram conferidos nas imagens das páginas. Os metadados foram cruzados com o Crossref, que resolveu os três DOIs. "Ausente" significa que a chave não existe no `referencias.bib`.

### 2.1 Skolik et al.

| Campo | No meu .bib | No PDF/DOI | ok? |
|---|---|---|---|
| Autores | ausente | Alexander Skolik; Sascha Kaltenpoth; Daniel Beverungen; Oliver **Müller** | Criar (OCR errou, confirmado na imagem e no Crossref) |
| Título | ausente | A modular large language model agent architecture for adaptive and autonomous process-aware execution | Criar |
| Periódico | ausente | Information Systems | Criar |
| Volume / artigo | ausente | 141 / 102748 | Criar |
| Ano | ausente | 2026 (online 14/05/2026; Crossref: out. 2026) | Criar |
| DOI | ausente | 10.1016/j.is.2026.102748 | Criar |
| Método | não se aplica | Design science research; instanciação em processo real *meter-to-cash* de uma distribuidora alemã | Ok |
| Amostra | não se aplica | 2.280 execuções: 12 combinações × (140 regulares + 25 × 2 exceções) = 1.680 + 600 | Ok, a conta fecha |
| Modelos | não se aplica | GPT-5.1 (high e none), GPT-5.4 (none), Qwen3.5:35b | Ok |

**Achados (Tabelas 4 e 5).** Conclusão média de processos por abordagem:

| Modelo | Rule Addition | Rule Generation | Baseline |
|---|---|---|---|
| GPT-5.4 | 91,6 | 92,6 | 86,3 |
| GPT-5.1 high | 81,6 | 86,3 | 86,3 |
| GPT-5.1 none | 83,7 | 78,4 | 73,7 |
| Qwen3.5:35b | 48,4 | 33,7 | 43,7 |

**Suas observações:**
- **Regras de processo:** confirmado que são estrutura na instrução, descrições semiestruturadas em linguagem natural, e não restrição do formato de saída. Não servem de contraponto a Tam.
- **Ressalva:** "regras ajudam" também não vale em geral. Os autores dizem que, com modelo capaz, a regra não dá vantagem decisiva; a vantagem aparece em modelos menores ou sem *reasoning*. No Qwen, a regra gerada de BPMN foi **pior** que o baseline.
- **Comparação com RPA:** apesar do resumo dizer "*comparing it to the performance of an RPA bot*", o robô é um trabalho anterior dos autores (ref. [36]). A comparação é qualitativa (§5.2, Tabela 6) e o robô não está nas 2.280 execuções. Os autores afirmam ser incerto se agentes são tão repetíveis e robustos quanto RPA.

### 2.2 Průcha et al.

| Campo | No meu .bib | No PDF/DOI | ok? |
|---|---|---|---|
| Autores | ausente | Petr Průcha; Antonio Martínez-Rojas; Lukáš Falát; Peter Madzík | Criar (acentos do Crossref; OCR os perde) |
| Título | ausente | Where is the automation discourse heading? Exploring evolution and trends of RPA research through topic modeling | Criar |
| Periódico | ausente | Array | Criar |
| Volume / artigo | ausente | 30 / 100777 | Criar |
| Ano | ausente | 2026 (online 27/03/2026; Crossref: jul. 2026) | Criar |
| DOI | ausente | 10.1016/j.array.2026.100777 | Criar |
| Método | não se aplica | LDA com 100 tópicos sobre resumos; validação com LLMs e humanos | Ok |
| Amostra | não se aplica | Scopus: fase 1 em **11/08/2023**, 2.351 retornados, n1 = 2.299; fase 2 em **23/09/2025**, n2 = 976; total 3.275 | Corrigir: 23/09/2025 é só a fase 2 |

**Suas observações:**
- **§6.5 confirmada na imagem da p. 14:** o modelo "*does not explicitly isolate terms like 'agentic', 'LLM', or 'GPT'*" e o trabalho posiciona a mudança como "*external trend hypothesis*". Portanto, **o artigo não pode ser citado como evidência da ascensão dos LLMs em RPA**, apesar da frase do resumo.
- **Queda confirmada na §5.1:** o pico passou de 700 artigos por ano, com "*notable decrease*" em 2024 e 2025.
- **Dois cuidados:** a coleta terminou em 23/09/2025, logo 2025 parece ano incompleto (inferência minha, o artigo não diz). E a defasagem atribuída ao tempo se refere às **citações**, não ao número de artigos.

### 2.3 Arshad et al.

| Campo | No meu .bib | No PDF/DOI | ok? |
|---|---|---|---|
| Autores | ausente | Farah M. Arshad; Shannon W. Anderson; Henri Dekker; Omar Aguilar | Criar |
| Título | ausente | Making business processes intelligent: Complementarities of combining robotic process automation and AI technologies | Criar |
| Periódico | ausente | International Journal of Information Management | Criar |
| Volume / artigo | ausente | 91 / 103097 | Criar |
| Ano | ausente | 2026 (online 01/07/2026; Crossref: dez. 2026) | Criar |
| DOI | ausente | 10.1016/j.ijinfomgt.2026.103097 | Criar |
| Método | não se aplica | Dois levantamentos transversais encomendados pela Deloitte, com análise de complementaridade | Ok |
| Amostra | não se aplica | 2018: 1.219 respostas válidas, 24 países. 2020: 1.089 executivos, 14 países | Ok, ver nota |

**Nota:** a introdução fala em "2020 survey of 1053 firms", mas a seção do Estudo 2 e a Tabela 9 dão 1.089. O valor 1.053 aparece como N da variável de receita esperada. Use "1.089 executivos" e não escreva "1.053 empresas".

**Achados:** a implementação conjunta se associa a crescimento adicional de receita, ligado a aumento de preços, mas não a redução adicional de custos.

**Limites:** o Estudo 2 mede resultados **esperados**, os dados são transversais e os autores falam em associação, não causa. Confirmado que os dados precedem a IA generativa (palavra-chave "*Pre-Generative-AI era*"). Só serve como contexto de RPA + IA.

## 3. Problemas encontrados, por prioridade

### P1: corrigir antes de enviar ao orientador

**P1.1 `tam2024`, `main.tex:385-397`: afirmações não sustentadas como estão**

| Trecho | Fonte | Veredito |
|---|---|---|
| Três níveis contra texto livre, cinco LLMs, raciocínio e classificação | Seções 2 e 3: GPT-3.5 Turbo, Claude 3 Haiku, Gemini 1.5 Flash, LLaMA 3 8B, Gemma 2 9B | Ok |
| "decodificação restrita por schema" | É **JSON-mode**, que garante JSON válido, não um schema. JSON-Schema só aparece na §5.4, com gpt-4o-mini e 3 bases | **Errado** |
| "quanto mais rígida, maior a queda" | Os autores dizem "*generally*". Na Tabela 2, JSON-Schema superou JSON-mode e FRI nas 3 bases | Atenuar |
| "comprimir o espaço de deliberação" | O mecanismo observado é a ordem das chaves: resposta antes do raciocínio no JSON-mode (§4.1) | Reescrever |
| Classificação melhora "pois" reduz erros | Os autores escrevem "*We hypothesize*" | Modalizar |
| Gemini "menos sensível" | Tabela 1 (GSM8K, FRI + schema): Gemini 89,21 contra 89,66; Claude cai para 23,44. Mas com JSON-mode o Gemini também cai (Fig. 2; Tabela 11: 47,78 no GSM8K e 0,67 no Last Letter). O artigo não faz essa afirmação | **Só em parte** |
| Páginas 1218–1236 | Rodapé do PDF e ACL Anthology | Ok |

Dois pontos afetam a Discussão:
- O modo `free` é instruído a responder em JSON (`main.tex:586-588`). Em Tam, isso é **FRI**, não geração livre.
- O `constrained` usa schema formal, mais próximo do JSON-Schema da Tabela 2 do que do JSON-mode. Além disso, Tam usou saídas de dois campos e declara que não testou estruturas complexas.

Redação proposta (substitui 385-397):

```latex
\citeonline{tam2024} comparam três formas progressivamente mais relaxadas de
estruturar a saída (decodificação restrita em modo JSON, instrução textual de
formatação e conversão posterior de texto livre) com a resposta em linguagem
natural, em cinco LLMs e em tarefas de raciocínio e de classificação. Em tarefas
de raciocínio, restrições mais rígidas tendem a degradar o desempenho, e os
autores associam parte da queda a efeitos como a inversão da ordem entre resposta
e raciocínio no JSON gerado. Em classificação, o modo JSON foi competitivo e, em
alguns casos, superior, o que os autores atribuem, como hipótese, à redução do
espaço de respostas. O efeito varia por modelo: no conjunto GSM8K, o Gemini 1.5
Flash manteve desempenho estável sob instrução de formato com \textit{schema},
enquanto outros modelos caíram fortemente, mas também perdeu desempenho em
raciocínio sob o modo JSON \cite{tam2024}. Esses resultados não se transferem
automaticamente para este trabalho, que emprega outra versão do Gemini
([VERSÃO DO MODELO: PREENCHER]) e saídas muito mais complexas que os dois campos
avaliados pelos autores.
```

**A versão do Gemini não aparece em nenhum ponto do `main.tex`.** Ela precisa entrar na Seção 3, ou a ressalva e a reprodutibilidade ficam sem base.

**P1.2 "Os mesmos 16 ensaios", `main.tex:783-788`: afirmação impossível**

Pelas Tabelas 5 e 6, o intermediário tem 5 sucessos e 1 aderente; o complexo tem 1 sucesso e 5 aderentes. Os totais coincidem, os conjuntos não.

```latex
Por fim, nota-se que a taxa de sucesso de execução (19,51\%) e a taxa de
aderência (19,51\%) coincidem no agregado geral, com 16 ensaios em cada métrica.
Não se trata, porém, do mesmo conjunto de ensaios: há 5 sucessos e 1 ensaio
aderente no nível intermediário, e 1 sucesso e 5 ensaios aderentes no nível
complexo (Seção 4.3). A coincidência é, portanto, efeito da agregação.
```

**P1.3 Cenário "excluído" que entra na conta, `main.tex:649-651` contra 686-697 e 929-935**

A Seção 3.6 diz que o cenário não representável "não é contabilizado" na taxa de sucesso geral. Mas n = 82 cobre os 18 cenários, e a Seção 4.3 usa esse cenário para explicar a aderência. Escolha uma:
- corrigir a Seção 3.6, dizendo que ele entra nos totais; ou
- recalcular as Tabelas 2 a 6 sem ele.

Confira também nos dados brutos se os ensaios aderentes sem sucesso do nível complexo vêm mesmo desse cenário. A Seção 3.6 exige valores extraídos corretos, o que em tese pressupõe execução.

**P1.4 Promessas sem resultado**
- **Intervenção humana:** prometida no resumo (153), no objetivo (vii) (260) e na Seção 3.6 (665), sem nenhum dado na Seção 4. Inclua o dado ou registre a não coleta como limitação e ajuste os trechos.
- **Redução de esforço:** é parte da hipótese (244), mas não foi medida. A Seção 6 precisa dizer isso.

**P1.5 Hipótese inconsistente, `main.tex:242-246` contra 818 e 1034**

A Discussão diz que o resultado "diverge da hipótese inicial" sobre `constrained` ser melhor. A hipótese da Introdução não fala disso. Duas saídas:
- em 5.1, trocar por "expectativa inicial", como já faz a Seção 4.2; ou
- declarar essa expectativa na Introdução.

A primeira é mais segura, porque não reescreve a hipótese depois de ver os dados.

**P1.6 "Exclusivamente", `main.tex:593-596`**

A coleta usou "uma combinação modo-repetição por dia" (672), e a linha 729 admite que as exclusões dependem do dia. Modo e dia estão confundidos, logo a diferença não decorre "exclusivamente" do schema. Proposta:

> [...] as regras de validação não explicam diferenças entre os modos. Como cada combinação modo-repetição foi coletada em um dia distinto (Seção 3.6), efeitos do dia de coleta não podem ser descartados.

**P1.7 Diferença entre modos sem respaldo, `main.tex:820-823` e 978-980**

| Comparação | Dados | Fisher exato (bicaudal) |
|---|---|---|
| Sucesso, `constrained` × `free` | 7/39 × 9/43 | p ≈ 0,79 |
| Intermediário, mesmos modos | 1/12 × 4/15 | p ≈ 0,34 |
| Simples × complexo | 10/28 × 1/27 | p ≈ 0,005 |

O teste é só indicativo, porque repetições do mesmo cenário não são independentes. Mesmo assim, 3 pontos percentuais não sustentam "`free` superior" nem "mais de três vezes". Descreva como diferença numérica sem evidência de efeito. O efeito da complexidade, sim, tem apoio. O cálculo é meu; se usar, inclua na Metodologia.

**P1.8 Seção 2.3, síntese, `main.tex:507-519`**

Além das contradições que você apontou, a frase "a confiabilidade [...] não decorre da capacidade do modelo em si" entra em choque com Skolik, onde o modelo pesa muito (Qwen 33,7–48,4% contra GPT-5.4 86,3–92,6%). "Converge" também deixa de valer. Wewerka não trata de LLMs, e o parágrafo sobre Skolik mostraria agentes executando sem camada determinística. Redação proposta:

```latex
Em síntese, a literatura revisada indica um padrão recorrente, embora não
unânime, na geração de modelos de processo e na automação de GUI assistidas por
LLM: a saída do modelo é tratada como representação intermediária ou código a ser
verificado, e a interação tende a ser ancorada em atributos semânticos da
interface \cite{bettencourt2026, kourani2024promoai, chen2026}. Por outro lado,
\citeonline{skolik2026} mostram agentes executando processos diretamente, guiados
por regras estruturadas, com resultados fortemente dependentes do modelo
empregado. O efeito de restringir formalmente a saída já foi estudado por
\citeonline{tam2024}, mas em tarefas de raciocínio e de classificação, com saídas
simples e fora do domínio de processos. Entre os trabalhos revisados, não se
identificou comparação sistemática entre geração restrita por \textit{schema} e
geração sem essa restrição (o eixo \texttt{constrained} versus \texttt{free}
central a este trabalho) aplicada a workflows RPA para aplicações web e avaliada
por um catálogo de cenários controlado e reprodutível --- a lacuna que a
Metodologia descrita a seguir busca preencher.
```

**P1.9 Considerações finais, `main.tex:1199-1205`: ainda é o texto-modelo**

Conteúdo necessário, sem novas citações, em quatro blocos:

1. **Resposta à hipótese: confirmação parcial, e não integral.**
   - Sustentado: viabilidade formal, com 100% de validade nos 82 ensaios.
   - Não sustentado no agregado: taxa "suficiente", com 19,51% de sucesso e de aderência.
   - Por nível: 35,71% / 18,52% / 3,70% de sucesso, e 35,71% / 3,70% / 18,52% de aderência. A viabilidade só tem algum indício no nível simples.
   - Não avaliado: redução de esforço. Diga também que "suficiente" não teve limiar definido antes da coleta.
2. **Problema de pesquisa e eixo experimental.** Responda "em que medida". O schema não trouxe ganho observável sobre o modo `free`, e a validação é necessária, mas insuficiente.
3. **Os 7 objetivos específicos:**

| Objetivo | Onde foi tratado | Situação |
|---|---|---|
| (i) modelo estruturado | Seção 3.2 | Atendido |
| (ii) integração do LLM | Seções 3.1 e 3.3 | Atendido |
| (iii) validação | Seção 3.4 | Atendido; sem reprovações, a capacidade de rejeitar não foi exercida no experimento |
| (iv) motor Playwright | Seção 3.5 | Atendido |
| (v) registro de execução | Seções 3.5 e 3.6 | Atendido |
| (vi) cenários | Seção 3.6 | Atendido |
| (vii) métricas | Seção 4 | **Parcial**: falta intervenção humana |

4. **Limitações e trabalhos futuros.**
   - Limitações: aplicação-alvo própria, um único modelo, 24,07% de perda por infraestrutura, confusão entre modo e dia, n reduzido por combinação.
   - Trabalhos futuros: validação contra o DOM real (promessa de `main.tex:1087`), margem de repetições, medição de esforço e de intervenção humana, comparação com refinamento iterativo.

**P1.10 Atribuição de APA, `main.tex:221-225`**

Confirmado: Fan et al. escrevem "*Ye et al. (2023) introduced the concept of APA*". Li o preprint de Ye et al., e o conceito está lá (LLMs assumindo construção e execução do workflow). Como a fonte foi lida, **recomendo citação direta, não apud**: apud serve para o que não foi consultado.

- Com citação direta, a contagem sobe para 16.
- Com apud, Ye não conta como lido e o total fica em 15.
- Ressalva: é preprint marcado como "*Work in progress*", sem journal-ref.

```latex
Esse deslocamento é descrito na literatura como a transição de Robotic Process
Automation para Agentic Process Automation (APA), conceito proposto por
\citeonline{ye2023} para designar o uso de agentes baseados em LLM na construção
e na execução de workflows, e retomado por \citeonline{fan2025} ao tratar da
orquestração de workflows por LLMs.
```

**P1.11 Campos do `.bib` que somem da lista final**

Conferi o `abntex2-alf.bst` do repositório oficial (ramo master):
- `doi` não é campo reconhecido.
- `howpublished` não entra em `@inproceedings`.
- `format.url` imprime `url` e `urlaccessdate`.

Consequências:
- `syed2020` e `kourani2024promoai` perdem o DOI.
- `fan2025`, `zhou2024` e `yao2023` perdem a URL, mas imprimem "Acesso em", o que fica sem sentido.

Solução: usar `url` + `urlaccessdate` em todas as entradas. Confirme compilando, pois a versão do Overleaf pode diferir.

### P2: corrigir na mesma rodada

| Local | Problema | Correção |
|---|---|---|
| `main.tex:377-378` POWL | Sua suspeita procede em parte. O artigo diz "*represents a subclass of Petri nets*", mas a sigla é *Partially Ordered Workflow Language*, estruturada em blocos e convertida em redes de Petri e BPMN (§4.1, §4.3) | "(como POWL, linguagem de modelagem parcialmente ordenada e estruturada em blocos, convertível em redes de Petri e BPMN, empregada pelo ProMoAI \cite{kourani2024promoai})" |
| `main.tex:374-380` | POWL não restringe por schema "no momento da geração": o LLM gera código Python, depois validado. "Exatamente a distinção" é forte demais | "distinção próxima da que separa [...]" |
| `main.tex:443-447` ReAct | Correto para tarefas de conhecimento. Em tarefas de decisão, os pensamentos são esparsos e o modelo decide quando gerá-los (§3) | Trocar "a cada iteração, o modelo gera um traço de raciocínio" por "o modelo intercala traços de raciocínio em linguagem natural com ações sobre o ambiente, cujas observações realimentam os passos seguintes" |
| `main.tex:500-505` | Inferência sem dado: nada mostra que workflows "sem validação estrutural" sejam frágeis, e o validador não trata essa fragilidade | Apresentar como hipótese; o AutoRPA resolve com lógica reavaliada em execução, não com validação prévia |
| `main.tex:465-476` | O paralelo com AutoRPA tem limite: no caso do jogo da velha, o código gerado usa `click_xpath()` | Trocar "Em ambos os casos, a aposta é a mesma" por uma formulação sobre preferir atributos semânticos, sem sugerir que AutoRPA proíba XPath |
| `main.tex:638` | O argumento "site de terceiros" não exclui o WebArena, que é auto-hospedado e reiniciável | Ver passo 4 da Seção 4 |
| `main.tex:1042-1053` e 1075-1078 | "Cumpriu integralmente" e "foi eficaz" não têm prova: com 100% nos dois modos, nada foi rejeitado | "não houve reprovações" |
| `main.tex:1062-1064` e 1126-1129 | "Mesmos dados de treinamento" e "distribuição de treinamento" são especulação | Modalizar ("uma explicação possível é...") |
| `main.tex:833-839` | Verbosidade do `free` "consistente" com tipos de erro: uma coisa não decorre da outra | Remover a última frase |
| `main.tex:207-208` | "Crescente relevância" conflita com a queda relatada por Průcha | Ver passo 2 da Seção 4 |
| `main.tex:129-156` e 165-191 | O resumo e o abstract não trazem resultados | Incluir 82 analisados e 100% / 19,51% / 19,51%; conferir o Manual e a NBR 6028 |
| `main.tex:1148` | "Previsível" vai além de Wewerka, que diz *deterministic* | Remover "e previsível" |

**Referências cruzadas:**

| Local | Atual | Correto |
|---|---|---|
| `main.tex:779` | "A seção 5.6" | "A Seção 4.5" |
| `main.tex:474` | "(Seção 3.3)" para seletores semânticos | "(Seção 3.2)" |
| `main.tex:365` | `buildSystemPrompt`, Seção 3.2 | A Seção 3.2 não descreve o prompt; descreva-o na 3.3 e aponte para lá |
| `main.tex:1087` | Promete tratar direção futura na Seção 6 | Ok, desde que o bloco 4 de P1.9 cubra isso |

As demais referências numéricas a seções conferem.

### P3: ajustes finos

- `main.tex:300` e 333: "BPM" designa *Management* e *Modeling*. Use "modelagem de processos" na segunda.
- `main.tex:288`: troque "(apud \citeonline{wewerka2020})" pela forma ABNT: IEEE (2017 apud WEWERKA; REICHERT, 2020).
- `main.tex:73` e 1210: data do documento e comentário TODO ainda são do modelo.
- O texto chama de "revisão sistemática" o que Bettencourt chama de revisão estruturada, com 41 estudos. "Revisão estruturada" é mais fiel.
- `bettencourt2026` é preprint sem revisão por pares e o texto o chama de "principal alicerce teórico" (`main.tex:350`). Apoie o trecho também em `kourani2024promoai`, ou avise o orientador.

### Auditoria das demais chaves

| Chave | Resultado |
|---|---|
| `wewerka2020` | Ok: 63 publicações, definições, IEEE 2017, Tabelas 3 e 4, critérios e benefícios. Existe publicação com **outro título**, *A Systematic Mapping Study and Classification Framework* (Enterprise Information Systems, 17(2), 2023). Conteúdo: NÃO VERIFICADO. Não troque sem ler |
| `syed2020` | Autores completos no Crossref. O resumo confirma "temas e desafios". A lista "seleção, desenvolvimento, manutenção, governança" (`main.tex:209`): **NÃO VERIFICADA em Syed**, texto completo não acessado |
| `bettencourt2026` | Citações conferidas no PDF: 41 estudos, representações intermediárias, Neuberger, reprodutibilidade. Só arXiv v1 (15/04/2026), sem journal-ref; nenhuma publicação encontrada até 05/11/2026 |
| `chen2026` | Conteúdo ok: 82–96%, 3 ambientes, reparo híbrido, jogo da velha. No WebArena o resultado foi "*on par*". **Publicado:** ICML 2026, PMLR 306, p. 14562–14588 |
| `microsoftcopilot2026` | Conteúdo ok. `ms.date` 18/09/2026 e `updated_at` 25/09/2026, posteriores ao acesso de 12/08. Proposta: reacessar e registrar a data real (conferi a página em **05 nov. 2026**) |
| `kourani2024promoai` | Autores, páginas e DOI ok. Laços de autocorreção e de *feedback* ok (§4.4, §4.5) |
| `fan2025` | Autores e ICLR 2025 ok. Corrigir atribuição (P1.10) |
| `yao2023` | Autores e ICLR 2023 ok. Nuance na tabela P2 |

### Auditoria do `.bib`

**Cruzamento:** as 9 chaves citadas existem no `.bib` (`syed2020` quebra de linha em `main.tex:210-211`). Há 3 entradas nunca citadas:

| Chave | Ação |
|---|---|
| `exemplo2024` | **Apagar**, é do modelo, junto com o comentário "Apague o exemplo" |
| `microsoftdesktop2026` | Citar (passo 5). O `ms.date` é 23/08/2026, com a mesma incoerência do acesso de 12/08 |
| `zhou2024` | Citar (passo 4). Metadados ok no PDF |

**Campos a corrigir:**

| Entrada | Problema |
|---|---|
| `syed2020` | `and others`: usar os 10 autores; `doi` não impresso |
| `chen2026` | Mudar para `@inproceedings` |
| `tam2024` | Falta DOI 10.18653/v1/2024.emnlp-industry.91. O site da ACL dá título ligeiramente diferente do PDF; mantenha o do PDF |
| `fan2025`, `zhou2024`, `yao2023` | `howpublished` ignorado: usar `url` e `urlaccessdate` |
| `wewerka2020`, `bettencourt2026`, Microsoft | Padronizar `url` e `urlaccessdate` |
| `kourani2024promoai` | `doi` não impresso: usar `url` |

Os blocos corrigidos estão no passo 8 da Seção 4.

## 4. Plano passo a passo para chegar a 15

| # | Chave | Destino | Total |
|---|---|---|---|
| 0 | 9 atuais | Já citadas | 9 |
| 1 | `ye2023` | Introdução, § 2 | 10 |
| 2 | `prucha2026` | Introdução, § 1 e § 2 | 11 |
| 3 | `skolik2026` | Seção 2.3, novo § | 12 |
| 4 | `zhou2024` | Seção 3.6, § 1 | 13 |
| 5 | `microsoftdesktop2026` | Introdução, § 2 | 14 |
| 6 | `garcia2026` | Seção 3.5, § 1 | 15 |
| 7 | `arshad2026` | Seção 2.1, § 2 | 16 |

Faça primeiro as correções de P1 e de `.bib`. Se o orientador rejeitar uma fonte, Arshad é a primeira a sair e a meta se mantém.

**Passo 1: `ye2023`.** Destino: Introdução, § 2, após "representações estruturadas" (`main.tex:221`). Função: dar a origem do conceito de APA.
- Rascunho: ver P1.10.
- Não afirmar: que APA é consenso ou que Ye validou o conceito em produção. É preprint, com demonstração de viabilidade.

**Passo 2: `prucha2026`.** Dois usos no mesmo artigo.

*Uso A.* Introdução, § 1, trocando "uma área de crescente relevância" (207-208). Função: atualizar o panorama, hoje apoiado em fontes de 2020.

```latex
A literatura aponta RPA como uma área consolidada: em análise de tópicos sobre
3.275 resumos indexados na Scopus, \citeonline{prucha2026} observam que as
publicações ultrapassaram 700 artigos por ano no pico e recuaram de forma notável
em 2024 e 2025. Ao mesmo tempo, identificam-se desafios relacionados à seleção de
processos, desenvolvimento, manutenção, governança e evolução das automações
\cite{wewerka2020, syed2020}.
```

*Uso B.* Introdução, § 2, após a definição de APA. Função: cautela sobre a tendência.

```latex
Trata-se, porém, de movimento recente: no mapeamento de \citeonline{prucha2026},
termos como \textit{agentic}, LLM e GPT não se isolaram como tópicos, e os autores
tratam a automação agêntica como hipótese externa ao modelo, não como conclusão
derivada dele.
```

- Não afirmar: que há evidência da ascensão dos LLMs em RPA; que RPA perdeu relevância; que a queda de 2025 é completa, pois a coleta parou em setembro.

**Passo 3: `skolik2026`.** Destino: Seção 2.3, novo parágrafo antes de "Em síntese" (`main.tex:507`). Função: mostrar a alternativa de agente executor e a dependência do modelo.

```latex
Uma alternativa à geração prévia de um artefato é manter o agente na execução.
\citeonline{skolik2026} propõem uma arquitetura modular em que um agente gera
regras de processo, descrições semiestruturadas em linguagem natural, e outro as
executa com ferramentas. Em 2.280 execuções de um processo real de
\textit{meter-to-cash}, com GPT-5.1, GPT-5.4 e Qwen3.5, a arquitetura não trouxe
vantagem decisiva em conclusão de tarefas com modelos mais capazes e dotados de
raciocínio; com o Qwen3.5, as regras derivadas de instruções humanas atingiram
48,4\%, contra 43,7\% do agente sem regras e 33,7\% das regras geradas de BPMN.
Trata-se de estrutura na instrução fornecida ao modelo, e não de restrição do
formato de sua saída, distinção relevante para o eixo experimental deste trabalho.
```

- Não afirmar: que contradiz Tam; que regras estruturadas sempre ajudam; que venceu um robô RPA em teste quantitativo; que 2.280 execuções incluem o robô.
- Se usar na Discussão, compare só a ideia, nunca as taxas com os 19,51%: processo, ferramentas e métrica são outros.

**Passo 4: `zhou2024`.** Destino: Seção 3.6, § 1, após "invalidar a comparação" (`main.tex:639`). Função: justificar a não adoção de benchmark público.

```latex
Ambientes públicos como o WebArena \cite{zhou2024} oferecem aplicações
auto-hospedadas e reiniciáveis, projetadas para avaliar agentes autônomos em
tarefas de longo horizonte. Optou-se por uma aplicação própria porque o objetivo
aqui não é medir um agente que observa a página a cada passo, mas comparar
workflows gerados previamente, o que exige controlar a interface, o gabarito de
aderência de cada cenário e a inclusão de um requisito deliberadamente não
representável.
```

- Confirme com o código que "gerados previamente, sem observar a página" descreve a plataforma; o `main.tex` não diz o que o LLM recebe.
- Não afirmar: que aplicação própria é mais reprodutível que o WebArena, ou que WebArena mudaria entre coletas.
- Não comparar 19,51% com os 14,41% do WebArena (GPT-4): tarefas e modelo diferem.

**Passo 5: `microsoftdesktop2026`.** Destino: Introdução, § 2 (`main.tex:229-232`). Função: cobrir fluxos de desktop, além dos de nuvem.

```latex
A aplicação industrial reforça a relevância do problema: o Microsoft Power
Automate disponibiliza Copilot para criar fluxos de nuvem a partir de linguagem
natural \cite{microsoftcopilot2026} e, em versão preliminar, fluxos de desktop
\cite{microsoftdesktop2026}.
```

- Não afirmar: disponibilidade geral (a criação por linguagem natural é *preview*), oferta no Brasil (a página lista apenas ambientes nos EUA para esse recurso), nem qualidade dos fluxos. A própria página descreve revisão do fluxo gerado no designer.
- A página é documentação de fornecedor e de pré-lançamento, sujeita a mudança.

**Passo 6: `garcia2026`.** Li o PDF completo. Tem uso real, mas limitado. Destino: Seção 3.5, após a primeira frase (`main.tex:621`). Função: situar a escolha do Playwright.

```latex
A escolha acompanha o cenário descrito por \citeonline{garcia2026}: em
levantamento com 88 profissionais que utilizam Selenium, a fragilidade dos scripts
figurou entre os desafios mais relatados, e o Playwright foi a alternativa mais
destacada, associada a recursos nativos como espera automática.
```

- Não afirmar: que Playwright foi medido como superior (é percepção de usuários de Selenium, n = 88); que a pesquisa apoia seletores semânticos.
- **Atenção:** a pesquisa aponta o contrário do que se esperaria: id (3,86) e XPath (3,81) lideram, e localizadores por ARIA são raros. Não a use para justificar a proibição de CSS/XPath; o máximo é citar atributos como `data-testid`, destacados pelos respondentes.
- O artigo registra uma desvantagem: Playwright usa builds modificadas de navegadores.

**Passo 7: `arshad2026`.** Uso real, porém periférico. Destino: Seção 2.1, § 2, após a distinção com automação inteligente (`main.tex:299`). Função: contexto empresarial de RPA + IA.

```latex
Na prática empresarial, as duas tecnologias também são implementadas em conjunto:
em dois levantamentos com grandes empresas, anteriores à difusão da IA generativa
(1.219 respostas válidas em 24 países e 1.089 executivos em 14 países),
\citeonline{arshad2026} associam a implementação conjunta a crescimento adicional
de receita, mas não a redução adicional de custos.
```

- Não afirmar: nada sobre LLMs ou geração de workflows; causalidade; que o resultado vale para IA generativa.

**Parágrafo para a Discussão 5.1 (sem fonte nova).** `tam2024` só aparece na Seção 2.2, embora seja declarado a "motivação teórica mais direta", e a Seção 5 não retorna a ele. Inserir ao fim de 5.1:

```latex
Esse resultado dialoga com \citeonline{tam2024}, mas não o replica. Os autores
compararam níveis de restrição em tarefas de raciocínio e de classificação com
saídas simples, ao passo que aqui a saída é um workflow complexo e ambos os modos
produzem JSON: o modo \texttt{free} corresponde a uma instrução textual de
formatação, e não a uma resposta em linguagem natural. A pequena diferença
observada não indica efeito do \textit{schema}, e os dados deste trabalho não
permitem afirmar nem refutar, para a geração de workflows, a degradação relatada
naquele estudo.
```

**Passo 8: entradas `.bib`.** Não testadas por falta de LaTeX. Usei escapes TeX nos sobrenomes porque o BibTeX não converte para maiúsculas caracteres UTF-8 multibyte, o que geraria "GARCíA". Ajuste `urlaccessdate` para a data em que você acessar. Em artigos, o número vai em `note`, pois `pages` imprimiria "p. 102748"; confira o resultado.

```bibtex
@article{skolik2026,
  author        = {Skolik, Alexander and Kaltenpoth, Sascha and Beverungen, Daniel and M{\"u}ller, Oliver},
  title         = {A modular large language model agent architecture for adaptive and autonomous process-aware execution},
  journal       = {Information Systems},
  volume        = {141},
  year          = {2026},
  note          = {Art. 102748},
  url           = {https://doi.org/10.1016/j.is.2026.102748},
  urlaccessdate = {05 nov. 2026}
}

@article{prucha2026,
  author        = {Pr{\r{u}}cha, Petr and Mart{\'\i}nez-Rojas, Antonio and Fal{\'a}t, Luk{\'a}{\v{s}} and Madz{\'\i}k, Peter},
  title         = {Where is the automation discourse heading? Exploring evolution and trends of RPA research through topic modeling},
  journal       = {Array},
  volume        = {30},
  year          = {2026},
  note          = {Art. 100777},
  url           = {https://doi.org/10.1016/j.array.2026.100777},
  urlaccessdate = {05 nov. 2026}
}

@article{arshad2026,
  author        = {Arshad, Farah M. and Anderson, Shannon W. and Dekker, Henri and Aguilar, Omar},
  title         = {Making business processes intelligent: Complementarities of combining robotic process automation and AI technologies},
  journal       = {International Journal of Information Management},
  volume        = {91},
  year          = {2026},
  note          = {Art. 103097},
  url           = {https://doi.org/10.1016/j.ijinfomgt.2026.103097},
  urlaccessdate = {05 nov. 2026}
}

@article{garcia2026,
  author        = {Garc{\'\i}a, Boni and Ricca, Filippo and Leotta, Maurizio and Munoz-Organero, Mario},
  title         = {Test automation with {Selenium}: A survey},
  journal       = {Information and Software Technology},
  volume        = {194},
  year          = {2026},
  note          = {Art. 108077},
  url           = {https://doi.org/10.1016/j.infsof.2026.108077},
  urlaccessdate = {05 nov. 2026}
}

@misc{ye2023,
  author        = {Ye, Yining and Cong, Xin and Tian, Shizuo and Cao, Jiannan and Wang, Hao and Qin, Yujia and Lu, Yaxi and Yu, Heyang and Wang, Huadong and Lin, Yankai and Liu, Zhiyuan and Sun, Maosong},
  title         = {{ProAgent}: From Robotic Process Automation to Agentic Process Automation},
  year          = {2023},
  howpublished  = {Preprint arXiv:2311.10751},
  url           = {https://arxiv.org/abs/2311.10751},
  urlaccessdate = {05 nov. 2026}
}

@inproceedings{zhou2024,
  author        = {Zhou, Shuyan and Xu, Frank F. and Zhu, Hao and Zhou, Xuhui and Lo, Robert and Sridhar, Abishek and Cheng, Xianyi and Ou, Tianyue and Bisk, Yonatan and Fried, Daniel and Alon, Uri and Neubig, Graham},
  title         = {{WebArena}: A Realistic Web Environment for Building Autonomous Agents},
  booktitle     = {International Conference on Learning Representations (ICLR 2024)},
  year          = {2024},
  url           = {https://arxiv.org/abs/2307.13854},
  urlaccessdate = {05 nov. 2026}
}

@misc{microsoftdesktop2026,
  author        = {{Microsoft}},
  title         = {Get started with {Copilot} in {Power Automate} for desktop},
  year          = {2026},
  howpublished  = {Microsoft Learn},
  url           = {https://learn.microsoft.com/en-us/power-automate/desktop-flows/copilot-in-power-automate-for-desktop},
  urlaccessdate = {05 nov. 2026}
}
```

Correções nas entradas existentes:

```bibtex
@article{syed2020,
  author        = {Syed, Rehan and Suriadi, Suriadi and Adams, Michael and Bandara, Wasana and Leemans, Sander J. J. and Ouyang, Chun and ter Hofstede, Arthur H. M. and van de Weerd, Inge and Wynn, Moe Thandar and Reijers, Hajo A.},
  title         = {Robotic Process Automation: Contemporary themes and challenges},
  journal       = {Computers in Industry},
  volume        = {115},
  year          = {2020},
  note          = {Art. 103162},
  url           = {https://doi.org/10.1016/j.compind.2019.103162},
  urlaccessdate = {05 nov. 2026}
}

@inproceedings{chen2026,
  author        = {Chen, Minghao and Hu, Xinyi and Yu, Zhou and Yin, Yufei},
  title         = {{AutoRPA}: Efficient GUI Automation through LLM-Driven Code Synthesis from Interactions},
  booktitle     = {Proceedings of the 43rd International Conference on Machine Learning},
  series        = {Proceedings of Machine Learning Research},
  volume        = {306},
  pages         = {14562--14588},
  address       = {Seoul},
  publisher     = {PMLR},
  year          = {2026},
  url           = {https://proceedings.mlr.press/v306/chen26ar.html},
  urlaccessdate = {05 nov. 2026}
}
```

| Entrada | Trocar por |
|---|---|
| `microsoftcopilot2026` | `howpublished = {Microsoft Learn}`, `url` da página, `urlaccessdate` da data real |
| `wewerka2020`, `bettencourt2026` | `howpublished = {Preprint arXiv:...}`, `url`, `urlaccessdate` |
| `fan2025`, `yao2023` | Remover `howpublished` e `note`; usar `url` e `urlaccessdate` |
| `tam2024` | Acrescentar `url = {https://doi.org/10.18653/v1/2024.emnlp-industry.91}` e `urlaccessdate` |
| `kourani2024promoai` | Trocar `doi` por `url = {https://doi.org/10.24963/ijcai.2024/1014}` e `urlaccessdate` |

**Candidatas de reserva (não são necessárias agora; todas NÃO VERIFICADAS quanto ao uso, pois não foram lidas):**

| Candidata | Uso possível | Como verificar |
|---|---|---|
| Kourani; van Zelst. POWL (BPM 2023), DOI 10.1007/978-3-031-41620-0_6 | Fonte primária de POWL | Ler o artigo; conferir no Crossref |
| Kourani et al., *Evaluating Large Language Models on Business Process Modeling*, arXiv:2412.00023 | Reforçar ou reduzir a dependência de Bettencourt | Ler o preprint e procurar versão publicada |
| Neuberger et al. (2025) | Trocar o apud da estrutura de prompt por citação direta | Localizar a referência em Bettencourt e ler |

## 5. Checklist final antes de enviar ao orientador

**Fontes**
- [ ] Abri cada fonte nova e conferi números e citações com o original.
- [ ] Preenchi a versão do Gemini usada na Seção 3 e na ressalva sobre Tam.
- [ ] Reacessei as páginas da Microsoft e registrei a data real.
- [ ] Li Syed et al. para confirmar a lista de desafios, ou ajustei a frase.
- [ ] Decidi citar Ye diretamente (16) ou por apud (15).
- [ ] Nenhuma frase apresenta Průcha como evidência da ascensão dos LLMs.
- [ ] Nenhuma frase usa Arshad para falar de LLMs ou Skolik como contraponto a Tam.
- [ ] Nenhuma frase compara 19,51% com taxas de WebArena, Skolik ou AutoRPA.

**Texto**
- [ ] Reescrevi o trecho sobre Tam e o parágrafo de síntese da Seção 2.3.
- [ ] Corrigi "os mesmos 16 ensaios".
- [ ] Resolvi o cenário não representável (Seção 3.6 ou recálculo das tabelas).
- [ ] Tratei intervenção humana e esforço, ou registrei como limitações.
- [ ] Harmonizei hipótese, "expectativa inicial" e Discussão.
- [ ] Removi "exclusivamente" e registrei a confusão entre modo e dia.
- [ ] Revisei a linguagem de superioridade do modo `free`.
- [ ] Corrigi as referências cruzadas (5.6 → 4.5; 3.3 → 3.2) e `buildSystemPrompt`.
- [ ] Escrevi as Considerações finais sem novas citações.
- [ ] Atualizei resumo e abstract com os resultados.
- [ ] Removi o texto-modelo, os TODOs e `exemplo2024`.

**Compilação**
- [ ] Compilei no Overleaf (pdfLaTeX, BibTeX, pdfLaTeX duas vezes), sem chave indefinida.
- [ ] Conferi no PDF: URLs e datas de acesso visíveis, nomes acentuados corretos em maiúsculas (GARCÍA, MÜLLER, PRŮCHA), "Art." bem posicionado.
- [ ] Contei as referências citadas: pelo menos 15, e a lista bate com os `\cite` (exigência do Manual: citações e referências nos dois sentidos).

**Fontes web consultadas:** [Crossref](https://api.crossref.org/works/10.1016/j.is.2026.102748) (e equivalentes por DOI), [ACL Anthology](https://aclanthology.org/2024.emnlp-industry.91/), [PMLR](https://proceedings.mlr.press/v306/chen26ar.html), [arXiv 2604.14034](https://arxiv.org/abs/2604.14034), [arXiv 2605.21082](https://arxiv.org/abs/2605.21082), [arXiv 2311.10751](https://arxiv.org/abs/2311.10751), [Copilot em fluxos de nuvem](https://learn.microsoft.com/en-us/power-automate/create-cloud-flow-using-copilot), [Copilot no desktop](https://learn.microsoft.com/en-us/power-automate/desktop-flows/copilot-in-power-automate-for-desktop), [abntex2-alf.bst](https://raw.githubusercontent.com/abntex/abntex2/master/bibtex/bst/abntex2/abntex2-alf.bst).
