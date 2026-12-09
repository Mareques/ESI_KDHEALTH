# 🧩 Modelo de Classes — ESI-KDHEALTH

> **Disciplina:** Engenharia de Software I · Instituto Piaget
> **Projeto:** Loja online de equipamento de apoio à mobilidade

O modelo de classes mostra os dados que o sistema guarda e como se relacionam. Cada classe vai dar origem a uma tabela da base de dados e a um modelo do Django.

---

## Diagrama

```mermaid
classDiagram
    class Utilizador {
        +int id
        +string nome
        +string email
        +string palavraPasseHash
        +Perfil perfil
        +registar()
        +iniciarSessao()
        +terminarSessao()
    }
    class Morada {
        +string nomeCompleto
        +string rua
        +string numero
        +string codigoPostal
        +string localidade
    }
    class Categoria {
        +int id
        +string nome
    }
    class Produto {
        +int id
        +string nome
        +string descricao
        +decimal preco
        +int stock
        +string medidas
        +bool ativo
        +estaDisponivel() bool
    }
    class ImagemProduto {
        +string ficheiro
    }
    class Carrinho {
        +adicionarProduto()
        +alterarQuantidade()
        +removerProduto()
        +calcularTotal() decimal
    }
    class ItemCarrinho {
        +int quantidade
        +calcularSubtotal() decimal
    }
    class Encomenda {
        +string numero
        +datetime data
        +decimal total
        +EstadoEncomenda estado
        +FormaPagamento formaPagamento
        +finalizar()
        +alterarEstado()
        +cancelar()
    }
    class ItemEncomenda {
        +int quantidade
        +decimal precoUnitario
    }
    class Perfil {
        <<enumeration>>
        CLIENTE
        ADMINISTRADOR
    }
    class EstadoEncomenda {
        <<enumeration>>
        EM_PREPARACAO
        ENVIADA
        ENTREGUE
        CANCELADA
    }
    class FormaPagamento {
        <<enumeration>>
        MB_WAY
        REFERENCIA_MULTIBANCO
        CARTAO
        PAGAMENTO_NA_ENTREGA
    }
    Utilizador "1" *-- "0..1" Morada : morada guardada
    Utilizador "0..1" -- "0..1" Carrinho : tem
    Utilizador "1" --> "0..*" Encomenda : faz
    Categoria "1" --> "0..*" Produto : agrupa
    Produto "1" *-- "0..*" ImagemProduto
    Carrinho "1" *-- "0..*" ItemCarrinho
    ItemCarrinho "0..*" --> "1" Produto
    Encomenda "1" *-- "1..*" ItemEncomenda
    ItemEncomenda "0..*" --> "1" Produto
    Encomenda "1" *-- "1" Morada : entregar em
    Utilizador ..> Perfil
    Encomenda ..> EstadoEncomenda
    Encomenda ..> FormaPagamento
```

---

## Classes

| Classe | O que representa |
|---|---|
| **Utilizador** | Cliente ou administrador. O `perfil` distingue os dois. A palavra-passe é guardada com hash. |
| **Morada** | Morada de entrega. O cliente pode ter uma guardada, e cada encomenda guarda a sua própria cópia. |
| **Categoria** | Agrupa os produtos (por exemplo, equipamento de mobilidade, higiene). |
| **Produto** | Item à venda. Com `ativo = falso` deixa de aparecer no catálogo, mas continua nas encomendas antigas. |
| **ImagemProduto** | Fotografias de um produto (opcionais). |
| **Carrinho** e **ItemCarrinho** | Produtos escolhidos e quantidades, antes de finalizar a compra. |
| **Encomenda** e **ItemEncomenda** | Compra finalizada. O `precoUnitario` guarda o preço no momento da compra. |
| **Perfil**, **EstadoEncomenda**, **FormaPagamento** | Enumerações com os valores permitidos. O pagamento é simulado nesta versão. |

---

## Regras de negócio

| Regra | User Story |
|---|---|
| O `email` é único: não pode haver duas contas com o mesmo email. | US01 |
| A palavra-passe tem no mínimo 8 caracteres e é guardada com hash. | US01 |
| A `quantidade` de um `ItemCarrinho` nunca pode ser superior ao `stock` do produto. | US10 |
| O carrinho pode existir antes do login, e fica associado ao utilizador depois de iniciar sessão. | US03 |
| O código postal tem o formato 0000-000. | US11 |
| Ao alterar a morada de uma encomenda, a morada guardada do cliente não muda. | US03, US11 |
| O `total` da encomenda é a soma dos subtotais dos seus itens. | US03 |
| Ao finalizar a encomenda, o carrinho fica vazio e o stock é descontado. | US03 |
| Ao cancelar uma encomenda, as quantidades voltam ao stock. | US04 |
| Um produto removido fica com `ativo = falso` e continua visível nas encomendas antigas. | US06 |
| Só o `perfil` ADMINISTRADOR gere produtos e encomendas. | US04, US06 |

---

## Correspondência com as User Stories

| User Story | Classes envolvidas |
|---|---|
| US01 – Criar conta | Utilizador |
| US07 – Iniciar sessão | Utilizador |
| US02 – Pesquisar produtos | Produto |
| US08 – Navegar por categorias | Categoria, Produto |
| US09 – Ver detalhe do produto | Produto, ImagemProduto |
| US10 – Gerir carrinho | Carrinho, ItemCarrinho, Produto |
| US03 – Finalizar encomenda | Carrinho, Encomenda, ItemEncomenda, Morada |
| US11 – Guardar morada de entrega | Utilizador, Morada |
| US12 – Acompanhar encomendas | Utilizador, Encomenda |
| US04 – Gerir encomendas | Encomenda (`alterarEstado`, `cancelar`) |
| US05 – Letra e botões grandes | Não tem classe (é uma característica da interface) |
| US06 – Gerir produtos | Produto, ImagemProduto, Categoria |
