# RotaCerta

Aplicativo Flutter que reúne consulta de endereços, condições do tempo e controle de caixa para motociclistas e entregadores autônomos.

## Funcionalidades

| Tela | O que você pode fazer |
| --- | --- |
| **Endereços** | Consultar um CEP pelo ViaCEP, complementar o endereço com número ou bloco e adicionar ou remover paradas da lista do dia. |
| **Clima Rota** | Ver temperatura, sensação térmica, umidade e velocidade do vento pelo Open-Meteo. A tela exibe um alerta conforme a condição meteorológica e a velocidade do vento. |
| **Caixa/Gastos** | Registrar ganhos e gastos, consultar o extrato e acompanhar o saldo líquido. A cotação do dólar em reais, consultada na AwesomeAPI, aparece como referência. |

A consulta de clima cobre São Caetano do Sul, Santo André, São Bernardo do Campo, Mauá, Diadema e o centro de São Paulo. As consultas às APIs exigem conexão com a internet. As paradas e os lançamentos ficam em memória e são reiniciados ao sair da aba correspondente.

## Como executar no Android

Com o Flutter instalado, um emulador Android ativo ou um aparelho conectado, execute os comandos abaixo a partir da raiz do repositório. O projeto usa Dart 3, conforme o `pubspec.yaml`.

```sh
flutter create --platforms=android --project-name rotacerta .
flutter pub get
flutter run
```

O primeiro comando gera os arquivos da plataforma Android, que precisam ser criados no primeiro uso do clone.

## Estrutura

- `lib/main.dart` inicia o aplicativo.
- `lib/screens/` contém a navegação principal e as três telas.
- `lib/services/api_service.dart` concentra as consultas às APIs externas.
- `docs/` reúne o protótipo, a pesquisa de campo e as capturas do aplicativo.

## Protótipo e pesquisa de campo

- [Protótipo de baixa fidelidade](docs/prototipo_baixa_fidelidade.png)
- [Pesquisa de campo tabulada com 15 profissionais](docs/pesquisa_campo_tabulada.xlsx)
- [Capturas das telas do aplicativo](docs/prints_sistema/)

## Projeto acadêmico

Projeto semestral da disciplina de **Programação para Dispositivos Móveis** da Universidade Municipal de São Caetano do Sul (USCS), ministrada pelo Prof. Me. Raphael Lopes de Souza.

**Integrantes**

Rafael da Silva Melo, Nicolas Henrique Mendes, Miguel Varjão e Leonardo de Paula.
