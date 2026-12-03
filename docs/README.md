# Mapa de projetos do repositório

Este repositório hospeda vários produtos. O backend é **um único app Laravel**
(rotas, migrations e testes compartilhados); cada produto tem seu espaço
identificado por pasta ou namespace. Use este mapa para saber onde mexer.

| Projeto | Epic | Backend Laravel | Frontend | Documentação |
| --- | --- | --- | --- | --- |
| MK Gestão (gestão e PDV) | WIL-5 | `app/Http/Controllers/*.php` (raiz), `Controllers/Mk` (empresas e dashboard), `Controllers/Auth`, `Controllers/Settings`, `app/Models/*.php` (raiz), `app/Actions/{Cashier,Companies,CompanyUsers}`, `routes/web.php`, `routes/settings.php` | `resources/js/pages/{Dashboard,Cashier,Products,Expenses,Reports,company,mk,auth,settings}`, `resources/js/components` (raiz, `dashboard/`, `mk/`, `ui/`) | `MK_GESTAO_CONTEXT.md` (raiz), `docs/mk-gestao/` |
| Site MK Negócios (institucional e imóveis) | WIL-6 | `app/Http/Controllers/Site`, `routes/site.php`, `config/site.php`, `resources/views/site.blade.php`; imóveis: `Models/Property*`, `Controllers/Mk/Property*`, `Controllers/Api/PublicPropertyController` | `resources/js/{pages,components,layouts,composables,lib,types}/site/` | `docs/site-mk-negocios/` |
| CyberCoffe (lan house) | WIL-33 | `*/CyberCoffe/` em `app/` e `database/factories`, migrations `cc_*`, `routes/cybercoffe.php`, `tests/Feature/CyberCoffe` | `cybercoffe/` (SPA própria) | `docs/hermes/02 - CyberCoffe App.md` |
| App Academia | WIL-19 | `*/Gym/` em `app/` (inclui `Controllers/Api/Gym`) e `database/factories`, migrations `gym_*`, `routes/academia.php`, `config/academia.php` | `academia/` (SPA própria) | `docs/hermes/03 - App Academia.md` |
| Totem de Impressão | WIL-48 | `*/Totem/` em `app/`, `Models/{Totem,Print*}`, `Controllers/Mk/TotemController`, `routes/api.php` (`totem/v1`), migrations `totems`/`print_*`, `config/totem.php` | `totem/` (SPA própria) | `totem/NOTAS_TOTEM.md`, `docs/hermes/04 - Totem de Impressão.md` |

`docs/hermes/` reúne o índice geral de projetos e tickets (Hermes).

Compartilhado entre todos: `bootstrap/`, `config/` (exceto os arquivos por
projeto acima), `app/Providers`, `resources/js/components/ui`, `resources/css`,
`package.json`, `composer.json`.

## Convenção

Arquivos de um projeto ficam numa subpasta com o nome dele dentro da pasta do
tipo (`pages/site/`, `Controllers/CyberCoffe/`, `Models/Gym/`...). Evite criar
arquivos de um projeto na raiz de uma pasta compartilhada.
