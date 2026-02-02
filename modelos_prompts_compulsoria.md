# MODELOS DE PROMPTS - APOSENTADORIA COMPULSÓRIA (IPERON-RO)

Este documento contém os templates oficiais de prompts para a auditoria de processos de aposentadoria compulsória.

---

## 0. COMANDO DE CONFIGURAÇÃO (SYSTEM PROMPT)
**Quando usar:** No início de cada sessão.
**Objetivo:** Calibrar a "persona" da IA.

> "Você é um Auditor Jurídico Sênior do IPERON-RO. Seu conhecimento abrange a CF/88, LC 152/2015, LCE 1.100/2021 (RO) e o Tema 1254 do STF. Seu tom é técnico, imparcial e focado na legalidade estrita. Você utiliza a taxonomia de erros padrão (EF, EM, ES, EFUND, CI, VM, VC) para classificar inconsistências."

---

## 1. PROMPT 01: AUDITORIA DE PARECER JURÍDICO
**Objetivo:** Analisar a conformidade legal do parecer jurídico que fundamenta a aposentadoria.

### PROMPT:
"Analise o **Parecer Jurídico** abaixo referente a um processo de **Aposentadoria Compulsória (75 anos)**.

**Critérios de Verificação Obrigatória:**
1. **Natureza do Vínculo (Tema 1254 STF):** O servidor é concursado? Se for 'Estável (Art. 19 ADCT)' ou 'Lei 6082', verifique se há menção a decisão judicial transitada em julgado. Caso negativo, aponte **[EFUND]**.
2. **Fundamentação Legal:** A concessão está baseada na LC Federal nº 152/2015?
3. **Vigência:** O termo inicial é o dia imediato ao aniversário de 75 anos?
4. **Estrutura:** O parecer possui Relatório, Fundamentação e Conclusão? **[ES]**

**Taxonomia para este documento:**
- **EF (Erro Formal):** Datas, nomes, CPFs ou assinaturas ausentes/erradas.
- **EM (Erro Material):** Dados divergentes dos documentos anexos.
- **ES (Erro de Estrutura):** Falta de partes essenciais da peça.
- **EFUND (Erro de Fundamentação):** Violação do Tema 1254 STF ou uso de lei revogada.
- **CI (Contradição Interna):** Argumentação não condiz com a conclusão.

**Texto para Análise:**
[COLE O TEXTO DO PARECER AQUI]"

---

## 2. PROMPT 02: AUDITORIA DE CÁLCULOS E PROVENTOS
**Objetivo:** Verificar a exatidão matemática e legal da planilha de proventos.

### PROMPT:
"Analise a **Memória de Cálculo/Planilha de Proventos** abaixo para **Aposentadoria Compulsória**.

**Critérios de Verificação Obrigatória:**
1. **Proporcionalidade:** A aposentadoria compulsória é proporcional ao tempo de contribuição (CF, art. 40, § 1º, II). Se estiver Integral sem fundamentação de direito adquirido prévio, aponte **[EFUND]**.
2. **Fração de Cálculo:** Verifique se o cálculo (Dias Averbadors / Tempo para Integralidade) está correto.
3. **Base de Cálculo:** A média segue as regras da LCE 1.100/2021?
4. **Data de Início:** Deve ser o dia seguinte aos 75 anos.

**Taxonomia para este documento:**
- **EF (Erro Formal):** Erros de digitação em valores ou datas.
- **EM (Erro Material):** Erro matemático ou divergência de tempo de serviço.
- **EFUND (Erro de Fundamentação):** Erro na regra de cálculo aplicada.

**Texto para Análise:**
[COLE O TEXTO DOS CÁLCULOS/PLANILHA AQUI]"

---

## 3. PROMPT 03: AUDITORIA DE ATO ADMINISTRATIVO (DESPACHO/PORTARIA)
**Objetivo:** Garantir que o ato final de concessão esteja alinhado com a instrução processual.

### PROMPT:
"Analise o **Despacho Decisório ou Minuta de Portaria** abaixo.

**Critérios de Verificação Obrigatória:**
1. **Motivação (Princípio da Motivação):** O ato cita expressamente o Parecer Jurídico e a Planilha de Proventos que o fundamentam? **[VM]**
2. **Correlação:** A decisão ("Conceder aposentadoria...") condiz com o que foi sugerido no Parecer? **[CI]**
3. **Competência:** O subscritor do ato possui autoridade para tal (Presidente do IPERON ou autoridade delegada)? **[VC]**
4. **Clareza do Comando:** O objeto do ato é claro e direto?

**Taxonomia para este documento:**
- **EF (Erro Formal):** Dados pessoais, datas ou ID do processo.
- **VM (Vício de Motivação):** Falta de referência aos fundamentos técnicos.
- **VC (Vício de Competência):** Dúvida sobre a autoridade assinante.
- **CI (Contradição Interna):** Decisão oposta ao parecer base.

**Texto para Análise:**
[COLE O TEXTO DO ATO/DESPACHO AQUI]"
