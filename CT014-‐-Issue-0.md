### CT-014 — Aceitar seleção de área de formação igual a um valor de AreaFormacao.values()

**ID:** CT-014

**Título:** Aceitar seleção de área de formação igual a um valor de AreaFormacao.values()

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O menu principal deve exibir a opção "1. Cadastrar Novo Servidor".
**Dados:**
Base (Servidor), Área de Formação = "ENGENHARIAS".

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário digita um valor de área de formação exatamente como listado. | O sistema aceita o valor via `AreaFormacao.valueOf()` e avança para o campo de Titulação. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_