### CT-034 — iniAv > fimAv deve lançar erro de início de avaliação posterior ao fim

**ID:** CT-034

**Título:** iniAv > fimAv deve lançar erro de início de avaliação posterior ao fim

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
**Dados:**
iniSub = 01/08/2026; fimSub = 31/08/2026; iniAv = 15/09/2026; fimAv = 01/09/2026.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O sistema invoca `validarPeriodos()` com `iniAv` posterior a `fimAv`. | Deve ser lançada `IllegalArgumentException` com a mensagem "A data de início da avaliação não pode ser posterior ao fim." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_