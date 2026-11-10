# 🎨 Design System e Identidade Visual

Esta página documenta os padrões de interface, a paleta de cores institucional e os componentes visuais reutilizáveis utilizados no aplicativo da **Associação Camila**, alinhados às diretrizes do Material Design 3.

---

## 🎨 Paleta de Cores Institucional

A identidade visual do projeto reflete as cores oficiais da Associação Camila, balanceando clareza, contraste e acessibilidade:

| Nome da Cor | Hexadecimal | Papel no Sistema / Uso |
| :--- | :--- | :--- |
| **CamilaGreen** | `#00A669` | Cor primária, botões principais, status de presença e destaques ativos. |
| **CamilaOrange** | `#F68A1E` | Cor secundária/alerta, sinalização de faltas e ações de atenção. |
| **CamilaGray** | `#7C7C7C` | Elementos neutros, ícones inativos, bordas sutis e textos secundários. |
| **Surface / Background** | `#F8F9FA` | Fundo geral da aplicação em tema claro, garantindo conforto visual. |

---

## 🧩 Componentes Customizados

### 1. Avatar por Iniciais (`ProfileAvatar`)
- **Propósito:** Identificação visual elegante e leve sem custos com armazenamento de arquivos na nuvem.
- **Estrutura:**
  - Contêiner circular com preenchimento translúcido da cor primária (`CamilaGreen.copy(alpha = 0.15f)`).
  - Primeira letra do nome do usuário renderizada em maiúsculo no centro, com tipografia em negrito na cor `CamilaGreen`.
  - Comportamento estático na Home, no menu Drawer e em listas, mantendo estabilidade visual.

### 2. Botões de Chamada de Alunos
- **Substituição de Siglas:** Troca das siglas abreviadas ("P" / "F") por botões com rótulos por extenso ("Presente" e "Falta").
- **Estados Visuais:**
  - **Presente Selecionado:** Fundo preenchido em `CamilaGreen` com texto contrastante.
  - **Falta Selecionada:** Fundo preenchido em `CamilaOrange` com texto contrastante.
  - **Estado Inativo / Neutro:** Contorno sutil com fundo transparente.
  - **Modo Histórico (Read-Only):** Opacidade reduzida e eventos de clique desabilitados para datas passadas.

### 3. Menu Lateral Padronizado (`ModalNavigationDrawer`)
- Itens estruturados com `NavigationDrawerItem` seguindo estilo limpo:
  - Fundo transparente para itens não selecionados.
  - Destaque sutil com cantos arredondados (`RoundedCornerShape(12.dp)`) e fundo verde suave com 12% de opacidade apenas para a rota ativa.

---

## ♿ Acessibilidade e Clareza

- Textos informativos e rótulos de ações sempre legíveis, evitando siglas obscuras para facilitar o uso por voluntários e educadores.
- Toques com área mínima de interação de 48x48 dp conforme os padrões de usabilidade do Android.