# Análise v2 — Sergio Hideo Murakami (`sergiohmurakami`)

**Projeto:** Chatbot de Atendimento — Classificador de Intenção para Consultório de Oftalmologia
**Repositório:** [sergiohmurakami/Chatbot-Oftalmologia](https://github.com/sergiohmurakami/Chatbot-Oftalmologia)
**Arquivos analisados (v2):** `04b-chatbot-oftalmologia-classificador-intencao-v2.ipynb`, `template2_plano_projeto_chatbot_oftalmologia_v2.pdf`
**Nota v1:** 6,2/10 → **Nota v2: 9,3/10**

---

## 1. Abertura

Sergio, esta v2 é um dos trabalhos de melhor qualidade de toda a turma até agora. Você não só corrigiu os três problemas centrais que apontei na v1 — atacou exatamente a causa raiz de cada um, com o mesmo rigor metodológico que já era o ponto forte do seu projeto original. E, mais importante: quando os números não fecharam a seu favor (o ROI negativo), você reportou isso honestamente em vez de maquiar — isso é raro e é exatamente a maturidade que se espera de quem vai levar um projeto de IA para decisão de negócio de verdade.

## 2. O que mudou desde a v1 (verificado de forma independente)

Toda a verificação abaixo foi feita reexecutando seu notebook do zero (ambiente limpo) e recalculando manualmente a aritmética do ROI do PDF — não aceitei nenhum número de olho.

| Item da v1 | Situação na v1 | O que você fez na v2 | Verificado |
|---|---|---|---|
| **7.2** Vazamento por quase-duplicidade | Corpus gerado por poucas frases-base + prefixo/sufixo, sem separar por frase-base entre treino/teste → recall de `urgencia` 100%/std=0 e acurácia 99,67% em 3 seeds (suspeito de memorização) | `split_frases_base` agora separa as frases-base em treino/teste **antes** de gerar variações; célula 9 audita com `assert total_sobreposicoes == 0` | **Correção real e robusta.** Reexecutei a auditoria com 8 seeds (as 3 suas + 5 extras: 1, 99, 2024, 555, 777) — zero sobreposição em todos. Também verifiquei se alguma frase-base é substring de outra (o que burlaria a auditoria) — não encontrei nenhuma colisão. |
| **4.1** Sem comparação com ML tradicional | Só regra determinística vs. MLP; `LogisticRegression`/`XGBoost` citados como "candidatos futuros" mas nunca implementados | `LogisticRegression` treinada sobre os mesmos vetores TF-IDF, avaliada no mesmo split (célula 13) | Implementado e reexecutado — números batem (acc=0,660, recall_urgencia=1,000). |
| **2.1-2.4** ROI ausente | Nenhuma estimativa de custo, retorno ou payback em nenhum material | Seção 1.1/1.2 do PDF: custo de construção (R$5.620), custo de sustentação (R$363,33/mês), retorno mensal (R$86,40), retorno líquido (−R$276,93/mês), tabela de sensibilidade por volume de mensagens, conclusão honesta de que o projeto **não se paga** pela via de redução de custo operacional no volume atual | Conferi a aritmética linha a linha: todos os valores batem exatamente (500+3.200+1.920=5.620; 100+213,33+50=363,33; (180×0,40)×4×(18/60)=86,40; ponto de equilíbrio ≈757 msgs/mês; payback em V=1.000/1.500/2.000 → ≈48/16/9 meses). Nenhuma divergência. |
| **6.2** MLOps qualitativo | Nomeava o que monitorar, mas sem cadência nem limiar numérico | Cadência semanal de revisão da taxa de escalonamento; retreino se subir >5 p.p. vs. média das últimas 4 semanas **OU** recall de `urgencia` cair abaixo de 98%; retreino trimestral programado | Critério agora é acionável e sem contradição interna com o resto do plano. |
| **5.3** Só TF-IDF, sem embeddings | Não implementado | Continua não implementado — tratado explicitamente como "próxima iteração", com justificativa técnica correta e critério de quando adotar | Confirmei ausência de qualquer import de Word2Vec/FastText/BERT no notebook — nenhuma alegação de implementação que não existe. |

## 3. Achado novo — o recall "perfeito" de urgência não é tão estável quanto parece

Este é o único ponto que impede a nota de ir além de 9,3.

Ao reexecutar sua validação multi-seed com 5 seeds adicionais (além das suas 42, 7, 123), o recall de `urgencia` da `LogisticRegression`/MLP — que você reportou como 1,000 com desvio-padrão **zero** nos seus 3 seeds — caiu para **0,64 (LogReg) e 0,76 (MLP) na seed 555**.

A causa não é vazamento (a auditoria da célula 9 continua passando em todos os 8 seeds testados) nem fraude — é mais sutil: com `frac_teste_base=0,25`, apenas **3-4 frases-base distintas** de `urgencia` caem no teste em cada rodada (de um total de 12-15). Ou seja, os "25 exemplos de teste" da classe não são 25 amostras independentes — são só 3-4 frases-núcleo repetidas com variação de saudação/complemento. Na seed 555, por azar de sorteio, as frases-base de urgência que caíram no teste tinham vocabulário mais genérico ("perdi a visão de repente", "meu filho colocou um objeto no olho") e não compartilhavam palavras fortemente distintivas (dor, sangue, químico, pancada) com as frases que foram para o treino — daí a queda.

Isso não invalida a correção do vazamento (que é real e foi a causa raiz do problema da v1). Mas mostra que o critério de falseabilidade que você mesmo formulou no PDF ("um recall ainda alto, mas com desvio-padrão maior que zero... será interpretado como sinal de generalização real") não foi de fato satisfeito para o recall de `urgencia` especificamente nos seus 3 seeds — ele continuou em 1,000/std=0, e você só usou a queda da acurácia geral como evidência de que o resultado não era mais "bom demais para ser verdade", sem voltar a discutir esse ponto específico.

## 4. Nota por critério (atualizada)

### Critérios de negócio (peso maior)

**1. Aderência ao negócio — 9,2/10** *(v1: 6,7/10)*
1.1. Métrica de sucesso nomeada como receita/custo: **5** *(v1: 3)* — a seção 1.1 do PDF agora traduz explicitamente os 40% de redução em `custo_evitado_mensal ≈ R$86,40/mês`, com premissas numéricas declaradas (volume, tempo por mensagem, custo/hora).
1.2. Métrica quantificada: **5** *(mantido)*.
1.3. Conexão entre métrica técnica e impacto de negócio: **4** *(v1: 3)* — agora articula explicitamente por que o falso negativo em `urgencia` (custo alto, não monetizado) é tratado como *gate* e não entra no cálculo de ROI, separando corretamente os dois tipos de impacto; ainda não chega a monetizar o custo do falso negativo, por isso não é 5.

**2. Viabilidade econômica (ROI) — 10,0/10** *(v1: 1,25/10)*
2.1. Custo de construção estimado: **5** *(v1: 1)* — tabela com 3 itens, estimativa e premissa de cada um (R$5.620 total).
2.2. Custo de sustentação estimado: **5** *(v1: 1)* — tabela com 3 itens recorrentes mensais (R$363,33/mês total).
2.3. Retorno esperado com número: **5** *(v1: 3)* — fórmula explícita com premissas, R$86,40/mês.
2.4. Comparação custo vs. retorno: **5** *(v1: 1)* — não só compara, como conclui honestamente que o projeto **não se paga** no volume atual, com tabela de sensibilidade (ponto de equilíbrio ≈757 mensagens/mês) e recomendação de reenquadrar o investimento como mitigação de risco clínico em vez de redução de custo operacional. Esta é a análise de ROI mais completa e honesta vista na turma até agora — a maioria dos trabalhos com ROI positivo não testa nem reporta o cenário em que o número não fecha.

### Critérios técnicos (peso menor)

**3. Necessidade real de IA — 10/10** *(mantido)*

**4. ML tradicional vs. Redes Neurais — 10,0/10** *(v1: 7,5/10)*
4.1. Compara explicitamente contra ML tradicional: **5** *(v1: 3)* — `LogisticRegression` agora implementada, treinada e avaliada no mesmo split que a regra e o MLP (célula 13), isolando corretamente se o ganho vem da arquitetura neural ou de qualquer modelo estatístico.
4.2. Baseline simples de fato executado e comparado: **5** *(mantido)*.

**5. Aderência ao conteúdo do curso — 5,0/10** *(mantido)*
5.3 continua em 1/5 — TF-IDF sem embeddings/atenção, honestamente identificado como próxima iteração, não como algo já resolvido.

**6. Aderência ao template de projeto — 10,0/10** *(v1: 8,75/10)*
6.2. Profundidade do bloco 7 (MLOps): **5** *(v1: 4)* — cadência semanal + limiar numérico de retreino (5 p.p. ou recall<98%) + retreino trimestral programado, sem contradição interna.

**7. Correção técnica — 10,0/10** *(v1: 8,75/10)*
7.2. Split antes de pré-processamento / vazamento por quase-duplicidade: **5** *(v1: 3)* — corrigido na raiz (split por frase-base) e verificado de forma independente com 8 seeds, zero sobreposição em todos. Ver seção 3 acima para a ressalva sobre estabilidade do recall de `urgencia` especificamente — não é um problema de vazamento, mas vale registrar como limitação do tamanho amostral efetivo do corpus fictício.

**8. Qualidade do código — 9,2/10** *(mantido)*
Nota à parte, não pontuada: o `%pip install` não fixa versões (`numpy pandas scikit-learn matplotlib` sem `==`), o que fez a reexecução independente reproduzir os números de acurácia geral exatamente, mas divergir por ~1 p.p. em algumas métricas por classe (seed 123, MLP) — provavelmente por versão de scikit-learn diferente da usada originalmente. Não muda nenhuma conclusão, mas fixar versões (`scikit-learn==1.x.x`) é boa prática de reprodutibilidade que ainda falta.

**9. Honestidade dos resultados — 10/10** *(mantido)*
9.1/9.2 continuam no máximo — a v2 mantém a validação multi-seed e a seção de limitações, e ainda adiciona um "plano de correção" formulado antes mesmo de rodar a v2 (seção 6 do PDF), o que é um nível de honestidade metodológica raro. A única ressalva (seção 3 acima) é que esse plano de correção, embora bem formulado, não foi totalmente fechado para o recall de `urgencia` especificamente — mas isso não compromete o padrão de honestidade já demonstrado, é um refinamento para a próxima iteração.

## 5. Nota final

**9,3 / 10** *(v1: 6,2/10)* — Você corrigiu a causa raiz dos três problemas centrais da v1 (vazamento por quase-duplicidade, ausência de comparação com ML tradicional, ausência de viabilidade econômica) com o mesmo nível de rigor que já era o diferencial do seu trabalho original, e o fez de forma verificável — reexecutei tudo e a aritmética do ROI bate exatamente, célula por célula. O destaque é a seção de ROI: reportar um resultado negativo com uma tabela de sensibilidade honesta, em vez de forçar um número positivo, é exatamente a maturidade de negócio que a rubrica cobra com peso maior. O único ponto que fica para a próxima iteração é fechar o loop do seu próprio critério de falseabilidade para o recall de `urgencia` (item 3 acima) — testando mais seeds antes de reportar um resultado como estável.

**Nível de maturidade: piloto controlado.** A seção de ROI agora é completa o suficiente para uma decisão informada de negócio — e essa decisão, com os números atuais, é não avançar para produção pela via de redução de custo operacional isolada; o próprio plano já recomenda corretamente reenquadrar o investimento como mitigação de risco clínico e reavaliar o ROI operacional se o volume de mensagens crescer. Falta apenas dados reais (hoje 100% simulado) e a validação de estabilidade do recall de `urgencia` com mais seeds antes de qualquer entrada em produção.

## 6. Task list para evoluir o trabalho (itens ainda abertos)

- [ ] **Item da seção 3 (novo):** rode a validação multi-seed com mais de 3 seeds (ex.: 8-10) e reporte o desvio-padrão do recall de `urgencia` de forma mais completa — o resultado de 1,000/std=0 em 3 seeds não é representativo do comportamento sob amostras de teste diferentes, dado que cada seed usa só 3-4 frases-base distintas por classe no teste.
- [ ] **5.3 Embeddings/atenção (1/5):** ainda o item de maior distância da rubrica de conteúdo do curso — troque `TfidfVectorizer` por Word2Vec/FastText (Aula 5) ou um encoder tipo BERT (Aula 6) e compare o recall de `urgencia` resultante, agora com o split por frase-base já corrigido como base de comparação justa.
- [ ] **8.3 Organização em funções (nota à parte, não pontuada):** fixe as versões das dependências no `%pip install` (ex.: `scikit-learn==1.7.2`) para reprodutibilidade exata entre ambientes — a reexecução independente encontrou divergências pequenas (~1 p.p.) atribuíveis a isso.

## 7. Tópicos para o aluno revisar

- **Tamanho de amostra efetivo em validação por seed** — motivado pelo achado da seção 3: quando o corpus é gerado por combinação de poucas frases-base, o "N" real de uma métrica de teste não é o número de exemplos gerados, é o número de frases-base distintas por trás deles. Vale revisitar por que isso afeta a confiabilidade de um "desvio-padrão zero" reportado com poucos seeds.
- **Embeddings e representação de texto** (Aula 5) — mantido da v1, ainda não implementado, mas agora corretamente identificado como próxima iteração e não escondido.
