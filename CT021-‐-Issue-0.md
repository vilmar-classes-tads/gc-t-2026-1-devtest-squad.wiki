### CT-021 — CPF inválido não deve limpar o Nome Completo já informado

**ID:** CT-021

**Título:** CPF inválido não deve limpar o Nome Completo já informado

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O menu principal deve exibir a opção "1. Cadastrar Novo Servidor".
**Dados:**
Base (Servidor), Nome Completo válido; CPF primeira tentativa inválido ("123"), segunda tentativa válida.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário informa Nome Completo válido e, em seguida, um CPF inválido. | O sistema solicita novamente o CPF sem exigir reentrada do Nome Completo. |
| 2 | O usuário informa um CPF válido. | O cadastro prossegue normalmente, evidenciando que o Nome Completo não foi descartado. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_