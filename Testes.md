# Testes Automatizados

O projeto GitHub Explorer adota testes automatizados como parte essencial da qualidade e manutenção contínua.

## 🔍 Tipos de testes aplicados

- ✅ **Testes Unitários**
  - Verificam a lógica isolada de `UserListViewModel` e `UserDetailViewModel`
  - Utilizam as bibliotecas **Quick** (DSL de testes BDD) e **Nimble** (matchers elegantes)
  - Simulam cenários de sucesso, falha, e paginação

- ✅ **Testes de Interface (UI Tests)**
  - Verificam a interação real com a interface: carregamento de usuários, navegação, mensagens de erro
  - Utilizam mocks de rede (`MockGitHubServiceForUITests`)
  - Cobrem:
    - Listagem inicial de usuários
    - Detalhes de usuário
    - Busca por repositórios
    - Estado offline e tela de erro
    - Paginação no final da lista

---

## 🚀 Execução

Você pode rodar os testes diretamente pelo Xcode (⌘U)  
Ou via terminal:

```bash
xcodebuild test -scheme GitHubExplorer -destination 'platform=iOS Simulator,name=iPhone 15'
