# PROPOSTA DE SOLUÇÃO TECNOLÓGICA
## Acessibilidade e Comunicação Universal em Ambientes Comerciais

**Projeto:** Sistema de Navegação Inteligente e Acessibilidade Indoor  
**Ambiente inicial de aplicação:** Shopping Capim Dourado - Palmas, Tocantins  
**Responsáveis pelo Projeto:** Gabriel Silveira Figueira, Jose Eduardo Peixoto, Raphael Olimpio, Jose Guilherme Avello Peres  

---

## 1. PROBLEMÁTICA

### 1.1 Contextualização
Os shopping centers recebem diariamente visitantes com diferentes necessidades de acessibilidade e comunicação, incluindo pessoas com deficiência visual, auditiva, física, pessoas com Transtorno do Espectro Autista (TEA) e estrangeiros.

Apesar de serem ambientes destinados ao público em geral, nem sempre apresentam recursos suficientes para garantir que todos os visitantes consigam acessar informações, compreender orientações e se deslocar com autonomia.

### 1.2 Problema identificado
A ausência ou insuficiência de ferramentas de orientação e comunicação acessíveis pode dificultar a experiência de visitantes que possuem necessidades específicas.

Entre os principais desafios estão:
* Dificuldade para localizar estabelecimentos e serviços.
* Barreiras na comunicação e interpretação de informações.
* Ausência de rotas adaptadas às condições de mobilidade.
* Dificuldade para identificar caminhos acessíveis.
* Falta de orientações adequadas às necessidades sensoriais dos visitantes.

### 1.3 Objetivo geral
Desenvolver uma solução tecnológica capaz de tornar a experiência de navegação em ambientes comerciais mais acessível, inclusiva e independente, utilizando recursos de localização inteligente e interfaces adaptadas às necessidades dos usuários.

### 1.4 Objetivos específicos
* Implementar um sistema de navegação para ambientes internos.
* Disponibilizar recursos assistivos para diferentes necessidades de acessibilidade.
* Facilitar a localização de estabelecimentos, serviços e pontos de interesse.
* Oferecer rotas adaptadas às condições de mobilidade e às preferências dos visitantes.
* Promover maior autonomia na utilização dos espaços comerciais.

---

## 2. PROPOSTA DE SOLUÇÃO
A proposta consiste no desenvolvimento de uma aplicação mobile, com possibilidade de expansão para uma plataforma web, voltada à navegação inteligente e à acessibilidade em ambientes fechados (indoor).

O sistema utilizará o mapeamento digital do ambiente e tecnologias de localização interna para orientar os visitantes até seus destinos.

A aplicação contará com uma interface inicial que permitirá selecionar diferentes modos de navegação, conforme as necessidades do usuário.

Cada modo utilizará um sistema central de localização e cálculo de rotas, acrescentando funcionalidades assistivas específicas.

### 2.1 Ambiente inicial de implementação
O primeiro ambiente previsto para estudo, mapeamento e aplicação da solução será o Shopping Capim Dourado, localizado em Palmas, Tocantins.

A escolha permitirá desenvolver e avaliar a navegação em um ambiente comercial real, considerando corredores, estabelecimentos, elevadores, escadas, rampas, banheiros e outros pontos de interesse.

Posteriormente, a solução poderá ser adaptada para outros ambientes, como hospitais, universidades, aeroportos e centros comerciais.

---

## 3. FUNCIONALIDADES DA APLICAÇÃO
As funcionalidades serão organizadas em duas categorias: funcionalidades globais e funcionalidades específicas de acessibilidade.

### 3.1 Funcionalidades globais
São os recursos disponíveis para todos os usuários, independentemente do modo de navegação selecionado.

O principal recurso será o Sistema de Navegação Indoor, responsável por orientar o visitante dentro do ambiente comercial.

#### 3.1.1 Mapa digital interativo
Representação digital da planta do shopping, permitindo visualizar:
* Corredores e áreas de circulação.
* Lojas e estabelecimentos.
* Banheiros e áreas de alimentação.
* Elevadores, escadas e rampas.
* Entradas, saídas e outros pontos de interesse.

#### 3.1.2 Pesquisa e seleção de destinos
O usuário poderá pesquisar ou selecionar um estabelecimento ou serviço disponível no mapa. Após a seleção, o sistema identificará o destino e apresentará uma rota de navegação.

#### 3.1.3 Cálculo de rotas
O sistema calculará caminhos entre a localização inicial do usuário e o destino escolhido, considerando a estrutura mapeada do ambiente.

#### 3.1.4 Orientação durante o percurso
A aplicação fornecerá instruções de deslocamento, indicando mudanças de direção e pontos de referência. Quando houver suporte de localização em tempo real, a rota poderá ser atualizada conforme a movimentação do visitante.

#### 3.1.5 Identificação de pontos de interesse
O mapa permitirá localizar serviços essenciais, incluindo banheiros acessíveis, elevadores, rampas, saídas e pontos de atendimento.

### 3.2 Funcionalidades específicas de acessibilidade
As funcionalidades específicas serão implementadas como extensões do sistema global de navegação. Cada modo utilizará a mesma base de localização e cálculo de rotas, acrescentando recursos adequados às necessidades do visitante.

#### 3.2.1 Modo de Navegação Padrão
* **Público-alvo:** Visitantes que desejam utilizar o mapa sem ativar recursos assistivos específicos.
* **Funcionalidades:**
    * Visualização do mapa digital.
    * Pesquisa de estabelecimentos.
    * Seleção do destino.
    * Cálculo e apresentação da rota.
    * Orientações visuais durante o percurso.
* **Funcionamento:** O usuário seleciona um destino, visualiza a rota calculada e acompanha as instruções até chegar ao local desejado.

#### 3.2.2 Modo de Acessibilidade Visual
* **Público-alvo:** Pessoas cegas ou com baixa visão.
* **Funcionalidades:**
    * Navegação orientada por comandos de voz.
    * Reconhecimento de comandos falados para pesquisa de destinos.
    * Leitura em áudio de informações e instruções.
    * Audiodescrição de elementos relevantes, quando disponível.
    * Compatibilidade com leitores de tela nativos.
    * Alertas sonoros e, quando possível, táteis durante o percurso.
* **Funcionamento:** O visitante poderá informar seu destino por voz ou utilizando os recursos de acessibilidade do dispositivo. O sistema apresentará instruções em áudio para auxiliar na navegação. As orientações deverão utilizar referências espaciais claras e evitar depender exclusivamente de elementos visuais.

#### 3.2.3 Modo de Acessibilidade Auditiva
* **Público-alvo:** Pessoas surdas ou com deficiência auditiva.
* **Funcionalidades:**
    * Instruções de navegação em formato textual.
    * Orientações visuais detalhadas.
    * Ícones e símbolos de fácil interpretação.
    * Alertas visuais e vibração para indicar mudanças de direção.
    * Possibilidade futura de integração com conteúdos em Libras.
* **Funcionamento:** Após selecionar um destino, o visitante receberá orientações visuais e textuais sobre o percurso, sem depender de alertas sonoros. As informações deverão ser objetivas, claras e acompanhadas de elementos visuais que facilitem a compreensão.

#### 3.2.4 Modo de Mobilidade Acessível
* **Público-alvo:** Pessoas com deficiência física, mobilidade reduzida ou que utilizam dispositivos auxiliares de locomoção.
* **Funcionalidades:**
    * Identificação de rotas acessíveis.
    * Priorização de rampas e elevadores.
    * Identificação de caminhos sem escadas.
    * Seleção de percursos com menor quantidade de obstáculos conhecidos.
    * Consulta de pontos de apoio e serviços acessíveis.
    * Possibilidade de priorizar trajetos mais curtos entre os caminhos acessíveis disponíveis.
* **Funcionamento:** Ao selecionar o destino, o sistema verificará as características dos caminhos mapeados e apresentará uma rota compatível com as necessidades de mobilidade informadas. A acessibilidade do percurso deverá ter prioridade sobre a distância ou o tempo estimado.

#### 3.2.5 Modo de Navegação Sensorial
* **Público-alvo:** Pessoas autistas e visitantes que preferem ambientes com menor quantidade de estímulos sensoriais.
* **Funcionalidades:**
    * Interface com menor quantidade de estímulos visuais.
    * Possibilidade de reduzir animações e elementos desnecessários.
    * Orientações organizadas em etapas simples.
    * Identificação de áreas potencialmente movimentadas.
    * Priorização de caminhos com menor fluxo de pessoas, quando houver dados disponíveis.
    * Identificação de locais de descanso ou ambientes mais tranquilos, quando mapeados.
* **Funcionamento:** O visitante selecionará seu destino e poderá optar por uma navegação que priorize trajetos com menor intensidade de estímulos. A estimativa de movimentação dependerá da disponibilidade de informações sobre o fluxo de visitantes, não sendo necessariamente um recurso presente na primeira versão.

---

## 4. FLUXO DE FUNCIONAMENTO DA APLICAÇÃO

### 4.1 Tela inicial
Ao iniciar a aplicação, o visitante visualizará cinco opções principais:
1. Navegação Padrão.
2. Acessibilidade Visual.
3. Acessibilidade Auditiva.
4. Mobilidade Acessível.
5. Navegação Sensorial.

A tela inicial não exigirá autenticação ou cadastro para acessar as funcionalidades básicas.

### 4.2 Seleção do modo de navegação
O usuário selecionará o modo correspondente às suas necessidades ou preferências. Após a seleção, a aplicação apresentará a interface com os recursos disponíveis naquele modo.

### 4.3 Seleção do destino
O visitante poderá pesquisar ou escolher um estabelecimento, serviço ou ponto de interesse disponível no mapa digital.

### 4.4 Geração da rota
O sistema identificará a origem e o destino, calculará os caminhos possíveis e aplicará os critérios do modo selecionado.

### 4.5 Orientação do visitante
A aplicação apresentará instruções de navegação utilizando recursos visuais, textuais, sonoros ou táteis, conforme o modo escolhido e as capacidades do dispositivo.

### 4.6 Finalização da navegação
Ao chegar ao destino, o sistema poderá informar a conclusão do percurso e disponibilizar opções para iniciar uma nova navegação ou retornar à tela inicial.

---

## 5. TECNOLOGIAS E FERRAMENTAS

### 5.1 Prototipagem e Design (UI/UX)
**Ferramenta escolhida:** Figma.
O Figma será utilizado para criar as interfaces, desenvolver protótipos e representar os fluxos de navegação. A ferramenta permitirá avaliar a organização das telas, a hierarquia das informações e a experiência dos usuários antes da implementação.

### 5.2 Desenvolvimento Front-end Mobile
**Tecnologia escolhida:** Flutter (Dart).
O Flutter será utilizado no desenvolvimento da interface mobile, possibilitando a criação de aplicações para Android e iOS a partir de uma base de código compartilhada. A tecnologia também disponibiliza bibliotecas para integração com recursos nativos dos dispositivos, incluindo Bluetooth, síntese de voz, reconhecimento de fala e acessibilidade.

### 5.3 API e lógica de negócio
**Linguagem escolhida:** Python.
O Python será utilizado no desenvolvimento do back-end, responsável pelo processamento das regras de negócio e pela implementação dos algoritmos de cálculo de rotas. A linguagem possui bibliotecas adequadas para processamento de grafos, análise de caminhos e futuras integrações com recursos de inteligência artificial.

### 5.4 Banco de dados
**Tecnologia prevista:** Firebase Cloud Firestore.
O banco de dados será utilizado para armazenar informações estruturadas sobre estabelecimentos, pontos de interesse, características de acessibilidade e dados necessários ao funcionamento da aplicação. A utilização será inicialmente voltada ao desenvolvimento e aos testes, considerando os limites e custos do serviço.

### 5.5 Infraestrutura e hospedagem
**Plataformas em avaliação:** Render e Vercel.
A infraestrutura será definida conforme os requisitos da API, a complexidade dos serviços e as necessidades de implantação. A escolha deverá considerar a compatibilidade com Python, os recursos disponíveis e os custos operacionais.

---

## 6. ARQUITETURA DA SOLUÇÃO
A aplicação será organizada em camadas, permitindo separar a interface, as regras de negócio e o armazenamento de informações.

### 6.1 Camada de apresentação
Responsável pelas interfaces, pela interação com o visitante e pela apresentação dos recursos de acessibilidade. Será desenvolvida utilizando Flutter e Dart.

### 6.2 Camada de serviços e lógica de negócio
Responsável pelo processamento das solicitações, cálculo de rotas e aplicação das regras específicas de navegação. Será desenvolvida utilizando Python e uma API para comunicação com o aplicativo.

### 6.3 Camada de dados
Responsável pelo armazenamento e consulta das informações necessárias à navegação. Utilizará inicialmente o Firebase Cloud Firestore.

### 6.4 Sistema de localização indoor
Responsável por fornecer informações sobre a posição do visitante dentro do ambiente. A tecnologia de posicionamento será definida durante os estudos de viabilidade, considerando alternativas como Bluetooth Low Energy (BLE), QR Codes e outras soluções compatíveis com ambientes internos. A precisão e a atualização da localização dependerão da tecnologia selecionada e da infraestrutura disponível.

---

## 7. PRÁTICA SORTEADA: TESTE DE USABILIDADE

### 7.1 Descrição da prática
A prática selecionada consiste na realização de testes de usabilidade com pessoas reais, observando a interação com a aplicação e registrando dificuldades, comportamentos e sugestões. O objetivo será verificar se a solução apresenta interfaces compreensíveis, funcionalidades acessíveis e fluxos de navegação adequados.

### 7.2 Aplicação da prática no projeto
Os testes serão realizados inicialmente com os protótipos desenvolvidos no Figma e, posteriormente, com versões funcionais da aplicação. Sempre que possível, serão convidados participantes com diferentes necessidades de acessibilidade, permitindo avaliar os modos específicos de navegação.

### 7.3 Etapas previstas
1. **Planejamento:** Definição das funcionalidades e dos cenários que serão avaliados.
2. **Seleção dos participantes:** Convite a pessoas com diferentes perfis e necessidades de acessibilidade.
3. **Execução:** Realização de tarefas práticas, como selecionar um modo de navegação, localizar um estabelecimento e interpretar as instruções.
4. **Observação:** Registro das dificuldades encontradas e dos comportamentos durante a utilização.
5. **Coleta de feedback:** Levantamento das percepções e sugestões dos participantes.
6. **Análise dos resultados:** Identificação de problemas e oportunidades de melhoria.
7. **Aprimoramento:** Ajustes na interface e nas funcionalidades com base nas observações.

### 7.4 Resultados esperados
Espera-se que os testes contribuam para identificar barreiras de utilização, melhorar a clareza das interfaces e tornar a navegação mais intuitiva e acessível. Os resultados serão documentados para orientar as próximas etapas de desenvolvimento.

---

## 8. CONSIDERAÇÕES FINAIS
A proposta busca utilizar a tecnologia como instrumento de inclusão, autonomia e melhoria da experiência de visitantes em ambientes comerciais.

A combinação entre navegação indoor, interfaces adaptativas e recursos assistivos permitirá explorar diferentes possibilidades de acessibilidade em uma única plataforma.

A implementação inicial no Shopping Capim Dourado servirá como referência para o desenvolvimento, a avaliação e o aprimoramento da solução.

O projeto será desenvolvido de forma gradual, priorizando a validação da experiência dos usuários e a viabilidade técnica dos recursos propostos, com possibilidade de expansão para outros ambientes e funcionalidades.