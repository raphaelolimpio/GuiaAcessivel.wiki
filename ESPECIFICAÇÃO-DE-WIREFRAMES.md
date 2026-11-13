# PROJETO GUIA ACESSÍVEL | ESPECIFICAÇÃO DE WIREFRAMES

## Wireframes de Baixa Fidelidade
**Aplicação de navegação indoor acessível | Escopo do MVP**

Documento funcional para prototipagem, implementação e testes de usabilidade. As telas são esquemáticas: não representam posicionamento indoor em tempo real nem rotas verificadas presencialmente.

### Premissas Gerais
* Sem autenticação ou cadastro no MVP.
* Mapa parcial e pontos de origem escolhidos manualmente.
* Cinco modos compartilham a base de destinos e rotas, com recursos assistivos próprios.
* Rotas e classificação de áreas tranquilas dependem de dados previamente cadastrados.
* Os exemplos de estabelecimentos e percursos são ilustrativos, não dados confirmados do shopping.

---

## Telas do Protótipo (Shopping Capim Dourado)

### 01 | Tela Inicial

**Interface Sugerida:**

<img width="193" height="386" alt="Screenshot 2026-11-13 115821" src="https://github.com/user-attachments/assets/e9220961-0241-46ae-9e5a-eac4617dcb8f" />


**Especificações:**
* **Nota do wireframe:** Nenhum cadastro necessário.
* **Ações e navegação:** Cada cartão abre o modo correspondente e mantém a seleção durante o fluxo. A ação "Voltar" retorna à tela inicial.
* **Dados obrigatórios e restrições:** Nenhuma entrada obrigatória. Não há login.
* **Estados de exceção:** Se um modo não puder iniciar, informar o motivo e oferecer retorno ou tentativa novamente.

---

### 02 | Pesquisa de Destino

<img width="197" height="389" alt="Screenshot 2026-11-13 120226" src="https://github.com/user-attachments/assets/7a0ea0fd-7116-4be7-b87a-9cf7a7911e5b" />


**Especificações:**
* **Nota do wireframe:** Selecione um resultado para continuar.
* **Ações e navegação:** Digitar filtra destinos cadastrados; tocar em resultado define o destino e abre o planejamento da rota. "Limpar" remove a pesquisa.
* **Dados obrigatórios e restrições:** Destino válido da lista é obrigatório para prosseguir; texto livre não selecionado não basta.
* **Estados de exceção:** Busca vazia: mostrar categorias. Sem resultados: mensagem e opção Limpar. Falha nos dados: Tentar novamente.

---

### 03 | Mapa e Rota


<img width="194" height="392" alt="Screenshot 2026-11-13 120343" src="https://github.com/user-attachments/assets/d4ffa844-1c45-40d1-a010-157e3ddee505" />

**Especificações:**
* **Nota do wireframe:** Rota ilustrativa; não é localização em tempo real.
* **Ações e navegação:** Alterar origem/destino volta ao seletor; "Iniciar orientação" abre a experiência do modo ativo; "Voltar" preserva escolhas.
* **Dados obrigatórios e restrições:** Origem e destino cadastrados, distintos e conectados no mapa. Origem pode ser escolhida manualmente.
* **Estados de exceção:** Durante cálculo: indicador e botão desabilitado. Sem caminho: informar e permitir alterar origem/destino. Mapa ausente: erro recuperável.

---

### 04 | Acessibilidade Visual

<img width="197" height="392" alt="Screenshot 2026-11-13 120437" src="https://github.com/user-attachments/assets/ba89e215-d73b-48a1-b80f-7aec555f163c" />


**Especificações:**
* **Nota do wireframe:** Controle manual; voz não substitui validação real.
* **Ações e navegação:** "Reproduzir áudio" aciona síntese de voz do texto atual; "Avançar instrução" muda para a próxima etapa; "Voltar" retorna à rota.
* **Dados obrigatórios e restrições:** Destino e rota calculada obrigatórios. Permissão de microfone não é necessária para síntese de voz.
* **Estados de exceção:** Sem áudio/TTS: manter texto acessível ao leitor de tela. Sem rota: voltar ao planejamento. Indicar fim das instruções.

---

### 05 | Acessibilidade Auditiva

<img width="194" height="392" alt="Screenshot 2026-11-13 120510" src="https://github.com/user-attachments/assets/2e0b6192-3e1f-4535-84ab-84eb148764ca" />


**Especificações:**
* **Nota do wireframe:** Todas as instruções disponíveis em texto.
* **Ações e navegação:** "Avançar instrução" exibe a próxima orientação; controle de vibração altera alertas táteis quando suportados.
* **Dados obrigatórios e restrições:** Destino e rota calculada obrigatórios. Áudio nunca é exigido.
* **Estados de exceção:** Sem vibração: desabilitar controle e manter avisos visuais. Último passo: mostrar chegada ao destino.

---

### 06 | Mobilidade Acessível

<img width="194" height="392" alt="Screenshot 2026-11-13 120542" src="https://github.com/user-attachments/assets/0d158f95-17b6-4349-8870-93eae850a7bb" />


**Especificações:**
* **Nota do wireframe:** Apenas obstáculos cadastrados são considerados.
* **Ações e navegação:** Alterar origem/destino abre seleção; "Evitar escadas" configura filtro; "Calcular rota" busca caminhos que respeitem a preferência.
* **Dados obrigatórios e restrições:** Origem e destino válidos. Características de acessibilidade precisam estar cadastradas.
* **Estados de exceção:** Sem rota acessível conhecida: não substituir silenciosamente por rota com escadas; explicar e permitir revisar destino.

---

### 07 | Navegação Sensorial


<img width="195" height="391" alt="Screenshot 2026-11-13 120610" src="https://github.com/user-attachments/assets/73f8fc2a-0e79-408a-a46a-a3cd3244b4c0" />

**Especificações:**
* **Nota do wireframe:** Não há medição de lotação em tempo real.
* **Ações e navegação:** "Reduzir estímulos" altera apresentação; "Priorizar áreas tranquilas" aplica classificação previamente cadastrada; "Iniciar" abre orientação.
* **Dados obrigatórios e restrições:** Destino e origem válidos. Preferências opcionais.
* **Estados de exceção:** Sem classificação de fluxo: informar que não é possível garantir trajeto tranquilo e oferecer rota padrão identificada.

---

### 08 | Estados de Exceção

<img width="195" height="391" alt="Screenshot 2026-11-13 120639" src="https://github.com/user-attachments/assets/04bb0ed5-7fb3-46e3-942c-cb88a6452430" />

**Especificações:**
* **Nota do wireframe:** Mensagens claras e sem bloqueio da navegação.
* **Ações e navegação:** "Limpar" reinicia pesquisa; "Tentar novamente" repete solicitação; "Voltar" permite editar origem/destino.
* **Dados obrigatórios e restrições:** Entradas seguem as regras da tela de origem.
* **Estados de exceção:** Evitar mensagens técnicas; preservar dados já informados; impedir ações duplicadas durante carregamento.

---

## Arquitetura e Fluxo

### Fluxo Principal do MVP
Tela inicial ➔ Seleção do modo ➔ Pesquisa/seleção do destino ➔ Definição da origem ➔ Cálculo de rota ➔ Orientação no modo escolhido ➔ Conclusão ou nova pesquisa.

### Estados Transversais e Acessibilidade
* **Carregamento:** exibir indicador de progresso e evitar múltiplos acionamentos.
* **Erro de rede ou dados:** mensagem clara, ação "Tentar novamente" e manutenção dos dados digitados.
* **Lista vazia:** apresentar mensagem informativa e ação de limpar filtro ou voltar.
* **Leitor de tela:** rótulos semânticos, foco previsível e botões com nomes descritivos.
* **Acessibilidade visual:** conteúdo textual equivalente a instruções por áudio.
* **Modo auditivo:** não depender exclusivamente de sons para comunicar mudanças.
* **Modo mobilidade:** nunca declarar uma rota segura ou acessível sem dados e validação suficientes.
* **Modo sensorial:** classificação de tranquilidade é estática no MVP, não previsão em tempo real.

### Fora do Escopo do MVP
Posicionamento indoor em tempo real, detecção automática de aglomerações, reconhecimento avançado de fala, audiodescrição contextual por câmera e integração completa com Libras. Esses itens pertencem a fases futuras.