# SisRem (4ª geração) — o administrador do GameIntro

> Versão estática (arquivada) do **painel administrativo** que acompanhava o
> portal **GameIntro**. Diferente do site público, este não é uma documentação de
> uso: é uma **recordação** — o registro de como se administrava conteúdo na época
> e de uma ambição que ficou pelo caminho.

---

## A história deste administrador

Este painel é a **quarta geração** do **SisRem** — o produto de administração de
conteúdo (a evolução simplificada do **Sistema Remoto**) que servia de base para
gerenciar sites dinâmicos — e o sucessor direto da terceira geração, aquela que
rodava no AngeloRM e já dava conta de um esquema rudimentar de *white label*. A ideia central do produto permanecia a mesma: um
administrador **pré-pronto** e instalável, pensado para apoiar a gestão de
**diferentes tipos de conteúdo dinâmico** sem reescrever um painel do zero a cada
novo site. Naquele tempo havia bastante **espaço de mercado** para esse tipo de
produto, e era comum desenvolver gerenciadores de conteúdo **especializados por
tipo de cliente** — aqui, a especialização era um **portal de games**.

A motivação, porém, era nova. Naquele momento eu me preparava para começar um
**curso de desenvolvimento de games**, e a estratégia era chegar com o GameIntro
já alavancado: ele serviria ao mesmo tempo como **case prático** dentro do curso
e como plataforma para **produzir conteúdo sobre games** — um assunto que, à
época, eu gostava e dominava bastante.

O problema foi o prazo. O curso estava a poucos meses de começar e eu queria
lançar de uma vez **o site novo e a nova versão do administrador**. Para dar
conta, acabei **atalhando etapas**: o painel saiu mais simples do que eu
gostaria. Ainda assim, ele recebeu seu **novo visual** e cumpria o essencial —
cadastrar e editar os games, suas mídias e o conteúdo editorial em torno deles.

No fim, o projeto **não foi levado adiante** — e, olhando de hoje, ainda bem.
Pouco depois o **WordPress** se popularizou de vez, e muita gente (eu inclusive)
migrou para ele em vez de manter um CMS artesanal. O esforço de construir e
manter um administrador próprio deixou de fazer sentido. O que sobrou foi este
registro histórico: a lembrança de **como as coisas eram feitas há cerca de 13
anos**.

---

## O que o painel administrava

Mesmo na versão enxuta, o admin reunia num só lugar tudo o que dava vida ao
portal de games:

| Módulo | Função |
| --- | --- |
| **Games** | Cadastro das fichas de jogos — o eixo de todo o conteúdo |
| **Capas** | Imagens de capa associadas aos games |
| **Vídeos** | Catálogo de cinemáticas/trailers por jogo, com categorias |
| **Imagens / Galeria** | Galeria por jogo e por categoria de imagem |
| **Textos** | Textos e descrições vinculados a cada game |
| **Notícias** | Matérias do portal, com imagens |
| **Artigos** | Artigos de opinião e análises |
| **Enquetes** | Enquetes e suas **perguntas**, com apuração |
| **Usuários** | Contas de acesso ao painel |

A navegação girava em torno de **modais** (popups *prettyPhoto*) para editar cada
registro, e de menus que filtravam vídeos, imagens e textos **por jogo** — o
padrão de "tela cheia + janelinha de edição" típico dos painéis da época.

---

## Tecnologia

| Aspecto | Detalhe |
| --- | --- |
| **Ano** | **Outubro de 2013** — há cerca de **13 anos** |
| **Geração** | 4ª do **SisRem** (a evolução simplificada do Sistema Remoto), sucedendo a 3ª usada no AngeloRM |
| **Linguagem** | PHP procedural, organizado por *includes* (`.inc.php`) e tags curtas `<?` |
| **Banco de dados** | MySQL pela API `mysql_*` (`mysql_pconnect`/`mysql_select_db`) |
| **Encoding** | ISO-8859-1 (Latin-1) |
| **Frontend** | jQuery + *plugins* da época: **prettyPhoto** (modais), **meioMask** e **maskMoney** (máscaras de campo) |
| **Layout** | Diagramação em **tabelas HTML** de largura fixa |
| **Acesso** | HTTP Basic Auth na pasta `/admin/` |

O detalhe que mais conta a história está no **layout**: enquanto o site público do
GameIntro já havia dado o salto para **CSS com `div`s** (um avanço para o seu
tempo), o administrador **continuou montado em tabelas**, herança direta da
geração anterior. Foi um dos "atalhos" — em vez de reescrever a estrutura, ganhou
apenas um **novo *skin* visual** por cima do mesmo esqueleto. Prático para lançar
a tempo, mas longe da reformulação que eu imaginava.

---

## Aquele tempo e agora

Reler este painel é medir a distância de uma década de desenvolvimento web:

- **Acesso ao banco** — aqui, `mysql_*` com credenciais em texto puro dentro do
  código. A API foi **removida no PHP 7**; hoje o padrão é PDO/ORM com *prepared
  statements* e segredos fora do código (variáveis de ambiente, *secret
  managers*).
- **Autenticação** — um `.htpasswd` e Basic Auth davam conta. Hoje se espera
  *login* próprio com sessões seguras, *hashing* moderno de senha e, muitas
  vezes, OAuth/JWT.
- **Layout** — tabelas aninhadas e largura fixa, fatiadas em dezenas de
  imagenzinhas (`canto_esq.jpg`, `bg.jpg`…). Hoje, **CSS responsivo** com
  *flexbox*/*grid*, *mobile-first* e cantos/sombras resolvidos por CSS puro.
- **Interatividade** — jQuery e *plugins* avulsos baixados e colados na pasta
  `js/`, com modais em *iframe*. Hoje, *bundlers* (npm) e componentes de SPA
  (React/Vue) sobre APIs REST/GraphQL.
- **Encoding** — ISO-8859-1 e a eterna luta com acentos. Hoje, **UTF-8** como
  padrão silencioso de praticamente tudo.
- **A própria estratégia** — *construir o seu próprio CMS* era uma resposta
  razoável a um problema real. Pouco depois, o **WordPress** (e os CMS/SaaS de
  prateleira) tornaram esse esforço artesanal desnecessário para a maioria dos
  casos.

---

## Importância no acervo

Este administrador é o **último elo** da linha do **SisRem** — o produto de CMS
próprio (nascido como Sistema Remoto) que atravessa o acervo, do site do produto
de origem à 3ª geração em uso comercial no AngeloRM e a esta 4ª, especializada
para games. Ele marca também
o ponto em que essa linha de trabalho **se encerra**: a ambição de levar o
GameIntro como case e plataforma de conteúdo não se concretizou, e a maré do
WordPress fez o resto. Fica o registro de uma forma de fazer software que, hoje,
já é história.

**Veja também:** Sistema Remoto (o projeto de origem) ·
GameIntro (o site movido por este painel) ·
SisRem (3ª geração) — o administrador do AngeloRM ·
Jogando Agora (a evolução do GameIntro)
