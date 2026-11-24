# Plano de produÃ§Ã£o â€” Claude Code for Normal People (formato v5)

Fonte: transcript do vÃ­deo "Claude Code for Normal People (6 Hour Course)" (Nate Herk, YouTube).
Formato de destino: `formato-curso-v5` (ARCKHÉ, dark editorial, pÃ¡gina Ãºnica com roteamento por hash, retenÃ§Ã£o com portÃ£o de completude).

## EstratÃ©gia de tokens
- Transcript (gigante) foi lido **uma Ãºnica vez** na sessÃ£o principal e jÃ¡ foi condensado em 10 briefs por mÃ³dulo (`content/briefs/modulo-XX.md`). Nenhuma fase depois desta precisa reler o transcript bruto.
- A sessÃ£o principal (orquestradora) **nÃ£o carrega** a skill `formato-curso-v5` nem HTML grande â€” isso fica sÃ³ dentro de subagentes novos (nÃ£o-fork), cada um com contexto mÃ­nimo: seu brief + o "contrato de fragmento" da Fase 1.
- Fase 1 gera o shell compartilhado (head/CSS/JS/nav/Ã­ndice da trilha) **uma vez** + um contrato curto (classes, atributos, esqueleto de fragmento) que os mÃ³dulos seguintes reusam sem precisar reler o shell inteiro.
- MÃ³dulo 1 Ã© construÃ­do sozinho como **exemplar dourado**, revisado, e sÃ³ depois vira template concreto para os agentes que fazem os mÃ³dulos 2â€“10 (evita 9 mÃ³dulos divergentes e retrabalho caro).
- Fan-out final em lotes de 2â€“3 mÃ³dulos por agente (amortiza custo de carregar skill + contrato).
- Montagem final = concatenaÃ§Ã£o determinÃ­stica dos fragmentos (sem LLM).
- Cada fase termina com commit git â€” nada se perde se a sessÃ£o cair.

## Fases

- [x] Fase 0 â€” PreparaÃ§Ã£o: estrutura de pastas, git init (autor NeiMaldaner), PLAN.md
- [x] Fase 0.1 â€” ExtraÃ§Ã£o dos 10 briefs condensados do transcript â†’ `content/briefs/`
- [ ] Fase 1 â€” Shell v5: head/nav/CSS/JS/Ã­ndice da trilha + `content/CONTRATO-FRAGMENTO.md`
- [ ] Fase 2 â€” MÃ³dulo 1 (exemplar dourado) â€” revisÃ£o humana antes de prosseguir
- [ ] Fase 3 â€” MÃ³dulos 2â€“10 (fan-out em lotes, usando mÃ³dulo 1 como template)
- [ ] Fase 4 â€” Montagem final (`curso.html`), verificaÃ§Ã£o com agent-browser (hash routing, portÃ£o de completude)
- [ ] Fase 5 â€” PublicaÃ§Ã£o (git push) â€” sÃ³ quando o usuÃ¡rio confirmar

## Mapeamento de conteÃºdo por mÃ³dulo (timestamps do vÃ­deo original)

1. Fundamentos e mentalidade â€” 00:00â€“31:44
2. Primeiros passos com Claude Code â€” 31:44â€“48:10
3. EstruturaÃ§Ã£o de projetos â€” 48:10â€“1:20:31
4. Construindo um sistema operacional de IA â€” 1:20:31â€“2:03:17
5. MemÃ³ria e segundo cÃ©rebro â€” 2:03:17â€“2:20:23
6. Subagentes â€” 2:20:23â€“2:48:07
7. ConstruÃ§Ã£o e publicaÃ§Ã£o de projetos â€” 2:48:07â€“3:35:22
8. Segundo cÃ©rebro avanÃ§ado â€” 3:35:22â€“4:31:50
9. Sistemas multiagentes e automaÃ§Ãµes â€” 4:31:50â€“5:27:13
10. OtimizaÃ§Ã£o e encerramento â€” 5:27:13â€“5:58:20

## Status
- Fase 0 / 0.1: concluÃ­das (`2301fd8`) â€” 10 briefs em `content/briefs/`.
- Fase 1: concluÃ­da (`525f9e0`) â€” `fragments/00-shell.html` + `content/CONTRATO-FRAGMENTO.md` + `assets/aula.css` + `assets/curso.js` (patch de 2 linhas pra suportar 10 aulas, motor original suportava sÃ³ 9).
- Fase 2: concluÃ­da (`a424842`, `67327f3`) â€” `fragments/modulo-01.html`, exemplar dourado, verificado com agent-browser. 13/13 itens do manifesto.
- Fase 3: concluÃ­da â€” mÃ³dulos 2â€“10 gerados em 3 lotes paralelos (2-4, 5-7, 8-10), usando mÃ³dulo 1 como template. 13/13 do manifesto em cada um.
- Fase 4: concluÃ­da (`6060a3d`, `76473c3`) â€” `index.html` montado (272KB, 10/10 mÃ³dulos) e verificado de ponta a ponta com agent-browser: trilha, hash routing bidirecional, interatividade nos 10 mÃ³dulos, portÃ£o de completude (10/10 manifestos OK), assets sem 404.
- Fase 5: publicado â€” `git push` feito para `linnoff88-dev/cccompletopn` (GitHub Pages: https://linnoff88-dev.github.io/ e curso adicionado ao portal (ARCKHÉ AI).

Curso "Claude Code para Pessoas Normais" â€” COMPLETO, 10/10 mÃ³dulos, publicado.
