# AB Filmes

Catálogo de filmes em PHP com cadastro de usuários, login, avaliações e uma área de filmes do usuário. O projeto pratica a organização de uma aplicação web com controllers, modelos, templates e persistência em SQLite.

- [Controllers/](Controllers/) atende os fluxos de filmes, avaliações e sessão.
- [Models/](Models/) representa filmes, usuários e avaliações.
- [Views/](Views/) reúne os templates e [public/](public/) contém o ponto de entrada.

## Executar localmente

Use PHP 8.x com PDO SQLite. Execute o servidor a partir de `public/` para manter os caminhos relativos usados pelo código. Use uma cópia local para experimentar o banco SQLite incluído no repositório.

```bash
composer install
cd public
php -S localhost:8000 index.php
```

Abra `http://localhost:8000`.

Em sistemas de arquivos sensíveis a maiúsculas, há uma diferença entre `controllers` no teste de existência de [routes.php](routes.php) e o nome `Controllers/` no repositório. Algumas rotas podem depender desse ajuste para funcionar em Linux.
