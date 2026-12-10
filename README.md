<div align="center">

<img src="autoestudos/public/img/logoazul.png" alt="Liga Inteli Academy" width="96">

# Biblioteca da Liga Inteli Academy

Tudo o que a liga estuda, num só lugar: trilhas de aulas sobre IA aplicada e o material de cada projeto com parceiros.

**[inteliacademyclub.github.io/library](https://inteliacademyclub.github.io/library/)**

</div>

---

## O que tem aqui

### Trilhas de aulas

| Trilha | O que você aprende |
| --- | --- |
| **Conceitos Básicos de LLM** | Como um modelo de linguagem funciona por dentro: tokens, janela de contexto, temperatura, prompting, alucinação e function calling. |
| **RAG e Rerankers** | Como dar a um LLM acesso a uma base de conhecimento: chunking, embeddings, bancos vetoriais, retrieval, rerankers e busca híbrida. |
| **Eval-Driven Development** | Medir antes de evoluir: golden datasets, métricas determinísticas, LLM-as-a-judge e evals contínuos em produção. |
| **ML Preditivo e Agentes** | Do dado bruto ao agente com MCP, em 7 módulos: formulação, avaliação honesta, gradient boosting, features de vídeo, incerteza, explicabilidade. |
| **Guias práticos** | Atalhos para o dia a dia dos projetos, como conseguir chaves de API de modelos gratuitos. |

As aulas têm componentes interativos (simuladores de split, SHAP, boosting, mapas de embeddings, fluxos de MCP), quizzes, checklists e diagramas no estilo Excalidraw.

### Projetos

Cada projeto tem a própria página com **TAPI**, **entregas** e **guias**, e aponta para a trilha que o sustenta. Parceiros até agora: Ambev, BTG Pactual, CloudWalk, Galaxies, NVIDIA, Stone, Suno e TRACTIAN. O status de cada um está no [site](https://inteliacademyclub.github.io/library/projetos/).

## Rodando localmente

Precisa de Node 20.9 ou mais novo.

```bash
cd autoestudos
npm install
npm run dev        # http://localhost:3000
```

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Servidor de desenvolvimento. A busca (⌘K) procura só por títulos. |
| `npm run build` | Gera o site estático em `out/` e o índice de busca de texto completo (Pagefind). |
| `npm run start` | Serve o `out/` gerado pelo build. |
| `npm run check-mdx` | Confere se todos os `.md`/`.mdx` de `docs/` compilam. |
| `npm run typecheck` | Checagem de tipos do TypeScript. |

## Contribuindo

Todo o conteúdo fica em `autoestudos/docs/`, em Markdown/MDX. Antes de escrever uma aula, leia o **[guia de estilo](autoestudos/GUIA-DE-ESTILO-AULAS.md)**: ele define tom, estrutura obrigatória, componentes disponíveis e o checklist de revisão.

**Nova aula**

1. Crie o arquivo em `docs/aulas/<trilha>/` (ou dentro de um módulo, numa subpasta).
2. Prefixos numéricos como `1-introducao` só definem a ordem e não aparecem na URL.
3. Componentes de aula e interativos funcionam sem `import`. Admonitions usam `:::tip[Título]`.

**Nova trilha ou módulo**: crie a pasta com um `_category_.json` contendo `label`, `position` e `description`.

**Novo projeto**: crie `docs/projetos/<projeto>/` com um `_category_.json`:

```json
{
  "label": "Parceiro",
  "position": 9,
  "titulo": "Nome do projeto",
  "parceiro": "Parceiro",
  "status": "em-andamento",
  "periodo": "jan – fev 2027",
  "resumo": "Uma frase sobre o problema e a entrega.",
  "trilha": "/aulas/<trilha>"
}
```

`status` aceita `em-andamento`, `em-breve` ou `concluido`, e `trilha` é opcional. Cada página do projeto declara `secao: tapi | entregas | guias` no frontmatter.

**Diagramas** são gerados por código a partir de um mini-DSL e saem no estilo Excalidraw:

```bash
cd autoestudos/scripts/excalidraw
npm install
node build.mjs <pasta>/     # gera public/diagramas/<pasta>/*.svg
```

Antes de abrir o PR, rode `npm run check-mdx` dentro de `autoestudos/`.

## Estrutura

```
autoestudos/
├── docs/
│   ├── aulas/<trilha>/          aulas, agrupadas por trilha e módulo
│   └── projetos/<projeto>/      TAPI, entregas e guias de cada parceiro
├── src/
│   ├── app/                     rotas (Next.js App Router)
│   ├── components/
│   │   ├── aula/                Quiz, Checklist, Cards, Sketch, Termo...
│   │   └── interativos/         simuladores usados nas aulas
│   ├── data/                    glossário e dados das trilhas
│   └── lib/                     leitura do conteúdo, MDX, navegação
├── scripts/
│   ├── check-mdx.mjs            validação rápida do MDX
│   └── excalidraw/              gerador de diagramas
└── GUIA-DE-ESTILO-AULAS.md
```

**Stack**: Next.js (export estático), React 19, Tailwind CSS v4, MDX, KaTeX, Shiki e Pagefind.

## Deploy

Cada push na `main` dispara o [workflow](.github/workflows/deploy.yml), que faz o build com `BASE_PATH=/library` e publica no GitHub Pages. Não há passo manual.
