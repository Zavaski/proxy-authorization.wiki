******Estudo de Caso - Proxy de Autenticação******

Descrição do Problema: Uma empresa possui um conjunto de aplicações que suportam as
diversas áreas da organização. Cada uma dessas aplicações, possui mecanismo próprio de
autenticação de seus usuários.
Neste modelo atual, quando um novo colaborador é contratado, o mesmo deve ser cadastrado
em cada um dos sistemas. O que dificulta o processo de manutenção de acessos quando os
usuários são despedidos, transferidos de setor ou mesmo esquecem suas senhas.
Logo, a empresa precisa de uma aplicação centralizadora que permita a gestão e controle de
acessos em todas as aplicações da plataforma. São considerados 2 atores, Usuário e
Administrador.

 RF01 – O analista com perfil Administrador, pode realizar o cadastro de Usuários e
outros Administradores.

 RF02 – O Administrador pode realizar o cadastro de Aplicações Satélite.

 RF03 – O Administrador pode cadastrar Telas de uma determinada Aplicação.

 RF04 – O Administrador pode cadastrar Funcionalidades de uma determinada Tela.

 RF05 – O Administrador pode cadastrar um Perfil de Usuário, onde constem as
Funcionalidades de Telas de uma Aplicação que um Usuário daquele perfil poderá
futuramente acessar.

 RF06 – O Administrador pode associar Usuários com determinados Perfis de Usuário.

 RF07 – Quando um Usuário se autenticar em uma Aplicação Satélite, esta deverá
acessar a Aplicação Central, fornecendo os dados do Usuário. O retorno será um XML
com o Perfil de Usuário para aquela determinada Aplicação Satélite e um Token com
validade de 30 minutos (período de tempo configurável no cadastro da Aplicação
Satélite).

 RF08 - A Aplicação Central deve armazenar o log de todos os acessos realizados,
solicitações de autenticações e mudanças de perfil dos usuários.

Artefatos: Para este estudo de caso é requisitado que seja realizada a Análise e Projeto do
Sistema, onde constam os seguintes artefatos:
 Protótipo de Tela da Aplicação Central
 Diagrama de Classes (Domínio)
 Diagrama de Classes (Arquitetura)
 Diagrama de Sequência (Fluxo de Autenticação completo)
 Diagrama de Componentes
 Diagrama de Implantação
Todos os artefatos devem ser elaborados e disponibilizados no GitHub