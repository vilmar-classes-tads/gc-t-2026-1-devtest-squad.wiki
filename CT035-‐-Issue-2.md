### CT-035 — fimSub > iniAv deve lançar erro de período de avaliação antes do término das submissões

**ID:** CT-035

**Título:** fimSub > iniAv deve lançar erro de período de avaliação antes do término das submissões

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
**Dados:**
iniSub = 01/08/2026; fimSub = 10/09/2026; iniAv = 01/09/2026; fimAv = 15/09/2026.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O sistema invoca `validarPeriodos()` com `fimSub` posterior a `iniAv`. | Deve ser lançada `IllegalArgumentException` com a mensagem "O período de avaliação só pode começar após o término das submissões." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_