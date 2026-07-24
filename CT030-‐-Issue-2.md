### CT-030 — Rejeitar entrada não numérica ("abcd") e exibir erro

**ID:** CT-030

**Título:** Rejeitar entrada não numérica ("abcd") e exibir erro

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
**Dados:**
Base (Edital), exceto: Ano = "abcd".

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador informa um valor não numérico no campo Ano. | O sistema captura a `NumberFormatException`, exibe "[ERRO] Digite um ano válido com caracteres numéricos." e solicita novamente o ano. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_