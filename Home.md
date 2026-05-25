Welcome to the vejaOprecoApp wiki!

## Atualizações - 23 de maio
- **Arquitetura Firebase:** Implementação da conexão `Firestore.firestore()` e estruturação da decodificação assíncrona (`async/await`) utilizando `compactMap` para `OfertaItem`.
- **Estudos e Mapeamento:** Diferenciação do ciclo de vida de Threads vs Memória (ARC) e integração transparente de dados do Firestore no ecossistema Swift.
- **Servidor MCP:** Adequação do apontamento e diretório para o backend (`veja-o-preco-backend`).

## Atualizações - 25 de maio
- **Arquitetura MVVM:** Refatoração da `OfertasViewModel` para injetar o `FirebaseService` de verdade em substituição aos Mocks de teste.
- **Concorrência Segura (MainActor):** Análise e implementação do atributo `@MainActor` para resolver o "Thread Confinement". Garantia de que modificações no estado (`@Published`) disparadas pela `Task` de background publiquem atualizações estritamente na Main Thread, prevenindo travamentos e *purple warnings* de UI.
- **Separação de Responsabilidades:** Consolidação da regra de que a ViewModel não constrói a tela, atuando unicamente como gestora de estado ("Locutor de Rádio") para a View ("Ouvinte").
