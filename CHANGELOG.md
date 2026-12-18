# Changelog

Todas as mudanças notáveis neste projeto serão documentadas aqui.

O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/)
e este projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

---

## [Unreleased]

### Adicionado
- Arquivo `LICENSE` (MIT), coerente com o `composer.json`
- Suporte ao Laravel 12.x e 13.x
- Testes automatizados com Pest
- GitHub Actions CI com matriz PHP 8.2–8.4 × Laravel 12–13
- Templates de issue e PR
- `CONTRIBUTING.md` e `CHANGELOG.md`

### Corrigido
- Validação real do parâmetro `state` via sessão com `hash_equals()` (proteção CSRF)
- Tratamento de erros no callback: `error` do Gov.br, falhas de rede e JWT inválido
- Remoção de dependência hard-coded em `App\Models\User` e `App\Http\Controllers\Controller`

### Alterado
- **BREAKING:** requisitos mínimos elevados para PHP ^8.2 e Laravel ^12.0|^13.0; removido suporte a PHP < 8.2 e a Laravel 8, 9, 10 e 11 (fim de vida, com vulnerabilidades conhecidas bloqueadas pelo `composer audit`)
- **BREAKING:** `firebase/php-jwt` atualizado de `^6.0` para `^7.0` (corrige o advisory PKSA-y2cr-5h3j-g3ys; a API `JWT::decode`/`JWK::parseKeySet` usada pelo pacote não mudou)
- Dependências de desenvolvimento: `orchestra/testbench` ^10|^11, `pestphp/pest` ^3|^4
- `AuthController` agora usa `Illuminate\Routing\Controller` (sem dependência do app)
- Modelo de usuário configurável via `govbr.user_model` ou `auth.providers.users.model`

---

## [1.0.0] — 2024-01-01

### Adicionado
- Autenticação OIDC com Gov.br (fluxo authorization code)
- Validação de JWT via JWK com cache de 24 horas
- Middleware `govbr.auth` para proteção de rotas
- Suporte a Laravel 8.x, 9.x, 10.x e 11.x
