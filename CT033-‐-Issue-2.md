### CT-033 — iniSub > fimSub deve lançar erro de início de submissão posterior ao fim

**ID:** CT-033

**Título:** iniSub > fimSub deve lançar erro de início de submissão posterior ao fim

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O usuário autenticado no sistema deve possuir o perfil `ROLE_ADMIN`.
**Dados:**
iniSub = 31/08/2026; fimSub = 01/08/2026; iniAv = 01/09/2026; fimAv = 15/09/2026.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O sistema invoca `validarPeriodos(iniSub, fimSub, iniAv, fimAv)` com `iniSub` posterior a `fimSub`. | Deve ser lançada `IllegalArgumentException` com a mensagem "A data de início da submissão não pode ser posterior ao fim." |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_