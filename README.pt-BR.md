<p align="center">
  <img src="docs/assets/notificapag_logo.webp" width="96" alt="Logo do NotificaPag" />
</p>

<h1 align="center">NotificaPag — Base de Dados Mock</h1>

<p align="center">
  <a href="./README.md">English</a> · <strong>Português (BR)</strong>
</p>

> **Protótipo Acadêmico (MVP):** Desenvolvido em 2026 como trabalho de faculdade. Mantido como referência arquivada do ecossistema do projeto.

Conjunto de dados sintéticos em JSON consumido pelo [`notificapag-api-core`](https://github.com/EuFellipeLima/notificapag-api-core) via Git submodule para simular perfis de clientes e cenários de cobrança durante o desenvolvimento e apresentações.

## Visão Geral dos Dados

O arquivo `banco.json` contém **6 cadastros fictícios** com CPFs, datas de nascimento, telefones e listas de parcelas cobrindo diferentes cenários:

- Parcelas em estados mistos (`aberta`, `atrasada`, `paga`)
- Histórico totalmente quitado
- Múltiplas parcelas em atraso
- Parcelas em aberto de alto valor

> Todos os dados presentes em `banco.json` são fictícios e foram criados exclusivamente para testes e demonstração acadêmica.

## Repositórios Relacionados

| Repositório | Papel |
| :--- | :--- |
| [`notificapag-app-mobile`](https://github.com/EuFellipeLima/notificapag-app-mobile) | Aplicativo móvel em React Native (Expo) |
| [`notificapag-api-core`](https://github.com/EuFellipeLima/notificapag-api-core) | API REST em Node.js / Express |
| **`notificapag-db-mock`** | Base de dados sintética em JSON (este repositório) |

## Licença

Todos os direitos reservados — © 2026 Fellipe Lima. Disponibilizado exclusivamente para avaliação acadêmica e demonstração de portfólio. Veja [`LICENSE`](./LICENSE) para mais detalhes.
