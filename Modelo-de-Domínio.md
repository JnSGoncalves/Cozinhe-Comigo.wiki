# Modelo de Domínio

<img width="900" height="435" alt="image" src="https://github.com/user-attachments/assets/cd633382-966a-4a82-9f40-59edc713aa6a" />


# Rastreabilidade das Classes Conceituais

| **Classe** | **Atributos** | **Requisitos Funcionais** | **Casos de Uso** |
| --- | --- | --- | --- |
| Cozinheiro | Nome, e-mail, senha, foto de perfil, biografia, data de cadastro | RF1, RF2, RF3, RF5, RF7, RF9, RF10, RF11, RF12, RF13, RF15, RF16, RF17 | UC - 1<br>UC - 4<br>UC - 6 |
| Receita | Titulo, categoria, ingredientes, modo de preparo, imagem, vídeo, porções, visibilidade, média, data de publicação | RF3, RF4, RF5, RF6, RF7, RF8, RF10, RF11, RF12, RF13, RF15, RF16, RF17 | UC - 11<br>UC - 10<br>UC - 2<br>UC - 3<br>UC - 5<br>UC - 9 |
| Avaliação | Nota, comentário, data da avaliação | RF5 | UC - 7<br>UC - 8 |

# Relacionamento entre Classes e Regras de Negócio

<div class="joplin-table-wrapper"><table><tbody><tr><th><p><strong>Relacionamento</strong></p></th><th><p><strong>Multiplicidade</strong></p></th><th><p><strong>Regra de Negócio</strong></p></th></tr><tr><td><p>Cozinheiro --- Receita</p></td><td><ol><li>Um cozinheiro pode criar nenhuma ou várias receitas</li></ol></td><td><p>RN2</p></td></tr><tr><td><p>Cozinheiro --- Avaliação</p></td><td><ol><li>Um cozinheiro pode fazer nenhuma ou várias avaliações</li></ol></td><td><p>RN5</p></td></tr><tr><td><p>Avaliação --- Receita</p></td><td><ol><li>Uma receita pode receber nenhuma ou várias avaliações</li></ol></td><td><p>RN5</p></td></tr></tbody></table></div>