### CT-013 — Rejeitar campus inválido e solicitar nova escolha

**ID:** CT-013

**Título:** Rejeitar campus inválido e solicitar nova escolha

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O menu principal deve exibir a opção "1. Cadastrar Novo Servidor".
**Dados:**
Base (Servidor), exceto: Campus = "MARTE" (valor inexistente no enum).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário digita um valor que não corresponde a nenhum item de `Campus.values()`. | O sistema captura a `IllegalArgumentException` lançada por `Campus.valueOf()`, exibe "Campus inválido! Digite exatamente uma das opções da lista." e solicita nova escolha. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_