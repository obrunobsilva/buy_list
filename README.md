# Buy List

Aplicativo de lista de compras desenvolvido em **Flutter** para montar a pré-lista antes de sair de casa e controlar, durante a compra, o que já foi para o carrinho e quanto está custando.

No app, ele se apresenta como **Lista de Compras**: você adiciona os itens pelo nome e, ao pegar cada produto na prateleira, informa preço e quantidade para acompanhar o total em tempo real, sem surpresa no caixa.

## Funcionalidades

- **Pré-lista de compras** com cadastro rápido dos itens pelo nome
- **Confirmação no carrinho**: ao marcar um item, o app pede preço unitário e quantidade
- **Subtotal por item e total da compra** calculados automaticamente, formatados em real (pt-BR)
- **Barra de progresso** mostrando quantos itens já estão no carrinho ("X de Y no carrinho")
- **Remoção de itens** deslizando para o lado, com opção de desfazer
- **Salvar compra** ao terminar: a lista vai para o histórico e a tela é limpa para a próxima
- **Histórico de compras** no menu lateral, com data, quantidade de itens e total de cada compra
- **Detalhes da compra salva**, com edição de preço e quantidade dos itens e remoção com desfazer
- **Exclusão de compras do histórico** pressionando e segurando o item
- **Persistência local** da lista atual e do histórico no aparelho
- **Tema claro e escuro** seguindo o sistema, com Material 3

## Tecnologias

- [Flutter](https://flutter.dev) / Dart
- Material 3
- `material_ui` — componentes de interface Material
- `shared_preferences` — persistência local da lista e do histórico
- `intl` — formatação de moeda e datas em pt-BR
- `flutter_localizations` — localização do app em português

## Como rodar

Pré-requisito: [Flutter SDK](https://docs.flutter.dev/get-started/install) instalado.

```bash
git clone https://github.com/obrunobsilva/buy_list.git
cd buy_list
flutter pub get
flutter run
```

## Autor

Desenvolvido por **Bruno Silva** — Flutter Developer | AI Engineer.

- Instagram: [@obrunobsilva](https://instagram.com/obrunobsilva)
- LinkedIn: [@obrunobsilva](https://www.linkedin.com/in/obrunobsilva)
