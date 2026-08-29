# Análise — Sergio Hideo Murakami (`sergiohmurakami`)

**Projeto:** Chatbot de Atendimento — Classificador de Intenção para Consultório de Oftalmologia
**Repositório:** [sergiohmurakami/Chatbot-Oftalmologia](https://github.com/sergiohmurakami/Chatbot-Oftalmologia)
**Arquivos analisados:** `04b-chatbot-oftalmologia-classificador-intencao.ipynb`, `template2_plano_projeto_chatbot_oftalmologia.pdf`, `apresentacao_chatbot_oftalmologia.pptx`

---

## 1. Abertura

Sergio, parabéns por concluir o projeto! Como Analista de Operações na Pragma, faz todo sentido você ter escolhido um problema de triagem e priorização de fila de atendimento — é exatamente o tipo de gargalo operacional que você provavelmente reconhece no dia a dia: poucos recursos humanos, muitas mensagens, e a necessidade de decidir o que trata primeiro. O cuidado de discutir explicitamente a regra de negócio "urgência sempre vence" e de validar isso com múltiplas seeds mostra que você já pensa como quem vai sustentar esse sistema em produção, não só como quem quer fazer o modelo rodar uma vez.

## 2. Resumo do projeto

O projeto classifica mensagens de pacientes de uma clínica de oftalmologia em quatro intenções (`agendamento`, `duvida_institucional`, `urgencia`, `outro`) para acionar o fluxo correto do chatbot — incluindo escalonamento imediato de sintomas graves. Compara um baseline de regra por dicionário de palavras-chave com uma rede neural (`MLPClassifier` do scikit-learn) treinada sobre representação `TfidfVectorizer`, usando acurácia geral e, principalmente, o recall da classe `urgencia` como métricas de decisão, e valida a comparação com 3 seeds diferentes.

## 3. Nota por critério

### Critérios de negócio (peso maior)

**1. Aderência ao negócio — 6,7/10**
1.1. Métrica de sucesso nomeada como receita/custo: **3** — o PDF (seção 1) define "redução de 30% no tempo médio de resposta a urgências" e "redução de 40% no volume de mensagens repetitivas tratadas manualmente pela recepção", que são proxies operacionais de custo (tempo de recepção), mas nunca nomeados literalmente como custo ou R$.
1.2. Métrica quantificada: **5** — os três números (30%, 40%, 100% de recall em `urgencia`) estão explícitos na seção 1 do PDF e repetidos no slide 3 do pptx.
1.3. Conexão entre métrica técnica e impacto de negócio: **3** — a seção 6 do PDF conecta o recall de `urgencia` a "risco à saúde do paciente" (impacto qualitativo forte), mas nunca traduz o ganho de acurácia/recall em número de mensagens, horas de recepção economizadas ou R$.

**2. Viabilidade econômica (ROI) — 1,25/10**
2.1. Custo de construção estimado: **1** — ausente em PDF e notebook; nenhuma menção a custo de coleta de dados reais, anotação ou treinamento.
2.2. Custo de sustentação estimado: **1** — a seção 7 do PDF (MLOps) descreve monitoramento de data drift/concept drift e retraining periódico, mas sem qualquer número de custo associado.
2.3. Retorno esperado com número: **3** — os 30%/40% são quantificados, mas nunca convertidos em R$, horas de recepção ou FTE economizado.
2.4. Comparação custo vs. retorno: **1** — nenhuma comparação, nenhum payback, nenhum breakeven em nenhum dos três materiais.

### Critérios técnicos (peso menor)

**3. Necessidade real de IA — 10/10**
3.1. Discute alternativa de automação/regra determinística: **5** — o notebook (célula 2, "Por que uma rede neural ajuda aqui") e o PDF (seção 4, "Justificativa") discutem explicitamente por que uma regra de palavras-chave é insuficiente (não captura combinações como "não" + "vejo", exige manutenção manual, e palavras como "horario" confundem classes diferentes) — e essa alternativa é de fato implementada e comparada, não só mencionada.

**4. ML tradicional vs. Redes Neurais — 7,5/10**
4.1. Compara explicitamente contra ML tradicional: **3** — `LogisticRegression` e `XGBoost` são citados no PDF (seção 4) como "candidatos adicionais para iteração futura", mas não implementados nem no notebook nem no plano; o baseline de fato executado é uma regra por dicionário, não um modelo de ML tradicional treinado.
4.2. Baseline simples de fato executado e comparado: **5** — `classificar_por_regra` (célula 11) é executado no mesmo `X_test`/`y_test` da rede neural e comparado célula a célula (células 15-16).

**5. Aderência ao conteúdo do curso — 5,0/10**
5.1. Nomeia arquitetura vista em aula: **5** — `MLPClassifier` com ReLU, uma camada oculta de 32 neurônios (célula 13; Aula 2/3).
5.2. Arquitetura adequada ao tipo de dado: **3** — MLP sobre TF-IDF é uma escolha clássica válida para classificação de texto curto, mas não é a mais adequada dentre as vistas no curso para dado textual (ver item 5.3).
5.3. Se o problema é de texto, usa embeddings ou atenção: **1** — o projeto usa exclusivamente `TfidfVectorizer` (bag-of-words ponderado), sem qualquer embedding (Word2Vec/GloVe/FastText/BERT, Aula 5) ou mecanismo de atenção/Transformer (Aula 6), apesar de ser um problema de classificação de texto em português com ambiguidade lexical explicitamente discutida (célula 2).

**6. Aderência ao template de projeto — 8,75/10**
6.1. Cobre os 7 blocos do `templates_projetos_ia.md`: **5** — o PDF cobre integralmente as 7 seções (Visão Geral, Coleta e Preparação, Estratégia de Bases, Seleção de Algoritmos, Treinamento e Otimização, Testes/Validação/Métricas, MLOps), incluindo uma nota de conformidade LGPD na seção 2 que vai além do mínimo exigido.
6.2. Profundidade do bloco 7 (MLOps): **4** — a seção 7 do PDF nomeia concretamente o que monitorar (Data Drift no vocabulário das mensagens, Concept Drift na relação texto-intenção, revisão periódica das mensagens de baixa confiança/"outro") e até define um gatilho automático ("alerta automático caso a taxa de mensagens escaladas para humano varie de forma anômala"), mas não define uma cadência numérica de monitoramento/retreino nem um limiar quantitativo para o que conta como variação "anômala" — falta transformar o gatilho qualitativo em critério acionável.

**7. Correção técnica — 8,75/10**
7.1. Código executa sem erro: **5** — todas as 10 células de código têm `execution_count` sequencial (1→10), sem saídas de erro.
7.2. Split antes de pré-processamento: **3** — formalmente correto (`vectorizer.fit_transform(X_train)` na célula 13, `transform` só no teste, célula 13), mas a geração do corpus (célula 7) sorteia 100 frases por classe **com reposição** a partir de apenas 12 a 15 frases-base por classe, combinadas com 6 prefixos × 8 sufixos. Isso significa que o mesmo pequeno conjunto de frases-base aparece, com variação apenas de saudação/complemento, tanto no treino quanto no teste — uma forma de vazamento por quase-duplicidade que o `fit`/`transform` correto não evita.
7.3. Métrica adequada à distribuição: **5** — classes perfeitamente balanceadas (25/25/25/25 no teste) e uso de `classification_report`/recall por classe, priorizando `urgencia` como determina a regra de negócio (célula 15).
7.4. Baseline avaliado no mesmo split: **5** — baseline e MLP avaliados sobre `X_test`/`y_test` idênticos (células 11 e 13).

**8. Qualidade do código — 9,2/10**
8.1. Seeds fixadas: **5** — `RANDOM_STATE = 42`, `random.seed`, `np.random.seed` (célula 5), reaplicadas por seed na validação (célula 18).
8.2. Dependências declaradas: **5** — célula `%pip install` explícita (célula 4).
8.3. Organização em funções/seções: **4** — bem seccionado com markdown numerado e funções reutilizáveis (`normalizar`, `classificar_por_regra`, `gerar_variacoes`), mas o laço de validação por seed (célula 18) reimplementa o pipeline inline em vez de reaproveitar funções, gerando alguma duplicação de código.

**9. Honestidade dos resultados — 10/10**
9.1. Múltiplas seeds/execuções: **5** — célula 18 repete geração de split, baseline e MLP para 3 seeds (42, 7, 123) e a célula 19 reporta média e desvio-padrão de acurácia e de recall de `urgencia` — indo além do mínimo pedido pela rubrica.
9.2. Seção de limitações presente: **5** — célula 1 ("Limitações deste notebook") e célula 20 ("Veredito honesto") são explícitas: reconhecem que o corpus é 100% simulado, que a acurácia geral não é a métrica certa, e que os números "não são uma estimativa de desempenho em produção com dados reais".

## 4. Pontos fortes

- **9.1 Múltiplas seeds/execuções** (5/5): validação de robustez feita de verdade, não só mencionada — 3 seeds (42, 7, 123), com tabela de média ± desvio-padrão de acurácia e do recall de `urgencia` (células 18-19); pouquíssimos trabalhos da turma chegam a esse nível de rigor.
- **3.1 Discute alternativa de automação/regra determinística** (5/5): a necessidade de IA é genuinamente justificada — o baseline de regra por palavras-chave é implementado, executado e comparado no mesmo split, não apenas citado como hipótese descartada (células 11, 15, 16).
- **6.1 Cobertura dos 7 blocos do template** (5/5): o plano de projeto (PDF) cobre os 7 blocos com profundidade, incluindo uma nota de conformidade LGPD para dados de saúde (seção 2) — cuidado raro e relevante para o domínio clínico do problema.
- **9.2 Seção de limitações presente** (5/5): as seções "Limitações deste notebook" (célula 1) e "Veredito honesto" (célula 20) reconhecem abertamente que os resultados são de um corpus fictício e não devem ser lidos como desempenho esperado em produção.

## 5. Pontos de melhoria

- **2.4 Comparação custo vs. retorno** (1/5): nenhum payback ou ROI calculado em nenhum dos três materiais — é o sub-item de maior peso na rubrica (critério de negócio) e o que mais penaliza a nota final.
- **2.1/2.2 Custo de construção e sustentação** (1/5): nenhuma estimativa de custo de dados, treinamento, infraestrutura ou manutenção do modelo — a seção 7 do PDF (MLOps) descreve o que monitorar, mas nunca o custo de fazê-lo.
- **7.2 Split antes de pré-processamento (quase-duplicidade)** (3/5): o recall de "urgência" de 100% (desvio-padrão zero) da rede neural em todas as 3 seeds (célula 19) — com a acurácia geral também muito alta, 99,67% (desvio-padrão de 0,58%) — é suspeito: o corpus é gerado a partir de só 12-15 frases-base por classe (célula 7), então treino e teste compartilham essencialmente as mesmas frases-núcleo com variação só de saudação/complemento; o modelo pode estar memorizando um vocabulário pequeno, não generalizando.
- **5.3 Uso de embeddings/atenção para problema de texto** (1/5): o projeto fica só em TF-IDF (contagem ponderada de palavras) + MLP, apesar do próprio notebook (célula 2) discutir explicitamente a limitação de "contagem de palavras" para capturar combinações semânticas — exatamente o problema que embeddings (Aula 5) e atenção/Transformers (Aula 6) resolvem melhor.

## 6. Nota final

**6,2 / 10** — Tecnicamente é um dos trabalhos mais maduros da turma em rigor metodológico (baseline real, multi-seed genuína, template completo, LGPD), mas a nota é puxada para baixo pela ausência total de viabilidade econômica (nenhum custo, nenhum retorno em R$, nenhum ROI) e por um resultado "perfeito demais" (recall de "urgência" de 100%, desvio-padrão zero, nas 3 seeds; acurácia geral de 99,67%) cuja causa mais provável — quase-duplicidade entre frases de treino e teste geradas por template — não foi investigada. Vale registrar que, embora a rubrica nomeie os critérios de negócio como "peso maior", a média simples dos dois blocos (negócio ≈ 3,98/10; técnico ≈ 8,46/10) já resulta em ≈ 6,22/10 — praticamente a nota final aqui reportada —, o que indica uma ponderação de fato próxima de 50/50 entre os blocos: apesar do critério de ROI ter ficado quase no piso (1,25/10), a nota final não caiu proporcionalmente porque a média técnica, muito alta, compensou.

**Nível de maturidade: PoC/protótipo.** A seção 7 do plano já nomeia data drift, concept drift e um gatilho automático por variação anômala na taxa de escalação — mais concreto que a maioria da turma —, mas sem qualquer estimativa de custo de construção/sustentação (2.1/2.2) nem uma cadência numérica de monitoramento/retreino (6.2), ainda falta base para decidir entrada em produção. O passo seguinte é formalizar um piloto controlado com orçamento e critérios de monitoramento explícitos, não produção direta.

## 7. Task list para evoluir o trabalho

**1. Aderência ao negócio**
- [ ] **1.1 Métrica de sucesso nomeada como receita/custo (3/5):** o Bloco B é direto — "Qual métrica de negócio define sucesso? Não acurácia técnica — receita, custo evitado, tempo economizado, risco reduzido." Seus 30%/40% de redução já são proxies de custo evitado (tempo de recepção), mas ainda precisam virar número financeiro: estime `custo_evitado = horas de recepção economizadas × custo/hora da equipe` a partir do 40% de redução de mensagens repetitivas. O notebook `03-previsao-demanda.ipynb` (célula 23) segue a mesma lógica — "a métrica MAE deve sempre ser traduzida em impacto financeiro... antes de decidir qual modelo colocar em produção." — ver seção 1 do PDF.
- [ ] **1.3 Conexão entre métrica técnica e impacto de negócio (3/5):** o Bloco D chama isso de traduzir "o resultado estatístico em dinheiro ou eficiência operacional". Sua seção 6 do PDF já conecta o recall de `urgencia` a "risco à saúde do paciente", mas fica no qualitativo. Um caminho concreto, como em `01-deteccao-fraude.ipynb` (célula 21): pondere o custo assimétrico de errar — aqui, um falso negativo em `urgencia` é uma mensagem de risco de saúde não escalada (custo alto, inclusive reputacional/de responsabilidade), e um falso positivo é uma escalada desnecessária (custo de tempo da equipe clínica). — ver seção 6 do PDF e célula 15 do notebook.

**2. Viabilidade econômica (ROI)**
- [ ] **2.1 Custo de construção (1/5):** o Bloco C trata isso como "custo computacional — treino e inferência têm custo, meça contra o orçamento disponível" e fala em "tempo de treinamento". Para o `MLPClassifier` (célula 13), estime custo de coleta/anonimização de conversas reais (a própria seção 2 do PDF já prevê essa etapa por LGPD), tempo de treino e custo de integrar o classificador à API do WhatsApp/site. — ver seção 2 e 4 do PDF.
- [ ] **2.2 Custo de sustentação (1/5):** o Bloco B contrasta automação com IA — "atualiza-se a regra manualmente" vs. "retreina-se o modelo periodicamente" — esse é o custo recorrente que falta estimar: a seção 7 do PDF já descreve o quê monitorar (data/concept drift, taxa de escalação), mas não estima o custo de rodar esse monitoramento nem de retreinar o modelo periodicamente. — ver seção 7 do PDF (MLOps).
- [ ] **2.3 Retorno esperado com número (3/5):** o Bloco D recomenda usar placeholders (`[Inserir % de economia]`) quando não há o dado exato — em vez de deixar os "30% de redução no tempo de resposta" e "40% de mensagens repetitivas" sem conversão, formalize como `[Inserir custo/hora da recepção] × horas economizadas/mês`, explicitando a suposição. — ver seção 1 do PDF.
- [ ] **2.4 Comparação custo vs. retorno (1/5):** o Bloco C fecha o raciocínio de seleção de algoritmo com "um modelo mais complexo só se justifica se o ganho superar o custo". Depois de estimar 2.1/2.2 (custo) e 2.3 (retorno), o passo final é `ROI = (retorno - custo) / custo` ou um payback em meses — o curso não formaliza uma fórmula específica de ROI/payback, mas a régua "o ganho supera o custo?" já basta para justificar (ou não) o MLP frente à regra de palavras-chave e frente a um modelo de ML tradicional. — ausente em todo o material.

**4. ML tradicional vs. Redes Neurais**
- [ ] **4.1 Compara explicitamente contra ML tradicional (3/5):** o Bloco C é explícito — "Sempre compare contra o baseline: uma métrica só tem significado ao lado da alternativa mais simples". Seu baseline de fato comparado é uma regra por dicionário (célula 11), não um modelo de ML tradicional — implemente ao menos `LogisticRegression` sobre os mesmos vetores TF-IDF (já citado no PDF, seção 4, como "candidato adicional para iteração futura") para isolar quanto do ganho é atribuível especificamente à rede neural, e não apenas ao fato de usar qualquer modelo estatístico em vez de uma regra fixa. — ver seção 4 do PDF (`LogisticRegression`, `XGBoost` como candidatos) e célula 13 do notebook.

**5. Aderência ao conteúdo do curso**
- [ ] **5.2 Arquitetura adequada ao tipo de dado (3/5):** MLP sobre TF-IDF é válido, mas não é a arquitetura mais adequada para texto entre as vistas no curso — ver o item 5.3 para o caminho concreto de evolução.
- [ ] **5.3 Uso de embeddings ou atenção para problema de texto (1/5):** a Aula 5 descreve exatamente a limitação do seu approach atual, ainda que falando de RNN/LSTM: "cada palavra virou um índice inteiro..., sem nenhuma noção de significado -- 'quiet' e 'peaceful' são tão diferentes para o modelo quanto 'quiet' e 'school'. Os embeddings resolvem isso representando cada palavra como um vetor denso de números, onde palavras com significado parecido ficam próximas no espaço vetorial." O TF-IDF que você usa (célula 13) é ainda mais limitado que essa comparação (é contagem pura, nem sequer um embedding aprendido) — e seu próprio notebook (célula 2) já identifica o sintoma certo ("não" + "vejo" não é capturado por contagem isolada). Troque o `TfidfVectorizer` por embeddings pré-treinados (Word2Vec/FastText, Aula 5) ou um encoder tipo BERT (Aula 6) e compare o recall de `urgencia` resultante. — ver célula 13 do notebook e Aula 5 ("Word Embeddings").

**6. Aderência ao template de projeto**
- [ ] **6.2 Profundidade do bloco 7/MLOps (4/5):** o Bloco C resume o ciclo de produção como "Deploy → Monitorar → Detectar drift → Retreinar" e explica que "o mundo muda depois que o modelo é treinado... isso é chamado de model drift — e é normal, não uma falha pontual". Sua seção 7 já nomeia bem o que monitorar e tem um gatilho de alerta automático — falta só quantificar: defina uma cadência (ex: revisão semanal da taxa de escalação) e um limiar numérico para "variação anômala" (ex: "retreinar se a taxa de mensagens escaladas para humano subir mais de X p.p. em relação à média das últimas 4 semanas"), transformando o gatilho qualitativo em critério acionável. — ver seção 7 do PDF (MLOps).

**7. Correção técnica**
- [ ] **7.2 Split antes de pré-processamento / vazamento por quase-duplicidade (3/5):** o Bloco C define vazamento de forma ampla — "quando informação do conjunto de teste 'vaza' para o treino — direta ou indiretamente — o modelo parece ótimo no teste e falha na produção". O `fit`/`transform` da célula 13 está correto no sentido estrito, mas a geração do corpus por poucas frases-base + prefixos/sufixos (célula 7) é uma forma indireta de vazamento: o mesmo núcleo de frases aparece, com pequena variação, em treino e teste. Gere um conjunto de teste com frases-base novas (não usadas para treinar) ou faça o split por frase-base em vez de por exemplo individual, e veja se o recall de 100% em `urgencia` se sustenta. — ver célula 7 (`frases_*_base`) e célula 18 do notebook.

**8. Qualidade do código**
- [ ] **8.3 Organização em funções/seções (4/5):** isso não é conteúdo do curso (é boa prática geral de engenharia de software, não de IA de negócio), mas vale como dica prática: o laço de validação por seed (célula 18) reimplementa o pipeline de split/vetorização/treino inline em vez de reaproveitar as funções já definidas (`normalizar`, `classificar_por_regra`), gerando duplicação — extrair esse laço em uma função facilitaria testar novas arquiteturas ou datasets depois.

## 8. Tópicos para o aluno revisar

- **Embeddings e representação de texto** (Aula 5 — Da Estatística aos Embeddings) — motivado por `04b-chatbot-oftalmologia-classificador-intencao.ipynb` (célula 2, célula 13): o notebook usa só TF-IDF (contagem ponderada de palavras) mesmo discutindo explicitamente a limitação de "contagem simples" para capturar combinações semânticas — exatamente o problema que Word2Vec/GloVe/FastText/BERT foram desenhados para resolver.
- **Vazamento de dados por quase-duplicidade** (Bloco C — Design de Projetos de IA / seção "Prevenção de Vazamento" do template) — motivado pela célula 7 do notebook: a geração do corpus por combinação de poucas frases-base com prefixos/sufixos faz com que o split treino/teste, embora tecnicamente correto no `fit`/`transform`, não garanta independência real entre as amostras — vale revisitar por que "vazamento" vai além da ordem de `fit_transform`.
- **ROI e viabilidade econômica de projetos de IA** (Bloco C / `templates_projetos_ia.md`, seção MLOps) — motivado pela ausência de qualquer estimativa de custo no PDF e no pptx (slide 3 só traz métricas operacionais em %): o template pede explicitamente custo de dados/treino/infra vs. retorno, e essa parte não aparece em nenhum dos três materiais.
- **Comparação justa entre baseline e modelo avançado** (Bloco C — Design de Projetos de IA) — motivado pela seção 4 do PDF: `LogisticRegression`/`XGBoost` foram citados mas não implementados; revisar por que o template pede um baseline "de ML tradicional", não apenas uma regra determinística, para isolar corretamente o ganho atribuível à rede neural.
