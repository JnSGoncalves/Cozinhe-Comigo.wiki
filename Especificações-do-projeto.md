# 1\. Modelo de Processo de Software

O processo utilizado será uma versão modelo de desenvolvimento incremental, onde cada entrega incluirá uma nova funcionalidade do software, assim complementam as entregas anteriores, cremos que esse seja o modelo mais adequado para um desenvolvimento ágil

# 2\. Stakeholders

| __Papel__ | __Interesse no sistema__ |
| --- | --- |
| Chefes de cozinha | Publicar e encontrar receitas; Divulgação de seu trabalho através das suas receitas cadastradas |
| Cozinheiros inexperientes | Encontrar receitas simples; Encontrar uma plataforma que facilite o aprendizado de novas receitas |
| Empresas de alimentos | Divulgação da marca através de anúncios |
| Desenvolvedores | Desenvolver e vender o sistema |

# 3\. Perguntas de Entrevista para stakeholders

| __Stakeholder__ | __Perguntas__ |
| --- | --- |
| Chefes de cozinha | O que você gostaria de ver sobre outros chefes |
| Chefes de cozinha | Como você gostaria de publicar suas receitas |
| Chefes de cozinha | Você usa alguma plataforma para compartilhar as suas receitas atualmente? Quais dificuldades você enfrenta utilizando-as? |
| Cozinheiros inexperientes | Quais categorias de receitas você gostaria de ver? |
| Cozinheiros inexperientes | Quais dificuldades você enfrenta ao buscar por receitas? |
| Cozinheiros inexperientes | O que poderia facilitar o seu aprendizado de novas receitas? |
| Empresas de alimentos | Que tipo de público você deseja alcançar? |
| Empresas de alimentos | Quais métricas de desempenho você mais considera ao avaliar o sucesso de uma campanha publicitária? |
| Empresas de alimentos | De que forma gostaria de divulgar suas marcas? |
| Chefes de cozinha | De que forma você gostaria de receber feedbacks sobre suas receitas |
|     |     |

# 4\. Requisitos Funcionais (RF)

- RF1: O sistema deve permitir o cadastro de usuários com dados pessoais (nome, endereço de e-mail, senha, foto de perfil (opcional) e biografia (opcional)).
- RF2: O sistema deve permitir que um usuário cadastrado possa fazer login (com e-mail e senha) e logout no site.
- RF3: O sistema deve permitir, a um usuário autenticado, a publicação (título, ingredientes, instruções de preparo, definição de categoria de receita, imagem, vídeo de preparo (opcional), rendimento da receita em porções, definição de visibilidade (público ou privado)).
- RF4: O sistema deve exibir uma listagem das receitas públicas para usuários visitantes e autenticados.
- RF5: O sistema deve permitir que usuários autenticados crie e edite suas próprias avaliações às receitas com uma nota (1 a 5 estrelas) e comentário.
- RF6: O sistema deve permitir que usuários filtrem a listagem de receitas por categorias.
- RF7: O sistema deve permitir que usuários autenticados salvem receitas como favoritas.
- RF8: O sistema deve permitir que um usuário exporte uma receita para um arquivo PDF.
- RF9: O sistema deve permitir que um usuário autenticado cadastre uma lista de categorias de receita (utilizado para recomendações) que o interessam.
- RF10: O sistema deve recomendar receitas para um usuário autenticado com base em seus interesses.
- RF11: O sistema deve permitir que os usuários visitem a página de receita de usuários autenticados que possuem ao menos uma receita pública cadastrada.
- RF12: O sistema deve permitir, a um usuário autenticado, a edição de suas próprias receitas no sistema.
- RF13: O sistema deve permitir, a um usuário autenticado, a exclusão de suas próprias receitas no sistema.
- RF14: O sistema deve possuir espaços pré-definidos para a exibição de anúncios.
- RF15: O sistema deve permitir que usuários autenticados criem seus comentários.
- RF16: O sistema deve permitir que usuários autenticados editem seus comentários.
- RF17: O sistema deve permitir que usuários autenticados excluam seus comentários.

# 5\. Requisitos Não Funcionais (RNF)

| Adequação Funcional |     |
| --- | --- |
| Eficiência de Desempenho | RNF1: O tempo de resposta do sistema para qualquer requisição deve ser inferior a 2 segundos sob carga normal de até 100 usuários simultâneos.<br><br>RNF2: A página inicial de listagem deve ser carregada em menos de 4 segundos em uma conexão 4G |
| Compatibilidade | RNF3: O sistema deve ser compatível com as últimas atualizações dos navegadores modernos (Chrome, Edge, Firefox, Safari). |
| Usabilidade | RNF4: Um usuário deve ser capaz de realizar o cadastro, login e publicação de uma receita em menos de 10 minutos.<br><br>RNF5: O sistema deve fornecer mensagens de erro claras que guiem o usuário a corrigir ações. |
| Confiabilidade | RNF6: O sistema deve ter disponibilidade mínima de 99,9% durante o mês. |
| Segurança | RNF7: Todas as senhas devem ser armazenadas com hash criptográfico.<br><br>RNF8: Todas as comunicações entre o cliente e o servidor devem ser criptografadas utilizando o protocolo HTTPS. |
| Manutenibilidade | RNF9: O código deve ser detalhadamente documentado para facilitar a compreensão de todas as funcionalidades do sistema.<br><br>RNF10: A arquitetura deve ser modular, de forma que a manutenção de uma função não prejudique o funcionamento de outra. |
| Portabilidade | RNF11: O sistema deve poder ser implantado em servidores Linux e Windows. |

# 6\. Regras de Negócio

- RN1: Apenas usuários logados podem publicar, avaliar e salvar receitas. (RF3)
- RN2: Um usuário só pode editar e excluir receitas publicadas por ele mesmo. (RF3)
- RN3: Receitas devem ter ao menos uma categoria, um título (Mínimo 4 caracteres), 2 ingredientes listados e três instruções de preparo cadastrados (cada um contendo no mínimo 10 caracteres). (RF3)
- RN4: A média de avaliações de uma receita deve ser calculada automaticamente e exibida. (RF5)
- RN5: Um usuário autenticado pode fazer apenas uma avaliação em qualquer receita. (RF5)

# 7\. Restrições Técnicas

- RT1: O front-end deve ser desenvolvido utilizando o framework React.js e a linguagem e programação TypeScript.
- RT2: O back-end deve ser desenvolvido em C#.
- RT3: O banco de dados SQL Server deve atuar como o repositório de dados.
- RT4: O controle de versionamento e documentação deve ser feito com o uso do GitHub.

# 8\. [Casos de Uso](https://lucid.app/lucidchart/2a03efd0-6a7e-4027-8e75-af9ed7e12441/edit?viewport_loc=-800%2C101%2C4004%2C1471%2C0_0&invitationId=inv_cea4a518-160a-4eb1-a3b3-c0cacac43727):
<img width="1682" height="2018" alt="UC - CC" src="https://github.com/user-attachments/assets/8549bda1-9e87-404b-995c-4c6e2e02a43e" />
