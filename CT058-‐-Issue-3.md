### CT-058 — Associar o projeto ao coordenador criador

**ID:** CT-058

**Título:** Associar o projeto ao coordenador criador

**Pré-condições:** 
* O sistema deve estar acessível (Main.java em execução).
* Usuário autenticado com perfil `ROLE_COORDENADOR`; menu deve exibir a opção "7. Submeter Novo Projeto".
**Dados:**
Base (Projeto) completa; Usuário: Coordenador Teste.

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | O coordenador confirma a criação de um novo projeto. | O atributo `Projeto.getCoordenador()` do projeto criado é igual ao `Servidor` autenticado que realizou a submissão. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_