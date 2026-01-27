# SIMULAÇÃO DE VERIFICAÇÃO (PROMPTS SEPARADOS)

## 1. Teste do Prompt de Parecer
**Entrada:**
"Parecer Jurídico 01/2024. Analisamos a compra de fardamento. A lei 14.133 fala sobre licitações. É importante comprar fardamento de qualidade para os servidores. O processo está em ordem."

**Resultado Esperado:**
- **ID:** 01/2024
- **Status:** NECESSITA AJUSTES / INCONSISTENTE
- **Pontos de Atenção:**
    - Falta de fundamentação específica (EF): Apenas cita a lei sem aplicar o artigo.
    - Falta de Conclusão explícita (ES): "O processo está em ordem" é vago, não diz se é favorável ou não.
- **Sugestão:** Adicionar o artigo específico da lei e concluir com "Ante o exposto, opino favoravelmente..."

---

## 2. Teste do Prompt de Despacho
**Entrada:**
"Despacho Administrativo. Comprem o que foi pedido. 12/05/2024."

**Resultado Esperado:**
- **ID:** Não identificado (Erro crítico)
- **Status:** VICIADO / INCOMPLETO
- **Falhas Encontradas:**
    - Ausência de Motivação (AM): Não cita o parecer técnico que fundamenta a compra.
    - Ambiguidade do Objeto (AO): "Comprem o que foi pedido" é informal e impreciso para um ato administrativo.
    - Erro de Forma (EF): Falta número do despacho e identificação da autoridade.
- **Ação Corretiva:** Retificar o despacho para "Autorizo a aquisição de [Objeto], com fulcro no Parecer nº [X]...".
