- Gerir permissões de utilizadores
    * `gerir_user`, acessível por Administradores
    * Administradores podem alterar o tipo de utilizador de algum outro utilizador, apagar contas de utilizadores e banir utilizadores de torneios em que estejam inscritos.
- Criação de utilizadores
    * `criar_user`, acessível por Participantes
    * Cada participante cria o seu utilizador 'base', e no caso de serem futuros Administradores, são promovidos posteriormente.

- Pagamento de torneios
    * `cobrar_pagamento`, acessível por Participantes
    * Feita apenas **antes** de cada torneio, por cada jogador que se inscreva. Administradores conseguem ver estes pagamentos em tempo real.

- Inscrição de equipas em torneios
    * `inscrever_torneio`, acessível por Participantes
    * Grupo de Participantes cria uma equipa, e a página da sua equipa é acessível a toda a gente.
- Consulta de resultados (atuais e anteriores) em tempo real
    * `resultados`, acessível por todos os utilizadadores (disponível na solução web)
    * Mostra os resultados atuais de todas as partidas dos diversos torneios.
- Consulta dos _brackets_ dos torneios
    * `brackets`, acessível a Administradores, visível por todos
    * Mostra os _brackets_ do torneio. Isto é, as partidas realizadas até ao momento, as partidas a serem realizadas, e as patidas que poderão ocorrer no futuro, dependendo do resultado de cada partida.
- _Display_ de patrocinadores na página de equipa
    * `adicionar_patrocinador`, acessível para Patrocinadores (editar), visível por todos
    * Patrocinadores adicionam o seu patrocínio à página de uma equipa que patrocinem.

### Links ###
> [Voltar atrás](../wiki/Home)