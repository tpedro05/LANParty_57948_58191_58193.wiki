##### Atores do sistema
- Espectadores
- Jogadores
- Patrocinadores
- Administradores

##### _Use Cases_
1. Autenticação
2. Pagamento de taxas de inscrição em torneios
3. Inscrição em torneios
4. criação de equipas
5. Visualização de resultados dos torneios a decorrer
6. Alteração de patrocínio para uma dada equipa

##### Ações comuns entre _use cases_
1. aa
##### Descrição de _use cases_
1. Autenticação
    - **Atores principais**: todos
    - **Comportamento normal**
        - Atores acedem à página de autenticação do serviço
        - Atores autenticam-se com o seu utilizadores
    - **Comportamento alternativo**
        - Caso o ator não faça autenticação, é considerado espectador, e tem menos funcionalidades disponíveis
        - Caso o ator se autenticar, pode ser um jogador, ou patrocinador, ou administrador
            - Se o ator for um jogador, pode inscrever-se em torneios e equipas
            - Se o ator for um patrocinador, pode patrocinar equipas já existentes
            - Se o ator for um administrador, pode gerir outros utilizadores, e diversos outros aspetos do sistema
2. Pagamento de taxas de inscrição em torneios
    - **tem de ser jogador, relação _include_ para _use case_ 1.**

[...]

6. Alteração de patrocínio para uma dada equipa
- **tem de ser jogador, relação _include_ para _use case_ 1; relação _extends_ para _use case_ 4**