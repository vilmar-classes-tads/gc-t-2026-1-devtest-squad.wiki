**ID:** CT-01 ✅

**Título:** Tentativa de cadastro de servidor com dados válidos (Verificação de criptografia e perfis)

**Pré-condições:** 
* O sistema deve estar acessível.
* O usuário está na tela ou invocando o serviço de cadastro de servidores.
* Não possuir servidor cadastrado com os mesmos dados de teste.

**Dados:**
* Nome: Nome
* CPF: 12345678900
* E-mail: email@ifpe.edu
* Senha: senha123
* Campus: RECIFE
* Área de Formação: CIENCIAS_DA_SAUDE
* Titulação: MESTRADO

| Passo | Ação/Passos | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Usuário/Serviço preenche os dados obrigatórios do servidor (incluindo a senha "senha123"). | Os dados são preenchidos corretamente. |
| 2 | É executada a ação de cadastrar o servidor no sistema. | O sistema realiza o cadastro, criptografa a senha (garantindo que não seja salva como "senha123") e atribui automaticamente os perfis `ROLE_COORDENADOR` e `ROLE_AVALIADOR` ao servidor. |

**Resultado**: 
Criação de usuário concluída com sucesso