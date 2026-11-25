# Plano de produêÂ§êÂ£o ê¢â¬â Claude Code for Normal People (formato v5)

Fonte: transcript do vêÂ­deo "Claude Code for Normal People (6 Hour Course)" (Nate Herk, YouTube).
Formato de destino: `formato-curso-v5` (ARCKHê, dark editorial, pêÂ¡gina êÂºnica com roteamento por hash, retenêÂ§êÂ£o com portêÂ£o de completude).

## EstratêÂ©gia de tokens
- Transcript (gigante) foi lido **uma êÂºnica vez** na sessêÂ£o principal e jêÂ¡ foi condensado em 10 briefs por mêÂ³dulo (`content/briefs/modulo-XX.md`). Nenhuma fase depois desta precisa reler o transcript bruto.
- A sessêÂ£o principal (orquestradora) **nêÂ£o carrega** a skill `formato-curso-v5` nem HTML grande ê¢â¬â isso fica sêÂ³ dentro de subagentes novos (nêÂ£o-fork), cada um com contexto mêÂ­nimo: seu brief + o "contrato de fragmento" da Fase 1.
- Fase 1 gera o shell compartilhado (head/CSS/JS/nav/êÂ­ndice da trilha) **uma vez** + um contrato curto (classes, atributos, esqueleto de fragmento) que os mêÂ³dulos seguintes reusam sem precisar reler o shell inteiro.
- MêÂ³dulo 1 êÂ© construêÂ­do sozinho como **exemplar dourado**, revisado, e sêÂ³ depois vira template concreto para os agentes que fazem os mêÂ³dulos 2ê¢â¬â10 (evita 9 mêÂ³dulos divergentes e retrabalho caro).
- Fan-out final em lotes de 2ê¢â¬â3 mêÂ³dulos por agente (amortiza custo de carregar skill + contrato).
- Montagem final = concatenaêÂ§êÂ£o determinêÂ­stica dos fragmentos (sem LLM).
- Cada fase termina com commit git ê¢â¬â nada se perde se a sessêÂ£o cair.

## Fases

- [x] Fase 0 ê¢â¬â PreparaêÂ§êÂ£o: estrutura de pastas, git init (autor NeiMaldaner), PLAN.md
- [x] Fase 0.1 ê¢â¬â ExtraêÂ§êÂ£o dos 10 briefs condensados do transcript ê¢â â `content/briefs/`
- [ ] Fase 1 ê¢â¬â Shell v5: head/nav/CSS/JS/êÂ­ndice da trilha + `content/CONTRATO-FRAGMENTO.md`
- [ ] Fase 2 ê¢â¬â MêÂ³dulo 1 (exemplar dourado) ê¢â¬â revisêÂ£o humana antes de prosseguir
- [ ] Fase 3 ê¢â¬â MêÂ³dulos 2ê¢â¬â10 (fan-out em lotes, usando mêÂ³dulo 1 como template)
- [ ] Fase 4 ê¢â¬â Montagem final (`curso.html`), verificaêÂ§êÂ£o com agent-browser (hash routing, portêÂ£o de completude)
- [ ] Fase 5 ê¢â¬â PublicaêÂ§êÂ£o (git push) ê¢â¬â sêÂ³ quando o usuêÂ¡rio confirmar

## Mapeamento de conteêÂºdo por mêÂ³dulo (timestamps do vêÂ­deo original)

1. Fundamentos e mentalidade ê¢â¬â 00:00ê¢â¬â31:44
2. Primeiros passos com Claude Code ê¢â¬â 31:44ê¢â¬â48:10
3. EstruturaêÂ§êÂ£o de projetos ê¢â¬â 48:10ê¢â¬â1:20:31
4. Construindo um sistema operacional de IA ê¢â¬â 1:20:31ê¢â¬â2:03:17
5. MemêÂ³ria e segundo cêÂ©rebro ê¢â¬â 2:03:17ê¢â¬â2:20:23
6. Subagentes ê¢â¬â 2:20:23ê¢â¬â2:48:07
7. ConstruêÂ§êÂ£o e publicaêÂ§êÂ£o de projetos ê¢â¬â 2:48:07ê¢â¬â3:35:22
8. Segundo cêÂ©rebro avanêÂ§ado ê¢â¬â 3:35:22ê¢â¬â4:31:50
9. Sistemas multiagentes e automaêÂ§êÂµes ê¢â¬â 4:31:50ê¢â¬â5:27:13
10. OtimizaêÂ§êÂ£o e encerramento ê¢â¬â 5:27:13ê¢â¬â5:58:20

## Status
- Fase 0 / 0.1: concluêÂ­das (`2301fd8`) ê¢â¬â 10 briefs em `content/briefs/`.
- Fase 1: concluêÂ­da (`525f9e0`) ê¢â¬â `fragments/00-shell.html` + `content/CONTRATO-FRAGMENTO.md` + `assets/aula.css` + `assets/curso.js` (patch de 2 linhas pra suportar 10 aulas, motor original suportava sêÂ³ 9).
- Fase 2: concluêÂ­da (`a424842`, `67327f3`) ê¢â¬â `fragments/modulo-01.html`, exemplar dourado, verificado com agent-browser. 13/13 itens do manifesto.
- Fase 3: concluêÂ­da ê¢â¬â mêÂ³dulos 2ê¢â¬â10 gerados em 3 lotes paralelos (2-4, 5-7, 8-10), usando mêÂ³dulo 1 como template. 13/13 do manifesto em cada um.
- Fase 4: concluêÂ­da (`6060a3d`, `76473c3`) ê¢â¬â `index.html` montado (272KB, 10/10 mêÂ³dulos) e verificado de ponta a ponta com agent-browser: trilha, hash routing bidirecional, interatividade nos 10 mêÂ³dulos, portêÂ£o de completude (10/10 manifestos OK), assets sem 404.
- Fase 5: publicado ê¢â¬â `git push` feito para `linnoff88-dev/cccompletopn` (GitHub Pages: https://linnoff88-dev.github.io/ e curso adicionado ao portal (ARCKHê AI).

Curso "Claude Code para Pessoas Normais" ê¢â¬â COMPLETO, 10/10 mêÂ³dulos, publicado.
