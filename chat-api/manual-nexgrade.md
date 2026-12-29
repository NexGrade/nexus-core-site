# Manual de Uso do NexGrade

_Passo a passo das telas do sistema — mesma base consultada pelo Assistente de IA (atualizado em 29/12/2026)._

## Sumário

1. Primeiros passos — montar uma escola nova
2. Visão Geral (painel inicial)
3. Calendário e Turnos (calendário letivo e horários das aulas)
4. Cursos e Disciplinas (catálogo da rede, cursos, matrizes e disciplinas)
5. Professores (cadastro, edição, carga horária e portal)
6. Turmas (cadastro, professores por disciplina, co-docência, trio e assíncronas)
7. Disponibilidade, hora-atividade (HA) e aulas fixas
8. Salas e espaços
9. Regras de Distribuição (limites usados na geração)
10. Gerar ou melhorar a grade (Melhorar a grade, Gerar o turno do zero, Gerar só algumas turmas e promover)
11. Grade em uso e Conflitos (ver, filtrar, aula manual, HA e bloqueios pela grade)
12. Reservas de salas e espaços
13. Licenças e afastamentos
14. Comunicados
15. Presença dos professores
16. Modo rascunho (testar mudanças sem mexer na escola)
17. Importar planilhas (CSV)
18. Imprimir Grade (PDFs da grade)
19. Onde ficam os relatórios (Relatórios Pedagógicos e planilha da grade)
20. Levar a grade ao sistema da rede (arquivo XML)
21. Arquivo da rede (enviar à equipe NexGrade o cadastro da escola no sistema da rede)
22. Códigos da rede (código das turmas e Código Externo das disciplinas)
23. Escola (dados, logo, regras da rede e assinatura)
24. Usuários e cargos (quem acessa o sistema)
25. Entrar no sistema, trocar de escola e sair
26. Virada do ano letivo (preparar a escola para o ano seguinte)
27. Histórico de alterações (auditoria)
28. Minha Agenda (portal do professor)
29. Assistente de IA (o que ele faz)

---

## 1. Primeiros passos — montar uma escola nova

Ordem recomendada (é a mesma ordem do menu: "1. Cadastro da escola" e depois "2. Grade de Horário"):
1. Escola → aba Dados da Escola: confira nome, CNPJ, INEP, regional de ensino e turnos ofertados.
2. Calendário e Turnos → aba Esquema de aulas por turno: configure os horários das aulas de cada turno, inclusive o Integral se a escola tiver turma de período integral (sem isso a Disponibilidade e a geração não funcionam para aquele turno). Na aba Calendário letivo, confira o calendário (escola nova já vem com o da rede; se estiver vazio, clique em "Usar o calendário da rede").
3. Cursos e Disciplinas → aba Catálogo da rede: importe o catálogo da rede e marque os cursos que a escola oferece. Confira as disciplinas na aba Disciplinas.
4. Professores: cadastre cada professor com as disciplinas que ele pode lecionar (ou use Configurações → Importar planilhas).
5. Turmas: crie as turmas escolhendo curso e série/matriz; depois, na edição da turma, escolha o professor de cada disciplina.
6. Disponibilidade: marque bloqueios e hora-atividade (HA) de cada professor, por turno.
7. Salas (menu Gestor de reservas → Salas): cadastre os espaços (salas, laboratórios, quadra).
8. Gerar Grade (tela Horário) → Rascunho: gere a grade (botão "Gerar o turno do zero"), compare com "Simular promoção" e clique em "Promover para a escola".
9. Usuários: libere o acesso da direção, coordenação, secretaria e gestor de reservas. Professores não precisam: entram com o e-mail do cadastro em Professores.
10. Cursos e Disciplinas → aba Códigos da rede, e 3. Arquivo da Grade → Arquivo da rede: confira os códigos das turmas e os Códigos Externos das disciplinas; se a equipe NexGrade pedir, a direção ou a secretaria baixa no sistema da rede, com o próprio acesso, o arquivo da Grade de Horário e envia.
11. 3. Arquivo da Grade → Exportar a grade: leve a grade ao sistema da rede (veja o assunto "rco").

## 2. Visão Geral (painel inicial)

Menu Visão Geral. Mostra os totais da escola: Professores, Turmas, Disciplinas, Salas, Aulas Distribuídas, Turmas sem Horário, Conflitos Detectados, Licenças Ativas e Comunicados Não Lidos.
- O bloco "Atenção necessária" destaca o que precisa de ação (ex.: turmas sem horário, conflitos).
- O botão "Ver Grade Horária" leva para Horário → Grade.

## 3. Calendário e Turnos (calendário letivo e horários das aulas)

Menu Calendário e Turnos. Tem duas abas:

ABA CALENDÁRIO LETIVO
- Mostra feriados, recessos, pontos facultativos, dias de estudo e planejamento, início/fim do ano letivo e dos trimestres da rede, com o total de dias letivos.
- Use as setas para trocar de mês. Cores: cada trimestre tem um tom (1º azul, 2º verde, 3º lilás), as semanas alternam entre tom claro e um pouco mais forte, feriado fica rosa, recesso âmbar e fim de semana cinza. As datas aparecem também na Minha Agenda dos professores.
- Se o ano ainda não tem calendário, aparece o botão "Usar o calendário da rede": um clique grava os 3 trimestres (201 dias letivos em 2026) e os feriados nacionais. Escola nova já começa com ele.
- Direção, coordenação e secretaria podem ajustar: "Editar trimestres" (datas e dias letivos), "Adicionar data" ou clicar num dia (recesso, feriado municipal, ponto facultativo, reposição) e o lápis/lixeira de cada data. "Restaurar calendário da rede" volta ao calendário da rede e apaga os ajustes.
- Sem trimestres cadastrados, a aba Conflitos mostra "turma sem calendário" em todas as turmas.
- Gestor de reservas e professor só consultam.

ABA ESQUEMA DE AULAS POR TURNO (é aqui que se define o horário de cada aula)
1. Escolha o turno (matutino, vespertino ou noturno). No matutino, escolha também o nível: Fundamental (6º–9º ano) ou Médio/Técnico (1ª–3ª série), porque podem ter quantidades de aulas diferentes.
2. Preencha: Horário de início, Quantidade de aulas, Duração de cada aula (min), Intervalo após a aula nº e Duração do intervalo (min).
3. Clique em Continuar e confira a Pré-visualização dos horários.
4. Clique em "Salvar esquema". Repita para cada turno/nível.

TURNO INTEGRAL (turma de manhã e tarde, ex.: Formação de Docentes)
- Botão "Integral" na mesma aba. O NexGrade sugere as aulas juntando a manhã (Médio/Técnico) e a tarde; ajuste aula por aula para ficar IGUAL ao sistema da rede (por exemplo, em algumas escolas a 9ª aula começa às 15:00, não às 14:45, porque o intervalo da tarde do integral é depois da 2ª aula) e clique em Salvar.
- Cada aula do integral fica ligada à aula da manhã ou da tarde que acontece no mesmo horário: o professor da turma integral não pode estar em outra turma nesse horário, e a disponibilidade dele continua sendo a da manhã/tarde (não precisa cadastrar nada novo).
Observação: aulas fixas não ficam mais aqui — ficam na Disponibilidade de cada professor (botão "Fixar aula").

## 4. Cursos e Disciplinas (catálogo da rede, cursos, matrizes e disciplinas)

Menu Cursos e Disciplinas. Tem quatro abas: Cursos e Matriz Curricular, Disciplinas, Catálogo da rede e Códigos da rede (assunto "codigos_rco").

ABA CATÁLOGO DA REDE
1. A lista mostra todos os cursos do catálogo da rede (Fundamental, Médio e Técnicos). Use "Buscar curso..." e os filtros de nível.
2. Marque os cursos que a escola oferece. Ao marcar, entram só aquele curso, as matrizes das séries e as disciplinas dele — o menu de disciplinas não fica lotado com o catálogo inteiro.
3. Desmarcar tira o curso da aba Cursos e da criação de turmas, sem apagar nada; marcar de novo religa. Use "Só ofertados" para ver só o que a escola tem.

ABA CURSOS E MATRIZ CURRICULAR
- Clique num curso para expandir e ver as matrizes por série/ano.
- "Novo Curso": informe Nível, Eixo tecnológico, Forma de oferta e, se tiver, o Código do curso. Depois de criado, expanda o curso para adicionar matrizes.
- "Nova matriz (série/ano)" cria a matriz de uma série. "Aplicar modelo da rede" preenche a matriz inteira com as disciplinas e cargas da rede (disciplinas que não existem são criadas sozinhas). Em cursos técnicos, se o sistema não casar o curso sozinho, escolha o modelo da rede na lista.
- Dentro da matriz: "Adicionar disciplina" (Categoria, Disciplina, Carga), "Código da rede (opcional)" e "Copiar esta grade para outras turmas" / "Aplicar esta matriz às turmas" para atualizar turmas já criadas.

ABA DISCIPLINAS
- Por padrão mostra só as disciplinas em uso pela escola; marque "Mostrar catálogo completo" para ver todas.
- "Adicionar do Catálogo" traz disciplinas da rede e do SAE já com nome e código corretos.
- "Nova Disciplina": Nome, Sigla (usada nos PDFs compactos), Aulas por Semana, Cor no Horário, Categoria curricular fixa (opcional), Código SAE (opcional) e Sala exigida (ex.: Laboratório de Informática, Quadra).
- Os nomes seguem o padrão automático: inicial maiúscula em cada palavra e números romanos (I, II, III).
- Remover uma disciplina tira ela de todas as turmas e professores.

## 5. Professores (cadastro, edição, carga horária e portal)

CADASTRAR
1. Menu Professores → "Novo Professor".
2. Preencha Nome Completo e Email (obrigatório — é o e-mail que o professor usa para entrar na Minha Agenda). Telefone é opcional. O e-mail cadastrado já libera o acesso do professor à Minha Agenda, sem convite: basta ele abrir o endereço do sistema, digitar esse mesmo e-mail e entrar com o código que recebe (sem criar conta nem senha).
3. Em Disciplinas, marque todas que ele pode lecionar (isso diz em quais disciplinas ele é habilitado; a ligação com as turmas é feita em Turmas).
4. Clique em "Salvar Professor(a)".
Muitos professores de uma vez: use Configurações → Importar planilhas (tipo Professores).

EDITAR / CONSULTAR (clique no professor na lista)
- Status do Professor: professores inativos não recebem aulas no horário automático.
- Carga Horária: total semanal, por turno, HA obrigatória x necessária (institucional), HA* (contraturno) e distribuição por dia.
- "Gerenciar disponibilidade": abre a Disponibilidade já com esse professor.
- "Corrigir Conflitos (recomendado)": depois de mudar a disponibilidade, move só as aulas dele que ficaram em conflito, sem refazer a turma inteira. Mostra o que foi movido e o que precisa de ajuste manual.
- "Regenerar Horário (prévia)": gera uma prévia só das turmas desse professor; ela fica em Horário → Rascunho até alguém promover.

LISTA
- Busca por nome, filtro por disciplina e visualização em grade ou lista.
- O ícone "Convidar para o portal do professor" confirma que o acesso está liberado e mostra o endereço e o e-mail que o professor deve usar (não envia e-mail; avise o professor por WhatsApp ou pessoalmente).
- Remover professor tira o cadastro (confirmação obrigatória).

## 6. Turmas (cadastro, professores por disciplina, co-docência, trio e assíncronas)

CRIAR TURMA
1. Menu Turmas → "Nova Turma".
2. Em "Curso e Matriz Curricular (recomendado)": escolha Nível, Curso e Série/Matriz — as disciplinas e cargas da matriz entram automaticamente. (Sem matriz, marque as disciplinas à mão em "Disciplinas da Turma (manual)".)
3. Informe Nome da Turma (ex.: 1º Ano A), Turno e Ano Letivo e salve. Turno "Integral (manhã e tarde)" é para turma de período integral; antes, salve o esquema Integral em Calendário e Turnos.
4. Código da turma na rede (vai no arquivo da grade) e Código da rede da parte IF (só 3º ano com duas turmas no sistema da rede): também dá para preencher depois, em Cursos e Disciplinas → aba Códigos da rede.

DEFINIR OS PROFESSORES (abrir a turma para editar)
- Na seção "Professores, co-docência e trio", escolha o professor de cada disciplina. A lista mostra só os "Habilitados nesta disciplina"; "Mostrar também os não habilitados…" (no fim da lista) abre os outros. Tudo grava na hora.
- Com a grade pronta, trocar o professor aqui passa as aulas da disciplina nessa turma para o novo professor (o sistema guarda uma cópia da grade antes). Se o novo já tiver aula em outra turma nesses horários, o sistema avisa e as aulas ficam com o anterior até alguém mudar esses horários; bloqueio ou HA do novo é só aviso. Para testar antes, use o Modo rascunho.
- Co-docência (dois professores dando a mesma aula juntos): botão "+ co-docência" na disciplina.
- Trio (3 disciplinas, cada uma com seu professor, sempre no mesmo dia e horário): "+ Criar trio" e marque as 3 disciplinas. Elas precisam ter a mesma carga semanal e já ter professor definido. Para desfazer, use "desfazer" no trio.
- Assíncronas/sem.: quantas aulas semanais da disciplina são assíncronas (a aula assíncrona ocupa o professor, não a turma).

LISTA DE TURMAS
- Botões Todos / Manhã / Tarde / Noite / Integral ao lado da busca: mostram só as turmas daquele período (o sistema lembra a escolha). "Sem professor" mostra as turmas com disciplina sem professor.
- Com o Modo rascunho ligado, trocar o professor da disciplina e mudar co-docência, trio ou aulas assíncronas grava só no rascunho (aparece a marca "no rascunho"); a escola só muda no "Promover para a escola" (assunto "rascunho"). Fora do rascunho, muda a escola na hora.

HORÁRIO DA TURMA
- Na lista, o botão "Horário" abre a grade da turma, com "Professores por Disciplina", aplicação de matriz e o botão "Gerar grade" (gera uma prévia no Rascunho; a grade em uso só muda depois de promover).
- Remover turma apaga também todo o horário dela.

## 7. Disponibilidade, hora-atividade (HA) e aulas fixas

Menu Disponibilidade (ou, no cadastro do professor, "Gerenciar disponibilidade").
1. Escolha o professor (dá para buscar pelo nome) e a aba do turno (Matutino, Vespertino, Noturno). Para achar mais rápido, escolha antes a turma no campo "Professores da turma": a lista mostra só os professores dela (os atribuídos às disciplinas da turma, mesmo turma nova ainda sem aulas, e os que têm aula nela; no rascunho, os do rascunho). A turma não muda a grade da semana, só encurta a lista. "Ver todos" volta à lista inteira.
2. Escolha no alto da grade o que quer marcar: Livre, Bloqueado, HA, HA fixa, Atividade ou Fixar aula. Depois clique nos horários: cada clique marca o que foi escolhido. Clicar de novo no mesmo horário desmarca.
- Dia inteiro: com a marcação escolhida, clique no nome do dia (SEG, TER...). Horário que já tem aula fica como está; para mudar, clique nele.
- HA pode mudar de lugar quando a grade é gerada; HA fixa não muda.
3. Clique em "Salvar" (ou "Desfazer" para descartar). O contorno tracejado mostra o que ainda não foi salvo. Repita para cada turno em que o professor trabalha.
- O livrinho no canto da célula mostra onde o professor já tem aula, com o nome da disciplina e a turma embaixo.
- Se o horário já tem aula real e você bloqueia, o sistema avisa que isso vai gerar conflito "professor indisponível".
- Com o Modo rascunho ligado, o que você salvar aqui fica só no rascunho (horários com contorno roxo); a disponibilidade da escola só muda ao aplicar o rascunho (assunto "rascunho").
- Se aparecer "Nenhum esquema de horário configurado para o turno", configure antes em Calendário e Turnos → Esquema de aulas por turno.
- HA* = hora-atividade em contraturno (num turno em que o professor não tem aula) ou referente a aulas de outro turno (ex.: HA das aulas da tarde cumprida de manhã). Aparece assim na Grade, na Minha Agenda, no perfil e nos PDFs.
- Quantidade de HA: a tabela da rede é consultada com as aulas de CADA turno, e não com o total da escola. Ex.: 14 aulas de manhã (4 HA) + 8 à tarde (2 HA) = 6 HA.

ATIVIDADES (botão "Atividade": escolha a sigla uma vez e clique nos horários)
O professor está trabalhando na escola, com outra atividade no lugar da aula da turma. O horário não recebe aula nem HA e não é janela. O que cada sigla vale:
- LAB, TEATR, REP e outras siglas digitadas: contam como hora-aula. Somam no total de aulas do professor e no cálculo da HA. Ex.: 14 aulas de manhã + 2 LAB = 16 horas-aula, que pedem 5 HA.
- FORM: conta como hora-atividade já cumprida.
- PAEE, PAC e COORD: só ocupam o horário, não somam nas aulas nem na HA.
Na grade, embaixo da sigla aparece "hora-aula", "conta como HA" ou "não conta".

PELA GRADE DO PROFESSOR (atalho para trocas do dia a dia)
Em Horário → Grade, filtre um professor e clique num horário vazio ou numa HA: abre um menu com Marcar HA, Tirar HA, Bloquear horário e Liberar horário. Grava na mesma Disponibilidade. HA fixa e abono do probatório (com cadeado 🔒) só mudam aqui na tela Disponibilidade.

FIXAR UMA AULA (a geração mantém a aula naquele horário)
1. Escolha "Fixar aula".
2. Clique na aula: aparece um alfinete. Para levar uma aula para um horário vazio, clique no horário vazio, escolha a turma e a disciplina e confirme. Para soltar, clique de novo na aula.
3. Clique em "Salvar". No rascunho, a aula fixa vale para a escola toda, não só para o rascunho.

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
- Os parâmetros da regra da rede (regência, HA, tetos por turno) aparecem em Escola → Logo e configurações → Regras da rede na grade, só para consulta: são regras da rede, iguais em todas as escolas.

## 10. Gerar ou melhorar a grade (Melhorar a grade, Gerar o turno do zero, Gerar só algumas turmas e promover)

A grade é gerada no menu Gerar Grade (tela Horário) → aba Rascunho. Tudo fica no RASCUNHO (comece ou entre num rascunho antes): nada muda na grade em uso até você clicar em "Promover para a escola".
Para TESTAR MUDANÇAS numa grade pronta (trocar professor, mudar disponibilidade, trocar aulas de lugar), use o Modo rascunho (assunto "rascunho"): com ele ligado, a geração usa a disponibilidade e os professores dele.

QUAL BOTÃO USAR
O NexGrade recalcula só as turmas escolhidas. As aulas das outras turmas ficam paradas e contam como horário ocupado para os professores delas (ninguém fica em dois lugares). Ao promover, só as turmas do rascunho são trocadas.
- Melhorar a grade: parte da grade de hoje (ou da grade do rascunho, se ele já tiver uma) e só troca aulas de lugar para tirar janelas. É o indicado durante o ano.
- Gerar o turno do zero: refaz tudo e muda quase todas as aulas. Use no começo do ano ou em escola nova.
- Gerar só algumas turmas: refaz só as turmas marcadas; as outras não mudam. Use quando abriu turma nova, mudou o professor ou a carga, ou uma turma ficou com aula vaga.
- Regra prática: quanto menos turmas você refaz, menos coisa muda para alunos e professores.

PASSO A PASSO
1. Com o rascunho ligado, clique num dos três botões.
2. À esquerda, escolha o turno: Manhã, Tarde, Noite ou Integral (manhã e tarde), se a escola tiver turma integral. No Integral, use "Gerar o turno do zero" ou "Gerar só algumas turmas". Em "Gerar só algumas turmas", marque também as turmas. O tempo fica em "Avançado": o padrão serve quase sempre.
3. À direita aparece se as aulas e a hora-atividade cabem nos horários livres dos professores daquele turno. Em vermelho: libere horários na Disponibilidade ou passe aulas para outro professor.
4. Clique em "Melhorar", "Gerar do zero" ou "Gerar grade". O andamento aparece à direita: lendo dados, ligando o servidor de cálculo (se estava desligado, leva 1 a 2 minutos), calculando (com as janelas da melhor grade encontrada caindo ao vivo) e salvando.
   Se outras grades estiverem sendo calculadas, aparece "Esperando a vez no servidor de cálculo", com o lugar na fila. Começa sozinha: não precisa clicar de novo. A espera não gasta o tempo de cálculo, e "Cancelar sem salvar" sai da fila.
5. Durante o cálculo:
   - "Parar e usar a melhor até agora": interrompe e salva a melhor grade encontrada até ali (fica disponível depois da primeira grade encontrada).
   - "Cancelar sem salvar": interrompe e não salva nada.
6. Se a página recarregar no meio, a geração continua de onde parou.

CONFERIR E PROMOVER
- No cartão do rascunho: veja a grade por turma, baixe "PDF por turma" ou "PDF por professor".
- "Simular promoção": sem gravar nada, compara as janelas dos professores (aula + HA + atividade fora de sala) de como a grade ficaria depois de promover com a grade em uso como está hoje, e diz se vale promover. Mostra também quais aulas mudam de lugar (professor, turma, disciplina, de onde sai e para onde vai) e a HA que muda de cada professor. Use sempre antes de promover.
- "Promover para a escola" substitui o horário das turmas do rascunho (pede confirmação) e recalcula a HA desses professores. HA fixa e probatório (🔒) ficam onde estão. A HA manual (marcada na tela) é mantida, mas pode mudar de lugar para fechar uma janela; para travar uma HA, use HA fixa na Disponibilidade.
- Apague os rascunhos que não for usar.

REGRAS DA HORA-ATIVIDADE AO PROMOVER
- Quantidade pela tabela da rede com as aulas de cada turno.
- No máximo 3 HA por dia em cada turno (4 só como exceção, quando não há outra saída); até 2 seguidas, a não ser que seja a única opção do turno.
- HA de aula do diurno nunca vai para a noite. O que não couber aparece em Conflitos como HA insuficiente.

OUTROS CAMINHOS
- Turmas → botão Horário da turma → "Gerar grade" (uma turma, vai para o Rascunho).
- Professores → (professor) → "Regenerar Horário (prévia)" (só as turmas daquele professor).

O Assistente de IA não gera grade — ele só explica o caminho.

## 11. Grade em uso e Conflitos (ver, filtrar, aula manual, HA e bloqueios pela grade)

Menu Gerar Grade (tela Horário) → aba Grade. A pedagogia abre a mesma tela em Consulta → Consultar grade e o gestor de reservas em Consultar grade.
- Filtre por Turno (Manhã, Tarde, Noite ou Integral), por Turma ou por Professor (botão "Limpar" volta ao início). Selecione uma turma, um professor ou um turno para ver a grade.
- Turma integral: a grade mostra todas as aulas do esquema Integral (ex.: 11), com a hora de cada linha, mesmo vazias.
- Na grade do PROFESSOR, a aula da turma integral aparece no turno real (manhã ou tarde) e na linha correspondente; por isso a hora pode diferir um pouco da grade da turma (ex.: 15:00 no integral = 3ª aula da tarde, 14:45).
- Trio: a célula mostra a disciplina do professor presencial da semana, os 3 professores e o selo "PRESENCIAL"; clicando aparecem as 3 disciplinas.
- Professor com aula ou HA em mais de um turno, com o filtro em "Todos os turnos": aparece um quadro por turno, lado a lado, com o horário de cada aula e o total de aulas e HA do turno. Para ver só um, escolha o turno no filtro.
- Na grade do professor: Livre (contorno verde) = horário disponível sem aula nem HA; Indisp. (cinza) = bloqueio do professor; "indisp." embaixo do dia = turno inteiro bloqueado naquele dia; HA/HA* em amarelo; atividades fora de sala (FORM, COORD...) em cinza com o nome.
- Trocar HA ou bloqueio pela grade do professor: clique num Livre, Indisp. ou HA e escolha Marcar HA, Tirar HA, Bloquear horário ou Liberar horário. Para mudar uma HA de lugar: "Tirar HA" na antiga e "Marcar HA" na nova. Grava na Disponibilidade (HA marcada aqui é HA manual: a promoção mantém, mas pode mudá-la de lugar para fechar janela; para travar, use HA fixa). HA fixa e probatório (🔒) só na tela Disponibilidade.
- Clique numa aula para ver os detalhes, editar ou excluir (a exclusão pede confirmação e não pode ser desfeita).
- "Adicionar aula manual": escolha Turma, Disciplina, Dia da semana, Número da aula e Professor (titular). Para co-docência, ligue "Aula com dois professores" e escolha o Professor de apoio. Grava direto na grade em uso; se já houver aula naquele horário para a turma, a inclusão é bloqueada.
  - Disciplina tem busca (digite parte do nome); as da turma aparecem primeiro, com o professor do vínculo. Disciplina cadastrada duas vezes aparece uma vez só; mesmo nome com código diferente mostra o SAE ao lado.
  - Depois de escolher a disciplina, o Professor mostra só os aptos (vínculo da turma ou habilitados na disciplina em Professores). "Mostrar todos" libera a lista inteira; sem nenhum apto, a lista vem completa com um aviso.
  - Aceita até a 12ª aula (turma integral).
- Com uma turma selecionada, também dá para clicar numa célula vazia para adicionar aula ali.
- Gestor de reservas vê a grade em modo consulta (sem alterar).

Aba Conflitos:
- Quadros Total, Críticos, Alta prioridade, Média e Baixa: clique num quadro para ver só aqueles conflitos; clique de novo (ou em Total) para ver todos.
- Botões por tipo (ex.: "HA faltando (3)", "Muitas janelas (1)"): mostram só aquele tipo; dá para combinar com a gravidade.
- A aba mostra os conflitos da grade em uso, não os do rascunho (para o rascunho, use "Simular promoção"). "Reanalisar" recalcula.
- "Como resolver" abre a solução com um botão que já aplica na escola: "Marcar HA" (nos horários livres), "Trocar por HA" (um bloqueio do professor) ou "Liberar horário" (aula em horário bloqueado). Quando é preciso mudar aula de lugar, o caminho é o rascunho, e o botão "Abrir o Rascunho" leva até lá.
- "Ver conflito" leva à grade ou à Disponibilidade do professor.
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
2. Envie. O comunicado aparece na lista (do mais novo para o mais antigo, com busca) e conta em "Comunicados Não Lidos" na Visão Geral.
- Um clique no comunicado abre o assunto: reserva pendente abre Reservas no dia certo, só com as pendentes; licença abre as licenças do professor. O clique também marca como lido, só para quem clicou.
- Quem recebe: direção, coordenação, secretaria e pedagogia veem os avisos da escola, as reservas a decidir e as licenças; o gestor de reservas vê o mesmo no sininho; o professor vê na Minha Agenda os avisos da escola e os que são para ele, nunca os pedidos dos colegas. O sininho "Notificações" do menu faz o mesmo.
- Para apagar, use o botão de remover (pede confirmação).

## 15. Presença dos professores

Menu Pedagogia → Presença dos professores. Funciona também no celular (o menu abre pelo botão ☰ no topo).
1. Escolha o Dia e o turno (Manhã, Tarde ou Noite). Aparecem as aulas da grade em uso daquele dia, um cartão por professor, com horário, turma e sala. Aparecem também as aulas assíncronas (etiqueta "Assíncrona", com o nome da disciplina), a hora-atividade (etiqueta HA ou HA*) e, na Híbrida (trio), se o professor está "presencial" ou no "suporte" naquela semana.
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

O rascunho serve para testar mudanças (professor, co-docência, trio, aulas assíncronas, disponibilidade e aulas) sem mexer na escola. Você usa as telas de sempre; nada vale até o "Promover para a escola". (O antigo botão "Aplicar na escola" saiu da faixa roxa em 09/11/2026: o caminho agora é só o Promover.)
COMEÇAR
1. Em Gerar Grade (tela Horário), Disponibilidade ou Turmas, no quadro roxo do alto da tela ("Quer testar uma mudança sem mexer na escola?"), clique em "Começar rascunho". Escolha o que entra no rascunho: "Só a Manhã", "Só a Tarde", "Só a Noite", "Só o Integral", "Só as turmas que eu escolher" ou "A escola toda". Dê um nome (ex.: "Ana sem sexta"). Só essa parte da grade é gerada e promovida; o resto da escola não muda. O rascunho começa EM BRANCO (desde 17/11/2026): a grade dele só aparece depois de gerar ou melhorar, e ele só entra na lista do Rascunho quando tiver grade. Se o quadro foi ocultado, fica só um botão roxo pequeno "Começar rascunho" (o link "o que é?" traz o quadro de volta). Se já existe um rascunho, o quadro mostra "Entrar no rascunho".
2. Aparece a faixa roxa cheia no topo, com a etiqueta MODO RASCUNHO, o nome do rascunho e o que entrou nele (ex.: Manhã): "o que você mudar fica só no rascunho. Nada vale para a escola até o Promover para a escola." Ela fica presa no topo quando a página rola. Sem a faixa, você está mexendo na escola de verdade.
MEXER NO RASCUNHO
- Trocar o professor (o jeito mais prático é pela grade colorida): Horário → Grade, escolha a turma, lápis na aula → escolha o professor → "Salvar no rascunho". Vale para todas as aulas daquela disciplina na turma, e você vê em que dias e horários elas caem. A lista mostra só os professores credenciados para a disciplina (desmarque a caixa para ver todos). Também dá para trocar em Turmas (a lista ali mostra só os habilitados; "Mostrar também os não habilitados…" abre o resto).
- Avisos ao trocar: bloqueio ou HA do professor novo nesses horários é só aviso. Se ele já tiver aula em outra turma no mesmo horário, o aviso diz que o rascunho não poderá ser promovido até uma das aulas mudar de horário.
- Trocar aulas de lugar (é assim que se resolve um choque): na mesma grade, escolha o período e a turma, ou "Todas as turmas" do período. Clique numa aula e depois em outra da mesma turma (ou num "Vago"). Se o professor já tiver aula em outra turma, bloqueio ou HA no novo horário, o sistema avisa e só troca confirmando.
- Disponibilidade: a tela de sempre grava no rascunho (horários com contorno roxo).
- Com o rascunho ainda em branco, a grade colorida mostra "O rascunho ainda está em branco": troque o professor em Turmas e mude a Disponibilidade antes de gerar; o sistema já usa o que estiver no rascunho. O lápis e a troca de aulas na Grade aparecem depois de gerar.
- Rascunho de um turno ou de algumas turmas, já com grade: trocar o professor de uma turma de fora coloca essa turma no rascunho.
GERAR OU MELHORAR (aba Rascunho; o nome e o turno do rascunho já vêm preenchidos)
- Primeiro passo de todo rascunho: o "Melhorar" (parte da grade de hoje e mexe só no que for preciso). "Gerar o turno do zero" fica para começo de ano ou escola nova.
- Depois de ter grade, se só trocou aulas de lugar ou o professor: não precisa gerar de novo.
- Quer tirar janelas sem refazer: "Melhorar a grade". Com o rascunho em branco, parte da grade de hoje, já com os professores e a disponibilidade do rascunho; com grade, parte da grade do rascunho, com as suas trocas. Aula que ficou com o professor anterior depois de uma troca em Turmas passa para o professor novo, e a mensagem final lista essas aulas. Leva cerca de 2 minutos e pode rodar de novo.
- Janela que o Melhorar e o "Fechar esta janela" não tiram costuma vir da disponibilidade do professor (dias inteiros bloqueados, HA no meio do dia): mais tempo não resolve; libere um horário dele no rascunho e melhore de novo.
- Mudou a disponibilidade e aulas caíram em cima de bloqueio: "Gerar só algumas turmas", marcando as afetadas (elas são refeitas do zero; as trocas feitas à mão nelas se perdem). "Gerar o turno do zero" refaz o período todo.
- Ordem recomendada: começar o rascunho → disponibilidade e professores → Melhorar → trocas finas → simulação → Promover para a escola.
VER, SAIR E DESCARTAR (botões da faixa roxa) E PROMOVER (Rascunho)
- "Ver mudanças": lista única com professores, disponibilidade e aulas (antes → depois), com "desfazer" em cada item e "voltar como está na escola" por turma.
- Promover: não fica na faixa roxa. Vá em Gerar Grade → aba Rascunho; no cartão do rascunho, clique em "Simular promoção" (janelas e HA) e depois em "Promover para a escola". Se houver choque de professor (o mesmo professor em duas turmas no mesmo horário), ou aula em horário bloqueado do professor, abre uma janela com a lista e nada vai para a escola: clique em "Ver como resolver" e depois em "Aplicar" na troca que preferir (muda só o rascunho). Quando não sobrar nenhum, a própria janela mostra "Promover para a escola". Ao promover, a grade, a disponibilidade, os professores, a co-docência, os trios e as aulas assíncronas do rascunho passam a valer: o professor novo passa a ser o da disciplina (tela Turmas) e recebe as aulas; quem saiu perde só as aulas daquela disciplina naquela turma; a HA é refeita só no turno do rascunho. Antes, o sistema guarda uma cópia: "Voltar à grade anterior" (Rascunho) desfaz tudo, inclusive professores e disponibilidade.
- "Sair do rascunho": volta a mostrar a escola como está; o rascunho fica guardado ("Entrar no rascunho" para continuar).
- "Descartar": apaga o rascunho e tudo o que foi mudado nele (aulas, professores, co-docência, trio, assíncronas e disponibilidade). A escola fica como estava.
BOM SABER
- Um rascunho por vez na escola; toda a direção, coordenação e secretaria vê o mesmo, e cada pessoa entra ou sai dele no próprio navegador. Professores, pedagogia e gestor de reservas não veem o rascunho.
- O rascunho aparece na lista do Rascunho depois que tiver grade (em branco, não aparece); apagar por ali também encerra o rascunho.
- Em Turmas → editar a turma, co-docência, trio e quantidade de aulas assíncronas também ficam só no rascunho quando ele está ligado (marca "no rascunho" na disciplina): dá para testar sem mexer na escola. Depois de mudar, gere ou melhore a grade do rascunho e promova: é o "Promover para a escola" que leva essas mudanças para a escola. O "Ver mudanças" não lista essas três: confira pela marca, em Turmas. "Descartar" apaga, e "Voltar à grade anterior" desfaz depois de promover. Fora do rascunho, elas mudam a escola na hora.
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

Menu Grade de Horário → Imprimir Grade. É o único lugar dos PDFs da grade. Escolha no topo o Turno e a Semana (a data que sai no cabeçalho) e clique em "Baixar PDF" no modelo que quiser. Todos usam a grade em uso e saem em folha deitada (paisagem); nos modelos de um por quadro, saem 2 quadros por linha.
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
- Arquivo XML da grade: 3. Arquivo da Grade → Exportar a grade (assunto "rco").
- Relatório de Reservas: na tela Reservas.
- Planilha da grade (Excel formatado, completa ou de uma turma: a lista de todas as aulas e uma aba com o quadro de cada turma): no fim da tela Grade de Horário → Imprimir Grade. Configurações → Importar planilhas: professores, turmas e disciplinas por CSV.

## 20. Levar a grade ao sistema da rede (arquivo XML)

Menu 3. Arquivo da Grade → Exportar a grade. Só direção, coordenação e secretaria. Faça por turno (Matutino, Vespertino, Noturno, Integral). Antes: Código INEP em Escola → Dados da Escola e códigos em Cursos e Disciplinas → aba Códigos da rede (o sistema avisa o que falta e leva para a tela).

COMO GRAVAR
- Arquivo da grade (botão "Baixar o arquivo da grade", formato XML): um arquivo com todas as turmas do turno. No sistema da rede: Grade de Horário → escolha o Período Letivo e o turno certo → Incluir via Arquivo. Limite do sistema da rede: grava UMA disciplina por horário e substitui a grade inteira de cada turma.
- O aviso abaixo do botão diz, para o turno escolhido, se alguma turma tem mais de uma disciplina no mesmo horário (trio/dupla do IFA ou disciplinas diferentes com o mesmo código). Verde = só o XML basta. Amarelo = lista as turmas: use o atalho "Preencher no sistema" (quadro abaixo), que leva todas as turmas do turno, inclusive trio e assíncronas; ou importe o XML e complete essas turmas direto no sistema da rede. Na dúvida, chame o suporte NexGrade.
- Assíncronas ficam fora por padrão (o sistema da rede fica igual ao PDF por turma). A caixa "Incluir aulas assíncronas" fica em "Opções do suporte NexGrade" (recolhida) e só deve ser marcada se a escola pedir.
- Atalho "Preencher no sistema" (quadro "Ou preencha no sistema da rede com o atalho"): arraste o botão uma vez para a barra de favoritos; no sistema da rede, com o próprio acesso, abra Grade de Horário, escolha o Período Letivo e o Turno e clique no favorito. Ele mostra como vai ficar cada turma e só salva depois que a pessoa confirmar.
- Quem lança a grade no sistema da rede é sempre a escola, com o próprio acesso (pelo arquivo ou pelo atalho). O NexGrade é independente e não tem vínculo com secretarias de educação nem com os sistemas delas.

## 21. Arquivo da rede (enviar à equipe NexGrade o cadastro da escola no sistema da rede)

Menu 3. Arquivo da Grade → Arquivo da rede. Quando a equipe NexGrade pede, o item do menu aparece com o selo amarelo "Pedido" e a tela mostra a mensagem.
1. Quem baixa o arquivo é a direção ou a secretaria, com o próprio acesso ao sistema da rede, na tela Grade de Horário com o Período Letivo atual. O sistema da rede não tem um botão para isso: o suporte NexGrade orienta o passo a passo (atendimento remoto ou na escola), mas não acessa o sistema da rede pela escola. É um .XML com o cadastro da escola no sistema da rede (disciplinas com Código Externo, turmas com código da rede e a matriz de cada turma).
2. No NexGrade: "Escolher o arquivo .XML e enviar". O sistema confere se é o arquivo certo e mostra o resumo (turmas por turno, disciplinas, linhas de grade). O selo "Pedido" some.
- Enviar NÃO muda nada no cadastro nem na grade: o arquivo fica guardado para a equipe NexGrade conferir códigos e cargas. Um envio novo substitui o anterior.
- Só direção, coordenação e secretaria enviam e baixam o arquivo.

## 22. Códigos da rede (código das turmas e Código Externo das disciplinas)

Menu Cursos e Disciplinas → aba Códigos da rede. Só direção, coordenação e secretaria.
- Turmas: código da turma na rede (o sistema da rede recusa sem ele). 3º ano com duas turmas no sistema da rede: código FGB (formação geral) e código da parte IF; cada disciplina vai para a parte certa automaticamente.
- Disciplinas: Código Externo da rede (é o que o sistema da rede usa; não é o SAE). Disciplina própria da turma também precisa (ex.: Prática de Formação = 1269 nas duas turmas).
- Os códigos das turmas mudam todo ano: confira no começo do ano (o arquivo do sistema da rede, em Arquivo da rede, traz todos).

## 23. Escola (dados, logo, regras da rede e assinatura)

Menu Escola. Três abas:
- Dados da Escola: Nome, CNPJ, Cidade, Estado, Modalidade, e-mail e WhatsApp de contato; Identificação da escola (Código INEP, que vai no arquivo da grade para o sistema da rede, e regional de ensino). Usados na grade, nos relatórios e na cobrança.
- Logo e configurações: a chave que liga ou desliga o Assistente de IA na escola (desligado, nenhum dado da escola é enviado ao provedor de IA), o logo da escola (sai nos PDFs) e o link "Regras da rede na grade → Configurar", que abre os parâmetros da regra da rede: aulas de regência e horas-atividade para 20h e 40h, teto de aulas por turno (noite e demais turnos), até quantas aulas a HA fica no mesmo turno e máximo de geminadas. São regras padrão da rede, iguais em todas as escolas e travadas: a escola só consulta; mudança (por exemplo, se a rede mudar a proporção hora-aula/hora-atividade) é feita pela administração da plataforma e vale para todas.
- Assinatura: plano atual ("Ver planos") e contato de cobrança (e-mail e WhatsApp usados para boleto/PIX), que pode ser diferente do contato geral.

## 24. Usuários e cargos (quem acessa o sistema)

Menu Usuários — quem da equipe tem acesso nesta escola e com qual cargo. Não há limite de pessoas.
1. Clique em "Novo Usuário".
2. Informe Nome, E-mail e Cargo e clique em "Liberar acesso". Não sai e-mail de convite: avise a pessoa para abrir o endereço do sistema, digitar esse mesmo e-mail e entrar com o código que recebe (sem criar conta nem senha). Até o primeiro acesso aparece "Ainda não entrou".
Cargos:
- Direção, Coordenação e Secretaria: acesso total (a secretaria costuma montar e gerar a grade).
- Gestor de reservas: menu Gestor de reservas com Salas (cadastra e edita), Reservas (sem regras por professor) e Consultar grade (só consulta).
- Pedagogia: sem o menu completo. Abre direto a Presença dos professores (marca e salva a lista do dia); também Comunicados, Relatórios Pedagógicos (ponto do dia, controle de ponto, carga horária, listas de professores e disciplinas) e Licenças (pode alterar), e consulta o Horário e o Calendário. Não altera a grade, o cadastro, as reservas, os usuários nem o sistema da rede.
- Professor NÃO é cadastrado aqui: o acesso dele vem do e-mail em Professores (cargo Professor, só a Minha Agenda). Quem é da equipe e também professor fica com o cargo da equipe.
- Para mudar o cargo, troque na lista (pede confirmação). Para tirar o acesso, use a lixeira (vale em até 1 minuto). Ninguém remove o próprio acesso, e a escola sempre fica com pelo menos uma pessoa de acesso total.
- Acesso "Nexus Core (suporte)": aparece quando o suporte da Nexus Core foi liberado para ajudar a escola; a escola pode remover quando quiser. Tudo o que o suporte fizer fica no Histórico.

## 25. Entrar no sistema, trocar de escola e sair

- Entrar: digite o e-mail que a escola cadastrou e clique em "Receber o código"; chega um código de 8 dígitos no e-mail (em até 1 minuto). Digite o código e clique em "Entrar". Não há senha, não precisa criar conta e não existe mais "Entrar com Google". Na primeira vez e nas próximas é igual, sempre com um código novo.
- O código não chegou: olhe a caixa de spam e clique em "Enviar outro código" (vale só o último que chegar). O código só vai para e-mail cadastrado em alguma escola, e a tela não avisa quando não está cadastrado: se não chegar, peça à secretaria para conferir o e-mail em Usuários ou em Professores.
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
- Na virada são zerados: grade em uso, rascunhos, disponibilidade (bloqueios e HA) e códigos das turmas. Tudo fica guardado e as reservas já feitas continuam.
- "Desfazer virada" volta tudo como estava, enquanto não houver grade em uso do ano novo.
- Depois: calendário do ano novo, cadastrar professores novos, escolher professor nas disciplinas vazias (Turmas → Sem professor), lançar a disponibilidade, códigos da rede e gerar a grade no Rascunho.

ROTEIRO DO COMEÇO DO ANO (depois que a rede cria as turmas no sistema dela)
1. Virada do ano (acima).
2. Arquivo da rede: a direção ou a secretaria baixa no sistema da rede, com o próprio acesso, e envia (os códigos das turmas mudam todo ano).
3. Cursos e Disciplinas → aba Códigos da rede: atualizar o código da rede de cada turma (e da parte IF) e o Código Externo das disciplinas novas.
4. Conferir as disciplinas e cargas de cada turma com a matriz da rede.
5. Esquemas de aula (inclusive Integral), professores, vínculos, disponibilidade e aulas fixas (trios, assíncronas, Prática).
6. Gerar no Rascunho, resolver Conflitos, conferir os PDFs e promover.
7. Levar a grade ao sistema da rede por turno: pelo arquivo XML (Incluir via Arquivo) ou pelo atalho "Preencher no sistema", que também leva as turmas com trio (assunto "rco").
8. Durante o ano: mudou aula, corrigir no NexGrade e levar de novo ao sistema da rede pelo atalho ou pelo arquivo.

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
- Não gera nem altera a grade; explica o caminho pela geração de grade (Rascunho).
- Disponível para direção, coordenação e secretaria. A escola pode desligar o Assistente em Escola → Logo e configurações.
