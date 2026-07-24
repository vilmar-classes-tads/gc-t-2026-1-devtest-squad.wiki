### CT-010 — Armazenar a senha em hash no repositório, não em texto plano

**ID:** CT-010

**Título:** Armazenar a senha em hash no repositório, não em texto plano

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* O menu principal deve exibir a opção "1. Cadastrar Novo Servidor".
**Dados:**
Base (Servidor), Senha = "senha123".

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O usuário completa o cadastro informando a senha em texto plano "senha123". | Após `CadastroServidor.cadastrar()`, o atributo `senha` do objeto `Servidor` armazenado no repositório deve conter o hash SHA-256 da senha (gerado por `SenhaUtil.hash`), e não o valor "senha123" em texto plano. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_