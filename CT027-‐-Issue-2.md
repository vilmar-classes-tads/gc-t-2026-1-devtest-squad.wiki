### CT-027 — Rejeitar número vazio e exibir erro

**ID:** CT-027

**Título:** Rejeitar número vazio e exibir erro

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
**Dados:**
Base (Edital), exceto: Número = "" (vazio).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O administrador pressiona Enter sem preencher o campo Número. | O sistema exibe "[ERRO] O número do edital é obrigatório." e solicita novamente o número. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_