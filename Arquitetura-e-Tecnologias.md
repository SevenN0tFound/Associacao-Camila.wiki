# 🏛️ Arquitetura e Tecnologias

Esta página descreve os padrões técnicos, a organização do código e a integração com serviços externos adotados no aplicativo da **Associação Camila**.

---

## 📐 Padrão Arquitetural: MVVM

O projeto adota o padrão **Model-View-ViewModel (MVVM)** combinado com o fluxo unidirecional de dados (*UDF - Unidirectional Data Flow*) proporcionado pelo Jetpack Compose:

- **UI / Views (Jetpack Compose):** Telas declarativas e componentes modulares que observam estados reativos. Não possuem lógica de negócio ou chamadas diretas ao banco.
- **ViewModels (`androidx.lifecycle.ViewModel`):** Gerenciam o estado da tela via `StateFlow` e `State`, tratando eventos de clique, validações e comunicação assíncrona.
- **Repository Pattern:** Camada intermediária que centraliza as regras de dados e isola a API do Firebase do restante da aplicação.

---

## 🗄️ Estrutura de Dados (Firebase Firestore)

A aplicação opera sob o plano gratuito **Spark** do Cloud Firestore, dispensando servidores backend intermediários e garantindo custo zero.

### Principais Coleções:

1. **`users/`**
   - `id` (String - UID do Firebase Auth)
   - `name` (String)
   - `email` (String)
   - `role` (String: `"ADMIN"`, `"PROFESSOR"`, `"RESPONSAVEL"`)
   - `active` (Boolean)

2. **`workshops/` (Oficinas)**
   - `id` (String)
   - `name` (String)
   - `instructorId` (String)
   - `schedule` (String / Horários)
   - `studentIds` (List<String>)

3. **`attendance/` (Chamadas)**
   - `id` (String: `{workshopId}_{date}`)
   - `workshopId` (String)
   - `date` (Timestamp)
   - `records` (Map<String, String>: `{studentId: "PRESENTE" | "FALTA" | "JUSTIFICADO"}`)
   - `closed` (Boolean)

4. **`van_bookings/` (Agendamento da Van)**
   - `id` (String)
   - `date` (Timestamp)
   - `startTime` (String - HH:mm)
   - `endTime` (String - HH:mm)
   - `destination` (String)
   - `driverName` (String)
   - `userId` (String)

---

## 🔐 Sessão e Autenticação

- **Persistência de Sessão:** O aplicativo utiliza o `FirebaseAuth.getInstance().currentUser` na inicialização do fluxo de navegação (`NavHost`).
- Se houver sessão ativa válida, a navegação redireciona direto para a `HomeScreen`, eliminando a necessidade de login repetitivo.
- O encerramento explícito de sessão (`Sign Out`) limpa a pilha de navegação com `popUpTo(0)`.

## 🔒 Segurança do Cloud Firestore (Produção)
Para evitar a expiração padrão de 30 dias do modo de teste e garantir a proteção dos dados sensíveis dos atendidos:
* **Coleções Internas (`users`, `workshops`, `attendance`, `van_schedules`, `notices`):** Leitura e escrita restritas exclusivamente a usuários autenticados (`request.auth != null`).
* **Captação Pública (`volunteers`):** Permissão de criação aberta (`allow create: if true`) para recepção de candidatos via tela inicial sem necessidade de login, mantendo leitura e edição restritas à equipe autenticada.

## 📋 Modelagem do Perfil Socioeconômico (`BeneficiaryProfile` / `User`)
Expansão da entidade de atendidos no Firestore para suportar indicadores sociais centralizados:
* **Dados Demográficos:** `birthDate`, `age`, `gender` e `race`.
* **Contexto Socioeconômico e Escolar:** `socioeconomicStatus`, `isStudying` e `schoolName`.
* **Vínculo Multi-Programa (`enrolledPrograms`):** Lista de strings armazenando todos os projetos em que o indivíduo está ativo (ex.: *SCFV*, *Famílias Fortes*, *Cesta Básica*, *Viva Leite*, *Inclusão Digital*).