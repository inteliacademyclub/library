---
secao: entregas
sidebar_position: 2
sidebar_label: 'Entregas da turma'
title: 'Entregas da turma'
description: 'As entregas do case Ambev, com os repositórios originais, as demonstrações, um panorama das soluções e a autoavaliação da turma.'
---

# Entregas da turma

Entregas do **Case Ambev (Occasion Intelligence)**, entregue em 27 de novembro de 2026 e feito em parceria entre o **Inteli Academy** e a **Ambev**. Cinco participantes enviaram a entrega, e os cinco repositórios estão reunidos no repositório central.

- **Repositório central:** [inteliacademyclub/entregas-case-ambev](https://github.com/inteliacademyclub/entregas-case-ambev)

## Participantes

| Aluno | Repositório | Demonstração |
|---|---|---|
| Guilherme Nunes Fernandes e Silva | [GitHub](https://github.com/gnfes/ambev-occasion-intelligence) | [YouTube](https://youtu.be/GInTFuLZz4E) |
| Pedro Melo | [GitHub](https://github.com/PedroMelo1910/Case-Ambev) | [YouTube](https://youtu.be/OXuPWZmr52c) |
| Raphaela Rodrigues Luvizotto | [GitHub](https://github.com/raphaelaluvi/CaseAmbev) | [YouTube](https://youtu.be/r-D8Go8H9U0) |
| Tiago Gardin Durigon | [GitHub](https://github.com/TiagoGardin/Case-Ambev) | [YouTube](https://youtu.be/TLOblUFbqn8) |
| Vinícius Tavares Castiglia | [GitHub](https://github.com/viniciuscastiglia/occasion-intelligence) | [YouTube](https://youtu.be/VyT1pRDkfqs) |

## Panorama das soluções

As cinco entregas constroem a ocasião a partir do consumo alimentar declarado na POF/IBGE, porque nenhuma base pública registra pizza com Guaraná diretamente. Todas separam o Occasion Score do Decision Engine e entregam API ou app. O que muda é a unidade de análise, o modelo e onde cada pessoa colocou o diferencial.

| Aluno | Unidade e modelo | Destaque |
|---|---|---|
| Guilherme Silva | Pessoa × dia × turno, POF 2008-09 e 2017-18, validação fora do tempo | Occasion Score de 0 a 100 com intervalo de 95%, Decision Engine de sete regras com plano de ativação, Mapa de Oportunidade com 319 municípios e Trend Radar semanal por UF |
| Pedro Melo | Refeição, duas regressões logísticas (pizza na refeição × guaraná quando há pizza) | Compara a chance com a média histórica e sugere a ação; no teste, os 20% de maior score reuniram 20 dos 27 casos, e o servidor confere a integridade do modelo publicado |
| Raphaela Luvizotto | Pessoa × dia × refeição, LightGBM com SHAP | K-means para os *jobs to be done* da ocasião, *attach* e *share* do Guaraná por segmento e protocolo de experimento para medir o efeito de uma ativação |
| Tiago Durigon | Pessoa × dia × período, Regressão Logística e LightGBM escolhidos por validação cruzada | Teste usado uma única vez contra o baseline "sexta à noite", app Streamlit e Mapa de Oportunidade que diz para quem, quando e em quais estados ativar |
| Vinícius Castiglia | POF 2008-09 no treino e 2017-18 no teste, escada de modelos até o LightGBM | Dez hipóteses pré-registradas e receita congelada por tag; reporta o resultado negativo como veio (o modelo não superou o produto das tabelas de taxa) e publica o app |

### O que a turma mostrou

- **O ground truth foi o centro do case.** Todos chegaram à POF e tiveram de definir o que conta como ocasião: pizza com refrigerante, pizza com guaraná ou a refeição inteira.
- **A ocasião é rara e noturna.** Com menos de 1% de positivos, a turma trocou acurácia por PR-AUC, lift e recall no topo do score.
- **O baseline é forte.** A regra "sexta a domingo à noite" explica boa parte do sinal, e as entregas mais cuidadosas mostram quanto o modelo ganha sobre ela, inclusive quando não ganha.

## Autoavaliação da turma

No formulário de entrega, cada participante deu uma nota de 1 a 5 para o quanto sabia dos conteúdos no início, o quanto sabe agora e a dificuldade do processo. Médias dos cinco:

| Pergunta | Média |
|---|---|
| Quanto sabia no início | 2,6 |
| Quanto sabe agora | 3,8 |
| Dificuldade do processo | 3,8 |

Quatro dos cinco disseram saber mais ao fim do case, e um manteve a mesma nota. A maior evolução foi de quem começou com nota 1 e terminou com 4.
