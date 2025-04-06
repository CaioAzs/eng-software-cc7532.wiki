#### Operações candidatas a serviços

| Operação                                                      | Tipo de Serviço | Modelo(s) To Be                                       |
|---------------------------------------------------------------|-----------------|-------------------------------------------------------|
| Verifica identificador da empresa no banco                    | Entidade        | Cadastro de funcionário                               |
| Insere o cadastro no banco                                    | Entidade        | Cadastro de funcionário e Cadastro de especialista    |
| Valida cadastro                                               | Tarefa          | Cadastro de funcionário, Cadastro de especialista, Login do usuário |
| Apresenta campos de Cadastro                                  | Tarefa          | Cadastro de funcionário e Cadastro de especialista    |
| Recebe mensagem de sucesso no cadastro e e-mail de confirmação| Tarefa          | Cadastro de funcionário e Cadastro de especialista    |
| Valida o documento do especialista                            | Tarefa          | Cadastro de especialista                              |
| Exibe Mensagem de Erro                                        | Utilitário      | Cadastro de funcionário, Cadastro de especialista, Login do usuário |
| Apresenta campos de Login                                     | Tarefa          | Login do usuário                                      |
| Redireciona para página principal                             | Tarefa          | Login do usuário                                      |
| Recebe mensagem de sucesso                                    | Tarefa          | Login do usuário                                      |
| Envia formulário semanal                                      | Tarefa          | Preenchimento de formulários                          |
| Envia lembrete de preenchimento                               | Tarefa          | Preenchimento de formulários                          |
| Armazena o formulário no banco                                | Entidade        | Preenchimento de formulários                          |
| Envia o formulário ao especialista                            | Tarefa          | Preenchimento de formulários                          |
| Recebe e-mail informando a disponibilidade do formulário      | Tarefa          | Preenchimento de formulários                          |
| Registra atividades no banco                                  | Entidade        | Cadastro de atividades pelo Especialista              |
| Recebe notificação de atividade cadastrada                    | Tarefa          | Cadastro de atividades pelo Especialista              |
| Verifica se existem janelas no horário                        | Tarefa          | Recomendação de Atividades                            |
| Lista as atividades padrões cadastradas no banco              | Entidade        | Recomendação de Atividades                            |
| Consulta API Google Calendar ou Outlook                       | Utilitário      | Recomendação de Atividades                            |
| Envia recomendações de atividades baseadas no tempo livre     | Tarefa          | Recomendação de Atividades                            |
| Preencher a agenda no horário determinado como ocupado        | Tarefa          | Recomendação de Atividades                            |
| Recebe notificações de atividades de bem-estar recomendadas   | Tarefa          | Recomendação de Atividades                            |
| Consulta relatórios disponíveis para análise                  | Entidade        | Envio de relatórios ao especialista                   |
| Envia uma notificação de formulários prontos para análise     | Tarefa          | Envio de relatórios ao especialista                   |
| Recebe notificação de novo formulário                         | Tarefa          | Envio de relatórios ao especialista                   |

