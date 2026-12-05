# ⚙️ Regras de Negócio e Fluxos Operacionais

Esta página documenta a lógica de funcionamento das principais funcionalidades do aplicativo da **Associação Camila**, garantindo integridade de dados e padronização operacional.

---

## 1. Bloqueio de Frequência Retroativa (*Read-Only*)

Para assegurar a confiabilidade dos relatórios e evitar alterações indevidas em dados passados:

- **Chamada do Dia Atual:**
  - Os botões de marcação de presença ("Presente" e "Falta") ficam ativos para edição pelo professor ou coordenador.
- **Chamada de Datas Anteriores:**
  - O sistema detecta se a data selecionada é anterior ao dia corrente (`selectedDate < currentDate`).
  - O formulário entra automaticamente em **Modo Somente Leitura** (*read-only*): os botões de seleção de presença ficam desativados/bloqueados para interação, exibindo apenas o registro histórico consolidado.

---

## 2. Prevenção Algorítmica de Conflitos na Van

O agendamento do transporte institucional possui validação em tempo real antes de qualquer gravação no Firestore, impedindo que dois grupos reservem o veículo no mesmo período.

### Lógica de Sobreposição Temporal:
Dois agendamentos para a mesma data colidem se, e somente se:
$$\text{NovoInício} < \text{ExistenteFim} \quad \text{e} \quad \text{NovoFim} > \text{ExistenteInício}$$

- Caso a validação encontre sobreposição, a gravação é impedida e um alerta exibe o horário ocupado e o responsável pelo conflito.
- Acesso à funcionalidade restrito aos perfis `ADMIN` e `PROFESSOR`.

---

## 3. Exportação de Relatórios em PDF

A emissão de relatórios de assiduidade é gerada diretamente no dispositivo usando a API nativa `PdfDocument` do Android:

- **Filtro de Período:** Seleção flexível de datas inicial e final via `DateRangePicker`.
- **Cálculo Consolidado:**
  - Total de aulas no período.
  - Total de presenças e faltas por aluno.
  - Percentual final de assiduidade ($\frac{\text{Presenças}}{\text{Total}} \times 100$).
- **Compartilhamento:** Disparo via `Intent.ACTION_SEND` permitindo envio direto por WhatsApp, e-mail ou impressão local.

---

## 4. Gestão de Faltas e Justificativas

Adequado à operação com custo zero (sem armazenamento de imagens no Firebase Storage):

- O responsável registra a justificativa em formato de texto pelo aplicativo (motivo e período).
- A comprovação documental (atestado médico/declaração) é direcionada para apresentação física na secretaria ou encaminhada via canal oficial de WhatsApp, atualizando o status da falta no painel administrativo após validação.

## 5. Programa de Voluntariado

- **Acesso Público:** A tela de cadastro opera sem exigência de autenticação prévia, permitindo que apoiadores da comunidade se inscrevam diretamente pela tela inicial.
- **Armazenamento e Status:** As candidaturas são gravadas na coleção `volunteers` do Firestore com o status inicial `PENDENTE`.
- **Triagem no Admin:** Somente usuários com permissão `ADMIN` têm acesso à listagem no menu lateral, podendo alternar o status do candidato entre `PENDENTE`, `CONTATADO` e `APROVADO`.

## 📊 Cadastro Único (CadÚnico Interno) e Cruzamento de Programas
* **Contagem Única Sem Duplicidade:** Como um mesmo atendido ou núcleo familiar pode participar de múltiplos projetos simultaneamente, o módulo de indicadores realiza a desduplicação estrita por identificador único (`uid`) antes de contabilizar totais para compra de kits, cestas ou eventos.
* **Cruzamento entre Frentes de Atendimento:** A coordenação pode cruzar dois programas (ex.: *SCFV* × *Famílias Fortes*) para visualizar participantes simultâneos, além de listar automaticamente famílias que recebem apenas *Cesta Básica* sem crianças matriculadas em oficinas (direcionando a busca ativa).

## 🛡️ Controle de Inscrições e Restrição por Perfil (RBAC)
* **Vínculo de Dependentes:** A associação entre responsável e dependente é permitida exclusivamente ao perfil `ADMIN`. Usuários com perfil `RESPONSAVEL` visualizam seus dependentes em modo somente leitura, preservando a integridade dos cadastros.
* **Fluxo de Matrícula em Oficinas:** Oficinas possuem chave manual (`isRegistrationOpen`) e data limite opcional (`registrationDeadline`) para encerramento automático das vagas. Alunos realizam auto-inscrição direta, enquanto responsáveis selecionam quais dependentes desejam matricular.
* **Relatório PDF Consolidado:** A exportação de frequência consolida todos os registros do período (tanto **Presenças** quanto **Faltas**), aplicando desduplicação por `studentId` para garantir precisão na prestação de contas.
