# Caderno de Testes – Sistema de Editais IFPE
 
* Projeto: Sistema de Editais IFPE (`br.edu.ifpe.sistemaeditais`)  
* Escopo: Issue 1 (Cadastro de Servidor), Issue 2 (Gestão de Editais), Issue 3 (Gestão de Projetos) e Issue 4 (Gestão de Membros e Planos de Trabalho). Posteriormente será posta Issue 5.  
* Total de casos de teste: 73  
* Convenção de nomenclatura: `CT-NNN`, numerados sequencialmente ao longo de todo o caderno.
 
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

---

## Índice de Casos de Teste e Status

### Issue 0 – Cadastro de Servidor (23 Casos)

| ID | Seção | Título | Status |
| :--- | :--- | :--- | :--- |
| CT-000 | 1. Nome Completo | Aceitar nome completo não vazio | PENDENTE |
| CT-001 | 1. Nome Completo | Rejeitar nome completo vazio e solicitar novo valor | PENDENTE |
| CT-002 | 2. CPF | Aceitar CPF válido com exatamente 11 dígitos numéricos | PENDENTE |
| CT-003 | 2. CPF | Rejeitar CPF em formato inválido (tamanho diferente / letras / caracteres especiais) | PENDENTE |
| CT-004 | 2. CPF | Rejeitar CPF já cadastrado e exibir mensagem clara | PENDENTE |
| CT-005 | 3. E-mail | Aceitar e-mail institucional válido no formato usuario@dominio.com | PENDENTE |
| CT-006 | 3. E-mail | Rejeitar e-mail em formato inválido (sem @, sem domínio ou sem TLD) | PENDENTE |
| CT-007 | 3. E-mail | Rejeitar e-mail já cadastrado e exibir mensagem clara | PENDENTE |
| CT-008 | 4. Senha | Rejeitar senha com menos de 6 caracteres ou vazia | PENDENTE |
| CT-009 | 4. Senha | Armazenar a senha em hash no repositório, não em texto plano | PENDENTE |
| CT-010 | 4. Senha | Permitir login posterior usando a senha original após hashing | PENDENTE |
| CT-011 | 5. Campus | Aceitar seleção de campus igual a um valor do Enum Campus | PENDENTE |
| CT-012 | 5. Campus | Rejeitar campus inválido e solicitar nova escolha | PENDENTE |
| CT-013 | 6. Área Formação | Aceitar seleção de área de formação válida | PENDENTE |
| CT-014 | 7. Titulação | Aceitar seleção de titulação válida | PENDENTE |
| CT-015 | 8. Sexo | Aceitar valores válidos do Enum Sexo (incluindo OUTRO) | PENDENTE |
| CT-016 | 9. Opcionais | Armazenar corretamente Nome Social, Link Lattes e Telefone quando preenchidos | PENDENTE |
| CT-017 | 9. Opcionais | Aceitar campos opcionais vazios e prosseguir sem erro | PENDENTE |
| CT-018 | Fluxo Geral | Cadastro completo com todos os campos obrigatórios exibe sucesso | PENDENTE |
| CT-019 | Fluxo Geral | Atribuir os perfis ROLE_COORDENADOR e ROLE_AVALIADOR automaticamente | PENDENTE |
| CT-020 | Retenção | Retenção de dados preenchidos ao ocorrer erro em campo subsequente | PENDENTE |
| CT-021 | Autenticação | Login com e-mail e senha correta autentica o recém-cadastrado | PENDENTE |
| CT-022 | Autenticação | Login com senha incorreta deve falhar | PENDENTE |

### Issue 1 – Gestão de Editais (21 Casos)

| ID | Seção | Título | Status |
| :--- | :--- | :--- | :--- |
| CT-023 | 1. Título | Aceitar título não vazio | PENDENTE |
| CT-024 | 1. Título | Rejeitar título vazio e exibir erro | PENDENTE |
| CT-025 | 2. Número | Aceitar número não vazio no formato livre | PENDENTE |
| CT-026 | 2. Número | Rejeitar número vazio e exibir erro | PENDENTE |
| CT-027 | 2. Número | Validar duplicidade de número no cadastro e rejeitar se já existir | PENDENTE |
| CT-028 | 3. Ano | Aceitar ano numérico válido e rejeitar vazios/não-numéricos | PENDENTE |
| CT-029 | 4. Datas | Rejeitar datas vazias ou em formatos fora do padrão DD/MM/AAAA | PENDENTE |
| CT-030 | Cronograma | Rejeitar edital onde Data Início Submissão > Data Fim Submissão | PENDENTE |
| CT-031 | Cronograma | Rejeitar edital onde Data Início Avaliação > Data Fim Avaliação | PENDENTE |
| CT-032 | Cronograma | Rejeitar edital onde Data Fim Submissão > Data Início Avaliação | PENDENTE |
| CT-033 | Cadastro Edital | Cadastrar novo edital com dados e cronograma válidos | PENDENTE |
| CT-034 | Cadastro Edital | Cadastro de edital sem permissão ROLE_ADMIN deve ser rejeitado | PENDENTE |
| CT-035 | Edição Edital | Editar edital existente alterando campos mutáveis com sucesso | PENDENTE |
| CT-036 | Edição Edital | Tentar editar edital inexistente no repositório deve falhar | PENDENTE |
| CT-037 | Edição Edital | Rejeitar edição de edital que viole as regras de cronograma | PENDENTE |
| CT-038 | Edição Edital | Edição de edital sem permissão ROLE_ADMIN deve ser rejeitada | PENDENTE |
| CT-039 | Listagem | Listar editais na área administrativa com dados cadastrados | PENDENTE |
| CT-040 | Listagem | Exibir mensagem adequada na listagem quando repositório estiver vazio | PENDENTE |
| CT-041 | Listagem | Listagem administrativa sem perfil ROLE_ADMIN deve ser rejeitada | PENDENTE |
| CT-042 | Listagem | Garantir imutabilidade da lista de editais retornada pelo serviço | PENDENTE |
| CT-043 | Interface CLI | Exibição condicional de opções do menu baseada no perfil do usuário logado | PENDENTE |

### Issue 2 – Gestão de Projetos (21 Casos)

| ID | Seção | Título | Status |
| :--- | :--- | :--- | :--- |
| CT-044 | 1. Título | Aceitar título válido e rejeitar valor em branco | PENDENTE |
| CT-045 | 2. Resumo | Aceitar resumo válido e rejeitar valor em branco | PENDENTE |
| CT-046 | 3. Palavras-chave | Aceitar e armazenar texto livre informado em Palavras-chave | PENDENTE |
| CT-047 | 4. Público-alvo | Aceitar público-alvo válido e rejeitar valor em branco | PENDENTE |
| CT-048 | 5. Área Temática | Aceitar valores do Enum AreaTematica e rejeitar inválidos | PENDENTE |
| CT-049 | 6. Campus | Aceitar valores do Enum Campus na submissão de projetos | PENDENTE |
| CT-050 | 7. ODS | Aceitar e converter lista com múltiplos ODS selecionados | PENDENTE |
| CT-051 | 7. ODS | Aceitar submissão com seleção de ODS vazia ("0") | PENDENTE |
| CT-052 | 8. Termo | Registrar e armazenar corretamente o aceite do Termo de Compromisso | PENDENTE |
| CT-053 | 9. Criação | Permitir criação de projeto por usuário com perfil ROLE_COORDENADOR | PENDENTE |
| CT-054 | 9. Criação | Rejeitar criação de projeto se o usuário não for coordenador | PENDENTE |
| CT-055 | 9. Criação | Associar e salvar o projeto ao coordenador criador no repositório | PENDENTE |
| CT-056 | 10. Edição | Permitir edição de todos os campos para projeto em status RASCUNHO | PENDENTE |
| CT-057 | 11. Edição | Permitir edição de projeto enquanto estiver em status EM_CORRECAO | PENDENTE |
| CT-058 | 12. Trava Status | Rejeitar tentativa de edição em projeto com status SUBMETIDO | PENDENTE |
| CT-059 | 12. Trava Status | Rejeitar tentativa de edição em projeto com status APROVADO | PENDENTE |
| CT-060 | 12. Trava Status | Rejeitar tentativa de edição em projeto com status REPROVADO | PENDENTE |
| CT-061 | 13. Segurança | Rejeitar edição quando o solicitante não for o coordenador autor do projeto | PENDENTE |
| CT-062 | 14. Listagem | Retornar apenas projetos pertencentes ao coordenador logado | PENDENTE |
| CT-063 | 15. Listagem Geral | Permitir ao Administrador (ROLE_ADMIN) listar todos os projetos do sistema | PENDENTE |
| CT-064 | 15. Listagem Geral | Rejeitar acesso à listagem geral para coordenadores sem perfil de Admin | PENDENTE |

### Issue 3 – Gestão de Membros e Planos de Trabalho (9 Casos)

| ID | Seção | Título | Status |
| :--- | :--- | :--- | :--- |
| CT-065 | 1. Adição de Membro | Adicionar membro com dados válidos | PENDENTE |
| CT-066 | 2. Remoção de Membro | Remover membro da equipe | PENDENTE |
| CT-067 | 3. Planos de Trabalho | Adicionar plano de trabalho dentro do limite permitido | PENDENTE |
| CT-068 | 3. Planos de Trabalho | Permitir cadastro até o limite de 4 planos | PENDENTE |
| CT-069 | 3. Planos de Trabalho | Rejeitar adição acima do limite de planos | PENDENTE |
| CT-070 | 1. Adição de Membro | Rejeitar membro com CPF inválido | PENDENTE |
| CT-071 | 1. Adição de Membro | Aceitar membro com CPF válido e único | PENDENTE |
| CT-072 | 1. Adição de Membro | Rejeitar adição de membro com CPF já cadastrado | PENDENTE |
| CT-073 | 4. Listagem | Listar membros da equipe com sucesso | PENDENTE |

### Issue 4 – Listagem de Projetos para Perfis Administrativos (20 Casos)

| ID | Seção | Título | Status |
| :--- | :--- | :--- | :--- |
| CT-074 | 1. Controle de Acesso e Visibilidade | Admin Geral visualiza todos os projetos sem restrição | PENDENTE |
| CT-075 | 1. Controle de Acesso e Visibilidade | Gestor/Diretor visualiza apenas projetos do próprio Campus | PENDENTE |
| CT-076 | 1. Controle de Acesso e Visibilidade | Gestor/Diretor não visualiza projetos de outros Campi | PENDENTE |
| CT-077 | 1. Controle de Acesso e Visibilidade | Gestor/Diretor visualiza apenas status pertinentes à sua etapa | PENDENTE |
| CT-078 | 1. Controle de Acesso e Visibilidade | Rejeitar acesso a projeto de outro Campus via manipulação de URL (IDOR) | PENDENTE |
| CT-079 | 1. Controle de Acesso e Visibilidade | Rejeitar acesso de perfil sem permissão administrativa | PENDENTE |
| CT-080 | 2. Filtros - Admin Geral | Filtrar projetos por Edital | PENDENTE |
| CT-081 | 2. Filtros - Admin Geral | Filtrar projetos por Campus | PENDENTE |
| CT-082 | 2. Filtros - Admin Geral | Filtrar projetos por Área | PENDENTE |
| CT-083 | 2. Filtros - Admin Geral | Filtrar projetos por Status | PENDENTE |
| CT-084 | 2. Filtros - Admin Geral | Filtrar projetos combinando múltiplos critérios | PENDENTE |
| CT-085 | 2. Filtros - Admin Geral | Retornar lista vazia para combinação de filtros sem resultado | PENDENTE |
| CT-086 | 2. Filtros - Admin Geral | Limpar filtros aplicados | PENDENTE |
| CT-087 | 3. Filtros - Gestor/Diretor | Ocultar/travar filtro de Campus para Gestor/Diretor | PENDENTE |
| CT-088 | 3. Filtros - Gestor/Diretor | Restringir opções do filtro de Status à etapa do Gestor/Diretor | PENDENTE |
| CT-089 | 4. Download de Arquivos | Admin Geral baixa anexo de projeto do qual não é dono | PENDENTE |
| CT-090 | 4. Download de Arquivos | Gestor/Diretor baixa anexo e plano de projeto do seu Campus sem ser dono | PENDENTE |
| CT-091 | 4. Download de Arquivos | Rejeitar download de arquivo de projeto fora do escopo via manipulação de URL (IDOR) | PENDENTE |
| CT-092 | 4. Download de Arquivos | Desabilitar botão de download quando projeto não possui arquivo | PENDENTE |
| CT-093 | 5. Estado Vazio | Exibir lista vazia para Gestor sem projetos no escopo | PENDENTE |
