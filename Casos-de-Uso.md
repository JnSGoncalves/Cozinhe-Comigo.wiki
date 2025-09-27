# 1\. [Casos de Uso](https://lucid.app/lucidchart/2a03efd0-6a7e-4027-8e75-af9ed7e12441/edit?viewport_loc=-800%2C101%2C4004%2C1471%2C0_0&invitationId=inv_cea4a518-160a-4eb1-a3b3-c0cacac43727):
<img width="1682" height="2018" alt="UC - CC" src="https://github.com/user-attachments/assets/8549bda1-9e87-404b-995c-4c6e2e02a43e" />

# 2. Tabela de Rastreabilidade: Requisitos vs Casos de Uso

|  |  |
| --- | --- |
| **Requisito** | **Casos de Uso** |
| RF1 | UC – 01 Realizar cadastro |
| RF4 | UC – 02 Visualizar receitas |
| RF6 | UC – 03 Filtrar receitas |
| RF12 RF13 | UC – 05 Gerenciar receita |
| RF2 | UC – 06 Realizar login |
| RF5 RF15 | UC – 07 Avaliar receita |
| RF16 RF17 | UC – 08 Gerenciar avaliação |
| RF8 | UC – 09 Exportar receita |
| RF7 | UC – 10 Favoritar receita |
| RF11 | UC – 04 Visitar perfis |
| RF3 | UC – 11 Publicar receita |

# 3. Descrição dos Casos de Uso

|  |  |
| --- | --- |
| Identificação | UC - 01 Realizar cadastro |
| Função | Permitir que um usuário novo se registre no sistema |
| Atores | Cozinheiro visitante |
| Pré-condição | O cozinheiro não possui conta no sistema |
| Pós-condição | Uma nova conta é criada e o usuário pode fazer login |
| Fluxo principal | 1. O cozinheiro acessa a página de cadastro  2. Preenche nome, e-mail, senha  3. Envia o formulário  4. Sistema valida dados  5. Cozinheiro é redirecionado para a página de login |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. E-mail já cadastrado: sistema notifica erro  Fluxo retorna ao passo 2 no fluxo principal |

|  |  |
| --- | --- |
| Identificação | UC - 02 Visualizar receitas |
| Função | Listar receitas disponíveis para visualização do usuário |
| Atores | Cozinheiro visitante e cozinheiro autenticado |
| Pré-condição | Cozinheiro acessa o sistema, existem receitas cadastradas. |
| Pós-condição |  |
| Fluxo principal | 1. O cozinheiro acessa o sistema  2. Sistema lista as receitas |
| Fluxo Alternativo |  |
| Fluxo Exceção | 1b. Nenhuma receita registrada: sistema notifica |

|  |  |
| --- | --- |
| Identificação | UC - 03 Filtrar receitas |
| Função | Filtrar receitas disponíveis por categoria |
| Atores | Cozinheiro visitante e cozinheiro autenticado |
| Pré-condição | O cozinheiro se encontra na página de listagem de receitas |
| Pós-condição | Lista de receitas é atualizada com o filtro aplicado |
| Fluxo principal | 1. O cozinheiro seleciona ícone do filtro  2. Cozinheiro aplica filtro  3. Sistema atualiza lista para refletir filtro aplicado |
| Fluxo Alternativo |  |
| Fluxo Exceção | 1a. Nenhuma receita registrada: sistema notifica |

|  |  |
| --- | --- |
| Identificação | UC - 04 Visitar perfis |
| Função | Permitir que um usuário visite o perfil de outro |
| Atores | Cozinheiro visitante e cozinheiro autenticado |
| Pré-condição | O usuário acessa a página de receita do usuário a ser visitado |
| Pós-condição | É carregada a página do usuário com todas suas receitas |
| Fluxo principal | 1. O cozinheiro acessa a página de receita  2. O cozinheiro clica no perfil do autor da receita  3. Sistema retorna a página do autor desejado |
| Fluxo Alternativo |  |
| Fluxo Exceção |  |

|  |  |
| --- | --- |
| Identificação | UC - 05 Gerenciar receita |
| Função | Editar ou excluir receita |
| Atores | Cozinheiro autenticado |
| Pré-condição | O usuário está logado no sistema |
| Pós-condição | Sistema atualiza receita |
| Fluxo principal | 1. O Cozinheiro acessa página da própria receita  2. Cozinheiro clica no botão “Editar”  3. Sistema carrega informações da receita de forma editável  4. Cozinheiro altera áreas desejadas  5. Cozinheiro clica em confirmar edição  6. Sistema atualiza dados da receita |
| Fluxo Alternativo | 2a. Cozinheiro clica em “Excluir”  3a. Sistema pede confirmação  4a. Cozinheiro confirma exclusão  5a. Sistema exclui receita do sistema |
| Fluxo Exceção | 6c. Dados inválidos: sistema notifica erros  Retorna para passo 4 no fluxo principal |

|  |  |
| --- | --- |
| Identificação | UC - 06 Realizar login |
| Função | Autentica o usuário no sistema |
| Atores | Cozinheiro visitante |
| Pré-condição | O cozinheiro possui conta no sistema |
| Pós-condição | O usuário é autenticado e tem acesso as funcionalidades do sistema |
| Fluxo principal | 1. O cozinheiro acessa a página fazer login  2. Preenche e-mail e senha  3. Envia o formulário  4. Sistema valida formulário  5. Sistema redireciona cozinheiro para a página de listagem re receitas |
| Fluxo Alternativo |  |
| Fluxo Exceção | 4a. Dados incorretos: sistema notifica erros  Retorna ao passo 2 do fluxo principal |

|  |  |
| --- | --- |
| Identificação | UC - 07 Avaliar receita |
| Função | Avaliar receita com uma nota de 1-5 e comentário |
| Atores | Cozinheiro autenticado |
| Pré-condição | Cozinheiro logado; Receita publicada |
| Pós-condição | Nova avaliação é criada, média da receita é atualizada |
| Fluxo principal | 1. O cozinheiro acessa receita  2. Cozinheiro clica em avaliar  3. O sistema mostra o formulário de avaliação  4. Cozinheiro seleciona uma nota de 1 a 5  5. Cozinheiro escreve comentário  6. Cozinheiro envia avaliação  7. Sistema atualiza média de avaliações |
| Fluxo Alternativo |  |
| Fluxo Exceção | 2a. Cozinheiro já avaliou receita: sistema redireciona cozinheiro para edição de avaliação (UC - 08)  6b. Limite de carácteres ultrapassado (200): sistema notifica erro; Cozinheiro retorna ao passo 4 no fluxo principal |

|  |  |
| --- | --- |
| Identificação | UC - 08 Gerenciar avaliação |
| Função | Editar e excluir avaliação |
| Atores | Cozinheiro autenticado |
| Pré-condição | Cozinheiro logado; Avaliação publicada |
| Pós-condição | Avaliação atualizada; sistema atualiza média |
| Fluxo principal | 1. O cozinheiro acessa receita  2. Cozinheiro clica em editar avaliação  3. O sistema mostra o formulário de avaliação preenchido  4. Cozinheiro seleciona uma nota de 1 a 5  5. Cozinheiro escreve comentário  6. Cozinheiro reenvia avaliação  7. Sistema atualiza avaliação média de avaliações |
| Fluxo Alternativo |  |
| Fluxo Exceção | 6a. Limite de carácteres ultrapassado (200): sistema notifica erro; Cozinheiro retorna ao passo 4 no fluxo principal |

|  |  |
| --- | --- |
| Identificação | UC - 09 Exportar receita |
| Função | Exporta receita em um arquivo PDF |
| Atores | Cozinheiro autenticado |
| Pré-condição | Cozinheiro logado; Receita publicada |
| Pós-condição | PDF criado e disponível para download |
| Fluxo principal | 1. O cozinheiro acessa receita  2. Cozinheiro clica em exportar  3. Sistema formata receita em PDF  4. Sistema inicia o download da receita |
| Fluxo Alternativo |  |
| Fluxo Exceção |  |

|  |  |
| --- | --- |
| Identificação | UC - 10 Favoritar receita |
| Função | Permitir que um cozinheiro salve receitas como favorita |
| Atores | Cozinheiro autenticado |
| Pré-condição | Cozinheiro logado; Receita publicada |
| Pós-condição | Receita recebe o flag de favorita |
| Fluxo principal | 1. O cozinheiro acessa a receita  2. Cozinheiro clica no ícone de favorito  3. Sistema aplica o flag de favorito à receita |
| Fluxo Alternativo |  |
| Fluxo Exceção | 2a. Receita já salva como favorita: Cozinheiro desmarca receita como favorita  3a. Sistema remove flag de favorita à receita |

|  |  |
| --- | --- |
| Identificação | UC – 11 Publicar receita |
| Função | Publica uma receita no sistema |
| Atores | Cozinheiro autenticado |
| Pré-condição | O cozinheiro está logado no sistema |
| Pós-condição | Uma nova receita é criada; |
| Fluxo principal | 1. O cozinheiro acessa criar receita 2. O sistema mostra o formulário de receita   3. Cozinheiro preenche título, ingredientes, modo de preparo e categoria  4. Cozinheiro adiciona imagens e/ou vídeos  5. Cozinheiro envia o formulário  6. Sistema registra nova receita |
| Fluxo Alternativo |  |
| Fluxo Exceção | 6a. Dados inválidos: sistema notifica erros  Retorna ao passo 2 no fluxo principal |