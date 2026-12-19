
---

title: "Plataforma Gamer — Visão e Funcionalidades"  
aliases:

- Plataforma Gamer
    
- Gerenciador de Biblioteca Gamer  
    tags:
    
- projeto
    
- gaming
    
- especificacao
    
- produto  
    status: planejamento
    

---

# Plataforma Gamer — Visão e Funcionalidades

## 1. Objetivo e visão do produto

Construir uma plataforma completa para gerenciamento da vida gamer do usuário.

Um lugar onde seja possível organizar a coleção de jogos, controlar o backlog, registrar experiências, acompanhar estatísticas, descobrir novos jogos e interagir com outros jogadores, independentemente de onde se joga.

A plataforma não deve ser apenas um catálogo de jogos ou uma rede social. Seu principal objetivo é permitir que o usuário tenha controle completo sobre sua biblioteca e histórico gamer.

### 1.1. Pilares do produto

**Collection Management — Gerenciamento de coleção**

Controle completo sobre os jogos que o usuário possui, incluindo propriedade, aquisição, edições, plataformas, lojas, DLCs e jogos físicos.

**Universal Gaming Library — Biblioteca universal**

Uma biblioteca centralizada que reúne jogos de diferentes lojas, consoles e plataformas.

**Gaming Intelligence — Inteligência gamer**

Estatísticas, histórico, retrospectivas e ferramentas inteligentes para ajudar o usuário a entender e organizar seus hábitos de jogo.

### 1.2. Princípios fundamentais

- O usuário deve conseguir administrar toda a biblioteca sem participar da comunidade.
    
- O usuário deve conseguir participar da comunidade sem precisar cadastrar manualmente todos os seus jogos.
    
- A plataforma deve funcionar mesmo sem integrações externas.
    
- O usuário deve ter controle sobre seus dados.
    
- A experiência desktop deve ser uma prioridade.
    
- A plataforma deve reduzir ao máximo o trabalho manual.
    
- A segurança e a confiabilidade devem ser requisitos fundamentais.
    

---

# 2. Funcionalidades da plataforma

## 2.1. Catálogo universal de jogos

Uma base de dados centralizada e abrangente de jogos.

### Funcionalidades

- Catálogo de jogos de diferentes plataformas.
    
- Informações sobre desenvolvedora e publisher.
    
- Gêneros e categorias.
    
- Datas de lançamento.
    
- Descrições e sinopses.
    
- Capas e imagens.
    
- Trailers e vídeos.
    
- Plataformas disponíveis.
    
- Franquias e séries.
    
- Jogos relacionados e sequências.
    
- DLCs e expansões.
    
- Remakes e remasters.
    
- Diferentes edições de um mesmo jogo.
    
- Pesquisa avançada.
    
- Filtros combinados.
    
- Correção de informações do catálogo.
    

### Regras

- Evitar duplicação de jogos.
    
- Não tratar automaticamente DLCs como jogos independentes.
    
- Diferenciar plataformas e edições.
    
- Manter relacionamentos entre jogos, franquias e conteúdos adicionais.
    
- Não misturar versões distintas de um jogo sem identificá-las.
    

### Objetivo

Oferecer uma base confiável, organizada e abrangente de jogos.

---

## 2.2. Minha biblioteca — Collection Management

Um dos principais diferenciais da plataforma.

O usuário deve conseguir administrar exatamente quais jogos possui e em quais condições.

### Funcionalidades

- Adicionar jogos manualmente.
    
- Importar bibliotecas de outras plataformas.
    
- Identificar jogos digitais e físicos.
    
- Identificar a loja de aquisição.
    
- Diferenciar jogos comprados, gratuitos, emprestados e de assinatura.
    
- Registrar preço pago.
    
- Registrar data de aquisição.
    
- Controlar edições e versões.
    
- Controlar múltiplas cópias.
    
- Registrar DLCs e expansões adquiridas.
    
- Organizar jogos por tags.
    
- Criar categorias personalizadas.
    
- Filtrar por propriedade.
    
- Filtrar por plataforma.
    
- Filtrar por loja.
    
- Filtrar por situação.
    
- Importar biblioteca por CSV ou JSON.
    
- Exportar biblioteca por CSV ou JSON.
    

### Gerenciamento de jogos físicos

- Registrar estado de conservação.
    
- Registrar local de armazenamento.
    
- Informar se possui caixa.
    
- Informar se possui manual.
    
- Registrar acessórios e itens adicionais.
    
- Identificar região do produto.
    
- Identificar edição física.
    

### Regras

- Um jogo pode estar disponível em mais de uma plataforma.
    
- Um usuário pode possuir diferentes edições do mesmo jogo.
    
- Um usuário pode possuir mais de uma cópia.
    
- A posse de um jogo não significa necessariamente que ele foi adquirido por compra.
    
- Jogos de assinatura devem ser identificados separadamente dos jogos adquiridos permanentemente.
    
- Dados importados não devem sobrescrever alterações manuais sem critérios definidos.
    

### Objetivo

Ser um verdadeiro gerenciador de coleção, não apenas uma lista de jogos.

---

## 2.3. Backlog e gerenciamento de progresso

Permitir que o usuário organize o que deseja jogar, o que está jogando e o que já terminou.

### Status sugeridos

|Status|Descrição|
|---|---|
|Wishlist|Deseja adquirir o jogo|
|Backlog|Possui, mas ainda não começou|
|Playing|Está jogando|
|Paused|Jogo pausado|
|Completed|Terminou o jogo|
|100% / Completionist|Completou tudo|
|Abandoned|Abandonou o jogo|
|Shelved|Deixou de lado|
|Replay|Pretende jogar novamente|

Os status devem ser personalizáveis pelo usuário.

### Funcionalidades

- Definir status dos jogos.
    
- Definir prioridades.
    
- Registrar data de início.
    
- Registrar data de conclusão.
    
- Permitir múltiplos jogos em andamento.
    
- Criar metas de conclusão.
    
- Filtrar por duração.
    
- Filtrar por gênero.
    
- Filtrar por plataforma.
    
- Estimar o tempo necessário para zerar o backlog.
    
- Personalizar status.
    
- Organizar jogos por prioridade.
    
- Visualizar evolução do backlog.
    

### Regras

- O usuário não deve ser obrigado a concluir jogos.
    
- Jogos abandonados não devem ser misturados com jogos não iniciados.
    
- O usuário deve poder jogar vários títulos simultaneamente.
    
- A conclusão de um jogo não deve exigir necessariamente 100% de progresso.
    

### Objetivo

Ajudar o usuário a organizar sua experiência gamer sem transformar o backlog em uma obrigação.

---

## 2.4. Diário e histórico de gameplay

Um histórico permanente da vida gamer do usuário.

### Funcionalidades

- Registrar sessões de gameplay.
    
- Registrar data e duração.
    
- Adicionar notas pessoais às sessões.
    
- Adicionar tags.
    
- Criar observações.
    
- Visualizar calendário de atividades.
    
- Registrar início e conclusão de jogos.
    
- Registrar diferentes playthroughs.
    
- Importar sessões automaticamente quando disponível.
    
- Registrar duração manualmente.
    
- Diferenciar tempo estimado e tempo real.
    
- Consultar histórico de jogos antigos.
    

### Regras

- O histórico não deve ser sobrescrito por sincronizações.
    
- O usuário deve conseguir corrigir registros.
    
- Deve ser possível diferenciar registros automáticos e manuais.
    
- O tempo estimado não deve ser confundido com o tempo real.
    

### Objetivo

Permitir que o usuário consulte sua trajetória gamer, incluindo jogos que terminou anos atrás.

---

## 2.5. Gerenciamento de DLCs, expansões e franquias

### Funcionalidades

- Vincular DLCs aos jogos principais.
    
- Registrar DLCs adquiridas.
    
- Controlar progresso individual das expansões.
    
- Organizar franquias e sequências.
    
- Relacionar remakes e remasters.
    
- Relacionar diferentes edições.
    
- Visualizar ordem cronológica.
    
- Visualizar ordem recomendada.
    
- Identificar coletâneas e versões especiais.
    

### Regras

- DLCs devem possuir relacionamento com o jogo principal.
    
- O usuário deve poder controlar a posse de DLCs separadamente.
    
- O progresso de uma DLC não deve alterar automaticamente o progresso do jogo principal.
    
- Remakes, remasters e edições especiais devem ser identificados corretamente.
    

### Objetivo

Organizar jogos e seus conteúdos sem transformar cada DLC em um jogo independente desnecessariamente.

---

## 2.6. Avaliações e reviews

### Funcionalidades

- Avaliar jogos por estrelas ou notas.
    
- Escrever reviews.
    
- Marcar spoilers.
    
- Curtir avaliações.
    
- Comentar avaliações.
    
- Definir avaliações públicas ou privadas.
    
- Consultar histórico de avaliações.
    
- Avaliar DLCs separadamente.
    
- Visualizar jogos mais bem avaliados pelo usuário.
    
- Filtrar reviews por período e plataforma.
    

### Regras

- O usuário não deve ser obrigado a escrever reviews.
    
- Spoilers devem ser identificados e ocultados por padrão.
    
- Avaliações devem ser independentes do status do jogo.
    
- O usuário deve poder alterar suas avaliações.
    

### Objetivo

Permitir que o usuário registre sua opinião e compartilhe experiências.

---

## 2.7. Estatísticas e retrospectivas

Um dos módulos que pode gerar bastante valor e engajamento.

### Estatísticas gerais

- Total de jogos na biblioteca.
    
- Jogos terminados.
    
- Jogos abandonados.
    
- Jogos em andamento.
    
- Total de horas jogadas.
    
- Horas por plataforma.
    
- Horas por gênero.
    
- Jogos terminados por ano.
    
- Evolução do backlog.
    
- Franquias mais jogadas.
    
- Desenvolvedoras mais jogadas.
    
- Jogos mais avaliados.
    
- Tempo estimado versus tempo real.
    
- Retrospectiva anual.
    

### Objetivo

Transformar os dados da biblioteca em informações interessantes sobre os hábitos do usuário.

---

## 2.8. Integrações com plataformas

### Plataformas desejadas

- Steam.
    
- PlayStation Network.
    
- Xbox.
    
- Nintendo.
    
- Epic Games.
    
- GOG.
    
- RetroAchievements.
    

### Funcionalidades

- Conectar contas.
    
- Importar bibliotecas.
    
- Sincronizar jogos possuídos.
    
- Importar horas jogadas.
    
- Importar conquistas.
    
- Atualizar dados automaticamente.
    
- Identificar a origem dos dados.
    
- Permitir correções manuais.
    
- Exibir status da sincronização.
    
- Permitir desvincular contas.
    

### Regras

- Nem todas as plataformas disponibilizam os mesmos dados.
    
- Não depender exclusivamente de APIs de terceiros.
    
- Não solicitar senhas de contas externas.
    
- Não prometer dados que a plataforma de origem não fornece.
    
- Diferenciar dados automáticos, importados e manuais.
    
- Não sobrescrever dados manuais sem critérios definidos.
    

### Objetivo

Reduzir ao máximo o trabalho manual e consolidar todas as bibliotecas em um único lugar.

---

## 2.9. Social e comunidade

### Funcionalidades

- Perfil público ou privado.
    
- Seguidores.
    
- Feed de atividades.
    
- Curtidas e comentários.
    
- Compartilhamento de reviews.
    
- Comparação de bibliotecas.
    
- Grupos e comunidades.
    
- Desafios entre usuários.
    
- Listas públicas compartilháveis.
    
- Bloqueio de usuários.
    
- Denúncia de conteúdo.
    

### Regras

- A participação na comunidade deve ser opcional.
    
- O usuário deve controlar a privacidade do perfil.
    
- Não expor automaticamente informações privadas.
    
- Oferecer ferramentas de bloqueio e denúncia.
    

### Objetivo

Permitir interação entre jogadores sem transformar a plataforma em uma rede social genérica.

---

## 2.10. Listas personalizadas

### Funcionalidades

- Criar listas ilimitadas ou com limites bastante generosos.
    
- Listas públicas e privadas.
    
- Ordenação manual.
    
- Descrição personalizada.
    
- Capa personalizada.
    
- Adicionar jogos e DLCs.
    
- Compartilhar listas.
    
- Duplicar listas.
    
- Criar listas colaborativas.
    
- Seguir listas de outros usuários.
    

### Exemplos

- Meus jogos favoritos.
    
- Melhores RPGs.
    
- Jogos que quero jogar em 2027.
    
- Jogos terminados em 2026.
    
- Jogos para jogar com amigos.
    

### Regras

- Um jogo pode estar em várias listas.
    
- O usuário deve poder ordenar manualmente.
    
- Listas privadas não devem ser acessíveis publicamente.
    
- Não limitar desnecessariamente a quantidade de listas.
    

### Objetivo

Permitir que cada usuário organize sua biblioteca de acordo com suas próprias necessidades.

---

## 2.11. Backlog Planner — Inteligência para escolher o próximo jogo

Uma ferramenta para ajudar o usuário a decidir o que jogar.

### Critérios de recomendação

- Jogos que já possui.
    
- Tempo disponível.
    
- Duração estimada.
    
- Gêneros favoritos.
    
- Prioridade do backlog.
    
- Plataforma disponível.
    
- Jogos em andamento.
    
- Histórico pessoal.
    
- Avaliações pessoais.
    
- Preferências do usuário.
    

### Exemplo de utilização

O usuário possui apenas cinco horas disponíveis durante a semana.

A plataforma identifica jogos do próprio backlog que podem ser concluídos nesse período e apresenta recomendações considerando duração, gênero e preferência pessoal.

### Objetivo

Transformar o backlog em algo útil, ajudando o usuário a tomar decisões.

---

# 3. Diferenciais competitivos

A plataforma precisa oferecer mais do que os recursos já existentes em concorrentes como GameTrack, Backloggd e Backloggery.

Os diferenciais devem estar concentrados em cinco áreas.

## 3.1. Gerenciamento avançado de coleção

Controle detalhado de:

- Propriedade.
    
- Compras.
    
- Assinaturas.
    
- Lojas.
    
- Edições.
    
- Cópias.
    
- Jogos físicos.
    
- DLCs e expansões.
    
- Preços pagos.
    
- Datas de aquisição.
    

## 3.2. Experiência desktop superior

- Interface web completa.
    
- Tabelas avançadas.
    
- Filtros combinados.
    
- Edição em massa.
    
- Atalhos de teclado.
    
- Gerenciamento de grandes bibliotecas.
    
- Dashboard personalizável.
    

## 3.3. Portabilidade e propriedade dos dados

- Importação de concorrentes.
    
- Exportação completa.
    
- Backups restauráveis.
    
- Histórico preservado.
    
- Portabilidade de avaliações, sessões e listas.
    
- Possibilidade futura de API pública.
    

## 3.4. Hierarquia inteligente dos jogos

Organização correta de:

- Jogos.
    
- Edições.
    
- DLCs.
    
- Expansões.
    
- Franquias.
    
- Remakes.
    
- Remasters.
    
- Coletâneas.
    

## 3.5. Backlog Planner

Recomendações inteligentes considerando os jogos que o usuário já possui, suas preferências e o tempo disponível.

---

# 4. Estrutura de navegação

Menu principal sugerido:

|Menu|Conteúdo|
|---|---|
|Dashboard|Resumo da biblioteca, atividades e estatísticas|
|Minha biblioteca|Coleção, propriedade, lojas e plataformas|
|Backlog|Status, prioridades e planejamento|
|Diário|Sessões, histórico e calendário|
|Estatísticas|Relatórios e retrospectivas|
|Minhas listas|Listas personalizadas|
|Explorar jogos|Catálogo e descoberta|
|Comunidade|Perfis, atividades, grupos e reviews|

---

# 5. Planejamento de desenvolvimento

## Fase 1 — MVP

**Objetivo: construir uma plataforma realmente utilizável.**

- Catálogo de jogos.
    
- Cadastro e autenticação.
    
- Biblioteca pessoal.
    
- Gerenciamento de propriedade.
    
- Backlog e status.
    
- Listas personalizadas.
    
- Avaliações.
    
- Relacionamento entre jogos e DLCs.
    
- Estatísticas básicas.
    
- Importação e exportação.
    
- Segurança e backups.
    
- Interface desktop responsiva.
    

## Fase 2 — Integrações e inteligência

**Objetivo: reduzir trabalho manual e melhorar a experiência.**

- Integrações com plataformas.
    
- Sincronização automática.
    
- Diário e sessões.
    
- Conquistas.
    
- Estatísticas avançadas.
    
- Backlog Planner.
    
- Gestão avançada de coleção.
    

## Fase 3 — Comunidade e expansão

**Objetivo: construir o ecossistema.**

- Perfis públicos.
    
- Feed de atividades.
    
- Seguidores.
    
- Grupos.
    
- Desafios.
    
- Reviews e listas sociais.
    
- Aplicativo mobile.
    
- Recursos offline.
    

**Observação:** a experiência desktop deve ser boa desde o MVP. Recursos avançados de produtividade podem ser desenvolvidos posteriormente.

---

# 6. Regras fundamentais do produto

Estas regras devem orientar todas as decisões de desenvolvimento.

1. O usuário deve ter controle sobre os próprios dados.
    
2. A biblioteca deve funcionar sem necessidade de integrações externas.
    
3. A plataforma deve suportar cadastro manual e automático.
    
4. Dados importados não devem sobrescrever alterações manuais sem critério.
    
5. Jogos, edições e DLCs precisam ter relacionamentos corretos.
    
6. O usuário não deve ser obrigado a participar da comunidade.
    
7. O usuário deve conseguir exportar seus dados.
    
8. A interface deve ser rápida, simples e funcional.
    
9. Estatísticas precisam diferenciar dados reais de estimativas.
    
10. A plataforma não deve depender exclusivamente de APIs de terceiros.
    
11. Segurança, privacidade e recuperação dos dados são requisitos fundamentais.
    
12. A experiência desktop deve ser tratada como prioridade.
    

---

# 7. Posicionamento do produto

## Proposta de valor

**Toda a sua coleção gamer. Em um só lugar. Sob seu controle.**

Uma plataforma universal para organizar, administrar, acompanhar e analisar toda a sua vida gamer, com liberdade para controlar seus dados e jogar onde quiser.

## Público que queremos atender

Principalmente jogadores que:

- Possuem bibliotecas grandes.
    
- Jogam em várias plataformas.
    
- Compram jogos em diferentes lojas.
    
- Gostam de organizar suas coleções.
    
- Mantêm um backlog extenso.
    
- Gostam de acompanhar estatísticas.
    
- Querem preservar seu histórico gamer.
    
- Sentem falta de ferramentas avançadas de gerenciamento.
    

## Estratégia competitiva

Não tentar vencer os concorrentes oferecendo apenas mais integrações, reviews ou recursos sociais.

A oportunidade principal é ser a melhor ferramenta de gerenciamento de coleção e biblioteca gamer, especialmente para quem joga em várias plataformas e possui uma biblioteca grande.

---

# 8. Resumo executivo

|Elemento|Definição|
|---|---|
|Produto|Gerenciador completo da vida gamer|
|Objetivo principal|Organizar e administrar toda a coleção|
|Público-alvo|Jogadores com bibliotecas grandes e multiplataforma|
|Principal diferencial|Gerenciamento avançado de coleção|
|Segundo diferencial|Experiência desktop superior|
|Terceiro diferencial|Portabilidade e controle dos dados|
|Funcionalidades centrais|Biblioteca, backlog, diário e estatísticas|
|Funcionalidades futuras|Integrações, inteligência e comunidade|
|Prioridade técnica|Segurança, confiabilidade e desempenho|

## Visão final

Construir uma plataforma que seja mais do que um tracker de jogos: um verdadeiro sistema de gerenciamento da vida gamer.

O usuário deve conseguir administrar sua coleção, acompanhar sua evolução, preservar seu histórico e descobrir o que jogar, sem ficar preso a uma plataforma, loja ou serviço específico.