# 🗺️ Sistema de Navegação Inteligente e Acessibilidade Indoor

**Acessibilidade e Comunicação Universal em Ambientes Comerciais**

## 🎯 Sobre o Projeto
Uma solução tecnológica mobile voltada à navegação inteligente e à acessibilidade em ambientes fechados (indoor). O objetivo é tornar a experiência em ambientes comerciais mais acessível, inclusiva e independente, oferecendo rotas e interfaces adaptadas às necessidades visuais, auditivas, motoras e sensoriais de cada visitante.

**Ambiente inicial de aplicação (Piloto):** Shopping Capim Dourado — Palmas, Tocantins.

## ✨ Funcionalidades e Modos de Navegação
O sistema utiliza mapeamento digital e localização interna, oferecendo funcionalidades globais (mapa interativo, pesquisa de destinos e cálculo de rotas) e cinco modos específicos de navegação:

*   **Navegação Padrão:** Mapa digital interativo, cálculo de caminhos e orientações visuais em tempo real.
*   **Acessibilidade Visual:** Foco em comandos de voz, audiodescrição, alertas sonoros/táteis e compatibilidade total com leitores de tela (para pessoas cegas ou com baixa visão).
*   **Acessibilidade Auditiva:** Instruções textuais objetivas, ícones claros e alertas visuais/vibratórios em mudanças de direção (para pessoas surdas ou com deficiência auditiva).
*   **Mobilidade Acessível:** Priorização de rampas e elevadores, evitando escadas e obstáculos, garantindo rotas totalmente acessíveis (para pessoas com mobilidade reduzida ou cadeirantes).
*   **Navegação Sensorial:** Interface minimalista, priorização de rotas com menor fluxo de pessoas e identificação de zonas de descanso (voltado a pessoas no espectro autista - TEA - e neurodivergentes).

## 🛠️ Tecnologias Utilizadas
*   **UI/UX:** Figma (Prototipagem e Design)
*   **Front-end Mobile:** Flutter / Dart (Base de código única para Android e iOS com integração nativa de acessibilidade)
*   **Back-end & API:** Python (Processamento de grafos e cálculo lógico de rotas)
*   **Banco de Dados:** Firebase Cloud Firestore
*   **Hospedagem / Infraestrutura:** Render ou Vercel
*   **Localização Indoor:** Em estudo de viabilidade técnica (QR Codes, Bluetooth Low Energy - BLE, etc.)

## 🏗️ Arquitetura da Solução
*   **Camada de Apresentação:** Aplicativo mobile interativo focado na experiência do usuário.
*   **Camada de Serviços (Regras de Negócio):** API em Python para cálculo matemático das rotas adaptadas.
*   **Camada de Dados:** Armazenamento estruturado de estabelecimentos, mapas e características de acessibilidade no Firebase.

## 🧪 Próximos Passos
*   Mapeamento digital da planta do ambiente piloto.
*   Testes de usabilidade práticos avaliando a interface com pessoas com diferentes necessidades de acessibilidade.
*   Implementação front-end e back-end do MVP e calibração do sistema de localização.