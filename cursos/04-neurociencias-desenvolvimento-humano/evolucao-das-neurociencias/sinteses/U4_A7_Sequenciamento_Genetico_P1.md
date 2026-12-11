═══ BLOCO A — RETER ═══

---

**1. Resumo executivo**

A aula apresenta a evolução histórica e técnica do sequenciamento genético, organizada em três gerações de métodos.

A **primeira geração** corresponde ao método Sanger (1977), desenvolvido por Frederick Sanger. Baseia-se na incorporação de didesoxirribonucleotídeos (ddNTPs) — nucleotídeos modificados sem o grupo OH terminal — que interrompem a síntese da cadeia de DNA em pontos específicos. Os fragmentos resultantes são separados por electroforese em gel de poliacrilamida: quanto menor o fragmento, maior a distância percorrida. A leitura da sequência faz-se pela ordenação dos fragmentos. É eficaz para fragmentos de 500 a 900 pares de base, mas muito lento e caro para projetos de larga escala. Foi o método usado no sequenciamento do genoma humano. Em 1986, foi automatizado.

A **segunda geração** (Next Generation Sequencing, NGS) surgiu para superar a lentidão e o custo do Sanger. Trabalha com fragmentos curtos (50 a 300 nucleotídeos) e requer amplificação prévia do DNA. As três plataformas principais são:
- **Pirosequenciamento (Roche/454):** deteta a libertação de pirofosfato quando a DNA polimerase incorpora um nucleotídeo. Lê até 1000 pares de base. Mais rápido que Sanger (dias).
- **Illumina:** a mais popular. Usa nucleotídeos com etiquetas fluorescentes que bloqueiam a incorporação do seguinte; a fluorescência identifica cada base. Alta qualidade, custo acessível.
- **Ion Torrent:** deteta a libertação de protões (alteração de pH/voltagem) quando um nucleotídeo é incorporado. Sem fluorescência. Mais rápido e barato, mas com baixa resolução em regiões repetitivas e homopolímeros, e não deteta modificações de bases.

Vantagens gerais da 2.ª geração: rapidez, custo, paralelismo (muitas cadeias em simultâneo). Desvantagens: necessidade de amplificação, baixa resolução de regiões repetitivas, homopolímeros e modificações epigenéticas de bases.

A **terceira geração** resolve a necessidade de amplificação e permite sequenciar moléculas únicas e fragmentos muito longos:
- **SMRT (Pacific Biosciences):** fluoróforos ligados aos nucleotídeos emitem sinal no momento da incorporação, que é detetado por fonte de luz.
- **Oxford Nanopore (MinION):** mede variações de corrente elétrica à medida que os nucleotídeos passam por um nanoporo. Portátil (tamanho de pendrive), boa resolução de modificações de bases (relevante para epigenética). Desvantagens: alta taxa de erros (~10%) e baixo rendimento.

As sequências obtidas são armazenadas em bibliotecas públicas e usadas para a montagem de genomas.

---

**2. Conceitos-chave**

**Sequenciamento de DNA:** técnica que permite determinar a ordem exata das bases (A, T, G, C) numa cadeia de DNA.

**Par de base:** unidade de medida do DNA — cada par corresponde a duas bases complementares ligadas (uma de cada fita). 500 pares de base = 500 nucleotídeos em cada fita.

**Didesoxirribonucleotídeo (ddNTP):** nucleotídeo modificado sem o grupo OH no carbono 3'. Quando incorporado pela DNA polimerase, impede a adição do nucleotídeo seguinte, terminando a cadeia naquele ponto. É o mecanismo central do método Sanger.

**DNA polimerase:** enzima que sintetiza novas cadeias de DNA adicionando nucleotídeos complementares à fita molde.

**Primer:** sequência curta de nucleotídeos que serve de ponto de partida para a DNA polimerase iniciar a síntese.

**Electroforese em gel de poliacrilamida:** técnica de separação de fragmentos de DNA por tamanho, usando corrente elétrica. Fragmentos mais pequenos migram mais longe.

**Amplificação:** processo de multiplicar cópias de uma sequência de DNA antes do sequenciamento (necessário na 2.ª geração; dispensável na 3.ª).

**Pirofosfato:** molécula libertada quando a DNA polimerase incorpora um nucleotídeo. Detectado na plataforma Roche/454.

**Fluoróforo:** molécula que emite fluorescência (luz) de cor específica. Usado como etiqueta nos métodos Illumina e SMRT para identificar cada nucleotídeo.

**Nanoporo:** canal proteico minúsculo. No Oxford Nanopore, o DNA passa pelo poro e as variações na corrente elétrica identificam cada base.

**Bibliotecas de sequenciamento:** bases de dados públicas onde as sequências obtidas são depositadas e disponibilizadas para a comunidade científica.

**Montagem de genomas:** processo de reconstruir a sequência completa de um genoma a partir de fragmentos sequenciados.

**Modificações de bases:** alterações químicas nas bases do DNA (relevantes para epigenética) — só a 3.ª geração as deteta com boa resolução.

---

**3. Flashcards**

P: Quem desenvolveu o primeiro método de sequenciamento de DNA e em que ano?
R: Frederick Sanger, em 1977.

P: Qual o princípio do método Sanger?
R: Incorporação de didesoxirribonucleotídeos (ddNTPs) — sem grupo OH terminal — que interrompem a síntese da cadeia de DNA em pontos específicos, gerando fragmentos de comprimentos diferentes que são separados por electroforese.

P: O que são didesoxirribonucleotídeos (ddNTPs)?
R: Nucleotídeos modificados que não possuem o grupo OH livre no carbono 3', impedindo a adição do nucleotídeo seguinte e terminando a síntese da cadeia naquele ponto.

P: Qual a dimensão dos fragmentos que o método Sanger consegue sequenciar?
R: Entre 500 e 900 pares de base.

P: Porque é que fragmentos de DNA menores migram mais longe na electroforese em gel?
R: Porque a migração é determinada tanto pela carga como pelo peso; fragmentos mais leves percorrem maior distância no mesmo campo elétrico.

P: Que prémios Nobel recebeu Frederick Sanger e porquê?
R: Em 1958, pela identificação da estrutura da insulina; em 1980, pelo sequenciamento do DNA.

P: Qual a principal limitação do método Sanger que levou ao desenvolvimento da 2.ª geração?
R: É muito lento e caro para projetos de larga escala (pode demorar meses para sequenciar um genoma completo).

P: Qual o tamanho dos fragmentos usados no sequenciamento de 2.ª geração?
R: Entre 50 e 300 nucleotídeos.

P: O que deteta o pirosequenciamento (Roche/454)?
R: A libertação de pirofosfato quando a DNA polimerase incorpora um nucleotídeo.

P: Como funciona o método Illumina?
R: Usa nucleotídeos com etiquetas fluorescentes que bloqueiam a incorporação do seguinte; após incorporação, a fluorescência identifica a base e o bloqueio é clivado para permitir a continuação da síntese.

P: O que deteta a plataforma Ion Torrent?
R: A libertação de protões (H⁺) aquando da incorporação de um nucleotídeo, que altera o pH e a voltagem do meio no pocinho (well).

P: Quais as desvantagens comuns às plataformas de 2.ª geração?
R: Necessidade de amplificação, baixa resolução de regiões repetitivas e homopolímeros, e incapacidade de detetar modificações de bases.

P: Qual a principal vantagem da 3.ª geração de sequenciamento face à 2.ª?
R: Permite sequenciar moléculas únicas e fragmentos muito longos, sem necessidade de amplificação.

P: Quais os dois métodos de 3.ª geração apresentados na aula?
R: SMRT (Pacific Biosciences) e Oxford Nanopore (MinION).

P: Como funciona o Oxford Nanopore?
R: O DNA passa por um nanoporo e as variações na corrente elétrica geradas por cada nucleotídeo permitem identificar a sequência de bases.

P: Qual a vantagem específica da 3.ª geração em relação à epigenética?
R: Boa resolução de modificações de bases, permitindo detetar alterações epigenéticas no DNA.

P: Quais as desvantagens da 3.ª geração?
R: Alta taxa de erros (cerca de 10%) e baixo rendimento.

P: O que são bibliotecas de sequenciamento?
R: Bases de dados públicas onde as sequências de DNA obtidas são depositadas e disponibilizadas para a comunidade científica, permitindo também a montagem de genomas.

P: Para que servem os primers no sequenciamento?
R: São sequências curtas de nucleotídeos que fornecem o ponto de partida necessário para a DNA polimerase iniciar a síntese da cadeia complementar.

P: Que método foi usado para sequenciar o genoma humano?
R: O método Sanger (1.ª geração), apesar de lento e caro.

---

═══ BLOCO B — AVALIAÇÃO ═══

---

**1. Definições exatas e citáveis**

- **Método Sanger:** método de sequenciamento de DNA baseado na incorporação de didesoxirribonucleotídeos (ddNTPs) sem grupo OH terminal, que terminam a síntese da cadeia; os fragmentos de comprimentos diferentes são separados por electroforese em gel de poliacrilamida. Desenvolvido em 1977. Eficaz para fragmentos de 500 a 900 pares de base.

- **Didesoxirribonucleotídeo (ddNTP):** nucleotídeo modificado que não possui o grupo OH livre no carbono 3'; quando incorporado pela DNA polimerase, impede a adição do nucleotídeo seguinte, terminando a cadeia naquele ponto.

- **Pirosequenciamento:** método de 2.ª geração que deteta a libertação de pirofosfato aquando da incorporação de um nucleotídeo pela DNA polimerase. Plataforma: Roche/454. Lê até 1000 pares de base.

- **Illumina (sequenciamento por síntese):** plataforma de 2.ª geração que usa nucleotídeos com etiquetas fluorescentes que bloqueiam a incorporação do seguinte; a fluorescência identifica a base; o bloqueio é depois clivado. Plataforma mais popular da 2.ª geração.

- **Ion Torrent:** plataforma de 2.ª geração que deteta a libertação de protões (alteração de pH e voltagem) aquando da incorporação de um nucleotídeo. Sem uso de fluorescência.

- **SMRT (Single Molecule Real Time):** método de 3.ª geração que imobiliza a cadeia de DNA num pocinho e deteta fluoróforos ligados a nucleotídeos no momento da incorporação. Permite sequenciar moléculas únicas e fragmentos longos.

- **Oxford Nanopore (MinION):** método de 3.ª geração que faz passar o DNA por um nanoporo e mede variações de corrente elétrica para identificar cada nucleotídeo. Portátil (tamanho de pendrive). Boa resolução de modificações de bases; taxa de erros ~10%.

- **Sequenciamento de nova geração (NGS):** tecnologia que permite sequenciar DNA de forma muito mais rápida e barata que o método Sanger, trabalhando com fragmentos curtos (50-300 nucleotídeos) e requerendo amplificação prévia.

---

**2. Autores, modelos, fases e classificações**

**Frederick Sanger** — bioquímico que desenvolveu o método de sequenciamento de DNA por determinação de cadeia (método Sanger), em 1977. Ganhou dois Prémios Nobel: em 1958 (estrutura da insulina) e em 1980 (sequenciamento de DNA). Em 1986, Leroy Hood desenhou a máquina de sequenciamento automático baseada no método Sanger.

**Três gerações de sequenciamento** (classificação apresentada na aula):

| Geração | Método(s) | Fragmento | Princípio de deteção | Notas |
|---|---|---|---|---|
| 1.ª | Sanger (1977) | 500-900 pb | Electroforese de fragmentos ddNTP | Lento, caro; usou-se no genoma humano |
| 2.ª | Roche/454, Illumina, Ion Torrent | 50-300 nt | Pirofosfato / fluorescência / protões | Rápido, barato, paralelo; requer amplificação |
| 3.ª | SMRT (PacBio), Oxford Nanopore | Fragmentos longos / molécula única | Fluoróforo in situ / variação de corrente | Sem amplificação; deteta modif. de bases; taxa de erros ~10% |

**Leroy Hood** — desenhou em 1986 a primeira máquina de sequenciamento automático baseada no método Sanger (referido na aula como "em 1986 foi desenhada uma máquina de sequenciamento de Sanger automática").

---

**3. Perguntas prováveis de avaliação**

**P1: Qual o princípio bioquímico do método Sanger e porque é que os ddNTPs terminam a síntese da cadeia?**
R: Os ddNTPs não possuem o grupo OH no carbono 3', impedindo a formação da ligação fosfodiéster com o nucleotídeo seguinte. A DNA polimerase incorpora o ddNTP mas não consegue continuar a síntese, gerando fragmentos de comprimentos diferentes que, separados por electroforese, permitem ler a sequência.

**P2: Quais as principais diferenças entre o sequenciamento de 1.ª, 2.ª e 3.ª geração em termos de tamanho de fragmento, necessidade de amplificação e capacidade de detetar modificações de bases?**
R: 1.ª geração (Sanger): 500-900 pb, amplificação opcional, não deteta modificações de bases. 2.ª geração: 50-300 nt, requer amplificação, não deteta modificações de bases. 3.ª geração: fragmentos muito longos / molécula única, não requer amplificação, boa resolução de modificações de bases.

**P3: Como funciona a plataforma Illumina e porque é considerada a mais popular da 2.ª geração?**
R: Usa nucleotídeos com etiquetas fluorescentes que bloqueiam a incorporação do seguinte; a fluorescência identifica a base; o bloqueio é clivado para continuar a síntese. É popular pela combinação de alta qualidade de leitura e custo acessível.

**P4: Quais as desvantagens comuns às plataformas de 2.ª geração que a 3.ª geração veio resolver?**
R: A 2.ª geração requer amplificação, tem baixa resolução de regiões repetitivas e homopolímeros, e não deteta modificações de bases. A 3.ª geração dispensa amplificação, lê fragmentos longos e deteta modificações epigenéticas.

**P5: Que prémios Nobel recebeu Frederick Sanger e por que trabalhos?**
R: Em 1958, pela identificação da estrutura da insulina; em 1980, pelo desenvolvimento do método de sequenciamento do DNA.

**P6: Como funciona o Oxford Nanopore e quais as suas vantagens e desvantagens?**
R: O DNA passa por um nanoporo proteico; a passagem de cada nucleotídeo gera variações características na corrente elétrica que permitem identificar a base. Vantagens: portabilidade (tamanho de pendrive), sem amplificação, boa resolução de modificações de bases. Desvantagens: alta taxa de erros (~10%) e baixo rendimento.

**P7: Porque é que o sequenciamento de 2.ª geração tem baixa resolução de modificações de bases e qual a geração que melhor resolve este problema?**
R: As plataformas de 2.ª geração detetam a incorporação de nucleotídeos standard (por fluorescência ou variação química) mas não distinguem bases quimicamente modificadas (relevantes para epigenética). A 3.ª geração — especialmente o Oxford Nanopore — tem boa resolução de modificações de bases, pois a corrente elétrica varia de acordo com a estrutura química exata de cada base.

---