# Contrato de fragmento â€” Claude Code para Pessoas Normais (formato-curso-v5)

VocÃª vai escrever o CONTEÃšDO de 1 (ou alguns) dos 10 mÃ³dulos do curso. VocÃª recebeu este
contrato + o(s) brief(s) do(s) seu(s) mÃ³dulo(s) (`content/briefs/modulo-NN.md`) â€” **nÃ£o precisa
ler o shell inteiro nem a skill `formato-curso-v5`**. Este documento Ã© autossuficiente.

Shell compartilhado (nÃ£o mexer): `fragments/00-shell.html`. Assets do motor: `assets/aula.css`
+ `assets/curso.js` (este Ãºltimo tem 2 patches deliberados pra suportar 10 mÃ³dulos â€” nÃ£o
precisa entender, sÃ³ nÃ£o sobrescrever).

## 1. VocabulÃ¡rio: mÃ³dulo = aula

O curso chama de "mÃ³dulo" o que o motor v5 chama de "aula" â€” Ã© a mesma unidade, 1:1. Isso gera
**duas numeraÃ§Ãµes diferentes que NÃƒO podem ser confundidas**:

| Onde | Formato | Exemplo pro mÃ³dulo 3 | Exemplo pro mÃ³dulo 10 |
|---|---|---|---|
| ComentÃ¡rio-placeholder no shell | 2 dÃ­gitos, zero-padded | `MODULO-03-CONTEUDO-AQUI` | `MODULO-10-CONTEUDO-AQUI` |
| `id`/`data-aula` do `<section>`, hash da URL, `id="cards-N"` | nÃºmero cru, **sem** zero Ã  esquerda | `data-aula="3"`, `#aula-3`, `id="cards-3"` | `data-aula="10"`, `#aula-10`, `id="cards-10"` |

Erro comum a evitar: usar `id="cards-03"` (motor procura exatamente `cards-`+valor de
`data-aula`, ou seja `cards-3` â€” com zero-padding o cartÃ£o nunca carrega).

## 2. Onde fica o seu placeholder

Em `fragments/00-shell.html`, procure o bloco:

```html
<section class="view" id="v-aula-N" data-aula="N" data-tempo="__TEMPO__">
<!-- MODULO-0N-CONTEUDO-AQUI -->
</section>
```

(N = nÃºmero do seu mÃ³dulo; para o mÃ³dulo 10 nÃ£o hÃ¡ zero Ã  esquerda em `id`/`data-aula`, sÃ³ no
comentÃ¡rio â€” ver tabela acima.) **VocÃª substitui sÃ³ o comentÃ¡rio** pelo HTML descrito na
seÃ§Ã£o 3. A tag `<section>` em volta (com `id`, `data-aula`) jÃ¡ estÃ¡ correta â€” nÃ£o toque nela,
**exceto** o atributo `data-tempo="__TEMPO__"`: troque `__TEMPO__` pelo valor real (ex.:
`data-tempo="18min"`) como Ãºltimo passo, depois de calcular pela regra da seÃ§Ã£o 7.

## 3. Estrutura que substitui o comentÃ¡rio (4 movimentos, ordem fixa)

Copie-cole e preencha â€” esta Ã© a espinha inteira de uma aula/mÃ³dulo:

```html
<header class="hero"><div class="hero-inner">
  <div>
    <p class="kicker">Claude Code para Pessoas Normais Â· MÃ³dulo N</p>
    <h1>TÃ­tulo do<br><em>mÃ³dulo</em></h1>
    <p class="promise">Ao fim deste mÃ³dulo vocÃª consegue [aÃ§Ã£o observÃ¡vel e concreta] â€” sem precisar de mais nada alÃ©m do que jÃ¡ tem hoje.</p>
    <!-- tempo Ã© renderizado pelo motor automaticamente logo apÃ³s a .promise, nÃ£o escreva nada aqui -->
    <p class="why">O problema real do profissional, em 2â€“4 linhas, ligado ao que ele sente hoje no trabalho.</p>
    <p class="cue"><span class="arw">â†“</span> role para estudar</p>
  </div>
  <!-- registro METÃFORA-DO-MUNDO-REAL, nunca diagrama aqui -->
  <div class="herofig"><svg viewBox="0 0 300 240" fill="none" aria-hidden="true"><!-- metÃ¡fora concreta do mundo do leitor --></svg></div>
</div></header>

<div class="layout">
  <div class="col">
    <!-- 3 a 5 steps (mÃ¡x 7), um por <section class="step">, ver seÃ§Ã£o 4 pros quadros opcionais -->
    <section class="step" data-fig="1" data-kind="fundamento">
      <h2><span class="n">01</span> TÃ­tulo-afirmaÃ§Ã£o da ideia</h2>
      <p>Conceito em linguagem simples. JargÃ£o de domÃ­nio define inline na 1Âª apariÃ§Ã£o: <span class="gterm" tabindex="0" data-def="DefiniÃ§Ã£o curta e concreta.">termo-de-domÃ­nio</span>. JargÃ£o de plataforma (JSON, terminal, Git, commit, script, servidor, API, CLI, diretÃ³rio...) nunca se presume â€” defina com analogia ou elimine.</p>
      <p>Exemplo aplicado: [uma das profissÃµes da seÃ§Ã£o 8] numa situaÃ§Ã£o concreta do prÃ³prio trabalho. (ObrigatÃ³rio em 100% dos steps â€” contÃ¡vel.)</p>
      <!-- rampa de acesso, sÃ³ antes de artefato tecnicamente opaco: nomeia o que vai ver + traduz numa metÃ¡fora + devolve o controle -->
      <div class="mobfig" data-mobfig="1"></div>
      <button class="readbtn" data-read="s1">marcar como lido</button>
    </section>

    <!-- ... mais steps ... -->

    <!-- prÃ¡tica â€” EXATAMENTE 1 por mÃ³dulo, ver seÃ§Ã£o 5 -->
    <section class="practice" data-practice="p1" data-mode="prompt">
      <p class="pk">Pratique agora <span class="pcount">0/2 feito</span></p>
      <h3 class="ph">TÃ­tulo da tarefa â€” realiza a .promise deste mÃ³dulo</h3>
      <p class="pgoal">Meta observÃ¡vel + tempo declarado ("~10 min").</p>
      <p class="psafe">Nada aqui apaga ou quebra nada de verdade. NÃ£o gostou do resultado? Apague e recomece.</p>
      <div class="pcodewrap"><button class="pcopy" type="button">copiar</button><pre class="pcode">bloco colÃ¡vel, com &lt;isto vocÃª troca&gt; marcado</pre></div>
      <ol class="psteps">
        <li><label><input type="checkbox" data-ptask="1"> Passo verificÃ¡vel pelo prÃ³prio aluno.</label></li>
        <li><label><input type="checkbox" data-ptask="2"> Outro passo, com "o que vocÃª deve ver" como referÃªncia.</label></li>
      </ol>
      <p class="pdone">VocÃª acabou de conseguir [a mesma capacidade da promessa] â€” sem depender de mais ninguÃ©m.</p>
    </section>
  </div>

  <aside class="rail"><div class="railsticky">
    <div class="figstage">
      <!-- 1 <div class="fig" data-fig="N"> por step, mesmo N do data-fig do step -->
      <div class="fig on" data-fig="1" data-cap="<b>Fig.</b> legenda que ensina â€” diz o que olhar e o que significa"><svg viewBox="0 0 220 200" fill="none" aria-hidden="true"><!-- registro DIAGRAMA-DE-MECANISMO, nunca metÃ¡fora aqui --></svg></div>
      <!-- ... 1 .fig por step ... -->
    </div>
    <p class="railcap"></p>
    <div class="steps-ind"></div>
    <p class="sidenote">Grife qualquer trecho para virar um cartÃ£o de revisÃ£o.</p>
  </div></aside>
</div>

<div class="fecho-wrap">
<div class="recap-autor">
  <p class="rak">Resumo</p>
  <ul>
    <li>SÃ­ntese afirmativa da ideia 1, em linguagem humana â€” nunca em forma de pergunta.</li>
    <li>SÃ­ntese afirmativa da ideia 2, conectando com a primeira.</li>
    <li>Nuance importante que dÃ¡ seguranÃ§a ao aluno.</li>
  </ul>
</div>

<div class="next-action">
  <p class="nak">Seu prÃ³ximo passo</p>
  <p class="na-win">VocÃª acabou de conseguir [microvitÃ³ria nomeada].</p>
  <p class="na-action">Nos prÃ³ximos 15 minutos, no seu trabalho de verdade: [microaÃ§Ã£o concreta].</p>
  <p class="na-hook">No prÃ³ximo mÃ³dulo, vocÃª resolve [a prÃ³xima dor real que trava quem jÃ¡ passou por este].</p>
</div>
</div>

<nav class="lnav"><a href="#trilha">â† trilha</a><a href="#trilha">concluir âœ“ â†’</a></nav>
<footer>MÃ³dulo N Â· ARCKHÉ AI PRO</footer>

<!-- cartÃµes: RECUPERAÃ‡ÃƒO ATIVA, nunca resumo do recap acima. id = cards-<valor exato de data-aula> -->
<script type="application/json" id="cards-N">
[
  {"front":"Pergunta que exige recuperar (nÃ£o reconhecer) a ideia 1?","back":"Resposta curta."},
  {"front":"DecisÃ£o: dado um cenÃ¡rio novo, o que vocÃª faria?","back":"Resposta com o porquÃª."},
  {"front":"Contraste: qual a diferenÃ§a entre X e Y?","back":"Resposta que distingue os dois."}
]
</script>

<!-- manifesto de completude â€” obrigatÃ³rio, ver seÃ§Ã£o 9 -->
```

## 4. Quadros opcionais de retenÃ§Ã£o â€” classes exatas + mini-exemplo

Todos sÃ£o HTML+CSS estÃ¡tico (jÃ¡ existe em `assets/aula.css`, nÃ£o precisa CSS novo). Vivem
dentro de `.step`, entre a prosa.

**Erro comum** (`.qerr`) â€” mÃ¡x. 2/mÃ³dulo, sÃ³ se o erro for real e frequente:
```html
<div class="qerr">
  <p class="qk">Erro comum</p>
  <p class="qerr-txt"><b>O erro em 1 frase.</b> Por que costuma acontecer, e como evitar.</p>
</div>
```

**Antes/depois** (`.qbefore-after`) â€” mÃ¡x. 1/mÃ³dulo, sempre com saldo mensurÃ¡vel:
```html
<div class="qbefore-after">
  <div class="qba-col qba-before"><p class="qba-lbl">Antes</p><p class="qba-txt">SituaÃ§Ã£o sem o recurso.</p></div>
  <div class="qba-col qba-depois"><p class="qba-lbl">Depois</p><p class="qba-txt">SituaÃ§Ã£o com o recurso.</p></div>
  <p class="qba-saldo"><b>Saldo:</b> ganho mensurÃ¡vel em 1 linha.</p>
</div>
```

**Frase-Ã¢ncora** (`.qanchor`) â€” mÃ¡x. **1 por mÃ³dulo**, regra dura:
```html
<div class="qanchor"><p>A frase serifada, grande, que resume a virada de chave do mÃ³dulo.</p></div>
```

**AplicaÃ§Ã£o multi-profissÃ£o** (`.qapply`) â€” sÃ³ com â‰¥2 profissÃµes nomeadas dentro do bloco:
```html
<div class="qapply">
  <p class="qak">Isso muda pra vocÃª se...</p>
  <ul>
    <li><b>Contador(a) autÃ´nomo(a):</b> aplicaÃ§Ã£o concreta na rotina dele(a).</li>
    <li><b>Dono(a) de pequeno negÃ³cio:</b> aplicaÃ§Ã£o concreta diferente.</li>
  </ul>
</div>
```

**Checklist de passos** (`.qsteps`) â€” sÃ³ quando hÃ¡ aÃ§Ã£o sequencial real:
```html
<div class="qsteps">
  <p class="qsk">Passo a passo</p>
  <ol><li><b>Primeiro</b> â€” o que fazer.</li><li><b>Depois</b> â€” o que fazer.</li></ol>
</div>
```

**Termo de glossÃ¡rio** (`.gterm`, inline, sem limite formal mas use com parcimÃ´nia) â€” sempre
que houver jargÃ£o de domÃ­nio (nÃ£o de plataforma) na 1Âª apariÃ§Ã£o:
```html
<span class="gterm" tabindex="0" data-def="DefiniÃ§Ã£o curta e concreta.">termo-de-domÃ­nio</span>
```

**Nota lateral** (`.sidenote`, dentro do `<aside class="rail">`, 1 por mÃ³dulo Ã© o normal):
```html
<p class="sidenote">Nota curta e opcional que complementa sem interromper a leitura principal.</p>
```

**Demo real de comando** (`.termdemo`) â€” 2Âª opÃ§Ã£o pro slot de figura (`data-fig`), sÃ³ quando o
step tem um comando real pra mostrar; par certo+erro sÃ³ se existir um erro plausÃ­vel (senÃ£o,
1 `.termdemo-cmd` sÃ³, sem o botÃ£o de toggle). Vai no rail (com `class="fig termdemo"`) **e**
uma cÃ³pia idÃªntica sem a classe `fig` dentro do `.mobfig` do step, pro mobile:
```html
<div class="fig termdemo" data-fig="2" data-cap="<b>Fig.</b> rode o comando e veja a diferenÃ§a">
  <button class="termdemo-reveal" type="button">ver o que acontece â†’</button>
  <div class="termdemo-body" hidden>
    <div class="termdemo-cmd on" data-variant="ok">
      <p class="termdemo-k">comando certo</p><pre class="termdemo-in">$ comando --certo</pre><pre class="termdemo-out">saÃ­da esperada</pre>
    </div>
    <div class="termdemo-cmd" data-variant="erro">
      <p class="termdemo-k">erro comum</p><pre class="termdemo-in">$ comando --errado</pre><pre class="termdemo-out termdemo-err">a mensagem de erro real</pre>
    </div>
    <button class="termdemo-toggle" type="button">ver o erro comum</button>
  </div>
</div>
```

**Teste-se** (`.quiz`, obrigatÃ³rio â‰¥1 em mÃ³dulo tipo FUNDAMENTO):
```html
<div class="quiz" data-answer="b">
  <p class="qk">Teste-se</p><p class="q">Pergunta de checagem sobre o que acabou de ler?</p>
  <button class="opt" data-k="a">alternativa errada</button>
  <button class="opt" data-k="b" data-fb="Por que esta Ã© a certa, em 1 frase.">alternativa certa</button>
  <button class="opt" data-k="c">alternativa errada</button>
  <p class="qfb"></p>
</div>
```

## 5. PrÃ¡tica multi-modo â€” escolha 1 modo, nunca "codigo" (pÃºblico leigo)

| Modo | Quando usar | CritÃ©rio de pronto no `.pgoal` |
|---|---|---|
| `data-mode="prompt"` | tarefa colÃ¡vel num chat de IA | "a resposta ficou parecida com isto?" |
| `data-mode="tarefa"` | aÃ§Ã£o no prÃ³prio trabalho, sem terminal | "ficou pronto quando [condiÃ§Ã£o observÃ¡vel]" |
| `data-mode="analise"` | fazer de verdade Ã© impossÃ­vel/arriscado â€” mini-caso + gabarito em `<details>` | "comparou com o gabarito" |

Regras duras: exatamente 1 `.practice` por mÃ³dulo Â· 5â€“15min sempre declarado no `.pgoal` Â·
`.psafe` Ã© obrigatÃ³ria em 100% das prÃ¡ticas (por que Ã© seguro + o que fazer se parecer errado)
Â· a prÃ¡tica precisa realizar literalmente a `.promise` do mÃ³dulo.

## 6. Dosagem â€” teto â‰¤5 quadros opcionais por mÃ³dulo (fora da espinha)

**Espinha** (sempre 1Ã—, fora de qualquer teto, os automÃ¡ticos do motor nÃ£o contam):
`.recap-autor` Â· `.practice` Â· `.next-action` Â· exemplo-por-profissÃ£o (em CADA step).

**Pool dosado** (obrigatÃ³rios do tipo + opcionais escolhidos, teto **â‰¤5 por mÃ³dulo**):

| Recurso | FUNDAMENTO | FERRAMENTA | PRÃTICA/INTEGRAÃ‡ÃƒO |
|---|---|---|---|
| Teste-se | obrigatÃ³rio 1â€“2 | opcional 0â€“1 | opcional 0â€“1 |
| CartÃµes novos (`cards-N`) | obrigatÃ³rio 3â€“6 | opcional 2â€“4 | â€” |
| `.qerr` | opcional 0â€“1 | obrigatÃ³rio 1â€“2 | opcional 0â€“1 |
| `.qbefore-after` | obrigatÃ³rio 1 | opcional 0â€“1 | opcional 0â€“1 |
| `.qanchor` | obrigatÃ³rio 1 | opcional 0â€“1 | opcional 0â€“1 |
| `.qsteps` | â€” | obrigatÃ³rio 1 | obrigatÃ³rio 1 |
| `.qapply` | opcional 0â€“1 | opcional 0â€“1 | opcional 0â€“1 |

Classifique seu mÃ³dulo como FUNDAMENTO (conceito estÃ¡vel), FERRAMENTA (interface/passos
especÃ­ficos que podem mudar de versÃ£o) ou PRÃTICA/INTEGRAÃ‡ÃƒO (junta mÃ³dulos anteriores), e
marque cada `.step` com `data-kind="fundamento"` ou `data-kind="ferramenta"` (100% dos steps
classificados). **Densidade visual, regra independente do teto:** no mÃ¡ximo 1 quadro funcional
a cada 2 steps â€” nÃ£o empilhe 2 quadros em steps adjacentes mesmo dentro do teto de 5.

**Teste-se em mÃ³dulo FUNDAMENTO nÃ£o Ã© opcional** â€” Ã© item autÃ´nomo do manifesto (seÃ§Ã£o 9).

## 7. Tempo (`data-tempo`) â€” cÃ¡lculo e onde entra

FÃ³rmula: `(palavras do mÃ³dulo / 200) + tempo da prÃ¡tica (minutos do .pgoal) + ~30s por
pergunta de teste-se`, arredondado **para cima**, formato `"18min"`. Preencha em 2 lugares:
o atributo `data-tempo` do `<section>` (seÃ§Ã£o 2) e o tempo dentro do `.pgoal` da prÃ¡tica.
Nunca deixe parcial â€” mÃ³dulo sem `data-tempo` Ã© pior que nÃ£o ter o dado.

## 8. Protocolo de descoberta (jÃ¡ resolvido â€” reuse, nÃ£o invente outro)

- PÃºblico: leigos em tecnologia, 40+, "pessoas normais", profissionais de conhecimento (nÃ£o
  devs), baixa/nenhuma familiaridade com tecnologia (nunca abriu terminal).
- **ProfissÃµes-alvo para os exemplos (â‰¥2 por conceito, citar por nome):** contador(a)
  autÃ´nomo(a) Â· dono(a) de pequeno negÃ³cio/loja Â· coordenador(a) de RH Â· professor(a) Â·
  consultor(a) freelancer. Use pelo menos 2 diferentes ao longo do mÃ³dulo; nÃ£o repita sempre a
  mesma dupla.
- Resultado esperado: sair usando Claude Code no prÃ³prio trabalho sem depender de ninguÃ©m.
- SessÃ£o: 15â€“25min por mÃ³dulo.

## 9. Manifesto de completude â€” cole no fim do mÃ³dulo, ANTES de fechar `</section>`

```html
<!-- COMPLETUDE aula-N | tipo=FUNDAMENTO|FERRAMENTA|PRATICA | steps=K
  [OK/AUSENTE] promise            .promise no cold-open (1)
  [OK/AUSENTE] why                .why apÃ³s a promessa (1)
  [OK/AUSENTE] tempo              data-tempo no view + render no cold-open (1)
  [OK/AUSENTE] exemplo-profissao  exemplo aplicado em 100% dos steps (K/K)
  [OK/AUSENTE] apoio-visual       figura conceitual legendada em 100% dos steps (K/K)
  [OK/AUSENTE] practice           .practice[data-mode] (exatamente 1)
  [OK/AUSENTE] psafe              .psafe dentro da prÃ¡tica (1)
  [OK/AUSENTE] pgoal-tempo        .pgoal com tempo declarado (1)
  [OK/AUSENTE] recap-autor        .recap-autor no fecho (1)
  [OK/AUSENTE] next-action        .next-action no fecho (1)
  [OK/AUSENTE] cards              <script id="cards-N"> presente (1)
  [OK/AUSENTE] anti-duplicacao    nenhum cartÃ£o repete â‰¥6 palavras seguidas do recap; cartÃµes sÃ£o pergunta/decisÃ£o/contraste/diagnÃ³stico/aplicaÃ§Ã£o, nunca afirmaÃ§Ã£o
  [OK/N/A] teste-se-FUND          SE tipo=FUNDAMENTO: â‰¥1 quiz data-fb obrigatÃ³rio (OK/AUSENTE) | SE FERRAMENTA/PRATICA: sempre [N/A], mesmo com teste-se opcional presente
-->
```

Qualquer `[AUSENTE]` = mÃ³dulo nÃ£o estÃ¡ pronto. `teste-se-FUND` nunca Ã© `[OK]` fora de
FUNDAMENTO â€” Ã© sempre `[N/A]` nesse caso (mesmo com teste-se opcional presente).

## 10. Regras de tom â€” resumo executÃ¡vel

Zero emoji/exclamaÃ§Ã£o dupla nos fechos (recap, next-action, prÃ¡tica concluÃ­da). Nunca
infantilizar/hype/condescendÃªncia. JargÃ£o de domÃ­nio (assunto do curso) define inline com
`.gterm`; jargÃ£o de plataforma (JSON, terminal, Git, commit, branch, pipeline, "arquivo de
configuraÃ§Ã£o", instalar, script, servidor, API, deploy, CLI, diretÃ³rio, plugin, encoding)
nunca se presume â€” traduz com analogia ou elimina a palavra. Antes de qualquer bloco de cÃ³digo
(`<pre>`)/print de configuraÃ§Ã£o, 1 frase de rampa de acesso: nomeia o que vai ver + traduz numa
metÃ¡fora do mundo do leitor + devolve o controle ("vocÃª sÃ³ vai mexer nesta parte aqui").

## 11. O que NÃƒO fazer

NÃ£o editar `assets/aula.css` nem `assets/curso.js`. NÃ£o criar `id` alÃ©m de `cards-N` (regra da
seÃ§Ã£o 1); se precisar de algum `id` extra por algum motivo excepcional, prefixe com `mNN-`
(N = seu mÃ³dulo) â€” mas isso raramente Ã© necessÃ¡rio, pois o motor escopa tudo (`.step`,
`.readbtn`, `.practice`, `data-fig`) pelo `.view[data-aula]` mais prÃ³ximo, entÃ£o `data-read`,
`data-fig`, `data-practice`, `data-ptask` **podem se repetir entre mÃ³dulos sem colisÃ£o**
(ex.: `data-read="s1"` existe em todo mÃ³dulo, sem problema). NÃ£o adicionar gamificaÃ§Ã£o (pontos,
badges, confete, streak). NÃ£o usar `data-mode="codigo"` (sÃ³ para cursos tÃ©cnicos â€” nÃ£o Ã© o
caso). NÃ£o inventar profissÃµes fora da lista da seÃ§Ã£o 8 sem necessidade.
