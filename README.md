# Rust Macros Processuais

Projeto de exemplo em Rust para demonstrar o uso de *procedural macros* com `derive`.

Neste repositório, a macro `MeuTrait` é gerada automaticamente a partir do crate `macro_derive` e aplicada a tipos do binário principal. O comportamento padrão da macro cria uma implementação de `MeuTrait` que retorna a mensagem `Implementação padrão de MeuTrait`.

## Estrutura do projeto

- `macro_derive_traits`: define o trait `MeuTrait`.
- `macro_derive`: implementa a macro de derivação `#[derive(MeuTrait)]`.
- `src/main.rs`: exemplo de uso da macro com implementação padrão e implementação personalizada.

## O que o exemplo faz

No arquivo `src/main.rs`, existem três cenários:

1. `MinhaStruct` usa `#[derive(MeuTrait)]` e recebe a implementação automática da macro.
2. `TipoPadrao` também usa `#[derive(MeuTrait)]` e exibe a mensagem padrão.
3. `TipoCustomizado` implementa `MeuTrait` manualmente, substituindo o comportamento padrão.

## Exemplo de uso

```rust
use macro_derive_traits::MeuTrait;
use macro_derive::MeuTrait;

#[derive(MeuTrait)]
struct MinhaStruct {}

fn macro_processual() {
    let minha_instancia = MinhaStruct {};
    println!("{}", minha_instancia.minha_funcao());
}

#[derive(MeuTrait)]
struct TipoPadrao {}

struct TipoCustomizado {}

impl MeuTrait for TipoCustomizado {
    fn minha_funcao(&self) -> String {
        String::from("Implementação *** customizada de MeuTrait")
    }
}

fn imprime_mensagem<T: MeuTrait>(item: &T) {
    println!("{}", item.minha_funcao());
}
```

## Saída esperada

Ao executar o programa, a saída será semelhante a:

```text
Implementação padrão de MeuTrait
Implementação padrão de MeuTrait
Implementação *** customizada de MeuTrait
```

## Como executar

```bash
cargo run
```

## Observação

Se você quis dizer literalmente `README.rs`, o formato mais apropriado para documentação de projeto é `README.md`.