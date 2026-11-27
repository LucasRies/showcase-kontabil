# Kontabil — Case Study

> Plataforma de gestão para escritórios de contabilidade e condomínios. O código-fonte está em repositório privado; aqui estão o problema, as decisões de arquitetura, o processo de qualidade e as evidências.

![Tour guiado — clientes](docs/tour-desktop.png)

## Resumo

| | |
|---|---|
| **Papel** | Desenvolvedor full stack, da especificação ao deploy |
| **Período** | 2024–2026 · 148 commits · último em 26/11/2026 |
| **Backend** | Laravel 13, Fortify (auth), Wayfinder, Sentry |
| **Frontend** | Inertia v3, React 19, TypeScript, Tailwind v4, shadcn/ui, Recharts |
| **Dados** | SQLite em dev, MySQL 8 em prod, Redis em prod |
| **Testes** | Pest + RefreshDatabase, Playwright, axe-core, testes de responsividade e *performance budget* |
| **Entrega** | CI com `composer ci:check`, deploy nativo com aquecimento de caches |

## O problema

Escritórios contábeis e condominiais lidam com muitas rotinas correlatas — cadastro de clientes, documentos, obrigações, comunicação, faturamento e relatórios — normalmente espalhadas por planilhas, e-mails e sistemas desconectados. A plataforma reúne essas rotinas em um único produto com permissões por perfil e histórico auditável.

## O que foi entregue

- **Cadastro e gestão de clientes** com filtros por nome, documento, nome fantasia, tipo, regime tributário e status.
- **Módulos financeiros:** faturamento, relatórios e indicadores no dashboard.
- **Fluxo de obrigações e tarefas**, documentos, mensagens e comunicados.
- **Guia "Primeiros passos"** e glossário oficial integrados à aplicação, com tour em desktop e mobile.
- **Acessibilidade e tema claro/escuro** tratados como requisito, não como ajuste final.
- **Deploy nativo em produção** com cache aquecido após a troca de symlink.

## Arquitetura

| Camada | Decisão | Por quê |
|---|---|---|
| Backend | Laravel 13 + Fortify + Inertia 3 | Monólito bem estruturado, auth pronta e renderização sem fronteira de API separada |
| Rotas | Wayfinder (helpers gerados) | Tipagem entre backend e frontend sem duplicar assinaturas de rotas |
| UI | React 19 + Tailwind 4 + shadcn/ui | Componentes consistentes, tema único e iteração rápida de interface |
| Qualidade | Pest + Playwright + axe + Pint + ESLint | Feedback rápido em cada PR, incluindo acessibilidade e performance |
| Deploy | Nativo, symlink + warm caches | Troca atomizada com caches já populados, sem janela fria |

## Qualidade como parte do processo

O comando `composer ci:check` executa, na mesma esteira:

```
composer audit          # vulnerabilidades de dependências
pint --test             # estilo PHP
pnpm lint:check         # ESLint
pnpm format:check       # Prettier
pnpm build              # bundle de produção
pnpm types:check        # TypeScript
tsc -p tsconfig.playwright.json --noEmit
guides:audit --strict   # consistência da documentação do guia
php artisan test        # suíte Pest
```

Além disso:

- Suíte **E2E no navegador** com Playwright cobrindo o guia e os fluxos do dashboard.
- **Auditoria de acessibilidade com axe** nos temas claro e escuro.
- **Matriz de viewport** e orçamento de performance validados em CI.
- Base canônica de QA restaurável com `php artisan qa:reset`, para cada issue começar de um estado conhecido.

## Decisões que valem destaque

1. **Listas do dashboard via *deferred prop*** com esqueletos que preservam geometria — a página não "pula" quando os dados chegam.
2. **Acessibilidade automatizada:** axe roda em CI, então regressões de contraste/estrutura falham o build antes do review.
3. **Documentação como código:** SRS, SDS, planos e handoffs versionados e auditados por comando (`guides:audit --strict`).
4. **Deploy com aquecimento de cache** após o symlink swap — corrigido em `fix: warm deployment caches after symlink swap (#15)`.

## Evidências

<table>
  <tr>
    <td><img src="docs/tour-desktop.png" width="100%" alt="Tour guiado de clientes"></td>
    <td><img src="docs/central-desktop.png" width="100%" alt="Central de ajuda e guia"></td>
  </tr>
  <tr>
    <td><img src="docs/wireframe.png" width="100%" alt="Wireframe do dashboard"></td>
    <td></td>
  </tr>
</table>

## Números

| Métrica | Valor |
|---|---|
| Commits | 148 |
| Última entrega | 26/11/2026 |
| PRs recentes | #11 a #15 (guia, QA, deploy, correções de CI) |
| Documentação de produto | SRS, SDS, plano de implementação, handoffs e ADRs |

## Sobre o código

O repositório original permanece privado por envolver regras de negócio de um produto em operação. Este case study existe para mostrar o乞 que pode ser mostrado com segurança: arquitetura, decisões, testes, documentação e resultado.

**Autor:** Lucas Ries · [LinkedIn](https://www.linkedin.com/in/lucas-ries/) · [GitHub](https://github.com/LucasRies)
