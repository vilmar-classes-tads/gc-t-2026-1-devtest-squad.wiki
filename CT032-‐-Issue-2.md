### CT-032 — Rejeitar formato inválido

**ID:** CT-032

**Título:** Rejeitar formato inválido

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
**Dados:**
Base (Edital), exceto: Data Início Submissão = "2026-08-01" (formato ISO, inválido para o sistema).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador informa a data em um formato diferente de DD/MM/AAAA. | O sistema captura a `DateTimeParseException`, exibe "[ERRO] Formato inválido. Use o padrão DD/MM/AAAA." e solicita novamente a data. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_