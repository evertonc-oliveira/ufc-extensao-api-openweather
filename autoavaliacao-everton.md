# Autoavaliação — Everton Campos de Oliveira

- **Nome:** Everton Campos de Oliveira
- **Equipe e trilha:** Everton Campos de Oliveira, Raynnara e Jonathan — Trilha (B) curadoria e divulgação (roteiro prático com API pública)

## Parte 1 — O que você fez

**1. Qual era o seu papel declarado no plano? Ele mudou durante o semestre? Por quê?**

Meu papel declarado era o de responsável técnico pelo desenvolvimento do script em Python, estruturação do repositório no GitHub e organização da documentação do roteiro. Na prática, esse papel não mudou em essência, mas acabou se expandindo para cobrir lacunas de execução da equipe: assumi também a criação da suíte de testes unitários simulados (`test_clima.py`) às vésperas do Marco 2 e a consolidação contínua do `diario-de-bordo.md`, do `evidencias.csv` e dos documentos de entrega dos marcos para garantir que o cronograma fosse cumprido sem pendências.

**2. As três coisas mais substanciais que *você* produziu ou conduziu.** Para cada uma, aponte onde
ela está (arquivo, entrada de diário, mensagem, material publicado).

1. **Desenvolvimento da aplicação (`clima.py`) e dos testes automatizados (`test_clima.py`):** Implementação do código que consome a API pública da OpenWeather com tratamento de erros e criação dos testes unitários simulados (*mock*) para validação offline, registrados nos arquivos `clima.py` e `test_clima.py` do repositório e na entrada da **Semana de 13/11** do `diario-de-bordo.md`.
2. **Elaboração e padronização do guia prático e das licenças (`README.md`):** Redação do tutorial passo a passo voltado a usuários sem experiência prévia (do zero à execução no terminal com `.env`) e correção da separação das licenças abertas do projeto, registradas no `README.md`, `LICENSE`, `LICENSE-ROTEIRO`, `DATA_LICENSE.md` e na **Semana de 27/11** do `diario-de-bordo.md`.
3. **Execução do primeiro teste prático externo e consolidação dos registros de processo:** Aplicação presencial do roteiro com o convidado Luiz Deivson (07/11), coleta das evidências e manutenção semanal do `diario-de-bordo.md`, da tabela `evidencias.csv` e das fichas `marco-1.md`, `marco-2.md` e `marco-3.md`.

**3. Quanto tempo, aproximadamente, a ação consumiu por semana?** Compare com as 28 horas de
execução autônoma previstas.

Ao longo do semestre, a ação consumiu em média entre **2h e 2h30min por semana**, variando conforme o calendário de entregas — com picos de **3h a 4h** nas semanas de fechamento dos marcos e revisão documental (como registrado nas semanas de `13/11` e `27/11` do `diario-de-bordo.md`) e semanas de intervalo com **0h** (como a semana de `20/11`). No acumulado do semestre, a dedicação ficou próxima das **28 horas** de execução autônoma previstas no plano da disciplina.

## Parte 2 — O que aconteceu com a ação

**1. Retome os indicadores do plano.** Para cada um: o que a equipe planejou como bom, e o que de
fato obteve?

| Indicador | Planejado | Obtido |
| :-- | :-- | :-- |
| Convites enviados para teste do roteiro | 3 | 3 |
| Pessoas externas que executaram o roteiro | 3 | 3 |
| Feedbacks qualitativos coletados | 3 | 3 |
| Participantes externos presentes na sessão de socialização (04/12) | Ao menos 1 | 0 (encontro realizado em formato de roda de conversa interna com a turma, sem público externo presente) |

**2. Onde a diferença foi maior? Qual é a explicação — e ela é sobre a ação, sobre o público ou
sobre a equipe?**

A maior diferença ocorreu entre o ritmo semanal planejado para os testes (que previa aplicações distribuídas com antecedência) e a concentração das entregas na reta final, além da ausência de público externo na sessão de `04/12`. A explicação combina fatores da **equipe**, do **público** e da **dinâmica do encontro**: houve dificuldade para conciliar agendas acadêmicas e horários dos convidados externos (somada à baixa comunicação interna entre os marcos, que exigiu adaptar o último teste para o formato remoto via WhatsApp), e no dia `04/12` o professor conduziu a socialização como uma conversa coletiva interna com a turma, sem apresentações abertas ao público externo. Ainda assim, no escopo do produto, alcançamos 100% da meta planejada de 3 usuários externos.

**3. Alguém de fora usou o que vocês fizeram? Como vocês sabem disso?**

Sim. Três pessoas externas à turma e sem experiência prévia em programação executaram o roteiro completo de ponta a ponta: Luiz (presencialmente em 07/11), Ícaro (presencialmente em 21/11) e Natan (remotamente via WhatsApp em 25/11). Sabemos disso pelas evidências registradas na pasta `evidencias/` e tabuladas no `evidencias.csv`, que contêm capturas de tela reais do terminal de cada participante mostrando a configuração do arquivo `.env`, a instalação das dependências (`pip install`) e a saída final do `clima.py` com os dados meteorológicos de Fortaleza, acompanhadas dos prints com os relatos escritos de cada um.

**4. O que o público disse que vocês não esperavam ouvir?**

Esperávamos receber dúvidas técnicas sobre comandos de terminal, configuração de variáveis de ambiente ou erros de execução que exigissem reescrever trechos do tutorial. O que nos surpreendeu foi que **nenhum dos três participantes relatou bloqueios técnicos ou pediu ajustes**, e todos destacaram a **mudança de percepção sobre programação e APIs**: Luiz afirmou que *"achava que era mais complicado"* e que a experiência *"mudou um pouco minha percepção"*; Ícaro relatou que se sentiu *"feliz quando deu certo e mais informado"*; e Natan destacou que achava que era algo muito difícil, mas conseguiu entender na prática *"como as APIs facilitam a troca de informações entre aplicações"*.

## Parte 3 — O que aconteceu com você

**1. O que você não sabia fazer em agosto e sabe agora?**

Em agosto, eu não sabia estruturar um repositório público voltado à reprodutibilidade por usuários leigos (usando `.env.example` para proteger chaves de API sem quebrar a experiência de quem clona o projeto), escrever testes unitários simulados com *mock* em Python (`unittest.mock` em `test_clima.py`) para validar cenários de erro HTTP sem depender de conexão real, nem separar formalmente licenças distintas dentro de um mesmo projeto (código sob MIT, roteiro sob CC BY 4.0 e dados sob CC BY-SA 4.0 / ODbL).

**2. Qual foi o erro que custou mais tempo? O que você faria diferente?**

O erro que custou mais tempo foi não ter estabelecido um padrão rígido de entregas semanais e de documentação logo após o Marco 1. Por deixar a revisão das licenças no `README.md`, a padronização do `evidencias.csv` e a cobrança interna da divisão de tarefas para perto das datas dos marcos, acabei precisando absorver de última hora a criação do `test_clima.py` na semana de `13/11` (4h concentradas) e refazer ajustes documentais após o Marco 2. Se fizesse diferente, criaria um checklist de definição de pronto (*Definition of Done*) na primeira semana, exigindo commits semanais pequenos de cada integrante e validando a estrutura do CSV e das licenças antes mesmo do primeiro teste externo.

**3. O que faltou — de tempo, de acesso, de ferramenta, de orientação — para a ação sair melhor?**

Em termos de ferramentas e acesso técnico (Python, GitHub, plano gratuito da OpenWeather), não faltou nenhum recurso. O que faltou foi maior disponibilidade de horários em comum entre os integrantes da equipe e os convidados externos para realizar mais sessões presenciais e ampliar a amostra além dos 3 usuários planejados, além de uma rotina mais frequente de comunicação interna da equipe entre os marcos.

**4. Alguma coisa nesta disciplina mudou o que você pensa sobre o que dado público é, ou sobre para
quem você programa?**

Sim. Antes da disciplina, eu via uma API pública apenas como uma fonte técnica de dados para alimentar uma aplicação; ao acompanhar pessoas de fora da computação executando o roteiro e entendendo como sistemas se comunicam, percebi que **um dado aberto só cumpre seu papel público quando existe uma mediação acessível entre a interface técnica e o usuário comum**. Isso também mudou minha forma de documentar código: programar para quem está fora da área exige substituir termos técnicos presumidos por instruções explícitas, exemplos reais de saída e mensagens de erro que orientem o próximo passo.

## Parte 4 — A equipe

**1. Como o trabalho se distribuiu, honestamente?**

O trabalho se dividiu mais por frentes de atuação do que de forma uniforme semana a semana, conforme registrado no `diario-de-bordo.md`. Eu (Everton) fiquei à frente da parte técnica e da consolidação contínua da documentação — desenvolvendo o `clima.py` e o `test_clima.py`, redigindo e revisando o `README.md`, conduzindo o primeiro teste presencial (Luiz) e mantendo atualizados o `diario-de-bordo.md`, o `evidencias.csv` e as entregas dos marcos. Já Raynnara e Jonathan tiveram uma participação mais pontual ao longo do semestre, concentrando suas contribuições na etapa de validação com o público externo para o fechamento do Marco 3: Raynnara aplicou o teste presencial com Ícaro (`21/11`) e realizou o upload das evidências, enquanto Jonathan conduziu o teste online com Natan (`25/11`) e registrou os arquivos no repositório.

**2. O que cada integrante fez que você não teria feito sozinho?**

- **Raynnara** mobilizou e acompanhou presencialmente o convidado Ícaro (`21/11`), viabilizando a validação do roteiro com alguém do seu círculo de contato fora da minha rede próxima e garantindo os prints e o relato qualitativo dessa aplicação.
- **Jonathan** contatou e conduziu o teste remoto com o convidado Natan (`25/11`), permitindo fechar 100% da meta de participantes externos em um momento em que minha agenda estava voltada à consolidação da documentação e às entregas finais.

**3. Houve momento em que a equipe travou? Como saiu?**

Sim, em dois momentos: primeiro, no fechamento do Marco 2 (semana de `13/11`), quando a falta de comunicação interna deixou pendente a criação dos testes simulados (`mock`) e a aplicação com novos convidados; destravamos esse ponto quando assumi a implementação do `test_clima.py` para não comprometer a entrega. Segundo, na semana de `20/11`, quando a dificuldade de conciliar agendas deixou o projeto sem avanços técnicos (`0h`); saímos desse impasse na semana seguinte dividindo objetivamente os dois convidados restantes entre Raynnara (teste presencial com Ícaro) e Jonathan (teste online via WhatsApp com Natan), o que permitiu concluir os 3 testes antes de `27/11`.