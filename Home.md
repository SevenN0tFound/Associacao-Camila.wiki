# Bem-vindo à Wiki da Associação Camila 📚

Esta Wiki documenta as decisões de arquitetura, fluxos de dados, regras de negócio e a identidade visual do aplicativo Android desenvolvido para a **Associação Camila**.

---

## 🧭 Índice da Documentação

1. **[Arquitetura e Tecnologias](Arquitetura-e-Tecnologias)**
   - Padrão MVVM com Jetpack Compose
   - Estrutura de dados no Firebase Firestore (Plano Spark)
   - Sistema de autenticação e sessão persistente
   - Regras de segurança do Firestore em produção e modelagem do CadÚnico Interno

2. **[Regras de Negócio e Fluxos](Regras-de-Negocio)**
   - Bloqueio de chamada retroativa (*read-only*)
   - Prevenção algorítmica de conflitos na Van
   - Exportação de relatórios em PDF com intervalo de datas
   - Fluxo de justificativas de falta
   - Cadastro Único (CadÚnico) e cruzamento de programas sem duplicidade
   - Controle de inscrições em oficinas e restrição de vínculo por perfil (RBAC)

3. **[Design System e Usabilidade](Design-System)**
   - Paleta oficial (CamilaGreen, CamilaOrange e CamilaGray)
   - Padronização de botões de presença e menus
   - Avatares institucionais sem custo de Storage