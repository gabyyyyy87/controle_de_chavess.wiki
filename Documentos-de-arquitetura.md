# 1.0 Introdução 
## 1.1 Finalidade
Este documento possui como finalidade mostrar a parte da arquitetura dessa aplicação web que irá ajudar com a organização do local de trabalho e estudos. 
## 1.2 Escopos
este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto 
# 2.0 Visão dos Casos de Uso
![unnamed](https://github.com/gabyyyyy87/controle_de_chavess/assets/147503184/be39e31a-b357-4a39-bb18-fb30ed34cf76)

## 2.1 Atores de Casos de Uso
|Ator|Descrição |
|----------|----------|
|Aluno|O aluno irá registrar quando pegar, transferir e fizer a devolução da chave e poderá consultar seus dados|
|Professor|O professor irá autorizar o uso da chave, transferir cadastrar novas chaves e poderá consultar a posse da chave e registrar quando pegar e devolver a chave|
|Coordenador|O coordenador irá autorizar o uso da chave, transferir, cadastrar novas chaves, remover chave e poderá consultar os dados dos usuários.|
|Vigilante|O Vigilante irá listar devolução pendente, cadastrar entrega e devolução da chave|
## 2.2 Descrições de Casos de Uso
|Caso de uso |Descrição|
| ----------| ---------- |
|UC01- Transferir a chave|Transferir a posse da chave para outro usuário|   
|UC02- Pesquisar posse da chave|Pesquisar o usuário em que a chave de certo departamento está sendo utilizada|
|UC03- Cadastrar entrega da chave |Cadastrar a posse da chave para o usuário que está a utilizando |
|UC04- Devolução de uma chave|Cadastrar a devolução de uma chave|
|UC05- sobre a posse das chaves|Cadastrar novas chaves, remover chaves e editar dados sobre a chave
# 3.0 Visão lógica
## 3.1 Classe
![Diagrama de classes drawio drawio](https://github.com/gabyyyyy87/controle_de_chavess/assets/147503184/f73a928d-2652-4a33-b267-3c790af4a329)
  
## 3.2 Colaboração entre Classes
O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
###  3.2.1 Cartão CRC
![Captura de tela de 2023-11-28 13-36-46](https://github.com/gabyyyyy87/controle_de_chavess/assets/147503184/364089ff-9f15-4329-8564-46b5f27e39fb)
### 3.2.2 Lógica das Responsabilidades
Classe: Posse 

Responsabilidade: cadastrar() - Cadastrar a posse de uma chave para um usuário.

* Criar um objeto usuário com os dados recebidos.
* Criar um objeto chave com os dados recebidos.
* Verificar se o usuário e chave existem.
* Verificar se a chave está disponível para uma nova posse.
* Verificar se o usuário tem autorização para receber a posse da chave.


Responsabilidade:emAberto() -Listar as chaves não devolvidas.

* verificar a posse das chaves com data de devolução pendentes
* verificar usuário que está com a posse da chave
 
Responsabilidade:retirar() 

Responsabilidade:transferir(usuario) -Transferir a posse de um usuário pra outro

* Verificar o cadastro do usuário
* Verificar se ele tem autorização
* Verificar quem está com a posse atual
* Retirar a posse desse atual usuário
* Cadastrar o novo usuário

Responsabilidade:pesquisar(chave) - Pesquisar com quem a chave se encontra 
  
* Verificar se a chave está cadastrada
* Verificar se a posse está aberta






