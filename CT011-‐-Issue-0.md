### CT-011 — Permitir login posterior usando a senha original após hashing

**ID:** CT-011

**Título:** Permitir login posterior usando a senha original após hashing

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* Deve existir um servidor previamente cadastrado, com senha conhecida e já armazenada em hash.
**Dados:**
Base (Servidor) previamente cadastrado com Senha = "senha123".

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário realiza login (opção 2) informando o e-mail cadastrado e a senha original em texto plano "senha123". | O sistema calcula o hash da senha digitada e compara com o hash armazenado, autenticando o usuário com sucesso ("Autenticação realizada com sucesso!"). |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_