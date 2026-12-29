# Manual de Uso do NexGrade

_Passo a passo das telas do sistema — mesma base consultada pelo Assistente de IA (atualizado em 09/11/2026)._

## Sumário

1. Primeiros passos — montar uma escola nova
2. Visão Geral (painel inicial)
3. Calendário e Turnos (calendário letivo e horários das aulas)
4. Cursos e Disciplinas (catálogo SEED-PR, cursos, matrizes e disciplinas)
5. Professores (cadastro, edição, carga horária e portal)
6. Turmas (cadastro, professores por disciplina, co-docência, trio e assíncronas)
7. Disponibilidade, hora-atividade (HA) e aulas fixas
8. Salas e espaços
9. Regras de Distribuição (limites usados na geração)
10. Gerar a grade horária (Turma, Turno parcial, Turno inteiro, Modo Experimental e promover)
11. Grade oficial e Conflitos (ver, filtrar, aula manual, HA e bloqueios pela grade)
12. Reservas de salas e espaços
13. Licenças e afastamentos
14. Comunicados
15. Presença dos professores
16. Modo rascunho (testar mudanças sem mexer na escola)
17. Importar planilhas (CSV)
18. Imprimir Grade (PDFs da grade)
19. Onde ficam os relatórios (Relatórios Pedagógicos e planilha da grade)
20. Gravar a grade no RCO (arquivo XML)
21. Arquivo do RCO (enviar à equipe NexGrade o cadastro oficial da escola)
22. Códigos do RCO (SERE das turmas e Código Externo das disciplinas)
23. Escola (dados, configurações, conformidade SEED-PR e assinatura)
24. Usuários e cargos (quem acessa o sistema)
25. Entrar no sistema, trocar de escola e sair
26. Virada do ano letivo (preparar a escola para o ano seguinte)
27. Histórico de alterações (auditoria)
28. Minha Agenda (portal do professor)
29. Assistente de IA (o que ele faz)

---

## 1. Primeiros passos — montar uma escola nova

Ordem recomendada (é a mesma ordem do menu: "1. Cadastro da escola" e depois "2. Grade de Horário"):
1. Escola → aba Dados da Escola: confira nome, CNPJ, INEP, NRE e turnos ofertados.
2. Calendário e Turnos → aba Esquema de aulas por turno: configure os horários das aulas de cada turno, inclusive o Integral se a escola tiver turma de período integral (sem isso a Disponibilidade e a geração não funcionam para aquele turno). Na aba Calendário letivo, confira o calendário (escola nova já vem com o oficial SEED-PR; se estiver vazio, clique em "Usar o calendário oficial SEED-PR").
3. Cursos e Disciplinas → aba Catálogo SEED-PR: importe o catálogo oficial e marque os cursos que a escola oferece. Confira as disciplinas na aba Disciplinas.
4. Professores: cadastre cada professor com as disciplinas que ele pode lecionar (ou use Configurações → Importar planilhas).
5. Turmas: crie as turmas escolhendo curso e série/matriz; depois, na edição da turma, escolha o professor de cada disciplina.
6. Disponibilidade: marque bloqueios e hora-atividade (HA) de cada professor, por turno.
7. Salas (menu Gestor de reservas → Salas): cadastre os espaços (salas, laboratórios, quadra).
8. Gerar Grade (tela Horário) → Modo Experimental: gere a grade (botão Turno inteiro), compare com "Simular promoção" e clique em "Promover para oficial".
9. Usuários: libere o acesso da direção, coordenação, secretaria e gestor de reservas. Professores não precisam: entram com o e-mail do cadastro em Professores.
10. Cursos e Disciplinas → aba Códigos do RCO, e 3. RCO → Arquivo do RCO: confira os códigos SERE das turmas e os Códigos Externos das disciplinas; se a equipe NexGrade pedir, envie o arquivo da Grade de Horário do RCO.
11. 3. RCO → Exportar para o RCO: grave a grade no RCO (veja o assunto "rco").

## 2. Visão Geral (painel inicial)

Menu Visão Geral. Mostra os totais da escola: Professores, Turmas, Disciplinas, Salas, Aulas Distribuídas, Turmas sem Horário, Conflitos Detectados, Licenças Ativas e Comunicados Não Lidos.
- O bloco "Atenção necessária" destaca o que precisa de ação (ex.: turmas sem horário, conflitos).
- O botão "Ver Grade Horária" leva para Horário → Grade.

## 3. Calendário e Turnos (calendário letivo e horários das aulas)

Menu Calendário e Turnos. Tem duas abas:

ABA CALENDÁRIO LETIVO
- Mostra feriados, recessos, pontos facultativos, dias de estudo e planejamento, início/fim do ano letivo e dos trimestres oficiais SEED-PR, com o total de dias letivos.
- Use as setas para trocar de mês. Cores: cada trimestre tem um tom (1º azul, 2º verde, 3º lilás), as semanas alternam entre tom claro e um pouco mais forte, feriado fica rosa, recesso âmbar e fim de semana cinza. As datas aparecem também na Minha Agenda dos professores.
- Se o ano ainda não tem calendário, aparece o botão "Usar o calendário oficial SEED-PR": um clique grava os 3 trimestres (201 dias letivos em 2026) e os feriados nacionais. Escola nova já começa com ele.
- Direção, coordenação e secretaria podem ajustar: "Editar trimestres" (datas e dias letivos), "Adicionar data" ou clicar num dia (recesso, feriado municipal, ponto facultativo, reposição) e o lápis/lixeira de cada data. "Restaurar oficial SEED-PR" volta ao calendário oficial e apaga os ajustes.
- Sem trimestres cadastrados, a aba Conflitos mostra "turma sem calendário" em todas as turmas.
- Gestor de reservas e professor só consultam.

ABA ESQUEMA DE AULAS POR TURNO (é aqui que se define o horário de cada aula)
1. Escolha o turno (matutino, vespertino ou noturno). No matutino, escolha também o nível: Fundamental (6º–9º ano) ou Médio/Técnico (1ª–3ª série), porque podem ter quantidades de aulas diferentes.
2. Preencha: Horário de início, Quantidade de aulas, Duração de cada aula (min), Intervalo após a aula nº e Duração do intervalo (min).
3. Clique em Continuar e confira a Pré-visualização dos horários.
4. Clique em "Salvar esquema". Repita para cada turno/nível.

TURNO INTEGRAL (turma de manhã e tarde, ex.: Formação de Docentes)
- Botão "Integral" na mesma aba. O NexGrade sugere as aulas juntando a manhã (Médio/Técnico) e a tarde; ajuste aula por aula para ficar IGUAL ao RCO da escola (por exemplo, em algumas escolas a 9ª aula começa às 15:00, não às 14:45, porque o intervalo da tarde do integral é depois da 2ª aula) e clique em Salvar.
- Cada aula do integral fica ligada à aula da manhã ou da tarde que acontece no mesmo horário: o professor da turma integral não pode estar em outra turma nesse horário, e a disponibilidade dele continua sendo a da manhã/tarde (não precisa cadastrar nada novo).
Observação: aulas fixas não ficam mais aqui — ficam na Disponibilidade de cada professor (botão "Modo fixar aula").

## 4. Cursos e Disciplinas (catálogo SEED-PR, cursos, matrizes e disciplinas)

Menu Cursos e Disciplinas. Tem quatro abas: Cursos e Matriz Curricular, Disciplinas, Catálogo SEED-PR e Códigos do RCO (assunto "codigos_rco").

ABA CATÁLOGO SEED-PR
1. A lista mostra todos os cursos do catálogo oficial (Fundamental, Médio e Técnicos). Use "Buscar curso..." e os filtros de nível.
2. Marque os cursos que a escola oferece. Ao marcar, entram só aquele curso, as matrizes das séries e as disciplinas dele — o menu de disciplinas não fica lotado com o catálogo inteiro.
3. Desmarcar tira o curso da aba Cursos e da criação de turmas, sem apagar nada; marcar de novo religa. Use "Só ofertados" para ver só o que a escola tem.

ABA CURSOS E MATRIZ CURRICULAR
- Clique num curso para expandir e ver as matrizes por série/ano.
- "Novo Curso": informe Nível, Eixo tecnológico, Forma de oferta e, se tiver, o Código do curso. Depois de criado, expanda o curso para adicionar matrizes.
- "Nova matriz (série/ano)" cria a matriz de uma série. "Aplicar modelo oficial SEED-PR" preenche a matriz inteira com as disciplinas e cargas oficiais (disciplinas que não existem são criadas sozinhas). Em cursos técnicos, se o sistema não casar o curso sozinho, escolha o modelo oficial na lista.
- Dentro da matriz: "Adicionar disciplina" (Categoria, Disciplina, Carga), "Código SERE (opcional)" e "Copiar esta grade para outras turmas" / "Aplicar esta matriz às turmas" para atualizar turmas já criadas.

ABA DISCIPLINAS
- Por padrão mostra só as disciplinas em uso pela escola; marque "Mostrar catálogo completo" para ver todas.
- "Adicionar do Catálogo" traz disciplinas oficiais (SEED-PR/SAE) já com nome e código corretos.
- "Nova Disciplina": Nome, Sigla (usada nos PDFs compactos), Aulas por Semana, Cor no Horário, Categoria curricular fixa (opcional), Código SAE (opcional) e Sala exigida (ex.: Laboratório de Informática, Quadra).
- Os nomes seguem o padrão automático: inicial maiúscula em cada palavra e números romanos (I, II, III).
- Remover uma disciplina tira ela de todas as turmas e professores.

## 5. Professores (cadastro, edição, carga horária e portal)

CADASTRAR
1. Menu Professores → "Novo Professor".
2. Preencha Nome Completo e Email (obrigatório — é o e-mail que o professor usa para entrar na Minha Agenda). Telefone é opcional. O e-mail cadastrado já libera o acesso do professor à Minha Agenda, sem convite: basta ele criar a conta com esse mesmo e-mail no endereço do sistema.
3. Em Disciplinas, marque todas que ele pode lecionar (isso diz em quais disciplinas ele é habilitado; a ligação com as turmas é feita em Turmas).
4. Clique em "Salvar Professor(a)".
Muitos professores de uma vez: use Configurações → Importar planilhas (tipo Professores).

EDITAR / CONSULTAR (clique no professor na lista)
- Status do Professor: professores inativos não recebem aulas no horário automático.
- Carga Horária: total semanal, por turno, HA obrigatória x necessária (institucional), HA* (contraturno) e distribuição por dia.
- "Gerenciar disponibilidade": abre a Disponibilidade já com esse professor.
- "Corrigir Conflitos (recomendado)": depois de mudar a disponibilidade, move só as aulas dele que ficaram em conflito, sem refazer a turma inteira. Mostra o que foi movido e o que precisa de ajuste manual.
- "Regenerar Horário (prévia)": gera uma prévia só das turmas desse professor; ela fica em Horário → Modo Experimental até alguém promover.

LISTA
- Busca por nome, filtro por disciplina e visualização em grade ou lista.
- O ícone "Convidar para o portal do professor" confirma que o acesso está liberado e mostra o endereço e o e-mail que o professor deve usar (não envia e-mail; avise o professor por WhatsApp ou pessoalmente).
- Remover professor tira o cadastro (confirmação obrigatória).

## 6. Turmas (cadastro, professores por disciplina, co-docência, trio e assíncronas)

CRIAR TURMA
1. Menu Turmas → "Nova Turma".
2. Em "Curso e Matriz Curricular (recomendado)": escolha Nível, Curso e Série/Matriz — as disciplinas e cargas da matriz entram automaticamente. (Sem matriz, marque as disciplinas à mão em "Disciplinas da Turma (manual)".)
3. Informe Nome da Turma (ex.: 1º Ano A), Turno e Ano Letivo e salve. Turno "Integral (manhã e tarde)" é para turma de período integral; antes, salve o esquema Integral em Calendário e Turnos.
4. Código da turma no SERE (para o RCO) e Código SERE da parte IF (só 3º ano com duas turmas no RCO): também dá para preencher depois, em Cursos e Disciplinas → aba Códigos do RCO.

DEFINIR OS PROFESSORES (abrir a turma para editar)
- Na seção "Professores, co-docência e trio", escolha o professor de cada disciplina. A lista mostra só os "Habilitados nesta disciplina"; "Mostrar também os não habilitados…" (no fim da lista) abre os outros. Tudo grava na hora.
- Com a grade pronta, trocar o professor aqui passa as aulas da disciplina nessa turma para o novo professor (o sistema guarda uma cópia da grade antes). Se o novo já tiver aula em outra turma nesses horários, o sistema avisa e as aulas ficam com o anterior até alguém mudar esses horários; bloqueio ou HA do novo é só aviso. Para testar antes, use o Modo rascunho.
- Co-docência (dois professores dando a mesma aula juntos): botão "+ co-docência" na disciplina.
- Trio (3 disciplinas, cada uma com seu professor, sempre no mesmo dia e horário): "+ Criar trio" e marque as 3 disciplinas. Elas precisam ter a mesma carga semanal e já ter professor definido. Para desfazer, use "desfazer" no trio.
- Assíncronas/sem.: quantas aulas semanais da disciplina são assíncronas (a aula assíncrona ocupa o professor, não a turma).

LISTA DE TURMAS
- Botões Todos / Manhã / Tarde / Noite / Integral ao lado da busca: mostram só as turmas daquele período (o sistema lembra a escolha). "Sem professor" mostra as turmas com disciplina sem professor.
- Com o Modo rascunho ligado, trocar o professor da disciplina grava só no rascunho (aparece a marca "no rascunho"); co-docência, trio e aulas assíncronas ainda mudam a escola direto (assunto "rascunho").

HORÁRIO DA TURMA
- Na lista, o botão "Horário" abre a grade da turma, com "Professores por Disciplina", aplicação de matriz e o botão "Gerar grade" (gera uma prévia no Modo Experimental; a grade oficial só muda depois de promover).
- Remover turma apaga também todo o horário dela.

## 7. Disponibilidade, hora-atividade (HA) e aulas fixas

Menu Disponibilidade (ou, no cadastro do professor, "Gerenciar disponibilidade").
1. Escolha o professor (dá para buscar pelo nome) e a aba do turno (Matutino, Vespertino, Noturno). Para achar mais rápido, escolha antes a turma ("Todas as turmas" ou uma turma): a lista mostra só os professores dela.
2. Clique nas células da grade. Cada clique muda o estado: Disponível (verde) → Bloqueado (vermelho) → Hora-Atividade obrigatória (amarelo) → HA fixa (o motor não move) → volta para Disponível.
3. Clique em "Salvar" (ou "Desfazer" para descartar). Repita para cada turno em que o professor trabalha.
- O livrinho no canto da célula mostra onde o professor já tem aula, com o nome da disciplina e a turma embaixo.
- Se o horário já tem aula real e você bloqueia, o sistema avisa que isso vai gerar conflito "professor indisponível".
- Com o Modo rascunho ligado, o que você salvar aqui fica só no rascunho (horários com contorno roxo); a disponibilidade da escola só muda ao aplicar o rascunho (assunto "rascunho").
- Se aparecer "Nenhum esquema de horário configurado para o turno", configure antes em Calendário e Turnos → Esquema de aulas por turno.
- HA* = hora-atividade em contraturno (num turno em que o professor não tem aula) ou referente a aulas de outro turno (ex.: HA das aulas da tarde cumprida de manhã). Aparece assim na Grade, na Minha Agenda, no perfil e nos PDFs.
- Quantidade de HA: a tabela oficial da SEED-PR é consultada com as aulas de CADA turno, e não com o total da escola. Ex.: 14 aulas de manhã (4 HA) + 8 à tarde (2 HA) = 6 HA.

PELA GRADE DO PROFESSOR (atalho para trocas do dia a dia)
Em Horário → Grade, filtre um professor e clique num horário vazio ou numa HA: abre um menu com Marcar HA, Tirar HA, Bloquear horário e Liberar horário. Grava na mesma Disponibilidade. HA fixa e abono do probatório (com cadeado 🔒) só mudam aqui na tela Disponibilidade.

FIXAR UMA AULA (a geração mantém a aula naquele horário)
1. Ligue "Modo fixar aula".
2. Clique na célula, escolha a turma e a disciplina e confirme.
3. Para soltar, clique de novo na célula com o modo ligado (ou use o botão de soltar na lista de aulas fixas).

Depois de mudar a disponibilidade de alguém com grade pronta, use Professores → (professor) → "Corrigir Conflitos (recomendado)".

## 8. Salas e espaços

Menu Gestor de reservas → Salas → "Nova Sala". Direção, coordenação, secretaria e o gestor de reservas cadastram e editam.
1. Informe Nome da Sala (ex.: Sala 12) e Capacidade.
2. Em Tipo, escolha: Sala de aula, Laboratório, Laboratório de Informática, Quadra poliesportiva, Auditório, Biblioteca, Sala de arte — ou "Outro tipo (digitar)..." (ex.: Sala Maker, Ateliê).
3. Salve. Para editar ou remover, use os botões da sala na lista.
Os espaços cadastrados aqui são os que aparecem em Reservas.

## 9. Regras de Distribuição (limites usados na geração)

Menu 1. Cadastro da escola → Regras de Distribuição — mostra como o gerador aplica cada regra, em camadas.
- "Máximo de aulas geminadas (padrão da rede)": 3, igual em todas as escolas (regra travada, a escola não altera). Vale para toda disciplina/turma sem limite próprio.
- Por turma/disciplina: defina o "máx. geminadas/dia" de cada disciplina.
- Por professor: "Adicionar regra" → Professor, Turma (opcional — vazio vale para qualquer turma) e Máx./dia.
- Trio, co-docência e aulas assíncronas não ficam aqui: configure em Turmas → editar a turma.
- Os parâmetros da Resolução GS/SEED 6.133/2026 (regência, HA, tetos por turno) aparecem em Escola → Configurações → Conformidade SEED-PR, só para consulta: são regras da rede, iguais em todas as escolas.

## 10. Gerar a grade horária (Turma, Turno parcial, Turno inteiro, Modo Experimental e promover)

A grade é gerada no menu Gerar Grade (tela Horário) → aba Modo Experimental. Toda geração vira um EXPERIMENTO: nada muda na grade oficial até você clicar em "Promover para oficial".
Para TESTAR MUDANÇAS numa grade pronta (trocar professor, mudar disponibilidade, trocar aulas de lugar), use o Modo rascunho (assunto "rascunho"): com ele ligado, as janelas de geração já vêm com o nome do rascunho e o motor usa a disponibilidade e os professores dele.

QUAL BOTÃO USAR (Turma, Turno parcial ou Turno inteiro)
O NexGrade recalcula só as turmas escolhidas. As aulas das outras turmas ficam paradas e contam como horário ocupado para os professores delas (ninguém fica em dois lugares). Ao promover, só as turmas do experimento são trocadas.
- Turma: corrige 1 ou poucas turmas sem mexer nas outras. Use quando abriu uma turma nova, mudou o professor ou a carga de uma disciplina, ou uma turma ficou com aula vaga ou conflito.
- Turno parcial: refaz um grupo de turmas do mesmo turno. Use quando a mudança atinge várias turmas (ex.: todos os 6º anos, porque o professor que circula entre eles mudou; só o Fundamental da manhã) ou para dividir um turno muito grande que demora a gerar.
- Turno inteiro: reorganiza o turno todo. Use no início do ano ou numa reorganização grande. É o que dá menos janelas, mas é o que mais muda a vida de alunos e professores.
- Regra prática: quanto menor a parte gerada, menos coisa muda e menos o sistema consegue melhorar. No meio do ano (grade já no RCO e passada às famílias), prefira Turma ou Turno parcial; o Turno inteiro fica para o planejamento do ano.

PASSO A PASSO
1. Clique em Turma, Turno parcial ou Turno inteiro.
2. À esquerda: nome do experimento (já vem preenchido, ex.: Grade-vespertino-2026-10-16-14h10), o turno ou as turmas e, no turno inteiro, o "Tempo limite (segundos)" (padrão 120; turnos grandes podem precisar de 300 a 600).
3. À direita, no turno inteiro: o aviso de hora-atividade DO TURNO ESCOLHIDO. Em cinza ("parte da HA em outro turno (HA*) -- sem problema"): a HA que não cabe no turno vai para o outro turno. Em vermelho ("com HA faltando"): o professor não tem horário disponível em nenhum turno; resolve liberando horários na Disponibilidade.
4. Clique em "Gerar grade". O andamento aparece à direita: lendo dados, ligando o servidor de cálculo (se estava desligado, leva 1 a 2 minutos), calculando (com as janelas da melhor grade encontrada caindo ao vivo) e salvando.
5. Durante o cálculo:
   - "Parar e usar a melhor até agora": interrompe e salva a melhor grade encontrada até ali (fica disponível depois da primeira grade encontrada).
   - "Cancelar sem salvar": interrompe e não salva nada.
6. Se a página recarregar no meio, a geração continua de onde parou.
- "Melhorar grade oficial" (turno inteiro): parte da grade oficial e tenta reduzir janelas trocando aulas de lugar. O resultado também vira um experimento. Com o nome do rascunho da escola, o Melhorar parte da grade do RASCUNHO (com as trocas de aula e de professor feitas nele).

CONFERIR E PROMOVER
- Em cada experimento: veja a grade por turma, baixe "PDF por turma" ou "PDF por professor".
- "Simular promoção": sem gravar nada, compara as janelas dos professores (aula + HA + atividade fora de sala) de como a grade ficaria depois de promover com a oficial como está hoje, e diz se vale promover. Mostra também quais aulas mudam de lugar (professor, turma, disciplina, de onde sai e para onde vai) e a HA que muda de cada professor. Use sempre antes de promover.
- "Promover para oficial" substitui o horário das turmas do experimento (pede confirmação) e recalcula a HA desses professores. HA fixa e probatório (🔒) ficam onde estão. A HA manual (marcada na tela) é mantida, mas pode mudar de lugar para fechar uma janela; para travar uma HA, use HA fixa na Disponibilidade.
- Apague os experimentos que não for usar.

REGRAS DA HORA-ATIVIDADE AO PROMOVER
- Quantidade pela tabela SEED-PR com as aulas de cada turno.
- No máximo 3 HA por dia em cada turno (4 só como exceção, quando não há outra saída); até 2 seguidas, a não ser que seja a única opção do turno.
- HA de aula do diurno nunca vai para a noite. O que não couber aparece em Conflitos como HA insuficiente.

OUTROS CAMINHOS
- Turmas → botão Horário da turma → "Gerar grade" (uma turma, vai para o Modo Experimental).
- Professores → (professor) → "Regenerar Horário (prévia)" (só as turmas daquele professor).
- "Mostrar gerador simples (emergência)": só se a geração normal estiver fora do ar. Ele NÃO respeita aulas fixas, HA fixa, trio, aulas assíncronas nem a reserva de HA, e o "Gerar Grade (simples)" da aba Grade substitui a grade OFICIAL da turma direto.

O Assistente de IA não gera grade — ele só explica o caminho.

## 11. Grade oficial e Conflitos (ver, filtrar, aula manual, HA e bloqueios pela grade)

Menu Gerar Grade (tela Horário) → aba Grade. A pedagogia abre a mesma tela em Consulta → Horário e o gestor de reservas em Consultar grade.
- Filtre por Turno (Matutino, Vespertino, Noturno ou Integral), por Turma ou por Professor (botão "Limpar" volta ao início). Selecione uma turma, um professor ou um turno para ver a grade.
- Turma integral: a grade mostra todas as aulas do esquema Integral (ex.: 11), com a hora de cada linha, mesmo vazias.
- Na grade do PROFESSOR, a aula da turma integral aparece no turno real (manhã ou tarde) e na linha correspondente; por isso a hora pode diferir um pouco da grade da turma (ex.: 15:00 no integral = 3ª aula da tarde, 14:45).
- Trio: a célula mostra a disciplina do professor presencial da semana, os 3 professores e o selo "PRESENCIAL"; clicando aparecem as 3 disciplinas.
- Professor com aula ou HA em mais de um turno, com o filtro em "Todos os turnos": aparece um quadro por turno, lado a lado, com o horário de cada aula e o total de aulas e HA do turno. Para ver só um, escolha o turno no filtro.
- Na grade do professor: Livre (contorno verde) = horário disponível sem aula nem HA; Indisp. (cinza) = bloqueio do professor; "indisp." embaixo do dia = turno inteiro bloqueado naquele dia; HA/HA* em amarelo; atividades fora de sala (FORM, COORD...) em cinza com o nome.
- Trocar HA ou bloqueio pela grade do professor: clique num Livre, Indisp. ou HA e escolha Marcar HA, Tirar HA, Bloquear horário ou Liberar horário. Para mudar uma HA de lugar: "Tirar HA" na antiga e "Marcar HA" na nova. Grava na Disponibilidade (HA marcada aqui é HA manual: a promoção mantém, mas pode mudá-la de lugar para fechar janela; para travar, use HA fixa). HA fixa e probatório (🔒) só na tela Disponibilidade.
- Clique numa aula para ver os detalhes, editar ou excluir (a exclusão pede confirmação e não pode ser desfeita).
- "Adicionar aula manual": escolha Turma, Disciplina, Dia da semana, Número da aula e Professor (titular). Para co-docência, ligue "Aula com dois professores" e escolha o Professor de apoio. Grava direto na grade oficial; se já houver aula naquele horário para a turma, a inclusão é bloqueada.
  - Disciplina tem busca (digite parte do nome); as da turma aparecem primeiro, com o professor do vínculo. Disciplina cadastrada duas vezes aparece uma vez só; mesmo nome com código diferente mostra o SAE ao lado.
  - Depois de escolher a disciplina, o Professor mostra só os aptos (vínculo da turma ou habilitados na disciplina em Professores). "Mostrar todos" libera a lista inteira; sem nenhum apto, a lista vem completa com um aviso.
  - Aceita até a 12ª aula (turma integral).
- Com uma turma selecionada, também dá para clicar numa célula vazia para adicionar aula ali.
- Gestor de reservas vê a grade em modo consulta (sem alterar).

Aba Conflitos:
- Quadros Total, Críticos, Alta prioridade, Média e Baixa: clique num quadro para ver só aqueles conflitos; clique de novo (ou em Total) para ver todos.
- Botões por tipo (ex.: "HA Insuficiente (3)", "Janelas Excessivas (1)"): mostram só aquele tipo; dá para combinar com a gravidade.
- Cada conflito tem "Ver sugestões" e "Ver disponibilidade" (leva ao professor). "Reanalisar" recalcula.
- Para conflito de professor indisponível, o caminho mais seguro é Professores → (professor) → "Corrigir Conflitos (recomendado)".

## 12. Reservas de salas e espaços

Menu Reservas (agenda do dia, com "Hoje" e navegação por data). Cartões: Reservas do dia, Confirmadas, Pendentes e Salas ocupadas.

NOVA RESERVA
1. Clique em "Nova reserva".
2. Preencha: Data da reserva (segunda a sexta), Aula/horário, Espaço compartilhado, Professor responsável, Objetivo da reserva e Observações (opcional).
3. Salve. O NexGrade verifica se o espaço está livre e o limite semanal do professor antes de registrar. Se houver conflito de espaço ou limite, a reserva não é registrada.

PENDENTES
- Quando um espaço tem mais de uma solicitação na mesma aula, resolva antes de confirmar. Use "Confirmar" na reserva escolhida. Também dá para editar ou excluir (com confirmação).

REGRAS POR PROFESSOR (botão "Regras por professor" — só direção/coordenação)
- Limite semanal de reservas e Prioridade na fila (1 a 5; a 5 é atendida antes quando o mesmo espaço é disputado).
- O contador considera reservas pendentes e confirmadas da semana atual. O limite vale para todos, inclusive prioridade máxima.

QUEM FAZ O QUÊ
- Gestor de reservas: cria, confirma e exclui reservas e cadastra/edita as salas; não altera as regras por professor nem a grade.
- Professor: pede reserva pela Minha Agenda ("Nova reserva"), vendo as aulas livres do espaço na data.
- Relatório: na própria tela Reservas, botão de relatório (PDF ou Excel, por professor, incluindo canceladas).
- PDF da semana (no quadro "Reservas da semana", botão "PDF da semana"): "Quadro da semana" = reservas e espaços livres por aula; "Por espaço" = um quadro por espaço e por equipamento reservado (laboratório, chromebooks...), com a turma, a disciplina e o professor em cada aula, em paisagem, para afixar na porta. Reserva aguardando confirmação sai em amarelo com "(aguard.)". Escolha o período (manhã, tarde ou noite).

## 13. Licenças e afastamentos

Menu Licenças → "Nova Licença".
1. Escolha o Professor, o Tipo (Afastamento, Férias, Capacitação ou Outro), a Data de início e a Data de fim.
2. Se houver, escolha o Substituto. Salve.
- Não se registra o motivo (por exemplo, de saúde): a licença guarda só o período e o substituto (LGPD).
- A lista tem busca por nome do professor; o botão de remover pede confirmação.
- Licenças ativas aparecem contadas na Visão Geral.
- Para achar quem pode cobrir as aulas, pergunte ao Assistente "quem está livre na Xª aula de [dia] [turno]?".

## 14. Comunicados

Menu Comunicados → "Novo Comunicado".
1. Informe Título (ex.: Reunião de pais) e Mensagem.
2. Envie. O comunicado aparece na lista (com busca por título) e conta em "Comunicados Não Lidos" na Visão Geral.
- Para apagar, use o botão de remover (pede confirmação).

## 15. Presença dos professores

Menu Pedagogia → Presença dos professores. Funciona também no celular (o menu abre pelo botão ☰ no topo).
1. Escolha o Dia e o turno (Manhã, Tarde ou Noite). Aparecem as aulas da grade oficial daquele dia, um cartão por professor, com horário, turma e sala. Aparecem também as aulas assíncronas (etiqueta "Assíncrona", com o nome da disciplina), a hora-atividade (etiqueta HA ou HA*) e, na Híbrida (trio), se o professor está "presencial" ou no "suporte" naquela semana.
2. Em cada aula toque em P (presente), F (falta), A (atraso) ou S (substituído). Na HA não há S. Tocar de novo desmarca. Em S, escolha quem deu a aula (ou "Outra pessoa" e digite o nome).
3. Observação: é uma por professor no dia (balão no cabeçalho do cartão), ex.: atestado, saiu mais cedo.
4. "Restantes = Presente" marca como presente todas as aulas que ainda estão em branco.
5. Clique em Salvar (barra embaixo). Dá para voltar e corrigir depois, a qualquer momento.
- PDF e Excel do dia: botões no topo da lista (salve antes). O PDF sai com Professor, Aula, Turma e Observação (o que foi marcado vai escrito na observação). A caixa "Assíncronas no relatório" decide se as aulas assíncronas entram.
- Relatório por período (botão no topo): escolha De/Até e o tipo, em PDF ou Excel:
  - Geral: uma linha por professor (presente, falta, atraso, substituído, quantas deu no lugar de outro, % de presença), o TOTAL e a lista das ocorrências.
  - Individual: aula a aula de um professor ou de todos (um bloco por professor), com a observação do dia.
  - Total: os números da escola no período e "Quem faltou no período" (professor, dias e aulas).
  - Assíncronas: agenda das aulas assíncronas dia a dia com o professor responsável (na Híbrida, o presencial da semana).
- Faltas do mês por professor (PDF ou Excel) continua em Relatórios Pedagógicos → Faltas do mês.
- Quem usa: direção, coordenação, secretaria e o cargo Pedagogia. O professor não vê essas telas.

## 16. Modo rascunho (testar mudanças sem mexer na escola)

O rascunho serve para testar mudanças (professor, disponibilidade e aulas) sem mexer na escola. Você usa as telas de sempre; nada vale até o "Promover para oficial". (O antigo botão "Aplicar na escola" saiu da faixa roxa em 09/11/2026: o caminho agora é só o Promover.)
COMEÇAR
1. Em Gerar Grade (tela Horário), Disponibilidade ou Turmas, no quadro roxo do alto da tela ("Quer testar uma mudança sem mexer na escola?"), clique em "Começar rascunho". Escolha o que entra no rascunho: "Só a Manhã", "Só a Tarde", "Só a Noite", "Só o Integral", "Só as turmas que eu escolher" ou "A escola toda". Dê um nome (ex.: "Ana sem sexta"). Só essa parte da grade é gerada e promovida; o resto da escola não muda. O rascunho começa EM BRANCO (desde 17/11/2026): a grade dele só aparece depois de gerar ou melhorar, e ele só entra na lista do Modo Experimental quando tiver grade. Se o quadro foi ocultado, fica só um botão roxo pequeno "Começar rascunho" (o link "o que é?" traz o quadro de volta). Se já existe um rascunho, o quadro mostra "Entrar no rascunho".
2. Aparece a faixa roxa cheia no topo, com a etiqueta MODO RASCUNHO, o nome do rascunho e o que entrou nele (ex.: Manhã): "o que você mudar fica só no rascunho. Nada vale para a escola até o Promover para oficial." Ela fica presa no topo quando a página rola. Sem a faixa, você está mexendo na escola de verdade.
MEXER NO RASCUNHO
- Trocar o professor (o jeito mais prático é pela grade colorida): Horário → Grade, escolha a turma, lápis na aula → escolha o professor → "Salvar no rascunho". Vale para todas as aulas daquela disciplina na turma, e você vê em que dias e horários elas caem. A lista mostra só os professores credenciados para a disciplina (desmarque a caixa para ver todos). Também dá para trocar em Turmas (a lista ali mostra só os habilitados; "Mostrar também os não habilitados…" abre o resto).
- Avisos ao trocar: bloqueio ou HA do professor novo nesses horários é só aviso. Se ele já tiver aula em outra turma no mesmo horário, o aviso diz que o rascunho não poderá ser promovido até uma das aulas mudar de horário.
- Trocar aulas de lugar (é assim que se resolve um choque): na mesma grade, escolha o período e a turma, ou "Todas as turmas" do período. Clique numa aula e depois em outra da mesma turma (ou num "Vago"). Se o professor já tiver aula em outra turma, bloqueio ou HA no novo horário, o sistema avisa e só troca confirmando.
- Disponibilidade: a tela de sempre grava no rascunho (horários com contorno roxo).
- Com o rascunho ainda em branco, a grade colorida mostra "O rascunho ainda está em branco": troque o professor em Turmas e mude a Disponibilidade antes de gerar; o motor já usa o que estiver no rascunho. O lápis e a troca de aulas na Grade aparecem depois de gerar.
- Rascunho de um turno ou de algumas turmas, já com grade: trocar o professor de uma turma de fora coloca essa turma no rascunho.
GERAR OU MELHORAR (aba Modo Experimental; o nome e o turno do rascunho já vêm preenchidos)
- Primeiro passo de todo rascunho: o "Melhorar" (parte da grade de hoje e mexe só no que for preciso). Gerar do zero ("Gerar grade") fica para começo de ano ou escola nova. O botão "Promover para oficial…" da faixa roxa só se ativa depois que o rascunho tiver grade.
- Depois de ter grade, se só trocou aulas de lugar ou o professor: não precisa gerar de novo.
- Quer tirar janelas sem refazer: "Melhorar" (na janela do Turno inteiro). Com o rascunho em branco, parte da grade de hoje, já com os professores e a disponibilidade do rascunho; com grade, parte da grade do rascunho, com as suas trocas. Aula que ficou com o professor anterior depois de uma troca em Turmas passa para o professor novo, e a mensagem final lista essas aulas. Leva cerca de 2 minutos e pode rodar de novo.
- Janela que o Melhorar e o "Fechar esta janela" não tiram costuma vir da disponibilidade do professor (dias inteiros bloqueados, HA no meio do dia): mais tempo não resolve; libere um horário dele no rascunho e melhore de novo.
- Mudou a disponibilidade e aulas caíram em cima de bloqueio: "Turma" ou "Turno parcial" só nas turmas afetadas (elas são refeitas do zero; as trocas feitas à mão nelas se perdem). "Turno inteiro" refaz o período todo.
- Ordem recomendada: começar o rascunho → disponibilidade e professores → Melhorar → trocas finas → simulação → Promover para oficial.
VER, PROMOVER, SAIR E DESCARTAR (botões da faixa roxa)
- "Ver mudanças": lista única com professores, disponibilidade e aulas (antes → depois), com "desfazer" em cada item e "voltar como está na escola" por turma.
- "Promover para oficial…": abre o Modo Experimental com o rascunho em destaque e a simulação já calculada (janelas e HA). Confira e clique em "Promover para oficial" no cartão do rascunho. Se houver choque de professor (o mesmo professor em duas turmas no mesmo horário), aparece a lista de choques e nada vai para a escola. Ao promover, a grade, a disponibilidade e os professores do rascunho passam a valer: o professor novo passa a ser o da disciplina (tela Turmas) e recebe as aulas; quem saiu perde só as aulas daquela disciplina naquela turma; a HA é refeita só no turno do rascunho. Antes, o sistema guarda uma cópia: "Voltar à grade anterior" (Modo Experimental) desfaz tudo, inclusive professores e disponibilidade.
- "Sair do rascunho": volta a mostrar a escola como está; o rascunho fica guardado ("Entrar no rascunho" para continuar).
- "Descartar": apaga o rascunho e tudo o que foi mudado nele (aulas, professores e disponibilidade). A escola fica como estava.
BOM SABER
- Um rascunho por vez na escola; toda a direção, coordenação e secretaria vê o mesmo, e cada pessoa entra ou sai dele no próprio navegador. Professores, pedagogia e gestor de reservas não veem o rascunho.
- O rascunho aparece na lista do Modo Experimental depois que tiver grade (em branco, não aparece); apagar por ali também encerra o rascunho.
- Em Turmas, co-docência, trio e quantidade de aulas assíncronas mudam a escola direto, mesmo com o rascunho ligado (a tela avisa).
- Fora do rascunho, trocar o professor em Turmas passa as aulas da grade para o novo professor na hora (com cópia de segurança). Se ele já tiver aula em outra turma nesses horários, o sistema avisa e as aulas ficam com o professor anterior até alguém mudar esses horários.

## 17. Importar planilhas (CSV)

Menu Configurações → Importar planilhas (Importação Inteligente) — professores, turmas e disciplinas via CSV.
1. Em "Tipo de dado", escolha Professores, Turmas ou Disciplinas.
2. Baixe o "Modelo" CSV. Colunas: Professores = nome;email;telefone;cargaHorariaTotal (e-mail institucional; não use CPF nem matrícula) | Turmas = nome;serie;turno;anoLetivo | Disciplinas = nome;cargaSemanal;cor.
3. Preencha no Excel e salve como CSV (separador ponto-e-vírgula; primeira linha é o cabeçalho; UTF-8 com ou sem BOM).
4. Cole o conteúdo ou use "Carregar arquivo" e clique em "Analisar CSV".
5. Confira a pré-visualização e confirme. Dados duplicados são ignorados automaticamente.
Depois de importar professores, marque as disciplinas de cada um em Professores; depois de importar turmas, defina os professores em Turmas.

## 18. Imprimir Grade (PDFs da grade)

Menu Grade de Horário → Imprimir Grade. É o único lugar dos PDFs da grade. Escolha no topo o Turno e a Semana (a data que sai no cabeçalho) e clique em "Baixar PDF" no modelo que quiser. Todos usam a grade oficial e saem em folha deitada (paisagem); nos modelos de um por quadro, saem 2 quadros por linha.
- Por turma: uma turma por quadro (sigla da disciplina e professor). Aceita "Todos os turnos" e filtro de uma turma.
- Turmas lado a lado: 5 turmas por página, em paisagem, cada aula com o nome da disciplina e o professor.
- Por professor: um professor por quadro, com turma, disciplina, HA (amarelo), HA* (contraturno ou aulas de outro turno) e horários bloqueados. Aceita "Todos os turnos" e filtro de um professor.
- Professores compacto: 6 professores por linha, com a turma em cada aula.
- Quadro geral de professores: uma linha por professor e os dias com as aulas nas colunas, em paisagem (para afixar na sala dos professores).
- Por disciplina: um quadro por disciplina, com a turma e o professor em cada aula.
- Os modelos novos (lado a lado, compacto, quadro geral e por disciplina) pedem um turno. Turno Integral: use os modelos por turma; no PDF por professor, a aula da turma integral sai na manhã/tarde dele.
- Calendário trimestral das assíncronas: escolha no próprio cartão o período (Todos, Matutino, Vespertino, Noturno, Integral), a turma (ou todas), o trimestre (as datas vêm de Calendário e Turnos) e o modelo: "Uma turma por folha" ou "Turmas lado a lado (3 por folha)". Uma linha por semana do trimestre; em cada dia, as aulas assíncronas com aula, horário, disciplina e professor responsável; na coluna da semana, quem está presencial na Híbrida (trio). Na Híbrida, a assíncrona da semana é do professor presencial daquela semana. Feriado e recesso aparecem como "sem aula". Se os trimestres não estiverem cadastrados, o cartão avisa.
- Na tela Horário → Grade, o botão "Imprimir" imprime a grade como está na tela (o que estiver filtrado), em folha deitada, sem menu nem filtros.

## 19. Onde ficam os relatórios (Relatórios Pedagógicos e planilha da grade)

[MENU-UNICO] Cada relatório fica num lugar só:
- PDFs da grade (por turma, por professor, lado a lado, compacto, quadro geral, por disciplina): Grade de Horário → Imprimir Grade (assunto "imprimir_grade").
- Pedagogia → Relatórios Pedagógicos:
  - Ponto Diário: folha de ponto de UM dia. Escolha o dia e o turno (Manhã, Tarde, Noite ou Todos, um por página) e baixe em PDF ou Excel. Uma linha por professor que tem aula, hora-atividade (HA) ou atividade (FORM, COORD, ASS...) nesse dia, uma coluna por aula do turno com a TURMA, e a coluna Situação com quadradinhos P, F, AT, ATR e Observação. Se o dia for feriado ou recesso no calendário, o relatório avisa no topo.
  - Controle de Ponto (mês): Excel formatado com o resumo de aulas por semana de cada professor e a lista das aulas (filtro de professor, mês e ano).
  - Carga Horária por Professor: PDF com total de aulas, HA e turmas/disciplinas por turno (o resumo, não a grade do dia a dia).
  - Carga Horária Cumprida × Exigida: PDF por turma com o cumprido no ano x o exigido.
- Arquivo XML do RCO: 3. RCO → Exportar para o RCO (assunto "rco").
- Relatório de Reservas: na tela Reservas.
- Planilha da grade (Excel formatado, completa ou de uma turma: a lista de todas as aulas e uma aba com o quadro de cada turma): no fim da tela Grade de Horário → Imprimir Grade. Configurações → Importar planilhas: professores, turmas e disciplinas por CSV.

## 20. Gravar a grade no RCO (arquivo XML)

Menu 3. RCO → Exportar para o RCO. Só direção, coordenação e secretaria. Faça por turno (Matutino, Vespertino, Noturno, Integral). Antes: Código INEP em Escola → Dados da Escola e códigos em Cursos e Disciplinas → aba Códigos do RCO (o sistema avisa o que falta e leva para a tela).

COMO GRAVAR
- Arquivo da grade (botão "Baixar o arquivo da grade", formato XML): um arquivo com todas as turmas do turno. No RCO: Grade de Horário → escolha o Período Letivo e o turno certo → Incluir via Arquivo. Limite do RCO: grava UMA disciplina por horário e substitui a grade inteira de cada turma.
- O aviso abaixo do botão diz, para o turno escolhido, se alguma turma tem mais de uma disciplina no mesmo horário (trio/dupla do IFA ou disciplinas diferentes com o mesmo código). Verde = só o XML basta. Amarelo = lista as turmas: importe o XML normalmente e avise o suporte NexGrade, que faz a gravação dessas turmas no RCO.
- Assíncronas ficam fora por padrão (o RCO fica igual ao PDF por turma). A caixa "Incluir aulas assíncronas" fica em "Opções do suporte NexGrade" (recolhida, junto com o script do F12) e só deve ser marcada se a escola pedir.
- Nenhum passo do RCO feito pela escola usa F12 ou Console: o que precisa disso é feito só pelo suporte NexGrade.

## 21. Arquivo do RCO (enviar à equipe NexGrade o cadastro oficial da escola)

Menu 3. RCO → Arquivo do RCO. Quando a equipe NexGrade pede, o item do menu aparece com o selo amarelo "Pedido" e a tela mostra a mensagem.
1. O RCO não tem um botão para baixar este arquivo: ele é baixado junto com o suporte NexGrade (atendimento remoto ou na escola), com a secretaria ou a direção logada no RCO, na tela Grade de Horário com o Período Letivo atual. É um .XML com o cadastro oficial (disciplinas com Código Externo, turmas com código SERE e a matriz de cada turma).
2. No NexGrade: "Escolher o arquivo .XML e enviar". O sistema confere se é o arquivo certo e mostra o resumo (turmas por turno, disciplinas, linhas de grade). O selo "Pedido" some.
- Enviar NÃO muda nada no cadastro nem na grade: o arquivo fica guardado para a equipe NexGrade conferir códigos e cargas. Um envio novo substitui o anterior.
- Só direção, coordenação e secretaria enviam e baixam o arquivo.

## 22. Códigos do RCO (SERE das turmas e Código Externo das disciplinas)

Menu Cursos e Disciplinas → aba Códigos do RCO. Só direção, coordenação e secretaria.
- Turmas: código da turma no SERE (o RCO recusa sem ele). 3º ano com duas turmas no RCO: código FGB (formação geral) e código da parte IF; cada disciplina vai para a parte certa automaticamente.
- Disciplinas: Código Externo do RCO (é o que o RCO usa; não é o SAE). Disciplina própria da turma também precisa (ex.: Prática de Formação = 1269 nas duas turmas).
- Os códigos SERE das turmas mudam todo ano: confira no começo do ano (o arquivo do RCO, em Arquivo do RCO, traz todos).

## 23. Escola (dados, configurações, conformidade SEED-PR e assinatura)

Menu Escola. Três abas:
- Dados da Escola: Nome, CNPJ, Cidade, Estado, Modalidade, e-mail e WhatsApp de contato; Identificação oficial (Código INEP, NRE); Turnos ofertados; Resolução SEED-PR. Usados nos relatórios, na grade e na cobrança.
- Configurações: padrões de geração (Aulas por dia, Reduzir janelas automaticamente, Fator pedagógico) e formato do relatório SEED. O link "Conformidade SEED-PR → Configurar" abre os parâmetros da Resolução GS/SEED 6.133/2026 (Art. 11): aulas de regência e horas-atividade para 20h e 40h, teto de aulas por turno (noite e demais turnos), até quantas aulas a HA fica no mesmo turno e máximo de geminadas. São regras padrão da rede, iguais em todas as escolas e travadas: a escola só consulta; mudança (por exemplo, se a SEED mudar a proporção hora-aula/hora-atividade) é feita pela administração da plataforma e vale para todas.
- Assinatura: plano atual ("Ver planos") e contato de cobrança (e-mail e WhatsApp usados para boleto/PIX), que pode ser diferente do contato geral.

## 24. Usuários e cargos (quem acessa o sistema)

Menu Usuários — quem da equipe tem acesso nesta escola e com qual cargo. Não há limite de pessoas.
1. Clique em "Novo Usuário".
2. Informe Nome, E-mail e Cargo e clique em "Liberar acesso". Não sai e-mail de convite: avise a pessoa para entrar no endereço do sistema e criar a conta com esse mesmo e-mail (ou entrar, se já tiver conta). Até o primeiro acesso aparece "Ainda não entrou".
Cargos:
- Direção, Coordenação e Secretaria: acesso total (a secretaria costuma montar e gerar a grade).
- Gestor de reservas: menu Gestor de reservas com Salas (cadastra e edita), Reservas (sem regras por professor) e Consultar grade (só consulta).
- Pedagogia: sem o menu completo. Abre direto a Presença dos professores (marca e salva a lista do dia); também Comunicados, Relatórios Pedagógicos (ponto do dia, controle de ponto, carga horária, listas de professores e disciplinas) e Licenças (pode alterar), e consulta o Horário e o Calendário. Não altera a grade, o cadastro, as reservas, os usuários nem o RCO.
- Professor NÃO é cadastrado aqui: o acesso dele vem do e-mail em Professores (cargo Professor, só a Minha Agenda). Quem é da equipe e também professor fica com o cargo da equipe.
- Para mudar o cargo, troque na lista (pede confirmação). Para tirar o acesso, use a lixeira (vale em até 1 minuto). Ninguém remove o próprio acesso, e a escola sempre fica com pelo menos uma pessoa de acesso total.
- Acesso "Nexus Core (suporte)": aparece quando o suporte da Nexus Core foi liberado para ajudar a escola; a escola pode remover quando quiser. Tudo o que o suporte fizer fica no Histórico.

## 25. Entrar no sistema, trocar de escola e sair

- Entrar: com o e-mail e a senha da conta. Primeira vez: "Criar conta" com o e-mail que a escola cadastrou (o sistema envia um código para confirmar o e-mail). Esqueceu a senha: use o link de recuperar a senha na tela de entrada.
- O cargo e a escola vêm do cadastro da escola: equipe pela tela Usuários; professores pelo e-mail em Professores.
- Quem trabalha em mais de uma escola troca no seletor no topo da tela (nome da escola · cargo).
- "Seu e-mail ainda não foi liberado": o e-mail da conta não está cadastrado em nenhuma escola (ou está diferente). Peça à secretaria para conferir em Usuários ou em Professores; depois de cadastrado, vale em até 1 minuto.
- Sair: botão "Sair" no topo, em todos os cargos.

## 26. Virada do ano letivo (preparar a escola para o ano seguinte)

Menu Configurações → Virada do ano. Só direção, coordenação e secretaria.
- Fica liberada a partir do fim do 3º trimestre do calendário da escola (antes disso, só se a Nexus Core liberar). Até lá dá para abrir a tela, conferir e planejar.
- As turmas CONTINUAM (mesma série, turno, disciplinas, cargas e professores) e passam para o ano novo: a turma é a vaga na grade, não o grupo de alunos. Ajuste só o que mudou:
  1. Baixe os PDFs da grade do ano que termina (por turma e por professor).
  2. Turmas: lixeira = a turma fecha; botão de copiar = abre mais uma turma da mesma série (mesmas disciplinas e cargas, sem professor). Dá para trocar o nome.
  3. Professores: todos continuam; desmarque quem saiu (fica inativo, não é excluído, e sai das disciplinas).
  4. Digite "VIRAR" e o ano (ex.: VIRAR 2027) e clique em Virar.
- Na virada são zerados: grade oficial, experimentos, disponibilidade (bloqueios e HA) e códigos SERE das turmas. Tudo fica guardado e as reservas já feitas continuam.
- "Desfazer virada" volta tudo como estava, enquanto não houver grade oficial do ano novo.
- Depois: calendário do ano novo, cadastrar professores novos, escolher professor nas disciplinas vazias (Turmas → Sem professor), lançar a disponibilidade, códigos do RCO e gerar a grade no Modo Experimental.

ROTEIRO DO COMEÇO DO ANO (depois que a SEED cria as turmas no SERE/RCO)
1. Virada do ano (acima).
2. Arquivo do RCO: a secretaria baixa no RCO e envia (os códigos SERE das turmas mudam todo ano).
3. Cursos e Disciplinas → aba Códigos do RCO: atualizar o código SERE de cada turma (e da parte IF) e o Código Externo das disciplinas novas.
4. Conferir as disciplinas e cargas de cada turma com a matriz oficial.
5. Esquemas de aula (inclusive Integral), professores, vínculos, disponibilidade e aulas fixas (trios, assíncronas, Prática).
6. Gerar no Modo Experimental, resolver Conflitos, conferir os PDFs e promover.
7. Gravar no RCO por turno: XML com todas as turmas e depois o script só das turmas com trio (assunto "rco").
8. Durante o ano: mudou aula, corrigir no NexGrade e rodar o script só das turmas que mudaram.

## 27. Histórico de alterações (auditoria)

Menu Histórico — auditoria das ações feitas no sistema: o que foi feito (criação, alteração, exclusão), em qual cadastro, por quem e quando.
- Use "Filtrar entidade" para ver só um tipo de dado (ex.: disponibilidade, horários).
- Ações confirmadas pelo Assistente de IA aparecem como "Assistente de IA (confirmado pelo usuário)".

## 28. Minha Agenda (portal do professor)

É o que o professor vê ao entrar com o e-mail cadastrado (cargo Professor).
- Grade de aulas por turno (abas Manhã, Tarde, Noite), com HA/HA* e aulas assíncronas marcadas; no celular mostra um dia por vez.
- "Baixar PDF" da própria grade; "Instalar app" para usar como aplicativo no celular.
- "Próximas datas do calendário da escola" sempre visível no topo (feriados, recessos, início/fim de trimestre; dias seguidos aparecem juntos, ex.: recesso de 13/07 a 22/07). O botão "Ocultar calendário" esconde.
- Na grade, cada dia mostra a data da semana; dia de feriado ou recesso aparece com a etiqueta "Feriado: sem aula" (ou Recesso) e as aulas do dia ficam apagadas. No celular, o dia mostra ✕ e um aviso.
- Reservas: "Nova reserva" → escolha o Espaço e a Data, clique numa aula livre, informe o objetivo e reserve. "Minhas reservas" lista as ativas.
- Se aparecer "Nenhum professor vinculado" ou "Seu e-mail ainda não foi liberado", o e-mail da conta não bate com o e-mail do cadastro em Professores — a secretaria ou a coordenação precisa conferir.

## 29. Assistente de IA (o que ele faz)

O Assistente de IA (menu Assistente de IA) responde com os dados reais da escola:
- Grade de um professor (com HA/HA*) ou de uma turma; quem está livre num dia/aula/turno; reservas e limite semanal; janelas de professores, turmas sem horário e distribuição semanal.
- Passo a passo de qualquer tela do NexGrade.
- Pode propor marcar um professor como disponível/indisponível num horário — sempre pede confirmação antes de gravar e não altera hora-atividade.
- Não gera nem altera a grade; explica o caminho pela geração de grade (Modo Experimental).
- Disponível para direção, coordenação e secretaria.
