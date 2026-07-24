### CT-025 — Rejeitar título vazio e exibir erro

**ID:** CT-025

**Título:** Rejeitar título vazio e exibir erro

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
**Dados:**
Base (Edital), exceto: Título = "" (vazio).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador pressiona Enter sem preencher o campo Título. | O sistema exibe "[ERRO] O título do edital é obrigatório." e solicita novamente o título. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_