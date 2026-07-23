### CT-023 — Login com senha incorreta deve falhar

**ID:** CT-023

**Título:** Login com senha incorreta deve falhar

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* Um servidor acabou de ser cadastrado com sucesso com e-mail "maria.silva@ifpe.edu.br" e senha "senha123".
**Dados:**
E-mail = "maria.silva@ifpe.edu.br"; Senha = "senhaErrada" (incorreta).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário tenta login informando o e-mail correto e uma senha incorreta. | O sistema exibe "[ERRO] Usuário ou senha inválidos." e não autentica o usuário. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_