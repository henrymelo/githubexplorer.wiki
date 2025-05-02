# Padrões e Boas Práticas

Além da arquitetura MVVM-C, o projeto GitHub Explorer incorpora diversos padrões clássicos e boas práticas de engenharia de software.

## 🧩 SOLID

- **S (Single Responsibility)**: cada classe tem uma única função bem definida
- **O (Open/Closed)**: componentes podem ser estendidos com novos comportamentos sem alterar os existentes
- **L (Liskov Substitution)**: mocks e fakes substituem objetos reais sem quebrar comportamento
- **I (Interface Segregation)**: protocolos enxutos e específicos por responsabilidade
- **D (Dependency Inversion)**: ViewModels não conhecem implementações diretas, apenas protocolos

---

## 🧭 Coordinator Pattern

- Isola a lógica de navegação
- Cada fluxo de tela (ex: lista → detalhe) é controlado por um `Coordinator`
- Permite refatoração de navegação sem alterar a lógica das views

---

## 🏗️ Factory (parcial)

- ViewModels e ViewControllers são criados em coordinators ou fábricas simples
- Ideal para expansão futura com `FactoryProtocol`

---

## 🧼 KISS (Keep It Simple, Stupid)

- Códigos curtos, diretos e objetivos
- Prefere composição a herança
- Evita abstrações desnecessárias

---

## ♻️ DRY (Don't Repeat Yourself)

- Reutilização com:
  - Extensões (`UILabel+Style`, `Date+Format`)
  - Helpers em `Utils/`
  - Componentes visuais com SnapKit

---

## 🧪 Mocking

- `GitHubServiceProtocol` é usado como contrato
- `MockGitHubServiceForUITests` simula rede em testes
- ViewModels e controllers são facilmente testáveis sem conexão real
