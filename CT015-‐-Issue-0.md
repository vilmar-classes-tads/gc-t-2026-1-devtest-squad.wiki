#### CT-015 — Aceitar seleção de titulação igual a um valor de Titulacao.values()

**ID:** CT-015

**Título:** Aceitar seleção de titulação igual a um valor de Titulacao.values()

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O menu principal deve exibir a opção "1. Cadastrar Novo Servidor".
**Dados:**
Base (Servidor), Titulação = "MESTRADO".

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário digita um valor de titulação exatamente como listado. | O sistema aceita o valor via `Titulacao.valueOf()` e avança para o campo de Sexo. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_