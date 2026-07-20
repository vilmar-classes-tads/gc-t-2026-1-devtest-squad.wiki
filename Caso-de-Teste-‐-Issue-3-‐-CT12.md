**ID:** CT-12

**Título:** Tentativa de submissão de projeto com campo obrigatório vazio (Título)

**Pré-condições:**
* O sistema deve estar acessível.
* O usuário está autenticado como coordenador.
* O usuário está na tela de submissão de novo projeto.

**Dados:**
* Título: (vazio)
* Resumo, Palavras-chave, Público-alvo, Área Temática, Campus: dados válidos (mesmos do CT-01)
* ODS selecionado: ODS 6 - Água Potável e Saneamento
* Termo de Compromisso: aceito

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Usuário deixa o campo Título vazio e preenche os demais campos. | Os demais dados são preenchidos; Título permanece vazio. |
| 2 | Usuário clica no botão "Submeter". | O sistema **não** salva o projeto, exibe mensagem de erro indicando que o campo Título é obrigatório, e mantém o usuário na tela de submissão. |