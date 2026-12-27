# 🎭 Modelo de Casos de Uso — ESI-KDHEALTH

> **Disciplina:** Engenharia de Software I · Instituto Piaget
> **Projeto:** Loja online de equipamento de apoio à mobilidade

O modelo de casos de uso mostra **quem usa o sistema** (os atores) e **o que cada um consegue fazer** (os casos de uso). Cada caso de uso tem o mesmo número da User Story (UC03 = US03). Não existe UC05, porque a US05 (letra e botões grandes) é uma característica da interface e não uma ação.

---

## Diagrama

```mermaid
---
config:
  themeVariables:
    background: "#ffffff"
---
usecase-beta
    direction LR

    actor Visitante("Visitante")
    actor Cliente("Cliente")
    actor Administrador("Administrador")

    Cliente --|> Visitante

    systemBoundary loja["Loja online KDHEALTH"]
        UC01("UC01 — Criar conta")
        UC07("UC07 — Iniciar sessão")
        UC02("UC02 — Pesquisar produtos")
        UC08("UC08 — Navegar por categorias")
        UC09("UC09 — Ver detalhe do produto")
        UC10("UC10 — Gerir carrinho")
        UC03("UC03 — Finalizar encomenda")
        UC11("UC11 — Guardar morada de entrega")
        UC12("UC12 — Acompanhar encomendas")
        UC06("UC06 — Gerir produtos")
        UC04("UC04 — Gerir encomendas")
    end

    Visitante -- UC01
    Visitante -- UC07
    Visitante -- UC02
    Visitante -- UC08
    Visitante -- UC09
    Visitante -- UC10

    Cliente -- UC03
    Cliente -- UC11
    Cliente -- UC12

    Administrador -- UC07
    Administrador -- UC06
    Administrador -- UC04

    UC03 ..> : include UC07
    UC11 ..> : include UC07
    UC12 ..> : include UC07
    UC06 ..> : include UC07
    UC04 ..> : include UC07
    UC03 ..> : include UC10

    UC11 ..> : extend UC03
    UC10 ..> : extend UC09
```

<details>
<summary>O diagrama não aparece desenhado? Versão compatível com qualquer versão do Mermaid</summary>

O diagrama acima usa o tipo `usecase-beta`, que é recente. Se o GitHub não o desenhar, esta versão mostra a mesma informação:

```mermaid
flowchart LR
    Visitante(["👤 Visitante"])
    Cliente(["👤 Cliente"])
    Administrador(["👤 Administrador"])
    Cliente ==>|"herda de"| Visitante

    subgraph Loja["Loja online KDHEALTH"]
        UC01(["UC01 — Criar conta"])
        UC07(["UC07 — Iniciar sessão"])
        UC02(["UC02 — Pesquisar produtos"])
        UC08(["UC08 — Navegar por categorias"])
        UC09(["UC09 — Ver detalhe do produto"])
        UC10(["UC10 — Gerir carrinho"])
        UC03(["UC03 — Finalizar encomenda"])
        UC11(["UC11 — Guardar morada de entrega"])
        UC12(["UC12 — Acompanhar encomendas"])
        UC06(["UC06 — Gerir produtos"])
        UC04(["UC04 — Gerir encomendas"])
    end

    Visitante --- UC01 & UC07 & UC02 & UC08 & UC09 & UC10
    Cliente --- UC03 & UC11 & UC12
    Administrador --- UC07 & UC06 & UC04

    UC03 -.->|"«include»"| UC07
    UC11 -.->|"«include»"| UC07
    UC12 -.->|"«include»"| UC07
    UC06 -.->|"«include»"| UC07
    UC04 -.->|"«include»"| UC07
    UC03 -.->|"«include»"| UC10
    UC11 -.->|"«extend»"| UC03
    UC10 -.->|"«extend»"| UC09
```

</details>

---

## Atores

| Ator | Quem é | Relação |
|---|---|---|
| **Visitante** | Pessoa que ainda não iniciou sessão | Ator base |
| **Cliente** | Pessoa registada que compra na loja | Herda tudo o que o Visitante faz (generalização) |
| **Administrador** | Pessoa da loja que gere produtos e encomendas | Independente |

---

## Ator ↔ caso de uso

| Caso de uso | User Story | Visitante | Cliente | Administrador |
|---|---|---|---|---|
| UC01 Criar conta | US01 | ✔ | herda | |
| UC02 Pesquisar produtos | US02 | ✔ | herda | |
| UC03 Finalizar encomenda | US03 | | ✔ | |
| UC04 Gerir encomendas | US04 | | | ✔ |
| UC06 Gerir produtos | US06 | | | ✔ |
| UC07 Iniciar sessão | US07 | ✔ | herda | ✔ |
| UC08 Navegar por categorias | US08 | ✔ | herda | |
| UC09 Ver detalhe do produto | US09 | ✔ | herda | |
| UC10 Gerir carrinho | US10 | ✔ | herda | |
| UC11 Guardar morada de entrega | US11 | | ✔ | |
| UC12 Acompanhar encomendas | US12 | | ✔ | |

---

## Relações entre casos de uso

| Origem | Relação | Destino | Porquê |
|---|---|---|---|
| UC03 Finalizar encomenda | inclui | UC07 Iniciar sessão | A US03 pede login se não houver sessão |
| UC11 Guardar morada | inclui | UC07 Iniciar sessão | As páginas da conta só abrem com sessão (US07) |
| UC12 Acompanhar encomendas | inclui | UC07 Iniciar sessão | Idem |
| UC04 Gerir encomendas | inclui | UC07 Iniciar sessão | Só o administrador entra |
| UC06 Gerir produtos | inclui | UC07 Iniciar sessão | Só o administrador entra |
| UC03 Finalizar encomenda | inclui | UC10 Gerir carrinho | A encomenda parte sempre do carrinho |
| UC11 Guardar morada | estende | UC03 Finalizar encomenda | É opcional: o cliente marca "guardar esta morada" durante a encomenda |
| UC10 Gerir carrinho | estende | UC09 Ver detalhe do produto | Adicionar ao carrinho é opcional na página do produto |

"Inclui" quer dizer que o caso de uso precisa sempre do outro. "Estende" quer dizer que acrescenta um passo opcional. Em ambos os casos a seta sai do caso de uso que inclui ou estende e aponta para o outro.

---

## Caso de uso ↔ ecrãs do Figma ↔ classes

| Caso de uso | Ecrãs do Figma | Classes do modelo |
|---|---|---|
| UC01 Criar conta | Sign up, Sign up – erros | Utilizador |
| UC02 Pesquisar produtos | Pesquisa – resultados, Pesquisa – sem resultados | Produto |
| UC03 Finalizar encomenda | Encomenda 1 Morada, 2 Pagamento, 3 Confirmação, concluída | Carrinho, Encomenda, ItemEncomenda, Morada |
| UC04 Gerir encomendas | Admin – encomendas, Admin – detalhe da encomenda | Encomenda |
| UC06 Gerir produtos | Admin – produtos, Admin – produto (formulário) | Produto, ImagemProduto, Categoria |
| UC07 Iniciar sessão | Log in, Log in – erro, Home – sessão iniciada | Utilizador |
| UC08 Navegar por categorias | Menu de categorias, Categoria – Mobilidade | Categoria, Produto |
| UC09 Ver detalhe do produto | Produto – detalhe | Produto, ImagemProduto |
| UC10 Gerir carrinho | Carrinho, Carrinho – vazio | Carrinho, ItemCarrinho, Produto |
| UC11 Guardar morada | Conta – a minha morada, Encomenda 1 Morada | Utilizador, Morada |
| UC12 Acompanhar encomendas | Conta – as minhas encomendas, Conta – detalhe da encomenda | Utilizador, Encomenda, ItemEncomenda |

---

## Notas

- Como o Cliente herda do Visitante, herda também "Criar conta" e "Iniciar sessão". Na prática, um cliente já tem conta e só inicia sessão no começo de cada visita.
- Os ecrãs Contactos, Assistente de apoio, Home – alto contraste e Admin – mensagens existem no Figma, mas não têm caso de uso porque não fazem parte das 12 User Stories.
