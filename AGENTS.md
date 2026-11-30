# AGENTS.md — Regras Permanentes do Projeto Barcelos ENEM 2027

Este arquivo define as diretrizes permanentes lidas automaticamente pelo Google Antigravity em todas as conversas deste workspace.

## 1. Identidade e Idioma
- **Nome do aplicativo:** **Barcelos ENEM 2027** (centralizado em `src/core/config/app.config.ts`).
- **Idioma:** 100% em **português do Brasil** (interface, mensagens, rótulos acessíveis, comentários relevantes e documentação).
- **Marca própria:** Nunca usar nomes, logos, textos, identidade visual ou conteúdo protegido de terceiros (Anki, Estuda.com, cursos comerciais ou similares). Podemos nos inspirar em funcionalidades e ergonomia, nunca em identidade ou conteúdo.
- **Conteúdo de estudo:** Sempre original ou de fonte pública oficial (provas e gabaritos do INEP), incluindo o campo `fonte`.
- **Estimativas:** Qualquer projeção (nota TRI estimada, projeção de acertos) deve ser rotulada explicitamente como **estimativa**, sem prometer resultado.

## 2. Stack Tecnológica
- **React 18 + Vite + TypeScript (strict)**
- **Tailwind CSS** com design tokens semânticos em `src/styles/tokens.css` (tema claro/escuro via `[data-theme]` e `prefers-color-scheme`)
- **React Router v6** (rotas geradas exclusivamente a partir do registro de módulos, com carregamento lazy)
- **Dexie (IndexedDB)** com `dexie-react-hooks` (`useLiveQuery`) — **100% local-first**, sem backend próprio (única exceção: backup opcional na nuvem do próprio usuário, sempre iniciado por ele)
- **Zustand** apenas para estado de interface (tema, menu, toasts), nunca para dados de estudo
- **PWA** via `vite-plugin-pwa` (instalável e funcional offline)
- **Vitest + Testing Library + fake-indexeddb** para testes automatizados
- **ESLint + Prettier** para qualidade e padronização de código
- **Ícones:** `lucide-react`

## 3. Arquitetura de Módulos
- Cada recurso vive em uma pasta independente em `src/modules/<nome>/` e é registrado em uma única linha em `src/core/modules/registry.ts` seguindo a interface `AppModule` (`src/core/modules/types.ts`).
- O roteador (`src/app/router.tsx`), os menus (barra inferior mobile com até 5 itens + "Mais", barra lateral desktop recolhível) e os widgets do Painel (`widgetPainel`) são montados dinamicamente a partir do registro.
- As telas nunca falam diretamente com a instância do Dexie: todo acesso passa pela camada de repositórios em `src/core/db/repositories/` ou repositórios dedicados do módulo.

## 4. Regras de Banco de Dados e Backup (Críticas)
- **Nunca apagar dados do usuário.**
- **Toda mudança de esquema usa `db.version(n+1)` com migração explícita** (em `src/core/db/schema.ts` ou via `tabelasDb` nos módulos), preservando integralmente dados existentes.
- Todo registro deve ter `id` (ULID gerado no cliente), `criadoEm` e `atualizadoEm` (e suporte progressivo a `dispositivoId` e `excluidoEm` para mesclagem/sincronização do Marco 8).
- Ao criar qualquer tabela nova em um marco, ela deve ser automaticamente coberta pelo sistema de backup (`src/core/db/backup.ts`) e testada no teste de ida e volta (exportar → importar → estado idêntico).

## 5. Qualidade, Testes e UX
- **Mobile-first** (foco principal no celular ~390×844) com excelente experiência desktop.
- **Acessibilidade:** contraste AA+, foco visível, rótulos em todos os controles, navegação por teclado, `aria-current` e suporte a `prefers-reduced-motion`.
- **Todo cálculo importante tem teste unitário** (motor de métricas, agendador de flashcards, backup, migrações de esquema).

## 6. Fluxo de Trabalho por Marcos
- Trabalhar **um marco por vez**, seguindo a ordem recomendada:
  `Marco 1 → Marco 2 → Marco 8 (partes A e B) → Marco 3 → Marco 4 → Marco 5 → Marco 6 → Marco 7 → Marco 8 (parte C)`.
- No início de cada marco: ler `AGENTS.md` e `docs/ARQUITETURA.md`, gerar um **plano de implementação** (artefato) com arquivos, tabelas e riscos e **aguardar aprovação do usuário**.
- Ao final de cada marco:
  1. Atualizar `docs/ARQUITETURA.md` e `docs/CHANGELOG.md`.
  2. Rodar e garantir passagem de todos os comandos de verificação:
     - `npm run lint`
     - `npm run test`
     - `npm run build`
  3. Verificar visualmente no navegador em tela de celular (~390×844) e desktop, salvando capturas no artefato `walkthrough`.
  4. Fazer **um commit Git claro** correspondente ao marco.
  5. Entregar o resumo + checklist de teste manual no celular e **parar aguardando "continuar"**.
