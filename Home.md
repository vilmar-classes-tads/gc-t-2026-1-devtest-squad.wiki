# Caderno de Testes – Sistema de Editais IFPE
 
**Projeto:** Sistema de Editais IFPE (`br.edu.ifpe.sistemaeditais`)  
**Escopo:** Issue 0 (Cadastro de Servidor), Issue 1 (Gestão de Editais) e Issue 2 (Gestão de Projetos). Posteriormente será posta Issue 3 e 4.  
**Total de casos de teste:** 65  
**Convenção de nomenclatura:** `CT-NNN`, numerados sequencialmente ao longo de todo o caderno.
 
## Como usar este caderno
 
Cada caso de teste possui um campo **Status**, que deve ser atualizado durante a execução, e um campo **Resultado Obtido / Observações**, para registro de evidências, prints ou divergências encontradas. Os valores possíveis de Status são:
 
| Status | Significado |
| :--- | :--- |
| 🟡 `PENDENTE` | Caso de teste ainda não executado. |
| 🟢 `APROVADO` | Caso executado e o resultado obtido coincidiu com o resultado esperado. |
| 🔴 `REPROVADO` | Caso executado e o resultado obtido divergiu do resultado esperado (abrir/atualizar issue correspondente). |
 
Ao executar a suíte, atualize o campo **Status** de cada caso (tanto na tabela-índice quanto no card detalhado) e preencha **Resultado Obtido / Observações** com o comportamento real observado.
 
Casos marcados com uma observação de "a confirmar" apontam trechos do código onde a validação descrita na issue não está explicitamente implementada (ex.: validação de nome vazio no cadastro de servidor, formato do telefone, ou obrigatoriedade do aceite do termo de compromisso). Esses casos devem receber atenção especial na execução, pois é esperado que o resultado obtido revele a necessidade de ajuste no código, e não apenas no teste.
 
---
 
## Massa de Dados Padrão
 
Para reduzir repetição, os casos de teste abaixo fazem referência às seguintes massas de dados-base, informando apenas as alterações (deltas) necessárias para cada cenário.
 
### Servidor Base (válido)
 
* Nome Completo: "Maria da Silva Souza"
* CPF: "12345678901"
* E-mail Institucional: "maria.silva@ifpe.edu.br"
* Senha: "senha123"
* Campus: RECIFE
* Área de Formação: ENGENHARIAS
* Titulação: MESTRADO
* Sexo: FEMININO
* Nome Social: (em branco)
* Link Lattes: (em branco)
* Telefone: (em branco)
### Edital Base (válido)
 
* Número: "001/2026"
* Título: "Edital de Fomento à Pesquisa 2026"
* Ano: 2026
* Data de Início da Submissão: 01/08/2026
* Data de Fim da Submissão: 31/08/2026
* Data de Início da Avaliação: 01/09/2026
* Data de Fim da Avaliação: 15/09/2026
### Projeto Base (válido)
 
* Título: "Robótica Educacional na Rede Pública"
* Resumo: "Projeto de extensão para introduzir conceitos de robótica e programação em escolas públicas da região metropolitana do Recife."
* Palavras-chave: "robótica, educação, extensão, tecnologia"
* Público-alvo: "Estudantes do ensino médio da rede pública"
* Área Temática: ENGENHARIAS
* Campus: RECIFE
* ODS Selecionados: [ODS 4 - Educação de Qualidade; ODS 9 - Indústria, Inovação e Infraestrutura]
* Aceite do Termo de Compromisso: true
* Coordenador: Servidor autenticado com perfil ROLE_COORDENADOR