# Arquitetura

O GitHub Explorer adota uma abordagem arquitetural moderna e modular com foco em clareza, testabilidade e desacoplamento.

## 🧱 MVVM-C

O projeto implementa uma variação do MVVM conhecida como **MVVM-C**(Model-View-ViewModel-Coordinator), que adiciona um componente essencial: o `Coordinator`.

### 🧩 Componentes:

- **Model**: representa os dados vindos da API (`User`, `Repository`, `UserDetail`)
- **ViewModel**: encapsula a lógica de exibição e orquestra os dados da view
- **View (ViewController)**: cuida apenas da camada visual e recebe dados prontos do ViewModel
- **Coordinator**: controla a navegação e isola o fluxo de telas, removendo essa responsabilidade da ViewController

Esse padrão permite:

- Facilidade para testar as lógicas de apresentação
- Navegação desacoplada das telas
- Melhor reutilização e expansão futura do app

---

## 🔌 Injeção de Dependência

ViewModels recebem serviços (como `GitHubServiceProtocol`) via **injeção de dependência**, respeitando o princípio da **inversão de dependência (D)** do SOLID.

---

## 🧪 Testabilidade

A estrutura MVVM-C facilita:

- Testes unitários de lógica sem interface
- Simulação de navegação controlada
- Uso de mocks de serviço para isolamento de camada
