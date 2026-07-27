### CT-078 — Rejeitar acesso a projeto de outro Campus via manipulação de URL (IDOR)

**ID:** CT-078

**Título:** Rejeitar acesso a projeto de outro Campus via manipulação de URL (IDOR)

**Pré-condições:**

* O sistema deve estar acessível.
* Massa de dados cadastrada (mesma do CT-074).
* Usuário autenticado com perfil Gestor/Diretor do Campus Recife.
* Gestor conhece o ID do Projeto B, do Campus Ipojuca.

**Dados:**

ID do Projeto B inserido manualmente na URL de detalhe do projeto (ex: /projetos/{id-do-projeto-B}).

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Gestor acessa diretamente a URL de detalhe do Projeto B (fora do seu escopo). | O sistema bloqueia o acesso (ex: HTTP 403 ou tela de "acesso não autorizado"), e não expõe nenhum dado do projeto. |

**Status:** PENDENTE

**Resultado Obtido / Observações:** _(a preencher após execução)_