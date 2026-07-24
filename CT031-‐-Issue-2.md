### CT-031 — Rejeitar data vazia

**ID:** CT-031

**Título:** Rejeitar data vazia

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
**Dados:**
Base (Edital), exceto: Data Início Submissão = "" (vazia).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador pressiona Enter sem preencher a data. | O sistema exibe "[ERRO] Este campo de data é obrigatório e não pode ser vazio." e solicita novamente a data (método `lerData`). |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_