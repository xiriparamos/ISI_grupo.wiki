<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sistema de Apoio aos Exames Nacionais e Colocação</h1>
<blockquote>
<p><strong>Introdução aos Sistemas de Informação</strong> · LEIC 2026-27 · ISEL
<strong>Parte 1</strong> · Publicação: 28/09/2026 · <strong>Entrega: 19/10/2026</strong></p>
</blockquote>
<h2>Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#sobre-o-projeto">Sobre o projeto</a></li>
<li><a href="https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#equipa">Equipa</a></li>
<li><a href="https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#entreg%C3%A1veis-da-parte-1">Entregáveis da Parte 1</a></li>
<li><a href="https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#estado-atual">Estado atual</a></li>
<li><a href="https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#modelo-conceptual-eae">Modelo conceptual (EAE)</a></li>
<li><a href="https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#dicion%C3%A1rio-de-dados">Dicionário de dados</a></li>
<li><a href="https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#restri%C3%A7%C3%B5es-de-integridade">Restrições de integridade</a></li>
<li><a href="https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#decis%C3%B5es-e-pressupostos">Decisões e pressupostos</a></li>
<li><a href="https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#estrutura-do-reposit%C3%B3rio">Estrutura do repositório</a></li>
<li><a href="https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#como-contribuir">Como contribuir</a></li>
</ol>
<hr>
<h2>Sobre o projeto</h2>
<p>Base de dados de suporte a uma plataforma de <strong>exames nacionais de acesso ao ensino superior</strong>. O objetivo é garantir <strong>integridade</strong>, <strong>rastreabilidade</strong> e <strong>transparência</strong> de todo o processo: desde a inscrição do aluno numa prova até à classificação final.</p>
<p>A plataforma deve permitir:</p>
<ul>
<li>Registar <strong>utilizadores</strong> (alunos e professores). Os professores podem ter 3 papéis: <strong>criador</strong>, <strong>vigilante</strong> e <strong>classificador</strong> de provas.</li>
<li>Criar <strong>provas</strong> (disciplina, fase, professores autores, perguntas).</li>
<li>Registar <strong>locais de prova</strong> (instituição/sala, data/hora, professores vigilantes).</li>
<li>Registar <strong>exames</strong> dos alunos e o seu estado (<code>por realizar</code>, <code>faltou</code>, <code>desistiu</code>, <code>realizado</code>, <code>anulado</code>).</li>
<li>Guardar as <strong>respostas digitalizadas</strong> (URL da imagem).</li>
<li>Atribuir <strong>classificadores</strong> às respostas e registar as <strong>notas</strong>, de onde sai a <strong>nota final</strong> do exame.</li>
</ul>
<blockquote>
<p><strong>Nota do enunciado:</strong> as regras podem apresentar variantes e não corresponder exatamente ao sistema de ensino português.</p>
</blockquote>
<h2>Equipa</h2>

Nome | Nº | Email
-- | -- | --
preencher | preencher | preencher
preencher | preencher | preencher


<hr>
<h2>Estrutura do repositório</h2>
<pre><code>.
├── README.md
├── docs/
│   ├── enunciado.pdf
│   ├── diagrama-eae.png
│   └── dicionario-dados.md
└── wiki/
    └── Home.md
</code></pre>
<h2>Como contribuir</h2>
<ol>
<li>Criar um branch por tarefa: <code>git checkout -b feature/nome-da-tarefa</code></li>
<li>Fazer commits pequenos e com mensagens claras (ex.: <code>Adiciona entidade Exame ao diagrama</code>)</li>
<li>Abrir um <strong>Pull Request</strong> e pedir revisão a pelo menos um colega</li>
<li>Não fazer <em>push</em> direto para <code>main</code></li>
</ol>
<hr>
<p><em>Última atualização: 08/10/2026</em></p></body></html><!--EndFragment-->
</body>
</html># Sistema de Apoio aos Exames Nacionais e Colocação

> **Introdução aos Sistemas de Informação** · LEIC 2026-27 · ISEL
> **Parte 1** · Publicação: 28/09/2026 · **Entrega: 19/10/2026**

## Índice

1. [[Sobre o projeto](https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#sobre-o-projeto)](#sobre-o-projeto)
2. [[Equipa](https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#equipa)](#equipa)
3. [[Entregáveis da Parte 1](https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#entreg%C3%A1veis-da-parte-1)](#entregáveis-da-parte-1)
4. [[Estado atual](https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#estado-atual)](#estado-atual)
5. [[Modelo conceptual (EAE)](https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#modelo-conceptual-eae)](#modelo-conceptual-eae)
6. [[Dicionário de dados](https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#dicion%C3%A1rio-de-dados)](#dicionário-de-dados)
7. [[Restrições de integridade](https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#restri%C3%A7%C3%B5es-de-integridade)](#restrições-de-integridade)
8. [[Decisões e pressupostos](https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#decis%C3%B5es-e-pressupostos)](#decisões-e-pressupostos)
9. [[Estrutura do repositório](https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#estrutura-do-reposit%C3%B3rio)](#estrutura-do-repositório)
10. [[Como contribuir](https://claude.ai/chat/c23ee05f-064c-43a5-94d3-968bde373900#como-contribuir)](#como-contribuir)

---

## Sobre o projeto

Base de dados de suporte a uma plataforma de **exames nacionais de acesso ao ensino superior**. O objetivo é garantir **integridade**, **rastreabilidade** e **transparência** de todo o processo: desde a inscrição do aluno numa prova até à classificação final.

A plataforma deve permitir:

- Registar **utilizadores** (alunos e professores). Os professores podem ter 3 papéis: **criador**, **vigilante** e **classificador** de provas.
- Criar **provas** (disciplina, fase, professores autores, perguntas).
- Registar **locais de prova** (instituição/sala, data/hora, professores vigilantes).
- Registar **exames** dos alunos e o seu estado (`por realizar`, `faltou`, `desistiu`, `realizado`, `anulado`).
- Guardar as **respostas digitalizadas** (URL da imagem).
- Atribuir **classificadores** às respostas e registar as **notas**, de onde sai a **nota final** do exame.

> **Nota do enunciado:** as regras podem apresentar variantes e não corresponder exatamente ao sistema de ensino português.

## Equipa

| Nome | Nº | Email |
|------|----|-------|
| _preencher_ | _preencher_ | _preencher_ |
| _preencher_ | _preencher_ | _preencher_ |

**Grupo:** _preencher_ · **Turma:** _preencher_

## Entregáveis da Parte 1

| # | Entregável | Descrição | Estado |
|---|-----------|-----------|--------|
| 4.1 | Modelo conceptual | Modelo Entidade-Associação Estendido (EAE), **notação de Chen** | ⬜ |
| 4.2 | Dicionário de dados | Entidades, atributos, associações, chaves e restrições de integridade | ⬜ |

## Estado atual

- [ ] Leitura e análise do enunciado
- [ ] Identificação de entidades e associações
- [ ] Diagrama EAE (Chen)
- [ ] Dicionário de dados
- [ ] Restrições de integridade documentadas
- [ ] Revisão final pela equipa
- [ ] Entrega (até 19/10/2026)

---

## Modelo conceptual (EAE)

📎 _Inserir aqui a imagem do diagrama (ex.: `docs/diagrama-eae.png`)._

```md
![Diagrama EAE](docs/diagrama-eae.png)
```

### Entidades identificadas (rascunho)

| Entidade | Tipo | Observações |
|----------|------|-------------|
| **Instituição** | Forte | Escola de ensino secundário |
| **Curso** | Forte | Generalização com 3 subtipos |
| ↳ Científico-Humanístico | Subtipo | Área de formação |
| ↳ Profissional | Subtipo | Componente tecnológica, nível de qualificação |
| ↳ Artístico | Subtipo | Domínio artístico |
| **Oferta de Curso** | Associação (Instituição–Curso) | Os alunos frequentam uma _oferta_; possível agregação/entidade associativa |
| **Utilizador** | Forte | Generalização: Aluno / Professor |
| ↳ Aluno | Subtipo | Instituição e oferta de curso |
| ↳ Professor | Subtipo | Instituição e disciplinas que pode lecionar |
| **Papéis do professor** | Especialização sobreposta | Criador, Vigilante, Classificador (um professor pode ter vários) |
| **Disciplina** | Forte | Código e designação |
| **Prova** | Forte | Fase (1ª, 2ª, época especial) |
| **Pergunta** | Fraca (de Prova) | Número só é único dentro da prova |
| **Local de Prova** | Forte | Id atribuído pelo sistema; data, hora, sala |
| **Exame** | Forte | Estado; liga aluno a local de prova |
| **Resposta** | Fraca (de Exame) | Liga exame a pergunta; URL, nota |

### Associações principais (rascunho)

| Associação | Entidades | Cardinalidade |
|-----------|-----------|---------------|
| Oferece | Instituição – Curso | N:M |
| Frequenta | Aluno – Oferta de Curso | N:1 |
| Leciona / Habilitado | Professor – Disciplina | N:M |
| Pertence a | Professor/Aluno – Instituição | N:1 |
| Tem prova | Disciplina – Prova | 1:N (uma prova por disciplina e fase) |
| Elabora | Professor (criador) – Prova | N:M |
| Contém | Prova – Pergunta | 1:N |
| Realiza-se em | Prova – Local de Prova | 1:N |
| Decorre em | Local de Prova – Instituição | N:1 |
| Vigia | Professor (vigilante) – Local de Prova | N:M |
| Inscreve | Aluno – Exame | 1:N |
| Realizado em | Exame – Local de Prova | N:1 |
| Tem | Exame – Resposta | 1:N |
| Corresponde a | Resposta – Pergunta | N:1 |
| Classifica | Professor (classificador) – Resposta | 1:N |

---

## Dicionário de dados

> Preencher uma tabela por entidade. Exemplo abaixo.

### Instituição

| Atributo | Tipo | Chave | Obrigatório | Descrição |
|----------|------|-------|-------------|-----------|
| id | inteiro | PK | Sim | Identificador único |
| nome | texto | | Sim | Nome da instituição |
| morada | texto | | Sim | Morada |

### Curso

| Atributo | Tipo | Chave | Obrigatório | Descrição |
|----------|------|-------|-------------|-----------|
| id | inteiro | PK | Sim | Identificador único |
| nome | texto | | Sim | Nome do curso |
| duração | inteiro | | Sim | Duração do curso |
| área de formação | texto | | Só C-H | Ex.: ciências e tecnologia |
| componente tecnológica | texto | | Só Prof. | Ex.: informática |
| nível de qualificação | inteiro | | Só Prof. | Ex.: nível 4 |
| domínio artístico | texto | | Só Art. | Ex.: música |

### Utilizador / Aluno / Professor

| Atributo | Tipo | Chave | Obrigatório | Descrição |
|----------|------|-------|-------------|-----------|
| nº CC | texto | PK | Sim | Número do Cartão do Cidadão |
| nome | texto | | Sim | |
| email | texto | | Sim | |
| instituição | FK | | Sim | Onde estuda / leciona |
| oferta de curso | FK | | Só aluno | Curso que frequenta |

### Disciplina

| Atributo | Tipo | Chave | Obrigatório | Descrição |
|----------|------|-------|-------------|-----------|
| código | texto | PK | Sim | Código único |
| designação | texto | | Sim | |

### Prova

| Atributo | Tipo | Chave | Obrigatório | Descrição |
|----------|------|-------|-------------|-----------|
| id | inteiro | PK | Sim | Identificador único do enunciado |
| fase | enum | | Sim | 1ª, 2ª, época especial |
| disciplina | FK | | Sim | Única por (disciplina, fase) |

### Pergunta _(entidade fraca de Prova)_

| Atributo | Tipo | Chave | Obrigatório | Descrição |
|----------|------|-------|-------------|-----------|
| prova | FK | PK (parcial) | Sim | |
| número | inteiro | PK (parcial) | Sim | Único dentro da prova |
| texto | texto | | Sim | |
| cotação | decimal | | Sim | Pontuação máxima |
| exemplos de resposta | multivalor | | Não | Lista |
| critérios de correção | texto | | Sim | |

### Local de Prova

| Atributo | Tipo | Chave | Obrigatório | Descrição |
|----------|------|-------|-------------|-----------|
| id | inteiro | PK | Sim | Atribuído pelo sistema |
| data | data | | Sim | |
| hora | hora | | Sim | |
| sala | texto | | Sim | |

### Exame

| Atributo | Tipo | Chave | Obrigatório | Descrição |
|----------|------|-------|-------------|-----------|
| id | inteiro | PK | Sim | Identificador único |
| estado | enum | | Sim | por realizar, faltou, desistiu, realizado, anulado |
| nota final | decimal | | Derivado | Soma das notas das respostas |

### Resposta _(entidade fraca de Exame)_

| Atributo | Tipo | Chave | Obrigatório | Descrição |
|----------|------|-------|-------------|-----------|
| exame | FK | PK (parcial) | Sim | |
| pergunta | FK | PK (parcial) | Sim | |
| URL da imagem | texto | | Sim | Resposta manuscrita digitalizada |
| nota | decimal | | Não | `NULL` = por corrigir |
| classificador | FK | | Não | Professor atribuído |

---

## Restrições de integridade

| # | Restrição | Origem |
|---|-----------|--------|
| RI1 | Uma disciplina só tem **uma prova por fase**; cada prova pertence a **uma só disciplina**. | 3.3 |
| RI2 | O número da pergunta é único dentro da prova (pode repetir-se entre provas). | 3.3 |
| RI3 | Os professores **criadores** de uma prova têm de lecionar a disciplina dessa prova. | 3.3 |
| RI4 | Cada **vigilante** pertence à instituição onde a prova se realiza **e não** leciona a disciplina da prova. | 3.4 |
| RI5 | O **aluno** tem de pertencer à instituição do local de prova do seu exame. | 3.5 |
| RI6 | O estado do exame é um de: `por realizar`, `faltou`, `desistiu`, `realizado`, `anulado`. | 3.5 |
| RI7 | Cada resposta refere a pergunta a que corresponde e tem um URL para a imagem. | 3.6 |
| RI8 | Um **classificador** só corrige respostas de perguntas de disciplinas que está habilitado a lecionar. | 3.7 |
| RI9 | Uma resposta está **corrigida** se tem nota atribuída; caso contrário está **por corrigir**. | 3.7 |
| RI10 | A **nota final** do exame é a soma das notas das suas respostas. | 3.8 |
| RI11 | O curso é de exatamente um tipo (C-H, Profissional ou Artístico) e só tem os atributos desse tipo. | 3.1 |
| RI12 | O professor pode ter um ou mais papéis (criador, vigilante, classificador) em simultâneo. | 3.2 |

---

## Decisões e pressupostos

Pontos ambíguos do enunciado a discutir e registar:

- [ ] A nota de uma resposta deve ser **≤ cotação** da pergunta? (assumir que sim)
- [ ] Um aluno pode ter **vários exames** (um por disciplina/fase)? Há limite?
- [ ] Os papéis do professor modelam-se como **subtipos sobrepostos** ou como atributo/associação?
- [ ] Como modelar a **Oferta de Curso** (entidade associativa vs. associação ternária)?
- [ ] Respostas de exames `faltou`/`desistiu`/`anulado` podem existir?
- [ ] Nota final é **atributo derivado** (a marcar a tracejado em Chen)?

| Data | Decisão | Justificação |
|------|---------|--------------|
| _dd/mm_ | _preencher_ | _preencher_ |

---

## Estrutura do repositório

```
.
├── README.md
├── docs/
│   ├── enunciado.pdf
│   ├── diagrama-eae.png
│   └── dicionario-dados.md
└── wiki/
    └── Home.md
```

## Como contribuir

1. Criar um branch por tarefa: `git checkout -b feature/nome-da-tarefa`
2. Fazer commits pequenos e com mensagens claras (ex.: `Adiciona entidade Exame ao diagrama`)
3. Abrir um **Pull Request** e pedir revisão a pelo menos um colega
4. Não fazer *push* direto para `main`

---

_Última atualização: 08/10/2026_