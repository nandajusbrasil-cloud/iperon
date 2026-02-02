# MANUAL DE AUDITORIA ASSISTIDA POR IA (IPERON-RO)
## Processo: Aposentadoria Compulsória
**Versão:** 1.0 (2025)

---

## 1. OBJETIVO
Padronizar e agilizar a auditoria de processos de **Aposentadoria Compulsória (75 anos)**, utilizando prompts estruturados para verificar a conformidade com a Constituição Federal, LC 152/2015, LCE 1.100/2021 e, crucialmente, o **Tema 1254 do STF**.

---

## 2. FUNDAMENTAÇÃO LEGAL DE REFERÊNCIA
Antes de aplicar os prompts, o auditor deve ter em mente os pilares que a IA foi treinada para buscar:

*   **Idade Limite:** 75 anos (LC Federal nº 152/2015).
*   **Vigência:** Dia imediato ao aniversário de 75 anos.
*   **Cálculo:** Proporcional ao tempo de contribuição (CF, art. 40, § 1º, II).
*   **Jurisprudência Crítica (Rondônia):**
    *   **Tema 1254 STF:** Vedação de RPPS para servidores não concursados (estáveis ou não), salvo decisão judicial transitada em julgado.
    *   **Precedentes TCE-RO:** Casos Natalina Ferreira Hubner e Maria Cleuse da Silva (observância de modulação de efeitos).

---

## 3. FLUXO DE TRABALHO (WORKFLOW)

### PASSO 1: Preparação do Ambiente (System Prompt)
Sempre que iniciar uma nova sessão com a IA (ChatGPT, Claude, etc.), insira o **Comando de Configuração** para calibrar a "persona" da ferramenta.

> 📝 *Veja o "Comando de Configuração" em: [modelos_prompts_compulsoria.md](./modelos_prompts_compulsoria.md)*

### PASSO 2: Seleção do Prompt por Fase
Identifique qual documento você está auditando e selecione o prompt correspondente:
*   **Fase Jurídica:** Usar Prompt 01 (Parecer).
*   **Fase de Cálculos:** Usar Prompt 02 (Proventos).
*   **Fase Administrativa:** Usar Prompt 03 (Despacho/Portaria).

### PASSO 3: Inserção de Dados
Copie o texto do documento (Parecer, Planilha ou Despacho) e cole no local indicado no prompt (`[COLE O TEXTO AQUI]`).

### PASSO 4: Validação Humana
A IA gerará um relatório. O auditor deve conferir se o "Raciocínio (CoT)" faz sentido e validar as inconsistências apontadas antes de tomar a decisão final.

---

## 4. TAXONOMIA DE ERROS (CÓDIGOS DE REVISÃO)
A IA classifica as falhas encontradas utilizando os seguintes códigos:

| CÓDIGO | SIGNIFICADO | DESCRIÇÃO |
| :--- | :--- | :--- |
| **EF** | Erro Formal | Erros de digitação, datas impossíveis, falta de assinatura. |
| **EM** | Erro Material | Divergência em dados (CPF, Nome, Tempo de Serviço). |
| **ES** | Erro de Estrutura | Peça jurídica sem relatório ou conclusão lógica. |
| **EFUND** | Erro de Fundamentação | **CRÍTICO.** Aplicação de lei revogada ou violação do Tema 1254 STF. |
| **CI** | Contradição Interna | O texto argumenta "A" mas conclui "B". |
| **VM** | Vício de Motivação | Ato administrativo que não cita o parecer base. |
| **VC** | Vício de Competência | Assinatura por autoridade sem poderes para o ato. |

---

## 5. BIBLIOTECA DE PROMPTS (GUIA RÁPIDO)
*Acesse a biblioteca completa em: [modelos_prompts_compulsoria.md](./modelos_prompts_compulsoria.md)*

1.  **FERRAMENTA 01: AUDITORIA DE PARECER JURÍDICO**
    *   *Quando usar:* Ao receber o processo da Procuradoria/Assessoria Jurídica.
    *   *Foco:* Verificação do vínculo (Tema 1254), fundamentação na LC 152/2015 e vigência.

2.  **FERRAMENTA 02: AUDITORIA DE CÁLCULOS**
    *   *Quando usar:* Ao analisar a minuta da planilha de proventos.
    *   *Foco:* Proporcionalidade (regra geral), correção da fração e média (LCE 1.100/2021).

3.  **FERRAMENTA 03: AUDITORIA DE ATO (DESPACHO/PORTARIA)**
    *   *Quando usar:* Na fase final, antes da publicação.
    *   *Foco:* Correlação entre Parecer e Decisão, clareza e competência.

---

## 6. CHECKLIST DE PONTOS DE ATENÇÃO (IPERON-RO)
Ao ler o relatório gerado pela IA, o auditor deve ter atenção redobrada se aparecerem os seguintes alertas:

*   🔴 **ALERTA TEMA 1254:** Se o relatório apontar que o servidor é "Estável não concursado" ou "Lei 6082", o processo deve ser baixado em diligência para verificar se há decisão judicial garantindo a permanência no RPPS. Caso contrário, a orientação é remessa ao INSS.
*   🟡 **ALERTA DE VIGÊNCIA:** Muitos processos erram a data de início colocando a data do aniversário. O correto é o dia seguinte.
*   🟡 **ALERTA DE PROPORCIONALIDADE:** Verificar se o cálculo da fração (ex: 7.300/12.775 dias) está matematicamente correto.

---

## 7. EXEMPLO DE AÇÃO CORRETIVA (MODELO)
Se a IA detectar um **[EFUND]** no Parecer, o auditor poderá despachar:

> "Considerando a análise técnica assistida por IA, retornem os autos à Procuradoria Jurídica para saneamento do vício de fundamentação apontado. O parecer atual não observa o disposto no Tema 1254 do STF quanto à natureza do vínculo do servidor (não concursado), devendo ser reavaliada a competência do IPERON para a concessão do benefício."

---
**Nota Final:** A IA é uma ferramenta de apoio à decisão. A responsabilidade final pela assinatura e validação do ato é exclusivamente do Auditor/Gestor Público.
