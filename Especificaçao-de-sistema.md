# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ 
# ESCOLA POLITÉCNICA


ActiveAge: aplicação para melhorar a saúde e o bem-estar de idosos


## Equipe (engenheiro e desenvolvedores):		
   Prof. Radamés Pereira
   Estudante. Jorge Angel Bravo Prado


### Chapecó, 13 de outubro de 2023.


# 1. Introdução
## 1.1	Resumo do Projeto

A ActiveAge é uma aplicação inovadora que se dedica a aprimorar a qualidade de vida dos idosos, oferecendo uma solução abrangente para promover a saúde e o bem-estar em todas as fases do envelhecimento. Uma das características distintivas dessa aplicação é a capacidade de fornecer programas de exercícios personalizados, adaptados às necessidades individuais dos usuários. Cada programa é acompanhado de instruções detalhadas e vídeos demonstrativos, o que torna mais fácil para os idosos manterem-se ativos, independentemente de seu nível de condicionamento físico ou mobilidade.   
Além disso, a ActiveAge vai além dos programas de exercícios, fornecendo lembretes uteis para garantir que as sessões de exercícios e os cuidados com a saúde sejam mantidos regularmente. Isso é particularmente importante, uma vez que a consistência desempenha um papel fundamental na melhoria da saúde e na prevenção de problemas relacionados á idade, como a perda de força e a mobilidade reduzida. A aplicação também oferece recursos para idosos usuários acompanharem seu progresso ao longo do tempo, o que é motivador e ajuda a manter o foco na saúde. Além disso, a ActiveAge oferece um espaço de comunidade, onde os idosos podem se conectar com outros membros para compartilhar experencias, dicas e obter apoio social. A criação de uma rede de apoio é crucial para o bem-estar mental e emocional, tornando a jornada de envelhecimento mais saudável, ativa e gratificante. Em última análise, a ActiveA	ge visa ser uma ferramenta vital para promover a independência, a mobilidade e a saúde geral dos idosos, contribuindo para uma vida mais longa e saudável.

@enduml

![usecase](https://github.com/piola2099/engenharia/blob/69d5db3a1865b024f43ad0ee9f641ba77667eea5/VLF1YXin3BtdAtGEx3zijjr2IfUM3UnTiPM9YYsvjYU4_PlIGsbXZxtiTNwi8yUPKYYz6EJtB3szUNDRAkOQMNp4j5gjOUCgdsWp4Dp00uMZPXIlWB33wTKJ42ZSKRovjuVWjS1sFhJCRzVmbehBF7sVlYbuX4qAxB2LCxg6dORn0k8-emmabI.png)

@startmindmap

* ActiveAge - Melhorando a Saúde e o Bem-Estar dos Idosos

** Descrição da Aplicação
*** Solução abrangente para idosos
*** Exercícios personalizados
*** Lembretes úteis

** Recursos Principais
*** Programas de exercícios personalizados
**** Instruções detalhadas
**** Vídeos demonstrativos
*** Acompanhamento de progresso
*** Conexão com a comunidade
**** Compartilhando experiências
**** Suporte social
*** Registro de informações de saúde
**** Monitoramento médico

** Benefícios
*** Promove independência
*** Melhora mobilidade
*** Bem-estar geral
*** Reduz risco de quedas
*** Apoio social

** Design Amigável para Idosos
*** Exercícios de baixo impacto
*** Opções de acessibilidade
*** Facilidade de uso da tecnologia

** Resultados Desejados
*** Vida mais longa e saudável
*** Jornada de envelhecimento ativa e gratificante

@endmindmap
 ## 1.2	Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)
O desenvolvimento da aplicação ActiveAge utilizará as seguintes tecnologias e ferramentas:

Linguagem de Programação: Node.js e TypeScript serão as linguagens principais para o desenvolvimento, proporcionando um código mais robusto e de fácil manutenção.
Framework de Front-End: Vue.js será empregado para criar a interface do sistema, aproveitando sua capacidade de construir interfaces de usuário interativas.
Framework de Back-End: Express.js será utilizado como o framework do lado do servidor para facilitar o desenvolvimento das API's e lógica de negócios.
Banco de Dados: O PostgreSQL será o sistema de gerenciamento de banco de dados escolhido para armazenar e gerenciar os dados do sistema.
Ferramentas de Desenvolvimento: Para a gestão do código-fonte e colaboração entre a equipe, serão usadas ferramentas de controle de versão, como Git e GitHub.

## 1.3	Plataforma de operação (O equipamento do cliente/usuário do sistema)
Os usuários do aplicativo ActiveAge poderão acessá-lo a partir de diversos dispositivos, incluindo computadores, tablets e smartphones. A plataforma de operação abrange:


Dispositivos de Acesso: O sistema estará acessível através de navegadores web em computadores desktop, bem como em dispositivos móveis, permitindo uma ampla gama de dispositivos para os usuários finais.
Sistemas Operacionais: O sistema será compatível com os principais sistemas operacionais, como Windows, macOS, Linux, Android e iOS.
Navegadores Web: Será otimizado para funcionar perfeitamente nos principais navegadores, como Google Chrome, Mozilla Firefox, Safari e Microsoft Edge.
Conexão à Internet: A operação do sistema dependerá de uma conexão à internet para acessar os recursos centralizados e as funcionalidades de sincronização.







## 1.5	Perspectiva do produto

### 1.5.1	Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
O aplicativo ActiveAge terá diversos modos de operação, permitindo flexibilidade de acesso e uso. Estes modos incluem:

Front-End Web: Os usuários poderão acessar o sistema a partir de navegadores web em seus dispositivos, seja em computadores ou dispositivos móveis.
Aplicativo Móvel: Está prevista a disponibilização de um aplicativo móvel para sistemas Android e iOS, proporcionando uma experiência otimizada em dispositivos móveis.
Acesso Stand-Alone: O sistema também será acessível de forma autônoma, não exigindo necessariamente uma conexão constante à internet para funcionalidade básica. Os dados podem ser sincronizados quando a conexão estiver disponível.

## 1.6	Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)
O aplicativo ActiveAge desempenhará as seguintes funções principais:

R1.1 - Criação e Modificação de Plano de Exercícios: Os usuários poderão criar e modificar planos de exercícios e salvar eles numa agenda pessoal.
R1.2 - Alocação de Recursos, Salas e Professionais: O sistema permitirá a alocação de recursos, salas e professionais para seus treinamentos diários.
R1.3 - Notificações e Lembretes: Os usuários receberão notificações e lembretes para anunciando a hora e o plano de exercícios de cada dia.
R1.4 - Sincronização com  o Calendário Pessoal: O sistema será capaz de sincronizar com o calendário pessoal dos usuários.
R1.5 - Visualização e Busca: Os usuários poderão visualizar suas agendas e buscar seus plano de treino.
R1.6 - Prevenção de Conflitos: O sistema ajudará na detecção de possíveis conflitos, como são repetição do mesmo exercício no mesmo plano de treino.

## 1.7	Características dos usuários (identificação da deficiência  dos usuários para a criação ou melhora do plano de treino de acordo com suas limitações )


As características dos usuários esperados para o aplicativo ActiveAge variarão, incluindo:


Deficiência ou limitação: os usuários terão que ingressar as especificações corretas no aplicativo para a criação de seu plano.
Permissão de Acesso: A permissão de acesso pode variar de acordo com a capacidade mental do usuário.
Frequência de Uso: A frequência de uso pode variar de uso diário a esporádico, dependendo das necessidades dos usuários.
Nível de Instrução: Os usuários podem variar desde níveis de ensino médio até doutorado.

### 2.2.1	Diagramas de casos de uso (Modelo UML de Casos de Uso)

![usecase](https://github.com/piola2099/engenharia/blob/683ddd1f71517fed701fd3e4e698bb3d6db7ff98/TL79QWCn3BtxAqHEpI6_K192AGCfX0pqheurhiXO2hAdTA7_NjkXq0xjHLXlqUPjocXvZfDpE6GrM7LUawu04t1zVSCx7rauPKElrcYiY7CJZHcoWd5upk3PQCYiujAPvOA64Iuud35GdzycWaexLoDAA7bVQb94-71mRGYRpItS73Hqil.png)
@startuml

actor "Idoso" as idoso
actor "Administrador" as admin

left to right direction
skinparam packageStyle rect

rectangle Sistema {
  idoso --> (LogIn)
  idoso --> (VisualizarExercicios)
  idoso --> (ConfigurarPerfil)
  idoso --> (IniciarSessao)
  idoso --> (RegistrarProgresso)
  idoso --> (ConfigurarLembretes)
  idoso --> (ConectarComunidade)

  admin --> (GerenciarPerfis)
  admin --> (MonitorarAtividades)
}

@enduml

![usecase](https://github.com/piola2099/engenharia/blob/683ddd1f71517fed701fd3e4e698bb3d6db7ff98/PP4nRiCm34LtdeAZSmLxQ9OE7TgXHhiJCfCoe4M1KZBqDZr0fsvTVR7ASL8OoIQ9_tr-V6rp8I_7KG7E9u3sAKeGSioSPVg97SWEcxTy91V3q_IbCjZ31ii7HspwwNi3YEspvU8L6ZbElvXSOf14sjNPZFUi789Oh18-i8UwmcuygiihayhdMj.png)
@startuml

start

:Iniciar sesión;
if (Usuario válido?) then (Sí)
  :Mostrar menú principal;
  if (Seleccionar ejercicio) then (Sí)
    :Realizar ejercicio;
    if (Ejercicio completado?) then (Sí)
      :Registrar progreso;
    else (No)
      :Volver a intentar ejercicio;
    endif
  else (No)
    :Salir de la aplicación;
  endif
else (No)
  :Mostrar mensaje de error;
endif

stop

### Diagrama de atividades

![](https://www.plantuml.com/plantuml/img/NO_12i8m38RlUGgVOxjiYCXWWYXuhsjM0ci3QIiYVNZJeWSzvak__q-7c8oax3U0CbcENA0Hw6PsK-YXkr7CPgENaSCJPQ65E2hUSrZ9PJ5oHbbfKpG5NHgvOeo6TRwWevZg2s4dIld7cz7V1HD-qd3HtZtx7CWQY_ttdXsKqNeABSgo5EYEA1XgLQkk_ea39TRGCT6Z-Kh_FHWmsFhLDm00)
@startuml

|Idoso|
start
:LogIn;
:VisualizarExercicios;
:ConfigurarPerfil;
:IniciarSessao;
:RegistrarProgresso;
:ConfigurarLembretes;
:ConectarComunidade;
|Idoso| 
|Administrador|
:GerenciarPerfis;
:MonitorarAtividades;
|Administrador|

@enduml

### Casos de uso Expandidos
![](https://www.plantuml.com/plantuml/img/VPFFQjn03CRlynGYf-QG5-WX98HI5X9Okf2xuf5TDUEHaSOXsvAdoYFanQePxv-OGi4iivBr6-dxv1ihg6KUKmZO5L6us4GnkG0qu7ewXc_Zo9cjA4RHbiOQ2I5HNw08A0y_2qHMwWfB3lRCUKB54IRidd6WNTadWfeEeVvY7lp_pfaq8lm9i5m8LrVNyELUXas-XA-moTmnAXWPVxnd87yIs5Arhdbacp7nRzHlhwITrubLn2Cf92z0Y0JqwvZoNcsIp4-9R0swazppC2lgbhJdL24F4hddpZj929nxqH6xrb7qVgRstffow7n7PYYVHvapdiPPTRIk_q53qrktAeCwfK5EKPYMiC3UHRKv5NV6_WSyZtLFuvDIeIRFELpD4OteXbTzze09VSn_CTKzlPDnpXmnKgLiVOtyJdUyMkGQTSUqSvQpYsVavmnIrFcpsrKl2ivloxJmlvDIha8ryLkBv-NJWzJK9ZqHLe07DzL7GBqj_D8QjCN1GnXyfOy9R-wausVWMmWtb6FzCFu2)
@startuml

actor "Idoso" as idoso
actor "Administrador" as admin

left to right direction
skinparam packageStyle rect

rectangle Sistema {
  idoso --> (LogIn) : Iniciar sesión en el sistema
  idoso --> (VisualizarExercicios) : Ver lista de ejercicios disponibles
  idoso --> (ConfigurarPerfil) : Modificar la información del perfil
  idoso --> (IniciarSessao) : Iniciar una sesión de ejercicios
  idoso --> (RegistrarProgresso) : Registrar progreso y resultados de ejercicios
  idoso --> (ConfigurarLembretes) : Configurar recordatorios y alarmas
  idoso --> (ConectarComunidade) : Participar en la comunidad y comunicarse con otros usuarios

  admin --> (GerenciarPerfis) : Administrar perfiles de usuarios
  admin --> (MonitorarAtividades) : Monitorar actividades y progreso de usuarios
}

@enduml
## 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio
### Modelo de classes de analise 
![](https://www.plantuml.com/plantuml/img/ZLJBReCm4Bpp5LPFUJI7Nb4LfMeYDL8FLQEUAsDlg2FmehNffUg_TmsOG4Ybv1HsnZF3xfgDyv9yNHP9eWhfdDXhT2X-4Y5MHgV2M1_-MYmpWbGSF1cRXmfeUOPpi40uX2jm_AonpWe8pxBmDSc-yXljddHfh76Uf4QwmLOX4U2k0EK9hL5dqrxom79GobQiThKaWouLhrn-RDvktGGQ6aF4Ht42x_FgZu4byvIHT01dqCuwdtsRVPwA3B40QGCJCn_wipi1AJw3RcjSnU6v4MusxvnxDBWk2V8c1RqHvXmFBmpkHTK1gOWKLlf6eyDnXVPeScuulGDtJ4kFeGaJ4HgYNP3XYVLOavikwHdBsXgU_lIT8rLodbpIHuj7Njhkre07XU5sJuZ_2ewcCsicc8utw8hubKCN1ltcz3EuOH4rE4McOhAThc0SIQjp1FN5gx-LlhaA45tsPtqcruNdX5EjuJmckKgmJfv6mHgt5wJeo4BjdLwj5dsmlZIIJ-BLMJ1mzt3N3cnI7NLqWlPDJ98DM1q-BNy0)
@startuml

class Idoso {
  -id: int
  -nombre: String
  -edad: int
  -genero: String
  -peso: double
  -altura: double
}

class Administrador {
  -id: int
  -nombre: String
  -correoElectronico: String
}

class Sistema {
  -usuarios: List<Idoso>
  -administradores: List<Administrador>
  ______________________
  +iniciarSesion(usuarioId: int): boolean
  +obtenerEjerciciosDisponibles(): List<Ejercicio>
  +registrarProgreso(usuarioId: int, progreso: Progreso): void
  +configurarRecordatorios(usuarioId: int, recordatorios: List<Recordatorio>): void
  +conectarComunidad(usuarioId: int): void
  +agregarUsuario(usuario: Idoso): void
  +eliminarUsuario(usuarioId: int): void
  +agregarAdministrador(admin: Administrador): void
  +eliminarAdministrador(adminId: int): void
}

class Ejercicio {
  -id: int
  -nombre: String
  -descripcion: String
}

class Progreso {
  -fecha: Date
  -ejercicioId: int
  -resultado: String
}

class Recordatorio {
  -id: int
  -mensaje: String
  -fechaHora: Date
}

Idoso --* Progreso
Idoso -- Recordatorio
Sistema *-- "1" Idoso
Sistema *-- "1" Administrador
Sistema *-- "1" Ejercicio

@enduml

### Modelo de Domínio 
![](https://www.plantuml.com/plantuml/img/ZP91JWCn34NtEONL_LoWgoArKZT85OW3k8axf6JiaPqi4EBkP3emfAX8NUR7__lPoSOoQYv3Scv4_uOzmMehG-Ge40XsPr8VVHI34HNXG6h2QF28xw9aA_Xm03wX6RnOGQssIG7eObX3v3mVM8QZqXgUiqRkPuq2jYKzCQbSbunaLGbIZebc1LCkYetswHQ0Xp1nMrOCedTZU54bsINoMOMZRn6Qy6KJTmS7Cgznh1Q-7NbGwUiEbyGJ-TSwsXRpzx3rigHSfxdjVwBA7Z3BVriVY0tFVx0kNVQYlvqkaJ-lrtKBrxNQTdFLiY4Eqx_v0W00)
### 2.2.2	Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)
Nesta seção, descreveremos os fluxos dos casos de uso para o aplicativo ActiveAge.
@startuml

package "Dominio de Ejercicios para Personas Mayores" {
  class Usuario {
    -id: int
    -nombre: String
    -edad: int
    -genero: String
    -peso: double
    -altura: double
  }

  class Administrador {
    -id: int
    -nombre: String
    -correoElectronico: String
  }

  class Ejercicio {
    -id: int
    -nombre: String
    -descripcion: String
  }

  class Progreso {
    -fecha: Date
    -resultado: String
  }

  class Recordatorio {
    -id: int
    -mensaje: String
    -fechaHora: Date
  }

  Usuario -- Progreso
  Usuario -- Recordatorio
}

@enduml

### Diagrama de sequências 
![](https://www.plantuml.com/plantuml/img/NP0n3i8m34NtdCBgpWKwe0fOEbTYTsk3B9L4YWqIn-4C7A4NemsaZTYS_v-__DEeORJxRNGE1miHgfQ2XWfGGPR9zU7k2UCJgaxK-8R9q-_is9lOx1rG6OZXX1Oq4OI6_QocO7cWyIzmVUQCLTXM4WcxVMPgQFqricA48JAn7mH7LlUp5p8lrt3cA1SP_jaCmAxCFHO8FARNA8H5xeocMsheM6LwUn0lCqte7F5ViqB8tGffQzUmf-NBFm00)
Diagrama de Atividades:
O diagrama de atividades representa o fluxo de trabalho ou o conjunto de ações que um usuário ou sistema segue para realizar uma tarefa ou função específica. Neste contexto do aplicativo ActiveAge, o diagrama de atividades demonstra o processo que um usuário segue ao interagir com o sistema para gerenciar seus compromissos e eventos.
@startuml

actor "Idoso" as idoso
boundary "Sistema" as sistema
entity "Base de Datos" as database

activate idoso
activate sistema
activate database

idoso -> sistema: Ingresar credenciales
sistema -> database: Verificar credenciales
database --> sistema: Credenciales válidas
sistema --> idoso: Sesión iniciada

deactivate idoso
deactivate sistema
deactivate database

@enduml

### Diagrama de estado 
![](https://www.plantuml.com/plantuml/img/XP912i8m44NtESMiXLx0XLYAYXiHNOgBcAGoq2QIf2uKJ-KHl9X9ROlMeTrEt--VUMJkFBU-AWl63fCZ9CaCDYQjlD8U1PS6fh3MA91RzZkF9Cd1NZbyFJKRfdUA5tWBU2eyNb5oEHB8ZCxnNDaGsIgRO_77znVFbBLV-x1mgbSzwiu0siCNxg8irzBKbvYOCphyfvi7bcR6PJpQ-j7oL8Y1skPhJ3G6ws6ZaFPAnpkVOVmHIae6ieVUU8cQA2UAwFYgubQ6SCRB4neNdSsLbl5nlW40)
@startuml

[*] --> NoAutenticado : Iniciar
NoAutenticado --> Autenticado : Iniciar Sesión
Autenticado --> Autenticado : Realizar Actividad
Autenticado --> Autenticado : Configurar Perfil
Autenticado --> NoAutenticado : Cerrar Sesión

state NoAutenticado {
  [*] --> EsperandoInicioSesion : Esperando
  EsperandoInicioSesion --> Autenticado : Iniciar Sesión
}

state Autenticado {
  [*] --> EsperandoAccion : Esperando
  EsperandoAccion --> RealizandoActividad : Realizar Actividad
  EsperandoAccion --> ConfigurandoPerfil : Configurar Perfil
  RealizandoActividad --> EsperandoAccion : Finalizar Actividad
  ConfigurandoPerfil --> EsperandoAccion : Guardar Cambios
}

@enduml

### Diagrama de componentes 
![](https://www.plantuml.com/plantuml/img/RP51JWCn34NtEONfldVeK4RTG1SKgGl4mfEu49X9eh47a12dwX5wCUAq0WALiaZ-V_xwLXOiECeqzCPSEDhvG73RBk-QzUgw1TiZip49xGi-4imsdeK614Um8XP_s0UzjyyqMczzv1by681yxhVKDIaz03AyKOSfgRYXyTMxEEfGatflqMf6eJB2sQPHmKjaKkWA9NAn7GfsMLNtvh1tKnzBoYGKf0wQv6c86VZB_jGi7Btha-aikuxYToKs1ZhouIH9baupUUYu7CpdrGBVTpL-LQ_qgcZb_AjMkMUAV1gpeE3q6xy0)
@startuml

!define RECTANGLE class

package "Sistema de Gestión de Ejercicios" {
  
  [WebApp] as webapp
  [Servidor de Aplicación] as appserver
  [Base de Datos] as database
  [Módulo de Autenticación] as authmodule
  [Módulo de Ejercicios] as exercisemodule
  [Módulo de Notificaciones] as notificationmodule

  webapp -- appserver
  appserver -- database
  appserver -- authmodule
  appserver -- exercisemodule
  appserver -- notificationmodule
}

@enduml

Atividade Inicial:
Esta é a atividade de início do processo.
Ela representa a ativação da aplicação "ActiveAge" por parte do usuário.
Escolha de Programa de Exercícios:
Nesta atividade, o usuário toma a decisão sobre qual programa de exercícios deseja seguir.
Pode envolver a escolha entre diferentes tipos de exercícios, como aeróbicos, treinamento de força, ioga, etc.
Personalização de Exercícios:
Se o usuário optar por personalizar seu programa, ele pode ajustar os exercícios de acordo com suas necessidades específicas.
Isso pode incluir a definição de níveis de dificuldade, a escolha de exercícios específicos ou a adaptação com base em condições de saúde.
Realização de Exercícios:
Nesta atividade, o usuário executa os exercícios selecionados, seguindo as instruções detalhadas e vídeos demonstrativos fornecidos pela aplicação.
Pode incluir a realização de exercícios de baixo impacto adequados para idosos.
Registro de Informações de Saúde:
Os usuários podem registrar informações de saúde, como pressão arterial, frequência cardíaca, níveis de glicose, peso, etc.
Isso ajuda a monitorar a saúde geral dos usuários ao longo do tempo.
Monitoramento de Progresso:
A aplicação monitora o progresso do usuário em relação aos exercícios e à saúde.
Pode incluir o acompanhamento de melhorias na condição física e saúde geral.
Lembretes e Notificações:
A aplicação fornece lembretes úteis para incentivar os usuários a realizar suas sessões de exercícios e cuidados com a saúde.
Isso ajuda a manter a consistência nas atividades.
Conexão com a Comunidade:
Os usuários podem se conectar com outros membros da comunidade dentro da aplicação.
Eles podem compartilhar suas experiências, dicas e oferecer suporte social uns aos outros.
Fim do Processo:
Esta atividade marca o encerramento do processo.
O processo é encerrado quando o usuário termina suas atividades na aplicação, como exercícios e interações sociais, ou quando fecha a aplicação.

Estes casos de uso representam as principais funcionalidades do sistema, fornecendo aos usuários a capacidade de gerenciar eficazmente seus compromissos e melhorar a organização e produtividade.





