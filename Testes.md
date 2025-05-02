# Testes Automatizados

O projeto possui:

- ✅ Testes unitários (`UserListViewModel`, `UserDetailViewModel`)
- ✅ Testes de UI com mock de rede (`UserList`, `UserDetail`, busca, erro de rede)

Execute os testes pelo Xcode ou via terminal:

```bash
xcodebuild test -scheme GitHubExplorer -destination 'platform=iOS Simulator,name=iPhone 15'
```

Relatórios são gerados no CI e podem ser integrados ao Codecov.

