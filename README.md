# MyBooks (MyLibrary)

Aplicativo Android nativo, escrito em Kotlin, para organizar uma biblioteca pessoal de livros. É possível ver a lista de livros, marcar e desmarcar favoritos, consultar os detalhes de cada livro e excluí-lo. Os dados ficam salvos no próprio aparelho, com Room (SQLite).

O projeto foi desenvolvido para praticar os fundamentos do desenvolvimento Android com interface em XML, arquitetura MVVM e persistência local.

## Funcionalidades

- **Início:** lista com todos os livros, com título, autor e botão de favorito.
- **Favoritos:** tela exclusiva com os livros favoritados e uma mensagem quando não há nenhum.
- **Detalhes:** título, autor e gênero do livro, com marcador colorido conforme o gênero (por exemplo, Terror e Fantasia têm cores próprias).
- **Favoritar e desfavoritar:** disponível na lista e na tela de detalhes, com atualização automática das telas.
- **Excluir livro:** com diálogo de confirmação e mensagem de sucesso.
- **Dados iniciais:** na primeira execução, o banco já é criado com 20 livros.
- **Navegação:** barra inferior entre Início e Favoritos, e navegação para a tela de detalhes.

## Tecnologias

| Área | O que foi usado |
|---|---|
| Linguagem | Kotlin |
| Interface | XML, ViewBinding, Material Components, ConstraintLayout, RecyclerView |
| Arquitetura | MVVM (ViewModel, LiveData e Repository) |
| Banco de dados | Room (SQLite), com Entity, DAO e Database |
| Assincronismo | Coroutines e Kotlin Flow |
| Navegação | Navigation Component, Fragments e BottomNavigationView |
| Build | Gradle (Kotlin DSL), catálogo de versões (`libs.versions.toml`) e KSP |
| Versões | minSdk 26, targetSdk 35 |

## Arquitetura

O app separa responsabilidades em camadas:

```
app/src/main/java/com/ricardocarvalho/mylibrary/
├── entity/       BookEntity (tabela "Book" no Room)
├── repository/   BookDAO, BookDatabase e BookRepository
├── viewmodel/    HomeViewModel, FavoriteViewModel e DetailsViewModel
├── ui/           MainActivity, Fragments, adapter, viewholder e listener
└── helper/       Constantes usadas na navegação
```

- A **UI** (Fragments) observa os dados dos ViewModels e apenas exibe o resultado.
- Os **ViewModels** expõem `LiveData` e chamam o repositório dentro de `viewModelScope`.
- O **Repository** centraliza o acesso aos dados e esconde o DAO do restante do app.
- O **Room** devolve as listas como `Flow`, então a tela se atualiza sozinha quando um livro é favoritado ou excluído.

## Como executar

1. Instale o [Android Studio](https://developer.android.com/studio) em uma versão recente.
2. Clone o repositório:
   ```bash
   git clone https://github.com/ricardo0726/mylibrary.git
   ```
3. Abra a pasta do projeto no Android Studio e aguarde a sincronização do Gradle.
4. Execute em um emulador ou em um aparelho com Android 8.0 (API 26) ou superior.

## Próximos passos

- Cadastro e edição de livros pelo próprio app.
- Busca e filtro por gênero.
- Testes unitários para os ViewModels e o Repository.

## Autor

**Ricardo Carvalho**
[LinkedIn](https://www.linkedin.com/in/ricardo0726) · [GitHub](https://github.com/ricardo0726)
