# Estrutura do Projeto

O projeto segue uma organização modular com separação de responsabilidades.

```
Sources/
├── App/                   # AppDelegate, SceneDelegate
├── View/                  # ViewControllers
├── ViewModel/             # Lógica de apresentação
├── Model/                 # Modelos de dados (User, Repository)
├── Resource/
│   ├── Asset.xcassets     # Ícones e imagens
│   └── LaunchScreen.storyboard
├── Service/               # Serviços e integração com API
├── Extension/             # Extensões auxiliares
├── Utils/                 # Utilitários gerais
Tests/
UITests/
```

---

- Projeto gerado com `XcodeGen` a partir de `project.yml`
- Layouts definidos com `SnapKit`
