### Atores do sistema
- Espectadores
- Jogadores
- Patrocinadores
- Administradores

### _Use Cases_
1. Registro
2. Autenticação
3. Pagamento de taxas de inscrição em torneios
4. Inscrição em torneios
5. Criação de equipas
6. Inscrição em equipas
7. Visualização de resultados dos torneios a decorrer
8. Adição de patrocínio a um participante
9. Alteração de patrocínio para uma dada equipa


### Ações comuns entre _use cases_
1. aa

### Descrição de _use cases_
1. Registro
    -**Atores principais**: Jogadores
    -**Comportamento normal**
       - O Ator acede à página de Registro
       - O Ator preenche as informações necessárias para o registro
       - O Ator cria um utilizador
    -**Comportamento alternativo**
       - Caso o ator não preencheu todos os campos necessários ou alguma informação é imprópria/inválida, o utilizador não é criado
       - Um admistrador pode gerir a conta de um jogador, modificar e eliminar a conta.
       - Um admistrador pode promover utilizador para admistrador. 
2. Autenticação
    - **Atores principais**: Jogadores e Admistradores
    - **Comportamento normal**
        - Atores acedem à página de autenticação do serviço
        - Atores autenticam-se com o seu utilizador
    - **Comportamento alternativo**
        - Caso o ator não faça autenticação, é considerado espectador, e tem menos funcionalidades disponíveis
        - Caso o ator se autenticar, pode ser um jogador ou administrador
            - Se o ator for um jogador, pode inscrever-se em torneios e equipas
            - Se o ator for um administrador, pode gerir outros utilizadores, e diversos outros aspetos do sistema
3. Pagamento de taxas de inscrição em torneios
 - **Atores principais**: Jogadores
    - **Comportamento normal**
        - O Ator inscreveu-se no torneio.
        - É pedido que o ator pague as taxas de inscrição atravéz do método de pagamento pedido.
        - Após o pagamento o ator ficou inscrito no torneio.
    - **Comportamento alternativo**
        - Caso o ator não pague a taxa de inscrição no prazo fornecido, não é realizada a inscrição.
        - Dependendo do tipo de torneio inscrito o valor da taxa pode variar.
    **tem de ser jogador; relação _include_ para _use case_ 1.**
4. Inscrição em Torneios
 - **Atores principais**: Jogadores
    -**Comportamento normal**
       - O ator acede a página de Inscrição em Torneios
       - O ator escolhe o torneio que dejesa participar
       - Após pagar as taxas de inscrição, o ator fica inscrito no torneio.
    -**Comportamento Alternativo**
       - O ator pode inscrever-se em vários torneios.
       - Cada torneio têm requisitos diferentes.
       - Existem torneios que é necessário um número mínimo de jogadores em um equipa e torneios que apenas um jogador pode se inscrever.
       - Se o ator pretende se inscrever no torneio com a sua equipa, o mesmo têm que ser o dono da equipa para poder realizar a inscrição.
5. Criação de Equipas
 - **Atores principais**: Jogadores
    -**Comportamento normal**
       - O Ator acede a página de criação de equipa
       - O Ator seleciona um nome único e uma imagem para a equipa.
       - A equipa é criada com sucesso.
    -**Comportamento Alternativo**
       - Se a equipa contenha um nome ou uma imagem impróprios/inválido, a mesma não é criada.
       - Uma equipa pode ser removida por um admnistrador.
       - O Ator que cria a equipa é definido como lider/dono e pode aceitar membros, inscrever a equipa em torneios e modificar a equipa.
       - O Ator pode convidar jogadores para a sua equipa.
6. Inscrição em Equipas
 - **Atores principais**: Jogadores
    -**Comportamento normal**
       - O Ator acede a página Inscrição em Equipas
       - O Ator seleciona a equipa onde vai se inscrever
       - O lider da equipa aceita o pedido de inscrição do ator
       - O Ator é inscrito na equipa
    -**Comportamento Alternativo**
       - O lider da equipa pode aceitar ou recusar a inscrição do ator, caso recuse o ator não fica inscrito na equipa.
       - O Ator pode sair a qualquer momento da equipa que se inscreveu.
       - Caso o ator já tenha sido convidado para uma equipa, o mesmo pode aceitar o pedido na página de Inscrição em Equipas e ficar assim inscrito na mesma.
7. Visualização de resultados dos torneios a decorrer
 - **Atores principais**: Todos
    -**Comportamento normal**
       - O Ator acede a página de Torneios.
       - O Ator seleciona o torneio que dejesa vizualizar.
       - O Ator visualiza o resultado e informações do torneio.
    -**Comportamento Alternativo**
       - Na página do resultado do torneio, o ator consegue ver todos os participantes no torneio.
       - Caso o ator selecione um participante, o mesmo pode visualizar as informações do seu perfil e resultados nos torneios onde estão inscritos.
       - Um participante neste caso pode ser uma equipa ou um jogador.
       - Se o ator for um admistrador, pode alterar as informações do torneio selecionado.
8. Adição de patrocínio a um participante
 - **Atores principais**: Patrocinador
    -**Comportamento normal**
       - O Ator vai aceder a página Patrocinar
       - O Ator seleciona o(s) participante(s) ou torneios que deseja patrocinar, onde os participantes podem ser equipas ou jogadores.
       - O Ator irá preencher um formulário com as informações relevantes ao patrocínio.
       - Esse formulário será enviado para ser aceite por um admistrador.
    -**Comportamento Alternativo**
       - O patrocínio têm que ser validado por um admistrador, assim pode ser recusado pelo admistrador.
       - O Ator pode patrociniar vários participantes ao mesmo tempo.
9. Alteração de patrocínio para um participante
 - **Atores principais**: Admistradores
    -**Comportamento normal**
       - O Ator acede á página de Pedidos de Patrocinios
       - O Ator recusa ou aceita os pedidos de patrocinios existentes na página.
    -**Comportamento Alternativo**
       - Caso o patrocino não é aceite, não é realizada qualquer ação.
       - Caso o patrocinio seja aceite, é adicionado à página de informações do participante.
       - Caso o ator deseja remover um patrocinio já aceite, é possível realizar essa ação
    **tem de ser jogador; relação _include_ para _use case_ 1; relação _extends_ para _use case_ 4**