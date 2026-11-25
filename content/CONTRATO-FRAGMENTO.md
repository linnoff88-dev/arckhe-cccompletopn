# Contrato de fragmento ê¢â¬â Claude Code para Pessoas Normais (formato-curso-v5)

VocêÂª vai escrever o CONTEêÅ¡DO de 1 (ou alguns) dos 10 mêÂ³dulos do curso. VocêÂª recebeu este
contrato + o(s) brief(s) do(s) seu(s) mêÂ³dulo(s) (`content/briefs/modulo-NN.md`) ê¢â¬â **nêÂ£o precisa
ler o shell inteiro nem a skill `formato-curso-v5`**. Este documento êÂ© autossuficiente.

Shell compartilhado (nêÂ£o mexer): `fragments/00-shell.html`. Assets do motor: `assets/aula.css`
+ `assets/curso.js` (este êÂºltimo tem 2 patches deliberados pra suportar 10 mêÂ³dulos ê¢â¬â nêÂ£o
precisa entender, sêÂ³ nêÂ£o sobrescrever).

## 1. VocabulêÂ¡rio: mêÂ³dulo = aula

O curso chama de "mêÂ³dulo" o que o motor v5 chama de "aula" ê¢â¬â êÂ© a mesma unidade, 1:1. Isso gera
**duas numeraêÂ§êÂµes diferentes que NêÆO podem ser confundidas**:

| Onde | Formato | Exemplo pro mêÂ³dulo 3 | Exemplo pro mêÂ³dulo 10 |
|---|---|---|---|
| ComentêÂ¡rio-placeholder no shell | 2 dêÂ­gitos, zero-padded | `MODULO-03-CONTEUDO-AQUI` | `MODULO-10-CONTEUDO-AQUI` |
| `id`/`data-aula` do `<section>`, hash da URL, `id="cards-N"` | nêÂºmero cru, **sem** zero êÂ  esquerda | `data-aula="3"`, `#aula-3`, `id="cards-3"` | `data-aula="10"`, `#aula-10`, `id="cards-10"` |

Erro comum a evitar: usar `id="cards-03"` (motor procura exatamente `cards-`+valor de
`data-aula`, ou seja `cards-3` ê¢â¬â com zero-padding o cartêÂ£o nunca carrega).

## 2. Onde fica o seu placeholder

Em `fragments/00-shell.html`, procure o bloco:

```html
<section class="view" id="v-aula-N" data-aula="N" data-tempo="__TEMPO__">
<!-- MODULO-0N-CONTEUDO-AQUI -->
</section>
```

(N = nêÂºmero do seu mêÂ³dulo; para o mêÂ³dulo 10 nêÂ£o hêÂ¡ zero êÂ  esquerda em `id`/`data-aula`, sêÂ³ no
comentêÂ¡rio ê¢â¬â ver tabela acima.) **VocêÂª substitui sêÂ³ o comentêÂ¡rio** pelo HTML descrito na
seêÂ§êÂ£o 3. A tag `<section>` em volta (com `id`, `data-aula`) jêÂ¡ estêÂ¡ correta ê¢â¬â nêÂ£o toque nela,
**exceto** o atributo `data-tempo="__TEMPO__"`: troque `__TEMPO__` pelo valor real (ex.:
`data-tempo="18min"`) como êÂºltimo passo, depois de calcular pela regra da seêÂ§êÂ£o 7.

## 3. Estrutura que substitui o comentêÂ¡rio (4 movimentos, ordem fixa)

Copie-cole e preencha ê¢â¬â esta êÂ© a espinha inteira de uma aula/mêÂ³dulo:

```html
<header class="hero"><div class="hero-inner">
  <div>
    <p class="kicker">Claude Code para Pessoas Normais êÂ· MêÂ³dulo N</p>
    <h1>TêÂ­tulo do<br><em>mêÂ³dulo</em></h1>
    <p class="promise">Ao fim deste mêÂ³dulo vocêÂª consegue [aêÂ§êÂ£o observêÂ¡vel e concreta] ê¢â¬â sem precisar de mais nada alêÂ©m do que jêÂ¡ tem hoje.</p>
    <!-- tempo êÂ© renderizado pelo motor automaticamente logo apêÂ³s a .promise, nêÂ£o escreva nada aqui -->
    <p class="why">O problema real do profissional, em 2ê¢â¬â4 linhas, ligado ao que ele sente hoje no trabalho.</p>
    <p class="cue"><span class="arw">ê¢â â</span> role para estudar</p>
  </div>
  <!-- registro METêÂFORA-DO-MUNDO-REAL, nunca diagrama aqui -->
  <div class="herofig"><svg viewBox="0 0 300 240" fill="none" aria-hidden="true"><!-- metêÂ¡fora concreta do mundo do leitor --></svg></div>
</div></header>

<div class="layout">
  <div class="col">
    <!-- 3 a 5 steps (mêÂ¡x 7), um por <section class="step">, ver seêÂ§êÂ£o 4 pros quadros opcionais -->
    <section class="step" data-fig="1" data-kind="fundamento">
      <h2><span class="n">01</span> TêÂ­tulo-afirmaêÂ§êÂ£o da ideia</h2>
      <p>Conceito em linguagem simples. JargêÂ£o de domêÂ­nio define inline na 1êÂª apariêÂ§êÂ£o: <span class="gterm" tabindex="0" data-def="DefiniêÂ§êÂ£o curta e concreta.">termo-de-domêÂ­nio</span>. JargêÂ£o de plataforma (JSON, terminal, Git, commit, script, servidor, API, CLI, diretêÂ³rio...) nunca se presume ê¢â¬â defina com analogia ou elimine.</p>
      <p>Exemplo aplicado: [uma das profissêÂµes da seêÂ§êÂ£o 8] numa situaêÂ§êÂ£o concreta do prêÂ³prio trabalho. (ObrigatêÂ³rio em 100% dos steps ê¢â¬â contêÂ¡vel.)</p>
      <!-- rampa de acesso, sêÂ³ antes de artefato tecnicamente opaco: nomeia o que vai ver + traduz numa metêÂ¡fora + devolve o controle -->
      <div class="mobfig" data-mobfig="1"></div>
      <button class="readbtn" data-read="s1">marcar como lido</button>
    </section>

    <!-- ... mais steps ... -->

    <!-- prêÂ¡tica ê¢â¬â EXATAMENTE 1 por mêÂ³dulo, ver seêÂ§êÂ£o 5 -->
    <section class="practice" data-practice="p1" data-mode="prompt">
      <p class="pk">Pratique agora <span class="pcount">0/2 feito</span></p>
      <h3 class="ph">TêÂ­tulo da tarefa ê¢â¬â realiza a .promise deste mêÂ³dulo</h3>
      <p class="pgoal">Meta observêÂ¡vel + tempo declarado ("~10 min").</p>
      <p class="psafe">Nada aqui apaga ou quebra nada de verdade. NêÂ£o gostou do resultado? Apague e recomece.</p>
      <div class="pcodewrap"><button class="pcopy" type="button">copiar</button><pre class="pcode">bloco colêÂ¡vel, com &lt;isto vocêÂª troca&gt; marcado</pre></div>
      <ol class="psteps">
        <li><label><input type="checkbox" data-ptask="1"> Passo verificêÂ¡vel pelo prêÂ³prio aluno.</label></li>
        <li><label><input type="checkbox" data-ptask="2"> Outro passo, com "o que vocêÂª deve ver" como referêÂªncia.</label></li>
      </ol>
      <p class="pdone">VocêÂª acabou de conseguir [a mesma capacidade da promessa] ê¢â¬â sem depender de mais ninguêÂ©m.</p>
    </section>
  </div>

  <aside class="rail"><div class="railsticky">
    <div class="figstage">
      <!-- 1 <div class="fig" data-fig="N"> por step, mesmo N do data-fig do step -->
      <div class="fig on" data-fig="1" data-cap="<b>Fig.</b> legenda que ensina ê¢â¬â diz o que olhar e o que significa"><svg viewBox="0 0 220 200" fill="none" aria-hidden="true"><!-- registro DIAGRAMA-DE-MECANISMO, nunca metêÂ¡fora aqui --></svg></div>
      <!-- ... 1 .fig por step ... -->
    </div>
    <p class="railcap"></p>
    <div class="steps-ind"></div>
    <p class="sidenote">Grife qualquer trecho para virar um cartêÂ£o de revisêÂ£o.</p>
  </div></aside>
</div>

<div class="fecho-wrap">
<div class="recap-autor">
  <p class="rak">Resumo</p>
  <ul>
    <li>SêÂ­ntese afirmativa da ideia 1, em linguagem humana ê¢â¬â nunca em forma de pergunta.</li>
    <li>SêÂ­ntese afirmativa da ideia 2, conectando com a primeira.</li>
    <li>Nuance importante que dêÂ¡ seguranêÂ§a ao aluno.</li>
  </ul>
</div>

<div class="next-action">
  <p class="nak">Seu prêÂ³ximo passo</p>
  <p class="na-win">VocêÂª acabou de conseguir [microvitêÂ³ria nomeada].</p>
  <p class="na-action">Nos prêÂ³ximos 15 minutos, no seu trabalho de verdade: [microaêÂ§êÂ£o concreta].</p>
  <p class="na-hook">No prêÂ³ximo mêÂ³dulo, vocêÂª resolve [a prêÂ³xima dor real que trava quem jêÂ¡ passou por este].</p>
</div>
</div>

<nav class="lnav"><a href="#trilha">ê¢â Â trilha</a><a href="#trilha">concluir ê¢Åâ ê¢â â</a></nav>
<footer>MêÂ³dulo N êÂ· ARCKHê AI PRO</footer>

<!-- cartêÂµes: RECUPERAêâ¡êÆO ATIVA, nunca resumo do recap acima. id = cards-<valor exato de data-aula> -->
<script type="application/json" id="cards-N">
[
  {"front":"Pergunta que exige recuperar (nêÂ£o reconhecer) a ideia 1?","back":"Resposta curta."},
  {"front":"DecisêÂ£o: dado um cenêÂ¡rio novo, o que vocêÂª faria?","back":"Resposta com o porquêÂª."},
  {"front":"Contraste: qual a diferenêÂ§a entre X e Y?","back":"Resposta que distingue os dois."}
]
</script>

<!-- manifesto de completude ê¢â¬â obrigatêÂ³rio, ver seêÂ§êÂ£o 9 -->
```

## 4. Quadros opcionais de retenêÂ§êÂ£o ê¢â¬â classes exatas + mini-exemplo

Todos sêÂ£o HTML+CSS estêÂ¡tico (jêÂ¡ existe em `assets/aula.css`, nêÂ£o precisa CSS novo). Vivem
dentro de `.step`, entre a prosa.

**Erro comum** (`.qerr`) ê¢â¬â mêÂ¡x. 2/mêÂ³dulo, sêÂ³ se o erro for real e frequente:
```html
<div class="qerr">
  <p class="qk">Erro comum</p>
  <p class="qerr-txt"><b>O erro em 1 frase.</b> Por que costuma acontecer, e como evitar.</p>
</div>
```

**Antes/depois** (`.qbefore-after`) ê¢â¬â mêÂ¡x. 1/mêÂ³dulo, sempre com saldo mensurêÂ¡vel:
```html
<div class="qbefore-after">
  <div class="qba-col qba-before"><p class="qba-lbl">Antes</p><p class="qba-txt">SituaêÂ§êÂ£o sem o recurso.</p></div>
  <div class="qba-col qba-depois"><p class="qba-lbl">Depois</p><p class="qba-txt">SituaêÂ§êÂ£o com o recurso.</p></div>
  <p class="qba-saldo"><b>Saldo:</b> ganho mensurêÂ¡vel em 1 linha.</p>
</div>
```

**Frase-êÂ¢ncora** (`.qanchor`) ê¢â¬â mêÂ¡x. **1 por mêÂ³dulo**, regra dura:
```html
<div class="qanchor"><p>A frase serifada, grande, que resume a virada de chave do mêÂ³dulo.</p></div>
```

**AplicaêÂ§êÂ£o multi-profissêÂ£o** (`.qapply`) ê¢â¬â sêÂ³ com ê¢â°Â¥2 profissêÂµes nomeadas dentro do bloco:
```html
<div class="qapply">
  <p class="qak">Isso muda pra vocêÂª se...</p>
  <ul>
    <li><b>Contador(a) autêÂ´nomo(a):</b> aplicaêÂ§êÂ£o concreta na rotina dele(a).</li>
    <li><b>Dono(a) de pequeno negêÂ³cio:</b> aplicaêÂ§êÂ£o concreta diferente.</li>
  </ul>
</div>
```

**Checklist de passos** (`.qsteps`) ê¢â¬â sêÂ³ quando hêÂ¡ aêÂ§êÂ£o sequencial real:
```html
<div class="qsteps">
  <p class="qsk">Passo a passo</p>
  <ol><li><b>Primeiro</b> ê¢â¬â o que fazer.</li><li><b>Depois</b> ê¢â¬â o que fazer.</li></ol>
</div>
```

**Termo de glossêÂ¡rio** (`.gterm`, inline, sem limite formal mas use com parcimêÂ´nia) ê¢â¬â sempre
que houver jargêÂ£o de domêÂ­nio (nêÂ£o de plataforma) na 1êÂª apariêÂ§êÂ£o:
```html
<span class="gterm" tabindex="0" data-def="DefiniêÂ§êÂ£o curta e concreta.">termo-de-domêÂ­nio</span>
```

**Nota lateral** (`.sidenote`, dentro do `<aside class="rail">`, 1 por mêÂ³dulo êÂ© o normal):
```html
<p class="sidenote">Nota curta e opcional que complementa sem interromper a leitura principal.</p>
```

**Demo real de comando** (`.termdemo`) ê¢â¬â 2êÂª opêÂ§êÂ£o pro slot de figura (`data-fig`), sêÂ³ quando o
step tem um comando real pra mostrar; par certo+erro sêÂ³ se existir um erro plausêÂ­vel (senêÂ£o,
1 `.termdemo-cmd` sêÂ³, sem o botêÂ£o de toggle). Vai no rail (com `class="fig termdemo"`) **e**
uma cêÂ³pia idêÂªntica sem a classe `fig` dentro do `.mobfig` do step, pro mobile:
```html
<div class="fig termdemo" data-fig="2" data-cap="<b>Fig.</b> rode o comando e veja a diferenêÂ§a">
  <button class="termdemo-reveal" type="button">ver o que acontece ê¢â â</button>
  <div class="termdemo-body" hidden>
    <div class="termdemo-cmd on" data-variant="ok">
      <p class="termdemo-k">comando certo</p><pre class="termdemo-in">$ comando --certo</pre><pre class="termdemo-out">saêÂ­da esperada</pre>
    </div>
    <div class="termdemo-cmd" data-variant="erro">
      <p class="termdemo-k">erro comum</p><pre class="termdemo-in">$ comando --errado</pre><pre class="termdemo-out termdemo-err">a mensagem de erro real</pre>
    </div>
    <button class="termdemo-toggle" type="button">ver o erro comum</button>
  </div>
</div>
```

**Teste-se** (`.quiz`, obrigatêÂ³rio ê¢â°Â¥1 em mêÂ³dulo tipo FUNDAMENTO):
```html
<div class="quiz" data-answer="b">
  <p class="qk">Teste-se</p><p class="q">Pergunta de checagem sobre o que acabou de ler?</p>
  <button class="opt" data-k="a">alternativa errada</button>
  <button class="opt" data-k="b" data-fb="Por que esta êÂ© a certa, em 1 frase.">alternativa certa</button>
  <button class="opt" data-k="c">alternativa errada</button>
  <p class="qfb"></p>
</div>
```

## 5. PrêÂ¡tica multi-modo ê¢â¬â escolha 1 modo, nunca "codigo" (pêÂºblico leigo)

| Modo | Quando usar | CritêÂ©rio de pronto no `.pgoal` |
|---|---|---|
| `data-mode="prompt"` | tarefa colêÂ¡vel num chat de IA | "a resposta ficou parecida com isto?" |
| `data-mode="tarefa"` | aêÂ§êÂ£o no prêÂ³prio trabalho, sem terminal | "ficou pronto quando [condiêÂ§êÂ£o observêÂ¡vel]" |
| `data-mode="analise"` | fazer de verdade êÂ© impossêÂ­vel/arriscado ê¢â¬â mini-caso + gabarito em `<details>` | "comparou com o gabarito" |

Regras duras: exatamente 1 `.practice` por mêÂ³dulo êÂ· 5ê¢â¬â15min sempre declarado no `.pgoal` êÂ·
`.psafe` êÂ© obrigatêÂ³ria em 100% das prêÂ¡ticas (por que êÂ© seguro + o que fazer se parecer errado)
êÂ· a prêÂ¡tica precisa realizar literalmente a `.promise` do mêÂ³dulo.

## 6. Dosagem ê¢â¬â teto ê¢â°Â¤5 quadros opcionais por mêÂ³dulo (fora da espinha)

**Espinha** (sempre 1êâ, fora de qualquer teto, os automêÂ¡ticos do motor nêÂ£o contam):
`.recap-autor` êÂ· `.practice` êÂ· `.next-action` êÂ· exemplo-por-profissêÂ£o (em CADA step).

**Pool dosado** (obrigatêÂ³rios do tipo + opcionais escolhidos, teto **ê¢â°Â¤5 por mêÂ³dulo**):

| Recurso | FUNDAMENTO | FERRAMENTA | PRêÂTICA/INTEGRAêâ¡êÆO |
|---|---|---|---|
| Teste-se | obrigatêÂ³rio 1ê¢â¬â2 | opcional 0ê¢â¬â1 | opcional 0ê¢â¬â1 |
| CartêÂµes novos (`cards-N`) | obrigatêÂ³rio 3ê¢â¬â6 | opcional 2ê¢â¬â4 | ê¢â¬â |
| `.qerr` | opcional 0ê¢â¬â1 | obrigatêÂ³rio 1ê¢â¬â2 | opcional 0ê¢â¬â1 |
| `.qbefore-after` | obrigatêÂ³rio 1 | opcional 0ê¢â¬â1 | opcional 0ê¢â¬â1 |
| `.qanchor` | obrigatêÂ³rio 1 | opcional 0ê¢â¬â1 | opcional 0ê¢â¬â1 |
| `.qsteps` | ê¢â¬â | obrigatêÂ³rio 1 | obrigatêÂ³rio 1 |
| `.qapply` | opcional 0ê¢â¬â1 | opcional 0ê¢â¬â1 | opcional 0ê¢â¬â1 |

Classifique seu mêÂ³dulo como FUNDAMENTO (conceito estêÂ¡vel), FERRAMENTA (interface/passos
especêÂ­ficos que podem mudar de versêÂ£o) ou PRêÂTICA/INTEGRAêâ¡êÆO (junta mêÂ³dulos anteriores), e
marque cada `.step` com `data-kind="fundamento"` ou `data-kind="ferramenta"` (100% dos steps
classificados). **Densidade visual, regra independente do teto:** no mêÂ¡ximo 1 quadro funcional
a cada 2 steps ê¢â¬â nêÂ£o empilhe 2 quadros em steps adjacentes mesmo dentro do teto de 5.

**Teste-se em mêÂ³dulo FUNDAMENTO nêÂ£o êÂ© opcional** ê¢â¬â êÂ© item autêÂ´nomo do manifesto (seêÂ§êÂ£o 9).

## 7. Tempo (`data-tempo`) ê¢â¬â cêÂ¡lculo e onde entra

FêÂ³rmula: `(palavras do mêÂ³dulo / 200) + tempo da prêÂ¡tica (minutos do .pgoal) + ~30s por
pergunta de teste-se`, arredondado **para cima**, formato `"18min"`. Preencha em 2 lugares:
o atributo `data-tempo` do `<section>` (seêÂ§êÂ£o 2) e o tempo dentro do `.pgoal` da prêÂ¡tica.
Nunca deixe parcial ê¢â¬â mêÂ³dulo sem `data-tempo` êÂ© pior que nêÂ£o ter o dado.

## 8. Protocolo de descoberta (jêÂ¡ resolvido ê¢â¬â reuse, nêÂ£o invente outro)

- PêÂºblico: leigos em tecnologia, 40+, "pessoas normais", profissionais de conhecimento (nêÂ£o
  devs), baixa/nenhuma familiaridade com tecnologia (nunca abriu terminal).
- **ProfissêÂµes-alvo para os exemplos (ê¢â°Â¥2 por conceito, citar por nome):** contador(a)
  autêÂ´nomo(a) êÂ· dono(a) de pequeno negêÂ³cio/loja êÂ· coordenador(a) de RH êÂ· professor(a) êÂ·
  consultor(a) freelancer. Use pelo menos 2 diferentes ao longo do mêÂ³dulo; nêÂ£o repita sempre a
  mesma dupla.
- Resultado esperado: sair usando Claude Code no prêÂ³prio trabalho sem depender de ninguêÂ©m.
- SessêÂ£o: 15ê¢â¬â25min por mêÂ³dulo.

## 9. Manifesto de completude ê¢â¬â cole no fim do mêÂ³dulo, ANTES de fechar `</section>`

```html
<!-- COMPLETUDE aula-N | tipo=FUNDAMENTO|FERRAMENTA|PRATICA | steps=K
  [OK/AUSENTE] promise            .promise no cold-open (1)
  [OK/AUSENTE] why                .why apêÂ³s a promessa (1)
  [OK/AUSENTE] tempo              data-tempo no view + render no cold-open (1)
  [OK/AUSENTE] exemplo-profissao  exemplo aplicado em 100% dos steps (K/K)
  [OK/AUSENTE] apoio-visual       figura conceitual legendada em 100% dos steps (K/K)
  [OK/AUSENTE] practice           .practice[data-mode] (exatamente 1)
  [OK/AUSENTE] psafe              .psafe dentro da prêÂ¡tica (1)
  [OK/AUSENTE] pgoal-tempo        .pgoal com tempo declarado (1)
  [OK/AUSENTE] recap-autor        .recap-autor no fecho (1)
  [OK/AUSENTE] next-action        .next-action no fecho (1)
  [OK/AUSENTE] cards              <script id="cards-N"> presente (1)
  [OK/AUSENTE] anti-duplicacao    nenhum cartêÂ£o repete ê¢â°Â¥6 palavras seguidas do recap; cartêÂµes sêÂ£o pergunta/decisêÂ£o/contraste/diagnêÂ³stico/aplicaêÂ§êÂ£o, nunca afirmaêÂ§êÂ£o
  [OK/N/A] teste-se-FUND          SE tipo=FUNDAMENTO: ê¢â°Â¥1 quiz data-fb obrigatêÂ³rio (OK/AUSENTE) | SE FERRAMENTA/PRATICA: sempre [N/A], mesmo com teste-se opcional presente
-->
```

Qualquer `[AUSENTE]` = mêÂ³dulo nêÂ£o estêÂ¡ pronto. `teste-se-FUND` nunca êÂ© `[OK]` fora de
FUNDAMENTO ê¢â¬â êÂ© sempre `[N/A]` nesse caso (mesmo com teste-se opcional presente).

## 10. Regras de tom ê¢â¬â resumo executêÂ¡vel

Zero emoji/exclamaêÂ§êÂ£o dupla nos fechos (recap, next-action, prêÂ¡tica concluêÂ­da). Nunca
infantilizar/hype/condescendêÂªncia. JargêÂ£o de domêÂ­nio (assunto do curso) define inline com
`.gterm`; jargêÂ£o de plataforma (JSON, terminal, Git, commit, branch, pipeline, "arquivo de
configuraêÂ§êÂ£o", instalar, script, servidor, API, deploy, CLI, diretêÂ³rio, plugin, encoding)
nunca se presume ê¢â¬â traduz com analogia ou elimina a palavra. Antes de qualquer bloco de cêÂ³digo
(`<pre>`)/print de configuraêÂ§êÂ£o, 1 frase de rampa de acesso: nomeia o que vai ver + traduz numa
metêÂ¡fora do mundo do leitor + devolve o controle ("vocêÂª sêÂ³ vai mexer nesta parte aqui").

## 11. O que NêÆO fazer

NêÂ£o editar `assets/aula.css` nem `assets/curso.js`. NêÂ£o criar `id` alêÂ©m de `cards-N` (regra da
seêÂ§êÂ£o 1); se precisar de algum `id` extra por algum motivo excepcional, prefixe com `mNN-`
(N = seu mêÂ³dulo) ê¢â¬â mas isso raramente êÂ© necessêÂ¡rio, pois o motor escopa tudo (`.step`,
`.readbtn`, `.practice`, `data-fig`) pelo `.view[data-aula]` mais prêÂ³ximo, entêÂ£o `data-read`,
`data-fig`, `data-practice`, `data-ptask` **podem se repetir entre mêÂ³dulos sem colisêÂ£o**
(ex.: `data-read="s1"` existe em todo mêÂ³dulo, sem problema). NêÂ£o adicionar gamificaêÂ§êÂ£o (pontos,
badges, confete, streak). NêÂ£o usar `data-mode="codigo"` (sêÂ³ para cursos têÂ©cnicos ê¢â¬â nêÂ£o êÂ© o
caso). NêÂ£o inventar profissêÂµes fora da lista da seêÂ§êÂ£o 8 sem necessidade.
