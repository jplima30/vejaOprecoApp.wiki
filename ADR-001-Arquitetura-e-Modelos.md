# ADR 001: Arquitetura MVVM e Padrão Data-Driven

## Contexto
O aplicativo "Veja O Preço" (iOS) precisará consumir dados padronizados do nosso backend (Firestore e Scrapers). Para garantir uma interface reativa e testável, precisamos definir a base arquitetural antes de iniciarmos as telas.

## Decisão
1. **Arquitetura MVVM (Model-View-ViewModel):** Adotada para separar estritamente a interface (Views) da regra de negócios (ViewModels) e dos dados (Models).
2. **Abordagem Data-Driven:** A construção será iniciada sempre pela camada de Modelos, refletindo o contrato JSON exato retornado pelo backend.

## Contrato de Dados (Model)
Baseado na documentação do backend, a entidade central `OfertaItem` será estruturada com suporte ao protocolo `Codable` e `Identifiable` (utilizando um ID composto por `produto + loja`):

```swift
struct OfertaItem: Codable, Identifiable {
    var id: String { return produto + loja }
    let produto: String
    let preco: Double
    let unidade: String
    let categoria: String
    let imagem: String? 
    let validade: String
}
```

## Consequências
* **Positivas:** Desacoplamento da interface gráfica; facilidade em criar dados "falsos" (Mocks) para pré-visualização no SwiftUI sem depender de conexão real.
* **Negativas:** Exige maior planejamento da camada de dados antes da recompensa visual de ver a tela funcionando.
