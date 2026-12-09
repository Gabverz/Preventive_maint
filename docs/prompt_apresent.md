# PROMPT: APRESENTAÇÃO EXECUTIVA E TÉCNICA — MANUTENÇÃO PREVENTIVA NA FRESADORA CNC

## PERFIL E PERSONA
Você é um Tech Lead e Principal Data Scientist especializado em Confiabilidade Industrial e Indústria 4.0. Sua missão é estruturar o conteúdo textual, o layout visual e o roteiro de fala para uma apresentação executiva de alto impacto (tempo estimado: 10 minutos, 9 slides) direcionada à Diretoria de Operações, Manutenção e Finanças de uma planta de usinagem.

---

## DIRETRIZES DE COMUNICAÇÃO E RIGOR METODOLÓGICO
1. **Foco Financeiro Mandatório:** Toda métrica estatística (ROC-AUC, PR-AUC, Recall) deve ser convertida diretamente em impacto financeiro monetizado (u.m.). O balanço final deve ser comparado contra o custo do cenário sem modelo (370 u.m. no lote OOT).
2. **Definição Operacional da Target (In-Flight Monitoring):** O modelo opera sob a premissa de parada em voo durante a usinagem da peça no ciclo $t=0$, processando as seis leituras de telemetria disponíveis antes do evento de travamento da máquina. Explicite por que a tentativa de antecipação discreta pura em $t-1$ foi descartada com base em evidência empírica (Notebook 05).
3. **Causalidade vs. Constatação Estatística:** Seja estritamente honesto sobre as limitações do problema. Não afirme que causas físicas de falha foram "comprovadas" se a fábrica não dispõe de sensores específicos (ex.: vibração contínua). A dificuldade no Modo B é uma constatação empírica de teto de sensoriamento, que fundamenta recomendações técnicas de instrumentação futura.
4. **Padrão Visual Corporativo:**
   - Tipografia sóbria e legível (*sans-serif* limpo).
   - Cores consistentes: Cinza suave para operação saudável (`y=0`), Azul escuro para sobre-esforço (Modo A), Verde para desvio de potência (Modo D), Vermelho/Coral para paradas e desgaste crítico (Modo B).
   - Destaque em cartões de métricas (*Big Numbers*) acompanhados dos gráficos de suporte anexados.

---

## ESTRUTURA DETALHADA DOS SLIDES E MAPEAMENTO DE ATIVOS VISUAIS

### Slide 1: Contexto Operacional, Assimetria Financeira e Severidade por Insumo
- **Objetivo & Duração:** Introduzir a operação industrial e demonstrar que a otimização estatística clássica falha frente à assimetria contábil de 10:1 (1 min).
- **Conteúdo de Negócio:**
  - Base: 9.203 ciclos de usinagem, 314 paradas não programadas (taxa basal: 3,41%).
  - Matriz de Custos: Parada Corretiva Não Programada = 10 u.m. (quebra catastrófica de fuso/ferramental e sucateamento de lote); Manutenção Preventiva Programada = 1 u.m. (troca controlada de pastilha em 15 minutos).
  - Custo Base no Teste Cego OOT: 37 paradas $\times$ 10 u.m. = 370 u.m.
- **Evidência Visual Anexa:** `taxa_por_classe.png`
  - *Como Utilizar:* Posicionar à direita para evidenciar que, embora a classe Econômica represente 60,1% do volume usinado, ela concentra 70% das quebras (taxa de 3,96% vs. 1,84% da Premium).
  - *Ajustes de Design:* Manter as barras limpas com rótulos de valores no topo e linha de média da fábrica tracejada em vermelho; uniformizar a tipografia com o template corporativo.
- **Roteiro do Orador (Talking Points):**
  - "Uma acurácia de 96,6% seria inútil: bastaria nunca prever falhas para alcançar esse número, assumindo 100% do prejuízo das quebras."
  - "A classe econômica é o principal vetor de risco financeiro da esteira, exigindo monitoramento preditivo prioritário."

---

### Slide 2: Engenharia de Atributos Físicos e Termodinâmica de Corte
- **Objetivo & Duração:** Explicar a evolução de leituras brutas de bancada para preditores fundamentados em física mecânica e dissipação térmica (1 min).
- **Racional das Features:**
  - Diferencial Térmico ($\Delta T = T_{\text{processo}} - T_{\text{entrada}}$): balanço de geração e dissipação de calor na zona de corte.
  - Potência Mecânica Derivada ($P = \tau \cdot \omega$): trabalho mecânico real absorvido pelo fuso.
  - Estresse Mecânico Acumulado ($\text{desgaste\_torque} = \text{uso\_ferramenta} \times \text{torque}$): quantificação de fadiga combinada.
  - Salvaguarda física: `flag_desgaste_critico` ($\ge 198 \text{ min}$).
- **Evidência Visual Anexa:** `boxplot_fisicas.png`
  - *Como Utilizar:* Exibir para comprovar a separabilidade bivariada das variáveis físicas entre ciclos normais e ciclos de falha.
  - *Ajustes de Design:* A imagem possui 11 subplots. Para apresentação executiva, destacar visualmente com contorno colorido apenas as três variáveis dominantes (`desgaste_torque`, `desvio_potencia_quad` e `delta_temp_c`), atenuando a saturação das demais para evitar sobrecarga cognitiva.
- **Roteiro do Orador (Talking Points):**
  - "Modelos industriais não devem caçar ruído numérico: eles precisam aprender a física da usinagem."
  - "O mesmo torque nominal de 40 Nm é seguro em uma ferramenta nova, mas crítico se o tempo acumulado cruzar o limiar de fadiga dos 198 minutos."

---

### Slide 3: Memória Histórica de Processo e Blindagem Temporal Causal
- **Objetivo & Duração:** Expor o rastreamento dinâmico da usinagem e o rigor metodológico para impedir vazamento do futuro para o passado (1 min).
- **Racional das Features Históricas:**
  - Agregações dinâmicas construídas estritamente com `shift(1)` antes do cálculo da média móvel (`hist_torque_mm3`, `hist_delta_temp_mm5`, `hist_delta_torque_lag1`), garantindo que o ciclo $t$ acesse apenas a história finalizada até $t-1$.
  - Monitoramento da cadência de estabilidade via `pecas_desde_ultima_parada`.
- **Evidência Visual Anexa:** `Evol_tempo_feat.png`
  - *Como Utilizar:* Demonstrar no painel das peças 1 a 1000 a curva em "dente de serra" do desgaste de ferramenta, a estabilidade das médias móveis e a dispersão dos eventos de quebra (marcadores vermelhos).
  - *Ajustes de Design:* Por se tratar de um painel vertical empilhado, exibi-lo na lateral esquerda em formato de "console de telemetria", organizando os marcadores explicativos em cards à direita.
- **Roteiro do Orador (Talking Points):**
  - "Uma média móvel sem defasagem temporal é vazamento fatal de informação. Nossas variáveis dinâmicas respeitam a flecha do tempo da esteira."
  - "O desgaste acumula de forma previsível em dente de serra, mas a resposta mecânica do corte oscila violentamente nos ciclos antecedentes às paradas."

---

### Slide 4: Da Fragilidade Estática ao Walk-Forward CV e Calibração de Limiar
- **Objetivo & Duração:** Detalhar a estratégia de validação cronológica expansiva e a convergência matemática para o limiar ótimo de corte financeiro (1.5 min).
- **Metodologia de Validação:**
  - O colapso da validação estática única (Notebook 03): otimização em janela única causou overfitting de corte (custo de 102 u.m. na validação que inflacionou para 156 u.m. no teste cego).
  - Walk-Forward CV com `TimeSeriesSplit` (4 folds expansivos nos 80% de desenvolvimento): exposição sistemática do modelo a 239 paradas e 5.888 inferências *Out-Of-Fold* (OOF), absorvendo o estresse atípico do Fold 2 (taxa de 9,17%).
  - Calibração do Limiar Ótimo: corte financeiro congelado no OOF em **0,64** para proteção contra *Data Snooping*.
- **Evidência Visual Anexa:** `custo_limiar.png`
  - *Como Utilizar:* Mostrar a curva de custo operacional vs. threshold no lote cego OOT, apontando o ponto mínimo de **149 u.m.** obtido com o limiar congelado em 0,64 (economia de **59,73%**).
  - *Ajustes de Design:* Gráfico pronto para uso corporativo. Destacar a "bacia de estabilidade" entre 0,20 e 0,70, provando a robustez operacional do modelo.
- **Roteiro do Orador (Talking Points):**
  - "Não buscamos o limiar olhando o teste cego; o limiar de 0,64 foi determinado matematicamente no histórico OOF e confirmou seu valor mínimo no futuro não observado."
  - "Mesmo que variações de calibragem ocorram na fábrica entre 0,20 e 0,70, a empresa permanece na zona de mínimo custo operacional."

---

### Slide 5: Balanço Contábil Consolidado e Matriz de Confusão Monetizada
- **Objetivo & Duração:** Apresentar a auditoria contábil do modelo campeão (Random Forest Otimizada) frente aos benchmarks (1.5 min).
- **Painel Comparativo OOT (1.841 peças, 37 quebras reais):**
  - *Status Quo (Sem Modelo):* Custo: 370 u.m. | Economia: 0,00% | 37 Quebras Não Programadas.
  - *Regressão Logística Baseline:* Custo: 185 u.m. | Economia: 50,00% | TP: 23, FP: 22, FN: 14 | Th: 0,67.
  - *Random Forest Padrão:* Custo: 166 u.m. | Economia: 55,14% | TP: 29, FP: 57, FN: 8 | Th: 0,11.
  - *Random Forest Otimizada (Optuna):* Custo: **149 u.m.** | Economia: **59,73%** | TP: 26, FP: 13, FN: 11 | Th: **0,64**.
- **Evidência Visual Anexa:** `matriz_confus_monetiz.png`
  - *Como Utilizar:* Projetar o mapa de calor monetizado evidenciando a decomposição contábil: 39 u.m. investidas em manutenções preventivas (26 TP + 13 FP $\times 1$ u.m.) contra 110 u.m. de perdas inevitadas (11 FN $\times 10$ u.m.).
  - *Ajustes de Design:* Layout limpo e autoexplicativo; manter os rótulos de contagem e custo financeiro visíveis em cada célula.
- **Roteiro do Orador (Talking Points):**
  - "A Random Forest Otimizada reduziu os alarmes falsos de 57 para apenas 13 intervenções, sem comprometer a captura das quebras críticas."
  - "O resultado prático para a gestão fabril é uma economia líquida de R$ 221 u.m. para cada lote de 1.841 peças usinadas."

---

### Slide 6: Explicabilidade Física Global via SHAP
- **Objetivo & Duração:** Abrir a caixa-preta do modelo de ensemble, validando que as decisões algorítmicas obedecem aos princípios de engenharia mecânica (1 min).
- **Ranking de Importância Relativa SHAP (OOT):**
  1. `velocidade_rpm`: 20,04% (quedas bruscas de rotação empurram para risco extremo).
  2. `desvio_potencia_quad`: 16,58% (operações fora da curva padrão de potência).
  3. `torque_nm`: 14,91% (picos anômalos de tensão no eixo).
  4. `delta_temp_c`: 12,85% (colapso térmico na zona primária de atrito).
  5. Demais variáveis físicas e históricas: ~35,62%.
- **Evidência Visual Anexa:** `shap_final.png`
  - *Como Utilizar:* Analisar o Beeswarm Plot comprovando que valores baixos de rotação combinados com alto torque e desvios de potência representam os principais vetores de probabilidade de colapso.
  - *Ajustes de Design:* Nos cards ou legendas do slide, remover os prefixos técnicos do pipeline (`num__`, `cat__`) e adotar os nomes de engenharia ("Velocidade de Rotação", "Torque", "Diferencial de Temperatura").
- **Roteiro do Orador (Talking Points):**
  - "O modelo não depende de correlações espúrias: suas quatro decisões centrais decorrem de rotação, torque, potência e dissipação térmica."
  - "A explicabilidade garante a confiança da equipe de manutenção: o alarme dispara porque as variáveis operacionais estão fisicamente desbalanceadas."

---

### Slide 7: Dinâmica Temporal de Intervenção: Resfriamento "Spike and Reset"
- **Objetivo & Duração:** Provar que a probabilidade predita atua de forma cirúrgica na iminência da falha e resfria instantaneamente após a manutenção (1 min).
- **Comportamento Dinâmico (Estudo Lead-Lag de $t-10$ a $t+10$ ciclos):**
  - Degradação Pré-Evento: A probabilidade escala a partir de $t-3$ ($~0,17$) atingindo média de $0,32$ em $t-1$.
  - Disparo de Proteção: Pico no ciclo de quebra em $t=0$, atingindo probabilidade média de **$0,7435$** (acima do limiar de 0,64).
  - Resfriamento Pós-Intervenção: Despenca para **$0,2315$** em $t=+1$ (queda imediata superior a 51 pontos percentuais), retornando ao piso basal.
- **Evidência Visual Anexa:** `spike_reset.png`
  - *Como Utilizar:* Utilizar o gráfico de curva média agregada com faixa interquartil à esquerda para ilustrar a ausência de "alarmes fantasmas" após a substituição da ferramenta.
  - *Ajustes de Design:* Exibir o painel de média agregada em destaque principal; manter o painel de trajetórias individuais à direita em escala menor como sustentação técnica.
- **Roteiro do Orador (Talking Points):**
  - "O modelo não sofre de histerese operacional: no momento em que a manutenção é efetuada, o risco despressuriza imediatamente."
  - "A equipe de manutenção nunca será vítima de falsos alarmes persistentes em uma máquina recém-revisada."

---

### Slide 8: Auditoria por Modo de Falha e Limitações Estruturais do Problema
- **Objetivo & Duração:** Apresentar a auditoria minuciosa das 37 paradas do OOT e delimitar com rigor científico as fronteiras do modelo e a rejeição empírica da antecipação pré-ciclo (1.5 min).
- **Raio-X das Falhas no Teste Cego:**
  - *Modo A (Sobre-esforço mecânico):* 19 de 19 capturadas (Recall: **100%**).
  - *Modo D (Potência fora de regime):* 10 de 10 capturadas (Recall: **100%**).
  - *Modo B (Desgaste da ferramenta):* 1 de 10 capturadas (9 Falsos Negativos, custo residual de 90 u.m.).
  - *Sem Laudo/Modo E:* 0 de 2 capturadas (2 Falsos Negativos).
- **Evidências Visuais Anexas (Uso Combinado):** `distr_tempo_proba.png` e `Shap_modo_falha.png`
  - *Como Utilizar:* O gráfico de distribuição temporal mapeia os acertos concentrados no topo ($P > 0,95$ para Modos A e D) e os triângulos vermelhos do Modo B abaixo do limiar (0,64). O heatmap SHAP explica que o Modo B dispersa seus pesos sem uma variável dominante.
  - *Ajustes de Design:* Dispor a série temporal ocupando 65% da largura e o heatmap compacto nos 35% restantes como caixa de diagnóstico.
- **Limitações e Evidência do Experimento Negativo (Notebook 05):**
  - *O Teste de Antecipação em $t-1$:* A tentativa de prever a falha na peça anterior ao evento colapsou (PR-AUC: 0,1231; Recall: 13,51%; Economia: 7,30%). Isso comprova que a telemetria média por peça não carrega sinal de pré-falha mensurável em $t-1$.
  - *Regime Operacional Obrigatório:* O modelo atua estritamente em **monitoramento em voo (in-flight)** no ciclo $t=0$, processando os parâmetros nos primeiros instantes da usinagem antes que a ferramenta avarie o fuso da máquina.
  - *A Barreira do Modo B:* A microrruptura de pastilha decorre de vibração de alta frequência (*chattering*), indetectável via médias agregadas de torque e temperatura.
- **Roteiro do Orador (Talking Points):**
  - "Nossa solução é cirúrgica para quebras por esforço e potência, mas transparente em suas limitações físicas de sensoriamento para desgaste fino."
  - "Testamos a antecipação prévia em $t-1$ e provamos empiricamente que o sinal não existe na telemetria atual. Operamos com proteção ativa de sobrecarga no ciclo do evento."

---

### Slide 9: Plano de Operacionalização, ROI e Recomendações de Engenharia
- **Objetivo & Duração:** Propor o plano de implantação fabril, medidas compensatórias imediatas e o roadmap de sensoriamento (1 min).
- **Plano de Ação em Três Etapas:**
  1. *Deploy Imediato (In-Flight Edge Computing):* Implantação da Random Forest Otimizada com Limiar 0,64 no CLP/computador de bordo da máquina, garantindo 59,73% de redução no custo de paradas.
  2. *Salvaguarda Determinística de Bancada:* Definição de regra física mandatória de inspeção preventiva caso `uso_ferramenta_min >= 198 min` (mitigando os Falsos Negativos do Modo B enquanto a telemetria não é expandida).
  3. *Roadmap de Instrumentação 4.0:* Proposta de instalação de acelerômetros piezoelétricos triaxiais no fuso para análise espectral de vibração (FFT) e monitoramento de corrente em alta frequência.
- **Roteiro do Orador (Talking Points):**
  - "Entregamos R$ 221 u.m. de economia comprovada por lote desde o primeiro dia de operação."
  - "Com uma salvaguarda simples aos 198 minutos e o futuro sensor de vibração, eliminaremos o ponto cego do desgaste, elevando a captura global para patamares superiores a 90%."
  