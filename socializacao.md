# Socialização — Entrega Final

## Roteiro

| | O que dizer | O nosso conteúdo |
| :-- | :-- | :-- |
| 1 | O problema, com a pessoa dentro dele | Pessoas iniciantes e curiosas sobre tecnologia costumam achar que integrar sistemas e consumir dados da internet por programação é algo inacessível. Sem um guia prático e livre de jargões, quem tenta dar os primeiros passos trava logo na configuração do ambiente, na proteção de chaves de acesso (`.env`) ou no entendimento de mensagens de erro. |
| 2 | O que é o produto e onde está no ar | Um roteiro prático passo a passo acompanhado de um script Python (`clima.py`) que ensina pessoas sem experiência prévia a consumir a API pública da OpenWeather para consultar o clima atual de Fortaleza no terminal. O projeto está publicado e aberto no GitHub: `https://github.com/evertonc-oliveira/ufc-extensao-api-openweather`. |
| 3 | Demonstração ao vivo, do ponto de vista de quem usa | Apresentação do `README.md` como guia do usuário final, configuração da chave no arquivo `.env` a partir do `.env.example`, instalação das dependências no terminal e execução de `python clima.py` para exibir a temperatura e a condição climática atual, além das mensagens amigáveis em caso de erro de chave ou conexão. |
| 4 | Quem de fora usou, e o que essa pessoa disse | Três convidados externos sem experiência prévia executaram o roteiro completo (2 presencialmente e 1 online via WhatsApp) e enviaram relatos positivos: Luiz disse que *"achou fácil e intuitivo"* e que *"mudou um pouco sua percepção"*; Ícaro destacou que *"a facilidade do tutorial ajudou muito a conseguir fazer funcionar"*; e Natan afirmou que achou *"simples e bem explicado"* e compreendeu melhor como APIs comunicam sistemas. |
| 5 | O que não deu certo, e o que aprendemos | **1) Clareza e padronização da documentação:** Tivemos dificuldade inicial para estruturar o `README.md` com uma linguagem totalmente acessível a iniciantes sem cair em jargões técnicos, além de manter a padronização contínua dos registros (`evidencias.csv` e `diario-de-bordo.md`). Aprendemos a revisar o tutorial sob a ótica de quem nunca programou e a atualizar os registros semanalmente para evitar retrabalho. **2) Agenda e divisão da equipe:** Enfrentamos dificuldade para conciliar horários entre os integrantes e os convidados externos (resultando em uma semana sem avanços) e assimetria na divisão das tarefas técnicas. Aprendemos que combinar testes presenciais com acompanhamento remoto estruturado viabiliza o alcance do público sem bloqueios de agenda. |
| 6 | O que fica no ar depois de 11/12, e com quem falar | O repositório completo (`README.md`, `clima.py`, `test_clima.py` e arquivos de licença aberta) permanece público e reutilizável no GitHub (`https://github.com/evertonc-oliveira/ufc-extensao-api-openweather`). Dúvidas, sugestões ou cópias para estudo podem ser encaminhadas pela aba *Issues* do repositório para a equipe (Everton, Raynnara e Jonathan). |

## Roteiro da demonstração

1. Abrir a página pública do repositório (`https://github.com/evertonc-oliveira/ufc-extensao-api-openweather`) e apresentar a estrutura do `README.md` (7 passos desde a instalação do Python e criação da conta gratuita na OpenWeather até a execução).
2. No terminal aberto na pasta do projeto, executar `copy .env.example .env` (Windows) ou `cp .env.example .env` (Linux), abrir o arquivo `.env` e mostrar onde o usuário cola sua chave (`OPENWEATHER_API_KEY=...`), seguido da instalação dos pacotes com `pip install requests python-dotenv`.
3. Executar `python clima.py` e exibir a saída limpa no terminal (`Local: Fortaleza`, `Temperatura`, `Condição` e os créditos da OpenWeather sob ODbL), demonstrando também como o programa orienta o usuário caso a chave esteja incorreta ou haja falha de conexão.

**Plano B para queda de rede:** Capturas de tela sequenciais da execução local e dos testes externos armazenadas na pasta `evidencias/` do repositório e execução offline da suíte de testes simulados (`python -m unittest test_clima.py`).

## Convites

| Quem convidamos (vínculo) | Como convidamos | Data | Confirmou? |
| :-- | :-- | :-- | :-- |
| Estudante externo sem experiência prévia (Convidado 1 — Luiz) | Mensagem direta via WhatsApp | 01/10/2026 | Sim (teste presencial realizado em 07/11) |
| Estudante externo sem experiência prévia (Convidado 2 — Ícaro) | Mensagem direta via WhatsApp | 01/10/2026 | Sim (teste presencial realizado em 21/11) |
| Estudante externo sem experiência prévia (Convidado 3 — Natan) | Mensagem direta via WhatsApp | 01/10/2026 | Sim (teste online realizado em 25/11) |

## Registro do público externo

| Nome ou vínculo | Como soube da ação | Contato, se autorizar |
| :-- | :-- | :-- |
| Sem participantes externos presentes na sessão de 04/12 (encontro realizado em formato de conversa coletiva com a turma) | — | — |

**Total de pessoas de fora presentes:** 0 na sessão de 04/12 (3 usuários externos alcançados ao longo do projeto, registrados em `evidencias.csv`).

## Depois da apresentação

- **A pergunta que não soubemos responder:** Não houve perguntas técnicas direcionadas à equipe, pois o encontro ocorreu em formato de conversa coletiva com a turma.
- **O que alguém de fora disse que não esperávamos ouvir:** Não houve participantes externos presentes na sessão de 04/12; na conversa coletiva com a turma, destacou-se a troca sobre os desafios reais de engajar público externo e manter a regularidade das entregas ao longo do semestre.
- **O que mudaríamos no produto por causa do que ouvimos hoje:** Nada de muito específico, o projeto seguiu bem durante o semestre, talvez detalhes mais técnicos mesmo.