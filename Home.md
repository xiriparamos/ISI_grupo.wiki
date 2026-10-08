<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sistema de Apoio aos Exames Nacionais e Colocação</h1>
<blockquote>
<p><strong>Introdução aos Sistemas de Informação</strong> · LEIC 2026-27 · ISEL
<strong>Parte 1</strong> · Publicação: 28/09/2026 · <strong>Entrega: 19/10/2026</strong></p>
</blockquote>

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

