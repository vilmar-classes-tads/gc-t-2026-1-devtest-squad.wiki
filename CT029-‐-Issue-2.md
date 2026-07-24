### CT-029 — Aceitar ano numérico válido

**ID:** CT-029

**Título:** Aceitar ano numérico válido

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
**Dados:**
Base (Edital), Ano = 2026.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador preenche o campo Ano com um valor numérico válido. | O sistema converte o valor via `Integer.parseInt()` e avança no formulário. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_