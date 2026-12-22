<p align="center">
  <img src="assets/app_icon.png" alt="Ícone do Greengrocer" width="110">
</p>

<h1 align="center">Greengrocer</h1>

<p align="center">
  <strong>Frutas, verduras e produtos frescos direto no seu celular.</strong><br>
  Aplicativo Flutter de compras para hortifrúti, com carrinho, pagamento via Pix e acompanhamento de pedidos.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/gerenciamento%20de%20estado-GetX-8E4EC6" alt="GetX">
  <img src="https://img.shields.io/badge/pagamento-Pix-32BCAD" alt="Pix">
</p>

<p align="center">
  <img src="docs/images/home.webp" alt="Tela principal do Greengrocer com produtos" width="300">
</p>

## Sumário

- [Sobre](#sobre)
- [Funcionalidades](#funcionalidades)
- [Como funciona](#como-funciona)
- [Tecnologias](#tecnologias)
- [Como executar](#como-executar)
- [Estrutura do projeto](#estrutura-do-projeto)

## Sobre

O **Greengrocer** é um aplicativo de compras para hortifrúti. O cliente navega por categorias como frutas, grãos, verduras, temperos e cereais, escolhe as quantidades, paga com Pix e acompanha o pedido até a entrega.

## Funcionalidades

| Recurso | Descrição |
|---|---|
| **Início com categorias** | Busca de produtos e filtro por categoria (frutas, grãos, verduras, temperos, cereais). |
| **Produtos** | Cartões com foto, nome e preço por quilo ou por unidade. |
| **Tela do produto** | Escolha da quantidade antes de adicionar ao carrinho. |
| **Carrinho** | Lista de itens com ajuste de quantidade e total do pedido. |
| **Pagamento via Pix** | Janela com QR Code e botão para copiar o código Pix. |
| **Pedidos** | Lista de pedidos com status: pagamento pendente, pago, em preparo, em entrega e entregue, além de estorno. |
| **Autenticação** | Telas de cadastro e entrada, com validação dos campos. |
| **Splash e carregamento** | Tela inicial de abertura e esqueletos (shimmer) enquanto os dados carregam. |

## Como funciona

```mermaid
flowchart LR
    A[Cliente entra no app] --> B[Escolhe produtos por categoria]
    B --> C[Define quantidades]
    C --> D[Carrinho]
    D --> E[Pagamento via Pix]
    E --> F[Pedido em Pedidos]
    F --> G[Preparo, entrega e status atualizado]
```

1. O cliente entra com a conta e navega pelas categorias ou pela busca.
2. Na tela do produto, define a quantidade e adiciona ao carrinho.
3. No carrinho, confere os itens e finaliza a compra. Um QR Code Pix é exibido para pagamento.
4. Em **Pedidos**, acompanha o andamento do pedido até a entrega.

## Tecnologias

- **Flutter** e **Dart**
- **GetX** para navegação e gerenciamento de estado
- **qr_flutter** para exibir o QR Code do Pix
- **mask_text_input_formatter** para máscaras nos campos
- **add_to_cart_animation**, **badges**, **shimmer** e **animated_text_kit** para a interface
- **intl** e **fluttertoast** para formatação e avisos

## Como executar

Pré-requisito: [Flutter SDK](https://docs.flutter.dev/get-started/install) instalado.

```bash
git clone https://github.com/ribeiro-paulo/greengrocer-app.git
cd greengrocer-app
flutter pub get
flutter run
```

## Estrutura do projeto

```
lib/
├── main.dart
└── src/
    ├── config/          # Dados de exemplo, cores e constantes
    ├── models/          # Item, carrinho, pedido e usuário
    ├── pages/           # Splash, autenticação, início, produto, carrinho, pedidos e perfil
    ├── pages_routes/    # Rotas da aplicação
    └── services/        # Utilitários
assets/                  # Frutas e ícones do app
```
