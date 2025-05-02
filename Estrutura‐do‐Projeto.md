# Estrutura do Projeto

O GitHub Explorer utiliza MVVM-C com princípios SOLID.

## 🧱 Arquitetura

- ✅ **MVVM-C (Model-View-ViewModel-Coordinator)**
  - O projeto separa:
    - `Model`: dados vindos da API
    - `ViewModel`: lógica de exibição e comunicação com o serviço
    - `ViewController`: apenas responsável pela interface
    - `Coordinator`: controla fluxos de navegação entre telas, centralizando decisões de roteamento
  - Essa abordagem evita que ViewControllers fiquem inchados 

## 🧩 Padrões e Boas práticas

- ✅ **SOLID**
  - Todos os princípios são aplicados, com destaque para:
    - **D (Inversão de dependência)** via injeção de protocolos nos ViewModels
    - **S (Responsabilidade única)** aplicada tanto em serviços quanto em ViewModels

- ✅ **Coordinator Pattern**
  - Implementado para separar a lógica de navegação da ViewController
  - Permite fácil reuso e mudanças de fluxo sem afetar telas

- ✅ **Factory Pattern** 
  - A criação de ViewModels e controllers é centralizada em alguns pontos (como os coordinators)
  - Poderia ser expandido com `ViewModelFactory` se o projeto crescer

- ✅ **DRY (Don't Repeat Yourself)**
  - Código repetitivo é evitado com o uso de:
    - Extensions reutilizáveis
    - Componentes de layout com SnapKit
    - Funções auxiliares em `Utils/`

- ✅ **KISS (Keep It Simple, Stupid)**
  - O projeto mantém as classes enxutas e diretas, com foco em clareza e responsabilidade única
  - Prefere composições simples em vez de herança complexa

- ✅ **Mocking para testes**
  - `GitHubServiceProtocol` é mockado em testes unitários e de UI
  - Isso garante testes rápidos e independentes da rede

---

Essa combinação de práticas resulta em um código limpo, testável e de melhor manutenção e colaboração.

